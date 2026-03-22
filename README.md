<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dream Destination🛬</title>

<style>
:root{--bg:#0b0f14;--card:rgba(255,255,255,0.08);--text:#e7eef7;--accent:#00c2a8}
body{margin:0;font-family:Segoe UI;background:var(--bg);color:var(--text)}
.dark{--bg:#fff;--card:#f2f2f2;--text:#000}

#loader{position:fixed;inset:0;background:#000;display:flex;justify-content:center;align-items:center;z-index:9999}
.loader{width:60px;height:60px;border:6px solid #333;border-top:6px solid var(--accent);border-radius:50%;animation:spin 1s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}

nav{display:flex;justify-content:space-between;padding:15px;background:#0008;position:sticky;top:0}
nav a{color:white;margin:0 10px;text-decoration:none}

/* UPDATED AESTHETIC HERO VIDEO */
.hero{position:relative;height:70vh}
.hero video{width:100%;height:100%;object-fit:cover}
.hero h1{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);font-size:3rem}

.search{text-align:center;margin:20px}
.search input{padding:14px;width:60%;border-radius:10px;border:none}

.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px;padding:20px}
.card{border-radius:15px;overflow:hidden;transition:.3s}
.card img{width:100%;height:200px;object-fit:cover}

.btn{padding:10px;border:none;background:var(--accent);color:black;margin:5px;border-radius:8px;cursor:pointer}

.map{text-align:center;margin:20px}

.form-container{display:flex;justify-content:center}
form{background:var(--card);padding:20px;border-radius:12px;width:90%;max-width:500px;display:flex;flex-direction:column;gap:12px}
input,textarea,select{padding:12px;border-radius:8px;border:none}

.links{text-align:center;margin-top:20px}
.links a{margin:0 10px;color:var(--accent)}
footer{text-align:center;padding:20px}

.success{position:fixed;bottom:20px;right:20px;background:var(--accent);color:black;padding:10px;border-radius:8px;display:none}

.modal{position:fixed;inset:0;background:#0009;display:none;justify-content:center;align-items:center}
.modal-box{background:white;color:black;padding:20px;border-radius:10px;width:300px;display:flex;flex-direction:column;gap:10px}
</style>
</head>

<body>

<div id="loader"><div class="loader"></div></div>

<nav>
<div>🌍Dream Destination✨</div>
<div>
<a href="#">Home</a>
<a href="#places">Destinations</a>
<a href="#register">Register</a>
</div>
<button onclick="toggleDark()">Dark</button>
</nav>

<div class="hero">
<video autoplay muted loop playsinline>
<source src="https://www.w3schools.com/howto/rain.mp4" type="video/mp4">
</video>
<h1>Explore The World</h1>
</div>

<div class="search">
<input id="search" placeholder="Search destinations..." onkeyup="search()">
</div>

<div id="places" class="grid"></div>

<div style="text-align:center;margin:20px">
<h2>Travel & Visiting Places</h2>
<video width="80%" autoplay muted loop controls>
<source src="https://www.w3schools.com/html/mov_bbb.mp4" type="video/mp4">
</video>
<br><br>
<video width="80%" autoplay muted loop controls>
<source src="https://cdn.coverr.co/videos/coverr-aerial-view-of-a-beach-1574/1080p.mp4">
</video>
</div>

<div class="map">
<h2>Explore Map</h2>
<iframe src="https://maps.google.com/maps?q=world&t=&z=2&output=embed" width="80%" height="300"></iframe>
</div>

<div class="modal" id="modal">
<div class="modal-box">
<h3>Booking Details</h3>
<input placeholder="Card Number">
<input placeholder="Expiry Date">
<input placeholder="CVV">
<button class="btn" onclick="confirmPayment()">OK</button>
</div>
</div>

<div class="form-container">
<form id="register" onsubmit="saveUser(event)">
<h2>Register</h2>
<input placeholder="Full Name" required>
<input placeholder="Email" required>
<input placeholder="Phone" required>
<select required>
<option>Select Destination</option>
<option>Paris</option>
<option>Maldives</option>
<option>Bali</option>
<option>Dubai</option>
<option>Tokyo</option>
<option>London</option>
<option>New York</option>
<option>Singapore</option>
<option>Switzerland</option>
<option>Thailand</option>
</select>
<input type="date">
<textarea placeholder="Special Requests"></textarea>
<button class="btn">Submit</button>
</form>
</div>

<div class="form-container">
<form onsubmit="saveReview(event)">
<h2>Review</h2>
<textarea placeholder="Your experience"></textarea>
<button class="btn">Submit</button>
</form>
</div>

<div class="links">
<a href="https://youtube.com" target="_blank">YouTube</a>
<a href="https://instagram.com" target="_blank">Instagram</a>
<a href="https://wa.me/" target="_blank">WhatsApp</a>
</div>

<footer>
✨ Thank you for choosing Dream Destination! Keep exploring 🌍💙
</footer>

<div class="success" id="success"></div>

<script>

const places=[
{name:"Paris",img:"https://images.unsplash.com/photo-1502602898657-3e91760cbb34"},
{name:"Maldives",img:"https://images.unsplash.com/photo-1507525428034-b723cf961d3e"},
{name:"Bali",img:"https://images.unsplash.com/photo-1506744038136-46273834b3fb"},
{name:"Dubai",img:"https://images.unsplash.com/photo-1512453979798-5ea266f8880c"},
{name:"Tokyo",img:"https://images.unsplash.com/photo-1503899036084-c55cdd92da26"} // FIXED
];

function load(list = places){
  let grid = document.getElementById('places');
  grid.innerHTML = "";

  list.forEach(function(p){
    let card = document.createElement('div');
    card.className = 'card';

    card.innerHTML =
      "<img src='" + p.img + "'>" +
      "<h3 style='padding:10px'>" + p.name + "</h3>" +
      "<div style='padding:10px'>" +
      "<button class='btn' onclick='openBooking()'>Book</button>" +
      "<span onclick='like(this)' style='cursor:pointer;font-size:20px;margin-left:10px'>❤️</span>" +
      "</div>";

    grid.appendChild(card);
  });
}

function like(el){
  if(el.innerText === "❤️"){
    el.innerText = "💖";
  } else {
    el.innerText = "❤️";
  }
}

function search(){
  let val = document.getElementById('search').value.toLowerCase().trim();

  if(val === ""){
    load();
    return;
  }

  let filtered = places.filter(function(p){
    return p.name.toLowerCase().includes(val);
  });

  if(filtered.length === 0){
    let grid = document.getElementById('places');
    grid.innerHTML = "<h2 style='text-align:center;width:100%'>No destinations found</h2>";
    return;
  }

  load(filtered);
}

function openBooking(){document.getElementById('modal').style.display='flex';}
function confirmPayment(){document.getElementById('modal').style.display='none';showSuccess('Payment Successful!');}

function toggleDark(){document.body.classList.toggle('dark');}

function showSuccess(msg){
let s=document.getElementById('success');
s.innerText=msg;
s.style.display='block';
setTimeout(()=>s.style.display='none',2000);
}

function saveUser(e){e.preventDefault();showSuccess('Registered Successfully')}
function saveReview(e){e.preventDefault();showSuccess('Review Submitted')}

window.onload=function(){document.getElementById('loader').style.display='none';load();}

</script>

</body>
</html>
