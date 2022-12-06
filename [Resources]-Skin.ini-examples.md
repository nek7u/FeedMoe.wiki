<!--

XML Viewer | https://codebeautify.org/xmlviewer
Testing Regular Expression | https://regex101.com/
Markdown editor | https://stackedit.io/
HTML Character entity cheat sheet | https://oinam.github.io/entities/
SVG Icons | https://simpleicons.org/?q=Toyota
regex101 | https://regex101.com/

-->
<!-- CATEGORY

General, Politics, Business, Health, Science, Sports, Tech, Entertainment, Gaming

-->
<!-- ICON

## <img src="https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/rainmeter/rainmeter.svg" width="24" height="24" /> Rainmeter
### <img src="https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/rainmeter/rainmeter.svg" width="20" height="20" /> Rainmeter

-->
<!-- TEMPLATE

<details><summary>FEEDTITLE</summary>

```ini

```
</details>

-->
* [📰 News](#-news)
* [🐧 Social & Community](#-social--community)
* [🎦 Video Sharing & Streaming](#-video-sharing--streaming)
* [💡 Technology](#-technology)
* [🎮 Gaming](#-gaming)
* [⚽ Sports](#-sports)
* [🖥️ Software & Development](#%EF%B8%8F-software--development)　 
* [🔖 Misc](#-misc)　  

　  
> 📝 `Rainmeter\Skins\FeedMoe\{something}\Skin.ini`  

> :bulb: `Skin.ini` files are encoded as `UTF-16 LE BOM`  

　  

## 📰 News



<details><summary>BBC News - World</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # BBC | https://www.bbc.co.uk/
;; > News feeds | https://www.bbc.co.uk/news/10628494
;;

FEED_URL=https://feeds.bbci.co.uk/news/world/rss.xml
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?bbc\.co\.uk/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=9D0A0E
COLOR_BACKGROUND_HEADER_LIGHT=9D0A0E

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=_
ITEM_IMAGE_URL_SUBSTITUTE=
```
</details>

<details><summary>The New York Times</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # The New York Times | https://www.nytimes.com/
;; > RSS feeds | https://www.nytimes.com/rss
;;

FEED_URL=https://rss.nytimes.com/services/xml/rss/nyt/HomePage.xml
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?nytimes\.com/).+)":""

FEED_TITLE=The New York Times
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=6A95C4
COLOR_BACKGROUND_HEADER_LIGHT=6A95C4

ITEM_IMAGE_NODE_ATTRIBUTE=url
ITEM_IMAGE_NODE_NAMESPACE=media|http://search.yahoo.com/mrss/
ITEM_IMAGE_NODE_PATH=media:content
ITEM_IMAGE_URL_SUBSTITUTE='(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>

<details><summary>Yahoo! News</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # Yahoo! | https://www.yahoo.com/
;;
;FEED_URL=https://news.yahoo.com/rss
;FEED_URL=https://finance.yahoo.com/news/rss
;FEED_URL=https://finance.yahoo.com/news/rssindex
;FEED_URL=https://sports.yahoo.com/rss/
;FEED_URL=https://www.yahoo.com/entertainment/rss

FEED_URL=https://news.yahoo.com/rss
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?yahoo\.com/).+)":""

FEED_TITLE=Yahoo! News
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=3E007E
COLOR_BACKGROUND_HEADER_LIGHT=3E007E

ITEM_IMAGE_NODE_ATTRIBUTE=url
ITEM_IMAGE_NODE_NAMESPACE=media|http://search.yahoo.com/mrss/
ITEM_IMAGE_NODE_PATH=media:content
ITEM_IMAGE_URL_SUBSTITUTE='(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>
  
<details><summary>World News@reddit</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # reddit | https://www.reddit.com
;;
;; /r/news/hot.rss, /r/news/new.rss, /r/news/top.rss, /r/news/rising.rss, /r/news/controversial.rss
;; /search.rss?q=Mars&sort=hot&limit=40
;;
;FEED_URL=https://www.reddit.com/hot.xml
;FEED_URL=https://www.reddit.com/r/worldnews.rss
;FEED_URL=https://www.reddit.com/r/worldnews/hot.xml
;FEED_URL=https://www.reddit.com/r/worldnews/new.xml?limit=40
;FEED_URL=https://www.reddit.com/r/worldnews+news/hot.xml
;FEED_URL=https://www.reddit.com/r/gamernews+NintendoSwitch+PS5+XboxSeriesX/hot.xml
;FEED_URL=https://www.reddit.com/search.rss?q=Tokyo+Japan
;FEED_URL=https://www.reddit.com/search.rss?sort=new&q=subreddit%3ARainmeter%20Suite
;FEED_URL=https://www.reddit.com/domain/microsoft.com/.rss
;FEED_URL=https://www.reddit.com/r/news/comments/.rss

FEED_URL=https://www.reddit.com/r/worldnews/hot.xml
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?reddit\.com/).+)":""

FEED_TITLE=World News@reddit
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=FF4500
COLOR_BACKGROUND_HEADER_LIGHT=FF4500

ITEM_IMAGE_NODE_ATTRIBUTE=url
ITEM_IMAGE_NODE_NAMESPACE=media|http://search.yahoo.com/mrss/
ITEM_IMAGE_NODE_PATH=media:thumbnail
ITEM_IMAGE_URL_SUBSTITUTE='(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>

<details><summary>NHK ニュース [Japanese]</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # NHK | https://www.nhk.or.jp/
;; > フィード一覧 | https://www.nhk.or.jp/toppage/rss/
;;

FEED_URL=https://www3.nhk.or.jp/rss/news/cat0.xml
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https?://www3?\.nhk\.or\.jp/).+)":""

FEED_TITLE=NHK ニュース
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=044181
COLOR_BACKGROUND_HEADER_LIGHT=044181

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=_
ITEM_IMAGE_URL_SUBSTITUTE=
```
</details>

<details><summary>Yahoo! ニュース [Japanese]</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # Yahoo! ニュース | https://news.yahoo.co.jp/
;; > RSS一覧 | https://news.yahoo.co.jp/rss
;;

FEED_URL=https://news.yahoo.co.jp/rss/topics/top-picks.xml
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://news\.yahoo\.co\.jp/).+)":""

FEED_TITLE=Yahoo! ニュース
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=C9002C
COLOR_BACKGROUND_HEADER_LIGHT=C9002C

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=_
ITEM_IMAGE_URL_SUBSTITUTE=
```
</details>

<details><summary>Newsweek 日本版 [Japanese]</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

FEED_URL=https://www.newsweekjapan.jp/story/rss.xml
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?newsweekjapan\.jp/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=D04A2A
COLOR_BACKGROUND_HEADER_LIGHT=D04A2A

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=_
ITEM_IMAGE_URL_SUBSTITUTE=
```
</details>

<details><summary>Google 新闻 [Chinese]</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # Google News | https://news.google.com/
;;
;FEED_URL=https://news.google.com/rss?hl=en-US&gl=en-US&ceid=US:en
;FEED_URL=https://news.google.com/rss?hl=es-419&gl=MX&ceid=MX:es-419
;FEED_URL=https://news.google.com/rss?hl=pt-BR&gl=BR&ceid=BR:pt-419
;FEED_URL=https://news.google.com/rss?hl=en-GB&gl=GB&ceid=GB:en
;FEED_URL=https://news.google.com/rss?hl=fr&gl=FR&ceid=FR:fr
;FEED_URL=https://news.google.com/rss?hl=ru&gl=RU&ceid=RU:ru
;FEED_URL=https://news.google.com/rss?hl=ja&gl=JP&ceid=JP:ja
;FEED_URL=https://news.google.com/rss?hl=zh-TW&gl=TW&ceid=TW:zh-Hant
;FEED_URL=https://news.google.com/rss?hl=zh-HK&gl=HK&ceid=HK:zh-Hant
;FEED_URL=https://news.google.com/rss?hl=zh-CN&gl=CN&ceid=CN:zh-Hans
;FEED_URL=https://news.google.com/rss?hl=en-IN&gl=IN&ceid=IN:en
;FEED_URL=https://news.google.com/rss?hl=id&gl=ID&ceid=ID:id
;FEED_URL=https://news.google.com/rss?hl=bn&gl=BD&ceid=BD:bn
;FEED_URL=https://news.google.com/rss?hl=en-NG&gl=NG&ceid=NG:en
;ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://news\.google\.com/).+)":""
;
;FEED_URL=https://news.google.com/rss/search?hl=en-US&gl=en-US&ceid=US:en&q="Windows 11"
;FEED_URL=https://news.google.com/rss/search?hl=en-US&gl=en-US&ceid=US:en&q=Security+site:microsoft.com
;ITEM_LINK_SUBSTITUTE=
  
FEED_URL=https://news.google.com/rss?hl=zh-CN&gl=CN&ceid=CN:zh-Hans
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?google\.com/).+)":""

FEED_TITLE=Google 新闻
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=508EF5
COLOR_BACKGROUND_HEADER_LIGHT=508EF5

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=_
ITEM_IMAGE_URL_SUBSTITUTE=
```
</details>


　  
## 🐧 Social & Community

  
  
<details><summary>reddit</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # reddit | https://www.reddit.com
;;
;; /r/news/hot.rss, /r/news/new.rss, /r/news/top.rss, /r/news/rising.rss, /r/news/controversial.rss
;; /search.rss?q=Mars&sort=hot&limit=40
;;
;FEED_URL=https://www.reddit.com/hot.xml
;FEED_URL=https://www.reddit.com/r/worldnews.rss
;FEED_URL=https://www.reddit.com/r/worldnews/hot.xml
;FEED_URL=https://www.reddit.com/r/worldnews/new.xml?limit=40
;FEED_URL=https://www.reddit.com/r/worldnews+news/hot.xml
;FEED_URL=https://www.reddit.com/r/gamernews+NintendoSwitch+PS5+XboxSeriesX/hot.xml
;FEED_URL=https://www.reddit.com/search.rss?q=Tokyo+Japan
;FEED_URL=https://www.reddit.com/search.rss?sort=new&q=subreddit%3ARainmeter%20Suite
;FEED_URL=https://www.reddit.com/domain/microsoft.com/.rss
;FEED_URL=https://www.reddit.com/r/news/comments/.rss

FEED_URL=https://www.reddit.com/r/japanpics/hot.xml
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?reddit\.com/).+)":""

FEED_TITLE=Japan Pics@reddit
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=A42829
COLOR_BACKGROUND_HEADER_LIGHT=A42829

ITEM_IMAGE_NODE_ATTRIBUTE=url
ITEM_IMAGE_NODE_NAMESPACE=media|http://search.yahoo.com/mrss/
ITEM_IMAGE_NODE_PATH=media:thumbnail
ITEM_IMAGE_URL_SUBSTITUTE='(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>
 
<details><summary>Twitter via nitter.net</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # Twitter to feed via nitter.net
;; > Public Nitter Instances | https://github.com/zedeus/nitter/wiki/Instances
;;
;FEED_URL=https://nitter.net/NASA/rss
;FEED_URL=https://nitter.net/NintendoAmerica,PlayStation/rss
;FEED_URL=https://nitter.net/NASA/search/rss?f=tweets&e-replies=on&e-nativeretweets=on
;FEED_URL=https://nitter.namazso.eu/NASA/rss

FEED_URL=https://nitter.net/NintendoAmerica,PlayStation/rss
ITEM_LINK_SUBSTITUTE="(?si)^https?://(?:[0-9a-z-]+\.){1,}[0-9a-z-]+(?:\:\d+)?\/":"https://twitter.com/","(?si)^(?(?!https://(?:[0-9a-z-]+\.)?twitter\.com/).+)":""

FEED_TITLE=Nintendo,PlayStation@Twitter
;; Exclude Retweets
;ITEM_TITLE_SUBSTITUTE="^RT by @[\s\S]+":"","\s+":" "
;; Include Retweets
ITEM_TITLE_SUBSTITUTE="\s+":" "
COLOR_BACKGROUND_HEADER_DARK=C41C34
COLOR_BACKGROUND_HEADER_LIGHT=C41C34

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=description
ITEM_IMAGE_URL_SUBSTITUTE='(?si).*?<img[^>]*src="([^"]*).+':"\1",'(?si)^.+?"(https?:\/\/[^"]+\.(?:jpe?g|png|gif))".+':"\1",'(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>

<details><summary>Twitter via RSS-Bridge</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # Twitter to feed via RSS-Bridge
;; > Public hosts | https://rss-bridge.github.io/rss-bridge/General/Public_Hosts.html
;;
;FEED_URL=https://bridge.easter.fr/?action=display&bridge=Twitter&context=By+username&u=NASA&norep=on&noretweet=on&nopinned=on&nopic=on&format=Mrss
;FEED_URL=https://rss-bridge.snopyta.org/?action=display&bridge=Twitter&context=By+username&u=NASA&norep=on&noretweet=on&nopinned=on&nopic=on&format=Mrss

FEED_URL=https://bridge.easter.fr/?action=display&bridge=Twitter&context=By+username&u=NASA&norep=on&noretweet=on&nopinned=on&nopic=on&format=Mrss
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?twitter\.com/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE="\s+":" "
COLOR_BACKGROUND_HEADER_DARK=C41C34
COLOR_BACKGROUND_HEADER_LIGHT=C41C34

ITEM_IMAGE_NODE_ATTRIBUTE=url
ITEM_IMAGE_NODE_NAMESPACE=media|http://search.yahoo.com/mrss/
ITEM_IMAGE_NODE_PATH=media:content
ITEM_IMAGE_URL_SUBSTITUTE="(?i)^.+\|(https?://.+)$":"\1",'(?si)^(?(?!https?://[^\s"<>]+$).+)':""
```
</details>

<details><summary>flicker</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

FEED_URL=https://api.flickr.com/services/feeds/photos_public.gne?tags=forest&lang=en-us&format=rss_200
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?flickr\.com/).+)":""

FEED_TITLE=Forest@flicker
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=DE3084
COLOR_BACKGROUND_HEADER_LIGHT=DE3084

ITEM_IMAGE_NODE_ATTRIBUTE=url
ITEM_IMAGE_NODE_NAMESPACE=media|http://search.yahoo.com/mrss/
ITEM_IMAGE_NODE_PATH=media:content
ITEM_IMAGE_URL_SUBSTITUTE='(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>

  
　  
##  🎦 Video Sharing & Streaming 

  
  
<details><summary>Youtube</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # YouTube | https://www.youtube.com | YouTube Data API v2
;;
;FEED_URL=https://www.youtube.com/feeds/videos.xml?user=
;FEED_URL=https://www.youtube.com/feeds/videos.xml?channel_id=
;FEED_URL=https://www.youtube.com/feeds/videos.xml?playlist_id=

FEED_URL=https://www.youtube.com/feeds/videos.xml?channel_id=UCpVm7bg6pXKo1Pr6k5kxG9A
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://www\.youtube\.com/).+)":""

FEED_TITLE=Nat Geo@YouTube
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=FFCC00
COLOR_BACKGROUND_HEADER_LIGHT=FFCC00

ITEM_IMAGE_NODE_ATTRIBUTE=url
ITEM_IMAGE_NODE_NAMESPACE=media|http://search.yahoo.com/mrss/
ITEM_IMAGE_NODE_PATH=media:group/media:thumbnail
ITEM_IMAGE_URL_SUBSTITUTE='(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>

<details><summary>ニコニコ動画 [Japanese]</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # ニコニコ動画 | https://www.nicovideo.jp/
;;
;FEED_URL=https://www.nicovideo.jp/tag/ゲーム音楽?sort=v&rss=2.0
;FEED_URL=https://www.nicovideo.jp/tag/ゲーム%20OR%20実況プレイ動画?sort=f&rss=2.0

FEED_URL=https://www.nicovideo.jp/tag/ゲーム音楽?sort=v&rss=2.0
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?nicovideo\.jp/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=CAAA06
COLOR_BACKGROUND_HEADER_LIGHT=CAAA06

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=description
ITEM_IMAGE_URL_SUBSTITUTE='(?si).*?<img[^>]*src="([^"]*).+':"\1",'(?si)^.+?"(https?:\/\/[^"]+\.(?:jpe?g|png|gif))".+':"\1",'(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>


　  
## 💡 Technology


  
<details><summary>Technology@reddit</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # reddit | https://www.reddit.com
;;
;; /r/news/hot.rss, /r/news/new.rss, /r/news/top.rss, /r/news/rising.rss, /r/news/controversial.rss
;; /search.rss?q=Mars&sort=hot&limit=40
;;
;FEED_URL=https://www.reddit.com/hot.xml
;FEED_URL=https://www.reddit.com/r/worldnews.rss
;FEED_URL=https://www.reddit.com/r/worldnews/hot.xml
;FEED_URL=https://www.reddit.com/r/worldnews/new.xml?limit=40
;FEED_URL=https://www.reddit.com/r/worldnews+news/hot.xml
;FEED_URL=https://www.reddit.com/r/gamernews+NintendoSwitch+PS5+XboxSeriesX/hot.xml
;FEED_URL=https://www.reddit.com/search.rss?q=Tokyo+Japan
;FEED_URL=https://www.reddit.com/search.rss?sort=new&q=subreddit%3ARainmeter%20Suite
;FEED_URL=https://www.reddit.com/domain/microsoft.com/.rss
;FEED_URL=https://www.reddit.com/r/news/comments/.rss

FEED_URL=https://www.reddit.com/r/technology+technews/hot.xml
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?reddit\.com/).+)":""

FEED_TITLE=Technology@reddit
ITEM_TITLE_SUBSTITUTE=".+General Discussion Thread$":""
COLOR_BACKGROUND_HEADER_DARK=75D0BB
COLOR_BACKGROUND_HEADER_LIGHT=75D0BB

ITEM_IMAGE_NODE_ATTRIBUTE=url
ITEM_IMAGE_NODE_NAMESPACE=media|http://search.yahoo.com/mrss/
ITEM_IMAGE_NODE_PATH=media:thumbnail
ITEM_IMAGE_URL_SUBSTITUTE='(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""

```
</details>

<details><summary>Gizmodo</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

FEED_URL=https://gizmodo.com/rss
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?gizmodo\.com/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=436DB2
COLOR_BACKGROUND_HEADER_LIGHT=436DB2

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=description
ITEM_IMAGE_URL_SUBSTITUTE='(?si).*?<img[^>]*src="([^"]*).+':"\1",'(?si)^.+?"(https?:\/\/[^"]+\.(?:jpe?g|png|gif))".+':"\1",'(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>
  
<details><summary>TechCrunch</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

FEED_URL=https://techcrunch.com/feed/
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?techcrunch\.com/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=52933B
COLOR_BACKGROUND_HEADER_LIGHT=52933B

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=content|http://purl.org/rss/1.0/modules/content/
ITEM_IMAGE_NODE_PATH=content:encoded
ITEM_IMAGE_URL_SUBSTITUTE='(?si).*?<img[^>]*src="([^"]*).+':"\1",'(?si)^.+?"(https?:\/\/[^"]+\.(?:jpe?g|png|gif))".+':"\1",'(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>
  
<details><summary>ギズモード・ジャパン [Japanese]</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

FEED_URL=https://www.gizmodo.jp/index.xml
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?gizmodo\.jp/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=436DB2
COLOR_BACKGROUND_HEADER_LIGHT=436DB2

ITEM_IMAGE_NODE_ATTRIBUTE=url
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=enclosure
ITEM_IMAGE_URL_SUBSTITUTE='(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>

<details><summary>TechCrunch Japan</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

FEED_URL=https://jp.techcrunch.com/feed/
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?techcrunch\.com/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=52933B
COLOR_BACKGROUND_HEADER_LIGHT=52933B

ITEM_IMAGE_NODE_ATTRIBUTE=url
ITEM_IMAGE_NODE_NAMESPACE=media|http://search.yahoo.com/mrss/
ITEM_IMAGE_NODE_PATH=media:thumbnail
ITEM_IMAGE_URL_SUBSTITUTE='(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>


　  
## 🎮 Gaming



<details><summary>Video games@reddit</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # reddit | https://www.reddit.com
;;
;; /r/news/hot.rss, /r/news/new.rss, /r/news/top.rss, /r/news/rising.rss, /r/news/controversial.rss
;; /search.rss?q=Mars&sort=hot&limit=40
;;
;FEED_URL=https://www.reddit.com/hot.xml
;FEED_URL=https://www.reddit.com/r/worldnews.rss
;FEED_URL=https://www.reddit.com/r/worldnews/hot.xml
;FEED_URL=https://www.reddit.com/r/worldnews/new.xml?limit=40
;FEED_URL=https://www.reddit.com/r/worldnews+news/hot.xml
;FEED_URL=https://www.reddit.com/r/gamernews+NintendoSwitch+PS5+XboxSeriesX/hot.xml
;FEED_URL=https://www.reddit.com/search.rss?q=Tokyo+Japan
;FEED_URL=https://www.reddit.com/search.rss?sort=new&q=subreddit%3ARainmeter%20Suite
;FEED_URL=https://www.reddit.com/domain/microsoft.com/.rss
;FEED_URL=https://www.reddit.com/r/news/comments/.rss

FEED_URL=https://www.reddit.com/r/gamernews+NintendoSwitch+PS5+XboxSeriesX/hot.xml
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?reddit\.com/).+)":""

FEED_TITLE=Video games@reddit
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=C83413
COLOR_BACKGROUND_HEADER_LIGHT=C83413

ITEM_IMAGE_NODE_ATTRIBUTE=url
ITEM_IMAGE_NODE_NAMESPACE=media|http://search.yahoo.com/mrss/
ITEM_IMAGE_NODE_PATH=media:thumbnail
ITEM_IMAGE_URL_SUBSTITUTE='(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>
  
<details><summary>Steam</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # Steam | https://store.steampowered.com/
;;
;FEED_URL=https://steamcommunity.com/games/{AppID}/rss/
;FEED_URL=https://store.steampowered.com/feeds/newreleases.xml
;FEED_URL=https://store.steampowered.com/feeds/

FEED_URL=https://steamcommunity.com/games/1172470/rss/
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?(?:steampowered|steamcommunity)\.com/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=000000
COLOR_BACKGROUND_HEADER_LIGHT=000000

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=description
ITEM_IMAGE_URL_SUBSTITUTE='(?si).*?<img[^>]*src="([^"]*).+':"\1",'(?si)^.+?"(https?:\/\/[^"]+\.(?:jpe?g|png|gif))".+':"\1",'(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>
  
<details><summary>GameSpot</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

FEED_URL=https://www.gamespot.com/feeds/game-news
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?gamespot\.com/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=CC5635
COLOR_BACKGROUND_HEADER_LIGHT=CC5635

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=description
ITEM_IMAGE_URL_SUBSTITUTE='(?si).*?<img[^>]*src="([^"]*).+':"\1",'(?si)^.+?"(https?:\/\/[^"]+\.(?:jpe?g|png|gif))".+':"\1",'(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>
  
<details><summary>Kotaku</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

FEED_URL=https://kotaku.com/rss
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?kotaku\.com/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=EBC809
COLOR_BACKGROUND_HEADER_LIGHT=EBC809

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=description
ITEM_IMAGE_URL_SUBSTITUTE='(?si).*?<img[^>]*src="([^"]*).+':"\1",'(?si)^.+?"(https?:\/\/[^"]+\.(?:jpe?g|png|gif))".+':"\1",'(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""

```
</details>
  
<details><summary>Game*Spark [Japanese]</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS1.inc

FEED_URL=https://www.gamespark.jp/rss/index.rdf
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://www\.gamespark\.jp/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=00A3E1
COLOR_BACKGROUND_HEADER_LIGHT=00A3E1

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=_
ITEM_IMAGE_URL_SUBSTITUTE=
```
</details>
  
<details><summary>4Gamer.net [Japanese]</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS1.inc

FEED_URL=https://www.4gamer.net/rss/news_topics.xml
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://www\.4gamer\.net/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=3B42DC
COLOR_BACKGROUND_HEADER_LIGHT=3B42DC

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=_
ITEM_IMAGE_URL_SUBSTITUTE=
```
</details>


　  
## ⚽ Sports



<details><summary>ESPN.com</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # ESPN.com | https://www.espn.com/
;; > News feeds | https://www.espn.com/espn/news/story?page=rssinfo#espn
;;

FEED_URL=https://www.espn.com/espn/rss/news
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?espn\.com/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=B12D02
COLOR_BACKGROUND_HEADER_LIGHT=B12D02

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=image
ITEM_IMAGE_URL_SUBSTITUTE='(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>  


　  
## 🖥️ Software & Development



<details><summary>GitHub</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # GiHub | https://github.com | User Activity, Repository, Commits, Release & Gist
;;
;FEED_URL=https://github.com/microsoft.atom
;FEED_URL=https://github.com/USERNAME.private.atom?token=XXXXXXXXXXXXXXXXXXXXXXXXXXXXX
;FEED_URL=https://github.com/rainmeter/rainmeter/releases.atom
;FEED_URL=https://github.com/rainmeter/rainmeter/tags.atom
;FEED_URL=https://github.com/rainmeter/rainmeter/commits/master.atom
;FEED_URL=https://github.com/rainmeter/rainmeter/commits/master/Library/Skin.cpp.atom
;FEED_URL=https://github.com/rainmeter/rainmeter/commits/master/Language/Resource.rc.atom
;FEED_URL=https://gist.github.com/octocat.atom

FEED_URL=https://github.com/microsoft.atom
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?github\.com/).+)":""

