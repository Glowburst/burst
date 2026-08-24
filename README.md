<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GlowBurst Shampoo</title>

<style>
    * {
        box-sizing: border-box;
        scroll-behavior: smooth;
    }

    body {
        margin: 0;
        font-family: Arial, sans-serif;
        background: #fff4fb;
        color: #333;
    }

    header {
        background: linear-gradient(135deg, #ff69b4, #9b59ff);
        color: white;
        text-align: center;
        padding: 35px 20px;
    }

    header h1 {
        font-size: 45px;
        margin: 0;
    }

    header p {
        font-size: 20px;
    }

    .warning {
        background: #fff3cd;
        color: #664d03;
        text-align: center;
        padding: 12px;
        font-weight: bold;
        border-bottom: 2px solid #ffe69c;
    }

    nav {
        background: white;
        text-align: center;
        padding: 15px;
        position: sticky;
        top: 0;
        z-index: 10;
        box-shadow: 0 2px 8px #ddd;
    }

    nav a {
        color: #9b3fd0;
        text-decoration: none;
        margin: 0 12px;
        font-weight: bold;
    }

    nav a:hover {
        color: #ff4fa3;
    }

    section {
        padding: 55px 20px;
        text-align: center;
        min-height: 400px;
    }

    .hero {
        background: #fff4fb;
    }

    .hero h2 {
        color: #9b3fd0;
        font-size: 30px;
    }

    .hero p {
        font-size: 18px;
        max-width: 650px;
        margin: 15px auto;
        line-height: 1.6;
    }

    .bottle {
        margin: 20px auto 40px;
        width: 160px;
        height: 280px;
        background: linear-gradient(#ff9bd2, #b66cff);
        border-radius: 25px;
        box-shadow: 0 10px 20px #ccc;
        color: white;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-direction: column;
    }

    .bottle h2 {
        color: white;
        margin: 5px;
    }

    .button {
        display: inline-block;
        margin-top: 20px;
        background: #ff4fa3;
        color: white;
        padding: 15px 30px;
        border-radius: 30px;
        text-decoration: none;
        font-weight: bold;
    }

    .cards {
        display: flex;
        justify-content: center;
        gap: 20px;
        flex-wrap: wrap;
        margin-top: 30px;
    }

    .card {
        width: 220px;
        background: white;
        padding: 25px;
        border-radius: 15px;
        box-shadow: 0 4px 10px #ddd;
    }

    .card h3 {
        color: #ff4fa3;
    }

    .ingredients {
        background: #f8edff;
    }

    .ingredients ul {
        list-style: none;
        padding: 0;
        font-size: 18px;
        line-height: 2;
    }

    .price {
        background: #fff0f8;
    }

    .price h2 {
        font-size: 45px;
        color: #ff4fa3;
    }

    #specialOffer {
        background: linear-gradient(135deg, #ff69b4, #9b59ff);
        color: white;
        max-width: 550px;
        margin: 25px auto;
        padding: 20px;
        border-radius: 20px;
        box-shadow: 0 5px 15px #ccc;
    }

    #specialOffer h2 {
        color: white;
        font-size: 30px;
        margin: 5px;
    }

    .credits {
        background: #302040;
        color: white;
    }

    .credits h2 {
        font-size: 35px;
        color: #ff9bd2;
    }

    .credits p {
        font-size: 20px;
    }

    footer {
        background: #20152b;
        color: white;
        text-align: center;
        padding: 20px;
    }

    @media (max-width: 600px) {
        header h1 {
            font-size: 35px;
        }

        nav a {
            margin: 0 5px;
            font-size: 14px;
        }
    }
</style>
</head>

<body>

<header>
    <h1>✨ GlowBurst ✨</h1>
    <p>Shiny Hair, Happy You!</p>
</header>

<div class="warning">
    ⚠️ WARNING: This website and product are just for a school project.
</div>

<nav>
    <a href="#home">Home</a>
    <a href="#benefits">Benefits</a>
    <a href="#ingredients">Ingredients</a>
    <a href="#price">Price</a>
    <a href="#credits">Credits</a>
</nav>

<!-- HOME -->
<section class="hero" id="home">

    <div class="bottle">
        <h2>GlowBurst</h2>
        <p>SHAMPOO</p>
        <p>✨ Fresh & Shiny ✨</p>
    </div>

    <h2>Meet GlowBurst Shampoo!</h2>

    <p>
        GlowBurst Shampoo is a fun made-up shampoo brand
        created especially for this school project!
    </p>

    <p>
        It is designed to help hair feel clean, soft and fresh.
    </p>

    <a class="button" href="#price">See Our Price</a>

</section>

<!-- BENEFITS -->
<section id="benefits">

    <h2>🌸 Why Choose GlowBurst?</h2>

    <div class="cards">

        <div class="card">
            <h3>✨ Soft Hair</h3>
            <p>Helps hair feel soft and smooth.</p>
        </div>

        <div class="card">
            <h3>🌺 Fresh Smell</h3>
            <p>Gives your hair a lovely fresh smell.</p>
        </div>

        <div class="card">
            <h3>🫧 Clean Hair</h3>
            <p>Helps wash away dirt and oil.</p>
        </div>

        <div class="card">
            <h3>💖 Everyday Care</h3>
            <p>Made for simple everyday hair care.</p>
        </div>

    </div>

</section>

<!-- INGREDIENTS -->
<section class="ingredients" id="ingredients">

    <h2>🌿 Our Ingredients</h2>

    <p>
        GlowBurst has a fun made-up ingredient list
        for this project:
    </p>

    <ul>
        <li>🌸 Flower Freshness</li>
        <li>💧 Pure Water</li>
        <li>🍓 Berry Fragrance</li>
        <li>✨ Shine Boost</li>
        <li>🌿 Fresh Leaf Extract</li>
    </ul>

    <p>
        <b>Note:</b> These ingredients are fictional and
        are only part of the school project.
    </p>

</section>

<!-- PRICE -->
<section class="price" id="price">

    <h2>🔥 50% OFF! 🔥</h2>

    <h3>GlowBurst Shampoo</h3>

    <p>
        Original Price:
        <span style="text-decoration: line-through;">
            ₹200
        </span>
    </p>

    <h2>₹100</h2>

    <p>
        That's 50% OFF! 🎉
    </p>

    <!-- August 24 offer appears automatically -->
    <div id="specialOffer"></div>

    <a class="button" href="#credits">
        Buy Now
    </a>

    <p>
        ⚠️ Remember: GlowBurst is a fictional product
        made for a school project.
    </p>

</section>

<!-- CREDITS -->
<section class="credits" id="credits">

    <h2>🏆 Credits</h2>

    <p>
        <b>Made By Duhsanga</b>
    </p>

    <p>
        This website and the GlowBurst Shampoo advertisement
        were created as a school project.
    </p>

    <p>
        Thank you for visiting! 💖
    </p>

</section>

<footer>

    <p>✨ GlowBurst Shampoo ✨</p>

    <p>Shiny Hair, Happy You!</p>

    <p>© 2026 — School Project</p>

</footer>

<script>

    // Get today's date
    const today = new Date();

    // JavaScript counts January as 0,
    // so August is month 7.
    const isAugust24 =
        today.getMonth() === 7 &&
        today.getDate() === 24;

    // Show the special offer on August 24
    if (isAugust24) {

        document.getElementById("specialOffer").innerHTML = `
            <h2>🎁 BUY 1 GET 1 FREE! 🎁</h2>
            <p>
                ⭐ SPECIAL AUGUST 24 OFFER ⭐
            </p>
            <p>
                Buy one GlowBurst Shampoo and
                get another one FREE!
            </p>
        `;

    } else {

        // Hide the offer on other dates
        document.getElementById("specialOffer").style.display = "none";

    }

</script>

</body>
</html>
