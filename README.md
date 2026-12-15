<!DOCTYPE html>
<html lang="id"><head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#0b1511" id="tc">
<title>ShieldGuard</title>
<link href="https://fonts.googleapis.com/css2?family=Roboto+Flex:wght@400;500;700;900&display=swap" rel="stylesheet">
<style>
:root{--sp:cubic-bezier(.2,.9,.3,1.1)}
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html{background:var(--s);transition:background .5s}
body{font-family:'Roboto Flex',Roboto,system-ui,sans-serif;color:var(--t);max-width:520px;margin:auto;padding:0 16px calc(104px + env(safe-area-inset-bottom));min-height:100vh}
button,a{font:inherit;color:inherit;cursor:pointer;text-decoration:none}
.top{position:sticky;top:0;z-index:5;display:flex;justify-content:space-between;align-items:center;padding:calc(12px + env(safe-area-inset-top)) 0 10px;background:color-mix(in srgb,var(--s) 80%,transparent);backdrop-filter:blur(18px);-webkit-backdrop-filter:blur(18px)}
.logo{font-weight:900;font-size:21px;color:var(--p)}.logo b{color:var(--t);font-weight:500}
.chip{border:0;border-radius:10px;background:var(--pc);color:var(--opc);padding:6px 12px;font-size:12px;font-weight:700;transition:transform .3s var(--sp)}
.card{background:var(--sc);border-radius:28px;padding:18px;margin-top:12px}
.hero{background:var(--pc);color:var(--opc)}
.row{display:flex;align-items:center;gap:12px}.sb{justify-content:space-between}
.sm{font-size:13px;opacity:.75}
.clk{font-size:46px;font-weight:900;letter-spacing:-1px;font-variant-numeric:tabular-nums}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:12px}
.mini{background:var(--sc);border-radius:24px;padding:14px}
.mini small{color:var(--tv);font-size:12px}.mini b{display:block;font-size:19px;margin:4px 0 2px}
.bar{height:8px;background:var(--sch);border-radius:9px;margin-top:8px;overflow:hidden}.bar i{display:block;height:100%;width:0;background:var(--p);border-radius:9px;transition:width 1s var(--sp)}
.btn{width:100%;border:0;border-radius:100px;padding:15px 22px;font-weight:700;background:var(--p);color:var(--op);margin-top:14px;transition:transform .3s var(--sp)}
.tonal{background:var(--pc);color:var(--opc)}
.btn:disabled{opacity:.5}
button:active,.li:active,.th:active{transform:scale(.95)}
.ring{--a:100;width:150px;height:150px;border-radius:50%;background:conic-gradient(var(--p) calc(var(--a)*1%),var(--sch) 0);display:grid;place-items:center;margin:6px auto;position:relative;transition:background .3s}
.ring::before{content:"";position:absolute;inset:13px;border-radius:50%;background:var(--sc)}
.ring.scan::after{content:"";position:absolute;inset:0;border-radius:50%;background:conic-gradient(transparent 65%,var(--p));-webkit-mask:radial-gradient(circle,transparent 62%,#000 64%);mask:radial-gradient(circle,transparent 62%,#000 64%);animation:spin 1.1s linear infinite}
.ring b{position:relative;font-size:36px;font-weight:900}
.ring.scan{animation:pulse 1.4s ease-in-out infinite}
.ck{display:none;width:70px;position:relative;fill:none;stroke:var(--p);stroke-width:3;stroke-linecap:round;stroke-linejoin:round;stroke-dasharray:30;stroke-dashoffset:30}
.ring.ok .ck{display:block;animation:dr .6s .1s forwards}.ring.ok b{display:none}.ring.ok{animation:pop .7s var(--sp)}
.th{display:flex;align-items:center;gap:12px;width:100%;text-align:left;background:var(--sch);color:var(--t);border:0;border-radius:22px;padding:12px 14px;margin-top:8px;animation:in .6s var(--sp) both;animation-delay:calc(var(--i)*80ms);transition:transform .3s var(--sp)}
.th.out{animation:out .6s ease-in forwards;animation-delay:calc(var(--i)*90ms)}
.th .e{font-size:26px}.th div{flex:1}.th small{color:var(--tv);display:block;font-size:12px}
.tag{font-size:11px;font-weight:700;padding:4px 10px;border-radius:9px}
.tag.high{background:var(--erc);color:var(--er)}.tag.med{background:var(--tc);color:var(--otc)}.tag.low{background:var(--sch);color:var(--tv);border:1px solid var(--o)}
.li{display:flex;align-items:center;gap:14px;width:100%;text-align:left;background:var(--sc);color:var(--t);border:0;border-radius:28px;padding:16px 18px;margin-top:12px;transition:transform .3s var(--sp)}
.li .ic{width:46px;height:46px;border-radius:16px;background:var(--pc);display:grid;place-items:center;font-size:22px}.li div{flex:1}.li small{display:block;color:var(--tv);font-size:12px}
.v{display:none}.v.on{display:block;animation:vin .55s var(--sp)}
.nav{position:fixed;bottom:0;left:0;right:0;max-width:520px;margin:auto;display:flex;background:color-mix(in srgb,var(--sch) 85%,transparent);backdrop-filter:blur(20px);-webkit-backdrop-filter:blur(20px);padding:8px 8px calc(10px + env(safe-area-inset-bottom));z-index:6;border-radius:28px 28px 0 0}
.nav button{flex:1;background:none;border:0;font-size:12px;color:var(--tv)}.nav i{display:block;width:64px;height:32px;border-radius:16px;line-height:32px;font-style:normal;margin:0 auto 4px;font-size:18px;transition:all .45s var(--sp)}
.nav .on{color:var(--t);font-weight:700}.nav .on i{background:var(--pc);transform:scale(1.08)}
.bd{position:fixed;inset:0;background:#0007;backdrop-filter:blur(8px);-webkit-backdrop-filter:blur(8px);opacity:0;pointer-events:none;transition:opacity .4s;z-index:20}.bd.on{opacity:1;pointer-events:auto}
.sh{position:fixed;left:0;right:0;bottom:0;max-width:520px;margin:auto;background:var(--sc);border-radius:32px 32px 0 0;padding:12px 20px calc(26px + env(safe-area-inset-bottom));transform:translateY(105%);transition:transform .6s var(--sp);z-index:21;max-height:92vh;overflow:auto}
.sh.on{transform:none}.sh::before{content:"";display:block;width:38px;height:5px;border-radius:9px;background:var(--o);margin:0 auto 14px}
.sh h2{font-size:22px}.sh h3{font-size:15px;margin:16px 0 6px;color:var(--p)}.sh p,.sh li{font-size:14px;line-height:1.55;color:var(--t)}.sh ul,.sh ol{padding-left:20px}
details{background:var(--sch);border-radius:20px;padding:14px 16px;margin-top:8px}summary{font-weight:700;cursor:pointer}details[open] summary{margin-bottom:8px}
.ph{position:relative;width:170px;height:250px;border:6px solid var(--o);border-radius:30px;margin:10px auto;background:var(--s);overflow:hidden;animation:shake 2.4s infinite}
.pp{position:absolute;background:var(--erc);color:var(--er);font-size:10px;font-style:normal;font-weight:700;padding:6px 9px;border-radius:10px;animation:pop 1.2s infinite alternate;max-width:140px}
.pe{position:absolute;bottom:8%;left:0;right:0;text-align:center;font-size:52px}
.av{width:46px;height:46px;border-radius:50%;background:var(--p) center/cover;color:var(--op);display:grid;place-items:center;font-weight:900;font-size:20px;flex:none}
.av.xl{width:104px;height:104px;font-size:44px;margin:auto}
input[type=text],select{width:100%;background:var(--sch);color:var(--t);border:1px solid var(--o);border-radius:16px;padding:13px 14px;font:inherit;margin-top:8px}
.seg{display:flex;background:var(--sch);border-radius:100px;padding:4px;margin-top:12px}.seg button{flex:1;border:0;background:none;padding:10px;border-radius:100px;font-weight:700;transition:all .4s var(--sp);color:var(--tv)}.seg .on{background:var(--p);color:var(--op)}
.chips{display:flex;gap:8px;margin-top:10px}.chips .chip{flex:1;background:var(--sch);color:var(--tv)}.chips .on{background:var(--pc);color:var(--opc)}
canvas{width:100%;height:190px;display:block;touch-action:pan-y}
.pr{font-size:30px;font-weight:900}.up{color:var(--p)}.dn{color:var(--er)}
.sw{display:flex;gap:12px;margin-top:10px}.sw button{width:42px;height:42px;border-radius:50%;border:3px solid transparent;transition:transform .4s var(--sp)}.sw .on{border-color:var(--t);transform:scale(1.15)}
#fx{position:fixed;inset:0;background:color-mix(in srgb,var(--s) 92%,transparent);backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);z-index:30;display:grid;place-content:center;justify-items:center;opacity:0;pointer-events:none;transition:opacity .4s}#fx.on{opacity:1;pointer-events:auto}
#fx .ring{width:200px;height:200px}#fx .ring::before{background:var(--s)}
.pt{position:absolute;left:50%;top:50%;width:10px;height:10px;border-radius:50%;background:var(--p);animation:fly .9s ease-in forwards}
.cf{position:absolute;left:50%;top:50%;width:9px;height:9px;border-radius:3px;animation:burst 1.1s var(--sp) forwards}
.ok2{text-align:center;animation:pop .7s var(--sp)}
footer{text-align:center;color:var(--tv);font-size:11px;margin-top:22px}
@keyframes spin{to{transform:rotate(360deg)}}@keyframes pulse{50%{transform:scale(1.04)}}
@keyframes in{from{opacity:0;transform:translateY(24px) scale(.94)}}@keyframes vin{from{opacity:0;transform:translateY(18px) scale(.98)}}
@keyframes out{to{transform:translateY(-30px) scale(.4);opacity:0}}@keyframes pop{from{transform:scale(.92)}to{transform:scale(1.04)}}
@keyframes dr{to{stroke-dashoffset:0}}@keyframes shake{0%,90%,100%{transform:none}93%{transform:translateX(-3px) rotate(-1deg)}96%{transform:translateX(3px) rotate(1deg)}}
@keyframes fly{from{transform:translate(var(--x),var(--y)) scale(1)}to{transform:translate(0,0) scale(0);opacity:0}}
@keyframes burst{from{transform:translate(0,0) scale(0)}to{transform:translate(var(--x),var(--y)) rotate(240deg) scale(1);opacity:0}}
@media(prefers-reduced-motion:reduce){*{animation-duration:.01s!important;transition-duration:.01s!important}}
</style></head><body>

<div class="top"><div class="logo">Shield<b>Guard</b></div><span class="chip">v3.0</span></div>

<section class="v on" id="v0">
 <div class="row" style="margin-top:6px"><div class="av" onclick="nav(2)"></div><div class="pr" style="font-size:22px" id="hi"></div></div>
 <div class="card hero">
  <div class="row sb"><div><div class="clk" id="jam">--:--:--</div><div class="sm" id="tgl"></div></div><div style="text-align:center"><div style="font-size:42px" id="ic">⛅</div><div class="sm" id="kt"></div></div></div>
  <div class="row sb" style="margin-top:14px"><div><b style="font-size:22px" id="su">--°C</b><div class="sm" id="lok">Mendeteksi lokasi</div></div><button class="chip" id="bl" onclick="lokasi()" style="display:none">Aktifkan lokasi</button></div>
 </div>
 <div class="g2">
  <div class="mini"><small>🔋 Baterai</small><b id="bt">--</b><small id="bs">Tidak tersedia</small><div class="bar"><i id="bb"></i></div></div>
  <div class="mini"><small>💾 Penyimpanan peramban</small><b id="st">--</b><small id="sd"></small><div class="bar"><i id="sb"></i></div></div>
  <div class="mini"><small>📱 Perangkat</small><b id="hp" style="font-size:15px">--</b><small id="hd"></small></div>
  <div class="mini"><small>📶 Jaringan</small><b id="nt">--</b><small id="nd"></small></div>
 </div>
 <div class="card" style="text-align:center">
  <div class="ring" id="rg"><b id="rn">100</b><svg class="ck" viewBox="0 0 24 24"><path d="M5 13l4 4L19 7"/></svg></div>
  <div class="sm" id="ss">Skor Keamanan</div>
  <button class="btn" id="bsc" onclick="scan()">Mulai Pindai</button>
  <div id="res" style="text-align:left"></div>
  <div id="cb" style="display:none"><div class="pr" id="mb" style="text-align:center;margin-top:14px"></div><button class="btn tonal" onclick="clean()" style="margin-top:8px">🧹 Bersihkan Sekarang</button></div>
 </div>
 <button class="li" onclick="op('sE')"><span class="ic">📚</span><div><b>Edukasi Keamanan Digital</b><small>Panduan lengkap tentang ancaman siber</small></div><span>›</span></button>
 <button class="li" onclick="op('sC')" style="background:var(--pc);color:var(--opc)"><span class="ic" style="background:var(--p)">🎧</span><div><b>Layanan Pelanggan</b><small style="color:inherit;opacity:.75">WhatsApp, TikTok, Instagram</small></div><span>›</span></button>
 <footer>ShieldGuard v3.0 • Dibuat oleh Daffa</footer>
</section>

<section class="v" id="v1">
 <div class="seg"><button class="on" onclick="tab(0)">Kripto</button><button onclick="tab(1)">Forex</button></div>
 <div class="card" id="p0">
  <select id="cs" onchange="coin()"><option>Memuat daftar koin…</option></select>
  <select id="cv" onchange="coin()"><option value="usd">USD</option><option value="idr">IDR</option></select>
  <div class="pr" id="ch" style="margin-top:14px">--</div><div class="sm" id="cd"></div>
  <canvas id="cc"></canvas>
  <div class="chips" data-k="c"><button class="chip on" data-d="7">7H</button><button class="chip" data-d="30">30H</button><button class="chip" data-d="90">90H</button><button class="chip" data-d="365">1T</button></div>
  <div class="sm" id="ce" style="margin-top:10px"></div>
 </div>
 <div class="card" id="p1" style="display:none">
  <select id="fb" onchange="fxc()"></select><select id="fq" onchange="fxc()"></select>
  <div class="pr" id="fh" style="margin-top:14px">--</div><div class="sm" id="fd"></div>
  <canvas id="fc"></canvas>
  <div class="chips" data-k="f"><button class="chip on" data-d="7">7H</button><button class="chip" data-d="30">30H</button><button class="chip" data-d="90">90H</button><button class="chip" data-d="365">1T</button></div>
  <div class="sm" id="fe" style="margin-top:10px"></div>
 </div>
 <div class="sm" id="upd" style="text-align:center;margin-top:12px"></div>
</section>

<section class="v" id="v2">
 <div class="card" style="text-align:center"><div class="av xl"></div><div class="pr" id="pn" style="margin-top:12px"></div>
  <button class="btn tonal" onclick="op('sP')">Ubah Profil</button></div>
 <div class="card"><b>Warna Tema</b><div class="sw" id="sw"></div>
  <div class="seg"><button data-m="auto">Otomatis</button><button data-m="light">Terang</button><button data-m="dark">Gelap</button></div></div>
</section>

<nav class="nav"><button class="on" onclick="nav(0)"><i>🛡️</i>Beranda</button><button onclick="nav(1)"><i>📈</i>Pasar</button><button onclick="nav(2)"><i>👤</i>Profil</button></nav>

<div class="bd" id="bd" onclick="cl()"></div>
<div class="sh" id="sT"></div>
<div class="sh" id="sC"><h2>Layanan Pelanggan</h2>
 <a class="li" style="background:var(--sch)" href="https://wa.me/6285735839087?text=Halo%2C%20saya%20memerlukan%20bantuan%20terkait%20ShieldGuard." target="_blank" rel="noopener"><span class="ic">💬</span><div><b>WhatsApp</b><small>085735839087</small></div><span>›</span></a>
 <a class="li" style="background:var(--sch)" href="https://www.tiktok.com/@veylowcortisol" target="_blank" rel="noopener"><span class="ic">🎵</span><div><b>TikTok</b><small>@veylowcortisol</small></div><span>›</span></a>
 <a class="li" style="background:var(--sch)" href="https://www.instagram.com/dpzstilllearn" target="_blank" rel="noopener"><span class="ic">📷</span><div><b>Instagram</b><small>dpzstilllearn</small></div><span>›</span></a></div>
<div class="sh" id="sP"><h2>Ubah Profil</h2><div class="av xl" style="margin-top:14px"></div>
 <input type="file" id="pf" accept="image/*" hidden><button class="btn tonal" onclick="pf.click()">Pilih Foto Profil</button>
 <input type="text" id="ni" maxlength="20" placeholder="Nama panggilan"><button class="btn" onclick="svP()">Simpan</button></div>
<div class="sh" id="sE" style="height:92vh"><h2>Edukasi Keamanan Digital</h2><div id="eb"></div></div>
<div id="fx"><div class="ring" id="fr"><b id="fm"></b><svg class="ck" viewBox="0 0 24 24"><path d="M5 13l4 4L19 7"/></svg></div><div class="pr" id="ft" style="font-size:20px;margin-top:18px"></div></div>

<script>
const $=i=>document.getElementById(i);
let S={hue:160,mode:'auto',nick:'Pengguna',photo:''};
try{Object.assign(S,JSON.parse(localStorage.sg||'{}'))}catch(e){}
const save=()=>{try{localStorage.sg=JSON.stringify(S)}catch(e){}};

/* TEMA MATERIAL YOU */
function theme(){
 const h=S.hue,d=S.mode=='dark'||(S.mode=='auto'&&matchMedia('(prefers-color-scheme:dark)').matches),t=(h+70)%360;
 const c=d?{p:`hsl(${h} 80% 76%)`,op:`hsl(${h} 70% 12%)`,pc:`hsl(${h} 40% 24%)`,opc:`hsl(${h} 80% 90%)`,s:`hsl(${h} 20% 7%)`,sc:`hsl(${h} 16% 12%)`,sch:`hsl(${h} 14% 18%)`,t:`hsl(${h} 15% 92%)`,tv:`hsl(${h} 10% 70%)`,o:`hsl(${h} 8% 34%)`,er:'#ffb4ab',erc:'#93000a',tc:`hsl(${t} 40% 26%)`,otc:`hsl(${t} 80% 88%)`}
 :{p:`hsl(${h} 70% 32%)`,op:'#fff',pc:`hsl(${h} 80% 88%)`,opc:`hsl(${h} 90% 12%)`,s:`hsl(${h} 30% 97%)`,sc:`hsl(${h} 25% 93%)`,sch:`hsl(${h} 22% 88%)`,t:`hsl(${h} 20% 10%)`,tv:`hsl(${h} 10% 36%)`,o:`hsl(${h} 10% 70%)`,er:'#ba1a1a',erc:'#ffdad6',tc:`hsl(${t} 80% 88%)`,otc:`hsl(${t} 90% 12%)`};
 for(const k in c)document.documentElement.style.setProperty('--'+k,c[k]);
 $('tc').content=c.s;
 document.querySelectorAll('[data-m]').forEach(b=>b.classList.toggle('on',b.dataset.m==S.mode));
 document.querySelectorAll('#sw button').forEach(b=>b.classList.toggle('on',+b.dataset.h==S.hue));
 ['cc','fc'].forEach(k=>M[k]&&paint(M[k]));
}
$('sw').innerHTML=[160,210,265,330,25].map(h=>`<button data-h="${h}" style="background:hsl(${h} 70% 50%)"></button>`).join('');
document.querySelectorAll('#sw button').forEach(b=>b.onclick=()=>{S.hue=+b.dataset.h;save();theme()});
document.querySelectorAll('[data-m]').forEach(b=>b.onclick=()=>{S.mode=b.dataset.m;save();theme()});
matchMedia('(prefers-color-scheme:dark)').addEventListener('change',theme);

/* NAVIGASI & PANEL */
function nav(n){document.querySelectorAll('.v').forEach((v,i)=>v.classList.toggle('on',i==n));document.querySelectorAll('.nav button').forEach((b,i)=>b.classList.toggle('on',i==n));scrollTo({top:0,behavior:'smooth'});if(n==1)setTimeout(()=>{Object.values(M).forEach(paint)},60)}
function op(id){$('bd').classList.add('on');$(id).classList.add('on');if(id=='sP')$('ni').value=S.nick}
function cl(){$('bd').classList.remove('on');document.querySelectorAll('.sh').forEach(s=>s.classList.remove('on'))}
function tab(n){document.querySelectorAll('.seg')[0].querySelectorAll('button').forEach((b,i)=>b.classList.toggle('on',i==n));$('p0').style.display=n?'none':'';$('p1').style.display=n?'':'none';setTimeout(()=>Object.values(M).forEach(paint),50)}

/* PROFIL */
function av(){document.querySelectorAll('.av').forEach(e=>{e.style.backgroundImage=S.photo?`url(${S.photo})`:'';e.textContent=S.photo?'':S.nick[0].toUpperCase()});$('hi').textContent='Halo, '+S.nick;$('pn').textContent=S.nick}
function svP(){S.nick=($('ni').value.trim()||'Pengguna');save();av();cl()}
$('pf').onchange=e=>{const f=e.target.files[0];if(!f)return;const r=new FileReader();r.onload=()=>{const im=new Image();im.onload=()=>{const c=document.createElement('canvas');c.width=c.height=220;const m=Math.min(im.width,im.height);c.getContext('2d').drawImage(im,(im.width-m)/2,(im.height-m)/2,m,m,0,0,220,220);S.photo=c.toDataURL('image/jpeg',.8);save();av()};im.src=r.result};r.readAsDataURL(f)};

/* JAM, LOKASI, CUACA */
let tz=Intl.DateTimeFormat().resolvedOptions().timeZone;
function tick(){const d=new Date();$('jam').textContent=d.toLocaleTimeString('id-ID',{hour12:false,timeZone:tz}).replace(/\./g,':');$('tgl').textContent=d.toLocaleDateString('id-ID',{weekday:'long',day:'numeric',month:'long',year:'numeric',timeZone:tz})}
setInterval(tick,1000);tick();
function wmo(c){return c==0?['Cerah','☀️']:c<=3?['Berawan','⛅']:c<=48?['Berkabut','🌫️']:c<=57?['Gerimis','🌦️']:c<=67?['Hujan','🌧️']:c<=77?['Salju','❄️']:c<=82?['Hujan Lebat','🌧️']:['Hujan Petir','⛈️']}
function lokasi(){
 if(!navigator.geolocation){$('lok').textContent='Lokasi tidak didukung';return}
 navigator.geolocation.getCurrentPosition(async p=>{
  $('bl').style.display='none';const a=p.coords.latitude,b=p.coords.longitude;
  try{const j=await(await fetch(`https://api.open-meteo.com/v1/forecast?latitude=${a}&longitude=${b}&current=temperature_2m,weather_code&timezone=auto`)).json();
   tz=j.timezone||tz;const w=wmo(j.current.weather_code);$('su').textContent=Math.round(j.current.temperature_2m)+'°C';$('kt').textContent=w[0];$('ic').textContent=w[1]}catch(e){$('kt').textContent='Cuaca tidak tersedia'}
  try{const j=await(await fetch(`https://nominatim.openstreetmap.org/reverse?format=json&lat=${a}&lon=${b}&zoom=12&accept-language=id`)).json(),x=j.address||{};
   $('lok').textContent=[x.city||x.town||x.village||x.county||x.suburb,x.state].filter(Boolean).join(', ')||'Lokasi Anda'}catch(e){$(
