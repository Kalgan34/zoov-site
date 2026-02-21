<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>В зоне особого внимания</title>

<style>
:root{
--bg:#07090f;
--panel:rgba(15,20,30,.65);
--text:#eaf2ff;
--muted:#8fa4c9;
--violet:#7c5cff;
--cyan:#2dd4bf;
--acid:#39ff88;
--danger:#ff4d6d;
--r:20px;
}

*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
margin:0;
font-family:system-ui,-apple-system,Segoe UI,Roboto;
color:var(--text);
background:var(--bg);
overflow-x:hidden;
}

/* ===== BACKGROUND ===== */
.bg{
position:fixed;inset:0;z-index:-3;
background:url("images/atmo1.jpg") center/cover fixed no-repeat;
filter:contrast(1.05);
}
.bg::after{
content:"";
position:absolute;inset:0;
background:linear-gradient(180deg,rgba(0,0,0,.4),rgba(0,0,0,.85));
}
.fog{
position:fixed;inset:0;z-index:-2;
background:radial-gradient(circle at 20% 40%,rgba(255,255,255,.06),transparent 60%);
animation:fogMove 20s linear infinite alternate;
}
@keyframes fogMove{
0%{transform:translateX(-5%)}
100%{transform:translateX(5%)}
}

/* ===== HEADER ===== */
header{
position:sticky;top:0;z-index:50;
background:rgba(10,14,20,.7);
backdrop-filter:blur(10px);
border-bottom:1px solid rgba(255,255,255,.1);
}
.top{
max-width:1100px;margin:auto;
display:flex;justify-content:space-between;align-items:center;
padding:15px;flex-wrap:wrap;gap:10px;
}
.brand{
display:flex;flex-direction:column;
}
.brand b{font-size:18px}
.brand span{font-size:12px;color:var(--acid);letter-spacing:1px}

.btn{
padding:12px 18px;
border-radius:16px;
border:1px solid rgba(255,255,255,.1);
background:linear-gradient(135deg,rgba(124,92,255,.8),rgba(45,212,191,.8));
color:black;
font-weight:800;
cursor:pointer;
transition:.3s;
text-decoration:none;
display:inline-flex;align-items:center;gap:6px;
}
.btn:hover{
box-shadow:0 0 20px var(--violet);
transform:translateY(-2px);
}
.btn.secondary{
background:rgba(255,255,255,.08);
color:white;
}
.btn.danger{
background:rgba(255,77,109,.2);
color:#ffd6df;
border:1px solid rgba(255,77,109,.4);
}

/* ===== HERO ===== */
.hero{
max-width:1100px;margin:40px auto;
padding:40px;
background:var(--panel);
border-radius:var(--r);
backdrop-filter:blur(12px);
border:1px solid rgba(255,255,255,.1);
animation:fadeUp 1s ease forwards;
opacity:0;
}
@keyframes fadeUp{
to{opacity:1;transform:translateY(0)}
}
h1{
font-size:42px;
margin:0 0 15px;
}
.pulse{
animation:pulse 2s infinite;
color:var(--cyan);
}
@keyframes pulse{
0%,100%{opacity:1}
50%{opacity:.6}
}
.tags{
display:flex;flex-wrap:wrap;gap:8px;margin-top:15px;
}
.tag{
padding:6px 10px;
background:rgba(255,255,255,.08);
border-radius:999px;
font-size:12px;
}

/* ===== FORM ===== */
.section{
max-width:1100px;margin:20px auto;
padding:30px;
background:var(--panel);
border-radius:var(--r);
backdrop-filter:blur(10px);
border:1px solid rgba(255,255,255,.1);
}
form{display:flex;flex-direction:column;gap:10px;max-width:600px}
input,textarea{
padding:12px;border-radius:12px;
background:rgba(255,255,255,.08);
border:none;color:white;
}
.ok{
display:none;
padding:12px;
background:rgba(57,255,136,.15);
border:1px solid var(--acid);
border-radius:14px;
}
.ok.show{display:block}

/* ===== GALLERY ===== */
.grid{
display:grid;
grid-template-columns:repeat(3,1fr);
gap:15px;
}
@media(max-width:900px){.grid{grid-template-columns:1fr}}
.shot{
overflow:hidden;border-radius:18px;
position:relative;
}
.shot img{
width:100%;height:260px;object-fit:cover;
transition:.4s;
}
.shot:hover img{transform:scale(1.1)}
.shot::after{
content:"";
position:absolute;inset:0;
background:linear-gradient(180deg,transparent,rgba(0,0,0,.5));
}

