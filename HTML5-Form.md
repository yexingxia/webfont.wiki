### placeholder  
适用于input、textarea  
* IE&lt;10 & Opera Mini不支持      
* 老版本Safari & Opera对textarea不支持   
* 自定义样式，写法如下： 
```html
::-webkit-input-placeholder,
:-moz-placeholder  /* Firefox 18- */,
::-moz-placeholder   /* Firefox 19+ */,
:-ms-input-placeholder {  
   font-style:italic;        
   color: red;
   background-color: yellow;
}
```
### autofocus  