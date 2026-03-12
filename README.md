<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Zafarbek Dev</title>

<style>

body{
margin:0;
font-family:Arial;
}

.container{
display:grid;
grid-template-areas:
"header header"
"menu menu"
"marketing programming"
"footer footer";
grid-template-columns: 1fr 1fr;
gap:10px;
padding:10px;
}

.header{
grid-area:header;
background:#111;
color:white;
padding:30px;
text-align:center;
font-size:30px;
}

.menu{
grid-area:menu;
background:#333;
color:white;
padding:15px;
text-align:center;
}

.menu a{
color:white;
margin:10px;
text-decoration:none;
font-size:18px;
}

.marketing{
grid-area:marketing;
background:#f2f2f2;
padding:20px;
}

.programming{
grid-area:programming;
background:#e6e6e6;
padding:20px;
}

.card{
background:white;
padding:15px;
margin:10px 0;
box-shadow:0 0 5px gray;
}

.footer{
grid-area:footer;
background:#111;
color:white;
text-align:center;
padding:20px;
}

/* telefon uchun */
@media(max-width:700px){

.container{
grid-template-areas:
"header"
"menu"
"marketing"
"programming"
"footer";
grid-template-columns:1fr;
}

}

</style>
</head>

<body>

<div class="container">

<div class="header">
Zafarbek Developer
</div>

<div class="menu">
<a href="#">Home</a>
<a href="#">Marketing</a>
<a href="#">Programming</a>
<a href="#">Contact</a>
</div>

<div class="marketing">
<h2>Marketing</h2>

<div class="card">
<h3>Online Marketing</h3>
<p>Biz bizneslar uchun reklama va marketing xizmatlari qilamiz.</p>
</div>

<div class="card">
<h3>SEO xizmatlari</h3>
<p>Saytingizni Google qidiruv tizimida yuqoriga chiqaramiz.</p>
</div>

</div>

<div class="programming">
<h2>Dasturlash</h2>

<div class="card">
<h3>Web sayt yaratish</h3>
<p>HTML, CSS va JavaScript orqali professional saytlar.</p>
</div>

<div class="card">
<h3>Mobil ilova</h3>
<p>Android uchun mobil ilovalar yaratish.</p>
</div>

</div>

<div class="footer">
© 2026 Zafarbek Dev
</div>

</div>

</body>
</html>
