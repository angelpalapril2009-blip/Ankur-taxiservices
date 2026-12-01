# Ankur-taxiservices
Official taxi service website
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Ankur Taxi Services – Reliable Taxi Across India</title>
<meta name="description" content="Ankur Taxi Services offers local rides, outstation trips, airport transfers and intercity travel across India.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:wght@500;600&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#fff;--alt:#f3f6f0;--sage:#9caf88;--dark:#1f3a2d;--ink:#1c2a22;--mute:#5d6b62;--line:#dfe6da;--card:#fff;--on-dark:#fff;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#13241b;--alt:#18301f;--sage:#9caf88;--dark:#9caf88;--ink:#eef3ea;--mute:#a9b8ac;--line:#2a4535;--card:#1a3023;--on-dark:#13241b}}
:root[data-theme="dark"]{--bg:#13241b;--alt:#18301f;--dark:#9caf88;--ink:#eef3ea;--mute:#a9b8ac;--line:#2a4535;--card:#1a3023;--on-dark:#13241b}
html{scroll-behavior:smooth;scroll-padding-top:calc(72px + env(safe-area-inset-top,0px))}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Plus Jakarta Sans",system-ui,sans-serif;line-height:1.6}
h1,h2,h3{font-family:Fraunces,Georgia,serif;font-weight:600;line-height:1.15;margin:0}
a{color:inherit;text-decoration:none}
.wrap{max-width:1100px;margin:auto;padding:0 20px}
section{padding:72px 0}
.alt{background:var(--alt)}
.eyebrow{color:var(--mute);font-size:.8rem;letter-spacing:.14em;text-transform:uppercase;font-weight:600}
h2{font-size:clamp(1.8rem,4vw,2.5rem);margin:8px 0 12px}
.lead{color:var(--mute);max-width:620px;margin:0 0 36px}
.btn{display:inline-flex;align-items:center;gap:8px;padding:13px 24px;border-radius:999px;border:0;font:600 .95rem inherit;font-family:inherit;cursor:pointer;background:var(--dark);color:var(--on-dark);transition:transform .2s,box-shadow .2s}
.btn:hover{transform:translateY(-2px);box-shadow:0 8px 20px rgba(31,58,45,.25)}
.btn.ghost{background:transparent;color:var(--ink);border:1.5px solid var(--sage)}
.btn.wa{background:#25a244;color:#fff}
header{position:fixed;top:0;left:0;right:0;z-index:20;padding-top:env(safe-area-inset-top,0px);background:color-mix(in srgb,var(--bg) 88%,transparent);backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
nav{display:flex;align-items:center;justify-content:space-between;height:64px}
.logo{font-family:Fraunces,serif;font-weight:600;font-size:1.2rem;display:flex;gap:8px;align-items:center}
.logo b{width:30px;height:30px;border-radius:9px;background:var(--dark);color:var(--on-dark);display:grid;place-items:center;font-size:.95rem}
.links{display:flex;gap:22px;align-items:center;font-size:.9rem;font-weight:500}
.links a:hover{color:var(--sage)}
.menu{display:none;background:none;border:0;font-size:1.6rem;color:var(--ink)}
@media(max-width:860px){.menu{display:block}.links{position:absolute;top:100%;left:0;right:0;background:var(--bg);flex-direction:column;padding:18px 20px 24px;gap:16px;border-bottom:1px solid var(--line);display:none}.links.open{display:flex}}
.hero{padding:130px 0 80px;background:linear-gradient(160deg,var(--alt),var(--bg) 60%)}
.hero .wrap{display:grid;grid-template-columns:1.1fr 1fr;gap:40px;align-items:center}
.hero h1{font-size:clamp(2.2rem,6vw,3.7rem);margin:12px 0 18px}
.hero p{color:var(--mute);font-size:1.05rem;max-width:480px}
.cta{display:flex;gap:12px;flex-wrap:wrap;margin-top:26px}
.art{background:var(--dark);border-radius:28px;padding:30px;color:var(--sage);aspect-ratio:4/3.2;display:grid;place-items:center;position:relative;overflow:hidden}
.art:after{content:"";position:absolute;inset:auto -20% -40% -20%;height:70%;background:radial-gradient(closest-side,rgba(156,175,136,.35),transparent)}
.art svg{width:100%;position:relative;z-index:1;animation:float 5s ease-in-out infinite}
@keyframes float{50%{transform:translateY(-8px)}}
@media(max-width:860px){.hero .wrap{grid-template-columns:1fr}}
.grid{display:grid;gap:20px}
.g2{grid-template-columns:repeat(auto-fit,minmax(280px,1fr))}
.g4{grid-template-columns:repeat(auto-fit,minmax(220px,1fr))}
.card{background:var(--card);border:1px solid var(--line);border-radius:20px;padding:26px;transition:transform .25s,box-shadow .25s}
.card:hover{transform:translateY(-4px);box-shadow:0 14px 30px rgba(31,58,45,.1)}
.ico{width:46px;height:46px;border-radius:14px;background:var(--sage);color:#1f3a2d;display:grid;place-items:center;font-size:1.3rem;margin-bottom:14px}
.card h3{font-size:1.25rem;margin-bottom:6px}
.card p{color:var(--mute);margin:0;font-size:.95rem}
.car{padding:0;overflow:hidden}
.car .pic{background:var(--dark);color:var(--sage);padding:26px 30px;position:relative}
.car .pic small{position:absolute;left:14px;bottom:8px;font-size:.7rem;opacity:.7}
.car .body{padding:24px 26px 28px}
.tags{display:flex;flex-wrap:wrap;gap:8px;margin:14px 0 20px}
.tags span{font-size:.8rem;background:var(--alt);border:1px solid var(--line);border-radius:999px;padding:4px 12px}
.avail{font-size:.82rem;font-weight:600;border-radius:12px;padding:8px 12px;margin:-6px 0 18px;display:inline-block}
.avail.ok{background:var(--alt);border:1px solid var(--sage);color:var(--ink)}
.avail.lim{background:rgba(214,158,46,.15);border:1px solid #d69e2e;color:var(--ink)}
.note{margin-top:8px;padding:10px 14px;border-radius:12px;background:rgba(214,158,46,.15);border:1px solid #d69e2e;font-size:.88rem;font-weight:500}
.note[hidden]{display:none}
.card .svc{margin-top:10px;font-size:.8rem;font-weight:600;color:var(--ink)}
.dest{display:flex;flex-wrap:wrap;gap:12px}
.dest span{background:var(--card);border:1px solid var(--line);border-radius:999px;padding:10px 20px;font-weight:500;transition:.2s}
.dest span:hover{background:var(--dark);color:var(--on-dark);border-color:var(--dark)}
form{display:grid;grid-template-columns:1fr 1fr;gap:16px}
form .full{grid-column:1/-1}
label{font-size:.82rem;font-weight:600;display:block;margin-bottom:6px}
input,select,textarea{width:100%;padding:13px 14px;border-radius:12px;border:1.5px solid var(--line);background:var(--bg);color:var(--ink);font:inherit}
input:focus,select:focus{outline:2px solid var(--sage);border-color:var(--sage)}
@media(max-width:600px){form{grid-template-columns:1fr}}
#msg{margin-top:14px;font-weight:500}
.empty{text-align:center;padding:40px 24px;border:1.5px dashed var(--sage);border-radius:20px;color:var(--mute)}
.empty h3{color:var(--ink);margin-bottom:8px}
footer{background:var(--dark);color:var(--on-dark);padding:32px 0;text-align:center;font-size:.88rem}
.fab{position:fixed;right:18px;bottom:calc(18px + env(safe-area-inset-bottom,0px));z-index:30;width:56px;height:56px;border-radius:50%;background:#25a244;color:#fff;display:grid;place-items:center;font-size:1.6rem;box-shadow:0 8px 24px rgba(0,0,0,.25)}
.rv{opacity:0;transform:translateY(24px);transition:opacity .7s,transform .7s}
.rv.in{opacity:1;transform:none}
@media(prefers-reduced-motion:reduce){.rv{opacity:1;transform:none}.art svg{animation:none}}
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
<symbol id="sedan" viewBox="0 0 240 100"><path fill="currentColor" d="M14 66c0-8 4-12 12-14l30-8 22-22c3-3 7-5 12-5h50c6 0 10 2 14 6l22 21 28 6c8 2 12 7 12 16v10c0 3-2 5-5 5h-8a22 22 0 0 0-44 0H88a22 22 0 0 0-44 0H19c-3 0-5-2-5-5z"/><path fill="#fff" fill-opacity=".85" d="m92 44 14-15c2-2 4-3 7-3h24v18zm60-18h8c3 0 5 1 7 3l14 15h-29z"/><circle cx="66" cy="82" r="14" fill="#13241b"/><circle cx="178" cy="82" r="14" fill="#13241b"/></symbol>
<symbol id="van" viewBox="0 0 240 100"><path fill="currentColor" d="M12 68c0-8 3-13 11-16l36-12 18-20c4-4 8-6 13-6h66c7 0 12 3 16 8l22 24 28 8c8 2 12 7 12 15v9c0 3-2 5-5 5h-9a22 22 0 0 0-44 0H90a22 22 0 0 0-44 0H17c-3 0-5-2-5-5z"/><path fill="#fff" fill-opacity=".85" d="m88 40 13-14c2-2 4-3 7-3h20v17zm52-17h18c3 0 5 1 7 3l14 14h-39z"/><circle cx="68" cy="82" r="14" fill="#13241b"/><circle cx="180" cy="82" r="14" fill="#13241b"/></symbol>
</svg>

<header><div class="wrap"><nav>
<a class="logo" href="#home"><img src="data:image/webp;base64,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" alt="Ankur Taxi Service logo" width="42" height="42" style="border-radius:50%;display:block">Ankur Taxi Services</a>
<button class="menu" id="menu" aria-label="Menu">☰</button>
<div class="links" id="links">
<a href="#about">About</a><a href="#fleet">Fleet</a><a href="#services">Services</a><a href="#destinations">Destinations</a><a href="#reviews">Reviews</a><a href="#contact">Contact</a>
<a class="btn" href="#book" style="padding:9px 20px">Book Now</a>
</div></nav></div></header>

<main>
<section class="hero" id="home"><div class="wrap">
<div>
<span class="eyebrow">Taxi service · All India</span>
<h1>Comfortable journeys, anywhere in India.</h1>
<p>Ankur Taxi Services provides dependable cab rides for local trips, outstation travel, airport transfers and intercity journeys.</p>
<div class="cta"><a class="btn" href="#book">Book Now</a><a class="btn wa" href="#" data-wa="Hello Ankur Taxi Services, I would like to book a taxi.">WhatsApp Us</a></div>
</div>
<div class="art"><svg viewBox="0 0 240 100"><use href="#sedan"/></svg></div>
</div></section>

<section id="about"><div class="wrap rv">
<span class="eyebrow">About us</span><h2>Ankur Taxi Services</h2>
<p class="lead">We are a taxi service operating across India, offering clean vehicles and straightforward booking. Whether it’s a quick city ride or a long family trip, tell us where you’re going and we’ll arrange the journey.</p>
<!-- Add your real story, years in business, licences etc. here -->
</div></section>

<section class="alt" id="fleet"><div class="wrap">
<div class="rv"><span class="eyebrow">Our fleet</span><h2>Choose your ride</h2><p class="lead">Two well-suited vehicles for every kind of trip.</p></div>
<div class="grid g2">
<div class="card car rv"><div class="pic"><svg viewBox="0 0 240 100"><use href="#sedan"/></svg><small>Replace with your Swift Dzire photo</small></div><div class="body"><h3>Swift Dzire</h3><p style="color:var(--mute);margin:6px 0 0">A compact sedan that’s ideal for city rides, airport transfers and small groups.</p><div class="tags"><span>Sedan</span><span>Air conditioned</span><span>Seats up to 4 passengers</span></div><div class="avail ok">● Available: All India · Local, outstation &amp; intercity</div><br><a class="btn" href="#book" data-car="Swift Dzire">Book Dzire</a></div></div>
<div class="card car rv"><div class="pic"><svg viewBox="0 0 240 100"><use href="#van"/></svg><small>Replace with your Toyota Innova photo</small></div><div class="body"><h3>Toyota Innova</h3><p style="color:var(--mute);margin:6px 0 0">A spacious MUV that’s ideal for families, groups and trips with luggage within Uttarakhand.</p><div class="tags"><span>MUV</span><span>Air conditioned</span><span>Extra space for luggage</span></div><div class="avail lim">● Available only for trips within Uttarakhand</div><br><a class="btn" href="#book" data-car="Toyota Innova">Book Innova</a></div></div>
</div></div></section>

<section id="services"><div class="wrap">
<div class="rv"><span class="eyebrow">Our services</span><h2>Every kind of journey</h2></div>
<div class="grid g4" style="margin-top:28px">
<div class="card rv"><div class="ico">🏙️</div><h3>Local rides</h3><p>Point-to-point and within-city travel.</p><p class="svc">Dzire: All India · Innova: Uttarakhand only</p></div>
<div class="card rv"><div class="ico">🛣️</div><h3>Outstation trips</h3><p>Weekend getaways and one-way or round trips.</p><p class="svc">Dzire: All India · Innova: Uttarakhand only</p></div>
<div class="card rv"><div class="ico">✈️</div><h3>Airport transfers</h3><p>Pickup and drop to and from the airport.</p><p class="svc">Dzire: All India · Innova: Uttarakhand only</p></div>
<div class="card rv"><div class="ico">🗺️</div><h3>Intercity travel</h3><p>Comfortable rides between cities.</p><p class="svc">Dzire: All India · Innova: Uttarakhand only</p></div>
</div></div></section>

<section class="alt" id="destinations"><div class="wrap rv">
<span class="eyebrow">Destinations</span><h2>Popular places we travel to</h2><p class="lead">We serve routes across India. Here are some favourites—ask us about any other destination. Swift Dzire is available for all of them; Toyota Innova only for trips within Uttarakhand.</p>
<div class="dest"><span>Delhi</span><span>Agra</span><span>Jaipur</span><span>Udaipur</span><span>Amritsar</span><span>Shimla</span><span>Manali</span><span>Rishikesh</span><span>Haridwar</span><span>Dehradun</span><span>Nainital</span><span>Mussoorie</span><span>Varanasi</span><span>Mumbai</span><span>Goa</span><span>Kerala</span></div>
</div></section>

<section id="book"><div class="wrap" style="max-width:760px">
<div class="rv"><span class="eyebrow">Booking</span><h2>Request a taxi</h2><p class="lead">Fill in your trip details and we’ll get back to you to confirm. Swift Dzire: all India. Toyota Innova: Uttarakhand only.</p></div>
<form id="bf" class="rv" novalidate>
<div><label for="name">Name</label><input id="name" name="name" required autocomplete="name"></div>
<div><label for="phone">Phone number</label><input id="phone" name="phone" type="tel" required autocomplete="tel"></div>
<div><label for="pickup">Pickup location</label><input id="pickup" name="pickup" required></div>
<div><label for="drop">Destination</label><input id="drop" name="destination" required></div>
<div><label for="date">Travel date</label><input id="date" name="date" type="date" required></div>
<div><label for="pax">Number of passengers</label><input id="pax" name="passengers" type="number" min="1" max="10" value="1" required></div>
<div class="full"><label for="car">Preferred vehicle</label><select id="car" name="vehicle"><option value="Swift Dzire">Swift Dzire (All India)</option><option value="Toyota Innova">Toyota Innova (Uttarakhand only)</option><option value="No preference">No preference</option></select><div id="vnote" class="note" hidden>Toyota Innova is available only for trips within Uttarakhand.</div></div>
<div class="full" style="display:flex;gap:12px;flex-wrap:wrap"><button class="btn" type="submit">Request Booking</button><button class="btn wa" type="button" id="bwa">Send on WhatsApp</button></div>
<div class="full" id="msg" role="status"></div>
</form></div></section>

<section class="alt" id="reviews"><div class="wrap">
<div class="rv"><span class="eyebrow">Customer reviews</span><h2>What our customers say</h2></div>
<div id="rvlist" class="grid g2"></div>
<div id="rvempty" class="empty rv"><h3>Reviews will appear here</h3><p>We only publish genuine feedback from real customers. Travelled with us? We’d love to hear from you.</p><a class="btn ghost" href="#" data-wa="Hello Ankur Taxi Services, I’d like to share feedback about my trip.">Share your feedback</a></div>
</div></section>

<section id="contact"><div class="wrap">
<div class="rv"><span class="eyebrow">Contact us</span><h2>Let’s plan your trip</h2></div>
<div class="grid g4" style="margin-top:24px">
<a class="card rv" href="#" data-wa="Hello Ankur Taxi Services, I have an enquiry."><div class="ico">💬</div><h3>WhatsApp</h3><p>Message us for the quickest reply.</p></a>
<a class="card rv" id="tel" href="#"><div class="ico">📞</div><h3>Phone</h3><p id="telt">Call us</p></a>
<a class="card rv" id="mail" href="#"><div class="ico">✉️</div><h3>Email</h3><p id="mailt">Write to us</p></a>
</div></div></section>
</main>

<footer><div class="wrap"><img src="data:image/webp;base64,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" alt="" width="56" height="56" style="border-radius:50%;display:block;margin:0 auto 10px">© <span id="yr"></span> Ankur Taxi Services · All India</div></footer>
<a class="fab" href="#" data-wa="Hello Ankur Taxi Services, I would like to book a taxi." aria-label="WhatsApp">💬</a>

<script>
/* ===== EDIT THESE ===== */
const CONFIG = {
  whatsapp: "917500755121",          // country code + number, no + or spaces
  phone: "+91 75007 55121",
  email: "ankursinghpal8888@gmail.com",
  endpoint: ""                        // e.g. your backend URL or Formspree link; leave empty to use WhatsApp only
};
const REVIEWS = []; // Add real reviews only: {name:"Customer name", text:"Their words", trip:"Delhi to Jaipur"}
/* ====================== */
const $=s=>document.querySelector(s), $$=s=>[...document.querySelectorAll(s)];
const wa=t=>"https://wa.me/"+CONFIG.whatsapp+"?text="+encodeURIComponent(t);
$$("[data-wa]").forEach(a=>{a.href=wa(a.dataset.wa);a.target="_blank";a.rel="noopener"});
$("#tel").href="tel:"+CONFIG.phone.replace(/\s/g,"");$("#telt").textContent=CONFIG.phone;
$("#mail").href="mailto:"+CONFIG.email;$("#mailt").textContent=CONFIG.email;
$("#yr").textContent=new Date().getFullYear();
$("#menu").onclick=()=>$("#links").classList.toggle("open");
$$("#links a").forEach(a=>a.onclick=()=>$("#links").classList.remove("open"));
$$("[data-car]").forEach(a=>a.onclick=()=>{$("#car").value=a.dataset.car;vnote()});
$("#date").min=new Date().toISOString().split("T")[0];
if(REVIEWS.length){$("#rvempty").remove();$("#rvlist").innerHTML=REVIEWS.map(r=>`<div class="card"><p>“${r.text}”</p><h3 style="font-size:1rem;margin-top:12px">${r.name}</h3><p>${r.trip||""}</p></div>`).join("")}
const io=new IntersectionObserver(e=>e.forEach(x=>{if(x.isIntersecting){x.target.classList.add("in");io.unobserve(x.target)}}),{threshold:.12});
$$(".rv").forEach(el=>io.observe(el));
const f=$("#bf"),msg=$("#msg");
const data=()=>Object.fromEntries(new FormData(f));
const text=d=>`New taxi booking request\nName: ${d.name}\nPhone: ${d.phone}\nPickup: ${d.pickup}\nDestination: ${d.destination}\nDate: ${d.date}\nPassengers: ${d.passengers}\nVehicle: ${d.vehicle}`;
const UK=["uttarakhand","uttaranchal","dehradun","haridwar","rishikesh","nainital","mussoorie","almora","ranikhet","haldwani","kathgodam","roorkee","kashipur","rudrapur","pithoragarh","kedarnath","badrinath","gangotri","yamunotri","joshimath","auli","chopta","tehri","pauri","lansdowne","corbett","bhimtal","kausani","chamoli","uttarkashi","munsiyari","bageshwar","champawat","lohaghat","devprayag","srinagar garhwal","dhanaulti","landour","mukteshwar","binsar","pantnagar","jolly grant","kotdwar","tanakpur","narendranagar","rudraprayag","hemkund","valley of flowers"];
const inUK=v=>{v=v.toLowerCase();return UK.some(k=>v.includes(k))};
function vnote(){$("#vnote").hidden=$("#car").value!=="Toyota Innova"}
$("#car").onchange=vnote;
const valid=()=>{
  if(!f.checkValidity()){f.reportValidity();return false}
  if($("#car").value==="Toyota Innova"&&!(inUK($("#pickup").value)&&inUK($("#drop").value))){
    msg.textContent="Sorry, Toyota Innova is available only for trips within Uttarakhand, and your pickup or destination doesn’t appear to be in Uttarakhand. Please choose Swift Dzire (available across India), or add “Uttarakhand” to the location if it is within the state.";
    $("#drop").focus();return false}
  msg.textContent="";return true};
$("#bwa").onclick=()=>{if(valid())window.open(wa(text(data())),"_blank")};
f.onsubmit=async e=>{
  e.preventDefault();if(!valid())return;const d=data();
  if(!CONFIG.endpoint){window.open(wa(text(d)),"_blank");msg.textContent="Opening WhatsApp to send your request…";return}
  try{
    const r=await fetch(CONFIG.endpoint,{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify(d)});
    if(!r.ok)throw 0;f.reset();msg.textContent="Thank you! We’ve received your request and will contact you shortly."
  }catch{msg.textContent="Couldn’t send right now. Please use WhatsApp or call us."}
};
</script>
</body>
</html>
