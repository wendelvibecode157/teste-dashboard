# teste-dashboard
teste 1
<!doctype html><html lang="pt-BR"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Rotina do Wendel</title><meta name="theme-color" content="#17324d">
<link rel="manifest" href="manifest.webmanifest"><link rel="apple-touch-icon" href="icon-192.png">
<meta name="apple-mobile-web-app-capable" content="yes">
<style>
:root{--bg:#eef2f5;--card:#fff;--ink:#17324d;--mute:#5c7084;--line:#d6dee6;--sun:#e8a31d;--ok:#1f8a63;--sky:#ffdf9e;--skyink:#17324d}
[data-theme=dark]{--bg:#0f1b29;--card:#182a3d;--ink:#e8eef5;--mute:#9db0c4;--line:#2b4157;--sun:#f4b942;--ok:#4cc295}
body[data-p=tarde]{--sky:#a9d6f5}body[data-p=noite]{--sky:#243760;--skyink:#fff}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.45 system-ui,sans-serif}
main{max-width:480px;margin:auto;padding:0 16px calc(32px + env(safe-area-inset-bottom))}
header{background:var(--sky);color:var(--skyink);margin:0 -16px;padding:calc(16px + env(safe-area-inset-top)) 20px 24px;border-radius:0 0 28px 28px}
.top{display:flex;justify-content:space-between;align-items:center;gap:8px}
h1{font:600 1.9rem/1.15 Georgia,serif;margin:12px 0 0}h2{font:600 1.15rem Georgia,serif;margin:24px 0 10px}
button,input{font:inherit;color:inherit;border:1px solid var(--line);border-radius:12px;background:var(--card);padding:10px 12px;min-height:44px}
header button{color:var(--ink)}
.prog{display:flex;align-items:center;gap:18px;margin-top:20px}
#ring{width:112px;height:112px;flex:none;border-radius:50%;display:grid;place-items:center}
#ring b{width:90px;height:90px;border-radius:50%;background:var(--card);color:var(--ink);display:grid;place-items:center;font-size:1.6rem}
ul{list-style:none;margin:0;padding:0}
li{display:flex;align-items:center;gap:12px;background:var(--card);border-radius:14px;padding:6px 8px 6px 14px;margin-bottom:8px}
li input{width:24px;height:24px;min-height:0;accent-color:var(--ok)}
li label{flex:1;display:flex;align-items:center;gap:12px;min-height:44px;min-width:0;overflow-wrap:anywhere}
time{font-weight:700;color:var(--mute)}.done span{text-decoration:line-through;color:var(--mute)}
li button{border:0;background:none;color:var(--mute)}
form{display:grid;grid-template-columns:1fr auto;gap:8px}#nome{grid-column:1/-1}
#add{background:var(--ink);color:var(--bg);font-weight:600}
.box{background:var(--card);border-radius:16px;padding:16px}
#chart{display:grid;grid-template-columns:repeat(7,1fr);gap:8px;text-align:center;font-size:.75rem;margin-top:12px}
.col{height:100px;display:flex;align-items:flex-end;background:var(--bg);border-radius:6px;overflow:hidden}.col i{width:100%;background:var(--ok)}
.hoje i{background:var(--sun)}
blockquote{margin:0;font:1.1rem/1.5 Georgia,serif}cite{display:block;font:.85rem system-ui,sans-serif;color:var(--mute);margin:8px 0 12px}
</style></head><body><main>
<header><div class="top"><span id="data"></span><button id="tema"></button></div>
<h1 id="oi"></h1>
<div class="prog"><div id="ring"><b id="pct"></b></div><div id="resumo"></div></div></header>
<h2>Tarefas de hoje</h2><ul id="lista"></ul>
<form id="f"><input id="nome" placeholder="Nova tarefa" aria-label="Nova tarefa" required maxlength="80"><input id="hora" type="time" aria-label="Horário" required><button id="add">Adicionar</button></form>
<h2>Comparativo dos últimos 7 dias</h2><div class="box"><div id="analise"></div><div id="chart"></div></div>
<h2>Para vencer a preguiça</h2><div class="box"><blockquote id="q0"></blockquote><cite id="a0"></cite><button data-q="0">Outra frase</button></div>
<h2>Fé e religião</h2><div class="box"><blockquote id="q1"></blockquote><cite id="a1"></cite><button data-q="1">Outra frase</button></div>
</main><script>
const $=i=>document.getElementById(i),K='rotina-wendel';
const Q=[[["Ao amanhecer, quando te custar levantar, pensa: levanto-me para fazer o trabalho de um ser humano.","Marco Aurélio, Meditações V.1"],["Enquanto adiamos, a vida passa.","Sêneca, Cartas a Lucílio 1"],["Preguiça e covardia são as causas de tantos permanecerem tutelados a vida inteira.","Kant, O que é o Esclarecimento?"],["É praticando atos justos que nos tornamos justos.","Aristóteles, Ética a Nicômaco II"]],
[["Fizeste-nos para ti, e inquieto está o nosso coração enquanto não repousa em ti.","Santo Agostinho, Confissões I.1"],["O coração tem razões que a razão desconhece.","Pascal, Pensamentos"],["A fé é o firme fundamento das coisas que se esperam.","Hebreus 11:1 (Bíblia, não é de um filósofo)"]]];
Q[0].push(["O trabalho afasta de nós três grandes males: o tédio, o vício e a necessidade.","Voltaire, Cândido"]);
let db={dias:{},tema:matchMedia('(prefers-color-scheme:dark)').matches?'dark':'light'};
try{db=JSON.parse(localStorage.getItem(K))||db}catch(e){}
const save=()=>{try{localStorage.setItem(K,JSON.stringify(db))}catch(e){alert('Não foi possível salvar neste navegador.')}};
const key=d=>d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');
function hoje(){const k=key(new Date());if(!db.dias[k]){const ult=Object.keys(db.dias).filter(x=>x<k).sort().pop();
db.dias[k]=(ult?db.dias[ult]:[{n:'Beber água e arrumar a cama',h:'07:00'},{n:'Exercício físico',h:'07:30'},{n:'Oração ou reflexão',h:'21:30'}]).map(t=>({n:t.n,h:t.h,ok:false}));save()}return db.dias[k]}
const pc=l=>l&&l.length?Math.round(l.filter(t=>t.ok).length/l.length*100):null;
function draw(){const l=hoje(),now=new Date(),h=now.getHours(),p=h>=5&&h<12?'manha':h>=12&&h<18?'tarde':'noite';
document.body.dataset.p=p;document.documentElement.dataset.theme=db.tema;
$('tema').textContent=db.tema=='dark'?'☀️ Claro':'🌙 Escuro';
$('oi').textContent={manha:'Bom dia',tarde:'Boa tarde',noite:'Boa noite'}[p]+', Wendel';
$('data').textContent=now.toLocaleDateString('pt-BR',{weekday:'long',day:'numeric',month:'long',year:'numeric'});
const v=pc(l)||0,f=l.filter(t=>t.ok).length;
$('ring').style.background=`conic-gradient(var(--ok) ${v}%,rgba(120,140,160,.35) 0)`;$('pct').textContent=v+'%';
$('resumo').textContent=!l.length?'Adicione sua primeira tarefa.':v==100?'Meta do dia concluída!':`${f} de ${l.length} feitas. Faltam ${l.length-f}.`;
$('lista').replaceChildren(...l.sort((a,b)=>a.h.localeCompare(b.h)).map((t,i)=>{const li=document.createElement('li');li.className=t.ok?'done':'';
li.innerHTML='<label><input type="checkbox"><time></time><span></span></label><button aria-label="Excluir tarefa">✕</button>';
const c=li.querySelector('input');c.checked=t.ok;c.onchange=()=>{t.ok=c.checked;save();draw()};
li.querySelector('time').textContent=t.h;li.querySelector('span').textContent=t.n;
li.querySelector('button').onclick=()=>{if(confirm('Excluir "'+t.n+'"?')){l.splice(i,1);save();draw()}};return li}));
const dias=[...Array(7)].map((_,i)=>{const d=new Date(now.getFullYear(),now.getMonth(),now.getDate()-6+i);return{d,v:pc(db.dias[key(d)])}});
const ant=dias.slice(0,6).filter(x=>x.v!==null),on=dias[5].v;
let txt='Ainda não há dias anteriores para comparar. Volte amanhã.';
if(ant.length){const m=Math.round(ant.reduce((s,x)=>s+x.v,0)/ant.length),dif=n=>(v>=n?'+':'')+(v-n)+' pontos';
txt=(on!==null?`Em relação a ontem (${on}%): ${dif(on)}. `:'')+`Média dos dias anteriores: ${m}% (hoje ${dif(m)}).`}
$('analise').textContent=txt;
$('chart').replaceChildren(...dias.map((x,i)=>{const e=document.createElement('div');if(i==6)e.className='hoje';
e.innerHTML=`<div>${x.v===null?'–':x.v+'%'}</div><div class="col"><i style="height:${x.v||0}%"></i></div><div>${x.d.toLocaleDateString('pt-BR',{weekday:'short'}).replace('.','')}</div>`;return e}))}
const idx=[new Date().getDate()%Q[0].length,new Date().getDate()%Q[1].length];
const frase=n=>{$('q'+n).textContent='“'+Q[n][idx[n]][0]+'”';$('a'+n).textContent=Q[n][idx[n]][1]};
document.querySelectorAll('[data-q]').forEach(b=>b.onclick=()=>{const n=+b.dataset.q;idx[n]=(idx[n]+1)%Q[n].length;frase(n)});
$('tema').onclick=()=>{db.tema=db.tema=='dark'?'light':'dark';save();draw()};
$('f').onsubmit=e=>{e.preventDefault();const n=$('nome').value.trim();if(!n)return;hoje().push({n,h:$('hora').value,ok:false});save();e.target.reset();draw()};
frase(0);frase(1);draw();
let marca=key(new Date())+new Date().getHours();
const tick=()=>{const m=key(new Date())+new Date().getHours();if(m!=marca){marca=m;draw()}};
setInterval(tick,30000);document.addEventListener('visibilitychange',tick);
if('serviceWorker' in navigator)navigator.serviceWorker.register('sw.js').catch(()=>{});
</script></body></html>
