<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ZORO Branding | Dipshan Shrestha</title>
    <style>
        :root {
            --primary-color: #00d4ff; /* A sharp blue accent */
            --bg-dark: #0f0f0f;
            --text-light: #f4f4f4;
            --card-bg: #1a1a1a;
        }

        body {
            margin: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-dark);
            color: var(--text-light);
            line-height: 1.6;
        }

        /* Hero Section */
        header {
            height: 60vh;
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), 
                        url('https://images.unsplash.com/photo-1614850523296-d8c1af93d400?auto=format&fit=crop&w=1200&q=80');
            background-size: cover;
            background-position: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            border-bottom: 4px solid var(--primary-color);
        }

        header h1 {
            font-size: 4rem;
            margin: 0;
            letter-spacing: 5px;
            text-transform: uppercase;
        }

        header p {
            font-size: 1.2rem;
            color: var(--primary-color);
        }

        /* Branding Gallery */
        .container {
            max-width: 1100px;
            margin: 50px auto;
            padding: 0 20px;
        }

        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-bottom: 50px;
        }

        .card {
            background: var(--card-bg);
            border-radius: 10px;
            overflow: hidden;
            transition: transform 0.3s ease;
        }

        .card:hover {
            transform: translateY(-10px);
        }

        .card img {
            width: 100%;
            height: 250px;
            object-fit: cover;
        }

        .card-content {
            padding: 20px;
        }

        /* Contact Section */
        .contact-section {
            background: var(--card-bg);
            padding: 40px;
            border-radius: 15px;
            text-align: center;
            border: 1px solid #333;
        }

        .contact-info {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 30px;
            margin-top: 20px;
        }

        .contact-item {
            text-decoration: none;
            color: var(--text-light);
            font-size: 1.1rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .contact-item span {
            color: var(--primary-color);
            font-weight: bold;
        }

        footer {
            text-align: center;
            padding: 40px;
            font-size: 0.9rem;
            color: #666;
        }
    </style>
</head>
<body>

    <header>
        <h1>ZORO</h1>
        <p>Premium Branding & Creative Identity</p>
    </header>

    <div class="container">
        <h2 style="text-align: center; margin-bottom: 30px;">Our Work</h2>
        <div class="gallery">
            <div class="card">
                <img src="https://images.unsplash.com/photo-1524758631624-e2822e304c36?auto=format&fit=crop&w=500&q=80" alt="Minimalist Branding">
                <div class="card-content">
                    <h3>Visual Identity</h3>
                    <p>Clean, bold, and memorable design for modern startups.</p>
                </div>
            </div>
            <div class="card">
                <img src="https://images.unsplash.com/photo-1626785774573-4b799315345d?auto=format&fit=crop&w=500&q=80" alt="Logo Design">
                <div class="card-content">
                    <h3>Logo Design</h3>
                    <p>Crafting symbols that tell a story at a single glance.</p>
                </div>
            </div>
            <div class="card">
                <img src="https://images.unsplash.com/photo-1542744094-24638eff58bb?auto=format&fit=crop&w=500&q=80" alt="Strategy">
                <div class="card-content">
                    <h3>Brand Strategy</h3>
                    <p>Positioning your business for the digital-first world.</p>
                </div>
            </div>
        </div>

        <section class="contact-section">
            <h2>Get In Touch</h2>
            <p>Ready to level up your brand? Let's talk.</p>
            <div class="contact-info">
                <a href="mailto:dipshanshrestha16@gmail.com" class="contact-item">
                    <span>Email:</span> dipshanshrestha16@gmail.com
                </a>
                <a href="tel:+1234567890" class="contact-item">
                    <span>Phone:</span> +123 456 7890
                </a>
            </div>
        </section>
    </div>

    <footer>
        &copy; 2026 ZORO Branding by Dipshan Shrestha. All Rights Reserved.
    </footer>

</body>
</html>
