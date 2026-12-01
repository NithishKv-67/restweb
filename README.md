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
'''
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Little Lemon — Mediterranean Bistro</title>
  <style>
    /* ==========================================================================
       1. CUSTOM COLOR SCHEME & DESIGN TOKENS
       Palette: Warm Cream (#FBF7F0), Deep Espresso (#2C1D15),
       Soft Terracotta Peach (#F5E4D3), Burnt Terracotta Accent (#B84A27)
       ========================================================================== */
    :root {
      --bg-page: #FBF7F0;
      --bg-nav: #2C1D15;
      --bg-card: #F5E4D3;
      --bg-white: #FFFFFF;
      --text-primary: #241914;
      --text-muted: #5A473E;
      --text-light: #FBF7F0;
      --accent-primary: #B84A27;
      --accent-hover: #8F3518;
      --border-subtle: #DFC8B4;
      --radius-lg: 14px;
      --radius-pill: 14px;
      --shadow-soft: 0 4px 12px rgba(44, 29, 21, 0.08);
    }

    /* ==========================================================================
       2. RESET & BASE TYPOGRAPHY (Pure CSS - Zero External Frameworks)
       ========================================================================== */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: var(--bg-page);
      color: var(--text-primary);
      font-family: Georgia, "Times New Roman", serif;
      line-height: 1.55;
      padding: 24px 16px 40px;
    }

    .page-wrapper {
      max-width: 1020px;
      margin: 0 auto;
    }

    /* ==========================================================================
       3. HEADER & CUSTOM SVG BRAND LOGO
       ========================================================================== */
    .site-header {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 20px;
      padding: 12px 0 28px;
      flex-wrap: wrap;
    }

    .brand-logo-svg {
      width: 64px;
      height: 82px;
      flex-shrink: 0;
    }

    .brand-title {
      font-family: Georgia, "Times New Roman", serif;
      font-size: clamp(1.75rem, 4vw, 2.45rem);
      font-weight: 700;
      letter-spacing: 0.32em;
      color: var(--accent-primary);
      text-transform: uppercase;
    }

    /* ==========================================================================
       4. NAVIGATION BAR (4 Menus: Home, Menu, Administration, Contact Us)
       ========================================================================== */
    .main-nav {
      background-color: var(--bg-nav);
      border-radius: var(--radius-pill);
      padding: 12px 24px;
      margin-bottom: 26px;
      box-shadow: var(--shadow-soft);
    }

    .nav-list {
      list-style: none;
      display: flex;
      justify-content: space-around;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
    }

    .nav-btn {
      background: transparent;
      border: none;
      color: var(--text-light);
      font-family: "Courier New", Courier, monospace;
      font-size: 1.15rem;
      font-weight: 700;
      padding: 8px 18px;
      border-radius: 8px;
      cursor: pointer;
      transition: background-color 0.2s ease, color 0.2s ease;
    }

    .nav-btn:hover {
      background-color: rgba(251, 247, 240, 0.12);
      color: #F4C47A;
    }

    .nav-btn.active {
      background-color: var(--accent-primary);
      color: #FFFFFF;
    }

    /* ==========================================================================
       5. PAGE VIEW SWITCHING
       ========================================================================== */
    .page-section {
      display: none;
      animation: fadeIn 0.25s ease-in-out;
    }

    .page-section.active {
      display: block;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* ==========================================================================
       6. HOME PAGE — PROMOTIONAL BANNER (Matches Sample Layout + New Image)
       ========================================================================== */
    .promo-banner {
      position: relative;
      border-radius: var(--radius-lg);
      overflow: hidden;
      min-height: 215px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 28px 32px;
      margin-bottom: 26px;
      background-color: #3A2218;
      box-shadow: var(--shadow-soft);
    }

    .promo-banner-img {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      z-index: 1;
      filter: brightness(0.45);
    }

    .promo-banner-content {
      position: relative;
      z-index: 2;
      color: #FFFFFF;
      max-width: 780px;
    }

    .promo-banner-title {
      font-size: clamp(1.65rem, 3.5vw, 2.25rem);
      font-weight: 700;
      margin-bottom: 14px;
      text-shadow: 0 2px 6px rgba(0, 0, 0, 0.5);
    }

    .promo-banner-text {
      font-size: 0.92rem;
      line-height: 1.55;
      color: #F9EFE6;
    }

    /* ==========================================================================
       7. HOME PAGE — 3-COLUMN FEATURE CARDS (Exact Sample Structure)
       ========================================================================== */
    .home-cards-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
      margin-bottom: 32px;
    }

    .info-card {
      background-color: var(--bg-card);
      border-radius: var(--radius-lg);
      padding: 24px 20px 26px;
      display: flex;
      flex-direction: column;
      box-shadow: var(--shadow-soft);
    }

    .info-card-title {
      font-size: 1.45rem;
      font-weight: 700;
      color: var(--text-primary);
      margin-bottom: 18px;
    }

    .info-card-img {
      width: 100%;
      height: 175px;
      object-fit: cover;
      border-radius: 6px;
      margin-bottom: 18px;
      background-color: #E2CCB7;
    }

    .info-card-desc {
      font-size: 0.88rem;
      color: var(--text-primary);
      line-height: 1.5;
      margin-bottom: 18px;
    }

    .info-card-link {
      margin-top: auto;
      display: inline-block;
      color: var(--accent-primary);
      font-size: 0.9rem;
      font-weight: 700;
      text-decoration: underline;
      cursor: pointer;
      background: none;
      border: none;
      padding: 0;
      text-align: left;
      font-family: inherit;
    }

    .info-card-link:hover {
      color: var(--accent-hover);
    }

    .opening-hours-list {
      list-style: none;
      padding-left: 24px;
      font-size: 0.88rem;
      line-height: 1.75;
      color: var(--text-primary);
    }

    /* ==========================================================================
       8. SHARED SECTION HEADERS FOR MENU, ADMINISTRATION & CONTACT PAGES
       ========================================================================== */
    .section-banner {
      background-color: var(--bg-card);
      border-left: 6px solid var(--accent-primary);
      border-radius: var(--radius-lg);
      padding: 22px 26px;
      margin-bottom: 24px;
    }

    .section-banner h2 {
      font-size: 1.75rem;
      color: var(--text-primary);
      margin-bottom: 6px;
    }

    .section-banner p {
      font-size: 0.95rem;
      color: var(--text-muted);
    }

    /* ==========================================================================
       9. MENU PAGE — 12 FOOD ITEMS GRID
       ========================================================================== */
    .menu-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
      margin-bottom: 32px;
    }

    .menu-item-card {
      background-color: var(--bg-card);
      border-radius: var(--radius-lg);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      box-shadow: var(--shadow-soft);
      transition: transform 0.2s ease;
    }

    .menu-item-card:hover {
      transform: translateY(-3px);
    }

    .menu-item-img {
      width: 100%;
      height: 175px;
      object-fit: cover;
      background-color: #DFC8B4;
    }

    .menu-item-body {
      padding: 16px 18px 20px;
      display: flex;
      flex-direction: column;
      flex-grow: 1;
    }

    .menu-item-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 10px;
      margin-bottom: 8px;
    }

    .menu-item-title {
      font-size: 1.12rem;
      font-weight: 700;
      color: var(--text-primary);
    }

    .menu-item-price {
      font-family: "Courier New", Courier, monospace;
      font-weight: 700;
      font-size: 1.05rem;
      color: var(--accent-primary);
      white-space: nowrap;
    }

    .menu-item-tag {
      display: inline-block;
      align-self: flex-start;
      background-color: var(--bg-nav);
      color: var(--text-light);
      font-family: Arial, sans-serif;
      font-size: 0.72rem;
      letter-spacing: 0.05em;
      text-transform: uppercase;
      padding: 3px 9px;
      border-radius: 6px;
      margin-bottom: 10px;
    }

    .menu-item-desc {
      font-size: 0.87rem;
      color: var(--text-muted);
      line-height: 1.48;
    }

    /* ==========================================================================
       10. ADMINISTRATION PAGE — 6 TEAM MEMBERS WITH PHOTOS & DESIGNATIONS
       ========================================================================== */
    .admin-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
      margin-bottom: 32px;
    }

    .admin-card {
      background-color: var(--bg-card);
      border-radius: var(--radius-lg);
      padding: 24px 20px;
      text-align: center;
      box-shadow: var(--shadow-soft);
    }

    .admin-photo {
      width: 128px;
      height: 128px;
      border-radius: 50%;
      object-fit: cover;
      border: 4px solid var(--accent-primary);
      margin: 0 auto 14px;
      display: block;
      background-color: #DFC8B4;
    }

    .admin-name {
      font-size: 1.2rem;
      font-weight: 700;
      color: var(--text-primary);
      margin-bottom: 4px;
    }

    .admin-role {
      font-family: "Courier New", Courier, monospace;
      font-size: 0.9rem;
      font-weight: 700;
      color: var(--accent-primary);
      margin-bottom: 10px;
    }

    .admin-bio {
      font-size: 0.86rem;
      color: var(--text-muted);
      line-height: 1.45;
    }

    /* ==========================================================================
       11. CONTACT US PAGE — ADDRESS, PHONE, EMAIL & RESERVATION FORM
       ========================================================================== */
    .contact-grid {
      display: grid;
      grid-template-columns: 1fr 1.2fr;
      gap: 24px;
      margin-bottom: 32px;
    }

    .contact-details-card,
    .contact-form-card {
      background-color: var(--bg-card);
      border-radius: var(--radius-lg);
      padding: 26px;
      box-shadow: var(--shadow-soft);
    }

    .contact-details-card h3,
    .contact-form-card h3 {
      font-size: 1.35rem;
      margin-bottom: 16px;
      color: var(--text-primary);
    }

    .contact-info-block {
      margin-bottom: 18px;
      padding-bottom: 14px;
      border-bottom: 1px solid var(--border-subtle);
    }

    .contact-info-block:last-child {
      border-bottom: none;
      margin-bottom: 0;
      padding-bottom: 0;
    }

    .contact-label {
      font-family: "Courier New", Courier, monospace;
      font-weight: 700;
      font-size: 0.92rem;
      color: var(--accent-primary);
      text-transform: uppercase;
      margin-bottom: 4px;
    }

    .contact-value {
      font-size: 0.95rem;
      color: var(--text-primary);
    }

    .form-group {
      margin-bottom: 14px;
    }

    .form-group label {
      display: block;
      font-size: 0.9rem;
      font-weight: 700;
      margin-bottom: 6px;
      color: var(--text-primary);
    }

    .form-control {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid var(--border-subtle);
      border-radius: 8px;
      background-color: var(--bg-white);
      font-family: inherit;
      font-size: 0.95rem;
      color: var(--text-primary);
    }

    .form-control:focus {
      outline: 2px solid var(--accent-primary);
      border-color: var(--accent-primary);
    }

    .submit-btn {
      background-color: var(--accent-primary);
      color: #FFFFFF;
      border: none;
      border-radius: 8px;
      padding: 12px 22px;
      font-family: "Courier New", Courier, monospace;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      transition: background-color 0.2s ease;
    }

    .submit-btn:hover {
      background-color: var(--accent-hover);
    }

    .form-feedback {
      margin-top: 12px;
      padding: 10px 14px;
      border-radius: 8px;
      background-color: #E3F3E6;
      color: #1D5C2B;
      font-size: 0.9rem;
      font-weight: 700;
      display: none;
    }

    /* ==========================================================================
       12. FOOTER (Exact Sample Layout: Square Logo Mark + Divider + Designer Name)
       ========================================================================== */
    .site-footer {
      margin-top: 16px;
      padding-top: 12px;
    }

    .footer-top-row {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 24px;
      margin-bottom: 18px;
    }

    .footer-logo-box {
      width: 68px;
      height: 76px;
      border: 2px solid var(--accent-primary);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 8px;
      flex-shrink: 0;
    }

    .footer-divider {
      flex-grow: 1;
      max-width: 480px;
      border: none;
      border-top: 1.5px solid var(--text-primary);
      margin-top: 16px;
    }

    .footer-credit {
      text-align: center;
      font-size: 0.88rem;
      color: var(--text-muted);
    }

    .footer-credit span {
      color: var(--accent-primary);
      font-weight: 700;
    }

    /* ==========================================================================
       13. RESPONSIVE MEDIA QUERIES (Mobile & Tablet Support)
       ========================================================================== */
    @media (max-width: 860px) {
      .home-cards-grid,
      .menu-grid,
      .admin-grid {
        grid-template-columns: repeat(2, 1fr);
      }

      .contact-grid {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 580px) {
      .home-cards-grid,
      .menu-grid,
      .admin-grid {
        grid-template-columns: 1fr;
      }

      .nav-list {
        flex-direction: column;
        gap: 6px;
      }

      .nav-btn {
        width: 100%;
        text-align: center;
      }

      .footer-top-row {
        flex-direction: column;
        align-items: center;
      }

      .footer-divider {
        width: 100%;
      }
    }
  </style>
</head>
<body>

  <div class="page-wrapper">
    <!-- ======================================================================
         HEADER WITH CUSTOM SVG LOGO & RESTAURANT TITLE
         ====================================================================== -->
    <header class="site-header">
      <svg class="brand-logo-svg" viewBox="0 0 80 100" aria-label="Little Lemon Logo" role="img">
        <!-- Lemon Body -->
        <path d="M40 20 C58 20, 68 38, 66 58 C64 76, 52 86, 42 90 C38 92, 34 90, 32 87 C18 79, 12 62, 14 44 C16 28, 26 20, 40 20 Z" fill="#B84A27"/>
        <!-- Leaf 1 -->
        <path d="M41 19 C43 9, 55 5, 63 10 C57 17, 48 20, 41 19 Z" fill="#2C1D15"/>
        <!-- Leaf 2 Outline -->
        <path d="M40 20 C33 13, 23 16, 20 24 C27 29, 36 27, 40 20 Z" fill="none" stroke="#FBF7F0" stroke-width="2.2"/>
        <!-- Inner Highlight -->
        <path d="M23 36 C21 47, 22 58, 27 66" fill="none" stroke="#FBF7F0" stroke-width="2" stroke-linecap="round"/>
      </svg>
      <h1 class="brand-title">LITTLE LEMON</h1>
    </header>

    <!-- ======================================================================
         NAVIGATION BAR (4 REQUIRED MENUS)
         ====================================================================== -->
    <nav class="main-nav" aria-label="Primary Navigation">
      <ul class="nav-list">
        <li><button type="button" class="nav-btn active" data-target="home">Home</button></li>
        <li><button type="button" class="nav-btn" data-target="menu">Menu</button></li>
        <li><button type="button" class="nav-btn" data-target="administration">Administration</button></li>
        <li><button type="button" class="nav-btn" data-target="contact">Contact Us</button></li>
      </ul>
    </nav>

    <main>
      <!-- ====================================================================
           PAGE 1: HOME PAGE (Matches Sample Output Structure + New Banner)
           ==================================================================== -->
      <section id="home" class="page-section active" aria-label="Home Page">
        <!-- Full-width Promotional Banner with New Food Image -->
        <div class="promo-banner">
          <img
            class="promo-banner-img"
            src="https://images.unsplash.com/photo-1513104890138-7c749659a591?auto=format&fit=crop&w=1200&q=80"
            alt="Artisan Wood-Fired Mediterranean Pizza"
            onerror="this.style.display='none'"
          >
          <div class="promo-banner-content">
            <h2 class="promo-banner-title">30% Off This Weekend</h2>
            <p class="promo-banner-text">
              Enjoy an exclusive weekend feast at Little Lemon! Savor our freshly prepared wood-fired flatbreads,
              chargrilled Mediterranean skewers, and handcrafted citrus desserts with 30% off all dine-in orders
              from Friday evening through Sunday night.
            </p>
          </div>
        </div>

        <!-- 3-Column Feature Cards -->
        <div class="home-cards-grid">
          <!-- Card 1: Our New Menu -->
          <article class="info-card">
            <h3 class="info-card-title">Our New Menu</h3>
            <img
              class="info-card-img"
              src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=600&q=80"
              alt="Grilled Mediterranean Skewers"
            >
            <p class="info-card-desc">
              Discover our seasonal selection of twelve authentic Mediterranean dishes crafted from farm-fresh
              vegetables, aromatic herbs, extra-virgin olive oil, and flame-grilled meats.
            </p>
            <button type="button" class="info-card-link" data-nav="menu">See our new menu</button>
          </article>

          <!-- Card 2: Book a table -->
          <article class="info-card">
            <h3 class="info-card-title">Book a table</h3>
            <img
              class="info-card-img"
              src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&w=600&q=80"
              alt="Fresh Citrus Mediterranean Salad"
            >
            <p class="info-card-desc">
              Reserve a cozy table for family dinners, weekend celebrations, or business lunches. Online table
              bookings guarantee priority seating and personalized hospitality.
            </p>
            <button type="button" class="info-card-link" data-nav="contact">Book your table now</button>
          </article>

          <!-- Card 3: Opening Hours -->
          <article class="info-card">
            <h3 class="info-card-title">Opening Hours</h3>
            <img
              class="info-card-img"
              src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?auto=format&fit=crop&w=600&q=80"
              alt="Chef Preparing Fresh Dish in Kitchen"
            >
            <p class="info-card-desc">
              Our kitchen welcomes guests seven days a week with freshly baked bread, signature entrées, and warm
              table service.
            </p>
            <ul class="opening-hours-list">
              <li>Mon - Fri: 2pm - 10pm</li>
              <li>Sat: 2pm - 11pm</li>
              <li>Sun: 2pm - 9pm</li>
            </ul>
          </article>
        </div>
      </section>

      <!-- ====================================================================
           PAGE 2: MENU PAGE (12 FOOD ITEMS)
           ==================================================================== -->
      <section id="menu" class="page-section" aria-label="Menu Page">
        <div class="section-banner">
          <h2>Our Signature Menu</h2>
          <p>Explore twelve freshly prepared Mediterranean specialties crafted daily by our culinary team.</p>
        </div>

        <div class="menu-grid">
          <!-- Item 1 -->
          <article class="menu-item-card">
            <img class="menu-item-img" src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?auto=format&fit=crop&w=600&q=80" alt="Greek Village Salad">
            <div class="menu-item-body">
              <div class="menu-item-header">
                <h3 class="menu-item-title">Greek Village Salad</h3>
                <span class="menu-item-price">$11.50</span>
              </div>
              <span class="menu-item-tag">Starter</span>
              <p class="menu-item-desc">Crisp cucumbers, heirloom tomatoes, Kalamata olives, red onions, and barrel-aged feta dressed in oregano olive oil.</p>
            </div>
          </article>

          <!-- Item 2 -->
          <article class="menu-item-card">
            <img class="menu-item-img" src="https://images.unsplash.com/photo-1572695157366-5e585ab2b69f?auto=format&fit=crop&w=600&q=80" alt="Roasted Tomato Bruschetta">
            <div class="menu-item-body">
              <div class="menu-item-header">
                <h3 class="menu-item-title">Garlic Herb Bruschetta</h3>
                <span class="menu-item-price">$9.99</span>
              </div>
              <span class="menu-item-tag">Starter</span>
              <p class="menu-item-desc">Char-grilled sourdough topped with marinated Roma tomatoes, fresh sweet basil, roasted garlic, and balsamic glaze.</p>
            </div>
          </article>

          <!-- Item 3 -->
          <article class="menu-item-card">
            <img class="menu-item-img" src="https://images.unsplash.com/photo-1541518763669-27fef04b14ea?auto=format&fit=crop&w=600&q=80" alt="Spiced Hummus Platter">
            <div class="menu-item-body">
              <div class="menu-item-header">
                <h3 class="menu-item-title">Lemon Tahini Hummus</h3>
                <span class="menu-item-price">$10.50</span>
              </div>
              <span class="menu-item-tag">Mezze</span>
              <p class="menu-item-desc">Velvety chickpea and sesame tahini dip finished with smoked paprika, toasted pine nuts, and warm pita wedges.</p>
            </div>
          </article>

          <!-- Item 4 -->
          <article class="menu-item-card">
            <img class="menu-item-img" src="https://images.unsplash.com/photo-1529042410759-befb1204b468?auto=format&fit=crop&w=600&q=80" alt="Chargrilled Chicken Skewers">
            <div class="menu-item-body">
              <div class="menu-item-header">
                <h3 class="menu-item-title">Lemon Herb Chicken Skewers</h3>
                <span class="menu-item-price">$16.99</span>
              </div>
              <span class="menu-item-tag">Grill</span>
              <p class="menu-item-desc">Tender chicken breast marinated in preserved lemon, rosemary, and garlic, flame-grilled with bell peppers and tzatziki.</p>
            </div>
          </article>

          <!-- Item 5 -->
          <article class="menu-item-card">
            <img class="menu-item-img" src="https://images.unsplash.com/photo-1563379926898-05f4575a45d8?auto=format&fit=crop&w=600&q=80" alt="Arrabbiata Penne Pasta">
            <div class="menu-item-body">
              <div class="menu-item-header">
                <h3 class="menu-item-title">Spicy Arrabbiata Penne</h3>
                <span class="menu-item-price">$15.50</span>
              </div>
              <span class="menu-item-tag">Pasta</span>
              <p class="menu-item-desc">Al dente bronze-die penne tossed in slow-simmered San Marzano tomato sauce, chili flakes, garlic, and aged pecorino.</p>
            </div>
          </article>

          <!-- Item 6 -->
          <article class="menu-item-card">
            <img class="menu-item-img" src="https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2?auto=format&fit=crop&w=600&q=80" alt="Pan-Seared Salmon Fillet">
            <div class="menu-item-body">
              <div class="menu-item-header">
                <h3 class="menu-item-title">Citrus Glazed Salmon</h3>
                <span class="menu-item-price">$21.99</span>
              </div>
              <span class="menu-item-tag">Seafood</span>
              <p class="menu-item-desc">Crispy-skin Atlantic salmon served over herbed quinoa with charred asparagus and a bright lemon-caper reduction.</p>
            </div>
          </article>

          <!-- Item 7 -->
          <article class="menu-item-card">
            <img class="menu-item-img" src="https://images.unsplash.com/photo-1574071318508-1cdbab80d002?auto=format&fit=crop&w=600&q=80" alt="Margherita Wood-Fired Pizza">
            <div class="menu-item-body">
              <div class="menu-item-header">
                <h3 class="menu-item-title">Margherita Flatbread</h3>
                <span class="menu-item-price">$14.99</span>
              </div>
              <span class="menu-item-tag">Brick Oven</span>
              <p class="menu-item-desc">Hand-stretched blistered crust layered with crushed tomatoes, fresh fior di latte mozzarella, and garden basil leaves.</p>
            </div>
          </article>

          <!-- Item 8 -->
          <article class="menu-item-card">
            <img class="menu-item-img" src="https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=600&q=80" alt="Rosemary Lamb Chops">
            <div class="menu-item-body">
              <div class="menu-item-header">
                <h3 class="menu-item-title">Rosemary Lamb Chops</h3>
                <span class="menu-item-price">$24.50</span>
              </div>
              <span class="menu-item-tag">Grill</span>
              <p class="menu-item-desc">Char-seared lamb chops seasoned with wild mountain oregano and sea salt, accompanied by roasted garlic potatoes.</p>
            </div>
          </article>

          <!-- Item 9 -->
          <article class="menu-item-card">
            <img class="menu-item-img" src="https://images.unsplash.com/photo-1512058564366-18510be2db19?auto=format&fit=crop&w=600&q=80" alt="Saffron Vegetable Paella">
            <div class="menu-item-body">
              <div class="menu-item-header">
                <h3 class="menu-item-title">Saffron Harvest Risotto</h3>
                <span class="menu-item-price">$17.50</span>
              </div>
              <span class="menu-item-tag">Vegetarian</span>
              <p class="menu-item-desc">Creamy Arborio rice infused with Spanish saffron threads, roasted butternut squash, green peas, and parmesan crisp.</p>
            </div>
          </article>

          <!-- Item 10 -->
          <article class="menu-item-card">
            <img class="menu-item-img" src="https://images.unsplash.com/photo-1565299585323-38d6b0865b47?auto=format&fit=crop&w=600&q=80" alt="Crispy Falafel Wrap">
            <div class="menu-item-body">
              <div class="menu-item-header">
                <h3 class="menu-item-title">Crispy Herb Falafel Plate</h3>
                <span class="menu-item-price">$13.99</span>
              </div>
              <span class="menu-item-tag">Vegetarian</span>
              <p class="menu-item-desc">Golden-fried herb chickpea fritters served with pickled turnips, tabbouleh salad, warm flatbread, and tahini sauce.</p>
            </div>
          </article>

          <!-- Item 11 -->
          <article class="menu-item-card">
            <img class="menu-item-img" src="https://images.unsplash.com/photo-1519915028121-7d3463d20b13?auto=format&fit=crop&w=600&q=80" alt="Signature Lemon Tart">
            <div class="menu-item-body">
              <div class="menu-item-header">
                <h3 class="menu-item-title">Amalfi Lemon Tart</h3>
                <span class="menu-item-price">$8.50</span>
              </div>
              <span class="menu-item-tag">Dessert</span>
              <p class="menu-item-desc">Buttery shortbread pastry shell filled with silky house-made lemon curd and topped with lightly torched meringue.</p>
            </div>
          </article>

          <!-- Item 12 -->
          <article class="menu-item-card">
            <img class="menu-item-img" src="https://images.unsplash.com/photo-1571877227200-a0d98ea607e9?auto=format&fit=crop&w=600&q=80" alt="Honey Pistachio Baklava">
            <div class="menu-item-body">
              <div class="menu-item-header">
                <h3 class="menu-item-title">Honey Pistachio Baklava</h3>
                <span class="menu-item-price">$7.99</span>
              </div>
              <span class="menu-item-tag">Dessert</span>
              <p class="menu-item-desc">Crisp layers of golden phyllo pastry filled with crushed roasted pistachios and drizzled with orange-blossom honey.</p>
            </div>
          </article>
        </div>
      </section>

      <!-- ====================================================================
           PAGE 3: ADMINISTRATION PAGE (6 PEOPLE WITH PHOTOS & DESIGNATIONS)
           ==================================================================== -->
      <section id="administration" class="page-section" aria-label="Administration Page">
        <div class="section-banner">
          <h2>Leadership & Administration</h2>
          <p>Meet the dedicated culinary and hospitality professionals who lead Little Lemon every day.</p>
        </div>

        <div class="admin-grid">
          <!-- Person 1 -->
          <article class="admin-card">
            <img class="admin-photo" src="https://images.unsplash.com/photo-1583394293214-28ded15ee548?auto=format&fit=crop&w=400&q=80" alt="Mario Rossi">
            <h3 class="admin-name">Mario Rossi</h3>
            <p class="admin-role">Co-Founder & Executive Chef</p>
            <p class="admin-bio">Over 18 years of Mediterranean culinary expertise, crafting seasonal menus inspired by family recipes.</p>
          </article>

          <!-- Person 2 -->
          <article class="admin-card">
            <img class="admin-photo" src="https://images.unsplash.com/photo-1560250097-0b93528c311a?auto=format&fit=crop&w=400&q=80" alt="Adrian Vance">
            <h3 class="admin-name">Adrian Vance</h3>
            <p class="admin-role">Co-Founder & General Manager</p>
            <p class="admin-bio">Oversees restaurant operations, guest relations, and community partnerships to ensure memorable dining experiences.</p>
          </article>

          <!-- Person 3 -->
          <article class="admin-card">
            <img class="admin-photo" src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&w=400&q=80" alt="Elena Papadopoulos">
            <h3 class="admin-name">Elena Papadopoulos</h3>
            <p class="admin-role">Head Sous Chef</p>
            <p class="admin-bio">Leads kitchen line execution, local farm ingredient sourcing, and daily quality standards across every station.</p>
          </article>

          <!-- Person 4 -->
          <article class="admin-card">
            <img class="admin-photo" src="https://images.unsplash.com/photo-1580489944761-15a19d654956?auto=format&fit=crop&w=400&q=80" alt="Sofia Benitez">
            <h3 class="admin-name">Sofia Benitez</h3>
            <p class="admin-role">Executive Pastry Chef</p>
            <p class="admin-bio">Specializes in artisan breads, citrus tarts, and traditional Mediterranean confections baked fresh each morning.</p>
          </article>

          <!-- Person 5 -->
          <article class="admin-card">
            <img class="admin-photo" src="https://images.unsplash.com/photo-1519085360753-af0119f7cbe7?auto=format&fit=crop&w=400&q=80" alt="Marcus Sterling">
            <h3 class="admin-name">Marcus Sterling</h3>
            <p class="admin-role">Front-of-House Manager</p>
            <p class="admin-bio">Coordinates table reservations, private dining events, and hospitality training for our service staff.</p>
          </article>

          <!-- Person 6 -->
          <article class="admin-card">
            <img class="admin-photo" src="https://images.unsplash.com/photo-1594744803329-e58b31de8bf5?auto=format&fit=crop&w=400&q=80" alt="Nadia Al-Mansoor">
            <h3 class="admin-name">Nadia Al-Mansoor</h3>
            <p class="admin-role">Culinary Operations Director</p>
            <p class="admin-bio">Manages supply chain sustainability, vendor relationships, and health and safety excellence across the bistro.</p>
          </article>
        </div>
      </section>

      <!-- ====================================================================
           PAGE 4: CONTACT US PAGE (ADDRESS, PHONE, EMAIL & RESERVATION FORM)
           ==================================================================== -->
      <section id="contact" class="page-section" aria-label="Contact Us Page">
        <div class="section-banner">
          <h2>Contact Us & Table Reservations</h2>
          <p>Reach out to us directly or reserve your table online for an unforgettable dining experience.</p>
        </div>

        <div class="contact-grid">
          <!-- Left Column: Address, Phone & Email -->
          <div class="contact-details-card">
            <h3>Restaurant Information</h3>

            <div class="contact-info-block">
              <p class="contact-label">Restaurant Address</p>
              <p class="contact-value">
                Little Lemon Mediterranean Bistro<br>
                742 Olive Grove Avenue, Suite 120<br>
                Chicago, IL 60611
              </p>
            </div>

            <div class="contact-info-block">
              <p class="contact-label">Phone Number</p>
              <p class="contact-value">+1 (312) 555-0194</p>
            </div>

            <div class="contact-info-block">
              <p class="contact-label">E-Mail Address</p>
              <p class="contact-value">reservations@littlelemonbistro.com</p>
            </div>

            <div class="contact-info-block">
              <p class="contact-label">Dining Hours</p>
              <p class="contact-value">
                Mon - Fri: 2:00 PM – 10:00 PM<br>
                Saturday: 2:00 PM – 11:00 PM<br>
                Sunday: 2:00 PM – 9:00 PM
              </p>
            </div>
          </div>

          <!-- Right Column: Interactive Table Booking Form -->
          <div class="contact-form-card">
            <h3>Reserve a Table</h3>
            <form id="reservationForm">
              <div class="form-group">
                <label for="guestName">Full Name</label>
                <input type="text" id="guestName" class="form-control" placeholder="Enter your full name" required>
              </div>

              <div class="form-group">
                <label for="guestEmail">Email Address</label>
                <input type="email" id="guestEmail" class="form-control" placeholder="you@example.com" required>
              </div>

              <div class="form-group">
                <label for="guestDate">Preferred Date</label>
                <input type="date" id="guestDate" class="form-control" required>
              </div>

              <div class="form-group">
                <label for="guestCount">Number of Guests</label>
                <select id="guestCount" class="form-control">
                  <option value="2">2 Guests</option>
                  <option value="4">4 Guests</option>
                  <option value="6">6 Guests</option>
                  <option value="8">8+ Guests (Group Table)</option>
                </select>
              </div>

              <button type="submit" class="submit-btn">Confirm Reservation</button>
              <div id="formFeedback" class="form-feedback"></div>
            </form>
          </div>
        </div>
      </section>
    </main>

    <!-- ======================================================================
         FOOTER (Matches Sample Output: Boxed Mini Logo + Line + Designer Credit)
         ====================================================================== -->
    <footer class="site-footer">
      <div class="footer-top-row">
        <div class="footer-logo-box">
          <svg width="42" height="54" viewBox="0 0 80 100" aria-hidden="true">
            <path d="M40 20 C58 20, 68 38, 66 58 C64 76, 52 86, 42 90 C38 92, 34 90, 32 87 C18 79, 12 62, 14 44 C16 28, 26 20, 40 20 Z" fill="#B84A27"/>
            <path d="M41 19 C43 9, 55 5, 63 10 C57 17, 48 20, 41 19 Z" fill="#2C1D15"/>
          </svg>
        </div>
        <hr class="footer-divider">
      </div>
      <p class="footer-credit">
        Designed and Developed by <span>Nithish K V 26003181</span>
      </p>
    </footer>
  </div>

  <!-- ========================================================================
       VANILLA JAVASCRIPT FOR PAGE NAVIGATION & RESERVATION FEEDBACK
       ======================================================================== -->
  <script>
    document.addEventListener("DOMContentLoaded", function () {
      const navButtons = document.querySelectorAll(".nav-btn");
      const inlineLinks = document.querySelectorAll("[data-nav]");
      const sections = document.querySelectorAll(".page-section");

      function switchPage(targetId) {
        sections.forEach(function (sec) {
          sec.classList.toggle("active", sec.id === targetId);
        });

        navButtons.forEach(function (btn) {
          btn.classList.toggle("active", btn.getAttribute("data-target") === targetId);
        });

        window.scrollTo({ top: 0, behavior: "smooth" });
      }

      navButtons.forEach(function (btn) {
        btn.addEventListener("click", function () {
          switchPage(btn.getAttribute("data-target"));
        });
      });

      inlineLinks.forEach(function (link) {
        link.addEventListener("click", function () {
          switchPage(link.getAttribute("data-nav"));
        });
      });

      const reservationForm = document.getElementById("reservationForm");
      const formFeedback = document.getElementById("formFeedback");

      if (reservationForm) {
        reservationForm.addEventListener("submit", function (event) {
          event.preventDefault();
          const name = document.getElementById("guestName").value.trim();
          const date = document.getElementById("guestDate").value;
          const guests = document.getElementById("guestCount").value;

          formFeedback.textContent = "Thank you, " + name + "! Your table for " + guests + " guests on " + date + " has been requested.";
          formFeedback.style.display = "block";
          reservationForm.reset();
        });
      }
    });
  </script>
</body>
</html>

'''

## OUTPUT:

![alt text](image.png)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
