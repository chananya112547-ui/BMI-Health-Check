# <!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#167d9a">
<title>Health Check | ระบบประเมินสุขภาพเบื้องต้น</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#f1f6f8;
 color:#263c49;
 font-family:Arial,"Noto Sans Thai",sans-serif
}
.app{max-width:650px;margin:auto;background:white;min-height:100vh}
header{background:#e8f3f7;padding:28px 22px;color:#164b62}
.brand{font-size:13px;font-weight:bold;letter-spacing:2px}
header h1{font-size:26px;margin:20px 0 8px}
header p{font-size:13px;color:#557484}
nav{display:flex;gap:8px;padding:14px;position:sticky;top:0;background:white;z-index:2}
nav button{flex:1;background:#edf4f6;color:#315768}
nav button.active{background:#167d9a;color:white}
main{padding:20px}
h2{font-size:19px;color:#164b62;margin:20px 0 14px}
label{display:block;font-size:14px;margin:14px 0 7px}
input,select{
 width:100%;padding:14px;border:1px solid #cad9df;
 border-radius:10px;font-size:16px;background:white;color:#263c49
}
button{border:0;border-radius:10px;padding:13px;font-size:15px;cursor:pointer}
.primary{width:100%;background:#167d9a;color:white;margin-top:20px}
.secondary{width:100%;background:#edf2f4;color:#345;margin-top:10px}
.result{padding:17px;background:#edf5f8;border-radius:12px;margin:12px 0;line-height:1.7}
.result strong{font-size:25px;color:#167d9a}
.status{font-weight:bold}
.good{color:#16834b}
.warn{color:#b47712}
.bad{color:#c13b42}
details{padding:15px;margin:10px 0;background:#f2f6f8;border-radius:10px;line-height:1.8}
summary{font-weight:bold;cursor:pointer;color:#164b62}
.small{font-size:12px;color:#71838d;line-height:1.7}
footer{padding:22px;background:#e8f3f7;font-size:12px;color:#527181;text-align:center;line-height:1.7}
[hidden]{display:none!important}
@media print{
 nav,header,.primary,.secondary{display:none!important}
 body,.app{background:white}
}
</style>
</head>

<body>
<div class="app">

<header>
<div class="brand">♥ HEALTH CHECK</div>
<h1>ระบบประเมินสุขภาพเบื้องต้น</h1>
<p>BMI · Waist Circumference · Waist-to-Height Ratio</p>
</header>

<nav>
<button id="navCheck" class="active" onclick="showTab('check')">ประเมินสุขภาพ</button>
<button id="navLearn" onclick="showTab('learn')">ความรู้สุขภาพ</button>
</nav>

<main id="check">

<h2>1. ข้อมูลทั่วไป</h2>

<label for="sex">เพศ</label>
<select id="sex">
<option value="female">หญิง</option>
<option value="male">ชาย</option>
</select>

<label for="age">อายุ (ปี)</label>
<input id="age" type="number" min="18" max="120" placeholder="กรอกอายุ">

<h2>2. ข้อมูลร่างกาย</h2>

<label for="weight">น้ำหนัก (กิโลกรัม)</label>
<input id="weight" type="number" min="1" step="0.1" placeholder="เช่น 55">

<label for="height">ส่วนสูง (เซนติเมตร)</label>
<input id="height" type="number" min="1" step="0.1" placeholder="เช่น 165">

<label for="waist">รอบเอว (เซนติเมตร)</label>
<input id="waist" type="number" min="1" step="0.1" placeholder="เช่น 80">

<p class="small">
วิธีวัดรอบเอว: ยืนตรง ผ่อนคลายหน้าท้อง วางสายวัดขนานกับพื้น
ไม่แขม่วท้องและไม่รัดสายวัดแน่นจนเกินไป
</p>

<button class="primary" onclick="calculate()">คำนวณผลประเมิน</button>
<button class="secondary" onclick="resetForm()">ล้างข้อมูล</button>

<section id="results" hidden>

<h2>3. ผลการประเมิน</h2>

<div class="result" id="bmiResult"></div>
<div class="result" id="waistResult"></div>
<div class="result" id="ratioResult"></div>

<h2>4. คำแนะนำด้านสุขภาพ</h2>
<div class="result" id="advice"></div>

<p class="small">
ผลการประเมินนี้เป็นเพียงการคัดกรองสุขภาพเบื้องต้น
ไม่สามารถใช้แทนการวินิจฉัยโรคโดยแพทย์ได้
</p>

<button class="primary" onclick="window.print()">พิมพ์ / บันทึกเป็น PDF</button>
<button class="secondary" onclick="copyResult()">คัดลอกผลการประเมิน</button>

</section>
</main>

<main id="learn" hidden>

<h2>คลังความรู้สุขภาพ</h2>

<details open>
<summary>BMI คืออะไร?</summary>
<p>ดัชนีมวลกาย (Body Mass Index: BMI) เป็นค่าที่ใช้ประเมินความสัมพันธ์ระหว่างน้ำหนักตัวและส่วนสูง เพื่อคัดกรองภาวะน้ำหนักตัวเบื้องต้น</p>
<p><b>สูตรการคำนวณ:</b> BMI = น้ำหนักตัว (กก.) ÷ ส่วนสูง (เมตร)²</p>
</details>

<details>
<summary>เกณฑ์ BMI สำหรับประชากรเอเชีย</summary>
<p>ต่ำกว่า 18.5 = น้ำหนักน้อย</p>
<p>18.5–22.9 = น้ำหนักปกติ</p>
<p>23.0–24.9 = น้ำหนักเกิน</p>
<p>25.0–29.9 = โรคอ้วนระดับ 1</p>
<p>ตั้งแต่ 30.0 ขึ้นไป = โรคอ้วนระดับ 2</p>
<p class="small">
เป็นเกณฑ์คัดกรองสำหรับผู้ใหญ่ที่ใช้ในบางแนวทางสำหรับประชากรเอเชีย
ไม่ใช่เกณฑ์วินิจฉัยโรคโดยตรง
</p>
</details>

<details>
<summary>การประเมินรอบเอว</summary>
<p>รอบเอวเป็นตัวชี้วัดหนึ่งที่ใช้ประเมินการสะสมไขมันบริเวณช่องท้อง ซึ่งสัมพันธ์กับความเสี่ยงต่อโรคไม่ติดต่อเรื้อรัง</p>
<p>ชาย: ตั้งแต่ 90 เซนติเมตรขึ้นไป</p>
<p>หญิง: ตั้งแต่ 80 เซนติเมตรขึ้นไป</p>
</details>

<details>
<summary>WHtR คืออะไร?</summary>
<p>อัตราส่วนรอบเอวต่อส่วนสูง (Waist-to-Height Ratio: WHtR) เป็นค่าที่ใช้ประเมินการสะสมไขมันบริเวณช่องท้อง โดยเปรียบเทียบรอบเอวกับส่วนสูง</p>
<p><b>สูตรการคำนวณ:</b> WHtR = รอบเอว (ซม.) ÷ ส่วนสูง (ซม.)</p>
<p>ค่าตั้งแต่ 0.50 ขึ้นไป เป็นจุดคัดกรองที่ควรให้ความสำคัญกับความเสี่ยงจากการสะสมไขมันบริเวณช่องท้อง</p>
</details>

<details>
<summary>วิธีวัดรอบเอวที่ถูกต้อง</summary>
<ol>
<li>ยืนตรงและผ่อนคลายหน้าท้อง</li>
<li>คลำหาขอบล่างของกระดูกซี่โครงซี่สุดท้าย</li>
<li>คลำหาขอบบนของกระดูกเชิงกราน</li>
<li>วางสายวัดบริเวณกึ่งกลางระหว่างจุดทั้งสอง</li>
<li>จัดสายวัดให้ขนานกับพื้น โดยไม่รัดแน่นจนเกินไป</li>
<li>อ่านค่าเมื่อหายใจออกตามปกติ</li>
</ol>
</details>

<details>
<summary>คำแนะนำด้านโภชนาการและการออกกำลังกาย</summary>
<ul>
<li>รับประทานอาหารให้ครบ 5 หมู่และหลากหลาย</li>
<li>เพิ่มการรับประทานผัก ผลไม้ และธัญพืชไม่ขัดสี</li>
<li>เลือกรับประทานอาหารที่มีโปรตีนอย่างเหมาะสม</li>
<li>ลดการบริโภคอาหารที่มีน้ำตาล ไขมัน และโซเดียมสูง</li>
<li>ออกกำลังกายแบบแอโรบิกควบคู่กับการฝึกความแข็งแรงของกล้ามเนื้อ</li>
<li>พักผ่อนให้เพียงพอและติดตามภาวะสุขภาพอย่างสม่ำเสมอ</li>
</ul>
</details>

<details>
<summary>ข้อควรระวังในการแปลผล</summary>
<ul>
<li>เด็กและวัยรุ่นที่มีอายุต่ำกว่า 18 ปี ควรใช้เกณฑ์ BMI ตามอายุและเพศ</li>
<li>หญิงตั้งครรภ์ไม่ควรใช้เกณฑ์ BMI ทั่วไปเพื่อประเมินน้ำหนักระหว่างตั้งครรภ์</li>
<li>ผู้สูงอายุควรประเมินมวลกล้ามเนื้อและภาวะโภชนาการร่วมด้วย</li>
<li>นักกีฬาหรือผู้ที่มีมวลกล้ามเนื้อสูง อาจมีค่า BMI สูงโดยไม่ได้เกิดจากไขมันส่วนเกิน</li>
<li>ควรปรึกษาบุคลากรทางการแพทย์หากพบค่าที่เข้าเกณฑ์เสี่ยงหรือมีข้อกังวลด้านสุขภาพ</li>
</ul>
</details>

<details>
<summary>เอกสารอ้างอิง</summary>
<p>
1. WHO Expert Consultation. (2004). Appropriate body-mass index for Asian populations and its implications for policy and intervention strategies. <i>The Lancet, 363</i>, 157–163.
<a href="https://doi.org/10.1016/S0140-6736(03)15268-3" target="_blank" rel="noopener">https://doi.org/10.1016/S0140-6736(03)15268-3</a>
</p>
<p>
2. World Health Organization. (2008). <i>Waist circumference and waist-hip ratio: Report of a WHO expert consultation.</i>
</p>
<p>
3. Ashwell, M., Gunn, P., &amp; Gibson, S. (2012). Waist-to-height ratio is a better screening tool than waist circumference and BMI for adult cardiometabolic risk factors. <i>Obesity Reviews, 13</i>(3), 275–286.
</p>
</details>

</main>

<footer>
<b>HEALTH CHECK</b><br>
ระบบประเมินภาวะโภชนาการและสุขภาพเบื้องต้น<br>
ข้อมูลใช้เพื่อการคัดกรองเบื้องต้น ไม่สามารถใช้แทนการวินิจฉัยโดยแพทย์
</footer>

</div>

<script>
let lastResult = '';

function showTab(id){
 document.getElementById('check').hidden = id !== 'check';
 document.getElementById('learn').hidden = id !== 'learn';
 document.getElementById('navCheck').classList.toggle('active',id === 'check');
 document.getElementById('navLearn').classList.toggle('active',id === 'learn');
 window.scrollTo({top:0,behavior:'smooth'});
}

function calculate(){

 const age = Number(document.getElementById('age').value);
 const w = Number(document.getElementById('weight').value);
 const h = Number(document.getElementById('height').value);
 const waist = Number(document.getElementById('waist').value);
 const sex = document.getElementById('sex').value;

 if(!age || !w || !h || !waist ||
 age < 18 || age > 120 ||
 w <= 0 || w > 500 ||
 h < 50 || h > 250 ||
 waist < 20 || waist > 250){

  alert('กรุณากรอกข้อมูลให้ครบถ้วนและถูกต้อง โดยอายุต้องอยู่ระหว่าง 18–120 ปี');
  return;
 }

 const bmi = w / Math.pow(h/100,2);
 const ratio = waist / h;

 let category, advice, adviceClass;

 if(bmi < 18.5){
  category = 'น้ำหนักน้อย';
  advice = 'ควรประเมินภาวะโภชนาการและรับประทานอาหารให้เพียงพอต่อความต้องการของร่างกาย';
  adviceClass = 'warn';
 }else if(bmi < 23){
  category = 'น้ำหนักปกติ';
  advice = 'ควรรักษาสมดุลด้านโภชนาการและมีกิจกรรมทางกายอย่างสม่ำเสมอ';
  adviceClass = 'good';
 }else if(bmi < 25){
  category = 'น้ำหนักเกิน';
  advice = 'ควรใส่ใจปริมาณอาหารและเพิ่มกิจกรรมทางกายอย่างเหมาะสม';
  adviceClass = 'warn';
 }else if(bmi < 30){
  category = 'โรคอ้วนระดับ 1';
  advice = 'ควรปรับพฤติกรรมด้านโภชนาการและการออกกำลังกาย พร้อมติดตามปัจจัยเสี่ยงด้านสุขภาพ';
  adviceClass = 'warn';
 }else{
  category = 'โรคอ้วนระดับ 2';
  advice = 'ควรปรึกษาบุคลากรทางการแพทย์เพื่อประเมินสุขภาพและวางแผนการดูแลอย่างเหมาะสม';
  adviceClass = 'bad';
 }

 const limit = sex === 'male' ? 90 : 80;
 const waistStatus = waist >= limit
  ? 'เข้าเกณฑ์จุดตัดคัดกรองภาวะอ้วนลงพุง'
  : 'ไม่ถึงจุดตัดคัดกรองภาวะอ้วนลงพุง';

 const ratioStatus = ratio >= 0.5
  ? 'ตั้งแต่ 0.50 ขึ้นไป'
  : 'ต่ำกว่า 0.50';

 document.getElementById('bmiResult').innerHTML =
  'ดัชนีมวลกาย (BMI)<br><strong>' +
  bmi.toFixed(1) +
  '</strong> kg/m²<br><span class="status ' +
  (bmi >= 25 ? 'bad' : bmi >= 23 || bmi < 18.5 ? 'warn' : 'good') +
  '">' + category + '</span>';

 document.getElementById('waistResult').innerHTML =
  'รอบเอว (Waist Circumference)<br><strong>' +
  waist.toFixed(1) +
  '</strong> เซนติเมตร<br><span class="status ' +
  (waist >= limit ? 'bad' : 'good') +
  '">' + waistStatus +
  '</span><br>จุดตัดคัดกรอง: ' + limit + ' ซม.';

 document.getElementById('ratioResult').innerHTML =
  'อัตราส่วนรอบเอวต่อส่วนสูง (WHtR)<br><strong>' +
  ratio.toFixed(2) +
  '</strong><br><span class="status ' +
  (ratio >= 0.5 ? 'warn' : 'good') +
  '">' + ratioStatus + '</span>';

 document.getElementById('advice').innerHTML =
  '<span class="status ' + adviceClass + '">' +
  advice + '</span>';

 lastResult =
  'ผลการประเมินสุขภาพเบื้องต้น\n' +
  'อายุ: ' + age + ' ปี\n' +
  'เพศ: ' + (sex === 'male' ? 'ชาย' : 'หญิง') + '\n' +
  'BMI: ' + bmi.toFixed(1) + ' kg/m² (' + category + ')\n' +
  'รอบเอว: ' + waist.toFixed(1) + ' ซม. (' + waistStatus + ')\n' +
  'WHtR: ' + ratio.toFixed(2) + ' (' + ratioStatus + ')\n' +
  'คำแนะนำ: ' + advice;

 document.getElementById('results').hidden = false;
 document.getElementById('results').scrollIntoView({behavior:'smooth'});
}

function resetForm(){
 ['age','weight','height','waist'].forEach(id=>{
  document.getElementById(id).value = '';
 });
 document.getElementById('results').hidden = true;
 lastResult = '';
 window.scrollTo({top:0,behavior:'smooth'});
}

async function copyResult(){
 if(!lastResult) return;

 try{
  await navigator.clipboard.writeText(lastResult);
  alert('คัดลอกผลการประเมินเรียบร้อยแล้ว');
 }catch(e){
  alert('ไม่สามารถคัดลอกข้อมูลได้ กรุณาใช้เมนูพิมพ์เพื่อบันทึกผลเป็น PDF');
 }
}
</script>

</body>
</html>

