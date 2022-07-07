# 渲染效果对比

> ### 渲染前效果

![FR-before](https://user-images.githubusercontent.com/15855068/161383615-04fd1165-ac92-4337-9a26-933152228e2c.png)

> ### 渲染后效果

![FR-after](https://user-images.githubusercontent.com/15855068/161383627-facce1e5-0c05-42cf-b0bc-dd967ab0ddc6.png)

 ***

# 使用说明 V5.0.0 ```new```<a name="guide"></a>

## 脚本的安装途径

> 1. [Script@Github](https://github.com/F9y4ng/GreasyFork-Scripts/blob/master/Font%20Rendering.user.js)
> 2. [Script@GreasyFork](https://greasyfork.org/scripts/416688)
> 3. [Script@OpenuserJs](https://openuserjs.org/scripts/f9y4ng/Font_Rendering_(Customized)) [namespace专用] ```（注意：namespace专用的脚本名称与“字体渲染（自用脚本）”不一致请勿重复安装）```

## 脚本日志记录（图）

> ##### 脚本调试日志（浏览器按F12打开控制台console界面可看到以下信息）

![console](https://user-images.githubusercontent.com/15855068/161383635-a6d1d8b4-1e31-483f-acee-1f29d6e37e2b.png)

## 脚本错误反馈（图） ```new```

> ##### 如果脚本在运行过程中出现重大异常或错误，程序会自动启动错误反馈功能。希望您能及时将此信息反馈至 [Github(默认)](https://github.com/F9y4ng/GreasyFork-Scripts/issues)

![errorRep](https://user-images.githubusercontent.com/15855068/161383649-971eeefe-bcac-4f28-a5da-b12e003d0778.png)

## 自适应滚动条（图）

> ##### 脚本设置界面的自适应滚动条会在浏览器不能在当前页面完整显示时自动出现，以保证您可以正常操作。

![scrollingbar](https://user-images.githubusercontent.com/15855068/161383659-6e1044c5-f00d-4215-82c1-d7e0ec6813e1.png)

## 脚本菜单（图）（脚本菜单延时载入）

> ### 脚本菜单项 - 点击“字体渲染设置”进入设置界面<a name="hotkey"></a>

> 脚本菜单项新增了键盘快捷键(Alt+字母)操作脚本菜单的配置项。`New`
* 字体渲染设置 → `Alt+P` / `Command+E`
* 排除渲染/重新渲染 → `Alt+X` / `Command+G`
* VIP 高级功能开关 → `Alt+G` / `Command+J`
* 向作者反馈问题或建议 → `Alt+T` / `Command+U`
> ##### 防止多次触发，键盘快捷键每次点击之间有不同时间的间隔要求，多次快速触发快捷键将被忽略。

![menus](https://user-images.githubusercontent.com/15855068/161383682-41863137-fd1c-4c67-8ff8-1ceafe3be436.png)

> ### 脚本菜单项 - 高级核心功能设置

![VIP](https://user-images.githubusercontent.com/15855068/161383695-05547ddb-d178-4ae8-97de-e5730a58515b.png)

> ### 脚本设置界面 [[使用帮助](#configText)] <a name="config"></a>

![settingUI](https://user-images.githubusercontent.com/15855068/174305311-463c62e1-86fe-4776-a261-da28808165be.png)

> ### 脚本设置界面 - 保存与预览 <a name="save"></a> 

> ##### 预览按钮 [[使用说明](#previewText)]

![preview](https://user-images.githubusercontent.com/15855068/161383713-9b99dcc8-26ab-40ce-a568-da63bd524030.png)

> ##### 保存按钮 [[操作预览](#savedate)]

![save](https://user-images.githubusercontent.com/15855068/161383717-2834fafe-4d99-4d96-9f66-d41c4a73325d.png)

> ### 脚本设置中既定的字体表 - 需新增字体，请使用[自定义字体添加功能](#customfont)。

> ##### ```字体的检测是以英文字体名为准，中文字体名作为辅助，所以您想添加新字体，请将字体的中英文名全称和PostScript名称一起提供。```

![insertFonts](https://user-images.githubusercontent.com/15855068/161383729-dc89bfa4-cd1c-4df1-80cb-f5ad819e1041.png)

> ### 脚本设置中关于字体的选择 <a name="setfont"></a> [[使用说明](#setfontText)]

> ##### <b style="color:darkred">通过判断您的系统中是否已安装过既定的字体表中所列举的字体，如果有安装则在列表中显示出来，字体表如下图所示：</b>

![fontSelect](https://user-images.githubusercontent.com/15855068/161383751-e5971f60-2cf7-4082-bc46-6b9d30df9e96.png)

> ### 脚本设置中关于自定义字体的添加 <a name="customfont"></a>

> ##### <b style="color:darkred">自定义字体添加的开关。</b>

![customfont_trigger](https://user-images.githubusercontent.com/15855068/161383756-2ba89f14-3737-40cb-8692-9b3721906100.png)

> ##### <b style="color:darkred">您可以通过此功能向字体表自行添加您需要的新字体，要根据所给出的预设格式添加，请仔细阅读 [[1.1 自定义字体的添加]](#custom) 的说明。</b>

![customfonts](https://user-images.githubusercontent.com/15855068/161383773-33b92664-b44b-4e3a-a23a-414dd8ca17ff.png)

> ### 脚本设置中关于自定义等宽字体的添加 <a name="custommonofont"></a>

> ##### <b style="color:darkred">自定义等宽字体添加的开关。</b>

![自定义等宽字体的添加开关](https://user-images.githubusercontent.com/15855068/177039265-30bbfbab-c8ad-4eb1-a7ec-ecb0f4f454b0.png "自定义等宽字体的添加开关")

> ##### <b style="color:darkred">您可以通过此功能自定义等宽字体添加工具设置你需要的等宽字体，请仔细阅读 [<b style="color:blue">[9.1 自定义等宽字体的添加]</b>](#custommono) 的说明。</b> <i style="color:crimson">`New!`</i>

![自定义等宽字体的添加](https://user-images.githubusercontent.com/15855068/177039274-fa36abff-0f60-415a-af2b-0fbc5acff85a.png "自定义等宽字体的添加")

> ### 脚本设置中关于数据重置 ```new``` <a name="resetconfig"></a> [[使用说明](#resetconfigText)]

![reset](https://user-images.githubusercontent.com/15855068/161383785-6522134b-2013-4e87-a993-6dfa1545ff67.png)

> ### 脚本设置中关于数据备份与还原 ```new``` <a name="backupconfig"></a> [[使用说明](#backupconfigText)]

![backup](https://user-images.githubusercontent.com/15855068/161383790-6e021337-0e93-4d8e-a76c-dc7a023a1b76.png)

> ### 脚本设置中关于数据保存 ```new``` <a name="savedate"></a> [[使用说明](#saveText)]

![savedate](https://user-images.githubusercontent.com/15855068/161383824-8b01908a-c85a-4379-864e-d3016af05711.png)

> ##### <b style="color:darkred">可设置独立网站的个性化数据的管理</b>

![curSavadate](https://user-images.githubusercontent.com/15855068/161383841-dc300583-607b-4fca-95b2-8d52920b93a5.png)

> ##### <b style="color:darkred">网站个性化数据列表的管理</b> <a name="alldate"></a> [[使用说明](#saveText)]

![personalsetting](https://user-images.githubusercontent.com/15855068/161383846-a38e772e-ce28-4d02-ac93-ce5fe7bf0c9a.png)

## 脚本菜单中排除功能的介绍

> ### 将某域名排除禁用字体渲染

![notallow](https://user-images.githubusercontent.com/15855068/161383850-b99fc8bd-d168-4751-8632-ad76a8b2c417.png)

> ### 将排除的域名恢复字体渲染

![allow](https://user-images.githubusercontent.com/15855068/161383855-d9f20986-0d8f-4aa6-b503-ca685e0297da.png)

## 脚本设置界面的介绍 <a name="configText"></a>

### 如 [脚本设置界面](#config) 所示：```阅读介绍时您可以在脚本菜单中打开“字体渲染设置”界面，对比阅读说明体验更好！```

> #### 1. **替换字体的选择**<a name="setfontText"></a>：选择你想要所有网页上显示的字体。列表中罗列的是你的计算机上已经安装过，且在代码字体表中的中文字体，想要使用苹方、思源、鸿蒙等字体，一定要先行安装字体，再配置使用。[[如图所示](#setfont)]
>
> * 首次使用默认微软雅黑字体，之后若没有重新选择字体将自动使用上次正确保存的字体。
> * 输入框输入关键词可以搜索字体表中的字体，支持中文和英文的字体名。
> * 字体的选择尽量精简，即使选择多个字体，也会优先渲染第一个字体，所以多选不如只选一个最喜欢的。
> * 如果字体重写功能被关闭，那么字体替换功能也将被自动禁用，网页字体将采用“网站默认”的字体设置。```new```
> * <b style="color:darkred">每当您的计算机安装了新字体，您需要在高级功能设置中重建字体缓存，才能使新字体立即生效。</b>  ```new```
>
> > #### 1.1 **自定义字体的添加**：自行添加您自己所需要的新字体到字体表。<a name="custom"></a>
> >
> > * 如何打开自定义字体的添加功能？[点击这里查看](#customfont)
> > * 添加格式为 `{ "ch":"中文字体名一", "en":"EN Fontname 1", "ps":"PostScript Name" }`
> > * 每行一组字体数据，<b style="color:red">注意所有参数均需要半角双引号(")包含</b>；
> > * 中文字体名支持中文、日文、韩文、英文，以及数字、半角减号(-)、半角下划线(_)、半角空格( )、@；
> > * 英文字体名支持英文，数字及半角减号(-)、半角下划线(_)、半角空格( )、@；
> > * @ 仅能出现在字体名称前，表示竖向排版文字；
> > * ”ps:“为字体的PostScript名称，可选填写，为使新增字体在全局生效，请提供正确的PostScript名称。
> > * [如何优雅正确地下载及使用更多中文及英文字体？](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/64)
> > * 清空所有数据后保存即为将自定义字体列表初始化；
> > * 添加的字体格式若出现格式错误将被程序自动过滤掉；
> > * 添加的重复字体将在字体表合并时被自动忽略；
> > * <b style="color:teal">自定义字体的保存操作会自动触发字体列表全局缓存的重建，无需额外操作；</b>
> > * <b style="color:indigo">不建议添加过多的自定义字体，以避免因字体检测时间过长而影响页面响应；</b>
>
> ****
>
> #### 2. **字体重写**：通过将页面其他字体重写为你选择的字体，重新进行渲染，打开[ON]可使得所有的网页字体均发生改变，并将部分常用字体替换为您选择的字体

> ##### <b style="color:darkred">注：关闭字体重写将自动禁用字体替换。</b>

> ****
>
> #### 3. **字体平滑**：字体平滑选项控制的是页面上字体的边缘平滑度，打开[ON]状态会使字体更加自然圆滑。关闭[OFF]状态会使字体边缘更加锐利，Win10下字体会因为系统渲染问题而发虚

> ****
>
> #### 4. **字体比例缩放** `new`：字体缩放，控制页面字体等比例缩放，以解决某些字体正常显示过小的情况。建议Firefox浏览器的用户因内核限制，请谨慎使用该功能。

> ##### <b style="color:darkred">注：字体缩放的范围为0.800~1.500，设置为1.000，则表示关闭字体缩放。</b>

> ****
>
> #### 5. **字体描边尺寸**：字体描边使字体实现外部描边的效果，字体会以更大的字重的展现，字体描边颜色取自原字体颜色本身。不同的显示器，需要你手动调整到适合自己的参数。
> > #### 5.1 **粗体修正**：针对工具型网站（如在线文档、在线编辑器、在线IDE等）增添了“文字粗体附加描边时样式错误的修正开关”，将脚本原始自动修正样式错误变更为手动修正控制，以防止脚本冲突。
> ##### <b style="color:darkred">注：字体描边的范围为0.000~1.000，设置为0，则表示关闭字体描边。</b>

> ****
>
> #### 6. **字体阴影尺寸**：字体阴影使页面上的字体显示更加清晰，新版本已修正了因多重阴影造成字体模糊的问题。根据你的需求，自行调整阴影大小

> ##### <b style="color:darkred">注：字体阴影的范围为0.00~8.00，设置为0，则表示关闭字体阴影。</b>

> ****
>
> #### 7. **字体阴影颜色**：字体阴影颜色一般情况下以淡灰色或深灰色作为基色，会使网页上的字体显示的更加清晰。输入框支持以下颜色格式，在你输入后由程序自动转化为HEXA格式显示，但颜色值与你填写的保持一致

> > **字体阴影颜色支持的格式**_（不论何种格式，都严格遵循颜色语法。若输入错误，阴影颜色会自动恢复为刚刚正确显示的颜色。）_
> >
> > * **HEX**: ```#CECECE```, ```#BA7```, ```#f9abc3```, ```#f3a``` _（请大小写一致）_
> > * **RGB**:  ```rgb(124,124,124)```
> > * **RGBA**: ```rgba(124,124,124,0.3)```
> > * **_当前颜色_**: ```currentcolor``` 或 ```#FFFFFF``` 或 ```#fff``` 或 ```rgb(255,255,255)``` 或 ```rgba(255,255,255,1)```
> >
> ##### <b style="color:darkred">注：代码默认将所有定义为纯白色的颜色代码均表示为currentcolor，即当前字体颜色。</b>
>
> ****

> #### 8. **需要渲染的网页元素**：这里所填写的是需要渲染的网页元素，默认为排除大多数网站常用的特殊CSS样式后需要渲染的页面元素。默认为只读，双击文本域解锁编辑。若需新增样式请继续在代码之后进行添加，填写格式如下所示，遵循CSS语法：
> >
> > * ```:not(.fa)``` 　 _注：.fa为网页代码中标签的class值。_
> > * ```:not([class*="fa"])```　 _注：网页代码中包含fa字符的class值，具体CSS用法请自行学习。_
>
> ##### <b style="color:darkred">注：该区域为重要参数，如果您对CSS不熟悉，请勿轻易修改其中的代码，以避免造成渲染失效。如失效请重置。</b>
>
> ****
>
> #### 9. **排除渲染的HTML标签**：这里所填写的HTML标签将不会进行字体描边、字体阴影的效果渲染。若需继续添加要排除的标签，请使用半角逗号(,)进行分割，填写格式如下所示，遵循CSS语法
>>
>> * 要过滤页面所有样式中包含nav的HTML标签的代码为　```*[class*="nav"]```
>> * 要过滤页面ID为here的DIV标签的代码为　```div[id="here"]```
>
> ##### <b style="color:darkred">注：该区域的填写需要CSS知识，任何您不想被渲染的网页部分都可以通过标签、样式或标签+属性的方式进行复杂过滤。如过滤造成混乱请重置。</b>
>
> <a name="custommono"></a>
>> #### 9.1 **自定义等宽字体的添加**：双击『**排除渲染的HTML标签**』右边的🔔可打开自定义等宽字体的添加工具。
>> * 首先，在您的计算机系统中安装您所要使用的英文等宽字体;
>> * 然后将英文等宽字体名称按您需要的渲染顺序进行填写；
>> * 使用单引号将字体名称包括，字体名称之间请以半角逗号分隔。例如：`'Source Code Pro','Mono','Monaco'` [[如图所示](#custommonofont)]
>>
> ##### <b style="color:darkred">注：如需使用自定义等宽字体，请勿清除『**排除渲染的HTML标签**』该文本域中相关的关键代码：`pre,pre *,code,code *`</b>
>
> ****
>
> #### 10. **重置**：<a name="resetconfigText"></a>```new``` 重置按钮，将脚本设置中所有参数将被还原为程序初始状态，该操作需要手动保存。一般是在您错误配置参数且造成无法挽回的情况下才进行重置参数的操作。**替换按钮**，是将当前配置的数据恢复为上一次正确保存的参数值，该操作会自动恢复预览。[[如图所示](#resetconfig)]

> ##### <b style="color:darkred">注：个性化网站设置管理请在保存按钮中按文字提示进行操作。</b>

> ****
>
> #### 11. **备份**：<a name="backupconfigText"></a>```new``` 备份按钮，用于备份本地的配置数据，可实现跨浏览器、跨设备的数据共享。导出的备份文件格式为 ```backup.*.sqlitedb``` ，其中* = 备份的日期时间和浏览器名称。备份会导出并自动下载备份文件。需要还原时，先点击🔎```[点击这里载入*.sqlitedb备份文件]``` 来载入本地的备份文件，再点击还原按钮进行还原操作。[[如图所示](#backupconfig)]

> ##### <b style="color:darkred">注：备份功能默认开启，如不需要此功能，可通过高级功能设置来关闭。</b>

> ****
>
> #### 12. **保存**：<a name="saveText"></a>```new``` 保存按钮，用于配置数据的保存，新版保存功能分为全局数据保存（全局默认）和当前网站的数据保存（个性化）。个性化设置优先于全局设置进行渲染，对当前网站的个性化数据的管理可直接删除或覆盖保存。[```[全部数据列表]```](#alldate) 中是您所有的个性化网站数据列表，用于删除您不再需要的网站个性化数据。[[如图所示](#save)]

> ##### <b style="color:darkred">注：个性化数据总量的最高值为100条，过多的个性化数据会影响脚本执行效率，进而影响网页的正常访问。如果你的计算机性能强悍，可通过高级功能设置来修改最高值。</b>
>
> > #### 12.1 **保存预览**：<a name="previewText"></a>```new``` 预览按钮，用于在保存数据前预览字体渲染效果，可随时调整参数至满意后再保存，此过程无需刷新页面即可实时预览渲染效果。该功能默认关闭，需要在高级功能设置中打开。[[如图所示](#save)]
>
> ****
>
> #### 13. **配置页面中的🔔**：对应操作的提示，通过鼠标单击而显示，如果您不知如何操作或想了解该项操作的功能，每次重大版本更新后，还请仔细阅读🔔中的内容

> ****
>
> #### 14. **页面顶端旋转的问号**：帮助按钮，点击打开本帮助页面