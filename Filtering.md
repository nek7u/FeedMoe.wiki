### Keyword filtering
examples

#### Exclude filter
```ini
ITEM_TITLE_SUBSTITUTE="(?si)^.*?\b(?:trump|biden|covid|vaccine)\b.*":"" , "(?si)^.*?\b(?:murder|kill)(?:d|ed|er|ing|s)?\b.*":""

; Japanese, Chinese...languages
ITEM_TITLE_SUBSTITUTE="(?s)^.*?(?:トランプ|バイデン|コロナ|ワクチン|感染|殺|虐).*":""
```


### URL filtering

```ini
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://news\.yahoo\.com/).+)":""
```


