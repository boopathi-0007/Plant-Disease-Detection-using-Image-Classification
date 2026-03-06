<!DOCTYPE html>
<html>
<head>
<title>Plant Disease Detection</title>

<style>

body{
font-family: Arial;
background:#f2f2f2;
text-align:center;
}

.container{
background:white;
width:400px;
margin:auto;
margin-top:80px;
padding:30px;
border-radius:10px;
box-shadow:0 0 10px gray;
}

input{
padding:10px;
width:80%;
margin:10px;
}

button{
padding:10px 20px;
background:green;
color:white;
border:none;
cursor:pointer;
}

#uploadSection{
display:none;
}

#result{
margin-top:20px;
font-size:18px;
color:green;
}

</style>
</head>

<body>

<div class="container" id="loginSection">

<h2>Plant Disease Detection Login</h2>

<input type="text" id="username" placeholder="Username"><br>

<input type="password" id="password" placeholder="Password"><br>

<button onclick="login()">Login</button>

<p id="loginError" style="color:red;"></p>

</div>

<div class="container" id="uploadSection">

<h2>Upload Leaf Image</h2>

<input type="file" id="imageInput"><br>

<button onclick="predict()">Detect Disease</button>

<div id="result"></div>

</div>

<script>

function login(){

let user=document.getElementById("username").value;
let pass=document.getElementById("password").value;

if(user==="admin" && pass==="1234"){

document.getElementById("loginSection").style.display="none";
document.getElementById("uploadSection").style.display="block";

}else{

document.getElementById("loginError").innerText="Invalid Login";

}

}

function predict(){

let diseases=[
{
plant:"Tomato",
disease:"Early Blight",
confidence:"95%",
suggestion:"Use organic fungicide"
},

{
plant:"Potato",
disease:"Early Blight",
confidence:"93%",
suggestion:"Apply fungicide spray"
},

{
plant:"Mango",
disease:"Leaf Spot",
confidence:"92%",
suggestion:"Use neem oil spray"
},

{
plant:"Corn",
disease:"Rust Disease",
confidence:"91%",
suggestion:"Apply copper fungicide"
},

{
plant:"Apple",
disease:"Scab Disease",
confidence:"94%",
suggestion:"Use fungicide treatment"
}

];

let random=diseases[Math.floor(Math.random()*diseases.length)];

document.getElementById("result").innerHTML=

"Plant: "+random.plant+"<br><br>"+
"Disease: "+random.disease+"<br><br>"+
"Confidence: "+random.confidence+"<br><br>"+
"Suggestion: "+random.suggestion;

}

</script>

</body>
</html>
