#### WebParser measure
[WebParser measure](https://docs.rainmeter.net/manual/measures/webparser/)
```
[MeasureParent]
Measure=WebParser
URL=https://example.com/
RegExp=
```
### What is the best Regular expression for RegExp= to fetch the whole contents?

**1. Testing site**
 [https://regex101.com/](https://regex101.com/)  
 `REGEX FLAGS: none`

**2. sample text** (300 byte)
```
Rainmeter allows you to display customizable skins on your desktop, from hardware usage meters to fully functional audio visualizers.
You are only limited by your imagination and creativity.


Rainmeter is open source software distributed free of charge under the terms of the GNU GPL v2 license.
```
**3. Results**

|RegExp=|capture|backtrack|steps|ms|
|:----------|:--:|:--:|:------:|:----:|
|`(?siU)^.*$`|||301|0|
|`(?siU)^.+$`|||300|0|
|`(?siU)^(.*)$`|✔||599|0|
|`(?siU)^(.+)$`|✔||597|0|
|`(?s)^.*$`||✔|5|0|
|`(?s)^.+$`||✔|5|0|
|`(?s)^(.*)$`|✔|✔|7|0|
|`(?s)^(.+)$`|✔|✔|7|0|
|`^[\s\S]*$`||✔|4|0|
|`^[\s\S]+$`||✔|4|0|
|`^([\s\S]*)$`|✔|✔|6|0|
|`^([\s\S]+)$`|✔|✔|6|0|
|`(?s)(?(?=.).+)`||✔|8|0|

`U` of `(?siU)` prevent a backtracking.  
You can see the steps with **Regex debugger** on [https://regex101.com/](https://regex101.com/)