Debeatzgh Ultimate Ecosystem
    <style>
        :root {
            --yt-red: #FF0000;
            --spotify-green: #1DB954;
            --cyber-cyan: #00f2ff;
            --deep-pink: #FF1493;
            --bg-dark: #0d1117;
            --glass: rgba(15, 15, 15, 0.9);
        }

        body { 
            margin: 0; 
            font-family: 'Inter', system-ui, -apple-system, sans-serif; 
            background: var(--bg-dark); 
            color: white;
            overflow-x: hidden;
        }

        /* --- GLOBAL TOP BANNER SYSTEM --- */
        .master-banner-container {
            position: fixed;
            bottom: 55px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 10000;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
        }

        .floating-banner {
            width: 350px;
            height: 32px;
            background: var(--glass);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 50px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 6px 0 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
            transition: 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        /* --- THEMES --- */
        .banner-productivity { border-color: var(--deep-pink); box-shadow: 0 0 15px rgba(255, 20, 147, 0.3); }
        .banner-entertainment { border-color: var(--yt-red); box-shadow: 0 0 15px rgba(255, 0, 0, 0.3); }
        .banner-ui { border-color: var(--cyber-cyan); box-shadow: 0 0 15px rgba(0, 242, 255, 0.3); }

        .banner-text-slider {
            flex: 1;
            height: 20px;
            overflow: hidden;
            margin-right: 10px;
        }

        .slide-inner {
            display: flex;
            flex-direction: column;
            animation: verticalSlide 6s infinite;
        }

        .slide-inner span {
            height: 20px;
            font-size: 0.75rem;
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 8px;
            white-space: nowrap;
        }

        @keyframes verticalSlide {
            0%, 25% { transform: translateY(0); }
            33%, 58% { transform: translateY(-20px); }
            66%, 91% { transform: translateY(-40px); }
            100% { transform: translateY(0); }
        }

        /* --- BUTTONS --- */
        .action-btn {
            padding: 8px 18px;
            border-radius: 50px;
            border: none;
            color: white;
            font-weight: 700;
            font-size: 0.7rem;
            cursor: pointer;
            text-transform: uppercase;
        }

        /* --- IFRAME OVERLAY --- */
        #master-overlay {
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.97);
            z-index: 20000;
            display: none;
            flex-direction: column;
        }

        .overlay-header {
            height: 60px;
            padding: 0 20px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: #111;
            border-bottom: 2px solid #333;
        }

        #master-frame { width: 100%; flex-grow: 1; border: none; background: white; }

        /* --- SMART TOGGLE DOCK --- */
        .mode-dock {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: var(--glass);
            padding: 8px;
            border-radius: 20px;
            display: flex;
            gap: 10px;
            border: 1px solid rgba(255,255,255,0.1);
            z-index: 9999;
        }

        .dock-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            cursor: pointer;
            transition: 0.3s;
        }

        .dot-pink { background: var(--deep-pink); }
        .dot-red { background: var(--yt-red); }
        .dot-cyan { background: var(--cyber-cyan); }
        .dock-dot:hover { transform: scale(1.4); }

    </style>



    <div class="master-banner-container">
        
        <div id="banner-prod" class="floating-banner banner-productivity">
            <div class="banner-text-slider">
                <div class="slide-inner">
                    <span style="color: var(--deep-pink);">🚀 Lifestyle Productivity</span>
                    <span style="color: var(--deep-pink);">💡 Tools & Ideas</span>
                    <span style="color: var(--deep-pink);">📈 All in one place!</span>
                </div>
            </div>
            <button class="action-btn" style="background: var(--deep-pink);" onclick="launch('https://debeatzgh.wordpress.com/paid-partnership-programs/', 'Productivity Hub')">Open Hub</button>
        </div>

        <div id="banner-ent" class="floating-banner banner-entertainment" style="display: none;">
            <div class="banner-text-slider">
                <div class="slide-inner">
                    <span style="color: var(--yt-red);">🎬 Productivity tools And Ai hub</span>
                    <span style="color: var(--yt-red);">🎵 Stream Playlists</span>
                    <span style="color: var(--yt-red);">🔴 Live Updates</span>
                </div>
            </div>
            <button class="action-btn" style="background: var(--yt-red);" onclick="launch('https://debeatzgh.wordpress.com/paid-partnership-programs/', 'productivity hub')">Watch</button>
        </div>

        <div id="banner-ui" class="floating-banner banner-ui" style="display: none;">
            <div class="banner-text-slider">
                <div class="slide-inner">
                    <span style="color: var(--cyber-cyan);">🖥️ Browse UI & Interfaces</span>
                    <span style="color: var(--cyber-cyan);">🎨 Modern Styling</span>
                    <span style="color: var(--cyber-cyan);">📂 Design Systems</span>
                </div>
            </div>
            <button class="action-btn" style="background: var(--cyber-cyan); color: #000;" onclick="launch('https://debeatzgh1.github.io/me-/', 'UI Portfolio')">Explore</button>
        </div>

    </div>

    <div id="master-overlay">
        <div class="overlay-header" id="overlay-header-bar">
            <span id="overlay-title" style="font-weight: bold; text-transform: uppercase; font-size: 0.8rem;">Resource View</span>
            <div style="display:flex; gap: 10px;">
                <button onclick="closeOverlay()" style="background: #444; color: white; border: none; padding: 6px 15px; border-radius: 4px; cursor: pointer;">Close</button>
            </div>
        </div>
        <iframe id="master-frame" src=""></iframe>
    </div>

    <div class="mode-dock">
        <div class="dock-dot dot-pink" title="Productivity Mode" onclick="switchMode('prod')"></div>
        <div class="dock-dot dot-red" title="Entertainment Mode" onclick="switchMode('ent')"></div>
        <div class="dock-dot dot-cyan" title="UI/UX Mode" onclick="switchMode('ui')"></div>
    </div>

    <script>
        const banners = {
            prod: document.getElementById('banner-prod'),
            ent: document.getElementById('banner-ent'),
            ui: document.getElementById('banner-ui')
        };

        const overlay = document.getElementById('master-overlay');
        const frame = document.getElementById('master-frame');
        const header = document.getElementById('overlay-header-bar');

        // Switch Banner Modes
        function switchMode(mode) {
            Object.values(banners).forEach(b => b.style.display = 'none');
            banners[mode].style.display = 'flex';
            // Save preference
            localStorage.setItem('master-mode', mode);
        }

        // Launch Iframe
        function launch(url, title) {
            document.getElementById('overlay-title').innerText = title;
            frame.src = url;
            overlay.style.display = 'flex';
            document.body.style.overflow = 'hidden';

            // Change header color based on active mode
            const activeMode = localStorage.getItem('master-mode');
            const colors = { prod: '#FF1493', ent: '#FF0000', ui: '#00f2ff' };
            header.style.borderBottomColor = colors[activeMode];
        }

        function closeOverlay() {
            overlay.style.display = 'none';
            frame.src = '';
            document.body.style.overflow = 'auto';
        }

        // Load saved mode or default to prod
        window.onload = () => {
            const saved = localStorage.getItem('master-mode') || 'prod';
            switchMode(saved);
        };
    </script>


