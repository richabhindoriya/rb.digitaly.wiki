<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact Us | RB Digital</title>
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
        .contact-section {
            padding: 50px 20px;
            max-width: 1000px;
            margin: auto;
        }
        .contact-section h2 {
            text-align: center;
            margin-bottom: 20px;
        }
        .contact-content {
            display: flex;
            flex-wrap: wrap;
            gap: 30px;
            justify-content: center;
        }
        .contact-info, .contact-form {
            flex: 1 1 400px;
            background-color: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }
        .contact-info h3 {
            color: #38bdf8;
        }
        .contact-info p, .contact-info a {
            color: #333;
            line-height: 1.6;
            text-decoration: none;
        }
        .contact-form h3 {
            color: #38bdf8;
        }
        .contact-form form {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
        .contact-form input, .contact-form textarea {
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 8px;
            font-size: 16px;
        }
        .contact-form button {
            background-color: #38bdf8;
            color: black;
            border: none;
            padding: 10px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
        }
        .contact-form button:hover {
            background-color: #0ea5e9;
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
        <a href="index.html">Home</a>
        <a href="services.html">Services</a>
        <a href="about.html">About</a>
        <a href="contact.html">Contact</a>
    </nav>

    <section class="contact-section">
        <h2>Contact Us</h2>
        <div class="contact-content">

            <div class="contact-info">
                <h3>Get in Touch</h3>
                <p><strong>Address:</strong> Faridabad, Haryana, India</p>
                <p><strong>Email:</strong> <a href="mailto:contact@rbdigital.com">contact@rbdigital.com</a></p>
                <p><strong>Phone:</strong> +91 9876543210</p>
                <p>Have questions or want to start your project? Reach out to us — we’re happy to help!</p>
            </div>

            <div class="contact-form">
                <h3>Send Us a Message</h3>
                <form>
                    <input type="text" placeholder="Your Name" required>
                    <input type="email" placeholder="Your Email" required>
                    <input type="text" placeholder="Subject" required>
                    <textarea rows="5" placeholder="Your Message" required></textarea>
                    <button type="submit">Send Message</button>
                </form>
            </div>

        </div>
    </section>

    <footer>
        <p>&copy; 2025 RB Digital | All Rights Reserved</p>
    </footer>

</body>
</html>
