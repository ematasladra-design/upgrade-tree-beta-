<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Incremental Pro+</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap" rel="stylesheet">
<style>
body{
    margin:0;
    background:#ffffff;
    font-family:'Inter',sans-serif;
    display:flex;
    flex-direction:column;
    align-items:center;
    padding-top:40px;
}
.contenedor-mejoras{
    display:flex;
    flex-direction:column;
    align-items:center;
    gap:20px;
}
.fila{
    display:flex;
    gap:20px;
}
.mejora{
    width:200px;
    padding:15px;
    border-radius:14px;
    border:2px solid #000;
    box-shadow:0 6px 16px rgba(0,0,0,0.08);
    text-align:center;
    cursor:pointer;
    transition:0.2s;
    user-select:none;
    position:relative;
}
.mejora:hover{ transform:translateY(-4px); }
.small{
    font-size:11px;
    position:absolute;
    bottom:6px;
    right:8px;
}
.contador{
    position:fixed;
    bottom:20px;
    font-size:18px;
    font-weight:600;
}
.guardado{
    position:fixed;
    bottom:10px;
    left:15px;
    font-size:12px;
    color:#2e7d32;
    opacity:0;
    transition:0.3s;
}
</style>
</head>
<body>

<div class="contenedor-mejoras">

<div class="mejora" id="m1" onclick="buy1()">🌱 Generador Básico<br>Coste:0</div>

<div class="fila" id="fila23" style="display:none;">
<div class="mejora" id="m2" onclick="buy2()">⚡ Velocidad<br>Coste:10</div>
<div class="mejora" id="m3" onclick="buy3()">✨ x2 Base<br>Coste:25</div>
</div>

<div id="m4Container" style="display:none;">
<div class="mejora" id="m4" onclick="buy4()">🔥 Escala Puntos<br>Coste:50</div>
</div>

<div id="m567Container" style="display:none;">
<div class="fila">

<div class="mejora" id="m5" onclick="buy5()">
💎 Composición<br>
Nivel <span id="m5lvl">0</span>/5<br>
Coste: <span id="m5cost">100</span>
</div>

<div class="mejora" id="m6" onclick="buy6()">
⏳ Tiempo Vivo<br>Coste:200
</div>

<div class="mejora" id="m7" onclick="buy7()">
🎯 Crítico 2.5%<br>Coste:500
</div>

</div>
</div>

</div>

<div class="contador">
⭐ Puntos: <span id="puntos">0</span>
</div>

<div class="guardado" id="guardado">Guardado!</div>

<script>
let puntos=0;
let intervalo=1000;
let baseMulti=1;
let tiempoJugado=0;

let m1=false,m2=false,m3=false,m4=false,m6=false,m7=false;
let m5nivel=0;
let m5cost=100;

let intervaloID;

// ===== Abreviaciones =====
function fmt(n){
const ab=["","K","M","B","T","Qd","Qn","Sx","Sp","Oc","No"];
if(n<1000) return Math.floor(n);
let t=Math.floor(Math.log10(n)/3);
if(t>=ab.length)t=ab.length-1;
return (n/10**(t*3)).toFixed(2)+ab[t];
}

// ===== Multiplicadores =====
function multiM4(){
return 1 + Math.pow(Math.log10(puntos+1),1.25)*0.25;
}
function multiM6(){
return 1 + Math.pow(Math.log10(tiempoJugado+1),1.2)*0.2;
}
function multiTotal(){
let total=baseMulti;
if(m4) total*=multiM4();
if(m5nivel>0) total*=Math.pow(1.2,m5nivel);
if(m6) total*=multiM6();
return total;
}

// ===== Generación =====
function start(){
clearInterval(intervaloID);
intervaloID=setInterval(()=>{
tiempoJugado+=intervalo/1000;

let ganancia=multiTotal();

if(m7 && Math.random()<0.025){
ganancia*=10;
}

puntos+=ganancia;
update();
},intervalo);
}

// ===== UI =====
function update(){
document.getElementById("puntos").textContent=
fmt(puntos)+" ("+fmt((1000/intervalo)*multiTotal())+" p/s)";

if(m4){
let el=document.getElementById("m4multi");
if(el) el.textContent="x"+multiM4().toFixed(2);
}

if(m6){
let el=document.getElementById("m6multi");
if(el) el.textContent="x"+multiM6().toFixed(2);
}

document.getElementById("m5lvl").textContent=m5nivel;
if(m5nivel<5)
document.getElementById("m5cost").textContent=fmt(m5cost);
}

// ===== Compras =====
function buy1(){
if(!m1){
m1=true;
document.getElementById("m1").innerHTML="1. Comprado ✅";
document.getElementById("fila23").style.display="flex";
start();
}
}
function buy2(){
if(puntos>=10 && !m2){
puntos-=10;m2=true;intervalo/=2;
document.getElementById("m2").innerHTML="2. Comprado ✅";
start();update();
}
}
function buy3(){
if(puntos>=25 && !m3){
puntos-=25;m3=true;baseMulti*=2;
document.getElementById("m3").innerHTML="3. Comprado ✅";
document.getElementById("m4Container").style.display="block";
update();
}
}
function buy4(){
if(puntos>=50 && !m4){
puntos-=50;m4=true;
document.getElementById("m4").innerHTML=
"4. Comprado ✅<div class='small' id='m4multi'>x1.00</div>";
document.getElementById("m567Container").style.display="block";
update();
}
}
function buy5(){
if(puntos>=m5cost && m5nivel<5){
puntos-=m5cost;
m5nivel++;
m5cost*=1.5;

if(m5nivel>=5){
let el=document.getElementById("m5");
el.innerHTML="5. Comprado ✅";
el.onclick=null;
}
update();
}
}
function buy6(){
if(puntos>=200 && !m6){
puntos-=200;m6=true;
document.getElementById("m6").innerHTML=
"6. Comprado ✅<div class='small' id='m6multi'>x1.00</div>";
update();
}
}
function buy7(){
if(puntos>=500 && !m7){
puntos-=500;m7=true;
document.getElementById("m7").innerHTML="7. Comprado ✅";
update();
}
}

// ===== Guardado =====
function save(){
localStorage.setItem("idleSave",JSON.stringify({
puntos,intervalo,baseMulti,m1,m2,m3,m4,m5nivel,m5cost,m6,m7,tiempoJugado
}));
let g=document.getElementById("guardado");
g.style.opacity=1;
setTimeout(()=>g.style.opacity=0,2000);
}
function load(){
let s=localStorage.getItem("idleSave");
if(s){
let d=JSON.parse(s);
Object.assign(window,d);
}
}
load();
update();
setInterval(save,10000);
</script>

</body>
</html>
