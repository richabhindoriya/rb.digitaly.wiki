<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RB Digital | Digital Marketing Agency</title>
    <link rel="stylesheet" href="style.css">
    <style>
        body {
            font-family: 'Segoe UI', sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f8f9fa;
        }
        header {
            background-color: #0f172a;
            color: white;
            padding: 20px;
            text-align: center;
        }
        nav {
            background-color: #1e293b;
            display: flex;
            justify-content: center;
            gap: 20px;
            padding: 10px;
        }
        nav a {
            color: white;
            text-decoration: none;
            font-weight: bold;
        }
        nav a:hover {
            color: #38bdf8;
        }
        .hero {
            background: url('https://images.unsplash.com/photo-1522199710521-72d69614c702') no-repeat center;
            background-size: cover;
            padding: 100px 20px;
            color: white;
            text-align: center;
        }
        .hero h1 {
            font-size: 50px;
        }
        .hero p {
            font-size: 20px;
        }
        .btn {
            background-color: #38bdf8;
            color: black;
            padding: 10px 20px;
            text-decoration: none;
            border-radius: 8px;
            font-weight: bold;
        }
        .btn:hover {
            background-color: #0ea5e9;
        }
        .section {
            padding: 50px 20px;
            text-align: center;
        }
        .services {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
        }
        .card {
            background: white;
            padding: 20px;
            border-radius: 10px;
            width: 300px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        footer {
            background-color: #0f172a;
            color: white;
            text-align: center;
            padding: 15px;
        }
    </style>
</head>
<body>

    <header>
        <h1>RB Digital</h1>
        <p>Your Growth, Our Mission | Digital Marketing Agency</p>
    </header>

    <nav>
        <a href="#">Home</a>
        <a href="#services">Services</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </nav>

    <section class="hero">
        <h1>Grow Your Business Online</h1>
        <p>We help you reach your ideal customers with digital marketing strategies.</p>
        <a href="#contact" class="btn">Get Started</a>
    </section>

    <section id="services" class="section">
        <h2>Our Services</h2>
        <div class="services">
            <div class="card">
                <h3>Social Media Marketing</h3>
                <p>Grow your brand visibility with Instagram, Facebook, and more.</p>
            </div>
            <div class="card">
                <h3>SEO Optimization</h3>
                <p>Rank higher on Google and increase organic traffic.</p>
            </div>
            <div class="card">
                <h3>Website Design</h3>
                <p>Professional, mobile-friendly websites for your business.</p>
            </div>
            <div class="card">
                <h3>Paid Ads</h3>
                <p>Run effective ads on Google, Meta, and YouTube.</p>
            </div>
        </div>
    </section>

    <section id="about" class="section">
        <h2>About RB Digital</h2>
        <p>RB Digital is a passionate digital marketing agency dedicated to helping small businesses grow. We offer a wide range of services like social media marketing, SEO, website development, and paid ads to boost your online presence.</p>
    </section>

    <section id="contact" class="section">
        <h2>Contact Us</h2>
        <p>Email: <a href="mailto:contact@rbdigital.com">contact@rbdigital.com</a></p>
        <p>Phone: +91 9876543210</p>
        <p>Address: Faridabad, Haryana, India</p>
    </section>

    <footer>
        <p>&copy; 2025 RB Digital | All Rights Reserved</p>
    </footer>

</body>
</html>

