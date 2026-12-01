# Ex.07 Restaurant Website
## Date:1-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Juniper & Hearth | A Neighbourhood Kitchen</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: Arial, Helvetica, sans-serif;
      background: #f4f0e8;
      color: #252a31;
      line-height: 1.6;
    }
    :root {
      --ink: #202630;
      --cream: #f4f0e8;
      --rust: #b85d3e;
      --muted: #77766f;
      --card: #fffdf8;
    }
    .container { width: min(1100px, 90%); margin: auto; }
    header { padding: 24px 0 12px; }
    .brand-row {
      display: flex; justify-content: space-between; align-items: center;
      gap: 20px; padding-bottom: 22px;
    }
    .logo {
      color: var(--ink); font-family: Georgia, serif; font-size: clamp(1.5rem, 3vw, 2rem);
      font-weight: bold; letter-spacing: 1px;
    }
    .logo span { color: var(--rust); }
    .tagline { color: #99948b; font-size: .72rem; letter-spacing: 2px; text-transform: uppercase; }
    nav {
      display: flex; gap: 12px; flex-wrap: wrap; align-items: center;
      padding: 12px 0 24px;
    }
    nav a {
      text-decoration: none; color: var(--ink); padding: 9px 17px;
      border-radius: 4px; font-size: .92rem; transition: .2s;
    }
    nav a:hover, nav a.active { background: var(--rust); color: white; }
    section { scroll-margin-top: 18px; }
    .hero {
      min-height: 440px; border-radius: 8px; overflow: hidden; position: relative;
      display: flex; align-items: center; padding: clamp(28px, 6vw, 62px);
      background:
        linear-gradient(90deg, rgba(20,27,36,.94) 0%, rgba(20,27,36,.78) 48%, rgba(20,27,36,.12) 100%),
        url("https://images.unsplash.com/photo-1414235077428-338989a2e8c0?auto=format&fit=crop&w=1600&q=85") center/cover;
      color: white; margin-bottom: 70px;
    }
    .hero-content { max-width: 530px; }
    .eyebrow { color: #d78b6b; font-size: .72rem; font-weight: bold; letter-spacing: 2.4px; text-transform: uppercase; }
    h1, h2, h3 { font-family: Georgia, 'Times New Roman', serif; }
    .hero h1 { font-size: clamp(2.5rem, 6vw, 4.5rem); line-height: 1.05; margin: 14px 0 18px; }
    .hero p { max-width: 440px; color: #e5e1da; margin-bottom: 24px; }
    .btn {
      display: inline-block; border: 0; background: var(--rust); color: white;
      text-decoration: none; padding: 12px 21px; border-radius: 4px; font-weight: bold;
      cursor: pointer; transition: .2s;
    }
    .btn:hover { background: #98472f; transform: translateY(-1px); }
    .section-banner {
      background: var(--ink); color: white; padding: 30px 34px; border-radius: 7px;
      margin-bottom: 28px;
    }
    .section-banner h2 { font-size: clamp(2rem, 4vw, 2.8rem); line-height: 1.15; margin: 5px 0; }
    .section-banner p { color: #c8c8c5; font-size: .95rem; }
    .menu-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; }
    .menu-card {
      background: var(--card); border-radius: 7px; overflow: hidden;
      box-shadow: 0 5px 18px rgba(30,30,30,.06);
    }
    .menu-card img { width: 100%; height: 185px; object-fit: cover; display: block; }
    .menu-info { padding: 17px 18px 20px; }
    .menu-info h3 { font-size: 1.25rem; margin-bottom: 5px; }
    .menu-info p { color: var(--muted); font-size: .88rem; min-height: 44px; }
    .price { color: var(--rust); font-weight: bold; margin-top: 10px; }
    #menu, #team, #contact { margin-bottom: 72px; }
    #team .section-banner { margin-top: 0; }
    .team-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }
    .team-card {
      background: #ebe6dc; border-radius: 7px; text-align: center; padding: 25px 15px;
    }
    .team-card img {
      width: 112px; height: 112px; object-fit: cover; border-radius: 50%;
      border: 5px solid #fffaf2; margin-bottom: 12px;
    }
    .team-card h3 { font-size: 1.2rem; }
    .team-card p { color: var(--muted); font-size: .88rem; }
    .contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 22px; }
    .contact-card { background: #ebe6dc; border-radius: 7px; padding: 25px; }
    .contact-card h3 { font-size: 1.4rem; margin-bottom: 12px; }
    .contact-card h4 { color: var(--rust); margin: 13px 0 3px; }
    .contact-card p { color: #5e5c57; }
    .contact-form { display: grid; gap: 12px; margin-top: 15px; }
    input, textarea {
      width: 100%; padding: 12px; border: 1px solid #d4cec3; border-radius: 4px;
      background: #fffdf8; font: inherit;
    }
    textarea { min-height: 105px; resize: vertical; }
    #form-message { color: #42734d; font-size: .9rem; }
    footer { background: var(--ink); color: #d9d7d1; text-align: center; padding: 25px 12px; }
    footer span { color: #d78b6b; }
    @media (max-width: 760px) {
      .brand-row { align-items: flex-start; flex-direction: column; gap: 5px; }
      .hero { min-height: 390px; background-position: 60% center; }
      .menu-grid, .team-grid { grid-template-columns: repeat(2, 1fr); }
      .contact-grid { grid-template-columns: 1fr; }
    }
    @media (max-width: 520px) {
      nav { gap: 4px; }
      nav a { padding: 8px 11px; font-size: .85rem; }
      .menu-grid, .team-grid { grid-template-columns: 1fr; }
      .menu-card img { height: 210px; }
      .section-banner { padding: 24px; }
    }
  </style>
</head>
<body>
  <header class="container">
    <div class="brand-row">
      <div class="logo">JUNIPER <span>&</span> HEARTH</div>
      <div class="tagline">A modern neighbourhood kitchen</div>
    </div>
    <nav aria-label="Main navigation">
      <a class="active" href="#home">Home</a>
      <a href="#menu">Our Menu</a>
      <a href="#team">Our Team</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main class="container">
    <section class="hero" id="home">
      <div class="hero-content">
        <div class="eyebrow">Good food. Good company.</div>
        <h1>Made with care.<br>Served with character.</h1>
        <p>A neighbourhood kitchen bringing together comforting favourites, fresh ingredients and a little creativity in every plate.</p>
        <a class="btn" href="#menu">Explore the menu</a>
      </div>
    </section>

    <section id="menu">
      <div class="section-banner">
        <div class="eyebrow">From our kitchen</div>
        <h2>The Menu</h2>
        <p>Comforting classics, fresh plates and little treats.</p>
      </div>
      <div class="menu-grid">
        <article class="menu-card">
          <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&w=800&q=80" alt="Fresh garden salad">
          <div class="menu-info"><h3>Garden Harvest Salad</h3><p>Mixed greens, seasonal vegetables and a bright citrus dressing.</p><div class="price">₹190</div></div>
        </article>
        <article class="menu-card">
          <img src="https://images.unsplash.com/photo-1579751626657-72bc17010498?auto=format&fit=crop&w=800&q=80" alt="Classic margherita pizza">
          <div class="menu-info"><h3>Classic Margherita</h3><p>Tomato, mozzarella and fresh basil on a crisp base.</p><div class="price">₹260</div></div>
        </article>
        <article class="menu-card">
          <img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?auto=format&fit=crop&w=800&q=80" alt="Pesto pasta">
          <div class="menu-info"><h3>Pesto Penne</h3><p>Penne pasta tossed with basil pesto and parmesan.</p><div class="price">₹240</div></div>
        </article>
        <article class="menu-card">
          <img src="https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=800&q=80" alt="Creamy soup">
          <div class="menu-info"><h3>Roasted Tomato Soup</h3><p>Slow-roasted tomatoes, herbs and a touch of cream.</p><div class="price">₹160</div></div>
        </article>
        <article class="menu-card">
          <img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c?auto=format&fit=crop&w=800&q=80" alt="Colourful lunch bowl">
          <div class="menu-info"><h3>Harvest Grain Bowl</h3><p>Warm grains, crunchy vegetables and house dressing.</p><div class="price">₹220</div></div>
        </article>
        <article class="menu-card">
          <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=800&q=80" alt="Gourmet burger">
          <div class="menu-info"><h3>Hearthside Burger</h3><p>Our signature patty with lettuce, cheese and house sauce.</p><div class="price">₹280</div></div>
        </article>
      </div>
    </section>

    <section id="team">
      <div class="section-banner">
        <div class="eyebrow">The people behind the plates</div>
        <h2>Meet Our Team</h2>
        <p>A dedicated team working together to make every visit a good one.</p>
      </div>
      <div class="team-grid">
        <article class="team-card">
          <img src="https://images.unsplash.com/photo-1551836022-d5d88e9218df?auto=format&fit=crop&w=300&q=80" alt="Restaurant manager">
          <h3>Ananya Rao</h3><p>Restaurant Manager</p>
        </article>
        <article class="team-card">
          <img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?auto=format&fit=crop&w=300&q=80" alt="Head chef">
          <h3>Arjun Menon</h3><p>Head Chef</p>
        </article>
        <article class="team-card">
          <img src="https://images.unsplash.com/photo-1580489944761-15a19d654956?auto=format&fit=crop&w=300&q=80" alt="Sous chef">
          <h3>Meera Shah</h3><p>Sous Chef</p>
        </article>
      </div>
    </section>

    <section id="contact">
      <div class="section-banner">
        <div class="eyebrow">Come say hello</div>
        <h2>Contact Us</h2>
        <p>Questions, feedback or planning a visit? We would love to hear from you.</p>
      </div>
      <div class="contact-grid">
        <div class="contact-card">
          <h3>Find us</h3>
          <h4>Address</h4><p>Juniper & Hearth Restaurant,<br>100, Main Road, Chennai,<br>Tamil Nadu, India.</p>
          <h4>Phone</h4><p>+91 98765 43210</p>
          <h4>Email</h4><p>hello@juniperandhearth.example</p>
        </div>
        <div class="contact-card">
          <h3>Opening hours</h3>
          <h4>Monday – Friday</h4><p>12:00 PM – 10:00 PM</p>
          <h4>Saturday</h4><p>12:00 PM – 11:00 PM</p>
          <h4>Sunday</h4><p>12:00 PM – 9:00 PM</p>
          <form class="contact-form" id="contact-form">
            <input type="text" placeholder="Your name" aria-label="Your name" required>
            <input type="email" placeholder="Your email" aria-label="Your email" required>
            <textarea placeholder="Write your message..." aria-label="Your message" required></textarea>
            <button class="btn" type="submit">Send message</button>
            <p id="form-message" aria-live="polite"></p>
          </form>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <p>© 2026 <span>Juniper & Hearth</span>. Made with care, served with character.</p>
  </footer>

  <script>
    const navLinks = document.querySelectorAll('nav a');
    navLinks.forEach(link => {
      link.addEventListener('click', () => {
        navLinks.forEach(item => item.classList.remove('active'));
        link.classList.add('active');
      });
    });

    document.getElementById('contact-form').addEventListener('submit', function(event) {
      event.preventDefault();
      document.getElementById('form-message').textContent =
        'Thank you! Your message has been recorded for this demo.';
      this.reset();
    });
  </script>
</body>
</html>
```


## OUTPUT:

![alt text](<Screenshot 2026-12-01 193125.png>)

![alt text](<Screenshot 2026-12-01 193137.png>)

![alt text](<Screenshot 2026-12-01 193150.png>)

![alt text](<Screenshot 2026-12-01 193205.png>)



## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
