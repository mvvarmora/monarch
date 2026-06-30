================================================================================
  MONARCH - Men's Wear Brand Website
================================================================================

  Brand:  MONARCH
  Type:   Single-page static e-commerce frontend
  Stack:  HTML5 + CSS3 + Vanilla JS (zero dependencies)
  Deploy: Vercel / Netlify / GitHub Pages / any static host


================================================================================
  1. PROJECT STRUCTURE
================================================================================

  MONARCH/
  +-- index.html          Main (and only) file - contains HTML, CSS & JS
  +-- README.txt          This training document

  Everything is in one file. No build tools, no frameworks, no backend.


================================================================================
  2. TECH STACK (explained for newcomers)
================================================================================

  Technology       What it does
  ------------     --------------------------------------------
  HTML5            Structure - headings, paragraphs, images, buttons
  CSS3             Styling - colors, layout, fonts, animations
  JavaScript       Interactivity - cart counter, scroll animations, Quick Add
  Google Fonts     Playfair Display (headings), Inter (body text)
  Unsplash         Free stock images for product photos


================================================================================
  3. FILE BREAKDOWN - index.html
================================================================================

  Structure (top to bottom):

  +-- <head>              Meta tags, fonts, all CSS styles
  +-- Announcement bar    Top scrolling offer banner
  +-- Navbar              Logo, navigation links, cart icon
  +-- Hero section        Full-screen intro with CTA button
  +-- Marquee banner      Scrolling text bar (brand highlights)
  +-- New Arrivals        Product grid (4 items)
  +-- Featured Product    Large spotlight layout (1 product)
  +-- Tops section        Product grid (4 items)
  +-- Bottoms section     Product grid (3 items)
  +-- Outerwear section   Product grid (3 items)
  +-- Formal section      Product grid (3 items)
  +-- Stats row           Number counters (50K+, 100%, etc.)
  +-- Testimonials        Customer review cards
  +-- Newsletter          Email signup form
  +-- Instagram grid      4 image gallery
  +-- Footer              Social links + copyright
  +-- <script>            All JavaScript at bottom


================================================================================
  4. HOW EACH SECTION HELPS CUSTOMERS
================================================================================

  Every part of the MONARCH website is designed with a specific purpose - to
  guide, inform, or convert a visitor into a customer.

  #   Section              What it does                          How it helps the customer
  --  -------------------  ------------------------------------  --------------------------------------------
  1.  Announcement bar     Shows scrolling offers (free          Customers see deals instantly - builds
                           shipping, sale code, returns)         urgency & trust before they even scroll

  2.  Navbar               Logo, category links, search &        Lets customers navigate anywhere in one
                           cart icons                            click; cart shows item count so they
                                                                 never lose track

  3.  Hero section         Full-screen brand intro with          First impression - communicates the brand
                           "Explore" button                      vibe fast and gives a clear next step

  4.  Marquee banner       Scrolling text (Free Shipping,        Reinforces key selling points repeatedly;
                           Easy Returns, etc.)                   customers absorb benefits without reading

  5.  New Arrivals         Grid of latest products with          Customers want what's fresh - this section
                           badges                                makes discovery effortless

  6.  Featured Product     Large spotlight on one hero           Helps customers imagine owning a premium
                           item (leather jacket)                 piece; drives high-ticket sales

  7.  Tops / Bottoms /     Category grids with filters           Customers shop by need - no hunting through
      Outerwear / Formal                                         irrelevant items

  8.  Product cards        Image, name, price, color             Everything needed to decide is in one place;
                           swatches, size, Quick Add button      "Quick Add" means 1-click purchase

  9.  Color swatches       Small circles showing available       Customers visualize options without extra
                           colors                                clicks

  10. Size selector        S/M/L/XL or pant sizes                Reduces hesitation & future returns -
                                                                 customers pick the right fit instantly

  11. Badges               Labels: New, Best Seller,             Social proof - customers trust popular
                           Trending, Sold Out                    items and feel urgency on limited stock

  12. Discount pricing     Original price crossed out +          Customers see the saving clearly -
                           sale price                            triggers "deal" mentality

  13. Stats row            50K+ customers, 100% cotton,          Builds credibility - proof that others
                           15-day returns, 4.9 star              bought & loved it

  14. Testimonials         Real customer reviews with star       Removes doubt - customers trust other
                           ratings                               buyers more than brand claims

  15. Newsletter           Email signup with discount            Customers who aren't ready to buy stay
                           promise                               connected; brand gets remarketing access

  16. Instagram grid       4 tagged customer photos              Social proof through real people wearing
                                                                 the brand - inspires purchase

  17. Footer               Social links + copyright              Customers find your community - builds
                                                                 long-term brand loyalty

  18. Cart icon + counter  Shows number of items in cart         Customers always know their cart state -
                                                                 reduces abandonment

  19. Quick Add animation  Button changes to "Added" on          Instant feedback - customers feel the
                           click                                 action worked without page reload


================================================================================
  5. HOW TO EDIT
