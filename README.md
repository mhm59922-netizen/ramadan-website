# ramadan-website
عداد لعد تنازلي رمضان ودعاء
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🌙 رمضان مبارك</title>

<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;900&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}

body{
    font-family:'Cairo',sans-serif;
    background:linear-gradient(180deg,#12051f,#05010a);
    color:#fff;
}

/* ===== HEADER ===== */
header{
    height:70px;
    background:linear-gradient(90deg,#4b2c82,#7b3fe4);
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:28px;
    font-weight:900;
    box-shadow:0 6px 25px rgba(0,0,0,.6);
}

header span{
    color:#ffd966;
    text-shadow:0 0 20px gold;
}

/* ===== DECOR ===== */
.hilal,.fanoos{
    position:fixed;
    top:90px;
    font-size:55px;
    filter:drop-shadow(0 0 20px gold);
    pointer-events:none;
}
.hilal{right:15px}
.fanoos{left:15px}

/* ===== HERO ===== */
.hero{
    min-height:calc(100vh - 70px);
    display:flex;
    flex-direction:column;
    align-items:center;
    justify-content:center;
    gap:25px;
    text-align:center;
}

.hero h1{
    font-size:42px;
    color:#ffd966;
    text-shadow:0 0 25px gold;
}

.hero p{
    font-size:20px;
    opacity:.9;
}

/* ===== COUNTDOWN ===== */
.countdown{
    display:flex;
    gap:15px;
    margin-top:20px;
    flex-wrap:wrap;
    justify-content:center;
}

.time-box{
    background:rgba(255,255,255,.08);
    border:1px solid rgba(255,215,0,.4);
    border-radius:18px;
    padding:18px 20px;
    min-width:90px;
    box-shadow:0 8px 30px rgba(0,0,0,.5);
}

.time-box h2{
    font-size:30px;
    color:#00ffd5;
}

.time-box span{
    font-size:14px;
    opacity:.8;
}

/* ===== SECTION ===== */
.section{
    padding:80px 15px;
}

.section h2{
    text-align:center;
    font-size:32px;
    margin-bottom:50px;
    color:#ffd966;
    text-shadow:0 0 20px gold;
}

/* ===== DUAS ===== */
.duas{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
    gap:25px;
    max-width:1100px;
    margin:auto;
}

.dua-card{
    background:rgba(255,255,255,.08);
    border:1px solid rgba(255,215,0,.3);
    border-radius:20px;
    padding:25px;
    box-shadow:0 10px 30px rgba(0,0,0,.5);
    backdrop-filter:blur(8px);
    transition:.4s;
}

.dua-card:hover{
    transform:translateY(-8px);
    box-shadow:0 0 35px rgba(255,215,0,.4);
}

.dua-card p{
    font-size:18px;
    line-height:1.9;
    text-align:center;
}

/* ===== FOOTER ===== */
footer{
    padding:25px;
    text-align:center;
    font-size:14px;
    opacity:.75;
}
</style>
</head>

<body>

<header>
    <span>🌙 رمضان مبارك</span>
</header>

<div class="hilal">🌙</div>
<div class="fanoos">🏮</div>

<section class="hero">
    <h1>رمضان كريم</h1>
    <p>اللهم بلغنا رمضان وبارك لنا فيه</p>

    <div class="countdown">
        <div class="time-box">
            <h2 id="days">0</h2>
            <span>يوم</span>
        </div>
        <div class="time-box">
            <h2 id="hours">0</h2>
            <span>ساعة</span>
        </div>
        <div class="time-box">
            <h2 id="minutes">0</h2>
            <span>دقيقة</span>
        </div>
        <div class="time-box">
            <h2 id="seconds">0</h2>
            <span>ثانية</span>
        </div>
    </div>
</section>

<section class="section">
    <h2>🤲 أدعية رمضانية</h2>

    <div class="duas">
        <div class="dua-card"><p>اللهم تقبل صيامنا وقيامنا.</p></div>
        <div class="dua-card"><p>اللهم بلغنا ليلة القدر.</p></div>
        <div class="dua-card"><p>اللهم اجعل القرآن ربيع قلوبنا.</p></div>
        <div class="dua-card"><p>اللهم اغفر لنا ذنوبنا.</p></div>
        <div class="dua-card"><p>اللهم فرّج هم المهمومين.</p></div>
        <div class="dua-card"><p>اللهم اعتق رقابنا من النار.</p></div>
    </div>
</section>

<footer>
    ✨ تصميم محمد أشرف – رمضان مبارك ✨
</footer>

<script>
// ===== COUNTDOWN SCRIPT =====
const ramadanDate = new Date("March 11, 2026 00:00:00").getTime();

setInterval(()=>{
    const now = new Date().getTime();
    const diff = ramadanDate - now;

    const days = Math.floor(diff / (1000*60*60*24));
    const hours = Math.floor((diff % (1000*60*60*24)) / (1000*60*60));
    const minutes = Math.floor((diff % (1000*60*60)) / (1000*60));
    const seconds = Math.floor((diff % (1000*60)) / 1000);

    document.getElementById("days").innerText = days;
    document.getElementById("hours").innerText = hours;
    document.getElementById("minutes").innerText = minutes;
    document.getElementById("seconds").innerText = seconds;
},1000);
</script>

</body>
</html>