FEED_TITLE=Microsoft@GitHub
ITEM_TITLE_SUBSTITUTE="\s+":" ", "(?i)microsoft":"MS"
COLOR_BACKGROUND_HEADER_DARK=D46022
COLOR_BACKGROUND_HEADER_LIGHT=D46022

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=_
ITEM_IMAGE_URL_SUBSTITUTE=
```
</details>  

<details><summary>Stack Overflow</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # Stack Overflow | https://stackoverflow.com | By Languages
;;
;FEED_URL=https://stackoverflow.com/feeds/tag?tagnames=javascript&sort=newest
;FEED_URL=https://es.stackoverflow.com/feeds/tag?tagnames=javascript&sort=newest
;FEED_URL=https://ja.stackoverflow.com/feeds/tag?tagnames=javascript&sort=newest

FEED_URL=https://stackoverflow.com/feeds/tag?tagnames=javascript&sort=newest
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?stackoverflow\.com/).+)":""

FEED_TITLE=Javascript@Stack Overflow
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=F48024
COLOR_BACKGROUND_HEADER_LIGHT=F48024

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=_
ITEM_IMAGE_URL_SUBSTITUTE=
```
</details>

<details><summary>teratail.com [Japanese]</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # tratail | https://teratail.com | for Japanese language | タグ一覧 | https://teratail.com/tags
;;
;; JavaScript
;FEED_URL=https://teratail.com/rss/feed/all/5
;; Python
;FEED_URL=https://teratail.com/rss/feed/all/7
;; Google Apps Script
;FEED_URL=https://teratail.com/rss/feed/all/179

