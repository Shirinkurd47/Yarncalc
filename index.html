
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content="Free knitting and crochet yarn calculator. Estimate yarn, skeins and project cost.">
<title>YarnCalc | Knitting & Crochet Calculator</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#fff;color:#292929;font-family:Arial,sans-serif}
header{padding:25px 18px;text-align:center;border-bottom:1px solid #eee}
h1{font-size:32px;margin:5px;color:#333}
header p{color:#777}
main{max-width:620px;margin:25px auto;padding:20px}
.top{display:flex;justify-content:space-between;align-items:center}
button{cursor:pointer;border:0;border-radius:9px;padding:12px 17px;background:#333;color:white;font-size:15px}
.lang{background:#eee;color:#333}
label{display:block;font-weight:bold;margin:15px 0 7px}
input{width:100%;padding:13px;border:1px solid #ccc;border-radius:8px;font-size:16px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.calculate{width:100%;margin-top:22px;background:#397b58;font-weight:bold;font-size:17px}
.result{display:none;margin-top:24px;padding:20px;background:#f4f8f5;border-radius:12px}
.result h2{margin-top:0}
.big{font-size:27px;font-weight:bold;color:#397b58}
.note{font-size:13px;color:#777;line-height:1.7}
footer{text-align:center;color:#888;padding:25px;font-size:13px}
</style>
</head>
<body>
<header>
<h1>🧶 YarnCalc</h1>
<p id="tagline">Your knitting & crochet yarn calculator</p>
</header>
<main>
<div class="top">
<h2 id="heading">Calculate your yarn</h2>
<button class="lang" onclick="toggleLang()">فارسی / English</button>
</div>
<p id="intro">Enter your swatch measurements and project size.</p>

<label id="swatchLabel">Swatch size (cm)</label>
<div class="grid">
<div><input id="sw" type="number" value="10" min="0.1" placeholder="Width"></div>
<div><input id="sh" type="number" value="10" min="0.1" placeholder="Height"></div>
</div>

<label id="weightLabel">Swatch weight (grams)</label>
<input id="weight" type="number" value="8" min="0.1">

<label id="projectLabel">Project size (cm)</label>
<div class="grid">
<div><input id="pw" type="number" value="100" min="0.1" placeholder="Width"></div>
<div><input id="ph" type="number" value="150" min="0.1" placeholder="Height"></div>
</div>

<label id="skeinLabel">Skein weight (grams)</label>
<input id="skein" type="number" value="50" min="0.1">

<label id="priceLabel">Price per skein</label>
<input id="price" type="number" value="4.5" min="0" step="0.01">

<label id="currencyLabel">Currency</label>
<select id="currency" style="width:100%;padding:12px;border:1px solid #ccc;border-radius:8px;font-size:16px">
<option value="€">EUR (€)</option>
<option value="$">USD ($)</option>
<option value="£">GBP (£)</option>
</select>

<label id="bufferLabel">Extra yarn allowance (%)</label>
<input id="buffer" type="number" value="10" min="0" max="100">

<button class="calculate" id="calc" onclick="calculate()">Calculate yarn</button>

<section class="result" id="result">
<h2 id="resultTitle">Your estimate</h2>
<p id="gramsLabel">Estimated yarn needed</p>
<div class="big" id="grams"></div>
<p id="skeinsLabel">Skeins to buy</p>
<div class="big" id="skeins"></div>
<p id="costLabel">Estimated material cost</p>
<div class="big" id="cost"></div>
<p class="note" id="disclaimer">This is an estimate. Use the same yarn, stitch pattern and tension for your swatch and project.</p>
<button onclick="saveResult()" id="save">Save result on this device</button>
<p class="note" id="saved"></p>
</section>
</main>
<footer>YarnCalc © 2026 · Made for makers</footer>

<script>
let fa=false;
function toggleLang(){
 fa=!fa;
 document.documentElement.lang=fa?'fa':'en';
 document.documentElement.dir=fa?'rtl':'ltr';
 const t={
 tagline:['ماشین حساب نخ بافتنی و قلاب‌بافی','Your knitting & crochet yarn calculator'],
 heading:['محاسبه مقدار نخ','Calculate your yarn'],
 intro:['اندازه نمونه بافت و پروژه را وارد کنید.','Enter your swatch measurements and project size.'],
 swatchLabel:['ابعاد نمونه بافت (سانتی‌متر)','Swatch size (cm)'],
 weightLabel:['وزن نمونه بافت (گرم)','Swatch weight (grams)'],
 projectLabel:['ابعاد پروژه (سانتی‌متر)','Project size (cm)'],
 skeinLabel:['وزن هر کلاف (گرم)','Skein weight (grams)'],
 priceLabel:['قیمت هر کلاف','Price per skein'],
 currencyLabel:['واحد پول','Currency'],
 bufferLabel:['درصد نخ اضافه','Extra yarn allowance (%)'],
 calc:['محاسبه مقدار نخ','Calculate yarn'],
 resultTitle:['برآورد شما','Your estimate'],
 gramsLabel:['مقدار نخ مورد نیاز','Estimated yarn needed'],
 skeinsLabel:['تعداد کلاف مورد نیاز','Skeins to buy'],
 costLabel:['هزینه تقریبی نخ','Estimated material cost'],
 disclaimer:['این محاسبه تقریبی است. نمونه بافت باید با همان نخ، طرح و ضخامت میل یا قلاب پروژه تهیه شود.','This is an estimate. Use the same yarn, stitch pattern and tension for your swatch and project.'],
 save:['ذخیره نتیجه در این دستگاه','Save result on this device']
 };
 for(const id in t)document.getElementById(id).textContent=t[id][fa?0:1];
}
function calculate(){
 const sw=+document.getElementById('sw').value;
 const sh=+document.getElementById('sh').value;
 const w=+document.getElementById('weight').value;
 const pw=+document.getElementById('pw').value;
 const ph=+document.getElementById('ph').value;
 const skein=+document.getElementById('skein').value;
 const price=+document.getElementById('price').value;
 const buffer=+document.getElementById('buffer').value;
 if([sw,sh,w,pw,ph,skein].some(x=>!Number.isFinite(x)||x<=0)||!Number.isFinite(price)||price<0||!Number.isFinite(buffer)||buffer<0||buffer>100){
 alert(fa?'لطفاً همه مقادیر را درست وارد کنید.':'Please enter valid positive measurements and values.');
 return;
 }
 const grams=(w/(sw*sh))*pw*ph*(1+buffer/100);
 const count=Math.ceil(grams/skein);
 const currency=document.getElementById('currency').value;
 document.getElementById('grams').textContent=grams.toFixed(0)+' g';
 document.getElementById('skeins').textContent=count;
 document.getElementById('cost').textContent=currency+(count*price).toFixed(2);
 document.getElementById('result').style.display='block';
 document.getElementById('saved').textContent='';
 window.lastResult={grams:grams.toFixed(0),count,cost:(count*price).toFixed(2),currency};
}
function saveResult(){
 if(!window.lastResult)return;
 try{
 localStorage.setItem('yarncalc-result',JSON.stringify(window.lastResult));
 document.getElementById('saved').textContent=fa?'نتیجه روی این دستگاه ذخیره شد.':'Result saved on this device.';
 }catch(e){
 document.getElementById('saved').textContent=fa?'ذخیره‌سازی در این مرورگر در دسترس نیست.':'Local saving is unavailable in this browser.';
 }
}
</script>
</body>
</html>