================================================================================

  5.1 Change the brand name

  Find "MONARCH" or "MONARCH" in the file. There are about 6 occurrences:
  - Logo in navbar
  - Hero heading
  - Featured heading
  - Newsletter heading
  - Footer

  5.2 Change colors

  The gold accent is #c0a060. To change it, find-and-replace all instances
  in the CSS (inside <style> tags).

  Main background:  #0a0a0a (near-black)
  Card background:  #111
  Text:             #f0f0f0 (off-white)

  5.3 Add / edit a product

  Each product is a .card block inside a .grid. Example:

  <div class="card">
    <div class="img-wrap">
      <img src="https://images.unsplash.com/photo-IMAGE-ID?w=600" alt="Product Name">
      <span class="badge">New</span>
      <button class="quick-add">Quick Add</button>
    </div>
    <div class="card-body">
      <h3>Product Title</h3>
      <div class="category">Category Name</div>
      <div class="price">
        <span class="orig">Rs 3,999</span>Rs 2,999
      </div>
      <div class="colors">
        <span style="background:#111;border-color:#333"></span>
        <span style="background:#fff;border-color:#555"></span>
      </div>
      <div class="size">
        <span>S</span><span>M</span><span>L</span>
      </div>
    </div>
  </div>

  To add a new product: Copy a .card block and paste it inside the .grid of
  your chosen section.

  5.4 Add / remove a section

  Each section follows this pattern:

  <section id="section-id">
    <div class="section-header">
      <div class="section-title">Title <span>Highlight</span></div>
      <div class="section-sub">Subtitle text</div>
    </div>
    <div class="grid">
      <!-- cards here -->
    </div>
  </section>

  To add a new section, copy the above block, change the id, title, and add
  products.

  5.5 Change images

  Replace the src URL on any <img> tag. Recommended free sources:
  - Unsplash:  https://images.unsplash.com/photo-XXXXX?w=600
  - Pexels / Pixabay - download and upload to a free image host

  5.6 Change prices

  Edit inside .price tags. Use <span class="orig"> for strikethrough original
  price (discount display).


================================================================================
  6. CSS CLASSES REFERENCE
================================================================================

  Class                   Purpose
  ----------------------  --------------------------------------------
  .announce               Top announcement bar
  .hero                   Full-screen hero section
  .card                   Individual product card
  .card .img-wrap         Image container with hover zoom
  .badge                  Label (New, Best Seller, Trending, Sold Out)
  .badge.sold             Sold out badge variant
  .quick-add              Button that appears on hover
  .colors span            Color swatch dot
  .size span              Size selector pill
  .featured               Two-column featured product layout
  .test-grid / .test-card Testimonial layout
  .stats                  Stats counter row
  .newsletter             Email signup section
  .insta-grid             Instagram gallery grid
  .visible                Applied by JS on scroll (triggers fade-in)


================================================================================
  7. JAVASCRIPT FEATURES
================================================================================

  Scroll reveal:
  Every <section> gets .visible class when it scrolls into view (triggers
  fade-up animation).

  Cart counter:
  Clicking any "Quick Add" button increments the cart badge number and briefly
  shows "Added" feedback.


================================================================================
  8. DEPLOY TO VERCEL (detailed)
================================================================================

  8.1 Via Browser (drag-and-drop):

  1. Go to https://vercel.com
  2. Click "Sign Up" (GitHub / GitLab / Email)
  3. Dashboard -> "Add New" -> "Project"
  4. Under "Import Git Repository" scroll down to "Deploy without Git"
  5. Click the folder icon or drag-and-drop your project folder
  6. Vercel auto-detects it as a Static project
  7. Click "Deploy"
  8. After about 10 seconds, you get a live URL like monarch-xxxxx.vercel.app

  8.2 Via CLI (PowerShell / Terminal):

  npm install -g vercel
  vercel login
  vercel

  Follow the prompts:
  - Set up and deploy -> Y
  - Which scope -> select your account
  - Link to existing project -> N
  - Project name -> monarch (or your choice)
  - Directory -> press Enter (current directory)
  - Override settings -> N
  -> Your site is live!

  8.3 To update after changes:

  vercel --prod


================================================================================
  9. HOW TO TEST LOCALLY
================================================================================

  Just double-click index.html - it opens directly in your browser. No server
  needed.

  For a better dev experience:

  - Using VS Code Live Server extension:
    Right-click index.html -> "Open with Live Server"

  - Or Python one-liner:
    python -m http.server 8080
    Then open http://localhost:8080


================================================================================
  10. COMMON TASKS
================================================================================

  "I want to add a new section"
    1. Find any existing section (starts with <section id="...">)
    2. Copy everything up to </section>
    3. Paste before the <footer> tag
    4. Change id, section-title, section-sub, and add product cards

  "I want to change the font"
    1. Go to the Google Fonts @import at the top of <style>
    2. Replace the font name(s)
    3. Update the font-family properties in CSS

  "I want to change the announcement message"
    Find <div class="announce"> and edit the text inside <marquee>.

  "I want to remove the cart / quick add"
    Delete the cart icon in the navbar and remove all button.quick-add elements
    from product cards.




================================================================================
  11. NOTES
================================================================================

  - Images are from Unsplash - they work as long as the CDN is up. For
    production, download them and host yourself.

  - Prices are in INR (Rs) - change the currency symbol if needed.

  - No backend - cart, newsletter, and "Pre-Order" are frontend-only demos.
    To make them functional, you would need a backend (Node.js, Python, etc.)
    or a service like Formspree for the newsletter.

  - Mobile responsive - tested down to 320px width.


================================================================================
  12. USEFUL LINKS
================================================================================

  Unsplash - Free images:        https://unsplash.com
  Vercel - Deployment:           https://vercel.com
  Google Fonts:                  https://fonts.google.com
  Coolors - Color palette gen:   https://coolors.co


================================================================================
  Last updated: June 2026
  Author:       MONARCH Development Team
================================================================================