FEED_URL=https://teratail.com/rss/feed/all/5
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?teratail\.com/).+)":""

FEED_TITLE=Javascript@teratail.com
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=383D45
COLOR_BACKGROUND_HEADER_LIGHT=383D45

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=_
ITEM_IMAGE_URL_SUBSTITUTE=
```
</details>
  
　  
### <img src="https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/misc/windows-11.svg" width="20" height="20" /> Microsoft Windows  


<details><summary>Windows 11 - Google News</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # Google News | https://news.google.com
;;
;FEED_URL=https://news.google.com/rss?hl=en-US&gl=en-US&ceid=US:en
;FEED_URL=https://news.google.com/rss?hl=en-GB&gl=GB&ceid=GB:en
;FEED_URL=https://news.google.com/rss?hl=ja&gl=JP&ceid=JP:ja
;ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://news\.google\.com/).+)":""
;
;FEED_URL=https://news.google.com/rss/search?hl=en-US&gl=en-US&ceid=US:en&q="Windows 11"
;ITEM_LINK_SUBSTITUTE=

FEED_URL=https://news.google.com/rss/search?hl=en-US&gl=en-US&ceid=US:en&q="Windows 11"
ITEM_LINK_SUBSTITUTE=

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=486ED3
COLOR_BACKGROUND_HEADER_LIGHT=486ED3

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=_
ITEM_IMAGE_URL_SUBSTITUTE=
```
</details>

