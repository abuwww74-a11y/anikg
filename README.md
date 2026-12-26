
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ANIKG - Anime olami</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#0b0d15;
 color:white;
 font-family:Arial,sans-serif;
}
header{
 background:#171a29;
 padding:20px;
 display:flex;
 justify-content:space-between;
 align-items:center;
 border-bottom:2px solid #7545ff;
}
.logo{font-size:27px;font-weight:bold;color:#a88aff}
header span{color:white}
.hero{
 padding:45px 20px;
 text-align:center;
 background:linear-gradient(135deg,#25145a,#111629);
}
.hero h1{font-size:32px}
.hero p{color:#ccc}
input{
 width:90%;
 max-width:500px;
 padding:15px;
 border:1px solid #7545ff;
 border-radius:12px;
 background:#171a29;
 color:white;
 font-size:16px;
}
h2{padding:0 18px}
.filters{
 display:flex;
 gap:10px;
 padding:10px 18px;
 flex-wrap:wrap;
}
button{
 background:#7545ff;
 color:white;
 border:0;
 padding:11px 17px;
 border-radius:9px;
 cursor:pointer;
}
.grid{
 display:grid;
 grid-template-columns:repeat(2,1fr);
 gap:14px;
 padding:15px;
}
.card{
 background:#191c2c;
 border-radius:13px;
 overflow:hidden;
 border:1px solid #292d42;
}
.poster{
 height:145px;
 display:flex;
 align-items:center;
 justify-content:center;
 font-size:42px;
 font-weight:bold;
 background:linear-gradient(135deg,#44218c,#151d3c);
}
.card h3{padding:0 10px}
.card p{padding:0 10px;color:#bbb;font-size:13px}
.card button{margin:10px}
footer{
 text-align:center;
 padding:30px;
 color:#aaa;
}
#details{
 display:none;
 position:fixed;
 inset:0;
 background:#0b0d15;
 padding:25px;
 overflow:auto;
 z-index:5;
}
@media(min-width:700px){
 .grid{grid-template-columns:repeat(4,1fr)}
 .poster{height:200px}
}
</style>
</head>
<body>

<header>
 <div class="logo">ANI<span>KG</span> 🇰🇬</div>
 <span>Anime olami</span>
</header>

<section class="hero">
 <h1>ANIKG ANIME OLAMI</h1>
 <p>Sevimli animelaringni shu yerdan top!</p>
 <input id="search" placeholder="Anime qidirish..." oninput="render()">
</section>

<h2>🔥 Mashhur animelar</h2>

<div class="filters">
 <button onclick="filter='Barchasi';render()">Barchasi</button>
 <button onclick="filter='Jangari';render()">Jangari</button>
 <button onclick="filter='Sarguzasht';render()">Sarguzasht</button>
 <button onclick="filter='Sehr';render()">Sehr</button>
</div>

<div class="grid" id="animeList"></div>

<div id="details">
 <button onclick="closeDetails()">⬅ Orqaga</button>
 <h1 id="detailTitle"></h1>
 <p id="detailDescription"></p>
 <p id="detailGenre"></p>
</div>

<footer>
 <h2>ANIKG 🇰🇬</h2>
 <p>Anime muxlislari uchun yaratilgan sayt.</p>
 <p>© 2026 ANIKG</p>
</footer>

<script>
const animes=[
 {name:"Naruto",genre:"Jangari",desc:"Naruto Uzumaki va uning ninja bo‘lish orzusi haqida."},
 {name:"Black Clover",genre:"Sehr",desc:"Asta sehrsiz tug‘ilgan bo‘lsa ham, sehrgarlar qiroli bo‘lishni xohlaydi."},
 {name:"One Piece",genre:"Sarguzasht",desc:"Luffy va uning jamoasining buyuk sarguzashtlari."},
 {name:"Demon Slayer",genre:"Jangari",desc:"Tanjiro oilasi uchun kurashadi."},
 {name:"Jujutsu Kaisen",genre:"Jangari",desc:"Yuji va la'natlar olami."},
 {name:"Fairy Tail",genre:"Sehr",desc:"Sehrgarlar jamoasi va do‘stlik haqida."},
 {name:"Bleach",genre:"Jangari",desc:"Ichigo va ruhlar olami."},
 {name:"Dragon Ball",genre:"Jangari",desc:"Goku va uning kuchli raqiblari."}
];

let filter="Barchasi";

function render(){
 const q=document.getElementById("search").value.toLowerCase();
 const list=animes.filter(a=>
 (filter==="Barchasi"||a.genre===filter)&&
 a.name.toLowerCase().includes(q)
 );
 document.getElementById("animeList").innerHTML=list.map((a,i)=>`
 <div class="card">
 <div class="poster">🎌</div>
 <h3>${a.name}</h3>
 <p>${a.genre}</p>
 <button onclick="openDetails('${a.name}')">Batafsil</button>
 </div>`).join("");
}
function openDetails(name){
 const a=animes.find(x=>x.name===name);
 document.getElementById("detailTitle").innerText=a.name;
 document.getElementById("detailDescription").innerText=a.desc;
 document.getElementById("detailGenre").innerText="Janr: "+a.genre;
 document.getElementById("details").style.display="block";
}
function closeDetails(){
 document.getElementById("details").style.display="none";
}
render();
</script>
</body>
</html>
