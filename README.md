<!DOCTYPE html>
<html>
<head>

<title>Plant Disease Detection</title>

<style>

body{
font-family:Arial;
text-align:center;
background-image:url("https://images.unsplash.com/photo-1501004318641-b39e6451bec6");
background-size:cover;
}

.box{
background:white;
width:350px;
margin:auto;
margin-top:150px;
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

#uploadPage{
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

<div class="box" id="loginPage">

<h2>Plant Disease Detection</h2>

<input type="text" id="username" placeholder="Username"><br>

<input type="password" id="password" placeholder="Password"><br>

<button onclick="login()">Login</button>

<p id="error" style="color:red;"></p>

</div>


<div class="box" id="uploadPage">

<h2>Upload Leaf Image</h2>

<input type="file" id="image"><br>

<button onclick="predict()">Detect Disease</button>

<div id="result"></div>

</div>


<script>

function login(){

let u=document.getElementById("username").value;
let p=document.getElementById("password").value;

if(u==="admin" && p==="1234"){

document.getElementById("loginPage").style.display="none";
document.getElementById("uploadPage").style.display="block";

}else{

document.getElementById("error").innerText="Invalid Login";

}

}


function predict(){

let data=[

{
plant:"Tomato",
disease:"Early Blight",
confidence:"95%",
suggestion:"Use organic fungicide"
},

{
plant:"Potato",
disease:"Early Blight",
confidence:"92%",
suggestion:"Apply fungicide spray"
},

{
plant:"Mango",
disease:"Leaf Spot",
confidence:"90%",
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

let r=data[Math.floor(Math.random()*data.length)];

document.getElementById("result").innerHTML=

"Plant: "+r.plant+"<br><br>"+
"Disease: "+r.disease+"<br><br>"+
"Confidence: "+r.confidence+"<br><br>"+
"Suggestion: "+r.suggestion;

}

</script>

</body>
</html>