# 📦 Floating Dock + Smart Iframe Modal

![Thumbnail](https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/amodernminimallayoutwithafloatingdockofcolorfulroundicons28patreonbloggergithub29ontherightsideofacleanwebpagemockup6676994054500999142.jpg)

A modern **floating dock with smart iframe modal** built for **bloggers, creators, and entrepreneurs**.  
This script allows you to showcase multiple links (Patreon, Blog, GitHub, etc.) inside a clean **expandable dock**,  
and each link opens in a **responsive modal iframe** without leaving your page.  

👉 **Perfect for Blogger, WordPress, or any HTML website.**

---

## 🌍 Live Preview  
🔗 [View Script in Action](https://beatzde4.blogspot.com/2025/08/introducing-floating-dock-with-smart.html)

---

## ✨ Features
- 🖱️ Expandable **floating dock** with icons & tooltips  
- 📑 Clean **modal iframe preview** (no page reloads)  
- 🎨 Modern CSS with animations and soft shadows  
- 📱 Fully responsive & mobile-friendly  
- 🔧 Easy to integrate into **Blogger, WordPress, or static HTML**  
- ⚡ Fast, lightweight, and customizable  

---

## 📥 Installation & Usage

1. **Copy the HTML code** from this repository.  
2. Paste it into your Blogger **HTML/JavaScript widget** or your site’s `<body>`.  
3. Update the links inside the dock (`Patreon`, `Blog`, `GitHub`) with your own URLs.  
4. Add the provided CSS and JavaScript sections (included in this repo) to your template or inside `<style>` and `<script>` tags.  

---

## 🛠 Example Dock Links
- Patreon Collections  
- Blog (Blogger Demo)  
- GitHub Repository  

Each link opens in a **modal iframe**, keeping users engaged on your site.  

---

## 📌 Use Cases
- 🎤 Creators showcasing Patreon or Gumroad collections  
- 📚 Bloggers embedding resource hubs  
- 👨‍💻 Developers linking project previews + GitHub repos  
- 💼 Entrepreneurs highlighting products/services without redirecting traffic  

---

## 🤝 Contributing
Feel free to fork this repo and make improvements!  
- Submit a pull request with your changes.  
- Report issues or suggestions in the **Issues** tab.  

---

## 📜 License
This project is licensed under the **MIT License** — free to use and modify.  

## [View Repo](https://github.com/debeatzgh1/-Floating-Dock-Smart-Iframe-Modal)
---
<!-- Floating Docs Carousel Widget -->
<style>
  /* Floating Container */
  #docs-carousel {
    position: fixed;
    top: 20px;
    right: 20px;
    width: 340px;
    max-height: 90vh;
    background: #fff;
    border-radius: 16px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
    overflow: hidden;
    z-index: 9999;
    font-family: 'Segoe UI', sans-serif;
    animation: slideIn 0.8s ease-out;
  }

  @keyframes slideIn {
    from { transform: translateY(-50px); opacity: 0; }
    to { transform: translateY(0); opacity: 1; }
  }

  /* Carousel */
  .carousel-track {
    display: flex;
    transition: transform 0.5s ease-in-out;
  }

  .carousel-item {
    min-width: 100%;
    flex: 1 0 100%;
    text-align: center;
    padding: 10px;
  }

  .carousel-item img {
    width: 100%;
    height: 170px;
    object-fit: cover;
    border-radius: 12px;
    margin-bottom: 10px;
  }

  .carousel-item h3 {
    font-size: 16px;
    margin: 6px 0;
    color: #222;
  }

  .carousel-item p {
    font-size: 13px;
    color: #555;
    margin-bottom: 10px;
  }

  /* CTA Button */
  .cta-btn {
    display: inline-block;
    padding: 8px 14px;
    background: #16a34a;
    color: white;
    font-size: 13px;
    border-radius: 8px;
    text-decoration: none;
    transition: background 0.3s;
  }
  .cta-btn:hover {
    background: #15803d;
  }

  /* Controls */
  .carousel-controls {
    display: flex;
    justify-content: space-between;
    padding: 6px 12px;
  }

  .control-btn {
    background: #f3f4f6;
    border: none;
    padding: 6px 10px;
    border-radius: 50%;
    cursor: pointer;
    font-size: 14px;
    transition: background 0.3s;
  }
  .control-btn:hover {
    background: #e5e7eb;
  }

  /* Iframe modal */
  #iframe-modal {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    background: rgba(0,0,0,0.7);
    display: none;
    justify-content: center;
    align-items: center;
    z-index: 10000;
  }
  #iframe-modal iframe {
    width: 90%;
    height: 85%;
    border: none;
    border-radius: 12px;
    background: white;
  }
  #iframe-modal .close-btn {
    position: absolute;
    top: 20px; right: 30px;
    background: #ef4444;
    color: white;
    border: none;
    padding: 10px 14px;
    font-size: 14px;
    border-radius: 6px;
    cursor: pointer;
  }
