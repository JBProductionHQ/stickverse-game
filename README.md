<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<meta name="theme-color" content="#101827">
<title>STICKVERSE | JB PRODUCTION</title>
<style>
*{box-sizing:border-box}
html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#101827;color:white;font-family:Arial,sans-serif;touch-action:none}
#game{position:relative;width:100%;height:100%;overflow:hidden;background:#101827}
canvas{display:block;width:100%;height:100%;background:#17283a}
.screen{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;padding:18px;background:linear-gradient(135deg,rgba(8,15,29,.94),rgba(17,38,55,.92));z-index:5;overflow:auto}
.panel{width:min(720px,100%);max-height:95%;overflow:auto;background:rgba(14,25,42,.96);border:1px solid #48617d;border-radius:20px;padding:24px;text-align:center;box-shadow:0 15px 50px #0008}
h1{font-size:clamp(34px,8vw,64px);margin:5px 0;color:#ffca55;letter-spacing:3px;text-shadow:0 4px 0 #7b3d19}
h2{color:#ffca55;margin:8px 0 14px}
p{line-height:1.5;color:#d4dfec}
.small{font-size:12px;color:#9fb1c6}
button{border:0;border-radius:12px;padding:13px 18px;background:#f5ad35;color:#172033;font-weight:900;font-size:15px;cursor:pointer;touch-action:none}
button:active{transform:scale(.96)}
.primary{background:linear-gradient(135deg,#ffda72,#ff9f27);min-width:180px}
.secondary{background:#31465f;color:white}
.hero-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px;margin:18px 0}
.hero-card{border:2px solid #344b64;background:#1b2c43;border-radius:15px;padding:13px 8px;cursor:pointer}
.hero-card.selected{border-color:#ffc34d;background:#39445a;box-shadow:0 0 18px #ffbd4266}
.hero-icon{font-size:40px;display:block;margin-bottom:5px}
.hero-card strong{display:block;color:#ffcf68;font-size:18px}
.hero-card small{display:block;color:#c7d5e4;margin-top:5px}
#hud{position:absolute;top:8px;left:8px;right:8px;z-index:2;display:none;pointer-events:none}
.hudtop{display:flex;justify-content:space-between;gap:8px;align-items:flex-start}
.hudbox{background:#101c2bdc;border:1px solid #61738a;border-radius:10px;padding:7px 10px;font-size:12px;min-width:100px}
.bar{height:9px;width:120px;max-width:30vw;background:#334155;border-radius:10px;overflow:hidden;margin-top:4px}
.fill{height:100%;width:100%;background:#49d17d;transition:width .1s}
#powerFill{background:#4cc9f0}
#controls{position:absolute;inset:auto 0 12px 0;display:none;z-index:3;justify-content:space-between;align-items:flex-end;padding:0 14px;pointer-events:none}
.control-group{display:flex;gap:9px;align-items:flex-end;pointer-events:auto}
.ctrl{width:57px;height:57px;border-radius:50%;padding:0;background:#253b56eF;color:white;border:2px solid #8ba6c3;font-size:19px;box-shadow:0 4px 10px #0008}
.ctrl.action{width:58px;height:58px;background:#a83d35;border-color:#ffb2a5}
.ctrl.special{background:#6741a5;border-color:#d0aaff}
.ctrl.defend{background:#287a79;border-color:#9cffff}
.ctrl.jump{background:#2365a2;border-color:#9bd5ff}
.ctrl span{display:block;font-size:9px;margin-top:2px}
#toast{position:absolute;top:23%;left:50%;transform:translateX(-50%);z-index:4;background:#101c2beF;padding:10px 18px;border:1px solid #ffc34d;border-radius:20px;font-weight:bold;display:none;white-space:nowrap;pointer-events:none}
#pauseBtn{position:absolute;right:10px;top:76px;z-index:3;display:none;padding:8px 12px}
@media (orientation:portrait){
 .panel{padding:16px}
 .hero-grid{gap:8px}
 .ctrl{width:50px;height:50px;font-size:16px}
 .ctrl span{font-size:8px}
 #controls{padding:0 8px;bottom:9px}
 .control-group{gap:5px}
 .hudbox{font-size:10px;padding:6px}
 .bar{width:85px}
}
</style>
</head>
<body>
<div id="game">
<canvas id="canvas"></canvas>

<div id="hud">
 <div class="hudtop">
  <div class="hudbox">
   <strong id="heroName">MATCH</strong>
   <div>HEALTH</div><div class="bar"><div id="healthFill" class="fill"></div></div>
   <div>POWER</div><div class="bar"><div id="powerFill" class="fill"></div></div>
  </div>
  <div class="hudbox" style="text-align:center">
   <strong id="waveText">WAVE 1</strong><br>
   <span id="scoreText">SCORE: 0</span><br>
   <span id="villageText">VILLAGE: 100%</span>
  </div>
 </div>
</div>

<button id="pauseBtn" class="secondary">Ⅱ PAUSE</button>
<div id="toast"></div>

<div id="controls">
 <div class="control-group">
  <button class="ctrl" data-hold="left">◀<span>LEFT</span></button>
  <button class="ctrl" data-hold="right">▶<span>RIGHT</span></button>
 </div>
 <div class="control-group">
  <button class="ctrl jump" data-action="jump">⬆<span>JUMP</span></button>
  <button class="ctrl defend" data-hold="defend">🛡<span>GUARD</span></button>
  <button class="ctrl action" data-action="attack">⚔<span>ATTACK</span></button>
  <button class="ctrl special" data-action="special">✦<span>POWER</span></button>
 </div>
</div>

<div class="screen" id="intro">
 <div class="panel">
  <div class="small">AN ORIGINAL PROJECT BY JB PRODUCTION</div>
  <h1>STICKVERSE</h1>
  <p>A world of living matchsticks, brave heroes and dangerous enemies.</p>
  <p>It started with an idea. JB Smart imagined a world where matchsticks and toothpicks could come alive, fight together and protect their home.</p>
  <h2>THE ADVENTURE BEGINS</h2>
  <p>Your mission is to defend the Wooden Village. Choose your hero, defeat the enemies and face the boss.</p>
  <button class="primary" id="goSelect">CHOOSE YOUR HERO</button>
  <p class="small">Use touch controls on mobile or keyboard controls on computer.</p>
 </div>
</div>

<div class="screen" id="selection" style="display:none">
 <div class="panel">
  <div class="small">JB PRODUCTION PRESENTS</div>
  <h2>CHOOSE YOUR HERO</h2>
  <p>Every hero has a different fighting ability. Choose wisely!</p>
  <div class="hero-grid" id="heroGrid">
   <div class="hero-card selected" data-hero="0">
    <span class="hero-icon">🔥</span><strong>MATCH</strong>
    <small>Fire Blast<br>Ember Burst</small>
   </div>
   <div class="hero-card" data-hero="1">
    <span class="hero-icon">⚡</span><strong>PICK</strong>
    <small>Speed Dash<br>Quick Dash</small>
   </div>
   <div class="hero-card" data-hero="2">
    <span class="hero-icon">🛡️</span><strong>ROUNDY</strong>
    <small>Heavy Shield<br>Stone Shockwave</small>
   </div>
   <div class="hero-card" data-hero="3">
    <span class="hero-icon">✨</span><strong>PINNY</strong>
    <small>Rapid Strike<br>Piercing Strike</small>
   </div>
  </div>
  <p id="heroDescription">MATCH: A brave fire fighter who blasts enemies with burning energy.</p>
  <button class="primary" id="startGame">ENTER THE VILLAGE</button>
  <p class="small">You can restart and choose another hero at any time.</p>
 </div>
</div>

<div class="screen" id="pauseScreen" style="display:none">
 <div class="panel">
  <h2>GAME PAUSED</h2>
  <p>Take a breath, hero. The village is waiting.</p>
  <button class="primary" id="resumeGame">CONTINUE</button>
  <button class="secondary" id="restartPause">RESTART</button>
 </div>
</div>

<div class="screen" id="endScreen" style="display:none">
 <div class="panel">
  <h1 id="endTitle">MISSION COMPLETE</h1>
  <h2 id="endSubtitle">THE VILLAGE IS SAFE!</h2>
  <p id="endMessage">You have defended the Wooden Village.</p>
  <p id="finalScore">SCORE: 0</p>
  <button class="primary" id="playAgain">PLAY AGAIN</button>
  <button class="secondary" id="chooseAgain">CHANGE HERO</button>
 </div>
</div>
</div>

<script>
(() => {
"use strict";

const canvas=document.getElementById("canvas");
const ctx=canvas.getContext("2d");
const W=960,H=540;
let scale=1,ox=0,oy=0;

function resize(){
 const dpr=Math.min(window.devicePixelRatio||1,2);
 canvas.width=Math.floor(innerWidth*dpr);
 canvas.height=Math.floor(innerHeight*dpr);
 scale=Math.min(canvas.width/W,canvas.height/H);
 ox=(canvas.width-W*scale)/2;
 oy=(canvas.height-H*scale)/2;
}
addEventListener("resize",resize);
resize();

const heroes=[
 {name:"MATCH",color:"#ff8b35",power:"EMBER BURST",desc:"A brave fire fighter who blasts enemies with burning energy.",damage:25,speed:3.5},
 {name:"PICK",color:"#55d7e9",power:"QUICK DASH",desc:"A fast hero who rushes through enemies with lightning speed.",damage:22,speed:4.8},
 {name:"ROUNDY",color:"#9cb1cf",power:"STONE SHOCKWAVE",desc:"A strong defender who releases a powerful ground shockwave.",damage:34,speed:2.8},
 {name:"PINNY",color:"#c68cff",power:"PIERCING STRIKE",desc:"A quick fighter who sends a sharp energy strike through enemies.",damage:20,speed:3.7}
];

let selected=0,player=null,enemies=[],particles=[],score=0,village=100;
let wave=1,kills=0,gameState="menu",lastTime=0,spawnTimer=0;
let attackTimer=0,specialTimer=0,hitFlash=0,toastTimer=0;
let bossSpawned=false,keys={},hold={left:false,right:false,defend:false};
let cameraShake=0;

const $=id=>document.getElementById(id);
const show=(id)=>$(id).style.display="flex";
const hide=(id)=>$(id).style.display="none";

function toast(message){
 $("toast").textContent=message;
 $("toast").style.display="block";
 toastTimer=1.6;
}

function chooseHero(index){
 selected=index;
 document.querySelectorAll(".hero-card").forEach(card=>{
  card.classList.toggle("selected",Number(card.dataset.hero)===index);
 });
 $("heroDescription").textContent=heroes[index].name+": "+heroes[index].desc;
}

document.querySelectorAll(".hero-card").forEach(card=>{
 card.addEventListener("click",()=>chooseHero(Number(card.dataset.hero)));
});

$("goSelect").onclick=()=>{
 hide("intro");show("selection");gameState="select";
};
$("startGame").onclick=()=>startGame();
$("resumeGame").onclick=()=>pauseGame(false);
$("restartPause").onclick=()=>startGame();
$("playAgain").onclick=()=>startGame();
$("chooseAgain").onclick=()=>{
 hide("endScreen");show("selection");gameState="select";
};
$("pauseBtn").onclick=()=>pauseGame(true);

function startGame(){
 selected=Math.max(0,Math.min(3,selected));
 const hero=heroes[selected];
 player={x:150,y:405,vx:0,vy:0,hp:100,maxHp:100,power:100,
  facing:1,onGround:true,invuln:0,attack:0,defend:false,
  specialEffect:0,run:0};
 enemies=[];particles=[];
 score=0;village=100;wave=1;kills=0;
 spawnTimer=1;attackTimer=0;specialTimer=0;bossSpawned=false;
 gameState="playing";
 hide("intro");hide("selection");hide("pauseScreen");hide("endScreen");
 $("hud").style.display="block";
 $("controls").style.display="flex";
 $("pauseBtn").style.display="block";
 $("heroName").textContent=hero.name;
 toast("DEFEND THE WOODEN VILLAGE!");
 updateHud();
}

function pauseGame(pause){
 if(pause && gameState==="playing"){
  gameState="paused";show("pauseScreen");
 }else if(!pause && gameState==="paused"){
  gameState="playing";hide("pauseScreen");
 }
}

function finishGame(won){
 gameState=won?"won":"lost";
 $("controls").style.display="none";
 $("pauseBtn").style.display="none";
 $("hud").style.display="none";
 $("endTitle").textContent=won?"MISSION COMPLETE":"MISSION FAILED";
 $("endSubtitle").textContent=won?"THE VILLAGE IS SAFE!":"THE VILLAGE NEEDS YOU!";
 $("endMessage").textContent=won?
  "You defeated the boss and protected the Wooden Village. You are a true STICKVERSE hero!":
  "Your hero has fallen. Choose your fighter and try again.";
 $("finalScore").textContent="FINAL SCORE: "+score;
 show("endScreen");
}

function updateHud(){
 if(!player)return;
 $("healthFill").style.width=Math.max(0,player.hp)+"%";
 $("powerFill").style.width=Math.max(0,player.power)+"%";
 $("scoreText").textContent="SCORE: "+score;
 $("waveText").textContent=wave===4?"BOSS FIGHT":"WAVE "+wave;
 $("villageText").textContent="VILLAGE: "+Math.max(0,Math.round(village))+"%";
}

function addParticle(x,y,color,count=8){
 for(let i=0;i<count;i++){
  const a=Math.random()*Math.PI*2;
  const speed=1+Math.random()*4;
  particles.push({x,y,vx:Math.cos(a)*speed,vy:Math.sin(a)*speed-1,
   life:.35+Math.random()*.55,color,size:2+Math.random()*4});
 }
}

function spawnEnemy(boss=false){
 const hp=boss?260:35+wave*10;
 enemies.push({
  x:boss?790:700+Math.random()*220,y:405,
  hp,maxHp:hp,speed:boss?0.7:0.8+Math.random()*.5,
  damage:boss?18:8+wave*2,
  size:boss?1.9:1,
  boss,attack:0,hit:0,flash:0,
  color:boss?"#a23c5e":["#79bf61","#d46c53","#8c83c8"][Math.floor(Math.random()*3)]
 });
 if(boss)toast("THE VILLAGE BOSS HAS ARRIVED!");
}

function doAttack(){
 if(gameState!=="playing"||!player||player.attack>.12)return;
 player.attack=.32;
 let hit=false;
 enemies.forEach(e=>{
  const distance=Math.abs(e.x-player.x);
  const inFront=(e.x-player.x)*player.facing>-35;
  if(distance<105*e.size && inFront){
   e.hp-=heroes[selected].damage;
   e.hit=.22;
   addParticle(e.x,e.y-40,"#ffd166",9);
   hit=true;
   if(e.hp<=0){
    score+=e.boss?500:100;
    kills++;
    addParticle(e.x,e.y-30,e.color,18);
   }
  }
 });
 enemies=enemies.filter(e=>e.hp>0);
 if(hit)toast("HIT!");
}

function doSpecial(){
 if(gameState!=="playing"||!player||player.power<35||player.specialEffect>0)return;
 player.power-=35;
 player.specialEffect=.65;
 const hero=heroes[selected];
 const range=selected===1?300:selected===2?260:360;
 enemies.forEach(e=>{
  if(Math.abs(e.x-player.x)<range){
   e.hp-=hero.damage*(selected===2?1.5:1.2);
   e.hit=.3;
   if(selected===1)e.x+=player.facing*80;
   addParticle(e.x,e.y-35,hero.color,14);
   if(e.hp<=0){score+=e.boss?500:100;kills++;}
  }
 });
 enemies=enemies.filter(e=>e.hp>0);
 cameraShake=selected===2?12:6;
 toast(hero.power+"!");
}

function jump(){
 if(gameState==="playing"&&player&&player.onGround){
  player.vy=-12;player.onGround=false;
 }
}

function inputAction(action){
 if(action==="jump")jump();
 if(action==="attack")doAttack();
 if(action==="special")doSpecial();
}

document.querySelectorAll("[data-action]").forEach(btn=>{
 btn.addEventListener("pointerdown",e=>{
  e.preventDefault();inputAction(btn.dataset.action);
 });
});

document.querySelectorAll("[data-hold]").forEach(btn=>{
 const key=btn.dataset.hold;
 btn.addEventListener("pointerdown",e=>{
  e.preventDefault();hold[key]=true;
 });
 const release=()=>hold[key]=false;
 btn.addEventListener("pointerup",release);
 btn.addEventListener("pointercancel",release);
 btn.addEventListener("lostpointercapture",release);
});

addEventListener("pointerup",()=>{hold.left=false;hold.right=false;hold.defend=false;});
addEventListener("pointercancel",()=>{hold.left=false;hold.right=false;hold.defend=false;});

addEventListener("keydown",e=>{
 const k=e.key.toLowerCase();
 keys[k]=true;
 if(["arrowleft","arrowright","arrowup"," "].includes(k))e.preventDefault();
 if(k===" "||k==="arrowup"||k==="w")jump();
 if(k==="j"||k==="z")doAttack();
 if(k==="k"||k==="x")doSpecial();
 if(k==="escape"||k==="p"){
  if(gameState==="playing")pauseGame(true);
  else if(gameState==="paused")pauseGame(false);
 }
});
addEventListener("keyup",e=>keys[e.key.toLowerCase()]=false);

function update(dt){
 if(toastTimer>0){
  toastTimer-=dt;
  if(toastTimer<=0)$("toast").style.display="none";
 }
 if(gameState!=="playing")return;
 const p=player;
 const hero=heroes[selected];
 const left=hold.left||keys.arrowleft||keys.a;
 const right=hold.right||keys.arrowright||keys.d;
 p.defend=hold.defend||keys.shift;
 p.vx=0;
 if(left){p.vx=-hero.speed;p.facing=-1;}
 if(right){p.vx=hero.speed;p.facing=1;}
 if(left||right)p.run+=dt*12;
 p.x+=p.vx*60*dt;
 p.x=Math.max(35,Math.min(925,p.x));
 p.vy+=.65*60*dt;
 p.y+=p.vy*60*dt;
 if(p.y>=405){p.y=405;p.vy=0;p.onGround=true;}
 p.attack=Math.max(0,p.attack-dt);
 p.specialEffect=Math.max(0,p.specialEffect-dt);
 p.invuln=Math.max(0,p.invuln-dt);
 p.power=Math.min(100,p.power+5*dt);
 if(p.defend)p.power=Math.min(100,p.power+3*dt);
 
 spawnTimer-=dt;
 if(wave<4 && spawnTimer<=0 && enemies.length<4+wave){
  spawnEnemy(false);
  spawnTimer=2.2-wave*.25;
 }
 if(wave===4&&!bossSpawned){
  spawnEnemy(true);bossSpawned=true;
 }

 enemies.forEach(e=>{
  const dx=p.x-e.x;
  const dist=Math.abs(dx);
  if(dist>55*e.size){
   e.x+=Math.sign(dx)*e.speed*60*dt;
  }else{
   e.attack-=dt;
   if(e.attack<=0){
    e.attack=1.1;
    if(p.invuln<=0){
     const damage=p.defend?e.damage*.22:e.damage;
     p.hp-=damage;
     p.invuln=.45;
     addParticle(p.x,p.y-35,"#ff7777",7);
     cameraShake=5;
    }
   }
  }
  e.hit=Math.max(0,e.hit-dt);
  e.flash=Math.max(0,e.flash-dt);
 });
 enemies=enemies.filter(e=>e.hp>0);
 
 if(enemies.length===0){
  if(wave<4){
   if(spawnTimer<0.3){
    wave++;
    spawnTimer=1.5;
    toast(wave===4?"FINAL BOSS!":"WAVE "+wave+" INCOMING!");
   }
  }else if(bossSpawned){
   finishGame(true);
  }
 }
 
 if(p.hp<=0)finishGame(false);
 if(village<=0)finishGame(false);
 
 particles.forEach(pt=>{
  pt.x+=pt.vx;pt.y+=pt.vy;pt.vy+=.15;
  pt.life-=dt;
 });
 particles=particles.filter(pt=>pt.life>0);
 cameraShake=Math.max(0,cameraShake-dt*20);
 updateHud();
}

function drawBackground(){
 const sky=ctx.createLinearGradient(0,0,0,H);
 sky.addColorStop(0,"#75b5d1");sky.addColorStop(.65,"#c1d9c0");sky.addColorStop(1,"#647c48");
 ctx.fillStyle=sky;ctx.fillRect(0,0,W,H);
 // distant hills
 ctx.fillStyle="#5b8b6d";
 ctx.beginPath();ctx.moveTo(0,350);
 for(let x=0;x<=W;x+=80)ctx.lineTo(x,315+Math.sin(x*.012)*35);
 ctx.lineTo(W,H);ctx.lineTo(0,H);ctx.fill();
 // trees
 for(let i=0;i<11;i++){
  const x=i*105+25;
  ctx.fillStyle="#65452d";ctx.fillRect(x,250,13,120);
  ctx.fillStyle=i%2?"#286348":"#36774a";
  ctx.beginPath();ctx.arc(x+6,245,40,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.arc(x-15,265,26,0,Math.PI*2);ctx.fill();
 }
 // village houses
 for(let i=0;i<5;i++){
  const x=70+i*190;
  ctx.fillStyle="#9a6039";ctx.fillRect(x,310,100,82);
  ctx.fillStyle="#633d2d";
  ctx.beginPath();ctx.moveTo(x-12,312);ctx.lineTo(x+50,260);ctx.lineTo(x+112,312);ctx.fill();
  ctx.fillStyle="#e6c17b";ctx.fillRect(x+38,344,25,48);
  ctx.fillStyle="#8bd4ef";ctx.fillRect(x+10,326,20,18);
 }
 // ground
 ctx.fillStyle="#526b3b";ctx.fillRect(0,405,W,135);
 ctx.fillStyle="#718b4a";ctx.fillRect(0,405,W,8);
 for(let i=0;i<65;i++){
  const x=(i*83)%W;
  ctx.strokeStyle="#344e31";ctx.lineWidth=2;
  ctx.beginPath();ctx.moveTo(x,415);ctx.lineTo(x-5,405);ctx.stroke();
 }
 // village flag
 ctx.fillStyle="#d4d2b7";ctx.fillRect(38,180,5,225);
 ctx.fillStyle="#e7ad43";ctx.beginPath();ctx.moveTo(43,185);ctx.lineTo(105,200);ctx.lineTo(43,220);ctx.fill();
}

function drawStick(x,y,color,scaleSize=1,facing=1,run=0,attack=0,defend=false,flash=false){
 ctx.save();ctx.translate(x,y);ctx.scale(scaleSize*facing,scaleSize);
 const bob=Math.sin(run)*3;
 ctx.translate(0,bob);
 ctx.lineCap="round";ctx.lineJoin="round";
 ctx.strokeStyle=flash?"#fff":color;ctx.lineWidth=7;
 // legs
 const step=Math.sin(run)*12;
 ctx.beginPath();ctx.moveTo(0,-7);ctx.lineTo(-9+step,-1);ctx.lineTo(-14+step,13);ctx.stroke();
 ctx.beginPath();ctx.moveTo(0,-7);ctx.lineTo(9-step,-1);ctx.lineTo(14-step,13);ctx.stroke();
 // body
 ctx.beginPath();ctx.moveTo(0,-10);ctx.lineTo(0,-55);ctx.stroke();
 // arms
 ctx.beginPath();ctx.moveTo(0,-45);
 if(attack>0){ctx.lineTo(27,-37);ctx.lineTo(48,-43);}
 else if(defend){ctx.lineTo(19,-61);ctx.lineTo(27,-53);}
 else{ctx.lineTo(-20,-28+step*.3);}
 ctx.stroke();
 ctx.beginPath();ctx.moveTo(0,-45);ctx.lineTo(-18,-27-step*.3);ctx.stroke();
 // head
 ctx.fillStyle="#f4d4a2";ctx.beginPath();ctx.arc(0,-69,13,0,Math.PI*2);ctx.fill();
 ctx.strokeStyle="#382c25";ctx.lineWidth=2;ctx.stroke();
 ctx.fillStyle="#1b1b1b";ctx.beginPath();ctx.arc(4,-71,2,0,Math.PI*2);ctx.fill();
 ctx.restore();
}

function drawPlayer(){
 const p=player;if(!p)return;
 const hero=heroes[selected];
 if(p.invuln>0&&Math.floor(performance.now()/75)%2===0)return;
 drawStick(p.x,p.y,hero.color,1,p.facing,p.run,p.attack,p.defend,false);
 if(p.specialEffect>0){
  ctx.strokeStyle=hero.color;ctx.lineWidth=5;ctx.globalAlpha=.7;
  ctx.beginPath();ctx.arc(p.x,p.y-35,65+(1-p.specialEffect)*100,0,Math.PI*2);ctx.stroke();
  ctx.globalAlpha=1;
 }
 if(p.attack>0){
  ctx.strokeStyle="#fff1a3";ctx.lineWidth=8;
  ctx.beginPath();ctx.arc(p.x+p.facing*40,p.y-44,25,-1,1);ctx.stroke();
 }
}

function drawEnemies(){
 enemies.forEach(e=>{
  const s=e.size;
  if(e.boss){
   ctx.fillStyle="#681e3b";ctx.fillRect(e.x-35,e.y-125,70,9);
   ctx.fillStyle="#f04c66";ctx.fillRect(e.x-35,e.y-125,70*Math.max(0,e.hp/e.maxHp),9);
  }else{
   ctx.fillStyle="#17202c";ctx.fillRect(e.x-20,e.y-91,40,5);
   ctx.fillStyle="#ef6262";ctx.fillRect(e.x-20,e.y-91,40*Math.max(0,e.hp/e.maxHp),5);
  }
  drawStick(e.x,e.y,e.hit>0?"#fff":e.color,s,-1,performance.now()*.008, e.attack<.2?.2:0,false,false);
  if(e.boss){
   ctx.fillStyle="#fff";ctx.font="bold 13px Arial";ctx.textAlign="center";
   ctx.fillText("VILLAGE BOSS",e.x,e.y-145);
  }
 });
}

function drawParticles(){
 particles.forEach(p=>{
  ctx.globalAlpha=Math.max(0,p.life);
  ctx.fillStyle=p.color;
  ctx.beginPath();ctx.arc(p.x,p.y,p.size,0,Math.PI*2);ctx.fill();
 });
 ctx.globalAlpha=1;
}

function draw(){
 ctx.setTransform(1,0,0,1,0,0);
 ctx.clearRect(0,0,canvas.width,canvas.height);
 ctx.setTransform(scale,0,0,scale,ox,oy);
 ctx.save();
 if(cameraShake>0)ctx.translate((Math.random()-.5)*cameraShake,(Math.random()-.5)*cameraShake);
 drawBackground();
 if(player)drawPlayer();
 drawEnemies();
 drawParticles();
 ctx.restore();
 if(gameState==="menu"||gameState==="select"){
  ctx.fillStyle="#ffffff22";ctx.font="bold 22px Arial";ctx.textAlign="center";
  ctx.fillText("AN ORIGINAL PROJECT BY JB PRODUCTION",W/2,500);
 }
}

function loop(time){
 const dt=Math.min((time-lastTime)/1000||0,.033);
 lastTime=time;
 update(dt);
 draw();
 requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
})();
</script>
</body>
</html>
