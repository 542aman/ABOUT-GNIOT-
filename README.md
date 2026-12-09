# ABOUT-GNIOT-
A website about GNIOT College that provides information about the college, its location, courses, departments, facilities, campus details, contact information, and other important college-related updates. The website helps students and visitors easily explore and understand the college.
About GNIOT
A student-created informational website about GNIOT Group of Institutions, Greater Noida.
Contents
index.html — page structure and college information
style.css — layout, colors and responsive styling
script.js — small navigation interaction
Information included
College introduction
Undergraduate and postgraduate program overview
Laboratories, library and sports facilities
Campus-life section
College address and Google Maps link
Important note
This is a recreated static website based on the publicly visible information on the supplied Google Sites page. It is not the original Google Sites source code. Review all content, add your own project screenshots/photos and verify details before submitting.
How to view
Open https://sites.google.com/view/aboutgniot/home in a web browser.

(USING=CSS)

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="About GNIOT Group of Institutions, Greater Noida.">
  <title>About GNIOT | Greater Noida</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <a class="brand" href="#home">GNIOT</a>
    <nav aria-label="Main navigation">
      <a href="#about">About</a>
      <a href="#programs">Programs</a>
      <a href="#campus">Campus</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <p class="eyebrow">Greater Noida · Uttar Pradesh</p>
      <h1>Welcome to <span>GNIOT</span></h1>
      <p class="hero-copy">Where your engineering journey begins.</p>
      <a class="button" href="#about">Explore the college</a>
    </section>

    <section class="section" id="about">
      <p class="eyebrow">About the institution</p>
      <h2>Learn, innovate and lead</h2>
      <p>Welcome to GNIOT Group of Institutions, Greater Noida – where your engineering journey begins! We are dedicated to fostering innovation, technical expertise, and leadership. With our campus, experienced faculty, and industry-focused curriculum, we aim to prepare students to build a successful and impactful future.</p>
    </section>

    <section class="section tinted" id="programs">
      <p class="eyebrow">Academic opportunities</p>
      <h2>Explore our programs and facilities</h2>
      <div class="cards">
        <article class="card"><h3>Undergraduate programs</h3><p>Explore undergraduate study options, including B.Tech programs.</p></article>
        <article class="card"><h3>Postgraduate programs</h3><p>Learn about postgraduate study options, including M.Tech programs.</p></article>
        <article class="card"><h3>Learning facilities</h3><p>Discover laboratories, a modern library and sports facilities.</p></article>
      </div>
    </section>

    <section class="section" id="campus">
      <p class="eyebrow">Campus life</p>
      <h2>Discover the campus</h2>
      <p>A glimpse into campus life, laboratories and sports facilities. Add your own campus photos or an official video link here if you have permission to use them.</p>
      <div class="media-note">Campus photos or video can be added to this section.</div>
    </section>

    <section class="section tinted" id="contact">
      <p class="eyebrow">Find us</p>
      <h2>College address</h2>
      <p>Plot No. 7, Knowledge Park-II, Greater Noida, Uttar Pradesh – 201306, India.</p>
      <a class="text-link" href="https://www.google.com/maps/search/?api=1&query=GNIOT+Plot+No+7+Knowledge+Park+II+Greater+Noida" target="_blank" rel="noopener">View location on Google Maps</a>
    </section>
  </main>

  <footer><p>Student project website · About GNIOT</p></footer>
  <script src="script.js"></script>
</body>
</html>







(using =html)

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="About GNIOT Group of Institutions, Greater Noida.">
  <title>About GNIOT | Greater Noida</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <a class="brand" href="#home">GNIOT</a>
    <nav aria-label="Main navigation">
      <a href="#about">About</a>
      <a href="#programs">Programs</a>
      <a href="#campus">Campus</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <p class="eyebrow">Greater Noida · Uttar Pradesh</p>
      <h1>Welcome to <span>GNIOT</span></h1>
      <p class="hero-copy">Where your engineering journey begins.</p>
      <a class="button" href="#about">Explore the college</a>
    </section>

    <section class="section" id="about">
      <p class="eyebrow">About the institution</p>
      <h2>Learn, innovate and lead</h2>
      <p>Welcome to GNIOT Group of Institutions, Greater Noida – where your engineering journey begins! We are dedicated to fostering innovation, technical expertise, and leadership. With our campus, experienced faculty, and industry-focused curriculum, we aim to prepare students to build a successful and impactful future.</p>
    </section>

    <section class="section tinted" id="programs">
      <p class="eyebrow">Academic opportunities</p>
      <h2>Explore our programs and facilities</h2>
      <div class="cards">
        <article class="card"><h3>Undergraduate programs</h3><p>Explore undergraduate study options, including B.Tech programs.</p></article>
        <article class="card"><h3>Postgraduate programs</h3><p>Learn about postgraduate study options, including M.Tech programs.</p></article>
        <article class="card"><h3>Learning facilities</h3><p>Discover laboratories, a modern library and sports facilities.</p></article>
      </div>
    </section>

    <section class="section" id="campus">
      <p class="eyebrow">Campus life</p>
      <h2>Discover the campus</h2>
      <p>A glimpse into campus life, laboratories and sports facilities. Add your own campus photos or an official video link here if you have permission to use them.</p>
      <div class="media-note">Campus photos or video can be added to this section.</div>
    </section>

    <section class="section tinted" id="contact">
      <p class="eyebrow">Find us</p>
      <h2>College address</h2>
      <p>Plot No. 7, Knowledge Park-II, Greater Noida, Uttar Pradesh – 201306, India.</p>
      <a class="text-link" href="https://www.google.com/maps/search/?api=1&query=GNIOT+Plot+No+7+Knowledge+Park+II+Greater+Noida" target="_blank" rel="noopener">View location on Google Maps</a>
    </section>
  </main>

  <footer><p>Student project website · About GNIOT</p></footer>
  <script src="script.js"></script>
</body>
</html>
