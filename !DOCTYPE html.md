<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8" />  
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>  
<title>Lotus Brew | Mobile Coffee</title>  
  
<style>  
:root {  
  --sage: #9CAF9B;  
  --blush: #F2C6CC;  
  --cream: #FAF7F3;  
  --dark: #3A3A3A;  
}  
  
body {  
  margin: 0;  
  font-family: 'Segoe UI', sans-serif;  
  background: var(--cream);  
  color: var(--dark);  
  line-height: 1.6;  
}  
  
header {  
  background: linear-gradient(135deg, var(--sage), var(--blush));  
  padding: 80px 20px;  
  text-align: center;  
  color: white;  
}  
  
header h1 {  
  font-size: 3rem;  
  margin-bottom: 10px;  
}  
  
header p {  
  font-size: 1.2rem;  
}  
  
.cta {  
  background: white;  
  color: var(--dark);  
  padding: 14px 32px;  
  border-radius: 30px;  
  text-decoration: none;  
  font-weight: 600;  
  display: inline-block;  
  margin-top: 25px;  
}  
  
section {  
  max-width: 900px;  
  margin: auto;  
  padding: 70px 20px;  
}  
  
h2 {  
  font-size: 2rem;  
  margin-bottom: 20px;  
}  
  
.cards {  
  display: grid;  
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));  
  gap: 20px;  
}  
  
.card {  
  background: white;  
  padding: 25px;  
  border-radius: 16px;  
  box-shadow: 0 10px 25px rgba(0,0,0,0.05);  
}  
  
#booking {  
  background: var(--sage);  
  color: white;  
  border-radius: 20px;  
}  
  
#booking input,  
#booking textarea {  
  width: 100%;  
  padding: 14px;  
  border-radius: 10px;  
  border: none;  
  margin-bottom: 15px;  
  font-size: 1rem;  
}  
  
#booking button {  
  background: var(--blush);  
  color: var(--dark);  
  padding: 14px 28px;  
  border-radius: 30px;  
  border: none;  
  font-weight: bold;  
  cursor: pointer;  
}  
  
footer {  
  background: #ece6df;  
  text-align: center;  
  padding: 25px;  
  font-size: 0.9rem;  
}  
</style>  
</head>  
  
<body>  
  
<header>  
  <h1>Lotus Brew</h1>  
  <p>Boho mobile coffee • Drive-thru • Events</p>  
  <a href="#booking" class="cta">Book Us for an Event</a>  
</header>  
  
<section>  
  <h2>Our Vibe</h2>  
  <p>  
    Lotus Brew is a cozy, boho-inspired mobile coffee experience.  
    We serve handcrafted espresso, iced coffee, and crowd-favorite  
    energy drinks at festivals, pop-ups, and private events.  
  </p>  
</section>  
  
<section>  
  <h2>What We Serve</h2>  
  <div class="cards">  
    <div class="card">Espresso & Lattes</div>  
    <div class="card">Iced Coffee & Cold Brew</div>  
    <div class="card">Lotus Energy Drinks</div>  
    <div class="card">Seasonal Specials</div>  
  </div>  
</section>  
  
<section id="booking">  
  <h2>Book Lotus Brew</h2>  
  <p>Weddings • Festivals • Corporate Events • Private Parties</p>  
  
  <!-- Formspree compatible form -->  
  <form action="https://formspree.io/f/YOURFORMID" method="POST">  
    <input type="text" name="name" placeholder="Your Name" required>  
    <input type="email" name="email" placeholder="Your Email" required>  
    <input type="text" name="event" placeholder="Event Type & Date">  
    <textarea name="message" rows="4" placeholder="Tell us about your event"></textarea>  
    <button type="submit">Send Booking Request</button>  
  </form>  
</section>  
  
<footer>  
  © 2025 Lotus Brew • Follow us on Instagram  
</footer>  
  
</body>  
</html>  