<details><summary>Windows Blog</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # Windows Blog | https://blogs.windows.com/
;; # Microsoft Support | https://support.microsoft.com/en-us/rss-feed-picker
;;
;FEED_URL=https://blogs.windows.com/feed/
;FEED_URL=https://blogs.windows.com/windows-insider/feed/
;FEED_URL=https://blogs.windows.com/windowsexperience/feed/

FEED_URL=https://blogs.windows.com/feed/
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://blogs\.windows\.com/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE="(?si)(?(?!.*?\b(?:Windows 11)\b)^.+)":""
COLOR_BACKGROUND_HEADER_DARK=5B7BD1
COLOR_BACKGROUND_HEADER_LIGHT=5B7BD1

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=content|http://purl.org/rss/1.0/modules/content/
ITEM_IMAGE_NODE_PATH=content:encoded
ITEM_IMAGE_URL_SUBSTITUTE='(?si).*?<img[^>]*src="([^"]*).+':"\1",'(?si)^.+?"(https?:\/\/[^"]+\.(?:jpe?g|png|gif))".+':"\1",'(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>

<details><summary>Windows@Twitter</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # Twitter to feed via nitter.net
;; > Public Nitter Instances | https://github.com/zedeus/nitter/wiki/Instances
;;
;FEED_URL=https://nitter.net/NASA/rss
;ITEM_LINK_SUBSTITUTE="https://nitter\.net/":"https://twitter.com/","(?si)^(?(?!https://(?:[0-9a-z-]+\.)?twitter\.com/).+)":""
;
;FEED_URL=https://nitter.namazso.eu/NASA/rss
;ITEM_LINK_SUBSTITUTE="https://nitter\.namazso\.eu/":"https://twitter.com/","(?si)^(?(?!https://(?:[0-9a-z-]+\.)?twitter\.com/).+)":""

