## 1 整体设计

Windy的架构由三个主要部分组成：Console、Master 和 Client。Console服务负责创建和管理所有任务的元数据，Master节点则负责调度任务并将其分发给Client，最终由Client执行任务。值得注意的是，在Client的设计上，Windy提出了"零依赖"的理念，即Client仅依赖JDK，其他任何组件都不需要依赖，这使得Windy可以在任意Linux服务器上直接运行，从而显著提高了Client节点的适配性。整个系统的设计也非常简化，只依赖MySQL作为中间组件，进一步降低了工具的使用复杂度。

架构图如下：

![整体设计](https://github.com/zhijianfree/Windy/blob/master/doc/images/design.png)

在现有的设计中，Console、Master 和 Client 通过注册中心Eureka进行服务发现，这使得系统能够根据业务需求动态调整各模块的实例数量。此外，在UI交互与后端任务执行解耦的架构下，模块实例数量的调整不会对正在运行的业务产生影响，确保系统的高可用性与稳定性。

### 1.1 Console
Console模块负责用户交互逻辑，并根据需求创建和维护功能模块。Windy中所有内容的管理都在Console模块中完成，包括服务、空间、迭代、需求、流水线、测试用例等。Console完成数据加工后，将任务交由Master节点调度。

### 1.2 Master
Master模块负责所有任务的调度。由于Client设计为零依赖中间件（包括MySQL），所以所有任务所需数据需由Master节点组装并传送给Client执行。除了处理来自Console的任务，Master还执行定时任务，如流水线定时触发和任务重建调度。

任务重建用于处理在Master正常调度过程中服务崩溃导致的任务丢失情况。每当Master节点重启或每小时扫描一次时，系统会检查是否存在需要重建的任务，并自动触发重新执行。

### 1.3 Client
Client是Windy中所有任务的实际执行者，所需数据由Master节点提供。Client支持以下任务：
* 流水线执行：自动执行定义好的流水线任务。
* 代码构建：从Git仓库拉取代码并构建产物，支持Java和Go语言。
* 代码部署：根据构建的产物，部署到指定环境，支持Kubernetes和远程SSH部署。
* 人工审批：发布时，在将开发分支合并到主分支之前，通过审批流程控制。
* 触发用例任务：在流水线构建后，执行相关的测试用例以确保代码质量。
* 代码合并：将开发分支合并到主分支。
* 用例任务执行：执行测试集中的单个用例。
* 任务执行：执行负载任务管理中绑定的任务列表。
* API二方包生成：根据服务的API列表生成二方包，供业务方开发使用。当API变更时，可重新生成二方包，保持API与代码的一致性。随着迭代推进，加入审核机制，更好地管理API的质量。

# 基础配置
## 2 初始化系统配置
登录Windy后，按照以下步骤进入系统配置流程：
1. 选择顶部菜单栏"系统管理"
2. 点击"系统配置"菜单
3. 按照下面文档完成初始化

### 2.1 Git配置(**必选项**)
Git配置是为了让Windy具备访问服务代码的权限，因此配置的Git信息需要具备**访问所有服务代码仓库的权限**。
Windy支持以下几种类型的Git服务端，并通过Token方式访问。请注意，全局Git访问信息只能选择其中一种生效。每种类型的配置方法如下：
* Gitlab: 
  * 域名:只需配置Git仓库的访问域名。比如: https://xx.gitlab.com  或内网IP地址:  http://10.xx.xx.xx:8999
  * token: 具备访问所有服务git仓库的token
* Github: 
  * 域名: github配置访问的域名固定为:https://api.github.com
  * 拥有者: 配置GitHub用户账号（该信息也可以在项目的Git地址中找到）。
  * Token: 配置一个具有访问所有服务Git仓库权限的Token。
* Gitea
  * 域名: 配置gitea访问地址
  * 拥有者: 配置Gitea的登录用户账号（该信息也可以在项目的Git地址中找到）。
  * Token: 配置一个具有访问所有服务Git仓库权限的Token
#### git推送配置
Git推送配置用于设置Git服务端的Web Hook功能。一般情况下，Web Hook需要配置一个secret，默认情况下secret为空。您可以点击“生成密钥”按钮来生成secret，**生成后务必点击“提交”保存，否则secret将无法生效**。

Git推送配置是关键功能，后续的需求变更、缺陷状态更新以及流水线的自动执行都依赖Web Hook的触发。

### 2.2 容器镜像仓库配置(可选)
容器镜像仓库是用于代码构建镜像时使用，如果不配置流水线构建代码时不会构建docker镜像，如果团队内不使用docker容器可以不用配置。
镜像仓库配置信息如下:
* 镜像仓库地址: 镜像仓库信息描述了推送的远程仓库信息.
> 比如推送镜像的完整地址如下:

``` registry-xxx.cn-xx.xx.xxxx.com/test_repo/镜像名称:镜像tag ```

> 那么只需要保留镜像地址的前缀部分，预留下镜像名称与镜像tag即可，最终配置的仓库信息如下:

``` registry-xxx.cn-xx.xx.xxxx.com/test_repo/ ```

* 访问镜像仓库的用户：此用户需具备镜像仓库的读写权限，否则无法推送本地构建的镜像。
* 用户密码：配置与访问镜像仓库的用户对应的密码。
### 2.3 构建版本配置(可选)
Windy已预配置Java构建工具JDK 11和Maven 3.8.8。如果没有特别需求可以直接使用，无需调整。

如果需要定制JDK和Maven版本来构建镜像，您可以手动添加对应版本的构建工具。然而，需要注意的是，所添加的构建工具必须在所有Client节点上成功安装。Windy会根据工具安装路径进行检查，若检查失败，则添加失败。


<img width="400" alt="image" src="https://github.com/user-attachments/assets/de4dc872-6e26-4b11-9f28-de573ef5eb86" />


### 2.4 添加服务
在Windy登录后，添加服务的流程如下
1. 选择顶部菜单栏"服务管理"
2. 点击"服务列表"菜单
3. 按照下面文档添加服务

### 2.4.1 配置服务信息
在完成服务配置信息添加后，Windy会根据配置的Git仓库和访问信息进行探测。如果探测成功，服务将被成功添加；如果探测失败，请检查Git信息是否配置正确。
添加服务主要配置以下信息:
* 服务名称: 服务的名称，可以与Git服务名称一致。
* 服务描述：简要描述服务的功能。
* 服务Git地址：配置服务的Git地址，支持REST访问地址，不支持SSH。
* 服务优先级: 当有多个服务时，服务列表会根据优先级排序，默认显示优先级最高的服务。
* 服务配置：配置Git代码使用的构建工具，目前支持Java和Go语言。
* Git配置：如果系统全局已配置Git信息，可忽略此项。此处配置Git信息适用于不在全局Git管理下的服务，可单独配置远程仓库信息。在此配置后，服务构建时Git信息的优先级为：独立Git配置 > 系统Git配置。
* Kubernetes配置：配置服务构建镜像时在Kubernetes中的部署信息，默认使用Deployment方式部署。
  * 工作负载名称: Kubernetes中的Deployment名称。
  * 负载副本数: 服务部署的Pod数量。
  * 文件挂载: 目前支持本地文件挂载
  * 环境变量: Kubernetes中的环境变量配置。
  * 端口映射: 容器与宿主机端口的映射关系。

# 高级配置
## 3 流水线管理
Windy流水线支持集成系统默认的节点操作以及自定义节点，完成代码构建、功能测试、审批、代码合并等任务。流水线分为三种类型：
* 发布流水线：用于功能发布迭代时，将开发分支合并到master分支。
* 定时流水线: 通过配置定时时间，自动在指定时间点执行，适用于每天对已发布功能进行长期稳定性测试。
* 自定义流水线：供日常开发使用，开发者可自由选择和组合节点，完成开发阶段的构建和测试。

### 3.1 流水线创建
流水线创建需要添加节点，其中系统默认的节点有以下几种类型:
* **代码构建** ：该节点是流水线的核心，负责拉取代码并生成构建产物。需要配置“构建文件相对路径”，该路径是相对于项目根目录的路径。例如针对Windy服务，console服务的“构建文件相对路径”为：windy-starter/pom.xml。

<img width="400" alt="image" src="https://github.com/user-attachments/assets/de4dc872-6e26-4b11-9f28-de573ef5eb86" />

* **部署** : 负责将构建好的产物部署到指定环境，环境信息可在系统管理中配置。
* 用例任务: 用于执行自动化测试用例，相关信息请参考用例文档。
* 执行等待：此节点用于在上一个节点执行完成后，等待一段时间再执行下一个节点。例如，部署代码后可以通过“执行等待”节点等待5分钟，确保服务完全准备好后再执行功能自动化测试。
* 人工卡点: 用于发布流水线，通常由服务管理者决定是否合并发布分支，而非由开发人员随意操作。
* 合并代码：在人工卡点通过后，自动将发布分支合并到主干分支。当前通过pull方式进行合并，未来将支持通过pull request方式实现。

#### 流水线如何绑定指定分支？
创建流水线后，选择对应的流水线，并在右上角点击“Git配置”按钮。在下拉框中选择分支并点击“绑定”，即可完成绑定。
#### 开发分支如何进入发布分支?
在自定义流水线的右上角有一个“推送发布”按钮，点击该按钮即可将当前流水线绑定的分支推送到发布流水线，推送之后可以在发布流水线中查看推送的分支信息。

### 3.2 代码变更
Windy系统的核心亮点在于将需求与开发活动紧密关联，而这一切的纽带就是“代码变更”。在创建代码变更时，系统会自动为服务创建一个代码分支，开发者将在该分支上进行代码开发。创建代码变更时，系统强制关联相关的需求与缺陷，并在代码提交后通过Web Hook通知Windy。Windy会根据分支关联的需求和缺陷自动更新其状态，确保状态的实时刷新，从而搭建起需求与研发之间的数字化桥梁。

此外，代码变更分支发布后，系统会自动将需求和缺陷的状态更新为“完成”，避免了因人为疏忽导致需求长时间滞留在需求池中。及时的状态更新有助于更加精准地分析需求与研发的迭代效率。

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
  <groupId>io.github.languyue</groupId>
  <artifactId>windy-plugin</artifactId>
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
