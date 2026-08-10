<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hairan Travels & Umrah Services | Best Travel Agency in Kohat</title>
    <meta name="description" content="Hairan Travels & Umrah Services offers premier Umrah packages, flight bookings, and travel services in Kohat, Pakistan. Book your spiritual journey today.">
    <meta name="keywords" content="Travel Agency in Kohat, Umrah Services in Kohat, Umrah Travel Agency in Kohat, Umrah Packages from Kohat, Travel Agency Kohat, Hairan Travels Kohat, Hairan Travels & Umrah Services">
    
    <!-- Google Fonts & Font Awesome Icons -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        :root {
            --primary: #0A2540;
            --accent: #D4AF37; /* Elegance Gold */
            --accent-hover: #B89628;
            --light-bg: #F8F9FA;
            --text-dark: #2B2D42;
            --text-muted: #6C757D;
            --white: #FFFFFF;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
            scroll-behavior: smooth;
        }

        body {
            color: var(--text-dark);
            background-color: var(--white);
            line-height: 1.6;
        }

        /* Top Bar */
        .top-bar {
            background-color: var(--primary);
            color: var(--white);
            padding: 8px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 0.85rem;
        }

        .top-bar a {
            color: var(--accent);
            text-decoration: none;
            font-weight: 600;
        }

        /* Header & Navigation */
        header {
            background: var(--white);
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 5%;
        }

        .logo {
            font-size: 1.4rem;
            font-weight: 700;
            color: var(--primary);
            text-transform: uppercase;
        }

        .logo span {
            color: var(--accent);
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 20px;
        }

        nav a {
            text-decoration: none;
            color: var(--text-dark);
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--accent);
        }

        .btn-primary {
            background: var(--accent);
            color: var(--white);
            padding: 10px 20px;
            border-radius: 5px;
            text-decoration: none;
            font-weight: 600;
            transition: background 0.3s;
        }

        .btn-primary:hover {
            background: var(--accent-hover);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(10, 37, 64, 0.75), rgba(10, 37, 64, 0.75)), 
                        url('https://images.unsplash.com/photo-1591604466107-ec97de577aff?auto=format&fit=crop&w=1400&q=80') center/cover no-repeat;
            height: 80vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: var(--white);
            padding: 0 20px;
        }

        .hero-content h1 {
            font-size: 2.8rem;
            margin-bottom: 15px;
        }

        .hero-content p {
            font-size: 1.2rem;
            margin-bottom: 25px;
        }

        /* Sections */
        section {
            padding: 60px 5%;
        }

        .section-title {
            text-align: center;
            margin-bottom: 40px;
        }

        .section-title h2 {
            font-size: 2rem;
            color: var(--primary);
            margin-bottom: 10px;
        }

        .section-title div {
            width: 60px;
            height: 3px;
            background: var(--accent);
            margin: 0 auto;
        }

        /* Rating Banner */
        .rating-badge {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: #FFF9E6;
            border: 1px solid var(--accent);
            padding: 8px 16px;
            border-radius: 20px;
            margin-bottom: 20px;
        }

        .rating-badge i {
            color: #FFD700;
        }

        /* Service Cards Grid */
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
        }

        .card {
            background: var(--white);
            border: 1px solid #EAEAEA;
            border-radius: 8px;
            padding: 25px;
            text-align: center;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
        }

        .card i {
            font-size: 2.5rem;
            color: var(--accent);
            margin-bottom: 15px;
        }

        .card h3 {
            margin-bottom: 10px;
            color: var(--primary);
        }

        /* Package Grid */
        .package-card {
            background: var(--light-bg);
            border-radius: 8px;
            padding: 30px;
            text-align: center;
            border-top: 4px solid var(--accent);
        }

        .package-card .price {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary);
            margin: 15px 0;
        }

        /* Gallery Grid */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
        }

        .gallery-grid img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 6px;
        }

        /* Contact Details Layout */
        .contact-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .contact-info p {
            margin-bottom: 15px;
            display: flex;
            align-items: flex-start;
            gap: 12px;
        }

        .contact-info i {
            color: var(--accent);
            margin-top: 5px;
        }

        /* Footer */
        footer {
            background: var(--primary);
            color: var(--white);
            text-align: center;
            padding: 20px;
            font-size: 0.9rem;
        }

        /* Responsive Navbar adjustments */
        @media (max-width: 768px) {
            .nav-container {
                flex-direction: column;
                gap: 15px;
            }
            nav ul {
                flex-wrap: wrap;
                justify-content: center;
            }
            .hero-content h1 {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>

    <!-- Top Contact Bar -->
    <div class="top-bar">
        <div>
            <i class="fa-solid fa-location-dot"></i> Bin Qasim Mall, Kohat, Pakistan
        </div>
        <div>
            <i class="fa-solid fa-phone"></i> Call/WhatsApp: <a href="tel:+923323527555">+92 332 3527555</a>
        </div>
    </div>

    <!-- Main Navigation Header -->
    <header>
        <div class="nav-container">
            <div class="logo">Hairan <span>Travels</span></div>
            <nav>
                <ul>
                    <li><a href="#home">Home</a></li>
                    <li><a href="#about">About Us</a></li>
                    <li><a href="#umrah">Umrah Services</a></li>
                    <li><a href="#travel">Travel Services</a></li>
                    <li><a href="#packages">Packages</a></li>
                    <li><a href="#gallery">Gallery</a></li>
                    <li><a href="#contact">Contact Us</a></li>
                </ul>
            </nav>
            <a href="https://wa.me/923323527555" class="btn-primary"><i class="fa-brands fa-whatsapp"></i> Book Now</a>
        </div>
    </header>

    <!-- Page 1: Home / Hero -->
    <section id="home" class="hero">
        <div class="hero-content">
            <div class="rating-badge">
                <i class="fa-solid fa-star"></i>
                <span><strong>5.0 / 5</strong> Google Rated Travel Agency</span>
            </div>
            <h1>Hairan Travels & Umrah Services</h1>
            <p>Your trusted travel partner in Kohat for complete Umrah packages & worldwide travel booking.</p>
            <a href="#packages" class="btn-primary">View Umrah Packages</a>
        </div>
    </section>

    <!-- Page 2: About Us -->
    <section id="about">
        <div class="section-title">
            <h2>About Us</h2>
            <div></div>
        </div>
        <p style="text-align: center; max-width: 800px; margin: 0 auto; color: var(--text-muted);">
            Hairan Travels & Umrah Services is a premier travel agency based in Kohat, Pakistan. Located conveniently at Bin Qasim Mall, we specialize in offering seamless, transparent, and comfortable Umrah packages alongside worldwide ticketing services tailored to meet individual customer needs.
        </p>
    </section>

    <!-- Page 3: Umrah Services -->
    <section id="umrah" style="background: var(--light-bg);">
        <div class="section-title">
            <h2>Umrah Services</h2>
            <div></div>
        </div>
        <div class="grid">
            <div class="card">
                <i class="fa-solid fa-passport"></i>
                <h3>Umrah Visa Processing</h3>
                <p>Fast and hassle-free electronic Umrah visa application assistance.</p>
            </div>
            <div class="card">
                <i class="fa-solid fa-hotel"></i>
                <h3>Hotel Bookings</h3>
                <p>Close-to-Haram accommodations in Makkah and Madinah according to budget.</p>
            </div>
            <div class="card">
                <i class="fa-solid fa-bus"></i>
                <h3>Ground Transportation</h3>
                <p>Private and shared luxury transport options for intercity travel and Ziyarat.</p>
            </div>
        </div>
    </section>

    <!-- Page 4: Travel Services -->
    <section id="travel">
        <div class="section-title">
            <h2>Travel Services</h2>
            <div></div>
        </div>
        <div class="grid">
            <div class="card">
                <i class="fa-solid fa-plane-departure"></i>
                <h3>Airline Ticketing</h3>
                <p>Domestic and international flight bookings at competitive airfares.</p>
            </div>
            <div class="card">
                <i class="fa-solid fa-suitcase-rolling"></i>
                <h3>Holiday Packages</h3>
                <p>Customized leisure tourism trips and family holiday planning.</p>
            </div>
            <div class="card">
                <i class="fa-solid fa-headset"></i>
                <h3>24/7 Travel Assistance</h3>
                <p>Dedicated customer service support throughout your travel journey.</p>
            </div>
        </div>
    </section>

    <!-- Page 5: Packages -->
    <section id="packages" style="background: var(--light-bg);">
        <div class="section-title">
            <h2>Umrah Packages</h2>
            <div></div>
        </div>
        <div class="grid">
            <div class="package-card">
                <h3>Economy Umrah Package</h3>
                <p>Affordable arrangements for budget-conscious pilgrims.</p>
                <div class="price">Custom Pricing</div>
                <p>Includes Visa, Shared Transport, & Standard Hotel Stay</p>
            </div>
            <div class="package-card">
                <h3>Executive Umrah Package</h3>
                <p>Premium 4-Star & 5-Star accommodations near the Haram.</p>
                <div class="price">Custom Pricing</div>
                <p>Includes Visa, Private Transport, & Premium Hotel Stay</p>
            </div>
        </div>
    </section>

    <!-- Page 6: Gallery -->
    <section id="gallery">
        <div class="section-title">
            <h2>Gallery</h2>
            <div></div>
        </div>
        <div class="gallery-grid">
            <img src="https://images.unsplash.com/photo-1565552645632-d725f8bfc19a?auto=format&fit=crop&w=600&q=80" alt="Makkah Holy Kaaba">
            <img src="https://images.unsplash.com/photo-1591604466107-ec97de577aff?auto=format&fit=crop&w=600&q=80" alt="Madinah Prophet Mosque">
            <img src="https://images.unsplash.com/photo-1542314831-068cd1dbfeeb?auto=format&fit=crop&w=600&q=80" alt="Travel and Accommodations">
            <img src="https://images.unsplash.com/photo-1436491865332-7a61a109cc05?auto=format&fit=crop&w=600&q=80" alt="Flight Ticketing">
        </div>
    </section>

    <!-- Page 7: Contact Us -->
    <section id="contact" style="background: var(--light-bg);">
        <div class="section-title">
            <h2>Contact Us</h2>
            <div></div>
        </div>
        <div class="contact-container">
            <div class="contact-info">
                <h3>Get In Touch</h3>
                <br>
                <p><i class="fa-solid fa-location-dot"></i> <strong>Address:</strong> Shop #13/14, 2nd Floor, Bin Qasim Mall, Chok, Near PAF Cinema, Kohat, Pakistan</p>
                <p><i class="fa-solid fa-phone"></i> <strong>Phone:</strong> +92 332 3527555</p>
                <p><i class="fa-solid fa-star"></i> <strong>Google Rating:</strong> 5.0 / 5.0 Stars</p>
            </div>
            <div>
                <h3>Find Us On Google Maps</h3>
                <br>
                <p style="color: var(--text-muted);">Visit our office at Bin Qasim Mall near PAF Cinema in Kohat during working hours for direct consultations and bookings.</p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 Hairan Travels & Umrah Services. All Rights Reserved. | Travel Agency in Kohat</p>
    </footer>

</body>
</html>
