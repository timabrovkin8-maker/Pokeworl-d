
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>PokeWorld</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101426;color:white;font-family:Arial;text-align:center}
header{background:#e53935;padding:22px;font-size:28px;font-weight:bold}
h2{color:#ffd54f}
main{padding:16px}
.panel{background:#202b49;border-radius:18px;padding:18px;margin:15px 0}
.cards{display:flex;justify-content:center;flex-wrap:wrap;gap:12px}
.card{background:linear-gradient(145deg,#ffe082,#ff9800);color:#222;border-radius:15px;padding:15px;width:135px}
.pokemon{font-size:55px}
button{background:#e53935;color:white;border:0;border-radius:12px;padding:14px 20px;font-size:16px;margin:8px;cursor:pointer}
button:active{transform:scale(.95)}
button:disabled{opacity:.45}
#message,#promoMessage{color:#ffd54f;font-weight:bold}
.battle-arena{background:linear-gradient(135deg,#26385e,#141b35);border:2px solid #ffd54f}
.fighter{display:inline-block;background:white;color:#222;border-radius:15px;padding:12px;margin:8px;min-width:110px;width:40%;max-width:180px;vertical-align:middle}
.fighter .pokemon{font-size:48px}
.hp{background:#555;border-radius:10px;height:14px;overflow:hidden}
.hp-fill{background:#4caf50;height:100%;width:100%;transition:width .3s}
.attack-btn{background:#7b42c5}
select{padding:12px;border-radius:10px;font-size:16px}
</style>
</head>
<body>
<header>🔴 PokeWorld</header>
<main>
<h2>Мир покемонов</h2>
<p>Собирай карточки и становись мастером!</p>

<div class="panel">
<h3>⭐ Твой профиль</h3>
<p>Карточек: <span id="count">3</span></p>
<p>Монет: <span id="coins">100</span> 🪙</p>
</div>

<div class="panel">
<h3>🎴 Моя коллекция</h3>
<div class="cards" id="collection">
<div class="card"><div class="pokemon">⚡</div><b>Пикачу</b><p>Электро</p></div>
<div class="card"><div class="pokemon">🔥</div><b>Чармандер</b><p>Огонь</p></div>
<div class="card"><div class="pokemon">🌿</div><b>Бульбазавр</b><p>Трава</p></div>
</div>
</div>

<div class="panel">
<h3>🎁 Получить карточку</h3>
<p>Одна попытка стоит 20 монет</p>
<button onclick="getCard()">Открыть карточку</button>
<p id="message"></p>
</div>

<div class="panel">
<h3>🎟️ Промокоды</h3>
<p>Введи секретный код и получи награду!</p>
<input id="promoInput" type="text" maxlength="24" placeholder="ВВЕДИ ПРОМОКОД"
autocomplete="off" autocapitalize="characters"
style="width:min(100%,280px);padding:13px;border:0;border-radius:10px;font-size:16px;text-align:center;text-transform:uppercase">
<br>
<button onclick="redeemPromo()">Активировать код</button>
<p id="promoMessage" aria-live="polite"></p>
<details style="text-align:left;margin-top:12px">
<summary style="cursor:pointer;color:#ffd54f">Мои использованные коды</summary>
<p id="usedPromos">Пока нет использованных кодов.</p>
</details>
</div>

<div class="panel battle-arena">
<h3>⚔️ Арена покемонов</h3>
<p>Выбери своего бойца:</p>
<select id="fighterSelect" onchange="selectFighter()">
<option value="Пикачу">Пикачу ⚡</option>
<option value="Чармандер">Чармандер 🔥</option>
<option value="Бульбазавр">Бульбазавр 🌿</option>
<option value="Сквиртл">Сквиртл 💧</option>
<option value="Вульпикс">Вульпикс 🦊</option>
<option value="Дратини">Дратини 🐉</option>
</select>

<div>
<div class="fighter">
<div class="pokemon" id="myPokemon">⚡</div>
<b id="myName">Пикачу</b>
<p id="myHPText">100 / 100 HP</p>
<div class="hp"><div class="hp-fill" id="myHP"></div></div>
</div>
<div class="fighter">
<div class="pokemon" id="enemyPokemon">🐉</div>
<b id="enemyName">Противник</b>
<p id="enemyHPText">100 / 100 HP</p>
<div class="hp"><div class="hp-fill" id="enemyHP"></div></div>
</div>
</div>

<button onclick="startBattle()">⚔️ Начать бой!</button>
<br>
<button class="attack-btn" onclick="attack(15)">⚡ Электрошок</button>
<button class="attack-btn" onclick="attack(30)">🌩️ Гром</button>
<p id="battleMessage">Выбери покемона и начни бой!</p>
</div>

<div class="panel">
<h3>🎮 Мини-игра</h3>
<p>Нажми на кнопку как можно больше раз!</p>
<h2 id="score">0</h2>
<button onclick="tap()">НАЖМИ!</button>
<p>Каждые 10 нажатий дают 5 монет</p>
</div>

<p style="font-size:12px;color:#aaa">
PokeWorld — неофициальный фан-проект. Не связан с Nintendo или Pokémon.
</p>
</main>

<script>
let coins=100;
let count=3;
let score=0;

const pokemon=[
["💧","Сквиртл","Вода"],
["⚡","Пикачу","Электро"],
["🔥","Чармандер","Огонь"],
["🌿","Бульбазавр","Трава"],
["🦊","Вульпикс","Огонь"],
["🐉","Дратини","Дракон"]
];

function update(){
document.getElementById("coins").textContent=coins;
document.getElementById("count").textContent=count;
}

function getCard(){
if(coins<20){
document.getElementById("message").textContent="Не хватает монет!";
return;
}
coins-=20;
let p=pokemon[Math.floor(Math.random()*pokemon.length)];
addPokemonCard(p);
document.getElementById("message").textContent="Новая карточка: "+p[1]+"!";
update();
}

function tap(){
score++;
document.getElementById("score").textContent=score;
if(score%10===0){
coins+=5;
update();
}
}

const promoCodes={
"POKE2026":{type:"coins",amount:200,label:"200 монет"},
"ASHKETCHUM":{type:"coins",amount:150,label:"150 монет"},
"PIKACHU100":{type:"card",pokemon:["⚡","Пикачу","Электро"],label:"карточка Пикачу"},
"FIREPOWER":{type:"coins",amount:100,label:"100 монет"},
"WATERKING":{type:"card",pokemon:["💧","Сквиртл","Вода"],label:"карточка Сквиртла"},
"DRAGON2026":{type:"card",pokemon:["🐉","Дратини","Дракон"],label:"редкая карточка Дратини"},
"MASTERBALL":{type:"coins",amount:300,label:"300 монет"},
"POKEGIFT":{type:"coins",amount:250,label:"250 монет"},
"ULTRARARE":{type:"card",pokemon:["🐉","Дратини","Дракон"],label:"суперредкая карточка"},
"NEWPLAYER":{type:"coins",amount:500,label:"500 монет"},
"GOLDENPOKE":{type:"coins",amount:400,label:"400 монет"},
"LEGENDARY":{type:"card",pokemon:["🐉","Дратини","Дракон"],label:"легендарная карточка"},
"POKEWORLDVIP":{type:"coins",amount:1000,label:"1000 монет"},
"COLLECTOR":{type:"cards",amount:5,label:"5 случайных карточек"},
"SECRET777":{type:"coins",amount:777,label:"777 монет"}
};

let usedPromos=[];
try{
usedPromos=JSON.parse(localStorage.getItem("pokeworld_used_promos")||"[]");
if(!Array.isArray(usedPromos))usedPromos=[];
}catch(e){usedPromos=[];}

function addPokemonCard(p){
const card=document.createElement("div");
card.className="card";
const emoji=document.createElement("div");
emoji.className="pokemon";
emoji.textContent=p[0];
const name=document.createElement("b");
name.textContent=p[1];
const type=document.createElement("p");
type.textContent=p[2];
card.append(emoji,name,type);
document.getElementById("collection").appendChild(card);
count++;
}

function renderUsedPromos(){
document.getElementById("usedPromos").textContent=
usedPromos.length?usedPromos.join(", "):"Пока нет использованных кодов.";
}

function redeemPromo(){
const input=document.getElementById("promoInput");
const message=document.getElementById("promoMessage");
const code=input.value.trim().toUpperCase();

if(!code){
message.textContent="Сначала введи промокод.";
return;
}
if(!promoCodes[code]){
message.textContent="Такого промокода нет. Проверь написание!";
return;
}
if(usedPromos.includes(code)){
message.textContent="Ты уже использовал этот промокод.";
return;
}

const reward=promoCodes[code];
if(reward.type==="coins"){
coins+=reward.amount;
}else if(reward.type==="card"){
addPokemonCard(reward.pokemon);
}else if(reward.type==="cards"){
for(let i=0;i<reward.amount;i++){
const p=pokemon[Math.floor(Math.random()*pokemon.length)];
addPokemonCard(p);
}
}

usedPromos.push(code);
try{
localStorage.setItem("pokeworld_used_promos",JSON.stringify(usedPromos));
}catch(e){}
update();
renderUsedPromos();
message.textContent="🎉 Готово! Получена награда: "+reward.label+"!";
input.value="";
}

let myFighter=pokemon[1];
let myHealth=100;
let enemyHealth=100;
let battleActive=false;

function selectFighter(){
const name=document.getElementById("fighterSelect").value;
myFighter=pokemon.find(p=>p[1]===name)||pokemon[1];
document.getElementById("myPokemon").textContent=myFighter[0];
document.getElementById("myName").textContent=myFighter[1];
}

function startBattle(){
const enemies=pokemon.filter(p=>p[1]!==myFighter[1]);
const enemy=enemies[Math.floor(Math.random()*enemies.length)];
myHealth=100;
enemyHealth=100;
battleActive=true;
document.getElementById("enemyPokemon").textContent=enemy[0];
document.getElementById("enemyName").textContent=enemy[1];
document.getElementById("battleMessage").textContent="Бой начался! Выбирай атаку!";
updateBattle();
}

function updateBattle(){
document.getElementById("myHP").style.width=myHealth+"%";
document.getElementById("enemyHP").style.width=enemyHealth+"%";
document.getElementById("myHPText").textContent=myHealth+" / 100 HP";
document.getElementById("enemyHPText").textContent=enemyHealth+" / 100 HP";
}

function attack(damage){
if(!battleActive){
document.getElementById("battleMessage").textContent="Сначала начни бой!";
return;
}
enemyHealth=Math.max(0,enemyHealth-damage);
if(enemyHealth<=0){
battleActive=false;
coins+=20;
document.getElementById("battleMessage").textContent="🏆 Победа! Ты получил 20 монет!";
updateBattle();
update();
return;
}
const enemyDamage=Math.floor(Math.random()*16)+5;
myHealth=Math.max(0,myHealth-enemyDamage);
if(myHealth<=0){
battleActive=false;
document.getElementById("battleMessage").textContent="😵 Поражение! Попробуй ещё раз!";
}else{
document.getElementById("battleMessage").textContent=
"Ты атаковал! Противник ответил атакой на "+enemyDamage+" урона!";
}
updateBattle();
}

update();
renderUsedPromos();
selectFighter();
updateBattle();
</script>
</body>
</html>