FEED_URL=https://nitter.net/Windows/rss
ITEM_LINK_SUBSTITUTE="https://nitter\.net/":"https://twitter.com/","(?si)^(?(?!https://(?:[0-9a-z-]+\.)?twitter\.com/).+)":""

FEED_TITLE=Windows@Twitter
;; Exclude retweets
ITEM_TITLE_SUBSTITUTE="^RT by @[\s\S]+":"","\s+":" "
;; Include retweets
;ITEM_TITLE_SUBSTITUTE="\s+":" "
COLOR_BACKGROUND_HEADER_DARK=5B7BD1
COLOR_BACKGROUND_HEADER_LIGHT=5B7BD1

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=description
ITEM_IMAGE_URL_SUBSTITUTE='(?si).*?<img[^>]*src="([^"]*).+':"\1",'(?si)^.+?"(https?:\/\/[^"]+\.(?:jpe?g|png|gif))".+':"\1",'(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>

<details><summary>Windows 11@Ghacks</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

FEED_URL=https://www.ghacks.net/category/operating-systems/windows/windows-11/feed/
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?ghacks\.net/).+)":""

FEED_TITLE=Windows11@Ghacks
ITEM_TITLE_SUBSTITUTE="Windows ":"W.","Microsoft":"M."
COLOR_BACKGROUND_HEADER_DARK=E2BC36
COLOR_BACKGROUND_HEADER_LIGHT=E2BC36

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=content|http://purl.org/rss/1.0/modules/content/
ITEM_IMAGE_NODE_PATH=content:encoded
ITEM_IMAGE_URL_SUBSTITUTE='(?si).*?<img[^>]*src="([^"]*).+':"\1",'(?si)^.+?"(https?:\/\/[^"]+\.(?:jpe?g|png|gif))".+':"\1",'(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>

　
### ![](https://raw.githubusercontent.com/nek7u/FeedMoe/master/w/images/rainmeter/rainmeter_24.png) Rainmeter


