<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Happy Raksha Bandhan ❤️</title>

<style>
*{box-sizing:border-box}body{margin:0;background:#180b13;color:white;
font-family:Arial;text-align:center;overflow-x:hidden}
section{min-height:100vh;padding:70px 20px;display:flex;
align-items:center;justify-content:center}
.box{max-width:700px}
h1,h2{font-family:Georgia}
h1{font-size:65px}h1 span,h2{color:#ff9fbd}
p{line-height:1.8;color:#e6ccd7}
button{padding:13px 25px;border:1px solid #ff9fbd;border-radius:30px;
background:transparent;color:white;cursor:pointer}
.hero{background:radial-gradient(circle,#652842,#180b13 70%)}
.rakhi{font-size:100px;animation:float 2s infinite}
.card{background:#ffffff0d;padding:30px;border-radius:20px}
.photos{display:flex;gap:15px;justify-content:center;flex-wrap:wrap}
.photos img{width:190px;height:220px;object-fit:cover;border:8px solid white}
.gift{font-size:100px;cursor:pointer;animation:float 2s infinite}
#secret{display:none}
.final{background:radial-gradient(circle,#652842,#180b13 70%)}
@keyframes float{50%{transform:translateY(-15px)}}
@media(max-width:600px){h1{font-size:48px}.photos img{width:150px;height:180px}}
</style>
</head>

<body>

<audio id="music" loop src="assets/music.mp3"></audio>

<section class="hero">
<div class="box">
<p>FOR MY SISTER ❤️</p>
<h1>Happy <span>Raksha Bandhan</span></h1>
<p>
Even though you're far away, you're never far from my heart.
</p>
<button onclick="start()">Open My Surprise ↓</button>
</div>
</section>

<section>
<div class="box">
<p>🪢 A RAKHI FROM FAR AWAY</p>
<div class="rakhi">🪢</div>
<h2>Distance can't break our bond.</h2>
<p>
I wish I could be there today to tie this rakhi myself.
Until then, this little surprise is my rakhi for you.
</p>
</div>
</section>

<section>
<div class="box">
<p>💌 A MESSAGE FOR YOU</p>
<div class="card">
<h2>Dear Sis ❤️</h2>
<p>
Happy Raksha Bandhan! I really wish you were here today.
We've fought, laughed, annoyed each other and made
memories I'll always remember.
</p>
<p>
No matter how far away you are, you're still my sister
and I'll always be there for you.
</p>
<p>Take care and keep smiling. ❤️</p>
</div>
</div>
</section>

<section>
<div class="box">
<p>📸 OUR MEMORIES</p>
<h2>Some moments I'll always keep.</h2>

<div class="photos">
<img src="assets/photo1.jpg">
<img src="assets/photo2.jpg">
<img src="assets/photo3.jpg">
</div>
</div>
</section>

<section>
<div class="box">
<p>🎁 ONE LAST THING</p>
<h2>Click the gift ❤️</h2>

<div class="gift" onclick="openGift()">🎁</div>

<div id="secret">
<h2>You're stuck with me forever 😂❤️</h2>
<p>
Distance doesn't change what you mean to me.
Until we meet again, stay happy and take care.
</p>
</div>
</div>
</section>

<section class="final">
<div class="box">
<p>FROM ME TO YOU</p>
<h1>Happy <span>Raksha Bandhan ❤️</span></h1>
<p>Different places. Same bond.</p>
</div>
</section>

<script>
let music=document.getElementById("music");

function start(){
 music.play().catch(()=>{});
 document.querySelectorAll("section")[1]
 .scrollIntoView({behavior:"smooth"});
}

function openGift(){
 document.getElementById("secret").style.display="block";
 document.querySelector(".gift").innerHTML="💝";
}
</script>

</body>
</html>
