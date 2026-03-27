<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Government Services Dashboard</title>

<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&family=Montserrat:wght@600;700&display=swap" rel="stylesheet">

<style>

*{margin:0;padding:0;box-sizing:border-box}

body{
font-family:'Roboto',sans-serif;
background:linear-gradient(rgba(5,5,20,.95),rgba(5,5,20,.95)),
url("https://images.unsplash.com/photo-1588776814546-1ffcf47267d7");
background-size:cover;
background-attachment:fixed;
color:#fff;
}

header{
text-align:center;
padding:2rem;
background:rgba(0,0,0,.7);
box-shadow:0 0 25px #00f2ff;
}

header h1{
font-family:'Montserrat',sans-serif;
font-size:2.6rem;
text-shadow:0 0 10px #00f2ff,0 0 20px #ff00ff;
}

.language{
margin-top:10px;
}

.language select{
padding:6px 10px;
border-radius:6px;
background:#000;
color:#00f2ff;
border:1px solid #00f2ff;
}

.search{
margin-top:12px;
}

.search input{
padding:8px 14px;
width:260px;
border-radius:8px;
border:1px solid #00f2ff;
background:#000;
color:#fff;
}

.services{
max-width:1200px;
margin:30px auto;
padding:1rem
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:1.5rem
}

.card{
border-radius:18px;
padding:1.5rem;
text-align:center;
background:rgba(0,0,0,.7);
border:2px solid #00f2ff;
box-shadow:0 0 12px #00f2ff,0 0 25px #ff00ff;
}

.icon{
font-size:2.6rem;
margin-bottom:.4rem
}

.title{
font-weight:bold;
margin-bottom:.4rem;
}

.open{
display:inline-block;
margin-top:.4rem;
padding:.4rem 1rem;
background:#000;
border-radius:8px;
text-decoration:none;
color:#00f2ff;
font-weight:bold;
}

.videoBtn{
display:inline-block;
margin-top:6px;
padding:.4rem 1rem;
background:#000;
border-radius:8px;
text-decoration:none;
color:#ff00ff;
font-weight:bold;
}

</style>
</head>

<body>

<header>

<h1>Government Services Dashboard</h1>

<div class="language">
<select onchange="changeLanguage()" id="lang">
<option value="en">English</option>
<option value="ta">Tamil</option>
<option value="hi">Hindi</option>
<option value="te">Telugu</option>
<option value="ml">Malayalam</option>
<option value="kn">Kannada</option>
</select>
</div>

<div class="search">
<input type="text" id="searchInput" placeholder="Search services..." onkeyup="searchServices()">
</div>

</header>

<section class="services">
<div class="grid" id="servicesGrid"></div>
</section>

<script>

let language="en";

