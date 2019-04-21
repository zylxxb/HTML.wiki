# HTML相关知识回顾
### 一.HTML文档基本结构
``` 树结构，层层遍历
   <!DOCTYPE html>
     <html>
        <head>
          <title>
          </title>
       </head>
       <body>
      </body>
   </html>
```
### 二.常用HTML标签（元素）
1. 文本标签：```(<h1>—<h6>)标题大小、<i>标签、<p文>本段落、<span>文本容器、<br>换行符、<!--**注释**-->```
2. 链接标签：```<a href="_url_" name="_锚_" target="_blank(_跳转到新的标签页_)">https://www.baidu.com</a>```
3. 图像标签：```<img src="_url_" alt="_替代文本(属性)_">```
4. 表格标签：
``` boder为表格边框属性，一个表格可以thead、thbody甚至tfoot构成
<table border="1">
  <caption>表格标题</caption>
  <thead>
    <tr>
      <th>row 0, cell 1</th>
      <th>row 0, cell 2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>row 1, cell 1</td>
      <td>row 1, cell 2</td>
    </tr>
    <tr>
      <td>row 2, cell 1</td>
      <td>row 2, cell 2</td>
    </tr>
    <tr>
      <td>row 3, cell 1</td>
      <td>row 3, cell 2</td>
    </tr>
  </tbody>
  <tfoot>
  <tr>
      <td>row 4, cell 1</td>
      <td>row 4, cell 2</td>
    </tr>
  </tfoot>
  </table>
```
5. 列表标签:(列表可以层层嵌套，列表子标签可以嵌套其他的标签元素) 
   a. 有序列表
   ```
   <ol>
     <li>Coffee</li>
     <li>Milk</li>
   </ol>
   ```
   b. 有序列表
   ```
   <ul>
     <li>Coffee</li>
     <li>Milk</li>
   </ul>
   ```
   c. 自定义列表
   ```
   <dl>
     <dt>Coffee</dt>
     <dd>Black hot drink</dd>
     <dt>Milk</dt>
     <dd>White cold drink</dd>
   </dl>  
   ```
6. 格式化标签：
7. 计算机输出标签：
8. 引用标签：
9. 头部标签：
### 三.常用HTML属性
1. 背景颜色（Bgcolor）
   ``` 颜色不同书写方式；六进制数、RGB 值或颜色名
   <body bgcolor="#000000">
   <body bgcolor="rgb(0,0,0)">
   <body bgcolor="black"> 
   ```
2. 背景（Background）
   ```
   <body background="_url_">
   ```
3. 边框（border）：多用于表格
4. 样式（style）:设置width、height、color、background-color等属性值
   ```
   <html>
     <body>
       <p style="widht:100px;height:200px;text-align:center;background-color:red;
        font-family:arial;color:red;font-size:20px;">A paragraph.</p>
     </body>
   </html>
   ```
### 四.HTML中块级元素和内联元素
1. 块级元素（block element）：```<div>, <h1>, <p>, <ul>, <table>```等
2. 内联（行类）元素（inline element）:```<span>, <b>, <td>, <a>, <img>```等
### 五.HTML的类和id以及css样式以及javaScript脚本引入方式
   ```
   <html>
     <head>
      //引入css样式的两种方式：<style>标签， <link>标签
      <link rel="stylesheet" type="text/css" href="mystyle.css">
      <style>
        #id{}       
       .class{}      
      </style>     
      </head>
     <body>
       <div id="" class="">
       </div>
     </body>
     <script src="_url_">
     </script>
     <script type="text/javascript">
     </script>   
   </html>
   ```
### 六.HTML表单（此部分内容较多且时刻运用在网页设计中，如下拉列表、输入框、导航栏等，所以单独剃出来详解一下）






