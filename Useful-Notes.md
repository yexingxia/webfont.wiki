[encodeURI V.S. encodeURIComponent](http://stackoverflow.com/questions/75980/best-practice-escape-or-encodeuri-encodeuricomponent)   
![](http://i.imgur.com/rHWC1r1.png)

* escape不编码字符有69个：*，+，-，.，/，@，_，0-9，a-z，A-Z
* encodeURI不编码字符有82个：!，#，$，&，'，(，)，*，+，,，-，.，/，:，;，=，?，@，_，~，0-9，a-z，A-Z
* encodeURIComponent不编码字符有71个：!， '，(，)，*，-，.，_，~，0-9，a-z，A-Z

关联数组 就是对象
有一点需要注意：var arr = [1,2,3]; arr['a'] = 'a'; arr.length == 3

[webkit 属性大全](http://ued.ctrip.com/webkitcss/index.html)