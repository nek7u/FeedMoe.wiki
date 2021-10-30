You can hide the topics those you don't need.
<details><summary>RSS feed example</summary>  

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<rss version="2.0">
<channel>
  <item>
    <title>Entry 2</title>
    <link>http://www.example.com/blog/post/2</link>
  </item>
  <item>
    <title>Entry 1</title>
    <link>http://www.example.com/blog/post/1</link>
  </item>
</channel>
</rss>
```  
</details>

<details><summary>Skin.ini</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

FEED_URL=https://news.yahoo.com/rss
ITEM_LINK_SUBSTITUTE=

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
```  

> 📝 `Rainmeter\Skins\FeedMoe\{something}\Skin.ini`  

> :bulb: `Skin.ini` files are encoded as `UTF-16 LE BOM`  
</details>

　  
## About Keyword filtering
* It is defined in the [Variables] section of a `Skin.ini` file.  
```ini
ITEM_TITLE_SUBSTITUTE="pattern":"replacement"
```  

* The format is `"pattern":"replacement", "pattern":"replacement", ...`  

* If Item_Title is empty("") by substituting, the Item will not be displayed.  

* You can hide the topics those you don't need.  
If the Item_Title contains KEYWORDs, the topic will not be displayed.  
```ini
;; Excluding: Having a word divider like a whitespace. (English language...)
ITEM_TITLE_SUBSTITUTE="(?si)^.*?\b(?:KEYWORD1|KEYWORD2|KEYWORD3)\b.*":""
```  
```ini
;; Excluding: Doesn't have a word divider. (Japanese language, Chinese language, Thai language)
ITEM_TITLE_SUBSTITUTE="(?si)^.*?(?:KEYWORD1|KEYWORD2|KEYWORD3).*":""
```  

* You can see the topics what you are interested in.  
The topic will be displayed, only if the Item_Title contains KEYWORDs.  
```ini
;; Including: Having a word divider like a whitespace. (English language...)
ITEM_TITLE_SUBSTITUTE="(?si)(?(?!.*?\b(?:KEYWORD1|KEYWORD2|KEYWORD3)\b)^.+)":""
```  
```ini
;; Includeing: Doesn't have a word divider. (Japanese language, Chinese language, Thai language)
ITEM_TITLE_SUBSTITUTE="(?si)(?(?!.*?(?:KEYWORD1|KEYWORD2|KEYWORD3))^.+)":""
```

* Just copy the above examples and replace the `KEYWORD` to your word.  

> :bulb: `Skin.ini` files are encoded as `UTF-16 LE BOM`  

　  
> References  

* [Measure Substitute](https://docs.rainmeter.net/manual/measures/general-options/substitute/) - Rainmeter Docs  
* [Regular expressions](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki#regular-expressions)  

　  
## Examples
　  

> ### Shortening a word  <!--(Microsoft -> MS, Windows -> Win)-->  
```ini
ITEM_TITLE_SUBSTITUTE="Microsoft":"M.","Windows":"W."
```  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/guide/kwflt01.png)  

　  
> ### Shortening a title  
```ini
ITEM_TITLE_SUBSTITUTE=".+?(KB\d{7}).+":"\1"
```  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/guide/kwflt02.png)  

　  
> ### Excluding topics  
Hide items if the title contains KEYWORDs  
```ini
ITEM_TITLE_SUBSTITUTE="(?si)^.*?\b(?:Beta|Dev)\b.*":""
```  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/guide/kwflt03.png)  
* misc
```ini
ITEM_TITLE_SUBSTITUTE="(?si)^.*?\b(?:arrest|kill|murder)(?:ed|ing|s)?\b.*":""
```
　  
> ### Including topics  
Show items if the title contains KEYWORDs  
```ini
ITEM_TITLE_SUBSTITUTE="(?si)(?(?!.*?\b(?:Stable)\b)^.+)":""
```  
![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/guide/kwflt04.png)  
