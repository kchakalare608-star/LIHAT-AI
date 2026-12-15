<!DOCTYPE html>
<html lang="ckb" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>LIHAT AI</title>
<style>
body{font-family:Arial;background:#f2f6fc;margin:0;color:#172b4d;text-align:center}
header{background:#0755bd;color:white;padding:25px}
h1{font-size:32px}
main{padding:20px}
.card{background:white;padding:22px;margin:15px auto;border-radius:16px;max-width:450px;box-shadow:0 3px 12px #ddd}
input,select,textarea{box-sizing:border-box;width:100%;padding:14px;margin:8px 0;border:1px solid #bbb;border-radius:9px;font-size:16px}
button{background:#0755bd;color:white;border:0;border-radius:9px;padding:14px 25px;font-size:17px}
footer{padding:20px;color:#777}
</style>
</head>
<body>
<header>
<h1>LIHAT AI</h1>
<p>خزمەتگوزاری پاککردنەوە و چاککردن</p>
</header>
<main>
<div class="card">
<h2>بەخێربێیت بۆ لێهات</h2>
<p>خزمەتگوزارییەکانمان بە شێوەیەکی پیشەیی پێشکەش دەکەین.</p>
</div>
<div class="card">
<h2>داواکاری خزمەتگوزاری</h2>
<input id="name" placeholder="ناوی تەواو">
<input id="phone" placeholder="ژمارەی مۆبایل">
<select id="service">
<option>پاککردنەوەی خانوو</option>
<option>پاککردنەوەی ئۆفیس</option>
<option>چاککردن</option>
<option>دروستکردن</option>
</select>
<textarea id="details" placeholder="وردەکاری داواکارییەکەت"></textarea>
<p>نرخ دوای سەردان و پشکنین دیاری دەکرێت.</p>
<button onclick="send()">ناردنی داواکاری</button>
</div>
</main>
<footer>© LIHAT AI - هەموو مافەکان پارێزراون</footer>
<script>
function send(){
let n=document.getElementById('name').value;
let p=document.getElementById('phone').value;
let s=document.getElementById('service').value;
let d=document.getElementById('details').value;
if(!n||!p){alert('تکایە ناو و ژمارەکەت بنووسە');return}
let msg='داواکاری نوێی LIHAT AI%0Aناو: '+encodeURIComponent(n)+'%0Aژمارە: '+encodeURIComponent(p)+'%0Aخزمەتگوزاری: '+encodeURIComponent(s)+'%0Aوردەکاری: '+encodeURIComponent(d);
window.open('https://wa.me/?text='+msg,'_blank');
}
</script>
</body>
</html>
