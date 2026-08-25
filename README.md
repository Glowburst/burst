<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Burst Shampoo</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }

    body {
      font-family: Arial, Helvetica, sans-serif;
      background: #f7fbff;
      color: #18324a;
      line-height: 1.6;
    }

    /* NAVIGATION */
    nav {
      position: fixed;
      top: 0;
      width: 100%;
      z-index: 1000;
      background: rgba(255,255,255,0.95);
      backdrop-filter: blur(10px);
      box-shadow: 0 2px 15px rgba(0,0,0,0.08);
      padding: 15px 7%;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .logo {
      font-size: 27px;
      font-weight: 900;
      color: #168aad;
      letter-spacing: 1px;
    }

    .nav-links {
      display: flex;
      gap: 25px;
      list-style: none;
    }

    .nav-links a {
      text-decoration: none;
      color: #18324a;
      font-weight: 600;
      transition: 0.3s;
    }

    .nav-links a:hover {
      color: #168aad;
    }

    /* HOME */
    .hero {
      min-height: 100vh;
      padding: 130px 8% 70px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 50px;
      background: linear-gradient(135deg,#e8f9ff,#f5fff9);
    }

    .hero-text {
      max-width: 600px;
    }

    .tag {
      display: inline-block;
      background: #d7f7ec;
      color: #168a69;
      padding: 8px 15px;
      border-radius: 50px;
      font-weight: bold;
      margin-bottom: 20px;
    }

    .hero h1 {
      font-size: clamp(45px,7vw,78px);
      line-height: 1;
      margin-bottom: 25px;
      color: #12344d;
    }

    .hero h1 span {
      color: #168aad;
    }

    .hero p {
      font-size: 18px;
      color: #587080;
      margin-bottom: 30px;
      max-width: 520px;
    }

    .buttons {
      display: flex;
      gap: 15px;
      flex-wrap: wrap;
    }

    .btn {
      border: none;
      cursor: pointer;
      padding: 14px 25px;
      border-radius: 12px;
      font-size: 16px;
      font-weight: bold;
      transition: 0.3s;
    }

    .primary {
      background: #168aad;
      color: white;
    }

    .primary:hover {
      transform: translateY(-3px);
      background: #117794;
    }

    .secondary {
      background: white;
      color: #168aad;
      border: 2px solid #168aad;
    }

    .secondary:hover {
      transform: translateY(-3px);
      background: #eafaff;
    }

    /* SHAMPOO BOTTLE */
    .product-area {
      width: 350px;
      height: 450px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .bottle {
      width: 190px;
      height: 330px;
      background: linear-gradient(90deg,#168aad,#52b788);
      border-radius: 35px 35px 45px 45px;
      position: relative;
      box-shadow: 0 25px 50px rgba(22,138,173,0.25);
      animation: float 3s ease-in-out infinite;
    }

    .cap {
      width: 90px;
      height: 45px;
      background: #12344d;
      position: absolute;
      top: -40px;
      left: 50px;
      border-radius: 12px 12px 5px 5px;
    }

    .label {
      position: absolute;
      width: 150px;
      height: 150px;
      background: white;
      top: 90px;
      left: 20px;
      border-radius: 20px;
      text-align: center;
      padding: 25px 10px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.1);
    }

    .label h3 {
      color: #168aad;
      font-size: 26px;
      font-weight: 900;
    }

    .label p {
      color: #587080;
      font-size: 13px;
      margin-top: 8px;
    }

    @keyframes float {
      0%,100% {
        transform: translateY(0);
      }

      50% {
        transform: translateY(-15px);
      }
    }

    /* SECTIONS */
    section {
      padding: 90px 8%;
    }

    .section-title {
      text-align: center;
      margin-bottom: 50px;
    }

    .section-title h2 {
      font-size: 40px;
      color: #12344d;
      margin-bottom: 10px;
    }

    .section-title p {
      color: #687d89;
    }

    /* DISCOVER */
    .features {
      display: grid;
      grid-template-columns: repeat(3,1fr);
      gap: 25px;
    }

    .feature {
      background: white;
      padding: 35px 25px;
      border-radius: 20px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.06);
      transition: 0.3s;
      text-align: center;
    }

    .feature:hover {
      transform: translateY(-8px);
    }

    .feature-icon {
      font-size: 42px;
      margin-bottom: 15px;
    }

    .feature h3 {
      margin-bottom: 10px;
      color: #168aad;
    }

    .feature p {
      color: #687d89;
    }

    /* PRICE */
    .price-card {
      max-width: 500px;
      margin: auto;
      background: white;
      padding: 45px;
      border-radius: 25px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.08);
    }

    .old-price {
      color: #999;
      text-decoration: line-through;
      font-size: 20px;
    }

    .price {
      font-size: 55px;
      font-weight: 800;
      color: #168aad;
      margin: 10px 0;
    }

    .discount {
      display: inline-block;
      background: #d7f7ec;
      color: #168a69;
      padding: 7px 14px;
      border-radius: 50px;
      font-weight: bold;
      margin-bottom: 20px;
    }

    .buy-btn {
      width: 100%;
      background: #168aad;
      color: white;
      border: none;
      padding: 16px;
      border-radius: 12px;
      font-size: 17px;
      font-weight: bold;
      cursor: pointer;
      transition: 0.3s;
    }

    .buy-btn:hover {
      background: #117794;
      transform: translateY(-2px);
    }

    /* CREDITS */
    .credits {
      background: #12344d;
      color: white;
      text-align: center;
    }

    .credits .section-title h2 {
      color: white;
    }

    .credit-box {
      max-width: 600px;
      margin: auto;
      background: rgba(255,255,255,0.08);
      padding: 35px;
      border-radius: 20px;
    }

    .credit-box p {
      margin: 8px 0;
      font-size: 18px;
    }

    .school-warning {
      margin-top: 25px;
      padding: 15px;
      background: rgba(255,255,255,0.1);
      border-radius: 12px;
      font-size: 14px;
    }

    /* FOOTER */
    footer {
      text-align: center;
      padding: 25px;
      background: #0d293d;
      color: #b8c9d4;
      font-size: 14px;
    }

    /* BUY WARNING MODAL */
    .modal {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 2000;
      background: rgba(0,0,0,0.65);
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .modal-content {
      background: white;
      max-width: 450px;
      width: 100%;
      padding: 40px;
      border-radius: 25px;
      text-align: center;
      animation: popup 0.25s ease;
    }

    @keyframes popup {
      from {
        transform: scale(0.8);
        opacity: 0;
      }

      to {
        transform: scale(1);
        opacity: 1;
      }
    }

    .warning-icon {
      font-size: 55px;
      margin-bottom: 15px;
    }

    .modal-content h2 {
      color: #168aad;
      margin-bottom: 12px;
    }

    .modal-content p {
      color: #687d89;
      margin-bottom: 25px;
    }

    .close-btn {
      background: #12344d;
      color: white;
      border: none;
      padding: 12px 25px;
      border-radius: 10px;
      cursor: pointer;
      font-weight: bold;
    }

    /* MOBILE */
    @media (max-width:800px) {

      .nav-links {
        gap: 10px;
      }

      .nav-links a {
        font-size: 13px;
      }

      .hero {
        flex-direction: column;
        text-align: center;
        padding-top: 140px;
      }

      .hero p {
        margin-left: auto;
        margin-right: auto;
      }

      .buttons {
        justify-content: center;
      }

      .features {
        grid-template-columns: 1fr;
      }

      .product-area {
        transform: scale(0.8);
      }
    }

    @media (max-width:500px) {

      nav {
        padding: 12px 4%;
      }

      .logo {
        font-size: 20px;
      }

      .nav-links {
        gap: 7px;
      }

      .nav-links a {
        font-size: 11px;
      }

      section {
        padding: 70px 5%;
      }

      .hero h1 {
        font-size: 48px;
      }

      .price-card {
        padding: 30px 20px;
      }
    }
  </style>
</head>

<body>

  <!-- NAVIGATION -->
  <nav>

    <div class="logo">
      BURST
    </div>

    <ul class="nav-links">
      <li><a href="#home">Home</a></li>
      <li><a href="#discover">Discover</a></li>
      <li><a href="#price">Price</a></li>
      <li><a href="#credits">Credits</a></li>
    </ul>

  </nav>

  <!-- HOME -->
  <section class="hero" id="home">

    <div class="hero-text">

      <span class="tag">
        ✨ Fresh • Clean • Powerful
      </span>

      <h1>
        Shine with<br>
        <span>BURST.</span>
      </h1>

      <p>
        Meet Burst Shampoo — a fictional shampoo brand
        created especially for a school advertising project.
        Burst is designed with a fresh, clean and modern style.
      </p>

      <div class="buttons">

        <a href="#discover">
          <button class="btn primary">
            Discover More
          </button>
        </a>

        <a href="#price">
          <button class="btn secondary">
            View Price
          </button>
        </a>

      </div>

    </div>

    <!-- SHAMPOO BOTTLE -->
    <div class="product-area">

      <div class="bottle">

        <div class="cap"></div>

        <div class="label">

          <h3>BURST</h3>

          <p>
            Fresh Hair<br>
            Every Day
          </p>

          <br>

          <strong>SHAMPOO</strong>

        </div>

      </div>

    </div>

  </section>

  <!-- DISCOVER -->
  <section id="discover">

    <div class="section-title">

      <h2>
        Discover Burst
      </h2>

      <p>
        A fun shampoo concept made for a school project.
      </p>

    </div>

    <div class="features">

      <div class="feature">

        <div class="feature-icon">
          💧
        </div>

        <h3>
          Fresh Feeling
        </h3>

        <p>
          A clean and refreshing shampoo concept
          designed to leave a fresh feeling.
        </p>

      </div>

      <div class="feature">

        <div class="feature-icon">
          🌿
        </div>

        <h3>
          Nature Inspired
        </h3>

        <p>
          Burst uses a nature-inspired design
          with fresh green and blue colors.
        </p>

      </div>

      <div class="feature">

        <div class="feature-icon">
          ✨
        </div>

        <h3>
          Burst Shine
        </h3>

        <p>
          A fun brand idea focused on fresh,
          clean-looking hair.
        </p>

      </div>

    </div>

  </section>

  <!-- PRICE -->
  <section id="price">

    <div class="section-title">

      <h2>
        Burst Price
      </h2>

      <p>
        Special school-project promotional price.
      </p>

    </div>

    <div class="price-card">

      <!-- ORIGINAL PRICE -->
      <div class="old-price">
        ₹200
      </div>

      <!-- DISCOUNTED PRICE -->
      <div class="price">
        ₹100
      </div>

      <!-- DISCOUNT -->
      <div class="discount">
        50% OFF
      </div>

      <p>
        Get one bottle of our fictional Burst Shampoo
        for just ₹100.
      </p>

      <br>

      <button
        class="buy-btn"
        onclick="showSchoolWarning()">

        🛒 Buy Burst

      </button>

    </div>

  </section>

  <!-- CREDITS -->
  <section class="credits" id="credits">

    <div class="section-title">

      <h2>
        Credits
      </h2>

      <p>
        This website was created for a school project.
      </p>

    </div>

    <div class="credit-box">

      <p>
        <strong>Created By:</strong>
        Duhsanga
      </p>

      <p>
        <strong>Roll Number:</strong>
        41
      </p>

      <p>
        <strong>Class:</strong>
        IV
      </p>

      <p>
        <strong>Section:</strong>
        B
      </p>

      <div class="school-warning">

        ⚠️ <strong>Important:</strong><br>

        This website and the Burst Shampoo product
        are fictional and made only for a school project.
        No real product is being sold.

      </div>

    </div>

  </section>

  <!-- FOOTER -->
  <footer>

    © 2026 Burst Shampoo
    • School Project by Duhsanga

  </footer>

  <!-- BUY WARNING -->
  <div class="modal" id="schoolModal">

    <div class="modal-content">

      <div class="warning-icon">
        ⚠️
      </div>

      <h2>
        This Is A School Project
      </h2>

      <p>
        Burst Shampoo is a fictional product created
        for a school project. This button does not process
        real purchases or payments.
      </p>

      <button
        class="close-btn"
        onclick="closeSchoolWarning()">

        Got It

      </button>

    </div>

  </div>

  <!-- JAVASCRIPT -->
  <script>

    function showSchoolWarning() {

      document.getElementById("schoolModal").style.display = "flex";

    }

    function closeSchoolWarning() {

      document.getElementById("schoolModal").style.display = "none";

    }

    // Close popup when clicking outside it
    window.addEventListener("click", function(event) {

      const modal = document.getElementById("schoolModal");

      if (event.target === modal) {
        closeSchoolWarning();
      }

    });

    // Close popup with Escape key
    document.addEventListener("keydown", function(event) {

      if (event.key === "Escape") {
        closeSchoolWarning();
      }

    });

  </script>

</body>
</html>
