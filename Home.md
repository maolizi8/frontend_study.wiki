Welcome to the examples wiki!
# 常见问题：

## CSS实现垂直居中
1. 行内元素： line-height
2. 利用display：table-ceil

>     #parent {display: table;}
>     #child {
>     display: table-cell;
>     vertical-align: middle;
>     }

3. 利用position：absolute

>     #parent {position: relative;}
>     #child {
>     position: absolute;
>     top: 50%;
>     left: 50%;
>     height: 30%;
>     width: 50%;
>     margin: -15% 0 0 -25%;
>     }

4.利用position：absolute

>     #parent {position: relative;}
>     #child {
>     position: absolute;
>     top: 0;
>     bottom: 0;
>     left: 0;
>     right: 0;
>     width: 50%;
>     height: 30%;
>     margin: auto;
>     }