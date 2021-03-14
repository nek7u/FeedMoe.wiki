### Keyword filtering
examples

```ini
ITEM_TITLE_SUBSTITUTE="(?si)^.*?\b(?:trump|biden|covid|vaccine)\b.*":"" , "(?si)^.*?\b(?:murder|kill)(?:d|ed|er|ing|s)?\b.*":""
```


### URL filtering

```ini
ITEM_LINK_SUBSTITUTE="(?si)^(?(?!https://news\.yahoo\.com/).+)":""
```