<details><summary>Rainmeter@reddit</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

FEED_URL=https://www.reddit.com/r/Rainmeter/new.xml
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?reddit\.com/).+)":""

FEED_TITLE=Rainmeter@reddit
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=2A6D9B
COLOR_BACKGROUND_HEADER_LIGHT=2A6D9B

ITEM_IMAGE_NODE_ATTRIBUTE=url
ITEM_IMAGE_NODE_NAMESPACE=media|http://search.yahoo.com/mrss/
ITEM_IMAGE_NODE_PATH=media:thumbnail
ITEM_IMAGE_URL_SUBSTITUTE='(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>

<details><summary>Rainmeter Forums</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

FEED_URL=https://forum.rainmeter.net/feed/news
;FEED_URL=https://forum.rainmeter.net/feed
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://forum\.rainmeter\.net/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
;ITEM_TITLE_SUBSTITUTE="^.* • ":"","&quot;":'"',"&amp;":"&","&gt;":">","&lt;":"<"
COLOR_BACKGROUND_HEADER_DARK=47679B
COLOR_BACKGROUND_HEADER_LIGHT=47679B

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=content
ITEM_IMAGE_URL_SUBSTITUTE='(?si).*?<img[^>]*src="([^"]*).+':"\1",'(?si)^.+?"(https?:\/\/[^"]+\.(?:jpe?g|png|gif))".+':"\1",'(?si)^(?(?!https?:\/\/[^\s"<>]+$).+)':""
```
</details>

<details><summary>Rainmeter Release</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # GiHub | https://github.com | User Activity, Repository, Commits, Release & Gist
;;
;FEED_URL=https://github.com/microsoft.atom
;FEED_URL=https://github.com/USERNAME.private.atom?token=XXXXXXXXXXXXXXXXXXXXXXXXXXXXX
;FEED_URL=https://github.com/rainmeter/rainmeter/releases.atom
;FEED_URL=https://github.com/rainmeter/rainmeter/tags.atom
;FEED_URL=https://github.com/rainmeter/rainmeter/commits/master.atom
;FEED_URL=https://github.com/rainmeter/rainmeter/commits/master/Library/Skin.cpp.atom
;FEED_URL=https://github.com/rainmeter/rainmeter/commits/master/Language/Resource.rc.atom
;FEED_URL=https://gist.github.com/octocat.atom

FEED_URL=https://github.com/rainmeter/rainmeter/releases.atom
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?github\.com/).+)":""

FEED_TITLE=Rainmeter Release
ITEM_TITLE_SUBSTITUTE="[()]":"","^(.)":"Rainmeter \1","(?i)\brelease\b":"","(?i) revision":""
COLOR_BACKGROUND_HEADER_DARK=435ADA
COLOR_BACKGROUND_HEADER_LIGHT=435ADA

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=_
ITEM_IMAGE_URL_SUBSTITUTE=
```
</details>  
  
