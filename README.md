# Bwl-wash-report
team is our streanth

<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#00bcd4">
<title>BWL Wash Report</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#e8faff;font-family:Arial,sans-serif;color:#123}
header{background:#00acc1;color:white;padding:20px;text-align:center}
header h2{margin:0}
main{max-width:650px;margin:auto;padding:15px}
.card{background:white;padding:16px;border-radius:14px;margin-bottom:15px;box-shadow:0 3px 12px #b7dce4}
label{display:block;font-weight:bold;margin:12px 0 5px}
input,select{width:100%;padding:12px;border:1px solid #b5dce4;border-radius:8px;font-size:16px}
button{border:0;border-radius:9px;padding:13px;background:#00acc1;color:white;font-size:16px;font-weight:bold;cursor:pointer}
.submit{width:100%;padding:17px;font-size:19px;background:#008c9e;margin-top:15px}
.actions{display:flex;gap:8px;flex-wrap:wrap}
.actions button{flex:1}
table{width:100%;border-collapse:collapse;font-size:13px}
th,td{padding:9px;border-bottom:1px solid #ddd;text-align:center}
th{background:#d9f7fc}
.summary{font-weight:bold;font-size:16px}
.small{font-size:12px;color:#567}
</style>
</head>
<body>
<header>
<h2>BWL Wash Report</h2>
<p>Bright Wash Limited | Audit Team</p>
</header>
<main>
<div class="card">
<h3>Wash Entry</h3>
<label>Date</label>
<input type="date" id="date">
<label>Factory</label>
<select id="factory">
<option>BWL-01</option><option>BWL-02</option>
</select>
<label>Shift</label>
<select id="shift">
<option>Day</option><option>Night</option>
</select>
<label>Machine No</label>
<select id="machine"></select>
<label>Wash Type</label>
<select id="wash">
<option>Re-Wash</option>
<option>Rinse-Wash</option>
<option>Water-Wash</option>
</select>
<label>Washing Time (Minutes)</label>
<input type="number" id="time" min="1" placeholder="Enter washing time">
<label>Quantity (Pcs)</label>
<input type="number" id="qty" min="1" placeholder="Enter quantity">
<button class="submit" onclick="save()">SUBMIT REPORT</button>
</div>

<div class="card">
<h3>Shift Summary</h3>
<div id="summary" class="summary">No report submitted</div>
</div>

<div class="card">
<h3>Machine Summary</h3>
<div style="overflow-x:auto">
<table>
<thead><tr><th>Machine</th><th>Wash Type</th><th>Quantity</th><th>Time</th></tr></thead>
<tbody id="machineSummary"></tbody>
</table>
</div>
</div>

<div class="card">
<h3>Report History</h3>
<div style="overflow-x:auto">
<table>
<thead><tr><th>Date</th><th>Factory</th><th>Shift</th><th>Machine</th><th>Wash</th><th>Qty</th></tr></thead>
<tbody id="history"></tbody>
</table>
</div>
<div class="actions" style="margin-top:12px">
<button onclick="share()">WhatsApp Share</button>
<button onclick="exportCSV()">Export CSV</button>
<button onclick="exportJPG()">Save JPG</button>
</div>
<p class="small">Data is saved on this device.</p>
</div>
</main>
<script>
const $=id=>document.getElementById(id);
for(let i=1;i<=80;i++){
 let o=document.createElement('option');
 o.value=i;o.textContent='Machine '+i;
 $('machine').appendChild(o);
}
$('date').value=new Date().toISOString().slice(0,10);

let records=[];
try{records=JSON.parse(localStorage.getItem('bwlReports')||'[]')}catch(e){records=[]}

function save(){
 let r={
 date:$('date').value,
 factory:$('factory').value,
 shift:$('shift').value,
 machine:$('machine').value,
 wash:$('wash').value,
 time:Number($('time').value),
 qty:Number($('qty').value)
 };
 if(!r.date||!r.time||r.time<1||!r.qty||r.qty<1){
 alert('Date, Washing Time and Quantity দিন');
 return;
 }
 records.push(r);
 localStorage.setItem('bwlReports',JSON.stringify(records));
 $('time').value='';$('qty').value='';
 render();
 alert('Report saved successfully!');
}
function filtered(){
 return records.filter(r=>r.date===$('date').value&&
 r.factory===$('factory').value&&r.shift===$('shift').value);
}
function render(){
 let data=filtered();
 let qty=data.reduce((s,r)=>s+r.qty,0);
 let time=data.reduce((s,r)=>s+r.time,0);
 $('summary').innerHTML=
 'Total Entries: '+data.length+'<br>'+
 'Total Quantity: '+qty+' Pcs<br>'+
 'Total Washing Time: '+time+' Minutes';

 let groups={};
 data.forEach(r=>{
 let k=r.machine+'-'+r.wash;
 if(!groups[k])groups[k]={machine:r.machine,wash:r.wash,qty:0,time:0};
 groups[k].qty+=r.qty;groups[k].time+=r.time;
 });
 $('machineSummary').innerHTML=Object.values(groups).map(g=>
 `<tr><td>${g.machine}</td><td>${g.wash}</td><td>${g.qty}</td><td>${g.time} min</td></tr>`
 ).join('')||'<tr><td colspan="4">No data</td></tr>';

 $('history').innerHTML=records.slice().reverse().map((r,i)=>
 `<tr><td>${r.date}</td><td>${r.factory}</td><td>${r.shift}</td><td>${r.machine}</td><td>${r.wash}</td><td>${r.qty}</td></tr>`
 ).join('');
}
function reportText(){
 let d=filtered();
 let total=d.reduce((s,r)=>s+r.qty,0);
 let t=d.reduce((s,r)=>s+r.time,0);
 let text='BWL WASH REPORT\nDate: '+$('date').value+
 '\nFactory: '+$('factory').value+
 '\nShift: '+$('shift').value+
 '\nTotal Quantity: '+total+' Pcs'+
 '\nTotal Washing Time: '+t+' Minutes\n\nMachine Summary\n';
 d.forEach(r=>text+='Machine '+r.machine+' | '+r.wash+' | '+r.qty+' Pcs | '+r.time+' Min\n');
 return text;
}
function share(){
 location.href='https://wa.me/?text='+encodeURIComponent(reportText());
}
function exportCSV(){
 let rows=[['Date','Factory','Shift','Machine','Wash Type','Washing Time','Quantity']];
 records.forEach(r=>rows.push([r.date,r.factory,r.shift,r.machine,r.wash,r.time,r.qty]));
 let csv='\uFEFF'+rows.map(a=>a.join(',')).join('\n');
 let blob=new Blob([csv],{type:'text/csv;charset=utf-8'});
 let a=document.createElement('a');
 a.href=URL.createObjectURL(blob);a.download='BWL-Wash-Report.csv';a.click();
 URL.revokeObjectURL(a.href);
}
function exportJPG(){
 let d=filtered();
 let canvas=document.createElement('canvas');
 canvas.width=900;canvas.height=650;
 let c=canvas.getContext('2d');
 c.fillStyle='#ffffff';c.fillRect(0,0,900,650);
 c.fillStyle='#008c9e';c.font='bold 34px Arial';
 c.fillText('BWL WASH REPORT',35,55);
 c.fillStyle='#123';c.font='22px Arial';
 c.fillText('Date: '+$('date').value,35,105);
 c.fillText('Factory: '+$('factory').value+' | Shift: '+$('shift').value,35,145);
 c.fillText('Total Quantity: '+d.reduce((s,r)=>s+r.qty,0)+' Pcs',35,195);
 c.fillText('Total Washing Time: '+d.reduce((s,r)=>s+r.time,0)+' Minutes',35,235);
 c.fillText('Machine  |  Wash Type  |  Quantity  |  Time',35,300);
 d.slice(0,12).forEach((r,i)=>{
 c.fillText(r.machine+'  |  '+r.wash+'  |  '+r.qty+'  |  '+r.time+' Min',35,345+i*25);
 });
 let a=document.createElement('a');
 a.download='BWL-Wash-Report.jpg';
 a.href=canvas.toDataURL('image/jpeg',0.95);a.click();
}
render();
</script>
</body>
</html>
