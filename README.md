# sony_game[sonya_game_1.html](https://github.com/user-attachments/files/36769544/sonya_game_1.html)
<!DOCTYPE html><html lang="ru"><head><meta charset="utf-8"><title>Наша история</title>
<meta name="claude:search" content="Романтическая интерактивная пиксель-арт история про Соню и Стаса: от медленного танца на дискотеке до признания. Выбираешь ответы мышью, играет музыка, сцены оживают. Похоже на кинематографичную визуальную новеллу.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@600;800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);--bg:#120a1e;--ui:#3a2010;--ink:#fff3e0;--ac:#ff9a3a;--gold:#ffd9a0}
html,body{height:100%;margin:0;background:var(--bg);color:var(--ink);font-family:'Nunito','Trebuchet MS',sans-serif;font-weight:600}
body{display:grid;place-items:center;overflow:hidden}
#w{position:relative;width:min(100vw,calc(100vh*16/9));aspect-ratio:16/9;container-type:inline-size;overflow:hidden;user-select:none;background:#000}
canvas{width:100%;height:100%;image-rendering:pixelated;display:block}
#vg{position:absolute;inset:0;pointer-events:none;background:radial-gradient(ellipse at center,transparent 60%,rgba(0,0,0,.45))}
#box{position:absolute;left:4cqw;right:4cqw;bottom:2.6cqw;display:none;background:rgba(48,26,12,.9);border:.22cqw solid #f0b050;border-radius:2.6cqw;box-shadow:0 0 1.8cqw #ff9a2a88,inset 0 0 2.4cqw #b0601a55;padding:1.8cqw 3cqw;min-height:9cqw;backdrop-filter:blur(3px)}
#nm{position:absolute;top:-2.8cqw;left:1.8cqw;background:#5a3214;color:#fff;padding:.7cqw 3cqw;font-size:2.2cqw;font-weight:800;border:.22cqw solid #f0b050;border-radius:2.2cqw;box-shadow:0 0 1.2cqw #ff9a2a88}
#box.nar #tx{font-style:italic;color:#e8d8ff}
#tx{font-size:2.3cqw;line-height:1.5}
#box:after{content:"▼";position:absolute;right:1.2cqw;bottom:.6cqw;font-size:1.6cqw;color:#ffc060;animation:b 1s infinite}
@keyframes b{50%{transform:translateY(.4cqw)}}
#ch{position:absolute;inset:0;display:none;flex-direction:column;align-items:flex-end;justify-content:center;gap:1.4cqw;padding:0 4cqw 6cqw 0;box-sizing:border-box}
#ch.big{background:rgba(10,4,20,.45)}
#ch button,.btn{font:inherit;font-weight:800;font-size:2.2cqw;line-height:1.4;color:var(--ink);background:rgba(48,26,12,.9);border:.22cqw solid #d8963a;border-radius:3cqw;padding:1.1cqw 3cqw;min-width:26cqw;max-width:60cqw;cursor:pointer;box-shadow:0 0 1.2cqw #c8781a88;transition:.15s}#ch button:first-child{border-color:#ffc860;box-shadow:0 0 1.6cqw #ffa028bb}#ch button:first-child:before{content:"♥ ";color:#ff7a4a}
#ch button:hover,.btn:hover{background:#9a5a14;border-color:#ffe090;box-shadow:0 0 2cqw #ffb030cc;transform:translateY(-.2cqw)}#w.cold #box{background:rgba(14,30,56,.9);border-color:#d8ecff;box-shadow:0 0 1.8cqw #6ab8ffaa,inset 0 0 2.4cqw #2a6ab055}#w.cold #nm{background:#1c3858;border-color:#d8ecff;box-shadow:0 0 1.2cqw #6ab8ffaa}#w.cold #ch button{background:rgba(14,30,56,.9);border-color:#bfe0ff;box-shadow:0 0 1.2cqw #4a98ff88}#w.cold #ch button:hover{background:#2a5a9a}
.scr{position:absolute;inset:0;display:none;flex-direction:column;align-items:center;justify-content:center;gap:2cqw;text-align:center;background:rgba(14,6,26,.9);padding:4cqw}
.scr h1{font-size:4cqw;margin:0;color:var(--ac);text-shadow:.4cqw .4cqw #000;line-height:1.4}.scr p{font-size:1.6cqw;line-height:1.8;margin:0}
#ttl{position:absolute;inset:0;display:none;align-items:center;justify-content:center;flex-direction:column;gap:2cqw;background:#000;text-align:center}
#ttl b{font-size:1.8cqw;color:var(--gold)}#ttl span{font-size:3cqw}
#gear{position:absolute;top:1cqw;right:1cqw;font-size:2.4cqw;background:#0008;border:0;color:var(--ink);cursor:pointer;padding:.6cqw 1cqw;z-index:5}
#set{position:absolute;top:5cqw;right:1cqw;background:var(--ui);border:.3cqw solid var(--gold);padding:1.5cqw;display:none;font-size:1.3cqw;z-index:5;line-height:2.4}
#set input{width:14cqw;vertical-align:middle}
#chat{position:absolute;left:30cqw;right:30cqw;top:6cqw;display:none;flex-direction:column;gap:1cqw}
.bub{font-size:1.5cqw;padding:1cqw 1.4cqw;border:.3cqw solid #000;max-width:75%;line-height:1.6}.bub.s{align-self:flex-end;background:#ffb3c1;color:#3a1020}.bub.t{align-self:flex-start;background:#cfe8ff;color:#10283a}
</style></head><body>
<div id="w"><canvas id="cv" width="1280" height="720"></canvas><div id="vg"></div>
<div id="chat"></div><div id="ch"></div>
<div id="box"><div id="nm"></div><div id="tx"></div></div>
<div id="ttl"><b></b><span></span></div>
<button id="gear" aria-label="Настройки звука">⚙</button>
<div id="set">Общая <input id="v_a" type="range" min="0" max="1" step=".05" value="1"><br>Музыка <input id="v_m" type="range" min="0" max="1" step=".05" value=".7"><br>Эффекты <input id="v_s" type="range" min="0" max="1" step=".05" value=".8"><br><label><input id="mu" type="checkbox"> Выключить звук</label><br><button id="sty" class="btn" style="font-size:1.3cqw;padding:.5cqw 1.2cqw;min-width:0">Стиль персонажей: 3</button></div>
<div class="scr" id="menu" style="display:flex"><h1>Наша история</h1><p>Интерактивная история для Сони ❤️</p><button class="btn" id="b1">Начать</button><button class="btn" id="b2" style="display:none">Продолжить</button><p style="font-size:1.1cqw;opacity:.7">Нажимай мышью на реплики и варианты ответа. Звук включится после нажатия.</p></div>
<div class="scr" id="over"><h1>Не в этот раз 💔</h1><p>Но у любой истории можно выбрать другой ответ.</p><button class="btn" id="r1">Попробовать ещё раз</button><button class="btn" id="r2">Начать с начала</button></div>
<div class="scr" id="end"><h1>Конец ❤️</h1><p>Но на самом деле это только начало.</p><button class="btn" id="e1">Пройти снова</button></div>
</div>
<script>
const $=s=>document.querySelector(s),cv=$('#cv'),g=cv.getContext('2d');g.imageSmoothingEnabled=false;
const R=(x,y,w,h,c)=>{g.fillStyle=c;g.fillRect(Math.round(x),Math.round(y),w,h)};
const sleep=ms=>new Promise(r=>setTimeout(r,ms)),nf=()=>new Promise(r=>requestAnimationFrame(r));
const rnd=i=>{const x=Math.sin(i*127.1)*43758.5;return x-Math.floor(x)};
const hx=h=>[1,3,5].map(i=>parseInt(h.substr(i,2),16)),mix=(a,b,t)=>{a=hx(a);b=hx(b);return`rgb(${a.map((v,i)=>v+(b[i]-v)*t|0)})`};
let T=0,A={},P=[],W={bg:'',sx:0,sp:0,gy:160,f:1,ft:1,bus:null},C={z:1,x:160,y:90,tz:1,tx:160,ty:90};
const NM={stas:'Стас',sonya:'Соня',g1:'Подруга',g2:'Подруга',g3:'Подруга',blond:'Коля'};
const CH={
stas:{skin:'#f4c9a0',hair:'#7a4a2a',hl:'#9a6038',top:'#e8e4ea',pants:'#2e2830',shoe:'#eee',wide:1,bang:1},
sonya:{skin:'#f6d0b0',hair:'#734a2e',hl:'#8c6040',top:'#f2eef4',pants:'#2c3c70',shoe:'#eee',long:1,flare:1,print:1,blush:1},
g1:{skin:'#f4c9a0',hair:'#3a2a20',top:'#e86a8a',pants:'#3a3a55',shoe:'#ddd',long:1},
g2:{skin:'#f6d0b0',hair:'#c8a050',top:'#6ab0e0',pants:'#444',shoe:'#ddd',long:1},
g3:{skin:'#e8b890',hair:'#1c1c24',top:'#9a7ad8',pants:'#2a4a5a',shoe:'#ddd',long:1},
blond:{skin:'#f4c9a0',hair:'#e8d080',hl:'#f8e8a0',top:'#4a6a4a',pants:'#333',shoe:'#ddd',wide:1,bang:1}};
function drawActor(a){if(a.v===0)return;const c=CH[a.k],p=a.pose,sit=p=='sit',walk=p=='walk',oy=sit?6:0;
const w=walk?Math.sin(T*.2):0,b=(p=='idle'||sit||p=='cold')?Math.round(Math.sin(T*.06+a.x)):0;
let dx=0,dy=0;if(p=='hug'||p=='dance')dx=Math.sin(T*.05)*1.5;if(p=='cold')dx=Math.sin(T*2)*.8;if(p=='laugh')dy=-Math.abs(Math.sin(T*.3))*3;
g.save();g.translate(Math.round(a.x+dx),Math.round(a.y+dy));g.scale(a.d,1);
g.globalAlpha=.3;R(-10,-1,20,2,'#000');g.globalAlpha=1;
if(sit){R(-4,-9,13,5,c.pants);R(8,-10,5,6,c.shoe)}else{const l=w*3;
if(c.flare){R(-5+l,-15,5,10,c.pants);R(-6+l,-6,7,5,c.pants);R(1-l,-15,5,10,c.pants);R(0-l,-6,7,5,c.pants)}else{R(-6+l,-15,6,14,c.pants);R(0-l,-15,6,14,c.pants)}
R(-6+l,-2,8,2,c.shoe);R(0-l,-2,8,2,c.shoe);R(-6+l,-1,8,1,'#444');R(0-l,-1,8,1,'#444')}
const ty=-28+oy+b;
if(c.long)R(-11,ty-19,9,34,c.hair);
R(c.wide?-7:-6,ty,c.wide?14:12,14,c.top);if(c.print)R(-2,ty+3,5,5,'#8a8a9a');
const fw=a.h||p=='hug'||p=='kiss'||p=='dance'||p=='hold',ax=w*3;
if(fw){R(1,ty+3,9,3,c.top);R(8,ty+3,4,3,c.skin)}else{R(-2+ax,ty,3,4,c.top);R(-2+ax,ty+4,3,7,c.skin)}
const hy=ty-17+(p=='laugh'?1:0);
R(-9,hy-1,18,19,'#3a2218');R(-8,hy,16,17,c.skin);R(-9,hy-3,18,7,c.hair);R(-8,hy+14,16,3,'#00000014');
if(c.bang){R(-9,hy,10,5,c.hair);R(-9,hy-3,18,2,c.hl||c.hair);R(1,hy+2,5,2,c.hair)}else{R(-9,hy,4,12,c.hair);R(-4,hy-3,12,4,c.hl||c.hair)}
R(-4,hy+7,3,5,'#2a1a28');R(2,hy+7,3,5,'#2a1a28');R(-4,hy+7,1,2,'#fff');R(2,hy+7,1,2,'#fff');R(-3,hy+10,1,1,'#8a6a98');R(3,hy+10,1,1,'#8a6a98');
if(c.blush||p=='blush'||p=='cold'||p=='laugh')R(4,hy+11,3,2,'#f08a8a');
const open=(a.talk||a.chat||p=='laugh')&&((T+a.x|0)>>3)&1;
if(p=='kiss'){}else if(open)R(1,hy+13,3,2,'#a33');else if(p=='smile'||p=='laugh'||p=='blush'||p=='hug')R(0,hy+13,5,1,'#a44'),R(5,hy+12,1,1,'#a44');else R(1,hy+13,3,1,'#a55');
g.restore()}
const IMG={};
function imgbg(n){const im=IMG[n];if(!im||!im.naturalWidth)return false;W.noact=1;g.imageSmoothingEnabled=true;g.drawImage(im,0,0,320,180);g.imageSmoothingEnabled=false;
g.globalCompositeOperation='lighter';
if(n=='disco'){const p=.5+.5*Math.sin(T*.06),gr=g.createRadialGradient(160,12,2,160,12,60);gr.addColorStop(0,'rgba(220,160,255,'+(.25+.2*p)+')');gr.addColorStop(1,'rgba(120,40,200,0)');g.fillStyle=gr;g.fillRect(0,0,320,90);
for(let i=0;i<5;i++){const a=T*.015+i*1.3,x=160+Math.cos(a)*120,y=70+Math.sin(a*1.4)*25;g.globalAlpha=.07;R(x-14,y-8,28,16,['#ff5ab4','#7a5aff','#5ac8ff'][i%3])}g.globalAlpha=1;
for(let i=0;i<14;i++){g.globalAlpha=.5+.5*Math.sin(T*.1+i*2);R(145+rnd(i)*30,3+rnd(i+5)*20,1,1,'#fff')}g.globalAlpha=1}
g.globalCompositeOperation='source-over';
if(n=='final'){const st=W.st||0;g.globalAlpha=st*.45;R(0,0,320,180,'#0a0620');g.globalAlpha=1;for(let i=0;i<30;i++){g.globalAlpha=st*(.4+.6*Math.abs(Math.sin(T*.04+i)));R(rnd(i)*320,rnd(i+4)*60,1,1,'#fff')}g.globalAlpha=1}
return true}

function sky(a,b){for(let i=0;i<12;i++){g.fillStyle=mix(a,b,i/11);g.fillRect(0,i*15,320,16)}}
function city(par,base,col,seed,hm){const s=W.sx*par;for(let i=-1;i<14;i++){const k=Math.floor(s/26)+i,x=i*26-(s%26),h=20+rnd(k+seed)*hm;R(x,base-h,25,h,col);for(let r=0;r<h-8;r+=9)for(let c=0;c<2;c++)if(rnd(k*9+r+c+seed)>.55)R(x+5+c*10,base-h+5+r,4,5,'#ffcf6a')}}
function lamps(y){for(let i=0;i<5;i++){const x=((i*100-W.sx)%500+500)%500-30;R(x,y-100,3,100,'#1a1420');R(x-4,y-102,12,4,'#1a1420');g.globalAlpha=.22+Math.sin(T*.1+i)*.03;R(x-12,y-100,28,60,'#ffd890');g.globalAlpha=1;R(x-1,y-101,8,2,'#fff2b0')}}
function street(){R(0,132,320,18,'#2a2638');for(let i=0;i<2;i++){const x=((T*(1.4+i*.5)+i*180)%460)-70;R(x,126,34,10,i?'#c04a4a':'#4a7ac0');R(x+7,122,18,6,i?'#c04a4a':'#4a7ac0');R(x+27,129,6,3,'#ffee99');g.globalAlpha=.25;R(x+33,128,22,6,'#ffee99');g.globalAlpha=1;R(x+4,135,5,5,'#111');R(x+24,135,5,5,'#111')}R(0,150,320,30,'#5a5068');R(0,148,320,3,'#8a8098')}
function dome(x,y,c){R(x+3,y-8,2,8,'#e8c040');R(x+1,y,6,3,c);R(x-1,y+3,10,4,c);R(x-2,y+7,12,3,c);R(x,y+10,8,20,'#d8c8a8')}
function onion(x,y,s,c,d){const q=s/4;R(x+q*.5,y+q*2.5,s-q,q*1.5,c);R(x-q*.3,y+q*1.2,s+q*.6,q*1.6,c);R(x+q*.4,y,s-q*.8,q*1.4,c);R(x+q*1.4,y-q*1.2,q*1.2,q*1.4,c);R(x+q*1.9,y-q*2.4,q*.3,q*1.4,'#e8c040');for(let i=0;i<4;i++)R(x+i*q*1.1+q*.3,y+q*.3,q*.4,q*3.4,d)}
const BG={
disco(){sky('#4a2410','#1e0c06');for(let i=0;i<6;i++){const a=T*.02+i;g.globalAlpha=.18;R(160+Math.cos(a)*130,70+Math.sin(a*1.3)*35,22,14,['#ffb040','#ff7a30','#ffe080'][i%3])}g.globalAlpha=1;
R(159,0,2,14,'#888');R(153,14,14,14,'#ddd');for(let i=0;i<6;i++)R(153+((i*5+T/6)%13|0),14+(i*4)%13,2,2,'#fff');
R(0,142,320,40,'#3a2010');for(let i=0;i<20;i++)for(let j=0;j<3;j++)if((i+j)%2)R(i*16,142+j*13,16,13,'#5a3416');
for(const x of[6,290]){R(x,95,24,50,'#1a0c06');R(x+4,102,16,16,'#3a2010');R(x+4,124,16,16,'#3a2010');R(x+9,108,6,5,'#8a5a20');for(let i=0;i<32;i++){g.globalAlpha=.6+.4*Math.sin(T*.08+i);R(i*10,30+Math.sin(i*.6)*6,2,2,'#ffd070')}g.globalAlpha=1}},
bus(){sky('#5a3020','#ffb050');city(.1,142,'#3a2018',1,60);R(0,150,320,30,'#2f2a3c');R(0,148,320,3,'#4a4458');R(40,60,3,100,'#aaa');R(32,54,20,14,'#3a7ad0');
if(W.bus!=null){W.bus+=(W.busT-W.bus)*.03;const x=W.bus;R(x,56,250,96,'#e8a030');R(x,120,250,6,'#b87818');for(let i=1;i<6;i++)R(x+10+i*38,68,30,32,'#9ad0e8');R(x+8,66,30,86,'#6a98b8');R(x+22,66,2,86,'#3a5a70');R(x+14,132,26,26,'#222');R(x+170,132,26,26,'#222');R(x-3,128,4,8,'#ffee99')}if(W.car!=null){W.car+=(W.carT-W.car)*.035;const c=W.car;R(c,118,112,34,'#e8e2d0');R(c+24,92,66,28,'#e8e2d0');R(c+30,97,26,19,'#9ad0e8');R(c+60,97,24,19,'#9ad0e8');R(c,134,112,4,'#b0a890');R(c+14,140,22,22,'#111');R(c+76,140,22,22,'#111');R(c+108,124,5,8,'#ffee99');g.globalAlpha=.25;R(c+113,126,40,10,'#ffee99');g.globalAlpha=1}lamps(150)},
phone(){g.save();g.beginPath();g.rect(0,0,158,180);g.clip();sky('#0a1030','#1a2a5a');for(let i=0;i<24;i++)R(rnd(i)*158,rnd(i+9)*70,1,1,T%40<30||i%2?'#fff':'#889');
R(24,18,10,10,'#fff4c0');g.globalAlpha=.4;R(22,16,14,14,'#fff4c0');g.globalAlpha=1;
R(0,92,158,60,'#10285a');for(let i=0;i<14;i++)R(18+Math.sin(T*.05+i)*3,96+i*3.5,14-i*.6,1,'#e8e0a0');for(let i=0;i<12;i++)R((i*29+T*.2)%158,98+(i*7)%50,8,1,'#2a4a8a');R(0,92,158,2,'#2a4a8a');
for(const px of[112,14]){R(px,60,4,92,'#2a1a10');for(let k=0;k<6;k++){g.save();g.translate(px+2,60);g.rotate(-1.2+k*.5+Math.sin(T*.03+k)*.04);R(0,-1,22,3,'#1a4a2a');g.restore()}}
R(0,150,158,30,'#3a3048');R(0,148,158,3,'#5a4a68');R(45,151,52,4,'#6a4a30');R(48,155,3,5,'#3a2a1a');R(90,155,3,5,'#3a2a1a');
g.globalAlpha=.22;R(124,40,36,112,'#ffd890');g.globalAlpha=1;R(138,50,3,102,'#111');R(133,46,14,5,'#fff2b0');
g.font='bold 8px monospace';g.fillStyle='#ffd070';g.fillText('АНАПА',8,12);g.restore();
R(162,0,158,180,'#5a3a50');R(190,30,40,50,'#10183a');R(210,30,2,50,'#5a3a50');R(215,42,8,8,'#fff4c0');R(162,157,158,23,'#3a2438');R(215,151,100,8,'#c06a80');R(215,159,100,3,'#6a3a4a');R(288,143,22,8,'#fff');R(158,0,4,180,'#1a1020')},
kazan(){sky('#8a4a28','#ffd080');for(let i=0;i<3;i++){g.globalAlpha=.5;R(((T*.1+i*120)%400)-60,18+i*16,46,6,'#f8c0b0');g.globalAlpha=1}
R(135,16,50,40,'#6a8a8a');R(145,6,30,12,'#6a8a8a');R(158,-2,4,10,'#d4b44a');R(20,56,280,8,'#c8b890');
for(let x=24;x<300;x+=12){R(x,64,6,70,'#d9ccaa');R(x+4,64,2,70,'#b4a584')}street();lamps(150)},
walk(){sky('#6a3418','#ffa840');city(.05,120,'#4a2a1a',2,70);city(.2,132,'#3a2016',5,45);street();lamps(150)},
bridge(){sky('#7a3a20','#ffc060');R(222,78,24,24,'#fff0b0');city(.05,108,'#4a2a1c',5,40);R(0,108,320,52,'#2e5a86');R(0,108,320,8,'#4a7aa0');
for(let i=0;i<18;i++)R((i*37+T*.3)%320,112+(i*7)%40,10+(i%3)*4,1,'#ffe0a0');R(222,108,24,2,'#ffd890');R(0,132,320,3,'#2a2038');for(let x=0;x<320;x+=20)R(x,132,2,28,'#2a2038');R(0,158,320,22,'#4a3428');R(0,156,320,3,'#5a4a68');lamps(160)},
metro(){R(0,0,320,180,'#cfc8b8');R(0,30,320,16,'#7a2a3a');R(0,58,320,70,'#1a1a28');
if(W.tr!=null){W.tr+=(0-W.tr)*.04;R(W.tr,66,320,56,'#7a8aa0');for(let i=0;i<8;i++)R(W.tr+10+i*40,74,28,20,'#ffe8a0');R(W.tr,104,320,3,'#d04050')}
for(const x of[30,240]){R(x,0,16,150,'#a8a090');R(x+12,0,4,150,'#8a8272')}for(let i=0;i<6;i++){R(20+i*55,6,26,3,'#fff8d0')}R(0,128,320,52,'#8a8478');R(0,150,320,3,'#e8c030');R(0,153,320,27,'#9a9488')},
train(){R(0,0,320,180,'#3a2a4a');R(50,25,220,80,W.day?'#8ac0e8':'#0a0c20');for(let i=0;i<10;i++){const x=((i*50-T*(2+(W.tsp||0)))%500+500)%500-100;R(x,60+(i%3)*14,3,3,W.day?'#fff':'#ffd890');R(x,96,40,9,W.day?'#4a7a4a':'#06081a')}R(50,22,220,3,'#1a1226');R(50,105,220,3,'#1a1226');R(158,25,3,80,'#1a1226');
R(0,148,320,32,'#4a2a3a');if(W.night){R(40,142,240,10,'#8aa0c8');R(48,138,22,5,'#fff');R(0,140,12,12,'#2a1a30')}else R(100,128,130,22,'#7a3a4a');g.globalAlpha=W.night?.3:.1;R(0,0,320,180,'#000');g.globalAlpha=1},
station(){W.stn==2?sky('#78b0e0','#e8f0f8'):sky('#2a3868','#f0a878');R(0,0,320,24,'#1c2438');for(let x=0;x<320;x+=40)R(x,0,3,70,'#303c58');R(120,36,80,16,'#111');g.font='6px monospace';g.fillStyle='#f90';g.fillText(W.stn==2?'МОСКВА 11:00':'СПб 06:00',124,47);
R(0,76,320,54,'#c8ccd8');for(let x=6;x<320;x+=40){R(x,84,24,18,'#ffe8a0');R(x+28,84,6,40,'#8a8ea0')}R(0,112,320,3,'#c04050');R(0,130,320,50,'#6a6478');R(0,172,320,2,'#e8c030');lamps(150)},
moscow(){sky('#6aaae0','#d8ecf8');for(let i=0;i<3;i++){const cx=((T*.08+i*130)%400)-60;R(cx,14+i*12,50,8,'#fff');R(cx+10,10+i*12,30,6,'#fff')}
city(.03,128,'#a0a8c0',7,40);R(0,100,320,34,'#a8402e');for(let x=0;x<320;x+=10)R(x,95,6,7,'#a8402e');for(let x=0;x<320;x+=20)R(x,108,1,26,'#8a3322');R(0,120,320,1,'#8a3322');
R(236,30,26,72,'#b04a34');R(240,44,18,14,'#f4ead0');R(248,46,2,8,'#222');R(233,22,32,10,'#2a6a4a');R(238,10,22,12,'#2a6a4a');R(247,-2,4,12,'#2a6a4a');R(247,-6,4,4,'#e03030');
R(50,92,110,20,'#e8d8b0');for(let i=0;i<9;i++)R(54+i*12,96,5,12,'#c8604a');R(96,52,22,44,'#e8d8b0');for(let i=0;i<5;i++)R(96,58+i*8,22,2,'#c8604a');
onion(92,30,28,'#c8483a','#f0e0c0');onion(56,64,16,'#c04a3a','#8a2a1a');onion(124,58,18,'#3a6ac0','#1a3a8a');onion(142,70,14,'#e8b030','#b07810');onion(76,72,12,'#c04a8a','#8a2a5a');
R(0,134,320,46,'#7a6a6a');for(let y=138;y<180;y+=8)for(let x=((y/8)%2)*6-(W.sx%12);x<320;x+=12)R(x,y,10,1,'#5a4a4a');lamps(150)},
rest(){R(0,0,320,180,'#6a3a2a');R(0,120,320,60,'#3a2018');R(20,30,60,60,'#1a2040');for(let i=0;i<5;i++)R(24+i*11,36,4,3,'#ffd890');
g.font='bold 13px monospace';g.fillStyle=T%90<80?'#ff5a9a':'#a03060';g.fillText('LOVE IN',196,40);for(const x of[90,160,230]){R(x,0,1,24,'#222');R(x-6,24,14,5,'#e8a030');g.globalAlpha=.15;R(x-18,29,38,50,'#ffd890');g.globalAlpha=1}
R(138,138,44,3,'#c8a070');R(158,141,4,19,'#8a6a40');R(145,133,12,3,'#d8a050');R(145,131,12,2,'#6a3a1a');R(145,129,12,2,'#e8c060');R(165,133,12,3,'#d8a050');R(165,131,12,2,'#6a3a1a');R(165,129,12,2,'#e8c060')},
cinema(){R(0,0,320,180,'#0c0614');const fl=['#4a6aa0','#a06a4a','#4a8a6a','#8a4a8a'][(T/50|0)%4];g.globalAlpha=.08;g.fillStyle='#fff';g.beginPath();g.moveTo(0,10);g.lineTo(262,30);g.lineTo(262,125);g.fill();g.globalAlpha=1;
R(262,30,50,95,'#ddd');R(264,32,46,91,fl);g.globalAlpha=.1+Math.sin(T*.1)*.03;R(180,20,140,140,fl);g.globalAlpha=1;
for(let i=0;i<4;i++)R(10+i*34,118,16,24,['#3a1a2a','#1a2a3a','#2a2a1a','#3a2a3a'][i]);R(0,155,320,25,'#1a0a22');for(let i=0;i<7;i++){const x=65+i*30;R(x-10,150,22,5,'#6a1a3a');R(x-13,125,5,30,'#6a1a3a')}},
rink(){sky('#2a3a6a','#8aa8d0');for(let i=0;i<8;i++){R(i*45+10,70,6,50,'#2a1c2a');R(i*45-2,50,30,30,'#dfe8f4');R(i*45+4,40,18,16,'#dfe8f4')}
g.beginPath();for(let x=0;x<320;x+=4)R(x,20+Math.sin(x*.05)*6,2,2,['#ff6a6a','#ffd35a','#6aff9a','#6ab0ff'][((x/4)+(T/20|0))%4|0]);
R(0,126,320,10,'#3a5a8a');R(0,136,320,44,'#bfe0f0');for(let i=0;i<9;i++)R(i*40-10,142+(i*13)%30,26,1,'#fff');
g.fillStyle='#fff';for(let i=0;i<70;i++)g.fillRect((rnd(i)*320+T*.4*(1+rnd(i+3)))%320,(rnd(i+7)*180+T*.8*(.5+rnd(i+5)))%180,1,1)},
final(){sky('#2a1a4a','#e8805a');const st=W.st||0;g.globalAlpha=st;R(0,0,320,180,'#0a0620');for(let i=0;i<40;i++)R(rnd(i)*320,rnd(i+4)*90,1,1,T%50<40||i%3?'#fff':'#99a');g.globalAlpha=1;
for(let i=0;i<3;i++){g.globalAlpha=.5*(1-st);R(((T*.08+i*120)%400)-60,20+i*18,50,6,'#f0a0a0');g.globalAlpha=1}city(0,135,'#2a1c3e',11,70);
R(0,125,14,40,'#1a1028');R(-12,70,44,60,'#241638');R(4,50,30,40,'#241638');R(0,128,320,3,'#1a1028');for(let x=0;x<320;x+=24)R(x,128,2,24,'#1a1028');R(0,150,320,30,'#3a2040');
for(let x=0;x<320;x+=14)R(x,146-(x%3),2,5,'#4a5a2a');R(110,151,100,4,'#5a3a2a');R(116,155,3,6,'#3a2418');R(200,155,3,6,'#3a2418');
for(let i=0;i<10;i++){g.globalAlpha=.5+Math.sin(T*.05+i)*.4;R(40+rnd(i)*240+Math.sin(T*.02+i)*8,100+rnd(i+2)*45+Math.cos(T*.03+i)*5,2,2,'#ffee80')}g.globalAlpha=1}};
let STY=3;$('#sty').onclick=e=>{STY=STY%3+1;e.target.textContent='Стиль персонажей: '+STY};
CH.v1={skin:'#f4c9a0',hair:'#c0392b',top:'#3a8a5a',pants:'#333',shoe:'#ccc',long:1};CH.v2={skin:'#e8b890',hair:'#222',top:'#c04a4a',pants:'#2a3a5a',shoe:'#ccc',wide:1,bang:1};CH.v3={skin:'#f6d0b0',hair:'#e8d080',top:'#4a6ac0',pants:'#444',shoe:'#ccc',long:1};CH.v4={skin:'#c8946a',hair:'#1a1a1a',top:'#e8a030',pants:'#222',shoe:'#ccc',wide:1};
const dk=(h,t)=>mix(h,'#000000',t),lt=(h,t)=>mix(h,'#ffffff',t);
function drawActor2(a){if(a.v===0)return;const c=CH[a.k],p=a.pose,sit=p=='sit',walk=p=='walk',oy=sit?7:0,S=[0,1.3,1.4,1.35][STY]*(c.sc||1);
const w=walk?Math.sin(T*.2):0,b=(p=='idle'||sit||p=='cold')?Math.sin(T*.06+a.x)*.8:0;
let dx=0,dy=0;if(p=='hug'||p=='dance')dx=Math.sin(T*.05)*1.5;if(p=='cold')dx=Math.sin(T*2)*.8;if(p=='laugh')dy=-Math.abs(Math.sin(T*.3))*3;
const sk=c.skin,sd=dk(sk,.12),hr=c.hair,hd=dk(hr,.3),hl=c.hl||lt(hr,.25),rk0=W.bg=='rink'&&(a.k=='stas'||a.k=='sonya'),top=rk0?'#202028':c.top,td=dk(top,.14),pn=c.pants,pd=dk(pn,.25);
g.save();g.translate(Math.round(a.x+dx),Math.round(a.y+dy));g.scale(a.d*S,S*(STY==3?1.2:1));if(p=='lie')g.rotate(-Math.PI/2);
if(!g.shadowOffsetX&&!g.shadowOffsetY){g.globalAlpha=.18;R(-12,-2,24,3,'#000');R(-9,-1,18,2,'#000');g.globalAlpha=1}
if(sit){R(-4,-10,15,6,pn);R(-4,-5,15,2,pd);R(10,-11,6,7,c.shoe);R(10,-5,6,1,'#999')}
else{const l=w*3.2;for(const k of[1,0]){const x=k?-5+l:1-l,col=k?pd:pn;
if(c.flare){R(x,-16,5,9,col);R(x-1,-8,7,7,col);R(x-1,-3,7,1,lt(col,.1))}else{R(x-1,-16,7,15,col);R(x,-16,1,15,lt(col,.08))}
R(x-1,-3,8,3,rk0?'#f4f4f8':c.shoe);R(x-1,-1,8,1,'#8a8a96');if(rk0){R(x-2,0,11,1,'#b8c8d8');R(x-2,-1,1,2,'#b8c8d8');R(x+7,-1,1,2,'#b8c8d8')}}}
const ty=-30+oy+b;
if(c.long){const sw=Math.sin(T*.05);R(-12+sw,ty-18,10,36,hd);R(-12+sw,ty-18,4,36,hr)}
const bw=c.wide?16:14,bx=c.wide?-8:-7;R(bx,ty,bw,15,top);R(bx+bw-4,ty,4,15,td);R(bx,ty+13,bw,2,td);
if(c.print&&!rk0){R(-3,ty+3,6,6,'#9a9aaa');R(-2,ty+4,4,2,'#5a5a6a');R(-1,ty+7,2,1,'#5a5a6a')}
if(c.wide){R(-4,ty+9,2,1,td);R(2,ty+5,1,2,td)}
const fw=a.h||p=='hug'||p=='kiss'||p=='dance'||p=='hold',ax=w*3;
const ay=Math.round(-33/S+30);if(a.h==2){R(-9,ty+ay,6,4,top);R(-18,ty+ay,10,4,sk);R(-18,ty+ay+3,10,1,sd)}else if(p=='hold'||a.h==1){R(0,ty+ay,10,4,top);R(9,ty+ay,8,4,sk);R(9,ty+ay+3,8,1,sd)}else if(fw){R(0,ty+3,8,4,top);R(7,ty+3,5,4,sk);R(7,ty+6,5,1,sd)}else{R(-3+ax,ty,4,5,top);R(-3+ax,ty+5,4,8,sk);R(-3+ax,ty+12,4,2,sd)}
if(rk0&&a.k=='stas'){['#222','#eee','#888','#222','#eee'].forEach((q,i)=>R(-8+i*3.2,ty-1,3.4,5,q));R(3,ty+4,4,10,'#888');R(3,ty+9,4,2,'#222')}
const hy=ty-19+(p=='laugh'?1:0);
g.save();g.translate(0,hy+18);g.scale([0,1.22,1.04,.95][STY],[0,1.22,1.04,.8][STY]);g.translate(0,-hy-18);R(-10,hy,20,19,sk);R(-10,hy+16,20,3,sd);
if(c.bang){R(-11,hy-4,22,9,hr);R(-12,hy-1,5,12,hr);R(-11,hy-4,22,2,hl);R(-9,hy+4,8,4,hr);R(-1,hy+4,7,3,hr);R(5,hy+4,5,2,hr);R(10,hy,2,6,hr);R(-6,hy-3,6,1,lt(hl,.3))}
else{R(-11,hy-4,22,8,hr);R(-11,hy-4,22,2,hl);R(-12,hy,6,16,hr);R(8,hy+2,3,13,hr);R(-4,hy-3,7,1,lt(hl,.3))}
if(rk0&&a.k=='sonya'){for(let i=0;i<9;i++){R(-6-((i+2)>>1),hy-15+i,i+2,1,'#f4f4f8');R(6-((i+2)>>1),hy-15+i,i+2,1,'#f4f4f8')}R(-11,hy-6,22,9,'#f4f4f8');R(-11,hy,22,2,'#d4d4e0');R(-11,hy+2,2,17,'#e8e8f2');R(-12,hy+18,4,3,'#e8e8f2');R(9,hy+2,2,17,'#e8e8f2');R(8,hy+18,4,3,'#e8e8f2')}
if(c.long||c.blush){R(-6,hy+8,1,2,'#2a1a28');R(5,hy+8,1,2,'#2a1a28')}
R(-5,hy+8,4,6,'#2a1a28');R(2,hy+8,4,6,'#2a1a28');R(-5,hy+8,2,2,'#fff');R(2,hy+8,2,2,'#fff');R(-3,hy+12,1,1,'#9a7a9a');R(4,hy+12,1,1,'#9a7a9a');
if(c.blush||p=='blush'||p=='cold'||p=='laugh'){g.globalAlpha=.7;R(-8,hy+14,3,2,'#f5a0a0');R(5,hy+14,3,2,'#f5a0a0');g.globalAlpha=1}
const open=(a.talk||a.chat||p=='laugh')&&((T+a.x|0)>>3)&1;
if(p!='kiss'){if(open)R(0,hy+16,4,2,'#8a2a3a');else if(p=='smile'||p=='laugh'||p=='blush'||p=='hug'||p=='dance'){R(-1,hy+16,5,1,'#b05060');R(-2,hy+15,1,1,'#b05060');R(4,hy+15,1,1,'#b05060')}else{R(-1,hy+16,5,1,'#b05060');R(-2,hy+15,1,1,'#b05060');R(4,hy+15,1,1,'#b05060')}}
g.restore();if(a.ph){R(-10,ty+1,4,6,top);R(-14,ty-13,4,15,sk);R(-15,hy+2,6,13,'#15151c');R(-14,hy+3,1,9,'#8ad0ff');R(-9,hy+10,3,3,sk)}g.restore()}
function fx(){const cold=W.bg=='rink';g.globalCompositeOperation='lighter';
for(let i=0;i<3;i++){g.globalAlpha=.05+.02*Math.sin(T*.02+i);g.fillStyle=cold?'#bfe0ff':'#ffc870';const x=40+i*110+Math.sin(T*.01+i)*10;g.beginPath();g.moveTo(x,0);g.lineTo(x+30,0);g.lineTo(x+110,180);g.lineTo(x+50,180);g.fill()}
for(let i=0;i<22;i++){const x=(rnd(i)*320+T*.1*(1+rnd(i+1)))%320,y=(rnd(i+9)*180+1620-T*.15*(.5+rnd(i+2)))%180;g.globalAlpha=.25+.25*Math.sin(T*.05+i);R(x,y,1,1,cold?'#fff':'#ffe0a0')}
g.globalCompositeOperation='source-over';g.globalAlpha=1;const v=g.createRadialGradient(160,90,70,160,90,200);v.addColorStop(0,'rgba(0,0,0,0)');v.addColorStop(1,'rgba(20,8,0,.55)');g.fillStyle=v;g.fillRect(0,0,320,180);
g.globalCompositeOperation='soft-light';g.globalAlpha=.25;R(0,0,320,180,cold?'#4a8aff':'#ff9a30');g.globalCompositeOperation='source-over';g.globalAlpha=1}
function heart(x,y,c){R(x,y,2,2,c);R(x+3,y,2,2,c);R(x,y+1,5,2,c);R(x+1,y+3,3,1,c);R(x+2,y+4,1,1,c)}
const hearts=(x,y,n)=>{for(let i=0;i<n;i++)P.push({x:x+(Math.random()-.5)*24,y,vy:.3+Math.random()*.4,l:120+Math.random()*40,c:['#ff5a7a','#ff8aa0','#ffb0c0'][i%3]})};
function loop(){g.setTransform(4,0,0,4,0,0);T++;W.f+=(W.ft-W.f)*.12;for(const k of['z','x','y'])C[k]+=(C['t'+k]-C[k])*.05;W.sx+=W.sp;
g.save();g.translate(160,90);g.scale(C.z,C.z);g.translate(-C.x,-C.y);W.noact=0;(BG[W.bg]||(()=>R(0,0,320,180,'#000')))();
W.noact||Object.values(A).forEach(a=>{if(STY>1){const o=STY==2?5:3;g.shadowColor=STY==2?'#2a1208':'#4a2a3a';g.shadowBlur=0;for(const[x,y]of[[o,0],[-o,0],[0,o],[0,-o]]){g.shadowOffsetX=x;g.shadowOffsetY=y;drawActor2(a)}g.shadowColor='transparent';g.shadowOffsetX=g.shadowOffsetY=0}drawActor2(a)});P=P.filter(p=>p.l>0);for(const p of P){p.y-=p.vy;p.l--;g.globalAlpha=Math.min(1,p.l/30);heart(p.x,p.y,p.c);g.globalAlpha=1}
if(W.hr&&T%8==0)hearts(160,110,1);g.restore();fx();g.globalAlpha=Math.min(1,W.f);R(0,0,320,180,'#000');g.globalAlpha=1;requestAnimationFrame(loop)}
const cam=(z,x,y=90)=>{C.tz=z;C.tx=Math.max(160/z,Math.min(320-160/z,x));C.ty=Math.max(90/z,Math.min(180-90/z,y))};
// ---- AUDIO
let AC,M,MG,SG,vol={a:1,m:.7,s:.8},cur=null,curN='',nx=0,st=0,amb=null,NB;
const mf=n=>440*2**((n-69)/12);
function ainit(){if(AC)return;AC=new(window.AudioContext||window.webkitAudioContext)();M=AC.createGain();MG=AC.createGain();SG=AC.createGain();MG.connect(M);SG.connect(M);M.connect(AC.destination);
NB=AC.createBuffer(1,AC.sampleRate*2,AC.sampleRate);const d=NB.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1;applyVol();setInterval(sched,90);const n=curN,a=curA;curN='';setMusic(n);setAmb(a)}
function applyVol(){if(!AC)return;M.gain.value=$('#mu').checked?0:vol.a;MG.gain.value=vol.m*.5;SG.gain.value=vol.s}
function tone(f,t,d,type,v,dest,a=.01){const o=AC.createOscillator(),e=AC.createGain();o.type=type;o.frequency.value=f;e.gain.setValueAtTime(0,t);e.gain.linearRampToValueAtTime(v,t+a);e.gain.exponentialRampToValueAtTime(.0001,t+d);o.connect(e);e.connect(dest||SG);o.start(t);o.stop(t+d+.05)}
function nb(t,d,f,v,dest,type='bandpass'){const s=AC.createBufferSource(),fl=AC.createBiquadFilter(),e=AC.createGain();s.buffer=NB;fl.type=type;fl.frequency.value=f;e.gain.setValueAtTime(v,t);e.gain.exponentialRampToValueAtTime(.0001,t+d);s.connect(fl);fl.connect(e);e.connect(dest||SG);s.start(t);s.stop(t+d+.05)}
function kick(t,dest){const o=AC.createOscillator(),e=AC.createGain();o.frequency.setValueAtTime(130,t);o.frequency.exponentialRampToValueAtTime(40,t+.15);e.gain.setValueAtTime(.3,t);e.gain.exponentialRampToValueAtTime(.001,t+.2);o.connect(e);e.connect(dest);o.start(t);o.stop(t+.25)}
const TH={
main:{b:68,p:[[60,0],[57,1],[53,0],[55,0]],a:[0,1,2,3,2,1,2,1],l:[2,,3,,2,,1,,3,,2]},
disco:{b:84,p:[[57,1],[53,0],[48,0],[55,0]],a:[0,2,1,2,0,2,1,3],l:[3,,2,,1,,2,,3,,2,,1,,0],d:1},
night:{b:60,p:[[50,1],[46,0],[53,0],[48,0]],a:[0,1,2,1,0,1,2,3],l:[2,,,,3,,,,1,,,,2]},
walk:{b:92,p:[[55,0],[50,0],[52,1],[48,0]],a:[0,1,2,1,3,1,2,1],l:[2,,1,,2,,3,,3,,2,,1,,2]},
kiss:{b:56,p:[[56,0],[49,0],[51,1],[53,0]],a:[0,2,1,2,3,2,1,2],l:[3,,,,2,,,,1,,,,2]},
trip:{b:100,p:[[50,0],[57,0],[59,1],[55,0]],a:[0,1,2,3,2,3,1,2],l:[2,,3,,2,,1,,3,,2,,,,3],d:1},
cinema:{b:50,p:[[57,1],[53,0],[48,0],[55,0]],a:[0,,2,,1,,2],l:[]},
rink:{b:96,p:[[60,0],[57,1],[50,1],[55,0]],a:[0,1,2,3,2,1,2,3],l:[3,,2,,3,,1,,2,,3,,2],o:12,w:'sine'},
finale:{b:66,p:[[53,0],[60,0],[50,1],[58,0]],a:[0,1,2,3,2,1,2,1],l:[3,,2,,3,,2,,3,,1,,2,,3,2]}};
function setMusic(n){if(n==curN)return;curN=n;if(!AC)return;const t=AC.currentTime;if(cur){const o=cur;o.g.gain.cancelScheduledValues(t);o.g.gain.setValueAtTime(o.g.gain.value,t);o.g.gain.linearRampToValueAtTime(0,t+1.8);setTimeout(()=>o.g.disconnect(),2300)}
const g2=AC.createGain();g2.gain.setValueAtTime(0,t);g2.gain.linearRampToValueAtTime(1,t+2);g2.connect(MG);cur={...TH[n],g:g2};nx=t+.15;st=0}
function sched(){if(!cur||AC.state!='running')return;const th=cur,d=60/th.b/2;while(nx<AC.currentTime+.3){const bar=st/8|0,s=st%8,ch=th.p[bar%th.p.length],r=ch[0],ct=[r,r+(ch[1]?3:4),r+7,r+12];
if(s==0){[0,1,2].forEach(i=>tone(mf(ct[i]-12),nx,d*8,'sine',.12,th.g,.6));tone(mf(r-24),nx,d*3,'triangle',.25,th.g)}
if(s==4)tone(mf(r-24),nx,d*2,'triangle',.18,th.g);
if(th.a[s]!=null)tone(mf(ct[th.a[s]]+(th.o||0)),nx,d*2.5,th.w||'triangle',.16,th.g);
const l=th.l[(bar%2)*8+s];if(l!=null)tone(mf(ct[l]+12),nx,d*3,'sine',.14,th.g);
if(th.d){if(s%4==0)kick(nx,th.g);if(s%2==1)nb(nx,.04,6000,.05,th.g)}nx+=d;st++}}
let curA='';
const AMBS={crowd:[500,.5,.09],city:[300,'lowpass',.07],station:[800,.5,.06],rest:[600,.5,.05],train:[220,'lowpass',.1,2.2],cinema:[120,'lowpass',.04],wind:[400,1,.07,.15],rink:[900,1,.05,.2]};
function setAmb(n){curA=n;if(!AC)return;if(amb){const o=amb;o.g.gain.linearRampToValueAtTime(0,AC.currentTime+1);setTimeout(()=>{o.s.stop();o.g.disconnect()},1200);amb=null}
const D=AMBS[n];if(!D)return;const s=AC.createBufferSource(),f=AC.createBiquadFilter(),gn=AC.createGain();s.buffer=NB;s.loop=true;f.type=D[1]=='lowpass'?'lowpass':'bandpass';f.frequency.value=D[0];f.Q.value=typeof D[1]=='number'?D[1]:.7;
gn.gain.setValueAtTime(0,AC.currentTime);gn.gain.linearRampToValueAtTime(D[2],AC.currentTime+1.5);s.connect(f);f.connect(gn);gn.connect(SG);s.start();
if(D[3]){const o=AC.createOscillator(),og=AC.createGain();o.frequency.value=D[3];og.gain.value=D[2]*.8;o.connect(og);og.connect(gn.gain);o.start()}amb={s,g:gn}}
function sfx(n){if(!AC||AC.state!='running')return;const t=AC.currentTime;
if(n=='blip')tone(520+Math.random()*60,t,.05,'triangle',.05);
else if(n=='sel'){tone(660,t,.1,'triangle',.12);tone(880,t+.07,.14,'triangle',.1)}
else if(n=='decide'){[392,523,659,784].forEach((f,i)=>tone(f,t+i*.09,.9,'triangle',.12));tone(130,t,1.2,'sine',.2)}
else if(n=='step')nb(t,.05,900,.06);
else if(n=='ring'){for(let i=0;i<3;i++){tone(440,t+i*1.1,.4,'sine',.1);tone(480,t+i*1.1,.4,'sine',.1);tone(440,t+i*1.1+.5,.4,'sine',.1);tone(480,t+i*1.1+.5,.4,'sine',.1)}}
else if(n=='notify'){tone(880,t,.15,'sine',.15);tone(1175,t+.12,.3,'sine',.15)}
else if(n=='pop'){for(let i=0;i<14;i++)nb(t+i*.08+Math.random()*.05,.04,2500,.1)}
else if(n=='kiss'){tone(700,t,.15,'sine',.08);tone(520,t+.1,.2,'sine',.06)}
else if(n=='hug')nb(t,.2,400,.08);
else if(n=='lose')[392,349,311,262].forEach((f,i)=>tone(f,t+i*.3,.8,'triangle',.14));
else if(n=='final'){[523,659,784,1047,1319,1568].forEach((f,i)=>tone(f,t+i*.15,2.5,'sine',.13,null,.02));tone(262,t,3,'sine',.2)}
else if(n=='skate')nb(t,.5,3500,.04)}
// ---- ENGINE
let click=null;
$('#w').addEventListener('pointerdown',e=>{if(e.target.closest('button,#set'))return;click&&click()});
addEventListener('keydown',e=>{if(e.code=='Space'||e.code=='Enter'){e.preventDefault();click&&click()}});
function say(w,t){return new Promise(r=>{const b=$('#box'),n=$('#nm'),tx=$('#tx');b.style.display='block';b.className=w||'nar';n.textContent=NM[w]||'';n.style.display=w?'block':'none';let i=0,done=0;const a=A[w];if(a)a.talk=1;
const iv=setInterval(()=>{i++;tx.textContent=t.slice(0,i);if(i%3==0)sfx('blip');if(i>=t.length){clearInterval(iv);done=1;if(a)a.talk=0}},26);
click=()=>{if(!done){clearInterval(iv);tx.textContent=t;done=1;if(a)a.talk=0;return}click=null;b.style.display='none';r()}})}
async function choose(opts,big){const i=await new Promise(r=>{const c=$('#ch');c.innerHTML='';c.className=big?'big':'';c.style.display='flex';if(big)sfx('decide');
opts.forEach((o,j)=>{const b=document.createElement('button');b.textContent=o[0];b.onclick=()=>{c.style.display='none';sfx('sel');r(j)};c.appendChild(b)})});
if(opts[i][1]){sfx('decide');await sleep(500);throw'lose'}return i}
const fade=async v=>{W.ft=v;await sleep(650)};
async function sc(bg,mus,am,acts,o={}){await fade(1);$('#w').classList.toggle('cold',bg=='rink');Object.assign(W,{bg,sx:0,sp:0,gy:o.gy||160,bus:null,car:null,tr:null,night:0,day:0,tsp:0,hr:0,st:0});W.busT=0;A={};cam(1,160);C.z=1;C.x=160;C.y=90;
for(const k in acts){const v=acts[k];A[k]={k,x:v[0],y:W.gy,d:v[1]||1,pose:v[2]||'idle',chat:v[3]}}setMusic(mus);setAmb(am);await fade(0)}
async function mv(n,x,sp=1.1){const a=A[n];a.d=x>a.x?1:-1;a.pose='walk';let k=0;while(Math.abs(a.x-x)>1){a.x+=a.d*sp;if(++k%18==0)sfx('step');await nf()}a.pose='idle'}
const both=(...p)=>Promise.all(p);
const stroll=(on,sp=.9)=>{W.sp=on?sp:0;for(const k of['stas','sonya']){A[k].pose=on?'walk':'idle'}};
const pose=(n,p)=>{A[n].pose=p};function hold(){const m=(A.stas.x+A.sonya.x)/2;A.stas.x=m-18;A.sonya.x=m+18;A.stas.d=1;A.sonya.d=-1;pose('stas','hold');pose('sonya','hold');A.stas.h=A.sonya.h=1}
async function pan(x0,x1,ms,z=1.5,y=90){C.z=C.tz=z;C.x=C.tx=Math.max(160/z,Math.min(320-160/z,x0));C.y=C.ty=y;await sleep(400);cam(z,x1,y);await sleep(ms)}
function lead(x=185){A.sonya.x=x-40;A.stas.x=x;A.stas.d=A.sonya.d=1;A.stas.h=2;A.sonya.h=1;pose('stas','idle');pose('sonya','idle')}const nar=t=>say('',t);
function chat(s,t){const c=$('#chat'),b=document.createElement('div');b.className='bub '+s;b.textContent=t;c.appendChild(b);c.style.display='flex';sfx('notify')}
async function title(n,t){const e=$('#ttl');e.firstChild.textContent='Глава '+(n+1);e.lastChild.textContent=t;e.style.display='flex';e.style.opacity=0;e.animate([{opacity:0},{opacity:1}],{duration:700,fill:'forwards'});await sleep(2400);await e.animate([{opacity:1},{opacity:0}],{duration:600,fill:'forwards'}).finished;e.style.display='none'}
// ---- STORY
const CHS=[
['Дискотека',async()=>{
await sc('disco','disco','crowd',{g1:[40,1,'idle',1],g2:[72,1],g3:[100,1,'idle',1],sonya:[132,-1,'idle',1],blond:[250,-1],stas:[285,-1]});
await pan(40,280,5500,1.5);cam(1,160);await nar('Соня стоит в зале дискотеки с тремя подругами и разговаривает с ними.');await say('g1','Смотрите, как сегодня красиво в зале!');cam(1.7,270);
await nar('Неподалёку стоит Стас вместе со своим другом Колей.');await say('stas','Коля, смотри, вон Соня стоит с подругами.');await say('blond','Ну так иди и пригласи её.');await say('stas','Сейчас, дай мне минуту собраться.');cam(1,160);
await nar('Начинается медленный танец. Стас подходит к Соне, чтобы пригласить её.');await mv('stas',172);A.sonya.chat=0;A.sonya.d=1;await say('stas','Соня, пойдём танцевать?');
await choose([['Согласиться'],['Отказаться',1]],1);
await both(mv('sonya',152,.6),mv('stas',172,.6));pose('sonya','hug');pose('stas','hug');A.sonya.d=1;A.stas.d=-1;A.g1.chat=A.g3.chat=0;cam(2,162,110);hearts(162,110,4);
await nar('Они медленно танцуют.');cam(2.2,162,105);await sleep(2000);hearts(162,100,3);await say('sonya','Кажется, время остановилось.');hearts(162,100,3);await sleep(2500);
await say('stas','Соня, ты мне очень нравишься.');
await choose([['Да, ты мне тоже'],['Нет',1]],1);hearts(162,100,8);sfx('hug');await nar('Соня улыбается. Танец заканчивается.');
await sc('bus','disco','city',{sonya:[240,-1],stas:[262,-1]});A.sonya.v=A.stas.v=0;W.bus=340;W.busT=215;await sleep(3500);
await nar('Подъезжает автобус. Стас и Соня выходят из него вместе.');A.sonya.v=A.stas.v=1;await both(mv('sonya',135),mv('stas',170));A.sonya.d=1;A.stas.d=-1;
await say('stas','Ты пойдёшь со мной потом гулять?');
await choose([['Да'],['Нет',1]],1);
await say('sonya','Тогда договорились. Напишешь мне?');await say('stas','Обязательно. До встречи, Соня!');await nar('Они прощаются.');
W.busT=420;W.car=-140;W.carT=70;A.stas.d=1;await mv('stas',200,.8);await sleep(1500);await mv('sonya',110,.8);A.sonya.v=0;W.carT=480;await mv('stas',360);await sleep(1500)}],
['Первая прогулка',async()=>{
await sc('kazan','walk','city',{stas:[30,1],sonya:[290,-1]},{gy:168});
await pan(40,280,4500,1.4,100);cam(1,160);await nar('Стас и Соня договорились встретиться на Невском проспекте возле Казанского собора.');
await nar('Сначала они не могут найти друг друга.');
await both(mv('stas',90),mv('sonya',230));await both(mv('stas',60),mv('sonya',255));await both(mv('stas',115),mv('sonya',215));await both(mv('stas',45),mv('sonya',270));await say('stas','Соня, ты где? Я стою возле колонн.');await say('sonya','А я у самого собора, с другой стороны! Тебя не вижу.');await both(mv('stas',100),mv('sonya',235));
A.stas.d=1;A.sonya.d=-1;await mv('stas',140);await mv('sonya',185);await nar('Наконец они замечают друг друга.');hearts(162,120,6);await say('stas','Вот ты где! Привет.');await say('sonya','Привет! Я тебя уже обыскалась.');
await sc('walk','walk','city',{stas:[150,1],sonya:[185,1]},{gy:168});A.stas.x=140;A.sonya.x=175;stroll(1);
await nar('Они долго гуляют по городу и разговаривают о самых разных мелочах.');cam(1.5,160,110);await sleep(3000);await say('sonya','Смотри, какое красивое небо сегодня.');await say('stas','Да. С тобой даже обычная прогулка кажется особенной.');cam(1,160);await sleep(2000);await nar('Вечерний Петербург тихо светится вокруг.');await say('sonya','Мне сегодня так спокойно. Никуда не хочется спешить.');await sleep(2000);
stroll(0);await sc('bridge','walk','wind',{stas:[140,1],sonya:[175,1]},{gy:172});await pan(40,280,5000,1.3,110);cam(1,160);stroll(1,.5);await sleep(2500);await say('sonya','Смотри, как свет ложится на воду.');await sleep(2500);stroll(0);
await say('stas','Можно я возьму тебя за руку?');
await choose([['Да'],['Нет',1]],1);hold();hearts(160,120,6);await nar('Соня берёт Стаса за руку.');await say('stas','У тебя совсем холодные пальцы.');await say('sonya','Зато с тобой они быстро согреются.');lead();stroll(1,.7);await sleep(7000);stroll(0);await nar('Они продолжают прогулку, доходят до метро и прощаются.')}],
['Предложение встречаться',async()=>{
await sc('phone','night','city',{stas:[72,1,'sit'],sonya:[235,-1,'lie']});A.sonya.y=142;A.stas.ph=A.sonya.ph=1;A.stas.chat=A.sonya.chat=1;await pan(60,250,5000,1.6);cam(1,160);
await nar('Ночь. Стас в Анапе, сидит на скамейке на набережной и разговаривает по телефону с Соней, которая лежит дома на кровати.');sfx('ring');cam(1.7,70,120);await sleep(3000);await say('stas','Алло, Соня? Ты меня слышишь?');cam(1.7,250,120);await say('sonya','Слышу! Привет. Как там у тебя в Анапе?');await say('stas','Тепло, море шумит, звёзды сегодня такие яркие.');await say('sonya','Звучит чудесно. Хотела бы я быть там с тобой.');cam(1,160);await sleep(1000);
await say('stas','Ты будешь со мной встречаться?');
await choose([['Да'],['Нет',1]],1);hearts(160,130,10);await nar('Соня говорит «да». Стас, кажется, улыбается на другом конце провода.');await say('stas','Ты даже не представляешь, как я рад.');await sleep(3000)}],
['Первый поцелуй',async()=>{
await sc('metro','kiss','station',{stas:[120,1],sonya:[170,-1]},{gy:168});W.tr=-320;
await nar('Стас и Соня стоят в метро и прощаются.');await say('stas','Спасибо за сегодня. Я очень рад, что ты пришла.');await say('sonya','Мне тоже было очень хорошо.');
A.stas.x=150;await sleep(700);cam(2.2,160,120);await nar('Стас неожиданно целует Соню.');pose('stas','kiss');pose('sonya','kiss');sfx('kiss');hearts(160,110,10);await sleep(1800);
pose('stas','laugh');pose('sonya','laugh');await nar('Выходит немного неловко и очень мило. Оба смеются.');await say('sonya','Ой... Это было неожиданно!');await say('stas','Прости, не удержался.');cam(1,160);await sleep(2000);
await sc('train','kiss','train',{sonya:[160,1,'sit']});W.tsp=1;await nar('Соня едет домой.');A.sonya.pose='blush';await sleep(6000);
await nar('Она достаёт телефон.');
const i=await choose([['Написать, что было неловко, но она всё равно в восторге'],['Заблокировать Стаса',1]],1);
chat('s','Было неловко, но я всё равно в восторге от произошедшего');await sleep(1800);chat('t','❤️❤️❤️');hearts(160,120,10);await nar('Стас отвечает сердечками.');await sleep(2500);$('#chat').style.display='none';$('#chat').innerHTML=''}],
['Поездка в Москву',async()=>{
await sc('station','trip','station',{stas:[40,1],sonya:[230,-1]});W.stn=1;await nar('Они встречаются со Стасом на вокзале Санкт-Петербурга. Шесть утра.');await both(mv('stas',170),mv('sonya',215));hearts(190,120,5);await say('stas','Доброе утро! Поезд уже подали.');await say('sonya','Доброе утро! Я от волнения почти не спала.');await sleep(1500);await both(mv('stas',340),mv('sonya',330));
await sc('train','trip','train',{stas:[150,1,'sit'],sonya:[190,1,'sit']});W.day=1;W.tsp=2;A.stas.chat=A.sonya.chat=1;await sleep(3000);await say('sonya','Смотри, как быстро всё мелькает за окном.');await say('stas','Скоро уже будем в Москве.');await sleep(3000);
await sc('station','trip','station',{stas:[90,1],sonya:[125,1]});W.stn=2;await both(mv('stas',150),mv('sonya',185));await nar('Они приезжают в Москву. На вокзале одиннадцать утра.');await say('sonya','Вот мы и в Москве!');await say('stas','Пойдём скорее, я уже проголодался.');await sleep(1500);await both(mv('stas',340),mv('sonya',330));
await sc('rest','trip','rest',{stas:[122,1,'sit'],sonya:[198,-1,'sit']});await nar('Они едят бургеры в бургерной Love In.');await say('stas','Говорят, тут самые вкусные бургеры.');await say('sonya','Пахнет потрясающе!');A.stas.chat=A.sonya.chat=1;await sleep(6000);A.stas.chat=A.sonya.chat=0;await say('sonya','Я, кажется, наелась на неделю вперёд!');
await sc('moscow','trip','city',{stas:[140,1],sonya:[175,1]},{gy:168});stroll(1,.6);await nar('Они гуляют по Москве.');cam(1.4,160,110);await sleep(3000);await say('sonya','Какой огромный город!');await say('stas','Зато с тобой он кажется уютным.');cam(1,160);await sleep(4000);stroll(0);
await sc('train','night','train',{stas:[150,1,'sit'],sonya:[190,1,'sit']});W.night=1;W.tsp=1;
await nar('Они едут в ночном поезде. За окном мелькают огни.');await sleep(2500);await say('sonya','Я так устала, но день был самым лучшим.');await say('stas','Давай отдыхать. Завтра уже будем дома.');
await choose([['Спать рядом со Стасом'],['Спать отдельно',1]],1);pose('stas','lie');pose('sonya','lie');A.stas.d=A.sonya.d=1;A.stas.x=124;A.stas.y=133;A.sonya.x=136;A.sonya.y=140;hearts(110,120,8);await nar('Соня ложится рядом со Стасом, на одной кровати. Колёса стучат в ночи.');await say('sonya','Спокойной ночи, Стас.');await say('stas','Спокойной ночи, Соня.');await sleep(5000)}],
['Поход в кино',async()=>{
await sc('cinema','cinema','cinema',{v1:[65,1,'sit'],v2:[95,1,'sit'],sonya:[155,1,'sit'],stas:[172,1,'sit'],v3:[220,1,'sit'],v4:[250,1,'sit']});
await nar('Стас и Соня приходят в кинотеатр и садятся рядом. Начинается фильм.');
await sleep(2500);await say('sonya','Тише, фильм начинается.');await say('stas','Я молчу-молчу.');await sleep(2500);
const a=await choose([['Взять Стаса за руку'],['Улыбнуться и немного смутиться'],['Положить голову ему на плечо']]);
A.stas.x=172;hearts(165,100,6);
await nar(['Соня берёт Стаса за руку. Он тихо улыбается.','Соня улыбается и немного смущается. Стас делает вид, что смотрит фильм.','Соня кладёт голову Стасу на плечо.'][a]);A.sonya.pose=a==1?'blush':'sit';
await nar('Фильм продолжается.');await say('stas','Тебе нравится фильм?');await say('sonya','Очень, давно не смотрела такого хорошего кино.');await sleep(5000)}],
['Поход на каток',async()=>{
await sc('rink','rink','rink',{stas:[60,1],sonya:[25,1]},{gy:168});sfx('skate');
await nar('Стас и Соня на катке.');await say('stas','Держись за борт, если что!');await say('sonya','Я справлюсь!');
for(let k=0;k<2;k++){sfx('skate');await both(mv('stas',280,1.4),mv('sonya',250,1.2));sfx('skate');await both(mv('stas',60,1.4),mv('sonya',25,1.2))}
pose('sonya','cold');await nar('Соне становится очень холодно.');await say('sonya','Стас, я совсем замёрзла...');await say('stas','Пойдём скорее, тебе надо согреться.');
await nar('Стас берёт Соню за руку и быстро ведёт её к выходу.');lead(60);pose('sonya','cold');hearts(60,100,6);await sleep(900);
await both(mv('stas',420,1.5),mv('sonya',380,1.5))}],
['Признание',async()=>{
await sc('final','finale','wind',{stas:[145,1,'sit'],sonya:[190,-1,'sit']});await sleep(500);await pan(40,280,5500,1.3,100);
await nar('Тихий вечер. Стас и Соня сидят рядом.');cam(1.8,160,110);
const sp=['Соня, я даже не знаю, как словами передать, насколько сильно я тебя люблю. Ты стала для меня невероятно важным человеком, и я каждый день радуюсь тому, что ты есть в моей жизни.','Мне нравится в тебе абсолютно всё: твоя улыбка, твой голос, твой характер и даже самые маленькие мелочи.','Я хочу делать тебя счастливой, заботиться о тебе и быть рядом не только в хорошие моменты, но и тогда, когда тебе тяжело.','Спасибо тебе за то, что ты у меня есть. Я очень сильно тебя люблю и не представляю, как бы сложилась моя жизнь без тебя. ❤️'];
for(const t of sp)await say('stas',t);A.sonya.pose='blush';
await choose([['Я тоже тебя люблю❤️']],1);await say('sonya','Я тоже тебя люблю❤️');
W.hr=1;sfx('final');cam(1.4,160,100);for(let i=0;i<100;i++){W.st=i/100;await sleep(80)}cam(1,160);await sleep(8000);await fade(1)}]];
// ---- FLOW
const save=n=>{try{localStorage.setItem('sonya_ch',n)}catch(e){}},load=()=>{try{return+localStorage.getItem('sonya_ch')||0}catch(e){return 0}};
const show=(id,v)=>$('#'+id).style.display=v?'flex':'none';
async function play(n){while(n<CHS.length){save(n);try{await title(n,CHS[n][0]);await CHS[n][1]();n++}catch(e){if(e!=='lose')throw e;
click=null;$('#box').style.display='none';$('#ch').style.display='none';$('#chat').style.display='none';$('#chat').innerHTML='';setMusic('main');setAmb('');sfx('lose');W.ft=.6;show('over',1);
const r=await new Promise(res=>{$('#r1').onclick=()=>res(n);$('#r2').onclick=()=>res(0)});show('over',0);n=r}}
save(0);show('end',1);W.bg='final';W.st=1;sfx('final')}
$('#b1').onclick=()=>{ainit();AC.resume();show('menu',0);play(0)};
$('#b2').onclick=()=>{ainit();AC.resume();show('menu',0);play(load())};
$('#e1').onclick=()=>{show('end',0);play(0)};
if(load()>0){$('#b2').style.display='';$('#b2').textContent='Продолжить (глава '+(load()+1)+')'}
$('#gear').onclick=()=>{const s=$('#set');s.style.display=s.style.display=='block'?'none':'block'};
for(const k of['a','m','s'])$('#v_'+k).oninput=e=>{vol[k]=+e.target.value;applyVol()};$('#mu').onchange=applyVol;
W.bg='final';W.st=0;A={stas:{k:'stas',x:148,y:160,d:1,pose:'sit'},sonya:{k:'sonya',x:178,y:160,d:-1,pose:'sit'}};curN='main';loop();
</script></body></html>
