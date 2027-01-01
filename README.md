# happy-new-year-2027

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy New Year 2027</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;display:flex;align-items:center;
 justify-content:center;text-align:center;padding:20px;
 font-family:Georgia,serif;color:white;
 background:radial-gradient(circle,#263b70,#090b20 75%);
 overflow-x:hidden;
}
.card{
 max-width:650px;padding:40px 25px;border:2px solid #eac76b;
 border-radius:25px;background:#ffffff12;
 box-shadow:0 0 40px #eac76b55;
}
h1{font-size:clamp(40px,9vw,65px);color:#ffdc85}
h2{font-size:clamp(65px,15vw,100px);color:#ffdc85;margin:10px}
p{font-size:20px;line-height:1.8}
button{
 background:#ffdc85;color:#20152a;border:0;
 padding:15px 25px;border-radius:30px;
 font-size:17px;cursor:pointer;font-weight:bold;
}
#message{display:none;color:#ffdc85;margin-top:25px}
</style>
</head>
<body>
<div class="card">
 <div style="font-size:45px">🎆 ❤️ 🎆</div>
 <h1>Happy New Year!</h1>
 <h2>2027</h2>
 <p>To all my wonderful friends ❤️</p>
 <p>
 May this year bring you happiness, peace,
 good health and endless success.
 May all your dreams come true.
 May your life be filled with love,
 laughter and beautiful memories.
 </p>
 <p>Wishing you all an amazing 2027! 🥳</p>
 <button onclick="document.getElementById('message').style.display='block'">
 Open Your Surprise 🎁
 </button>
 <h3 id="message">
 You are special! ❤️ Never stop shining. ✨
 </h3>
 <p>With love, from your friend ❤️</p>
</div>
</body>
</html>