const services=[

{icon:"🆔",title:{en:"Aadhaar Services",ta:"ஆதார் சேவைகள்"},link:"https://myaadhaar.uidai.gov.in/",video:"https://www.youtube.com/results?search_query=how+to+apply+aadhaar+online"},

{icon:"💳",title:{en:"PAN Card",ta:"பான் கார்டு"},link:"https://www.pan.utiitsl.com/PAN/",video:"https://www.youtube.com/results?search_query=how+to+apply+pan+card+online+india"},

{icon:"🗳️",title:{en:"Voter ID",ta:"வாக்காளர் அட்டை"},link:"https://eci.gov.in/",video:"https://www.youtube.com/results?search_query=voter+id+apply+online+india"},

{icon:"📄",title:{en:"Passport",ta:"பாஸ்போர்ட்"},link:"https://www.passportindia.gov.in/",video:"https://www.youtube.com/results?search_query=passport+apply+online+india"},

{icon:"📂",title:{en:"DigiLocker",ta:"டிஜிலாக்கர்"},link:"https://www.digilocker.gov.in/",video:"https://www.youtube.com/results?search_query=digilocker+india+how+to+use"},

{icon:"💰",title:{en:"GST Portal",ta:"ஜிஎஸ்டி போர்டல்"},link:"https://www.gst.gov.in/",video:"https://www.youtube.com/results?search_query=gst+registration+india"},

{icon:"🎓",title:{en:"Scholarships",ta:"உதவித்தொகை"},link:"https://scholarships.gov.in/",video:"https://www.youtube.com/results?search_query=national+scholarship+portal+apply"},

{icon:"🏳️‍⚧️",title:{en:"Transgender ID Portal",ta:"திருநங்கை அடையாள அட்டை"},link:"https://transgender.dosje.gov.in/Applicant/HomeN",video:"https://www.youtube.com/results?search_query=transgender+id+card+india+apply"},

{icon:"🚀",title:{en:"Startup India",ta:"ஸ்டார்ட்அப் இந்தியா"},link:"https://www.startupindia.gov.in/",video:"https://www.youtube.com/results?search_query=startup+india+registration"},

{icon:"🌾",title:{en:"Agriculture Services",ta:"வேளாண்மை சேவைகள்"},link:"https://agricoop.nic.in/",video:"https://www.youtube.com/results?search_query=agriculture+schemes+india"},

{icon:"🚆",title:{en:"IRCTC Rail Services",ta:"ரயில் சேவைகள்"},link:"https://www.irctc.co.in/",video:"https://www.youtube.com/results?search_query=book+train+ticket+irctc"},

{icon:"🚗",title:{en:"Driving Licence",ta:"ஓட்டுநர் உரிமம்"},link:"https://parivahan.gov.in/",video:"https://www.youtube.com/results?search_query=driving+licence+apply+online+india"},

{icon:"⚖️",title:{en:"e-Courts",ta:"இ-நீதிமன்றம்"},link:"https://ecourts.gov.in/",video:"https://www.youtube.com/results?search_query=ecourts+case+status+india"},

{icon:"🏥",title:{en:"Ayushman Bharat",ta:"ஆயுஷ்மான் பாரத்"},link:"https://pmjay.gov.in/",video:"https://www.youtube.com/results?search_query=ayushman+bharat+apply"},

{icon:"🏛️",title:{en:"Tamil Nadu e-Sevai",ta:"தமிழ்நாடு இ-சேவை"},link:"https://www.tnesevai.tn.gov.in/",video:"https://www.youtube.com/results?search_query=tn+esevai+services"},

{icon:"🌾",title:{en:"PM Kisan",ta:"பிஎம் கிசான்"},link:"https://pmkisan.gov.in/",video:"https://www.youtube.com/results?search_query=pm+kisan+registration"},

{icon:"🎓",title:{en:"TNGASA Admission",ta:"TNGASA சேர்க்கை"},link:"https://www.tngasa.in/",video:"https://www.youtube.com/results?search_query=tngasa+admission+process"},

{icon:"👷",title:{en:"EPFO Services",ta:"EPFO சேவைகள்"},link:"https://www.epfindia.gov.in/",video:"https://www.youtube.com/results?search_query=epfo+pf+withdrawal"},

{icon:"👴",title:{en:"Central Pension Portal",ta:"மத்திய ஓய்வூதியம்"},link:"https://dotpension.gov.in/Login/Index",video:"https://www.youtube.com/results?search_query=central+pension+portal+india"},

{icon:"📢",title:{en:"MyScheme Portal",ta:"என் திட்டம் போர்டல்"},link:"https://www.myscheme.gov.in/",video:"https://www.youtube.com/results?search_query=myscheme+portal+india+how+to+apply"},

{icon:"🏥",title:{en:"CMC Health Enrollment",ta:"CMC சுகாதார பதிவு"},link:"https://docs.cmchistn.com/entrollement/EnrolmentForm",video:"https://www.youtube.com/results?search_query=cmc+health+enrollment+india"},

{icon:"🏠",title:{en:"PMAY Eligibility Check",ta:"PMAY தகுதி சரிபார்ப்பு"},link:"https://pmaymis.gov.in/PMAYMIS2_2024/PMAY_SURVEY/EligiblityCheck.aspx",video:"https://www.youtube.com/results?search_query=pmay+eligibility+check+india"}

];

const grid=document.getElementById("servicesGrid");

function loadServices(){
grid.innerHTML="";
services.forEach(service=>{
const card=document.createElement("div");
card.className="card";

card.innerHTML=`
<div class="icon">${service.icon}</div>
<div class="title">${service.title[language]}</div>
<a class="open" href="${service.link}" target="_blank">Open Service</a><br>
<a class="videoBtn" href="${service.video}" target="_blank">Guidance Video</a>
`;

grid.appendChild(card);
});
}

function changeLanguage(){
language=document.getElementById("lang").value;
loadServices();
}

function searchServices(){
let input=document.getElementById("searchInput").value.toLowerCase();
let cards=document.getElementsByClassName("card");

for(let i=0;i<cards.length;i++){
let title=cards[i].querySelector(".title").innerText.toLowerCase();
cards[i].style.display=title.includes(input)?"block":"none";
}
}

loadServices();

</script>

</body>
</html>
