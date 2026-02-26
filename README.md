<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para Mi Risitas Hermosa 💖</title>

<style>
body{
    margin:0;
    padding:0;
    background: linear-gradient(135deg,#ff9ecf,#ffc3e6);
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    font-family: 'Segoe UI', sans-serif;
    overflow:hidden;
}

.container{
    text-align:center;
    position:relative;
}

.envelope{
    width:220px;
    height:160px;
    background:#ff4d88;
    position:relative;
    cursor:pointer;
    border-radius:8px;
    transition:0.6s;
}

.envelope:before{
    content:"";
    position:absolute;
    top:-80px;
    left:0;
    width:0;
    height:0;
    border-left:110px solid transparent;
    border-right:110px solid transparent;
    border-bottom:80px solid #ff4d88;
}

.open .envelope{
    transform:translateY(-250px);
    opacity:0;
}

.letter{
    width:350px;
    max-width:90%;
    background:white;
    padding:25px;
    border-radius:20px;
    box-shadow:0 20px 40px rgba(0,0,0,0.2);
    opacity:0;
    transform:scale(0.8);
    transition:0.8s;
    position:relative;
    z-index:2;
}

.open .letter{
    opacity:1;
    transform:scale(1);
}

h1{
    color:#ff4d88;
    margin-bottom:15px;
}

p{
    color:#444;
    font-size:16px;
    line-height:1.7;
    text-align:left;
}

.heart{
    position:absolute;
    color:#ff4d88;
    font-size:20px;
    animation: float 6s infinite;
    opacity:0.7;
}

@keyframes float{
    0%{transform:translateY(0) scale(1);}
    50%{transform:translateY(-100px) scale(1.3);}
    100%{transform:translateY(-200px) scale(1);}
}
</style>
</head>

<body>

<div class="container" onclick="openLetter()">
    <div class="envelope"></div>

    <div class="letter">
        <h1>Feliz Cumpleaños, Mi Risitas Hermosa 💖</h1>
        <p>
        Amada mía, hoy vengo a celebrar a tu lado un año más de vida,  
        un año más con el que Dios te bendice a ti y a toda tu familia.  

        Hoy tenemos que celebrar a lo grande porque en este día llegó una maravillosa mujer al mundo…  
        ¿quién exactamente? Mi amada esposa, vida mía.  

        Me sobran palabras de agradecimiento llenas de muchísimo amor.  
        A día de hoy sigo sin comprender lo feliz que me haces.  

        Te deseo lo mejor en este y todos los días del año, y espero que Diosito te siga cuidando tanto como siempre lo ha hecho.  

        Mi niña, ¿cómo te digo que te amo?  
        ¿Cómo te digo que te necesito?  
        Que eres todo lo que está bien en esta vida.  

        Nunca dejes que nadie apague ese bello brillo que sale de tu interior.  
        Que nadie te diga qué puedes hacer o qué no,  
        que nadie te diga quién eres, porque eso solamente lo sabes tú.  

        Que ese bello amanecer en tus ojos nunca termine,  
        que esa sonrisa radiante nunca deje de reír,  
        que la mujer de la que me enamoré nunca deje de existir.  

        Hoy y siempre, vida mía…  
        <strong>TE AMO CON TODO MI SER 💕</strong>
        </p>
    </div>
</div>

<audio id="music" src="https://www.bensound.com/bensound-music/bensound-romantic.mp3"></audio>

<script>
function openLetter(){
    document.body.classList.add("open");
    document.getElementById("music").play();

    for(let i=0;i<20;i++){
        let heart = document.createElement("div");
        heart.className="heart";
        heart.innerHTML="💖";
        heart.style.left=Math.random()*100+"vw";
        heart.style.top="80vh";
        heart.style.animationDuration=(4+Math.random()*3)+"s";
        document.body.appendChild(heart);
    }
}
</script>

</body>
</html>