<details><summary>Rainmeter@GitHub</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # GiHub | https://github.com | User Activity, Repository, Commits, Release & Gist
;;
;FEED_URL=https://github.com/microsoft.atom
;FEED_URL=https://github.com/USERNAME.private.atom?token=XXXXXXXXXXXXXXXXXXXXXXXXXXXXX
;FEED_URL=https://github.com/rainmeter/rainmeter/releases.atom
;FEED_URL=https://github.com/rainmeter/rainmeter/tags.atom
;FEED_URL=https://github.com/rainmeter/rainmeter/commits/master.atom
;FEED_URL=https://github.com/rainmeter/rainmeter/commits/master/Library/Skin.cpp.atom
;FEED_URL=https://github.com/rainmeter/rainmeter/commits/master/Language/Resource.rc.atom
;FEED_URL=https://gist.github.com/octocat.atom

FEED_URL=https://github.com/rainmeter/rainmeter/commits/master.atom
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?github\.com/).+)":""

FEED_TITLE=Rainmeter@GitHub
ITEM_TITLE_SUBSTITUTE="\s+":" "
COLOR_BACKGROUND_HEADER_DARK=D6587D
COLOR_BACKGROUND_HEADER_LIGHT=D6587D

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=_
ITEM_IMAGE_URL_SUBSTITUTE=
```
</details>


　  
## 🔖 Misc


<details><summary>Google Alerts</summary>

> [📖 Google Alerts to feed](https://github.com/nek7u/FeedMoe/wiki/%5BHowTo%5D-Miscellaneous#google-alerts-to-rss-feeds)  
```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # Google Alerts | https://www.google.com/alerts
;;

