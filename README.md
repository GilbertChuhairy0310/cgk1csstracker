[index.html](https://github.com/user-attachments/files/36357907/index.html)
<!doctype html>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Energization dashboard</title>
<meta name="claude:search" content="A substation energization dashboard laid out as a single-line view by ring, ground floor and lower roof. Click a substation to see its loads and update its status. Color-coded like an electrical overview slide.">
<style>
:root{--bg:#f4f6f9;--card:#fff;--ink:#14233b;--mut:#5b687c;--line:#c5ceda;--a:#d62828;--b:#ffdd1f;--red:#d62828;--amb:#f2a900;--grn:#1f9d4c;--no:#8c97a8;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0f1724;--card:#19243a;--ink:#e8eef8;--mut:#9dabc2;--line:#34425c;color-scheme:dark}}
:root[data-theme=dark]{--bg:#0f1724;--card:#19243a;--ink:#e8eef8;--mut:#9dabc2;--line:#34425c;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:14px/1.4 system-ui,sans-serif;padding:16px}
h1{margin:0 0 4px;font-size:22px}
p{margin:0;color:var(--mut)}
#bar{display:flex;flex-wrap:wrap;gap:8px;margin:14px 0}
button,input,select{font:inherit;color:var(--ink);background:var(--card);border:1px solid var(--line);border-radius:6px;padding:6px 10px}
button{cursor:pointer}
button[aria-pressed=true]{border-color:var(--ink);box-shadow:inset 0 0 0 1px var(--ink)}
.dot{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:6px}
#scroll{overflow-x:auto}
#grid{min-width:780px}
.row{display:grid;grid-template-columns:110px 2fr 3fr;border-top:1px solid var(--line)}
.row>div{padding:10px 8px}
.head{font-weight:700;border:0}
.cells{display:flex;gap:8px;position:relative}
.cells::before{content:"";position:absolute;left:0;right:0;top:36px;border-top:2px solid var(--line)}
.lr{border-left:2px dashed var(--line)}
.ss{position:relative;flex:1;min-width:0;text-align:left;border:2px solid var(--no);border-top-width:7px}
.ss.s0{border-color:var(--red)}.ss.s1{border-color:var(--amb)}.ss.s2{border-color:var(--grn)}
.ss.on{background:var(--b);color:#14233b}
.ss b{display:block;font-size:15px}
.ss small{display:block}
.p1{color:#fff;background:var(--red);border-radius:3px;padding:0 4px;font-size:11px;margin-left:6px}
.dim{opacity:.2}
dialog{background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius:10px;width:min(360px,92vw)}
dialog label{display:block;margin:10px 0}
dialog input,dialog select{width:100%}
</style>
<h1>Energization dashboard</h1>
<p>Incomer A (SUDB A): pending substation energization. Incomer B (SUDB B, 20 kV PLN): energized 28 Nov. Taken from your slide; click a substation to update it. Changes are saved in this browser only.</p>
<div id="bar"></div>
<div id="scroll"><div id="grid"></div></div>
<dialog id="dlg"></dialog>
<script>
const S=['Not marked','Pending RFIT / CX2','Busduct ready','Energized to MSB'],C=['var(--no)','var(--red)','var(--amb)','var(--grn)'];
// id, ring, side, status(0 none,1 red,2 ready,3 green), date, energized, P1, SE, load, serves, room, tag
const D=`02,1,G,2,T 17 Dec,0,0,0,ITPB-B1,DH3A 3B,Elec Rm6,16 Dec
01,1,G,2,T 17 Dec,0,0,0,ITPB-A1,DH3A 3B,Elec Rm5,16 Dec
13,1,L,2,T 17 Dec,0,1,1,MECH-EMB1,"CHR1, CHR2, fire/fuel pumps, MAU1&2, CDS, SSF",,
14,1,L,3,E 14 Dec,0,1,1,MECH-EMB2,"CHR3&4, air scrubber, outdoor unit",,
04,2,G,2,T 17 Dec,0,0,0,ITPB-A2,DH1A 3B,Elec Rm8,16 Dec
03,2,G,2,T 17 Dec,0,0,0,ITPB-C1,DH3A 3B,Elec Rm7,16 Dec
16,2,L,3,E 28 Nov,1,1,1,MECH-CMB2,"FWU, CDU, CHWP, CWP, NER, NIR",,
15,2,L,2,E 28 Nov,1,0,0,ITPB-D1,DH3A 3B,,
06,3,G,2,T 15 Dec,0,0,1,ITPB-B2,DH1A 3A,Elec Rm12,
05,3,G,2,T 15 Dec,0,0,1,ITPB-C2,DH1A 3A,Elec Rm11,
18,3,L,0,T 15 Dec,0,1,1,MECH-CMB1,"FWU, CDU, supercore CRAC, cooling tower",,
17,3,L,0,T 15 Dec,0,0,0,ITPB-D2,DH3A 3B,,
08,4,G,1,T Dec,0,0,0,ITPB-B3,DH4A 4B,Elec Rm3,
07,4,G,1,T Dec,0,0,0,ITPB-A3,DH4A 4B,Elec Rm4,
020,4,L,0,T Dec,0,1,0,MECH-EMB3,"CHR5, CHR6, MAU, lift",,
19,4,L,0,T Dec,0,0,1,ITPB-D3,DH3A 3B,,
10,5,G,1,T Dec,0,0,0,ITPB-A4,DH1A 3B,Elec Rm9,
09,5,G,1,T Dec,0,0,0,ITPB-C3,DH4A 4B,Elec Rm2,
22,5,L,0,T Dec,0,0,0,IT-SCIB1,Supercore 1,,
25,5,L,0,T Dec,0,0,0,IT-SCIB2,Supercore 2,,
21,5,L,0,T Dec,0,1,1,MECH-EMRB,Redundant,,
12,6,G,1,T Dec,0,0,0,ITPB-B4,DH2A 4A,Elec Rm1,
11,6,G,1,T Dec,0,0,0,ITPB-C4,DH2A 4A,Elec Rm10,
24,6,L,1,T Dec,0,1,1,MECH-CMRB,Redundant,,
23,6,L,1,T Dec,0,0,0,ITPB-D4,DH3A 3B,,`.split('\n').map(l=>{const f=l.match(/("[^"]*"|[^,]*)(,|$)/g).map(x=>x.replace(/,$/,'').replace(/"/g,''));const [id,ring,side,st,date,on,p1,se,load,serves,room,tag]=f;return{id,ring:+ring,side,st:+st,date,on:+on,p1:+p1,se:+se,load,serves,room,tag}});
const K='energ-v1';try{const s=JSON.parse(localStorage.getItem(K))||{};D.forEach(d=>Object.assign(d,s[d.id]))}catch(e){}
let flt='all';const gen=[5,3,1,6,4,2];
const match=d=>flt=='all'||(flt=='p1'?d.p1:flt=='on'?d.on:d.st==flt);
function draw(){
 const F=[['all','All',D.length],['on','Substation energized',D.filter(d=>d.on).length],...[3,2,1,0].map(i=>[i,S[i],D.filter(d=>d.st==i).length]),['p1','P1',D.filter(d=>d.p1).length]];
 bar.innerHTML=F.map(([k,n,c])=>`<button data-f="${k}" aria-pressed="${k==flt}">${C[k]?`<span class="dot" style="background:${C[k]}"></span>`:''}${n}: <b>${c}</b></button>`).join('');
 const card=d=>`<button class="ss s${d.st-1} ${d.on?'on':''} ${match(d)?'':'dim'}" data-id="${d.id}"><b>CSS-${d.id}${d.p1?'<span class="p1">P1</span>':''}</b><small>${d.date}${d.se?' · S.E':''}</small><small>${d.load}</small></button>`;
 grid.innerHTML='<div class="row head"><div></div><div>Ground floor</div><div class="lr">Lower roof</div></div>'+gen.map((g,i)=>`<div class="row"><div><b>Ring ${i+1}</b><br>Generator block ${g}</div>${['G','L'].map(s=>`<div class="${s=='L'?'lr':''}"><div class="cells">${D.filter(d=>d.ring==i+1&&d.side==s).map(card).join('')}</div></div>`).join('')}</div>`).join('');
}
document.onclick=e=>{const b=e.target.closest('button');if(!b)return;
 if(b.dataset.f){flt=b.dataset.f;draw()}
 if(b.dataset.id){const d=D.find(x=>x.id==b.dataset.id);
  dlg.innerHTML=`<h2>CSS-${d.id}</h2><p>${d.load}: ${d.serves}${d.room?'<br>'+d.room:''}${d.tag?'<br>Slide tag: '+d.tag:''}<br>Extension busbar: ${d.se?'installed':'not marked'}</p><label>Status<select id="st">${S.map((s,i)=>`<option value="${i}" ${i==d.st?'selected':''}>${s}</option>`).join('')}</select></label><label>Target (T) or energized (E) date<input id="dt"></label><label><input type="checkbox" id="on" style="width:auto" ${d.on?'checked':''}> Substation energized</label><button id="save">Save changes</button> <button id="x">Cancel</button>`;
  dt.value=d.date;dlg.showModal()
  save.onclick=()=>{const u={st:+st.value,date:dt.value.replace(/[<>&]/g,''),on:+document.getElementById('on').checked};Object.assign(d,u);try{const s=JSON.parse(localStorage.getItem(K))||{};s[d.id]=u;localStorage.setItem(K,JSON.stringify(s))}catch(e){}dlg.close();draw()};
  x.onclick=()=>dlg.close()}
};
draw();
</script>
