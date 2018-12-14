Mac：IntelliJ IDEA -> Preferences -> Plugins;
Windows：File -> Settings -> Plugins.

标注 1：显示 IntelliJ IDEA 的插件分类， 
All plugins：显示 IntelliJ IDEA 支持的所有插件；
Enabled：显示当前以前启用的插件；
Disabled：显示当前未启用的插件；
Bundled：显示 IntelliJ IDEA 所有自带的插件；
Custom：显示我们自己安装的插件。
1. 标注 2：打钩√表示为已经启用的插件；
1. 标注 3：安装 JetBrains 开发的插件；
1. 标注 4：安装插件仓库提供的插件；
1. 标注 5：安装本地已经下载完的插件。
如上图所示，显示了 IntelliJ IDEA 对插件的良好支持。以阿里巴巴最近新推出的「阿里巴巴代码规范检查插件」为例，在搜索区输入Alibaba，就会显示出相近名称的插件（如果显示No Plugins found，则点击Serach in repositories进行仓库搜索），然后点击Install，即可安装此插件。在此，需要注意的是：插件安装成功后，需要重新启动 IntelliJ IDEA 使插件生效。

常用插件推荐
插件名称	插件介绍	官网地址
Alibaba Java Coding Guidelines	阿里巴巴代码规范检查插件	https://plugins.jetbrains.com/plugin/10046-alibaba-java-coding-guidelines
Key promoter	            快捷键提示插件	https://plugins.jetbrains.com/plugin/4455?pr=idea
Grep Console	            自定义控制台输出格式插件	https://plugins.jetbrains.com/idea/plugin/7125-grep-console
CheckStyle-IDEA	            代码规范检查插件	https://plugins.jetbrains.com/plugin/1065?pr=idea
FindBugs-IDEA	            潜在 Bug 检查	https://plugins.jetbrains.com/plugin/3847?pr=idea
MetricsReloaded	            代码复杂度检查	https://plugins.jetbrains.com/plugin/93?pr=idea
Statistic	            代码统计插件	https://plugins.jetbrains.com/plugin/4509?pr=idea
JRebel Plugin	            热部署插件	https://plugins.jetbrains.com/plugin/?id=4441
CodeGlance	            显示代码地图插件	https://plugins.jetbrains.com/plugin/7275?pr=idea
Markdown Navigator	Markdown 编辑器插件	https://plugins.jetbrains.com/plugin/7896?pr=idea
Eclipse Code Formatter	Eclipse 代码风格格式化插件	https://plugins.jetbrains.com/plugin/6546?pr=idea
Jindent-Source Code Formatter	自定义模板插件	http://plugins.jetbrains.com/plugin/2170?pr=idea
Maven Helper	Maven 辅助插件	https://plugins.jetbrains.com/plugin/7179-maven-helper
Properties to YAML Converter	Properties 转 YAML 格式插件	https://plugins.jetbrains.com/plugin/8000-properties-to-yaml-converter
Git Flow Integration	Git Flow 集成插件	https://plugins.jetbrains.com/plugin/7315-git-flow-integration

JRebel for IntelliJ
一款热部署插件，只要不是修改了项目的配置文件，用它都可以实现热部署。收费的，破解比较麻烦。不过功能确实很强大。算是开发必备神器了。热部署快捷键是control+F9/command+F9。

.ignore
git提交时过滤掉不需要提交的文件，很方便，有些本地文件是不需要提交到Git上的。

CamelCase
将不是驼峰格式的名称，快速转成驼峰格式，安装好后，选中要修改的名称，按快捷键shift+alt+u。

Lombok plugin
开发神器，可以简化你的实体类，让你i不再写get/set方法，还能快速的实现builder模式，以及链式调用方法，总之就是为了简化实体类而生的插件。

Mybatis plugin
可以在mapper接口中和mapper的xml文件中来回跳转，就想接口跳到实现类那样简单。

codehelper.generator
可以让你在创建一个对象并赋值的时候，快速的生成代码，不需要一个一个属性的向里面set,根据new关键字，自动生成掉用set方法的代码，还可以一键填入默认值。

GenAllSetter 特性

在Java方法中, 根据 new 关键词, 为Java Bean 生成所有Setter方法。
按GenAllSetter键两次, 会为Setter方法生成默认值。
可在Intellij Idea中为GenAllSetter设置快捷键。
如何使用:
将光标移动到 new 语句的下一行。
点击主菜单Tools-> Codehelper-> GenAllSetter, 或者按下GenAllSetter快捷键。
GenDaoCode 特性

根据Pojo 文件一键生成 Dao，Service，Xml，Sql文件。

Pojo文件更新后一键更新对应的Sql和mybatis xml文件。

提供insert，insertList，update，select，delete五种方法。

能够批量生成多个Pojo的对应的文件。

自动将pojo的注释添加到对应的Sql文件的注释中。 

丰富的配置，如果没有配置文件，则会使用默认配置。

可以在Intellij Idea中快捷键配置中配置快捷键。

目前支持MySQL + Java，后续会支持更多的DB。

如果喜欢我们的插件，非常感谢您的分享。

GenDaoCode 使用方法

主菜单Tools-> Codehelper-> GenDaoCode 按键便可生成代码。

方法一：点击GenDaoCode，然后根据提示框输入Pojo名字，多个Pojo以 | 分隔。

Codehelper Generator会根据默认配置为您生成代码。

方法二：在工程目录下添加文件名为codehelper.properties的文件。

点击GenDaoCode，Codehelper Generator会根据您的配置文件为您生成代码

Screenshot #16302
 
Screenshot #16302
GsonFormat
一键根据json文本生成java类  非常方便

GenerateAllSetter
一键调用一个对象的所有set方法并且赋予默认值 在对象字段多的时候非常方便，在做项目时，每层都有各自的实体对象需要相互转换，但是考虑BeanUtil.copyProperties()等这些工具的弊端，有些地方就需要手动的赋值时，有这个插件就会很方便，创建完对象后在变量名上面按Alt+Enter就会出来 generate all setter选项。

 

CodeGlance
在编辑区的右侧显示的代码地图。



下面几个是装X神器了（让你的开发工具变得靓丽起来）
Material Theme UI
这是一款主题插件，可以让你的ide的图标变漂亮，配色搭配的很到位，还可以切换不同的颜色，甚至可以自定义颜色。默认的配色就很漂亮了，如果需要修改配色，可以在工具栏中Tools->Material Theme然后修改配色等。

Background image Plus
这是一款可以设置idea背景图片的插件，不但可以设置固体的图片，还可以设置一段时间后随机变化背景图片，以及设置图片的透明度等等。



 

active-power-mode
这是一款让你在编码的时候，整个屏幕都为之颤抖的插件。



Nyan progress bar
这是一个将你idea中的所有的进度条都变成萌新动画的小插件。



Rainbow Brackets
彩虹颜色的括号  看着很舒服 敲代码效率变高



 

总结
好的开发工具可以提高开发效率，所以的能让自己提高效率，把时间节省出来去学习，去提升自己。这些插件只是日常开发当中用到的一些，等到以后再发现了新的好玩的有意思，和提高工作效率的插件，继续分享出来。
