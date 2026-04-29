# index-finger.html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body{font-family:-apple-system;font-size:16px;background:#f0f3f9;padding:10px}
.card{background:#fff;padding:16px;margin:10px;border-radius:12px}
.title{font-size:20px;font-weight:bold;white-space:nowrap}
.heading{font-size:17px;font-weight:600}
.desc{font-size:15px;color:#555;line-height:1.9}
[contenteditable]{outline:2px dashed #1a6496}
button{position:fixed;bottom:20px;right:20px;padding:12px;border-radius:30px;background:#1a6496;color:#fff}
</style>
</head>
<body>

<div class="card">
<div class="title" contenteditable="true">ミジャール講座</div>
</div>

<div class="card">
<div class="heading" contenteditable="true">起業家・オーナー</div>
<div class="desc" contenteditable="true">
起業家・オーナーが複数の会社を持てるのは、暇があるから。<br>
暇とは余裕であり、次の成長の源泉。
</div>
</div>

<button onclick="toggle()">編集</button>

<script>
function toggle(){
document.querySelectorAll('[contenteditable]').forEach(e=>{
e.contentEditable = e.contentEditable==="true"?"false":"true";
});
}
</script>

</body>
</html>
