<details><summary>Summary</summary>

1. Duplicate the `FeedMoe\News_Google.US` folder and rename to `FeedMoe\MyFeed`  

2. Modify the `FeedMoe\MyFeed\Skin.ini` with :memo:text editor  
```ini
FEED_URL=https://www.example.com/rss
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?example\.com/).+)":""
```

3. Execute <kbd>Refresh all</kbd> on the Rainmeter then <kbd>Load</kbd> the `FeedMoe\MyFeed\Skin.ini`  
</details>

　  

**Creating a `BBC World News` feed skin**  

![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/howto/newskin01.png)  

1. **Click** the ![Rainmeter](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/rainmeter/Rainmeter_24.png) icon at the bottom-right of the **desktop**.  

2. **Select** the **`FeedMoe`** of the `Skin` tab  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/howto/newskin02.png)

3. **Right-click** the **`FeedMoe`** then **Click** the **`Open folder`**  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/howto/newskin03.png)

4. **Duplicate** the **`News_Google.US`** folder  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/howto/newskin04.png)

5. **Rename** the **`News_Google.US - Copy`** to **`News_BBC.co.uk`**  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/howto/newskin05.png)

6. **Open** the **`News_BBC.co.uk\Skin.ini`** file with text editor  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/howto/newskin06.png)  

7. **Modify** the values in the `[Variables]` section  
```ini
FEED_URL=https://feeds.bbci.co.uk/news/world/rss.xml
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?bbc\.co\.uk/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=9D0A0E
COLOR_BACKGROUND_HEADER_LIGHT=9D0A0E
```

> :bulb: `Skin.ini` files are encoded as `UTF-16 LE BOM`  

<details><summary>Variables of a Skin.ini</summary>


  
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<rss version="2.0">
<channel>
  <item>
    <title>Entry 2</title>
    <link>https://www.example.com/blog/post/2</link>
  </item>
  <item>
    <title>Entry 1</title>
    <link>https://www.example.com/blog/post/1</link>
  </item>
</channel>
</rss>
```


|Variable Name|Type　　　　　　|Description　　　　　　　　　　　　　　|Examples　　　　　　|
|:-|:-|:-|:-|
|`FEED_URL`|string, <br />**required value**|RSS 2.0/Atom or RSS 1.0 Feed URL|`FEED_URL=https://news.yahoo.com/rss`|
|`ITEM_LINK_SUBSTITUTE`|string, <br />**blank allowed**|`"pattern":"replacement"`, this value is for security purposes. This example, it verify the \<link\> address of each \<item\> and if it does not match, the \<item\> will not be displayed. |`ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?yahoo\.com/).+)":""`|
|`FEED_TITLE`|string, <br />**blank allowed**|You can define your own title to the skin header.|`FEED_TITLE=Yahoo! News`|
|`ITEM_TITLE_SUBSTITUTE`|string, <br />**blank allowed**|`"pattern":"replacement"`, this value is for [keyword filtering](https://github.com/nek7u/FeedMoe/wiki/%5BGuide%5D-Keyword-filtering) or shortening a word. You can hide the topics those you don't need.|`ITEM_TITLE_SUBSTITUTE="(?si)^.*?\b(?:alpha\|beta)\b.*":""`|
|`COLOR_BACKGROUND_HEADER_DARK`|hexadecimal numbers, <br />**blank allowed**|`[Red:00-FF][Green:00-FF][Blue:00-FF]`, Color for Dark mode theme. **You can't specify decimal colors.** (255,153,0) [convertacolor.com](https://convertacolor.com)|`COLOR_BACKGROUND_HEADER_DARK=FF9900`|
|`COLOR_BACKGROUND_HEADER_LIGHT`|hexadecimal numbers, <br />**blank allowed**|`[Red:00-FF][Green:00-FF][Blue:00-FF]`, Color for Light mode theme. **You can't specify decimal colors.**  (255,153,0) [convertacolor.com](https://convertacolor.com)|`COLOR_BACKGROUND_HEADER_LIGHT=FF9900`|

> [Measure Substitute](https://docs.rainmeter.net/manual/measures/general-options/substitute/) - Rainmeter Docs  
> [Regular expressions](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki#regular-expressions)  
</details>  


8. **Save** the `Skin.ini` file and close the editor  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/howto/newskin07.png)  

9. **Click** the ![Rainmeter](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/rainmeter/Rainmeter_24.png) icon at the bottom-right of the **desktop**.  

10. **Click** the <kbd>Refresh all</kbd> button  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/howto/newskin08.png)  

11. **Browse** the **`FeedMoe`** > **`News_BBC.co.uk`** select the **`Skin.ini`** and **click** the <kbd>Load</kbd> button.  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/howto/newskin09.png)  

12. **TWO YEARS LATER...**, the skin will be displayed.  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/howto/newskin01.png)  
