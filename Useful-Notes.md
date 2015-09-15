[encodeURI V.S. encodeURIComponent](http://stackoverflow.com/questions/75980/best-practice-escape-or-encodeuri-encodeuricomponent)   
![](http://i.imgur.com/rHWC1r1.png)

* escape不编码字符有69个：*，+，-，.，/，@，_，0-9，a-z，A-Z
* encodeURI不编码字符有82个：!，#，$，&，'，(，)，*，+，,，-，.，/，:，;，=，?，@，_，~，0-9，a-z，A-Z
* encodeURIComponent不编码字符有71个：!， '，(，)，*，-，.，_，~，0-9，a-z，A-Z

[webkit 属性大全](http://ued.ctrip.com/webkitcss/index.html)