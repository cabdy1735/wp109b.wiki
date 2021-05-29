```html
<html>
<body>

<h1>文字大小</h1>
<p>內文</p>

a=超連結
href=簡寫
<a href="網址">顯示</a>
The target attribute can have one of the following values:
_self - Default. Opens the document in the same window/tab as it was clicked
_blank - Opens the document in a new window or tab
_parent - Opens the document in the parent frame
_top - Opens the document in the full body of the window
ex:<a href="網址" target="_blank">顯示</a>
ps:相對路徑->同資料夾寫檔名、跟目錄


<img src="圖案" alt="圖片顯示不出的時候出現文字" width="寬度" hight="高度">
(可以 不打alt、不指定寬高)


style屬性
{
<h1 style=font-size:36px>標題<p>
<p style="表達文件格式">文字</P>
	{
	顏色->color:red
		   :色碼
	色碼=># ff 00 00(紅 綠 藍)(16進位顯示)
  		rgba(255,99,71,0.5)
		hsla(9,100%,64%,0.5)
	}
<body style="background-color:powerblue;">
ps.顏色tomato
<h1 style="border:2px solid(實線)/dotted/dashed(虛線) DogerBlue;">外框</h>

<h1 style="font-family:verdani/(courier);">字形</h>
<h1 style="text-align:center;">對齊</h>

}

<html lang="en(指定語言)">
<p title="追加飄浮提示">文字</p>
<p>&nbsp;<p>空白
<hr/>分割線
<br/>強制換行
<pre>不格式化</p>

<p>普通文字<b>粗體</b>普通文字</p>
  <b> - Bold text粗體<b>
  <strong> - Important text 重要文字<string>
  <i> - Italic text斜體<i>
  <em> - Emphasized text強調<em>
  <mark> - Marked text標記<mark>
  <small> - Smaller text較小文字<small>
  <del> - Deleted text刪除<del>
  <ins> - Inserted text插入<ins>
  <sub> - Subscript text下標<sub>
  <sup> - Superscript text上標<sup>
  <q>引用("")</q>
  <abbr>縮寫<abbr>
  <cite>斜引用<cite>


<blockqute cite="超連結">引用內容<blockquote>
<address>地址</address>
<bdo dir="rtl">反向寫</bdo>

<!--This is a comment-->
<p>註解</p>
<!-- Remember to add more information here -->

<style>全標記
body {backgriund-color:powerblue}
<body></body>

網頁連網頁寫相對路徑
<p><a href="跟目錄網址">顯示<a><p>
<p><a href="../(上一頁)網址">顯示<a><p>

圖片不同部位不同連結
<img src="圖片" alt="文字" usemap="#workmap">
<map name="workmap">
	<area shape="rect" coords="範圍座標" href="網址">

預設表格
<table style="width:100%">
  <tr>(橫一標題)
    <th>第一項</th>
    <th>第二項</th> 
    <th>第三項</th>
  </tr>
  <tr>(橫二)
    <td>Jill</td>
    <td>Smith</td>
    <td>50</td>
  </tr>
  <tr>(橫三)
    <td>Eve</td>
    <td>Jackson</td>
    <td>94</td>
  </tr>
  
</table>

表格細項(各種設定)
<style>
table {
  margin:8px(外距);
  font-family: arial(字體), sans-serif(無襯線體);
  border-collapse: collapse(去格線邊界);
  width(寬度): 100%;
}

td, th {
  (邊框)border: 1px solid #dddddd;
  (文字靠左/右/中)text-align: left/right/center;
  (內邊距)padding: 8px;
}

間隔背景灰
tr:nth-child(even) {
  background-color: #dddddd;
}
</style>


list列表
基本樣式
<ul>無序列表
  <li>Coffee</li>列表項
  <li>Tea</li>
  <li>Milk</li>
</ul>  


<ol>一個有序列表
  <li>Coffee</li>列表項
  <li>Tea</li>
  <li>Milk</li>
</ol> 

<dl>描述列表
  <dt>Coffee</dt>一個術語
  <dd>- black hot drink</dd>描述術語
  <dt>Milk</dt>
  <dd>- white cold drink</dd>
</dl>


<div style="(框線)border: 1px solid black">區塊(會換行)</div>
<p>文字 <span style="border: 1px solid black">區塊(不會換行)</span> element inside a paragraph.</p>


表單
<form action="/action_page.php">
  <label for="fname">(標記)</label><br>
  <input type="text"(類型) id="fname" name="fname" value="John"><br>

  <label for="lname">Last name:</label><br>
  <input type="radio" id="lname" name="lname" value="Doe"><br><br>

  <input type="submit" value="Submit">(按鈕/提交需伺服器)
</form> 

<form action="/action_page.php">下拉式選單
  <label for="cars">Choose a car:</label>
  <select id="cars" name="cars" size="4"(顯示選項) multiple(多選)></select>
    <option value="volvo">Volvo</option>
    <option value="saab">Saab</option>
    <option value="fiat"selected(預設)>Fiat</option>
    <option value="audi">Audi</option>
  </select>
  <input type="submit">
</form>


<form action="/action_page.php">輸入文章
  <textarea name="message" rows="10" cols="30">The cat was playing in the garden.</textarea>
  <br><br>
  <input type="submit">
</form>

<button type="button" onclick="alert('javascript啟動')">按鈕</button>


<form action="/action_page.php">可輸入可選
  <input list="browsers" name="browser">
  <datalist id="browsers">
    <option value="Internet Explorer">
    <option value="Firefox">
    <option value="Chrome">
  </datalist>
  <input type="submit">
</form>

<input type="屬性">
https://www.w3schools.com/html/html_form_input_types.asp

<body>
<html>
  ```