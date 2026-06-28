<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Random Fun Facts</title>

<style>
body{
font-family:Arial,sans-serif;
background:linear-gradient(135deg,#4CAF50,#2196F3);
display:flex;
justify-content:center;
align-items:center;
height:100vh;
margin:0;
}

.container{
background:white;
padding:30px;
border-radius:15px;
text-align:center;
max-width:400px;
box-shadow:0 5px 15px rgba(0,0,0,0.2);
}

h1{
color:#333;
}

p{
font-size:20px;
color:#555;
min-height:60px;
}

button{
padding:12px 20px;
border:none;
background:#2196F3;
color:white;
border-radius:8px;
font-size:16px;
cursor:pointer;
}

button:hover{
background:#1976D2;
}
</style>
</head>

<body>

<div class="container">
<h1>🎉 Random Fun Facts</h1>

<p id="fact">Click the button to see a fun fact!</p>

<button onclick="showFact()">Show Another Fact</button>
</div>

<script>
const facts=[
"Honey never spoils.",
"Octopuses have three hearts.",
"Bananas are berries.",
"The Eiffel Tower grows taller in summer.",
"A group of flamingos is called a flamboyance.",
"Sharks are older than trees."
];

function showFact(){
const random=Math.floor(Math.random()*facts.length);
document.getElementById("fact").innerHTML=facts[random];
}
</script>

</body>
</html>
