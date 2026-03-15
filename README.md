<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>World Dating Site</title>

<style>

body{
font-family: Arial, sans-serif;
background:#f5f5f5;
margin:0;
text-align:center;
}

header{
background:#ff4458;
color:white;
padding:15px;
font-size:24px;
font-weight:bold;
}

.container{
margin-top:40px;
display:flex;
justify-content:center;
}

.card{
background:white;
width:320px;
border-radius:15px;
box-shadow:0 10px 25px rgba(0,0,0,0.2);
overflow:hidden;
}

.card img{
width:100%;
height:320px;
object-fit:cover;
}

.profile-info{
padding:15px;
text-align:left;
}

.profile-info h2{
margin:0;
}

.profile-info p{
color:#555;
}

.buttons{
display:flex;
justify-content:space-around;
padding:15px;
}

button{
border:none;
padding:12px 20px;
font-size:16px;
border-radius:50px;
cursor:pointer;
}

.pass{
background:#ddd;
}

.like{
background:#ff4458;
color:white;
}

</style>
</head>

<body>

<header>
🌍 World Dating Site
</header>

<div class="container">

<div class="card" id="card">

<img id="photo" src="https://randomuser.me/api/portraits/women/44.jpg">

<div class="profile-info">

<h2 id="name">Aisha, 24</h2>

<p id="location">Nairobi, Kenya</p>

<p id="bio">Loves travel, cooking and meeting new people.</p>

</div>

<div class="buttons">

<button class="pass" onclick="nextProfile()">Pass</button>

<button class="like" onclick="nextProfile()">Like</button>

</div>

</div>

</div>

<script>

const profiles = [

{
name:"Aisha, 24",
location:"Nairobi, Kenya",
bio:"Loves travel and adventure.",
photo:"https://randomuser.me/api/portraits/women/44.jpg"
},

{
name:"Lucas, 28",
location:"São Paulo, Brazil",
bio:"Football fan and music lover.",
photo:"https://randomuser.me/api/portraits/men/32.jpg"
},

{
name:"Sofia, 25",
location:"Rome, Italy",
bio:"Art and coffee enthusiast.",
photo:"https://randomuser.me/api/portraits/women/65.jpg"
},

{
name:"Daniel, 27",
location:"London, UK",
bio:"Photographer and traveler.",
photo:"https://randomuser.me/api/portraits/men/75.jpg"
}

]

let index=0

function nextProfile(){

index++

if(index>=profiles.length){
index=0
}

document.getElementById("name").innerText=profiles[index].name
document.getElementById("location").innerText=profiles[index].location
document.getElementById("bio").innerText=profiles[index].bio
document.getElementById("photo").src=profiles[index].photo

}

</script>

</body>
</html>
