## 1 整体设计

Windy在架构上分为三个部分：Console、Master、Client。Console服务负责创建和整理所有任务的元数据，然后由Master节点负责调度任务以及分发给Client，Client来实现任务的执行。其中在Client的设计上提出了"零依赖"的想法，也就是说Client除了依赖jdk之外其他任何组件都不依赖，任意的一台linux服务器都可直接运行，这个设计大大提高了Client节点的适配性。并且在Windy的整体使用设计上，也是只依赖Mysql一个中间组件，也减少了整个工具使用的复杂度。

架构图如下：

![整体设计](https://github.com/zhijianfree/Windy/blob/master/doc/images/design.png)

在现有的设计模式下Console、Master、Client是基于注册中心Eureka来相互发现的，所以可以根据自己业务的体量动态调整模块的实例个数。并且在UI交互与后端任务执行解偶的场景下，调整的过程是不会影响到正在使用的业务。

### 1.1 Console
Windy-Console就是页面的API服务完成所有模块数据的创建与维护，其实在Windy的使用过程中，用户大部分时间是在Console中完成。在Console中完成服务的创建、API的管理、流水线的创建、用例的维护、模版的创建、以及环境管理等功能。

### 1.2 Master
Master节点主要负责所有任务功能的调度，由于Client的设计是不依赖任何中间件组件(也包括不依赖mysql)，所以任务的所有数据都要从Master节点组装完成之后CLient才可执行。
其中master节点除了接收来自console触发的任务之外，还会执行定时的任务，比如定时的流水线以及调度重建任务。

其中重建任务是指，在Master正常调度过程中服务突然崩溃导致任务丢失的场景，每当Master节点重新启动或者1小时间隔扫描都会检测是否存在重建任务，发现重建任务就会触发任务重新执行。

### 1.3 Client
Client时windy的所有任务的实际执行者，其中处理任务所需要的数据都来自于master节点。Client支持的任务如下：
- 流水线执行
- 代码构建： 支持从git地址拉取代码然后构建代码产物，目前支持Java、Go语言。
- 代码部署：根据构建的产物，部署到对应的环境中，支持K8S部署以及远程SSH部署。
- 人工审批：，在开发分支需要发布到主分支时通过审批后才可执行，一般在发布流水线中使用
- 触发用例任务：在流水线构建分支代码之后，可以关联执行服务的测试用例保证代码质量。
- 代码合并：将开发分支合并到主分支中
- 用例任务执行：执行在测试集中编写的单个用例
- 任务执行： 执行负载任务管理中绑定的任务列表
- API二方包生成： 根据服务的API列表生成二方包，业务根据二方包来开发业务，当需要变更API时就需要重新生成二方包，进而可以长期维护API信息与代码的一致性。并且在后面的迭代中添加审核机制，可以更好的管理API的质量。

## 2 初始化系统配置
在windy登录之后，进入系统配置流程:
1. 选择顶部菜单栏"系统管理"
2. 点击"系统配置"菜单
3. 按照下面文档完成初始化

### 2.1 Git配置(**必选项**)
配置git访问信息是否了让windy具备访问服务代码的权限，所以此处配置的git信息要具备**访问所有服务代码仓库的权限**。
Windy目前支持下面几种类型的git服务端并且都是通过token的方式访问，全局的git访问信息只能选择其中一种生效，每种类型git服务配置如下，:
* gitlab: 
  * 域名:只需配置访问git仓库的域名即可。比如: https://xx.gitlab.com或内网地址: http://10.xx.xx.xx:8999
  * token: 具备访问所有服务git仓库的token
* github: 
  * 域名: github配置访问的域名固定为:https://api.github.com
  * 拥有者: 配置登录github用户账号即可(在项目的git地址中也可获取)
  * token: 具备访问所有服务git仓库的token
* gitea
  * 域名: 配置gitea访问地址
  * 拥有者: 配置登录gitea用户账号即可(在项目的git地址中也可获取)
  * token: 具备访问所有服务git仓库的token
#### git推送配置
Git推送配置是为Git服务端Web Hook设置的功能。一般来说，Web Hook需要配置一个secret，默认情况下secret为空。您可以点击“生成密钥”按钮来生成secret，**生成后请务必点击“提交”按钮保存，否则secret将无法生效**。

Git推送是一个关键的功能配置，后续的需求、缺陷状态变更以及流水线的自动执行都依赖于Web Hook的触发。

### 2.2 容器镜像仓库配置(可选)
容器镜像仓库是用于代码构建镜像时使用，如果不配置流水线构建代码时不会构建docker镜像，如果团队内不使用docker容器可以不用配置。
镜像仓库配置信息如下:
* 镜像仓库地址: 镜像仓库信息描述了推送的远程仓库信息.
> 比如推送镜像的完整地址如下:<br/>
> registry-xxx.cn-xx.xx.xxxx.com/test_repo/镜像名称:镜像tag <br/>
> 那么只需要保留镜像地址的前缀部分，预留下镜像名称与镜像tag即可，最终配置的仓库信息如下:<br/>
> **registry-xxx.cn-xx.xx.xxxx.com/test_repo/**
* 访问镜像仓库的用户: 该用户需具备镜像仓库的读写权限，否则无法推送本地构建的镜像到远程仓库
* 用户对应的密码：用户密码
### 2.3 构建版本配置(可选)
windy中预制了java的构建工具jdk11和maven3.8.8，如果没有特殊需求可以直接使用即可不用做任何调整。
如果代码构建镜像需要定制jdk和maven版本可以自己添加对应的工具，不过要注意添加的构建信息需要在所有的client节点都安装并且安装成功中才回添加成功，Windy会根据添加的构建工具安装地址去检查，如果检查不通过则添加失败。

<img width="400" alt="image" src="https://github.com/user-attachments/assets/de4dc872-6e26-4b11-9f28-de573ef5eb86" />


### 2.4 添加服务
在windy登录之后，添加服务流程:
1. 选择顶部菜单栏"服务管理"
2. 点击"服务列表"菜单
3. 按照下面文档添加服务

### 2.4.1 配置服务信息
服务配置信息添加完成之后，Windy会根据配置的git仓库和git访问信息探测，如果探测成功服务添加完成，探测不成功需要检查git信息是否有问题。
添加服务主要配置以下信息:
* 服务名称: 服务的名称，可以个git服务名称一致
* 服务描述：描述服务的功能
* 服务Git地址：配置服务的git地址，只支持rest访问地址，不支持ssh
* 服务优先级: 当添加多个服务后查看服务列表时会根据优先级排序，默认展示优先级最高的服务
* 服务配置：配置git代码使用是什么工具构建编译，目前只支持java和go语言。
* Git配置：如果系统全局已配置可忽略，此处添加git访问信息是为少量服务不再全局git管理的场景下使用，可独立配置远程仓库信息。在此处配置后，服务构建过程中git信息的优先级为: 独立git配置>系统git他配置
* Kubernetes配置：此处是配置服务构建镜像在Kubernetes中的配置信息，默认使用deployment方式部署。
  * 工作负载名称: Kubernetes中deployment名称
  * 负载副本数: 服务构建部署的pod个数
  * 文件挂载: 目前只支持本地文件挂载
  * 环境变量: Kubernetes中env变量配置
  * 端口映射: 容器与宿主机端口映射关系

## 3 流水线管理
Windy流水线支持集成系统默认的节点操作以及自定义节点完成代码构建、功能测试、审批、代码合并等功能。流水线分为三种类型：
* 发布流水线：用于迭代开发功能发布时使用，该流水线负责将开发分支合并到master分支
* 定时流水线: 可以通过配置定时时间指定时间点自动开始执行流水线，可以用于每天的已发布功能的长稳测试。
* 自定义流水线：日常开发使用的流水线，开发者可任意选择组装流水线来完成开发阶段的构建和测试。

### 3.1 流水线创建
流水线创建需要添加节点，其中系统默认的节点有以下几种类型:
* **代码构建** ：代码构建节点是流水线核心节点，该节点完成代码的拉取以及制品的生成过程。构建节点需要配置"构建文件相对路径",这个配置是指相对于项目的根目录，构建文件的相对路径.<br/>以Windy服务的代码结构为例，配置console服务的"构建文件相对路径"为: windy-starter/pom.xml

<img width="400" alt="image" src="https://github.com/user-attachments/assets/de4dc872-6e26-4b11-9f28-de573ef5eb86" />

* **部署** : 部署节点负责将构建好的制品部署到指定的环境, 具体环境信息可在系统管理中添加。
* 用例任务: 用例任务用来执行编写好的自动化用例，用例相关信息请查看用例相关文档。
* 执行等待：执行等待常用于等待上一个节点执行就绪之后再开始下一个节点，比如代码部署之后，通过"执行等待"等待5min中之后再开始执行功能自动化测试，这样才能避免刚刚部署完成服务未准备好就发起请求。
* 人工卡点: 人工卡点一般用于发布流水线，代码测试发布一般是由服务管理者来判断是否能合入，而不是任意开发人员都可合并主干分支。
* 合并代码：用于发布分支在人工卡点通过之后，支持自动将要发布的分支合入到主干分支，目前是通过pull的方式合入到主干分支，后面考虑通过pull request方式实现。

#### 流水线如何绑定指定分支？
创建流水线后，选择对应的流水线然后在右上角点击"Git配置"按钮，在下拉框中选择分支，选择之后点击"绑定"即完成绑定流程。
#### 开发分支如何进入发布分支?
在自定义流水线右上角有个"推送发布"按钮，将当前流水线绑定的分支推送至发布流水线。

### 3.2 代码变更

Windy系统的核心亮点是将需求与开发活动关联起来，能实现这个能力的纽带就是"代码变更"。创建代码变更时会自动创建服务的代码分支，开发者后续代码coding都在这个分支中完成。并且在创建代码变更的时候强制关联了需求与缺陷，这样就完成需求与研发数字化桥梁的搭建。
同样在代码变更分支发布之后会自动将需求、缺陷变更到完成状态，这样避免了由于人为疏忽导致需求长时间搁置在需求池，并且这种及时状态变更可以更准确的分析需求与研发的迭代效率。

### 3.3 流水线节点
流水线实现的所有功能都是通过集成流水线节点来实现的。其中节点可以绑定任意个数的Action，而Action负责完成具体功能。除了内置的系统节点外还可以创建自定义的Action，比如可以创建jenkins触发的action这样扩展性就会更强，也可和现有业务集成。
#### Action创建
Action设计是通过HTTP REST的方式集成，通过指定Post方式的"动作触发"以及GET方式检查"状态查询"来创建。
创建Action参数说明:
* 动作触发配置：
  * POST请求方式: http的POST请求的方式，其中请求jenkins的方式为: x-www-form-urlencoded
  * 动作触发地址: 访问第三方系统的url
  * 参数列表: POST请求的body参数，可动态添加与删除
* 状态查询配置
  * 状态查询地址: 查询触发状态的url地址
  * 循环查询条件: 默认情况下查询一次即完成，可以通过指定未匹配某个条件就一致查询
  * 结果状态判断列表：配置根据接口响应的json结构体某个属性值判断任务是否执行成功

## 4 用例管理
服务功能质量需要测试人员通过功能测试来看护，但是每次代码变更都需要人工做全量测试成本比较高，尤其在产品化团队迭代很久时做全量回归测试成本会更高，从成本的角度上看大部分团队只会选择增量功能测试。如果选择增量测试，那么每次代码变更、迭代新需求是否会影响历史功能就很难保证。

Windy提供在线测试用例编写功能，支持服务接口功能全自动化执行可减少全量测试带来的成本。Windy提供了**全UI编写用例的功能**只需要在web界面上拖拽即可完成用例编写，并且除了测试HTTP接口外还可拖拽其他类型请求，比如：Mysql查询、kafka消息订阅/发布、Redis操作、支持JS语法(ES5)等，如果现有插件不满足业务还可开发自定义插件Jar包完成业务功能测试。
### 4.1用例编写
用例编写UI分为三个部分，左侧可管理用例信息，中间为用户编写区域，右侧为拖拽模版区域。在左侧创建完用例之后可在右侧将API模版拖拽至用例编写区，根据业务场景拖拽完所需的模版之后保存整个用例之后即可测试运行。

#### 4.1.1 全局变量

用例编写过程中需存在相同变量数据比如接口请求的token，可以在全量变量中定义，然后在用例中引用即可。

#### 4.1.2用例组成
一个用例的声明周期被定义为：预制、执行、清理。
- 预制： 在实际业务场景中，用例执行之前需要做一些上下文的准备工作才可顺利执行，所以需要预制阶段准备好测试验证的所有前置数据
- 执行： 执行测试用功能。
- 清理：预置、执行阶段自动化长期运行过程中会产生脏数据，为了避免影响测试环境，需要每个用例在执行完成之后清理脏数据。

拖拽完用例之后会在UI上看到三个title信息:
- 用例： 此处用来填写用例的实际信息
- 断言： 可以根据用例执行之后的结果判断用例执行是否成功。
- 变量：一般来说用例会包含多个拖拽的API模版（拖拽之后统称为**执行点**，后面统一用执行点来代表），后执行的执行点可能会需要前置执行点的返回结果，所以可以在前置执行点中定义好变量，后置执行点就可引用。

#### 4.1.3变量语法
**用例变量**

通过"${}"包裹变量的方式可引入上下文变量**${变量名}**，比如全局变量中定义了name变量，在执行点中使用"${name}"就可直接引用，局部变量使用方式一样。

**断言变量**
断言变量有个默认变量"$body",这个变量无需定义默认代码用例执行的结果。比如查询设备接口返回下面的信息:
```
{
  "result": {
    "extend": "",
    "connected": 0,
    "name": "eeee",
    "description": "eeee",
    "cid": "1234567"
  },
  "t": 1733047610592,
  "success": true
}
```
那么$body就代表整个json结构体，所以可以通过$body.result.cid直接获取到响应数据的cid信息然后设置期望值即可判断，实例如下:

<img src="https://github.com/zhijianfree/Windy/blob/master/doc/images/compare.png" alt="描述" width="500" height="200">

**断言运算符**
目前支持的运算符如下:
- 等值比对：比较数据内容，比较值是否相等，可以理解为java的Equal，直接根据字符串内容比对
- 值不为空： 值内容不为null
- 数组内容匹配： 在对象数组中遍历列表找到满足条件的数据，通过指定对象属性Key找到对应的值与期望值比对
- 数组内容不匹配：与内容匹配相反
- 枚举匹配：判断返回值是否在期望的枚举列表中，枚举列表通过逗号隔开
- json对象比对： 按照json格式比对，响应的json内容要满足期望值的所有字段，但是实际值可以返回多于期望值的结构体。
- json数组比对：json数组比对，比对的方式同json比对
- 等于： 数值比对，下面的操作符类似，不再赘述。
- 大于
- 大于等于
- 小于
- 小于等于


### 4.2 用例模版
用例中通过拖拽API模版来创建执行点完成整个用例的编写即可测试服务的API功能，那么模版是如何关联API的？

#### 4.2.1 **API模版**
在Windy的模版管理模块中，可以基于服务的API动态生成API模版功能，生成模版后只需要对于接口功能的测试只需要配置部分参数变量即可，需要关心用例的执行简化了用例执行的复杂度。

<img src="https://github.com/zhijianfree/Windy/blob/master/doc/images/template.png" alt="描述" width="400" height="200">

<br />

<img src="https://github.com/user-attachments/assets/56cee7d3-bc36-489e-9eee-527c1071bce4" alt="描述" width="400" >


> 如果API相同那么需要选择"覆盖"现有用例的按钮，默认情况下是使用HTTP调用API，如果业务场景下无法直接使用rest接口需要做一些前置处理，可以选择本地方法作为关联模版，这样在每次执行模版时会优先执行关联模版，然后再调用HTTP信息。

#### 4.2.2 **自定义模版**

有的场景下访问一下接口不是来自于当前服务，可以通过手动创建模版的方式调用对应HTTP接口。

#### 4.2.3 **插件模版**

当业务场景比较复杂的时候，除了HTTP请求之外还需要发起其他类型的请求，比如MQTT、Dubbo、Mongo等。 可以考虑自定义开发插件的方式实现业务场景，插件的开发可参考GitHub模版
[自定义模版插件样例](https://github.com/zhijianfree/template-plugin-demo)

##### 开发自定义插件步骤
模版开发Demo参考: [Windy模版开发Demo](https://github.com/zhijianfree/template-plugin-demo)
1. 创建maven项目，然后引入plugin的maven依赖：
```
<dependency>
    <artifactId>windy-plugin</artifactId>
    <groupId>com.zj</groupId>
    <version>1.0.2</version>
</dependency>
```
2. 实现接口IFeature
实现接口将自定义的插件用例信息在接口scanFeatureDefines方法中返回：

<img width="300" alt="image" src="https://github.com/user-attachments/assets/9ad48f93-76ca-4404-8c12-0b8b05d316e9" />

以Demo模版为例：
```
public class TemplateDemo implements Feature {

    private final OkHttpClient okHttpClient = new OkHttpClient.Builder().connectTimeout(10, TimeUnit.SECONDS)
            .readTimeout(30, TimeUnit.SECONDS).build();

    public ExecuteDetailVo getWindyVersion(String host) {
        ExecuteDetailVo executeDetailVo = new ExecuteDetailVo();
        //1 设置请求信息，在模版执行之后可在执行记录中查看
        executeDetailVo.addRequestInfo("Request Host", host);
        executeDetailVo.addRequestInfo("Request Time", System.currentTimeMillis());

        //2 业务逻辑处理，返回json格式
        //2 设置处理之后的响应数据
        ResponseDetailVo responseDetailVo = new ResponseDetailVo();
        responseDetailVo.setResponseStatus(true);

        try {
            Request request = new Request.Builder().url(host + "/v1/devops/system/version").get().build();
            Response response = okHttpClient.newCall(request).execute();
            String responseString = response.body().toString();
            if (response.isSuccessful()) {
                responseDetailVo.setResponseStatus(true);
                //如果是正确返回只支持json object格式，其他类型处理可能会有问题
                responseDetailVo.setResponseBody(JSON.parse(responseString));
            }else{
                responseDetailVo.setResponseStatus(false);
                responseDetailVo.setErrorMessage("request windy version error: " + responseString);
            }

        }catch (Exception e){
            responseDetailVo.setResponseStatus(false);
            responseDetailVo.setErrorMessage(e.toString());
        }

        executeDetailVo.setResponseDetailVo(responseDetailVo);
        return executeDetailVo;
    }


    @Override
    public List<FeatureDefine> scanFeatureDefines() {
        FeatureDefine featureDefine = new FeatureDefine();
        featureDefine.setSource("com.windy.demo.TemplateDemo");
        featureDefine.setMethod("getWindyVersion");
        featureDefine.setDescription("Get Windy console version");
        ParameterDefine parameterDefine = new ParameterDefine();
        parameterDefine.setParamKey("host");
        parameterDefine.setDescription("Windy server host address");
        parameterDefine.setType(ParamValueType.String.name());
        featureDefine.setParams(Collections.singletonList(parameterDefine));
        return Collections.singletonList(featureDefine);
    }
}
```
3. 上传插件
插件开发完成之后将代码打包，然后在模版管理中上传插件，插件上传之后会解析出对应模版信息。

<img width="600" alt="image" src="https://github.com/user-attachments/assets/fc1389a5-7b4c-4bba-ac33-4e9a4dc1da72" />

<br />

<img width="600" alt="image" src="https://github.com/user-attachments/assets/63e43368-db98-4377-9ee8-5ca485bab058" />

在用例中执行之后的结果:


<img width="600" alt="image" src="https://github.com/user-attachments/assets/299f10e6-b379-492a-a4be-1d2e1f8a4ae2" />

### 4.3 用例任务管理
测试用例编写完成之后可以创建一个任务来关联，在用例编写阶段使用的环境可能是开发等非正式环境，但是最终要落地到实际生产环境中。创建任务时可以根据所运行环境的信息维护全局变量，这样统一套用例可在不同的环境中测试运行。

同样测试任务也可集成到流水线中，在每次构建代码之后都执行一次用例任务，确保代码功能的正确性,示例如下:
<img width="600" alt="image" src="https://github.com/user-attachments/assets/369160af-7635-4e56-904d-70ff928762d1" />