/* ===== ADMIN ===== */
.admin{display:none}
.admin.active{display:block}
table{
width:100%;border-collapse:collapse;margin-top:15px;
}
th,td{
padding:10px;border-bottom:1px solid rgba(255,255,255,.1);
font-size:13px;
}
.modal{
position:fixed;inset:0;display:none;
background:rgba(0,0,0,.8);
align-items:center;justify-content:center;
}
.modal.open{display:flex}
.modalCard{
background:#111826;
padding:25px;border-radius:20px;
width:350px;
}
footer{text-align:center;padding:30px;color:var(--muted)}
</style>
</head>

<body>
<div class="bg"></div>
<div class="fog"></div>

<header>
<div class="top">
<div class="brand">
<b>В зоне особого внимания</b>
<span>ОПЕРАЦИЯ АКТИВНА</span>
</div>
<div style="display:flex;gap:10px;flex-wrap:wrap;">
<a class="btn" href="tel:+79606807571" id="telBtn">📞 Телефон</a>
<a class="btn secondary" target="_blank" href="https://t.me/+OFnKA4lfoEc2ZWNi" id="tgBtn">Telegram</a>
<a class="btn secondary" target="_blank" href="https://vk.com/dvsomedved" id="vkBtn">VK</a>
<button class="btn danger" id="adminBtn">🔒 ДОСТУП</button>
</div>
</div>
</header>

<section class="hero">
<h1>Вы не проходите игру —<br>вы выполняете <span class="pulse">миссию</span>.</h1>
<p>Сектор зафиксировал сигнал. Ваша группа проходит маршрут, выполняет задания и завершает операцию.</p>
<div class="tags">
<span class="tag">Команда от 5 человек</span>
<span class="tag">Тактический маршрут</span>
<span class="tag">Инструктор на связи</span>
<span class="tag">Контроль безопасности</span>
</div>
</section>

<section class="section">
<h3>Регистрация группы</h3>
<form id="leadForm">
<input required name="name" placeholder="Имя">
<input required name="phone" placeholder="Телефон">
<textarea name="comment" placeholder="Комментарий"></textarea>
<button class="btn">Активировать участие</button>
<div class="ok" id="okBox">Сигнал принят. Группа внесена в систему.</div>
</form>
</section>

<section class="section">
<h3>Атмосфера</h3>
<div class="grid">
<div class="shot"><img src="images/atmo1.jpg"></div>
<div class="shot"><img src="images/atmo2.jpg"></div>
<div class="shot"><img src="images/atmo3.jpg"></div>
</div>
</section>

<section class="section admin" id="adminSection"></section>

<div class="modal" id="modal">
<div class="modalCard">
<h3>Доступ к системе</h3>
<input type="password" id="pass" placeholder="Пароль">
<button class="btn" id="loginBtn">Войти</button>
</div>
</div>

<footer>© 2025 Оперативный штаб</footer>

<script>
const ADMIN_PASSWORD="12345";
const KEY="zoov_v5";

function load(){return JSON.parse(localStorage.getItem(KEY)||"[]")}
function save(d){localStorage.setItem(KEY,JSON.stringify(d))}

function log(type,data={}){
let arr=load();
arr.unshift({time:new Date().toISOString(),type,...data});
save(arr);
if(localStorage.getItem("auth")==="1") renderAdmin();
}

telBtn.onclick=()=>log("Телефон");
tgBtn.onclick=()=>log("Telegram");
vkBtn.onclick=()=>log("VK");

leadForm.onsubmit=function(e){
e.preventDefault();
let fd=new FormData(this);
log("Заявка",{name:fd.get("name"),phone:fd.get("phone")});
this.reset();
okBox.classList.add("show");
setTimeout(()=>okBox.classList.remove("show"),3000);
};

adminBtn.onclick=()=>modal.classList.add("open");

loginBtn.onclick=function(){
if(pass.value===ADMIN_PASSWORD){
localStorage.setItem("auth","1");
modal.classList.remove("open");
renderAdmin();
}else alert("Неверный пароль");
};

function renderAdmin(){
adminSection.classList.add("active");
let data=load();
adminSection.innerHTML=`
<h3>Панель управления</h3>
<button onclick="clearAll()" class="btn danger">Очистить</button>
<table>
<tr><th>Дата</th><th>Тип</th><th>Имя</th><th>Телефон</th></tr>
${data.map(x=>`
<tr>
<td>${new Date(x.time).toLocaleString()}</td>
<td>${x.type}</td>
<td>${x.name||""}</td>
<td>${x.phone||""}</td>
</tr>`).join("")}
</table>`;
}

function clearAll(){
if(confirm("Очистить журнал?")){
localStorage.removeItem(KEY);
renderAdmin();
}
}
</script>
</body>
</html>