FEED_URL=https://www.google.com/alerts/feeds/01234567890123456789/0123456789012345678
;ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?google\.com/).+)":""
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?google\.com/).+)":"","^.+?url=(https?:\/\/[^&]+).*$":"\1","&amp;":"&"

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE="\s+":" ","</?b>":"","&#39;":"'","&lt;":"<","&gt;":">"
COLOR_BACKGROUND_HEADER_DARK=4F46B2
COLOR_BACKGROUND_HEADER_LIGHT=D3D1EC

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=
ITEM_IMAGE_NODE_PATH=_
ITEM_IMAGE_URL_SUBSTITUTE=
```
</details>  

<details><summary>Google Trends</summary>

```ini
[Variables]
@Include1=#@#Variables.inc
@Include2=#@#Languages\#LANG_FILE#
@Include3=#@#FeedMoe.RSS2.inc

;;
;; # Google Trends | https://trends.google.com/ | https://trends.google.com/trends/explore
;;
;; > rss?geo={US|CA|MX|BR|JP|TW|HK|CN|IN|ID|BD|ES|FR|GB|IT|DE|RU|NG|...}
;https://trends.google.com/trends/trendingsearches/daily/rss?geo=US

FEED_URL=https://trends.google.com/trends/trendingsearches/daily/rss?geo=US
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://(?:[0-9a-z-]+\.)?google\.com/).+)":""

FEED_TITLE=
ITEM_TITLE_SUBSTITUTE=
COLOR_BACKGROUND_HEADER_DARK=63A954
COLOR_BACKGROUND_HEADER_LIGHT=D8E9D4

ITEM_IMAGE_NODE_ATTRIBUTE=
ITEM_IMAGE_NODE_NAMESPACE=ht|https://trends.google.com/trends/trendingsearches/daily
ITEM_IMAGE_NODE_PATH=ht:picture
ITEM_IMAGE_URL_SUBSTITUTE=
```
</details>

　  

