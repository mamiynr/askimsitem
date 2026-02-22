<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Benim Biricik Aşkım 💜</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:-apple-system,BlinkMacSystemFont,sans-serif;
}

body{
    height:100vh;
    background:linear-gradient(135deg,#4b0082,#8a2be2,#c77dff);
    overflow:hidden;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    color:white;
}

.container{
    padding:20px;
    max-width:90%;
}

h1{
    font-size:24px;
    margin-bottom:20px;
}

button{
    padding:12px 20px;
    margin:10px;
    font-size:16px;
    border:none;
    border-radius:25px;
    cursor:pointer;
    font-weight:bold;
}

#yesBtn{
    background:white;
    color:#6a00f4;
}

#noBtn{
    background:#ff4d6d;
    color:white;
    position:relative;
}

#message{
    margin-top:20px;
    font-size:20px;
    animation:fadeIn 1s ease-in-out;
}

.heart{
    position:fixed;
    bottom:-10px;
    color:red;
    animation:floatUp 6s linear infinite;
}

@keyframes floatUp{
    0%{transform:translateY(0);opacity:1;}
    100%{transform:translateY(-110vh);opacity:0;}
}

@keyframes fadeIn{
    from{opacity:0;}
    to{opacity:1;}
}
</style>
</head>

<body>

<div class="container">
    <h1>Beni Seviyor Musun? 😏</h1>

    <button id="yesBtn" onclick="love()">Evet Hem de Çok 💜</button>
    <button id="noBtn" onmouseover="moveButton()">Hayır 😈</button>

    <div id="message"></div>
</div>

<script>

function moveButton(){
    const btn = document.getElementById("noBtn");
    btn.style.position="absolute";
    btn.style.left=Math.random()*80+"%";
    btn.style.top=Math.random()*80+"%";
}

function love(){
    document.getElementById("message").innerHTML =
    "Sana Aşığım 💖<br>Seni Çok Seviyorum 💞<br>Eşim 💍❤️";
    startHearts();
}

function startHearts(){
    setInterval(createHeart,300);
}

function createHeart(){
    const heart=document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML="❤️";
    heart.style.left=Math.random()*100+"vw";
    heart.style.fontSize=(Math.random()*25+15)+"px";
    document.body.appendChild(heart);

    setTimeout(()=>{heart.remove();},6000);
}

</script>

</body>
</html>
