from pathlib import Path

html = r'''<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>RecordManager 2D Logic Pro</title>
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
body{background:#f5f5f5}
.page{display:none}.active{display:block}
.dark-mode{background:#121212!important;color:#fff}
.dark-mode .card,.dark-mode table{background:#1e1e1e;color:#fff}
.keypad button{width:48px;height:48px;margin:2px}
</style>
</head>
<body>

<nav class="navbar navbar-dark bg-primary">
<div class="container-fluid">
<span class="navbar-brand">2D Logic Record Manager</span>
<button class="btn btn-light btn-sm" onclick="document.body.classList.toggle('dark-mode')">Dark</button>
</div>
</nav>

<div class="container mt-3">

<div id="loginPage" class="active">
<div class="card"><div class="card-body">
<h4>Login</h4>
<input id="username" class="form-control mb-2" placeholder="Username">
<input id="password" type="password" class="form-control mb-2" placeholder="Password">
<button class="btn btn-primary w-100" onclick="login()">Login</button>
<p class="mt-2">admin / 1234</p>
</div></div>
</div>

<div id="dashboardPage" class="page">

<div class="row">
<div class="col-6"><div class="card"><div class="card-body text-center"><h6>Total Records</h6><h3 id="totalRecords">0</h3></div></div></div>
<div class="col-6"><div class="card"><div class="card-body text-center"><h6>Total Amount</h6><h3 id="totalAmount">0</h3></div></div></div>
</div>

<div class="card mt-3">
<div class="card-body">
<input id="recordName" class="form-control mb-2" placeholder="Name">
<input id="recordNumber" class="form-control mb-2" placeholder="Number / Logic">
<input id="recordAmount" type="number" class="form-control mb-2" placeholder="Amount">

<button id="saveBtn" class="btn btn-success" onclick="addRecord()">Save</button>
</div>
</div>

<div class="card mt-3">
<div class="card-body">
<div class="keypad">
<button onclick="addKey('1')">1</button>
<button onclick="addKey('2')">2</button>
<button onclick="addKey('3')">3</button><br>
<button onclick="addKey('4')">4</button>
<button onclick="addKey('5')">5</button>
<button onclick="addKey('6')">6</button><br>
<button onclick="addKey('7')">7</button>
<button onclick="addKey('8')">8</button>
<button onclick="addKey('9')">9</button><br>
<button onclick="addKey('+')">+</button>
<button onclick="addKey('0')">0</button>
<button onclick="addKey('-')">-</button><br>
<button onclick="addKey('*')">*</button>
<button onclick="addKey('/')">/</button>
<button onclick="backspace()">⌫</button><br>
<button onclick="addKey('A')">A</button>
<button onclick="addKey('Z')">Z</button>
<button onclick="addKey('B')">B</button>
<button onclick="addKey('//')">//</button>
</div>
</div>
</div>

<div class="card mt-3"><div class="card-body">
<input id="searchBox" class="form-control" placeholder="Search..." onkeyup="loadRecords()">
</div></div>

<div class="card mt-3"><div class="card-body table-responsive">
<table class="table table-bordered">
<thead><tr><th>Name</th><th>Number</th><th>Amount</th></tr></thead>
<tbody id="recordTableBody"></tbody>
</table>
</div></div>

<div class="card mt-3"><div class="card-body">
<canvas id="chart"></canvas>
</div></div>

</div>
</div>

<script>
let records=JSON.parse(localStorage.getItem("records"))||[];
let chart;

const logic={
"A":["05","16","27","38","49","50","61","72","83","94"],
"ပါဝါ":["05","16","27","38","49","50","61","72","83","94"],
"Z":["07","18","24","35","69","70","81","42","53","96"],
"နက္ခ":["07","18","24","35","69","70","81","42","53","96"],
"B":["12","23","34","45","56","21","32","43","54","65","67","78","89","90","01","46","57","68","79","80"],
"ညီကို":["12","23","34","45","56","21","32","43","54","65","67","78","89","90","01","46","57","68","79","80"],
"//":["00","11","22","33","44","55","66","77","88","99"],
"အပူး":["00","11","22","33","44","55","66","77","88","99"]
};

function login(){
if(username.value==="admin"&&password.value==="1234"){
loginPage.classList.remove("active");
loginPage.style.display="none";
dashboardPage.classList.add("active");
dashboardPage.style.display="block";
loadRecords();
recordName.focus();
}else alert("admin / 1234");
}

function addKey(v){recordNumber.value+=v}
function backspace(){recordNumber.value=recordNumber.value.slice(0,-1)}

function addRecord(){
let name=recordName.value.trim();
let num=recordNumber.value.trim();
let amt=recordAmount.value.trim();

if(!name){alert("Enter Name");recordName.focus();return;}
if(!num){alert("Enter Number");recordNumber.focus();return;}
if(!amt){alert("Enter Amount");recordAmount.focus();return;}

processLogic(name,num,Number(amt));

localStorage.setItem("records",JSON.stringify(records));
loadRecords();

recordNumber.value="";
recordAmount.value="";
recordNumber.focus();
}

function processLogic(name,num,amt){

if(logic[num]){
logic[num].forEach(n=>records.push({name,number:n,amount:amt}));
return;
}

if(/^[1-9]\/$/.test(num)){
let d=num[0];
for(let i=0;i<10;i++) records.push({name,number:d+i,amount:amt});
return;
}

if(/^\/[1-9]$/.test(num)){
let d=num[1];
for(let i=0;i<10;i++) records.push({name,number:i+""+d,amount:amt});
return;
}

if(/^\*[0-9]{1,2}$/.test(num)){
let target=parseInt(num.substring(1));
for(let a=0;a<=9;a++){
for(let b=0;b<=9;b++){
let s=a+b;
if(s===target || s===target-10){
records.push({name,number:""+a+b,amount:amt});
}
}
}
return;
}

if(/^\d{2}\*$/.test(num)){
let base=num.slice(0,2);
let rev=base[1]+base[0];

if(base===rev){
records.push({name,number:base,amount:amt*2});
}else{
records.push({name,number:base,amount:amt});
records.push({name,number:rev,amount:amt});
}
return;
}

records.push({name,number:num,amount:amt});
}

function loadRecords(){
let s=(searchBox.value||"").toLowerCase();
recordTableBody.innerHTML="";
let view=records.filter(r=>r.number.toLowerCase().includes(s)||r.name.toLowerCase().includes(s));

view.forEach(r=>{
recordTableBody.innerHTML+=`<tr><td>${r.name}</td><td>${r.number}</td><td>${r.amount}</td></tr>`;
});

totalRecords.innerText=records.length;
totalAmount.innerText=records.reduce((a,b)=>a+Number(b.amount||0),0);

drawChart();
}

function drawChart(){
let ctx=document.getElementById("chart");
if(chart) chart.destroy();
chart=new Chart(ctx,{
type:"bar",
data:{
labels:records.slice(-20).map(x=>x.number),
datasets:[{label:"Amount",data:records.slice(-20).map(x=>Number(x.amount))}]
}
});
}

recordName?.addEventListener("keydown",e=>{if(e.key==="Enter")recordNumber.focus();});
recordNumber?.addEventListener("keydown",e=>{if(e.key==="Enter")recordAmount.focus();});
recordAmount?.addEventListener("keydown",e=>{if(e.key==="Enter")saveBtn.focus();});
</script>
</body>
</html>'''

path="/mnt/data/RecordManager_2D_Logic_Pro.html"
Path(path).write_text(html,encoding="utf-8")
print(path)
