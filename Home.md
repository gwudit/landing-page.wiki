Welcome to the landing-page wiki!
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="styles.css">
    <title>Your Landing Page</title>
</head>
<body>
    <header>
        <nav>
            <ul>
                <li><a href="#">Home</a></li>
                <li><a href="#">Features</a></li>
                <li><a href="#">Pricing</a></li>
                <li><a href="#">Contact</a></li>
            </ul>
        </nav>
    </header>

    <section class="hero">
        <h1>Welcome to Your Website</h1>
        <p>Your catchy tagline goes here.</p>
        <a href="#" class="btn">Get Started</a>
    </section>

    <section class="features">
        <h2>Features</h2>
        <div class="feature">
            <img src="icon1.png" alt="Feature 1">
            <h3>Feature 1</h3>
            <p>Description of feature 1.</p>
        </div>
        <!-- Repeat similar structure for more features -->
    </section>

    <section class="pricing">
        <h2>Pricing</h2>
        <div class="plan">
            <h3>Basic Plan</h3>
            <p>Starting at $10/month</p>
            <a href="#" class="btn">Choose Plan</a>
        </div>
        <!-- Repeat similar structure for more pricing plans -->
    </section>

    <section class="contact">
        <h2>Contact Us</h2>
        <p>If you have any questions or inquiries, feel free to contact us.</p>
        <a href="#" class="btn">Contact Us</a>
    </section>

    <footer>
        <p>&copy; 2023 Your Company Name</p>
    </footer>
</body>
</html>

/* Reset some default styles */
body, h1, h2, h3, p {
    margin: 0;
    padding: 0;
}

/* Basic styling */
body {
    font-family: Arial, sans-serif;
    background-color: #f5f5f5;
}

header {
    background-color: #333;
    color: #fff;
    padding: 20px;
}

nav ul {
    list-style-type: none;
}

nav ul li {
    display: inline;
    margin-right: 20px;
}

nav ul li a {
    color: #fff;
    text-decoration: none;
}

.hero {
    text-align: center;
    padding: 100px 0;
}

.hero h1 {
    font-size: 36px;
    margin-bottom: 20px;
}

.btn {
    display: inline-block;
    padding: 10px 20px;
    background-color: #333;
    color: #fff;
    text-decoration: none;
    border-radius: 5px;
    transition: background-color 0.3s;
}

.btn:hover {
    background-color: #555;
}

.features {
    text-align: center;
    padding: 50px 0;
}

.features .feature {
    margin: 0 20px;
    display: inline-block;
    vertical-align: top;
}

.features .feature img {
    width: 100px;
}

.pricing {
    text-align: center;
    padding: 50px 0;
}

.pricing .plan {
    margin: 0 20px;
    display: inline-block;
    vertical-align: top;
}

.contact {
    text-align: center;
    padding: 100px 0;
}

footer {
    text-align: center;
    background-color: #333;
    color: #fff;
    padding: 20px 0;
}