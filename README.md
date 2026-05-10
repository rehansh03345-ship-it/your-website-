 <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Enisha ✨</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600&family=Cormorant+Garamond:wght@500;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
overflow:hidden;
font-family:'Poppins',sans-serif;
background:#05010d;
color:white;
}

/* BACKGROUND */

body::before{
content:'';
position:fixed;
inset:0;
background:
radial-gradient(circle at top left,#8b5cf655,transparent 30%),
radial-gradient(circle at bottom right,#ff80d544,transparent 30%),
linear-gradient(135deg,#05010d,#12091f,#1d1035);
animation:bgmove 12s infinite alternate;
z-index:-5;
}

@keyframes bgmove{
0%{transform:scale(1);}
100%{transform:scale(1.08);}
}

/* LIGHTS */

.light{
position:absolute;
width:250px;
height:250px;
border-radius:50%;
filter:blur(120px);
opacity:0.25;
animation:float 7s infinite ease-in-out;
}

.light1{
background:#9b5cff;
top:-80px;
left:-80px;
}

.light2{
background:#ff77cc;
bottom:-100px;
right:-80px;
animation-delay:2s;
}

@keyframes float{
0%,100%{
transform:translateY(0);
}
50%{
transform:translateY(-35px);
}
}

/* INTRO */

#intro{
position:fixed;
inset:0;
display:flex;
justify-content:center;
align-items:center;
flex-direction:column;
text-align:center;
padding:25px;
background:rgba(0,0,0,0.45);
backdrop-filter:blur(10px);
z-index:999;
transition:1s ease;
overflow:hidden;
}

.heart{
font-size:4.5rem;
animation:pulse 2s infinite;
text-shadow:0 0 25px #ff80d5;
z-index:2;
}

@keyframes pulse{
0%,100%{
transform:scale(1);
}
50%{
transform:scale(1.15);
}
}

.intro-title{
font-family:'Cormorant Garamond',serif;
font-size:3.5rem;
margin-top:20px;
line-height:1.3;
letter-spacing:1px;
z-index:2;
text-shadow:0 0 30px rgba(255,255,255,0.25);
}

.intro-text{
margin-top:18px;
max-width:420px;
line-height:1.9;
font-size:1rem;
color:#e8dbff;
z-index:2;
}

.intro-btn{
padding:15px 38px;
border:none;
border-radius:50px;
background:rgba(255,255,255,0.08);
border:1px solid rgba(255,255,255,0.15);
backdrop-filter:blur(10px);
color:white;
font-size:1rem;
cursor:pointer;
transition:0.4s;
box-shadow:0 0 30px rgba(155,92,255,0.35);
z-index:2;
}

.intro-btn:hover{
transform:scale(1.08);
background:rgba(255,255,255,0.12);
}

/* SLIDES */

.slide{
position:absolute;
inset:0;
display:flex;
justify-content:center;
align-items:center;
padding:25px;
opacity:0;
transform:scale(1.08);
filter:blur(12px);
transition:1s ease;
pointer-events:none;
}

.slide.active{
opacity:1;
transform:scale(1);
filter:blur(0);
pointer-events:auto;
}

.card{
width:100%;
max-width:760px;
padding:42px 28px;
border-radius:35px;
background:rgba(255,255,255,0.06);
backdrop-filter:blur(14px);
border:1px solid rgba(255,255,255,0.08);
box-shadow:
0 0 40px rgba(0,0,0,0.35),
0 0 90px rgba(155,92,255,0.12);
text-align:center;
animation:fadeup 1s ease;
position:relative;
overflow:hidden;
}

.card::before{
content:'';
position:absolute;
inset:0;
background:linear-gradient(135deg,transparent,rgba(255,255,255,0.04),transparent);
}

@keyframes fadeup{
from{
opacity:0;
transform:translateY(30px);
}
to{
opacity:1;
transform:translateY(0);
}
}

h1{
font-family:'Cormorant Garamond',serif;
font-size:3.5rem;
margin-bottom:20px;
letter-spacing:1px;
}

h2{
font-family:'Cormorant Garamond',serif;
font-size:2.6rem;
margin-bottom:20px;
color:#f4ddff;
}

p{
font-size:1rem;
line-height:2.1;
color:#f5efff;
}

.btn{
margin-top:30px;
padding:14px 32px;
border:none;
border-radius:50px;
background:rgba(255,255,255,0.08);
border:1px solid rgba(255,255,255,0.15);
color:white;
font-size:1rem;
cursor:pointer;
transition:0.4s;
backdrop-filter:blur(10px);
box-shadow:0 0 25px rgba(255,255,255,0.08);
}

.btn:hover{
transform:scale(1.08);
background:rgba(255,255,255,0.12);
}

.reveal{
display:none;
margin-top:22px;
padding:22px;
border-radius:25px;
background:rgba(255,255,255,0.06);
backdrop-filter:blur(10px);
text-align:left;
animation:fadeup 0.7s ease;
}

.reveal.show{
display:block;
}

.reveal ul{
padding-left:20px;
line-height:2.2;
}

.final{
font-size:1.08rem;
line-height:2.3;
}

/* MOBILE */

@media(max-width:600px){

.intro-title{
font-size:2.6rem;
}

h1{
font-size:2.7rem;
}

h2{
font-size:2rem;
}

p{
font-size:0.93rem;
line-height:2;
}

.card{
padding:32px 22px;
}

}

</style>
</head>

<body>

<div class="light light1"></div>
<div class="light light2"></div>

<!-- INTRO -->

<div id="intro">

<div class="heart">❤</div>

<div style="
position:absolute;
width:500px;
height:500px;
background:#ff80d5;
filter:blur(180px);
opacity:0.15;
border-radius:50%;
"></div>

<h1 class="intro-title">
Are You Ready<br>
For The Surprise? ✨
</h1>

<p class="intro-text">
A cinematic memory made specially for you 💜
</p>

<p style="
margin-top:10px;
font-size:0.9rem;
letter-spacing:3px;
color:#d7c6ff;
z-index:2;
">
TOUCH TO ENTER ✨
</p>

<div style="display:flex;gap:18px;margin-top:38px;z-index:2;">

<button class="intro-btn" id="yesBtn" onclick="startStory()">
Yes I'm Ready 🌙
</button>

<button class="intro-btn" id="noBtn">
No 🙈
</button>

</div>

</div>

<!-- SLIDE 1 -->

<div class="slide active">

<div class="card">

<h1>Enisha ✨</h1>

<p>
Some people become memories...<br><br>

But some become comfort,
peace and happiness 💜
</p>

<button class="btn" onclick="nextSlide()">
Continue 🌙
</button>

</div>

</div>

<!-- SLIDE 2 -->

<div class="slide">

<div class="card">

<h2>You Feel Different ✨</h2>

<p>
Whenever I talk to you,<br><br>

everything feels calmer,
lighter and beautiful 💫
</p>

<button class="btn" onclick="nextSlide()">
Next 💜
</button>

</div>

</div>

<!-- SLIDE 3 -->

<div class="slide">

<div class="card">

<h2>Why You're Special 🌸</h2>

<button class="btn" onclick="toggleReveal()">
Reveal 💌
</button>

<div class="reveal" id="reveal">

<ul>
<li>You never judge me.</li>
<li>You make bad days feel lighter.</li>
<li>Your presence feels peaceful.</li>
<li>You understand emotions deeply.</li>
<li>You are genuinely rare ✨</li>
</ul>

</div>

<button class="btn" onclick="nextSlide()">
Continue 🌙
</button>

</div>

</div>

<!-- SLIDE 4 -->

<div class="slide">

<div class="card">

<h2>A Little Message For You 🤍</h2>

<p>

Ye jo tumhari meri dosti hai,<br>
main dil se chahta hu ki ye kabhi khatam na ho ❤️

<br><br>

Tumhare saath bakwas baatein karna bhi special lagta hai,
kyunki tum mujhe kabhi judge nahi karti ✨

<br><br>

Future mein bahut ups and downs aayenge...
but I promise,
meri friendship tumhare liye kabhi nahi badlegi 💜

</p>

<button class="btn" onclick="nextSlide()">
Continue ✨
</button>

</div>

</div>

<!-- SLIDE 5 -->

<div class="slide">

<div class="card">

<h2>Thank You ✨</h2>

<p class="final">

Thank you for giving your precious time
to this little cinematic memory 💜

<br><br>

Maybe these are just simple words...
but every line was written genuinely for you 🌸

<br><br>

And I hope this small surprise
made you smile even a little ✨

</p>

<button class="btn" onclick="nextSlide()">
Last Message 🌙
</button>

</div>

</div>

<!-- LAST SLIDE -->

<div class="slide">

<div class="card">

<h2>For Enisha 🌙</h2>

<p class="final">

Thank you for being the best friend
anyone could ever ask for 💜

<br><br>

No matter what happens in life,
I hope our friendship always stays
this beautiful and pure ✨

<br><br>

You are truly one of the rarest
and most special people in my life 🌸

<br><br>

— Your Buddy 💜

</p>

<button class="btn" onclick="restartStory()" 
style="margin-top:35px;">
Start Again ↺
</button>

</div>

</div>

<script>

let currentSlide = 0;

const slides = document.querySelectorAll('.slide');

function startStory(){

document.getElementById('intro').style.opacity='0';

setTimeout(()=>{
document.getElementById('intro').style.display='none';
},1000);

}

function nextSlide(){

slides[currentSlide].classList.remove('active');

currentSlide++;

if(currentSlide < slides.length){

slides[currentSlide].classList.add('active');

}

}

function toggleReveal(){

document.getElementById('reveal').classList.toggle('show');

}

function restartStory(){

slides.forEach(slide=>{
slide.classList.remove('active');
});

currentSlide = 0;

slides[0].classList.add('active');

}

const noBtn = document.getElementById('noBtn');
const yesBtn = document.getElementById('yesBtn');

let size = 1;

noBtn.addEventListener('click',()=>{

size += 0.15;

yesBtn.style.transform = `scale(${size})`;

});

</script>

</body>
</html>