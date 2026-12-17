---
layout: default
title: Busca
---
# Busca

<input id="q" type="search" placeholder="Ex.: gessagem subsuperfície, tiririca, evapotranspiração, ATR" style="width:100%;padding:.6em;font-size:1.1em" autofocus>
<p id="info" style="color:#666">Carregando o índice…</p>
<div id="res"></div>
<script>
const norm = s => s.normalize('NFD').replace(/[̀-ͯ]/g,'').toLowerCase();
let idx = [];
fetch('busca.json').then(r=>r.json()).then(d=>{idx=d.map(e=>({...e,n:norm(e.t+' '+e.s+' '+e.x)}));document.getElementById('info').textContent=idx.length+' trechos no índice. Digite duas ou mais palavras.';const q0=new URLSearchParams(location.search).get('q');if(q0){document.getElementById('q').value=q0;}busca();});
function esc(s){return s.replace(/[&<>]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;'}[c]));}
function busca(){
  const q=norm(document.getElementById('q').value).split(/\s+/).filter(w=>w.length>1);
  const out=document.getElementById('res'); if(!q.length){out.innerHTML='';return;}
  const hits=[];
  for(const e of idx){ if(q.every(w=>e.n.includes(w))){ let sc=0; for(const w of q){ sc+=(norm(e.t+' '+e.s).includes(w)?5:0)+e.n.split(w).length; } hits.push([sc,e]); } }
  hits.sort((a,b)=>b[0]-a[0]);
  document.getElementById('info').textContent=hits.length+' resultado(s)'+(hits.length>50?' (mostrando 50)':'');
  out.innerHTML=hits.slice(0,50).map(([_,e])=>{
    const n=norm(e.x); const i=Math.max(0,n.indexOf(q[0])-120);
    let tr=esc(e.x.slice(i,i+320)); return `<div style="margin:1em 0"><a href="${e.u}"><b>${esc(e.t)}</b></a>${e.s?' · '+esc(e.s):''}<br><small style="color:#2a7">${esc(e.a)}</small><br><span>…${tr}…</span></div>`;}).join('');
}
document.getElementById('q').addEventListener('input',()=>{clearTimeout(window._t);window._t=setTimeout(busca,200);});
</script>