</style>

<div id="docs-carousel">
  <div class="carousel-track">
    <!-- Item 1 -->
    <div class="carousel-item">
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/createatoolthatgeneratesiframeorcard-styleembedsforindividualbloggerpostscompletewiththumbnailtitleandreadmorebuttonforcross-blogpromotion754077096311972631.jpg" alt="Doc 1">
      <h3>Google Doc 1</h3>
      <p>Interactive document with detailed insights.</p>
      <a href="#" class="cta-btn" onclick="openIframe('https://docs.google.com/document/d/1-SLDt3imfmSn3bIldw_PkzJyhlunxQGE/preview')">Open in Frame</a>
    </div>
    <!-- Item 2 -->
    <div class="carousel-item">
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/createamodernandcleanthumbnailforawebdevelopmentproducttitledmodernhomepagestylingtemplatewithtailwindcss3420170625469385526.jpg" alt="Doc 2">
      <h3>Google Doc 2</h3>
      <p>Well-structured guide for projects and workflows.</p>
      <a href="#" class="cta-btn" onclick="openIframe('https://docs.google.com/document/d/1bEOxMCEmWALqqB0PUtaUxjA1-Wevdy1o/preview')">Open in Frame</a>
    </div>
    <!-- Item 3 -->
    <div class="carousel-item">
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/createacleanandmodernflat-stylethumbnailforaweb-basedtoolcalledhtmlpagegeneratorforblogger322282329178022614.jpg" alt="Doc 3">
      <h3>Google Doc 3</h3>
      <p>Compact strategy document with tips and ideas.</p>
      <a href="#" class="cta-btn" onclick="openIframe('https://docs.google.com/document/d/1s4xI5Fk2ZkGVZX0_NtTVHP0foeqs2re0/preview')">Open in Frame</a>
    </div>
    <!-- Item 4 -->
    <div class="carousel-item">
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/minimalistbusinessiconthemealaptopwithdollarsignsorgrowtharrows4197483127374475983.jpg" alt="Doc 4">
      <h3>Google Doc 4</h3>
      <p>Business-focused doc with monetization strategies.</p>
      <a href="#" class="cta-btn" onclick="openIframe('https://docs.google.com/document/d/1aBCDE12345abcdef/preview')">Open in Frame</a>
    </div>
    <!-- Item 5 -->
    <div class="carousel-item">
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/graphic-of-a-dollar-sign-surrounded-by-arrows-representing-the-flow-of-money-business-investment-and-cash-flow-management-free-vector526.jpg" alt="Doc 5">
      <h3>Google Doc 5</h3>
      <p>Insights into business investment & cash flow.</p>
      <a href="#" class="cta-btn" onclick="openIframe('https://docs.google.com/document/d/1fGHIJ67890klmnop/preview')">Open in Frame</a>
    </div>
    <!-- Item 6 -->
    <div class="carousel-item">
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/designamodernminimalisticdesignfeaturinganai-themedicon28likeabraincircuitorrobot29overlaidwithdebeatzgh.jpg" alt="Doc 6">
      <h3>Google Doc 6</h3>
      <p>AI-themed strategies and digital workflow guide.</p>
      <a href="#" class="cta-btn" onclick="openIframe('https://docs.google.com/document/d/1opQRST23456uvwxy/preview')">Open in Frame</a>
    </div>
    <!-- Item 7 -->
    <div class="carousel-item">
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/minimalistbusinessiconthemealaptopwithdollarsignsorgrowtharrows4197483127374475983.jpg" alt="Doc 7">
      <h3>Google Doc 7</h3>
      <p>Comprehensive digital marketing playbook.</p>
      <a href="#" class="cta-btn" onclick="openIframe('https://docs.google.com/document/d/1XYZABC98765lmnop/preview')">Open in Frame</a>
    </div>
    <!-- Item 8 -->
    <div class="carousel-item">
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/amodernminimallayoutwithafloatingdockofcolorfulroundicons28patreonbloggergithub29ontherightsideofacleanwebpagemockup6676994054500999142.jpg" alt="Doc 8">
      <h3>Google Doc 8</h3>
      <p>Creative floating dock styles for web projects.</p>
      <a href="#" class="cta-btn" onclick="openIframe('https://docs.google.com/document/d/1LMNOP54321qrstuv/preview')">Open in Frame</a>
    </div>
  </div>
  <div class="carousel-controls">
    <button class="control-btn" onclick="moveSlide(-1)">❮</button>
    <button class="control-btn" onclick="moveSlide(1)">❯</button>
  </div>
</div>

<!-- Iframe Modal -->
<div id="iframe-modal">
  <button class="close-btn" onclick="closeIframe()">✕ Close</button>
  <iframe src=""></iframe>
</div>

<script>
  let currentIndex = 0;
  const track = document.querySelector('.carousel-track');
  const items = document.querySelectorAll('.carousel-item');

  function moveSlide(dir) {
    currentIndex = (currentIndex + dir + items.length) % items.length;
    track.style.transform = `translateX(-${currentIndex * 100}%)`;
  }

  function openIframe(url) {
    document.querySelector('#iframe-modal iframe').src = url;
    document.getElementById('iframe-modal').style.display = 'flex';
  }

  function closeIframe() {
    document.getElementById('iframe-modal').style.display = 'none';
    document.querySelector('#iframe-modal iframe').src = '';
  }
</script>
