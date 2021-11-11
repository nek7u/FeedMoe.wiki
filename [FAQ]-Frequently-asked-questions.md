[![Windows](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/misc/badge-windows10-11.svg)](#) [![Rainmeter](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/misc/badge-rainmeter43gt.svg)](https://www.rainmeter.net/) [![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/misc/badge-unscalableskin.svg)](#) [![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/misc/badge-rss.svg)](https://en.wikipedia.org/wiki/RSS)  
　  

* [🌏 General](#-general)  
* [📝 Customizing, Modifying](#-customizing-modifying)  
* [💦 Troubleshooting](#-troubleshooting)  
* [💡 Features](#-features)  

　  
## 🌏 General

**Q: What is the FeedMoe?**  
**A:** FeedMoe is a [Rainmeter](http://www.rainmeter.net/) [skin](https://docs.rainmeter.net/manual/getting-started/#WhatIsASkin) for [RSS](https://en.wikipedia.org/wiki/RSS) feeds. It loads an [RSS](https://en.wikipedia.org/wiki/RSS) feed or an [Atom](https://en.wikipedia.org/wiki/Atom_(Web_standard)) feed. You can read the articles in a web browser by clicking the topic title.  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/faq/faq02.png)  

**Q: Where can I download the latest FeedMoe skin package?**  
**A:** You can download from [![GitHub release (latest by date including pre-releases)](https://img.shields.io/github/v/release/nek7u/FeedMoe?include_prereleases&label=FeedMoe&style=social)](https://github.com/nek7u/FeedMoe/wiki#download)  
<!--
**Q: Nothing happen with double-clicking the `FeedMoe_XXXX.rmskin`**  
**A:** something  
-->
**Q: I have installed `FeedMoe_XXXX.rmskin` but nothing is showing up. How to load a FeedMoe skin?**  
**A:** See [wiki](https://github.com/nek7u/FeedMoe/wiki/[HowTo]-Install-and-Loading-a-skin#loading-a-feedmoe-skin)  

**Q: I have a question, feature request about the FeedMoe skin.**  
**A:** You can post a question on the [Rainmeter Forum](https://forum.rainmeter.net/viewtopic.php?t=33918) or [GitHub Issues](https://github.com/nek7u/FeedMoe/issues). You will need to register the site.  

　
## 📝 Customizing, Modifying

<details><summary>File tree of a FeedMoe skin</summary>

```cmd
Rainmeter\Skins\FeedMoe
│
├─@ContextMenus
│      Appearance.BulletSymbol.ini
│      Appearance.CornersRadius.ini
│      Appearance.ini
│      Appearance.LineSpacing.ini
│      Appearance.Transparency.ini
│      Feed.ini
│      Feed.UpdateInterval.ini
│      Fonts.FontName.ini
│      Fonts.FontSize.ini
│      Fonts.FontWeight.ini
│      Fonts.ini
│      MaxItems.ini
│      SkinWidth.ini
│      
├─@Resources
│  │  FeedMoe.RSS1.inc
│  │  FeedMoe.RSS2.inc
│  │  Rainmeter.inc
│  │  Script.RSS1.lua
│  │  Script.RSS2.lua
│  │  Variables.inc
│  │  
│  ├─Documents
│  │      About.txt
│  │      FeedReader.dll.txt
│  │      XmlParser.dll.txt
│  │      
│  ├─Images
│  │      camera.png
│  │      image.png
│  │      refresh.png
│  │      unfold_more.png
│  │      
│  └─Languages
│          en-US.inc
│          ja-JP.inc
│          
├─Info_Lifehacker\Skin.ini
│      
├─Info_NationalGeographic@YouTube\Skin.ini
│      
├─Info_reddit\Skin.ini
│      
├─News_Google.CN\Skin.ini
│      
├─News_Google.JP\Skin.ini
│      
├─News_Google.US\Skin.ini
│      
├─News_NHK.JP\Skin.ini
│      
├─News_Yahoo!JP\Skin.ini
│      
├─News_Yahoo!US\Skin.ini
│      
└─SNS_NASA@Twitter\Skin.ini
```
</details>

**Q: How to change the font name, size, etc...**  
**A:** Just **right-click** the skin, you will see the context menus for the skin **settings**. See also [wiki](https://github.com/nek7u/FeedMoe/wiki/[HowTo]-Usage-of-a-skin)  

**Q: How to make the skin background transparent?**  
**A:** **Right-click** the skin, then **click** the **Appearance** > **Transparency** > **100%**.  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/faq/faq01.png)  

**Q: How to create a skin for my RSS feed?**  
**A:** See [wiki](https://github.com/nek7u/FeedMoe/wiki/[HowTo]-Creating-a-skin-for-your-feed)  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/faq/faq02.png)  

> :bulb: `Skin.ini`, `.inc` files are encoded as `UTF-16 LE BOM`  

**Q: What is the minimum definition required to use the skin?**  
**A:** Modify the `[Variables]` section of the `Skin.ini` then <kbd>Refresh</kbd> the skin.  
```ini
FEED_URL=https://www.example.com/rss
ITEM_LINK_SUBSTITUTE=
```  
> 📝 `Rainmeter\Skins\FeedMoe\{something}\Skin.ini`  

**Q: What is this code doing in the `Skin.ini`?**
```ini
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?example\.com/).+)":""
```  
**A:** It is verifying the link address.   
```xml
<!-- a part of xml file: RSS 2.0 feed -->
  <item>
    <title>Entry 2</title>
    <link>https://www.example.com/blog/post/2</link>
  </item>
  <item>
    <title>Entry 1</title>
    <link>https://www.example.com/blog/post/1</link>
  </item>
``` 
Each `<item>` (topic) have a `<title>` and `<link>` elements in the RSS feed.  
While loading, if the `<link>` does not match `https://something.example.com/`, then the `<item>` (topic) will not be displayed. This is for security purposes.  
> :bulb: If the `title` or `link` value is empty by substituting, the FeedMoe skin does not display the `item`.  
```ini
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?example\.com/).+)":""
```  
The value `example.com` is modifyed to `example\.com`, `.` needs to be escaped with `\` as a regular expression.  

**Q: How to deal with a `Keyword filtering`?**  
**A:** See [wiki](https://github.com/nek7u/FeedMoe/wiki/[Guide]-Keyword-filtering)    
```ini
ITEM_TITLE_SUBSTITUTE="pattern":"replacement"
```  

**Q: How to use a font in my computer that doesn't be listed on the skin context menu?**  
**A:** You can change the menu items of the font settings.  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/faq/faq03.png)  
1. Open the `FeedMoe\@Resources\Languages\en-US.inc` (Your Language file) with text editor
2. You can modify the `LC_FONT_NAME1` ~ `LC_FONT_NAME5` values.  
> :bulb: Specify a font `Family` name. See also [Fonts Guide](https://docs.rainmeter.net/tips/fonts-guide/) - Rainmeter Docs  

**Q: In the font settings, `Cascadia Mono` font is selected, but `Segoe UI` font is being applied.**  
**A:** `Cascadia Mono` font is bundled with Windows Terminal on Microsoft Windows 11. You might also download the fonts and install them on Windows 10.
> Cascadia Code, Cascadia Mono | [Document](https://docs.microsoft.com/en-us/windows/terminal/cascadia-code), [Download](https://github.com/microsoft/cascadia-code/releases)  

> :bulb: It seems that `Cascadia Code` and `Cascadia Mono` font files are not located at `C:\Windows\Fonts` on Windows 11  
> <details><summary>Cascadia.ttf, CascadiaMono.ttf</summary>
>
> ```cmd
> C:\Program Files\WindowsApps\Microsoft.WindowsTerminal_1.10.2383.0_x64__8wekyb3d8bbwe\CascadiaCode.ttf
> C:\Program Files\WindowsApps\Microsoft.WindowsTerminal_1.10.2383.0_x64__8wekyb3d8bbwe\CascadiaCodeItalic.ttf
> C:\Program Files\WindowsApps\Microsoft.WindowsTerminal_1.10.2383.0_x64__8wekyb3d8bbwe\CascadiaMono.ttf
> C:\Program Files\WindowsApps\Microsoft.WindowsTerminal_1.10.2383.0_x64__8wekyb3d8bbwe\CascadiaMonoItalic.ttf
> ```
> Windows Insider Preview Builds: `Windows 11 Pro Version 21H2 (OS Build 22000.194)` 2021-09-16  
> </details>

　
## 💦 Troubleshooting
 

**Q: I can't move the skin position by mouse dragging.**  
**A:** Right-click the skin and make sure that the `Lock the skin` is unchecked.  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/faq/faq04.png)  

**Q: It occasionally got an `error` with Twitter feeds skin.**  
**A:** The FeedMoe read a Twitter feed via `nitter.net`, and I am grateful for nitter.net's service! If you feel uncomfortable with the `nitter.net`, you may try the `RSS-Bridge` service. See [wiki](https://github.com/nek7u/FeedMoe/wiki/[Resources]-Skin.ini-examples#-social--community) for example.  
> Nitter - [Public Nitter Instances](https://github.com/zedeus/nitter/wiki/Instances)  
> RSS-Bridge - [Public hosts](https://github.com/RSS-Bridge/rss-bridge/wiki/Public-hosts)  

**Q: How to load an RSS 1.0 feed?**  
**A:** Right-click the skin, click the `Feed` > `RSS 1.0/RDF`  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/faq/faq07.png)  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/faq/faq08.png)  
<!--
**Q: It seems that the skin can't read a `https://www.something.com/rss`, what should I do?**  
**A:** something  
-->

　
## 💡 Features

**Q: How do I know the number of topics in the feed?**  
**A:** Right-click the skin, click the `Max items` then you will see the number of topics.  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/faq/faq05.png)  
> :bulb: Alternative way  
**Right-click** the ![Rainmeter](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/rainmeter/Rainmeter_24.png) icon at the bottom-right of the **desktop** > `About`  
Click the `Skin` tab > select the `FeedMoe\something`, in the right pane you will find the `msItemCount` value (String).  

**Q: Is it possible to combine several feeds on one list?**  
**A:** It is not possible with the FeedMoe itself. You may try the [FeedMix](https://feedmix.novaclic.com/), [RSS Mix](http://www.rssmix.com/) at your own risk.  

**Q: Does the FeedMoe supoort an [OPML](https://en.wikipedia.org/wiki/OPML) for importing and exporting RSS feed lists?**  
**A:** No it dosn't.  There are no plans to support an OPML in the future.  
<!--
**Q: Will the FeedMoe skin become a scalable skin?**  
**A:** maybe  
-->

<!--　
> ### Pending


**Q: What?**  
**A:** something  

**Q: What?**  
**A:** something  
-->
