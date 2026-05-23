<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Love Heart</title>

<style>
body{
margin:0;
overflow:hidden;
background:black;
display:flex;
justify-content:center;
align-items:center;
height:100vh;
font-family:Arial;
}

.centerText{
position:absolute;
color:white;
font-size:70px;
font-weight:bold;
text-shadow:0 0 20px red;
z-index:10;
}

canvas{
position:absolute;
}
</style>
</head>

<body>

<div class="centerText">Love you ❤️</div>

<canvas id="canvas"></canvas>

<script>
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

const particles = [];

function heart(t){
let x = 16 * Math.pow(Math.sin(t),3);
let y = 13*Math.cos(t)
- 5*Math.cos(2*t)
- 2*Math.cos(3*t)
- Math.cos(4*t);

return {x,y};
}

for(let i=0;i<1500;i++){

let t = Math.random()*Math.PI*2;
let pos = heart(t);

particles.push({
x:canvas.width/2 + pos.x*25 + (Math.random()-0.5)*20,
y:canvas.height/2 - pos.y*25 + (Math.random()-0.5)*20,
size:Math.random()*18+8,
opacity:Math.random()
});
}

function animate(){

ctx.clearRect(0,0,canvas.width,canvas.height);

particles.forEach(p=>{

ctx.fillStyle = `rgba(255,0,80,${p.opacity})`;

ctx.font = `${p.size}px Arial`;

ctx.fillText("i love you",p.x,p.y);

p.opacity += (Math.random()-0.5)*0.05;

if(p.opacity < 0.2) p.opacity = 0.2;
if(p.opacity > 1) p.opacity = 1;

});

requestAnimationFrame(animate);
}

animate();
</script>

</body>
</html>
