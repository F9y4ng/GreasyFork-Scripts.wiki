# Introduction　　[ [中文](字体渲染（自用脚本）) | English ]
Without MacType, improve browser displaying more textured. "Microsoft Yahei" is used by default. For browser displaying, the script provides advanced features such as font rewriting, smoothing, scaling, stroke, shadow, special style elements, custom monospaced, etc. It can configure by "click Script Manager icon" or "use hotkeys" to call out the setup. The script is already compatible with major browsers and userscript managers, also commonly used Greasemonkey scripts and browser extensions.

🧶**Useful Links:**

* [How to correctly set font rendering parameters for different monitors and browsers?](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/160) (Chinese)
* [How to download and use more Chinese and English fonts correctly?](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/64) (Chinese)
* [How to set English fonts and Chinese fonts separately?](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/83) (Chinese)
* [Share some Chinese fonts in the font list for your own use.](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/46) (Chinese)
* [The settings for correcting individual website style errors are shared for your own use.](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/42) (Chinese)
* [The definition of "mono-width English font" and how to customize mono-width fonts?](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/74) (Chinese)

# Comparison of rendering effects
![Exmaple_en](https://github.com/F9y4ng/GreasyFork-Scripts/assets/15855068/9632354e-1c7a-4f10-a197-2e7337f0d5ca)
The renderings are for reference only, the image size is 500KB, please wait patiently...

 ***

# Instructions for use V6.0<a name="guide"></a>
## How to install the script
1. [Github Gist](https://gist.github.com/66f870cb18cddda4af7f3c555c86acdc.git)
2. [Script@Github](https://github.com/F9y4ng/GreasyFork-Scripts/blob/master/Font%20Rendering.user.js)
3. [Script@GreasyFork](https://greasyfork.org/scripts/416688)
4. [Script@OpenuserJs](https://openuserjs.org/scripts/f9y4ng/Font_Rendering_(Customized)) [FOR NAMESPACE] (If you install from other source, Please don't install this again.)

## Script logging (picture)
Script debugging log (press F12 on the browser to open the console interface to see the following information)

![console](https://user-images.githubusercontent.com/15855068/230585664-9f678f1e-bb13-4e3b-919c-1fc55292a80e.png)

## Script error feedback (picture)
If a major exception or error occurs during the running of the script, the program will automatically activate the error feedback function.

![Script error feedback](https://user-images.githubusercontent.com/15855068/218945246-57640561-bea9-4ab7-acd2-e03604aef560.png)

## Adaptive scroll bar (picture)
The adaptive scroll bar in the script setting interface will automatically appear when the browser cannot fully display the current page.

![Adaptive scroll bar](https://user-images.githubusercontent.com/15855068/161383659-6e1044c5-f00d-4215-82c1-d7e0ec6813e1.png)

## Script menu (picture)
In order to ensure the accuracy of local font detection, the script uses delayed loading to open the menu when manually opening the script menu. (i.e. triggered when all third-party fonts are loaded or within the timeout period)
### Extended script menu<a name="hotkey"></a>

![Script menu](https://user-images.githubusercontent.com/15855068/218489013-57215aa2-46eb-493c-8754-92ea1e4e0dc5.png)
![Script menu2](https://user-images.githubusercontent.com/15855068/218489043-1aee7569-6ecb-4ff0-aa07-e6e1c0ded062.png)

**The script menu item has a new keyboard shortcut (function key + letter) configuration item to operate the script menu.**

|Scripting Shortcuts|Windows|Linux/Unix|MacOS|
|:-|:-:|:-:|:-:|
|Font Rendering Settings|`Alt+P`|`Alt+P`|`Option+P`|
|Exclude/Re-rendering|`Alt+X`|`Alt+X`|`Option+X`|
|Advanced Core Settings|`Alt+G`|`Alt+G`|`Option+G`|
|Feedback to Author|`Alt+T`|`Alt+T`|`Option+T`|

Prevent multiple triggers, keyboard shortcuts have different time intervals required between each click, multiple quick triggers of shortcuts will be ignored.

### Advanced Core Settings
![VIP](https://user-images.githubusercontent.com/15855068/211140821-497ea6f1-58bc-4311-9f91-44f40bd8898a.png)
![VIP2](https://user-images.githubusercontent.com/15855068/211140825-e171a704-183c-4769-a1aa-92a0123aed73.png)

### Font Rendering Settings Interface<a name="config"></a>
To preview the complete Font Rendering Settings screen, you can view the [usage help](#configText) for all features.

![settingUI](https://user-images.githubusercontent.com/15855068/236115831-c79b6100-5631-4924-8162-0438312ccc40.png)

### Customized font rewrite data
If you need to reset the font rewrite rules, please visit [here](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/267#discussion-5692372) for instructions.

![fontoverwrite](https://github.com/F9y4ng/GreasyFork-Scripts/assets/15855068/ee8753b6-1572-4591-bef6-f19743d807ea)

![fontrewritezone](https://github.com/F9y4ng/GreasyFork-Scripts/assets/15855068/72ae5d51-043c-4122-8dc3-c34ccc24518b)

### Customized site scaling settings data
If you need to reset the corrected data rules for site scaling, please visit [here](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/267#discussioncomment-7161615) for instructions.

![fontscaleset](https://github.com/F9y4ng/GreasyFork-Scripts/assets/15855068/e0cf537e-d520-41af-b919-414a3e00234d)

![fontscalesetzone](https://github.com/F9y4ng/GreasyFork-Scripts/assets/15855068/ff6e6447-40da-4924-9c31-f33d37b2080f)

### Settings screen (save and preview)<a name="save"></a> 
**Preview button** [[Usage Guidelines](#previewText)]

![preview](https://user-images.githubusercontent.com/15855068/161383713-9b99dcc8-26ab-40ce-a568-da63bd524030.png)

**Save button** [[Operation Preview](#savedate)]

![save](https://user-images.githubusercontent.com/15855068/161383717-2834fafe-4d99-4d96-9f66-d41c4a73325d.png)

### Built-in font library
* If you need to add a new custom font, use the [Custom Font Add Function](#customfont) to add the font into the font table.
* The script's fonts are detected by English font names, supplemented by Chinese font names, but both English and Chinese font names must be provided.
* The Postscript Name is optional in the font list, but it is recommended that you provide the Postscript Name of the font if possible.

![insertFonts](https://user-images.githubusercontent.com/15855068/218497515-199dec10-176d-4352-858a-361ed97184af.png)

### Custom font selection<a name="setfont"></a>
By judging whether the fonts listed in the established font table have been installed in your system, if they are installed, they will be displayed in the list. The font table is as shown below:

![Custom font selection](https://user-images.githubusercontent.com/15855068/161383751-e5971f60-2cf7-4082-bc46-6b9d30df9e96.png)

### Custom font library<a name="customfont"></a>
Turn on custom fonts [[Selection of personalized fonts and how to use custom fonts](#setfontText)]

![Turn on custom fonts](https://user-images.githubusercontent.com/15855068/161383756-2ba89f14-3737-40cb-8692-9b3721906100.png)

You can use this function to add the new fonts you need to the font table. To add them according to the given preset format, please read the instructions of [[1.1 Adding custom fonts]](#custom) carefully.

![Adding custom fonts](https://user-images.githubusercontent.com/15855068/161383773-33b92664-b44b-4e3a-a23a-414dd8ca17ff.png)

### Custom monospaced font<a name="custommonofont"></a>
Enable custom monospaced fonts

![Enable custom monospaced fonts](https://user-images.githubusercontent.com/15855068/177039265-30bbfbab-c8ad-4eb1-a7ec-ecb0f4f454b0.png "Enable custom monospaced fonts")

You can use this function to add a custom monospaced font to set the monospaced font you need. Please read carefully [<b style="color:blue">[9.1 Adding a custom monospaced font]</b>](#custommono).

![Addition of custom monospaced fonts - off by default](https://user-images.githubusercontent.com/15855068/236116194-217972b1-df94-46f2-a406-e74340f24b0b.png)
![Adding custom monospaced fonts](https://user-images.githubusercontent.com/15855068/236116198-fb2c9e02-bb64-4424-9ab0-8d073e6e8701.png)

### Data reset<a name="resetconfig"></a> 
[[View instructions for data reset](#resetconfigText)]

![Data reset](https://user-images.githubusercontent.com/15855068/161383785-6522134b-2013-4e87-a993-6dfa1545ff67.png)

### Backup and restore<a name="backupconfig"></a>
[[View backup and restore instructions](#backupconfigText)]

![Backup and restore](https://user-images.githubusercontent.com/15855068/161383790-6e021337-0e93-4d8e-a76c-dc7a023a1b76.png)

### Data storage<a name="savedate"></a>
[[View instructions for saving data](#saveText)]

![Data storage](https://user-images.githubusercontent.com/15855068/161383824-8b01908a-c85a-4379-864e-d3016af05711.png)

Management of personalized data that can be set up for independent websites

![curSavadate](https://user-images.githubusercontent.com/15855068/161383841-dc300583-607b-4fca-95b2-8d52920b93a5.png)

Management of website personalized data list<a name="alldate"></a> [[Function introduction](#saveText)]

![personalsetting](https://user-images.githubusercontent.com/15855068/236116333-57ba7ca5-2028-42c8-9bd7-192781ce1a52.png)

## Introduction to the function of excluding rendering
### Disable font rendering for a domain name
![exclude](https://user-images.githubusercontent.com/15855068/236116465-f8f14852-a6a6-40be-bdf6-cb921563a75c.png)
![notallow](https://user-images.githubusercontent.com/15855068/161383850-b99fc8bd-d168-4751-8632-ad76a8b2c417.png)
### Restore font rendering for a domain name
![include](https://user-images.githubusercontent.com/15855068/236116472-349a0cfe-f4b7-4520-b364-a6c999773f05.png)
![allow](https://user-images.githubusercontent.com/15855068/161383855-d9f20986-0d8f-4aa6-b503-ca685e0297da.png)
### Customize sites that disable font rendering
The following is an example of resuming rendering under pan-domain name rules and editing the exclusion list [[Instructions](#panDomain)]

![manageExclude](https://user-images.githubusercontent.com/15855068/236116478-65506c28-a3e4-4e47-839e-f246c71f5c95.png)
![includePan](https://user-images.githubusercontent.com/15855068/236116476-4e121e03-2620-46e2-a147-6f4f93dc4838.png)

 ***

## 字体渲染设置的功能文字说明<a name="configText"></a>
如 [脚本设置界面](#config) 所示：```阅读介绍时您可以在脚本菜单中打开“字体渲染设置”界面，对比阅读说明体验更好！```

### 1. 个性字体的选择<a name="setfontText"></a>
选择你想要所有网页上显示的字体。列表中罗列的是你的计算机上已经安装过，且在代码字体表中的中文字体，想要使用苹方、思源、鸿蒙等字体，一定要先行安装字体，再配置使用。[[如图所示](#setfont)]
* 首次使用默认微软雅黑字体，之后若没有重新选择字体将自动使用上次正确保存的字体。
* 输入框输入关键词可以搜索字体表中的字体，支持中文和英文的字体名。
* 字体的选择尽量精简，即使选择多个字体，也会优先渲染第一个字体，所以多选不如只选一个最喜欢的。
* 如果字体重写功能被关闭，那么字体替换功能也将被自动禁用，网页字体将采用“网站默认”的字体设置。
* <b style="color:darkred">每当您的计算机安装了新字体，您需要在高级功能设置中重建字体缓存，才能使新字体立即生效。</b>

> #### 自定义字体的添加<a name="custom"></a>
> 自行添加您自己所需要的新字体到字体表。
>
> * 如何打开自定义字体的添加功能？[点击这里查看](#customfont)
> * 添加格式为 `{ "ch":"中文字体名一", "en":"EN Fontname 1", "ps":"PostScript Name" }`
> * 每行一组字体数据，<b style="color:red">注意所有参数均需要半角双引号(")包含</b>；
> * 中文字体名支持中文、日文、韩文、英文，以及数字、半角减号(-)、半角下划线(_)、半角空格( )、@；
> * 英文字体名支持英文，数字及半角减号(-)、半角下划线(_)、半角空格( )、@；
> * @ 仅能出现在字体名称前，表示竖向排版文字；
> * ”ps:“为字体的PostScript名称，可选填写，为使新增字体在全局生效，请提供正确的PostScript名称。
> * [如何优雅正确地下载及使用更多中文及英文字体？](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/64)
> * 清空所有数据后保存即为将自定义字体列表初始化；
> * 添加的字体格式若出现格式错误将被程序自动过滤掉；
> * 添加的重复字体将在字体表合并时被自动忽略；
> * <b style="color:teal">自定义字体的保存操作会自动触发字体列表全局缓存的重建，无需额外操作；</b>
> * <b style="color:indigo">不建议添加过多的自定义字体，以避免因字体检测时间过长而影响页面响应；</b>

***

### 2. 字体重写
通过将页面其他字体重写为你选择的字体，重新进行渲染，打开[ON]可使得所有的网页字体均发生改变，并将部分常用字体替换为您选择的字体
> 注：关闭字体重写将自动禁用个性字体的选择功能。（即：使用网站默认的字体设定）

***

### 3. 字体平滑
字体平滑选项控制的是页面上字体的边缘平滑度，打开[ON]状态会使字体更加自然圆滑。关闭[OFF]状态会使字体边缘更加锐利，Win10下字体会因为系统渲染问题而发虚

***

### 4. 字体比例缩放（实验性）
字体缩放，控制页面字体等比例缩放，以解决某些字体正常显示过小的情况。Firefox浏览器的用户注意：因GECKO内核限制脚本缩放会造成很多不可修复的问题，建议谨慎使用该功能。

**视口修正**：如果您发现某些站点出现整体的样式错误的情况（此时查看console控制台会发现有报错），请尝试关闭该功能。
> 注：字体缩放的范围为0.800~1.500，设置为1.000，则表示关闭字体缩放。

***

### 5. 字体描边尺寸
字体描边使字体实现外部描边的效果，字体会以更大的字重的展现，字体描边颜色取自原字体颜色本身。不同的显示器，需要你手动调整到适合自己的参数。

**粗体修正**：如果您发现某些站点出现页面卡顿、锁死或高CPU占用的情况，请尝试关闭该功能。
> 注：字体描边的范围为0.000~1.000，设置为0，则表示关闭字体描边。

***

### 6. 字体阴影尺寸
阴影使页面上的字体显示更加清晰，新版本已修正了因多重阴影造成字体模糊的问题。根据你的需求，自行调整阴影大小

> 注：字体阴影的范围为0.00~4.00，设置为0，则表示关闭字体阴影。

***

### 7. 字体阴影颜色
字体阴影颜色一般情况下以淡灰色或深灰色作为基色，会使网页上的字体显示的更加清晰。输入框支持以下颜色格式，在你输入后由程序自动转化为HEXA格式显示，但颜色值与你填写的保持一致。

**字体阴影颜色支持的格式**_（不论何种格式，都严格遵循颜色语法。若输入错误，阴影颜色会自动恢复为刚刚正确显示的颜色。）_

* **HEX**: ```#CECECE```, ```#BA7```, ```#f9abc3```, ```#f3a``` _（请大小写一致）_
* **HEXA**: ```#aabbccdd```, ```#BABABA0D``` _（请大小写一致）_
* **RGB**:  ```rgb(124,124,124)```
* **RGBA**: ```rgba(124,124,124,0.3)```
* **_当前颜色_**: ```currentcolor``` 或 ```#FFFFFF``` 或 ```#fff``` 或 ```rgb(255,255,255)``` 或 ```rgba(255,255,255,1)```

> 注：代码默认将所有定义为纯白色的颜色代码均表示为currentcolor，即当前字体颜色。

***

### 8. 需要渲染的网页元素
这里所填写的是需要渲染的网页元素，默认为排除大多数网站常用的特殊CSS样式后需要渲染的页面元素。默认为只读，双击文本域解锁编辑。若需新增样式请继续在代码之后进行添加，填写格式如下所示，遵循CSS语法：

* `:not(.fa)` 　 _注：.fa为网页代码中标签的class值。_
* `:not([class*="fa"])` _注：网页代码中包含fa字符的class值。_
* 排除渲染的追加`:not(样式选择器)`，增加需渲染的追加`,新样式选择器`，更多CSS语法知识请自行学习。

> 注：该区域为重要参数，如果您对CSS不熟悉，请勿轻易修改其中的代码，以避免造成渲染失效。如失效请通过**重置按钮**初始化数据。

***

### 9. 排除渲染的HTML标签
这里所填写的HTML标签将不会进行字体描边、字体阴影的效果渲染。若需继续添加要排除的标签，请使用半角逗号(,)进行分割，填写格式如下所示，遵循CSS语法

* 要过滤页面所有样式中包含nav的HTML标签的代码为　```[class*="nav"]```
* 要过滤页面ID为here的DIV标签的代码为　```div[id="here"]```

> 注：该区域的填写需要CSS知识，任何您不想被渲染的网页部分都可以通过标签、样式或标签+属性的方式进行复杂过滤。如过滤造成混乱请重置。

> #### 自定义等宽字体的添加<a name="custommono"></a>
> 双击『**排除渲染的HTML标签**』右边的🔔可打开自定义等宽字体的添加工具。
> 
> > **自定义等宽字体根域及元素选择器的添加**
> > * 该文本域可定义你需要在个别站点中的某些元素重新渲染等宽字体。
> > * 每一行填写一个等宽字体应用的站点根域及元素选择规则。
> > * 格式如：@站点根域##元素选择器1,元素选择器2,……
> > ```js
> > @github.com##[class~='blob-code'] *
> > @github.dev##.example,#abc,div:not(.test)
> > @github.io###test:not([class*='test'])
> > ```
> > **自定义等宽字体根域及元素选择器的添加**
> > * 首先，在您的计算机系统中安装您所要使用的英文等宽字体;
> > * 然后将英文等宽字体名称按您需要的渲染顺序进行填写；
> > * 使用单引号将字体名称包括，字体名称之间请以半角逗号分隔。例如：`'Source Code Pro','Mono','Monaco'` [[如图所示](#custommonofont)]
>

**注：如需使用自定义等宽字体，请谨慎删除『**排除渲染的HTML标签**』该文本域中相关的关键代码：**`pre,pre *,code,code *`

***

### 10. 重置按钮
<a name="resetconfigText">重置按钮</a>，将脚本设置中所有参数将被还原为程序初始状态，该操作需要手动保存。一般是在您错误配置参数且造成无法挽回的情况下才进行重置参数的操作。**恢复按钮**，是将当前配置的数据恢复为上一次正确保存的参数值，该操作会自动恢复预览。[[如图所示](#resetconfig)]
> 注：个性化网站设置管理请在保存按钮中按文字提示进行操作。

***

### 11.备份按钮
<a name="backupconfigText">备份按钮</a>，用于备份本地的配置数据，可实现跨浏览器、跨设备的数据共享。导出的备份文件格式为 ```backup.*.sqlitedb``` ，其中* = 备份的日期时间和浏览器名称。备份会导出并自动下载备份文件。需要还原时，先点击🔎```[点击这里载入*.sqlitedb备份文件]``` 来载入本地的备份文件，再点击还原按钮进行还原操作。[[如图所示](#backupconfig)]
> 注：备份功能默认开启，如不需要此功能，可通过高级功能设置来关闭。

***

### 12. 保存按钮
<a name="saveText">保存按钮</a>，用于配置数据的保存，新版保存功能分为全局数据保存（全局默认）和当前网站的数据保存（个性化）。个性化设置优先于全局设置进行渲染，对当前网站的个性化数据的管理可直接删除或覆盖保存。[```[全部数据列表]```](#alldate) 中是您所有的个性化网站数据列表，用于删除您不再需要的网站个性化数据。[[如图所示](#save)]
> 注：个性化数据总量的最高值为100条，过多的个性化数据会影响脚本执行效率，进而影响网页的正常访问。如果你的计算机性能强悍，可通过高级功能设置来修改最高值。

> #### 预览按钮
> <a name="previewText">预览按钮</a>，用于在保存数据前预览字体渲染效果，可随时调整参数至满意后再保存，此过程无需刷新页面即可实时预览渲染效果。该功能默认关闭，需要在高级功能设置中打开。[[如图所示](#save)]

***

### 13. 配置页面中的🔔
对应操作的提示，通过鼠标单击而显示，如果您不知如何操作或想了解该项操作的功能，每次重大版本更新后，还请仔细阅读🔔中的内容。

***

### 14. 自定义排除站点的设置<a name="panDomain"></a>
自定义排除站点支持正确的域名格式及泛域名格式，以下主要介绍泛域名的使用方法：

1. 程序支持首位为`*`的泛域名，如`*.google.com`，其包含了所有`google.com`的二级域名，但不包含`google.com`；
2. 需注意的是：`*.google.com`包含`a.google.com`, `wvw.google.com`，但不包含`a.b.google.com`；
3. 在一般使用场景下并不建议使用泛域名，以防造成该根域下的子域名全部被排除。

***

### 15. 页面顶端旋转的问号
帮助按钮，点击打开脚本使用帮助页面。