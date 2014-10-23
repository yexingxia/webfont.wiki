## [教程](http://www.wufoo.com/html5/example/)  
## [兼容性](http://www.wufoo.com/html5/#javascript-testing)

### placeholder属性  
适用于input、textarea  
* IE&lt;10 & Opera Mini不支持      
* 老版本Safari & Opera对textarea不支持   
* 自定义样式，写法如下： 
```css
::-webkit-input-placeholder,
:-moz-placeholder  /* Firefox 18- */,
::-moz-placeholder   /* Firefox 19+ */,
:-ms-input-placeholder {  
   font-style:italic;        
   color: red;
   background-color: yellow;
}
```
### autofocus属性  
* IE&lt;10 & iOS Safari & Opera Mini不支持
* 检测是否支持
```javascript
"autofocus" in document.createElement("input")
```
### required属性
* IE&lt;10 & Safari & iOS Safari & Opera Mini & Android Browser&lt;4.4不支持

### email/address/tel/search

### list属性 & datelist
* 在input上指定list={datelist id}，达到类似select和suggest的效果，并且根据输入自动缩小范围
* 不支持fallback：隐藏

```html
<input id="search1" type="search" list="suggest">
<datalist id="suggest" class="hide">
    <option value="afengzai1">afengzai1</option>
    <option value="fengzai2">fengzai2</option>
    <option value="fengzai3">fengzai3</option>
</datalist>
```

### number/range
* Chrome & Opera & Safari能显示特型，但只有Opera能显示值

#### min/max/step属性

#### output
实时显示所选值
```html
<output onforminput="value=rangedemo.value"></output>
```

### date/month/week/datetime/datetime_local/time
* Chrome & Opera能显示日历

### validate
* 默认：根据type校验

### novalidate属性



