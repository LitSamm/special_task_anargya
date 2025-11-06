<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const cars = [
	{
		name: 'MARK 2.0',
		desc:
			'More stable handling and suspension, better ergonomics and a longer design for drivers >185 cm.',
		link: 'https://arek.its.ac.id/anargya/',
		badge: 'Legacy',
		img: '/images/mark20%20(1).png',
	},
	{
		name: 'MARK 3.0',
		desc:
			'Better frame and accumulator, ready for international events with a commitment to quality.',
		link: 'https://arek.its.ac.id/anargya/',
		badge: 'Latest',
		img: '/images/mark30_new.png',
	},
]

const news = [
	{
		title:
			'ITS succeeds in Becoming Champion in The National Electric Motorcycle Event',
		title2: 'For many times, Institut Teknologi Sepuluh Nopember (ITS) again obtained achievements in prestigious national events. Through the innovation of converting fuel oil (BBM) motors to electric motors, ITS through the Anargya team won first place in the PLN Innovation & Competition in Electricity (ICE) 2022 which was held in Jiexpo Kemayoran, Jakarta on the last 20th October.',
		from: 'ITS',
    img: '/images/Rectangle 38.png',
	},
	{
		title:
			'Anargya Carves Achievements at the Jakarta 2022 Formula-E Event',
		title2: 'Institut Teknologi Sepuluh Nopember (ITS) electric car research team, Anargya, conducted another electric vehicle design competition. Innovating an electric vehicle called the Faratz EV, the ITS Anargya Team won the runner-up title in the competition held at the Formula-E Jakarta 2022 event.',
		from: 'ITS',
    img: '/images/Jakarta 2022.png',
	},
	{
		title:
			'Anargya Team Achieved Award at The Student Formula Japan 2019',
		from: 'For many times, Institut Teknologi Sepuluh Nopember (ITS) again obtained achievements in prestigious national events. Through the innovation of converting fuel oil (BBM) motors to electric motors, ITS through the Anargya team won first place in the PLN Innovation & Competition in Electricity (ICE) 2022 which was held in Jiexpo Kemayoran, Jakarta on the last 20th October.',
		from: 'ITS',
    img: '/images/Rectangle 40.png',
	},
]
const backgroundImages = ref([
  '/images/anargya.png', 
  '/images/Tim-Anargya-ITS.jpeg',
  '/images/tim-anargya-its.jpg', 
]);
const currentBgIndex = ref(0);
let bgTimer;

const currentBackgroundImageStyle = computed(() => {
  const imageUrl = backgroundImages.value[currentBgIndex.value];
  let gradient;

  if (isLight.value) {
    gradient = 'linear-gradient(135deg, hsla(160, 100%, 95%, 0.7), rgba(255, 255, 255, 0.9) 70%)';
  } else {
    gradient = 'linear-gradient(135deg, hsla(160, 100%, 37%, 0.7), rgba(11, 11, 16, 0.9) 70%)';
  }

  return {
    backgroundImage: `${gradient}, url(${imageUrl})`
  };
});

const animateCountUp = (el, target, duration) => {
  let startTimestamp = null;
  const step = (timestamp) => {
    if (!startTimestamp) startTimestamp = timestamp;
    const progress = Math.min((timestamp - startTimestamp) / duration, 1);
    el.innerText = Math.floor(progress * target);
    if (progress < 1) {
      window.requestAnimationFrame(step);
    }
  };
  window.requestAnimationFrame(step);
};

const animateTextScramble = (el, duration) => {
  const originalText = el.getAttribute('data-value');
  const chars = 'ABCDEFGHIJKLMN0123456789@#$%&';
  let frame = 0;
  const frameRate = 50; 
  const totalFrames = duration / frameRate;
  
  el.classList.add('is-scrambling'); 

  const scrambleInterval = setInterval(() => {
    frame++;
    const progress = frame / totalFrames;
    
    let displayText = '';
    for (let i = 0; i < originalText.length; i++) {
      if (progress > (i / originalText.length) * Math.random() * 0.9 + 0.1) {
        displayText += originalText[i];
      } else {
        displayText += chars[Math.floor(Math.random() * chars.length)];
      }
    }
    el.innerText = displayText;

    if (frame >= totalFrames) {
      clearInterval(scrambleInterval);
      el.innerText = originalText; 
      el.classList.remove('is-scrambling'); 
    }
  }, frameRate);
};

onMounted(() => {
  const stat2018 = document.getElementById('stat-2018');
  const statEV = document.getElementById('stat-ev');
  const statITS = document.getElementById('stat-its');

  // Observer ini akan mengamati elemen-elemen stat
  const statObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        const el = entry.target;
        
        if (el.id === 'stat-2018') {
          animateCountUp(el, 2018, 1500); 
        }
        if (el.id === 'stat-ev') {
          animateTextScramble(el, 1000); 
        }
        if (el.id === 'stat-its') {
          setTimeout(() => {
            animateTextScramble(el, 1000); 
          }, 200); // Jeda 200ms
        }
        
        statObserver.unobserve(el); 
      }
    });
  }, { 
    threshold: 0.8 
  }); 


  if (stat2018) statObserver.observe(stat2018);
  if (statEV) statObserver.observe(statEV);
  if (statITS) statObserver.observe(statITS);
});

function changeBackground() {
  currentBgIndex.value = (currentBgIndex.value + 1) % backgroundImages.value.length;
}

onMounted(() => {
  bgTimer = setInterval(changeBackground, 5000); 
});

onUnmounted(() => {
  clearInterval(bgTimer);
});

onMounted(() => {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible');
        observer.unobserve(entry.target);
      }
    });
  }, {
    threshold: 0.1 
  });

  const sectionsToAnimate = document.querySelectorAll('.section, .site-footer');
  
  sectionsToAnimate.forEach(section => {
    observer.observe(section);
  });
});

// Interaktivitas ringan
const isLight = ref(false)
const carFilter = ref('All')
const expandedNews = ref(null)

const filteredCars = computed(() => {
	if (carFilter.value === 'All') return cars
	return cars.filter((c) => c.badge === carFilter.value)
})


const scrolled = ref(false)
function handleScroll() {
	scrolled.value = window.scrollY > 8
}
onMounted(() => {
	window.addEventListener('scroll', handleScroll, { passive: true })
	handleScroll()
})
onUnmounted(() => {
	window.removeEventListener('scroll', handleScroll)
})

// Testimonials auto slider
const testimonials = [
	{
		quote:
			"I am proud of the work of the youth nations, particularly students... for initiating and supporting low-emission transportation.",
		name: 'Dr. (H.C.) Budi Karya Sumadi',
		title: 'Minister of Transportation',
    subtitle: 'DURING SRE ITS x ANARGYA',
    img: '/images/Ellipse 8.png' 
	},
	{
		quote:
			"We, the government, strongly support the use of electric vehicles that are in line with current tourism trends.",
		name: 'Dr. H. Sandiaga Salahuddin Uno BBA MBA',
		title: 'Minister of Tourism and Creative Economy',
    subtitle: 'DURING SRE ITS x ANARGYA',
    img: '/images/Ellipse 9.png' 
	},
]
const tIndex = ref(0)
let tTimer
onMounted(() => {
	timerStart()
})
onUnmounted(() => {
	clearInterval(tTimer)
})
function timerStart() {
	clearInterval(tTimer)
	tTimer = setInterval(() => {
		tIndex.value = (tIndex.value + 1) % testimonials.length
	}, 5000)
}
</script>

<template>
    <section class="page" :class="{ light: isLight }">
		<header class="nav" :class="{ scrolled: scrolled }">
			<a class="brand" href="#">
				<img src="/images/Anargya%20Blacks.png" alt="Anargya ITS EV Team" class="brand-logo" />
				<span class="sr-only">Anargya</span>
			</a>
            <nav class="nav-links">
				<a href="#about">About</a>
				<a href="#cars">Cars</a>
				<a href="#partners">Partners</a>
				<a href="#news">News</a>
				<a href="#contact">Contact</a>
                <button class="toggle" @click="isLight = !isLight" :aria-pressed="isLight.toString()">
                    {{ isLight ? 'Light' : 'Dark' }}
                </button>
			</nav>
		</header>

		<section class="hero" :style="currentBackgroundImageStyle">
			<div class="hero-content">
				<h1>Ride The Infinity</h1>
				<p>Anargya ITS EV Team — electric formula innovators from Surabaya.</p>
				<div class="hero-cta">
					<a class="btn primary" href="https://arek.its.ac.id/anargya/" target="_blank" rel="noopener">Support Us</a>
					<a class="btn ghost" href="#cars">See Our Car</a>
				</div>
			</div>
		</section>

		<section id="about" class="section">
			<h2 class="section-title">About Anargya</h2>
			<p class="section-text center">
				We are a team from Institut Teknologi Sepuluh Nopember which was established on September 2018. Focusing on researching and developing Electric vehicles and competing in Formula Student Competitions.
			</p>
			<div class="team-grid">
				<div class="stat">
					<strong id="stat-2018" data-value="2018">0</strong>
					<span>Berdiri Sejak</span>
				</div>
				<div class="stat">
					<strong id="stat-ev" data-value="EV">EV</strong>
					<span>Formula Car</span>
				</div>
				<div class="stat">
					<strong id="stat-its" data-value="ITS">ITS</strong>
					<span>Research Team</span>
				</div>
			</div>
      
      <div class="team-intro">
        <h2 class="section-title team-title">The Team</h2> 
        <p class="section-text center">
        Our team consists of ITS students from diverse STEM and Humanities majors.
        </p>
      </div>
			<div class="team-grid">
        <a href="https://arek.its.ac.id/anargya/about-team.html" class="team-card" target="_blank" rel="noopener">
          <div class="team-card-image-wrapper">
            <img src="/images/mechanical.png" alt="Mechanical" />
            <span class="team-card-overlay-title">MECHANICAL</span> 
          </div>
        </a>
        <a href="https://arek.its.ac.id/anargya/about-team.html" class="team-card" target="_blank" rel="noopener">
          <div class="team-card-image-wrapper">
            <img src="/images/non-technical.png" alt="Non-Technical" />
            <span class="team-card-overlay-title">NON-TECHNICAL</span> 
          </div>
        </a>
        <a href="https://arek.its.ac.id/anargya/about-team.html" class="team-card" target="_blank" rel="noopener">
          <div class="team-card-image-wrapper">
            <img src="/images/electricals_new.png" alt="Electrical" />
            <span class="team-card-overlay-title">ELECTRICAL</span> 
          </div>
        </a>
			</div>
		</section>
        <section id="cars" class="section">
			<h2 class="section-title">Our Cars</h2>
            <div class="tabs" role="tablist">
                <button class="tab" :class="{ active: carFilter==='All' }" @click="carFilter='All'" role="tab">All</button>
                <button class="tab" :class="{ active: carFilter==='Latest' }" @click="carFilter='Latest'" role="tab">Latest</button>
                <button class="tab" :class="{ active: carFilter==='Legacy' }" @click="carFilter='Legacy'" role="tab">Legacy</button>
            </div>
			<div class="cards">
				<article v-for="car in filteredCars" :key="car.name" class="card">
					<img v-if="car.img" :src="car.img" :alt="car.name" class="car-img" />
					<div class="card-badge">{{ car.badge }}</div>
					<h3 class="card-title">{{ car.name }}</h3>
					<p class="card-desc">{{ car.desc }}</p>
					<a class="btn small" :href="car.link" target="_blank" rel="noopener">Learn More</a>
				</article>
			</div>
		</section>

		<section id="partners" class="section muted">
			<h2 class="section-title">Our Partners</h2>
			<div class="logo-slider" aria-label="partners logos">
				<div class="logo-track">
					<img class="logo" src="/images/pp.png" alt="PP" />
					<img class="logo" src="/images/posindonesia.png" alt="Pos Indonesia" />
					<img class="logo" src="/images/plnnusantarapower.png" alt="PLN Nusantara Power" />
					<img class="logo" src="/images/petrokimia.png" alt="Petrokimia" />
					<img class="logo" src="/images/pertaminadrilling.png" alt="Pertamina Drilling" />
					<img class="logo" src="/images/lintasarta.png" alt="Lintasarta" />
					<img class="logo" src="/images/telkominfra.png" alt="Telkom Infra" />
					<img class="logo" src="/images/erigo.png" alt="Erigo" />
					<img class="logo" src="/images/ikomaits.png" alt="IKOMA ITS" />
					<!-- duplicate for seamless loop -->
					<img class="logo" src="/images/pp.png" alt="PP" aria-hidden="true" />
					<img class="logo" src="/images/posindonesia.png" alt="Pos Indonesia" aria-hidden="true" />
					<img class="logo" src="/images/plnnusantarapower.png" alt="PLN Nusantara Power" aria-hidden="true" />
					<img class="logo" src="/images/petrokimia.png" alt="Petrokimia" aria-hidden="true" />
					<img class="logo" src="/images/pertaminadrilling.png" alt="Pertamina Drilling" aria-hidden="true" />
					<img class="logo" src="/images/lintasarta.png" alt="Lintasarta" aria-hidden="true" />
					<img class="logo" src="/images/telkominfra.png" alt="Telkom Infra" aria-hidden="true" />
					<img class="logo" src="/images/erigo.png" alt="Erigo" aria-hidden="true" />
					<img class="logo" src="/images/ikomaits.png" alt="IKOMA ITS" aria-hidden="true" />
				</div>
			</div>
		</section>

		<section id="news" class="section">
			<h2 class="section-title">News & Achievements</h2>
            <ul class="news">
                <li v-for="(n, i) in news" :key="i" class="news-item" @click="expandedNews = expandedNews===i ? null : i" :aria-expanded="(expandedNews===i).toString()">
                    <img class="news-thumb" :src="n.img" :alt="n.title" />
                    <div class="news-wrap">
                        <p class="news-title">{{ n.title }}</p>
                        <span class="news-from">{{ n.from }}</span>
                        <div v-if="expandedNews===i" class="news-extra">
                            <a class="btn small ghost" href="https://arek.its.ac.id/anargya/article.html" target="_blank" rel="noopener">Baca selengkapnya</a>
                        </div>
                    </div>
                </li>
            </ul>
			<p class="section-text center">
        <br>Anargya’s achievements have varied from national to international.
			</p>
		</section>

    <section id="testimonials" class="section">
      <h2 class="section-title">What They Said</h2>
      
      <div class="testimonial-grid">
        <article v-for="(t, i) in testimonials" :key="i" class="testimonial-card">
          <div class="quote-icon">"</div>
          <p class="t-quote">“{{ t.quote }}”</p>
          
          <div class="author-info">
            <img :src="t.img" :alt="t.name" class="author-img" />
            <div class="author-text">
              <p class="t-name">{{ t.name }}</p>
              <p class="t-title">{{ t.title }}</p>
              <p class="t-subtitle">{{ t.subtitle }}</p>
            </div>
          </div>

        </article>
      </div>
      
    </section>

		<section id="support" class="section support-section">
			<h2 class="section-title">SUPPORT US!</h2>
			<div class="support">
				<img src="/images/QR code.png" alt="Support QR" class="qr" />
				<div class="support-cta">
					<p class="section-text">
            Kindly support our team by scanning this code or click on the barcode and fill the form.
            You can also do it directly by transferring through Bank Mandiri.
          </p>
          <p class="bank-info">
            Bank Mandiri: 1760004166797<br>
            (Yosefine Alicia Hari)
          </p>
					<a class="btn primary" href="https://arek.its.ac.id/anargya/" target="_blank" rel="noopener">Donate / Support</a>
				</div>
			</div>
		</section>
	</section>

  <footer class="site-footer">
      <div class="footer-grid">
        
        <div class="footer-column">
          <a class="brand" href="#">Anargya</a>
          <p>
            Anargya Electric Vehicle team from Institut Teknologi Sepuluh Nopember (ITS) Surabaya.
          </p>
          <h4>FOLLOW US</h4>
          <div class="social-links">
            <a href="#" aria-label="TikTok"><img src="/images/tiktok.png" alt="TikTok"></a>
            <a href="#" aria-label="Instagram"><img src="/images/instagram.png" alt="Instagram"></a>
            <a href="#" aria-label="Facebook"><img src="/images/facebook.png" alt="Facebook"></a>
            <a href="#" aria-label="YouTube"><img src="/images/youtube.png" alt="YouTube"></a>
            <a href="#" aria-label="LinkedIn"><img src="/images/linkedin.png" alt="LinkedIn"></a>
          </div>
        </div>

        <div class="footer-column">
          <h4>CONTACTS</h4>
          <a href="mailto:anargya@its.ac.id">anargya@its.ac.id</a>
          <a href="tel:+6285960194414">+62 85 9601 94414</a>
          <p>
            Anargya ITS Team Office and Workshop<br>
            Gedung Riset Mobil Listrik ITS,<br>
            Jl. Teknik Sipil No.2, Keputih, Sukolilo, Surabaya, Jawa Timur 60111
          </p>
          <a href="https://maps.app.goo.gl/abcdefg" class="map-link" target="_blank" rel="noopener">
            SEE ON MAP
          </a>
        </div>

        <div class="footer-column">
          <h4>ABOUT US</h4>
          <p>
            Established in September 2018, Anargya Electric Vehicle team is a student research team based in Indonesia, Sepuluh Nopember Institute of Technology Surabaya.
          </p>
          <a href="#about">Learn More</a>
          <a href="#cars">Our Cars</a>
          <a href="#news">Our News</a>
        </div>

      </div>
      <div class="footer-bottom-bar">
        <p>© {{ new Date().getFullYear() }} Anargya ITS EV Team</p>
      </div>
    </footer>
</template>

<style scoped>
/* TOKENS */
:root {
	--bg: #0b0b10;
	--card: rgba(255, 255, 255, 0.06);
	--muted: rgba(255, 255, 255, 0.04);
	--text: #eef2ff;
	--subtext: #b8c1ff;
	--primary: #16a34a; /* green */
	--accent: #86efac; /* pale green */
	--bg-glow: rgba(34, 197, 94, 0.18);
}

.page {
    color: var(--text);
    /* transparent green wash on dark base */
    background: 
        radial-gradient(900px 400px at 20% -10%, var(--bg-glow), transparent),
        radial-gradient(1200px 600px at 80% -10%, rgba(34, 197, 94, 0.22), transparent),
        linear-gradient(180deg, #0b0b10 0%, #0e0e14 100%);
    min-height: 100%;
}
.page.light {
	--bg: #f7fff9;
	--card: rgba(0, 0, 0, 0.04);
	--muted: rgba(0, 0, 0, 0.03);
	--text: #0b0b10;
	--subtext: #3d3d5a;
	background:
		radial-gradient(900px 400px at 20% -10%, rgba(34,197,94,0.16), transparent),
		radial-gradient(1200px 600px at 80% -10%, rgba(134, 239, 172, 0.25), transparent),
		linear-gradient(180deg, #ffffff 0%, #f5fff5 100%);
}

.nav {
    position: sticky;
    top: 0;
    z-index: 20;
    backdrop-filter: saturate(140%) blur(8px);
    background: linear-gradient(180deg, rgba(11, 11, 16, 0.85), rgba(11, 11, 16, 0.4));
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 12px 20px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    position: sticky;
    animation: dropIn 600ms cubic-bezier(.2,.8,.2,1) both;
}
.nav::before { /* garis glow bergerak di bawah navbar */
    content: "";
    position: absolute;
    left: 0;
    right: 0;
    bottom: 0;
    height: 2px;
    background: linear-gradient(90deg, var(--primary), var(--accent), var(--primary));
    background-size: 200% 100%;
    animation: shimmer 4s linear infinite;
    opacity: .9;
}
.nav.scrolled {
    background: linear-gradient(180deg, rgba(11,11,16,.95), rgba(11,11,16,.85));
    border-bottom-color: rgba(255,255,255,.14);
    box-shadow: 0 6px 20px rgba(0,0,0,.25);
}
.brand {
	font-weight: 800;
	letter-spacing: 1px;
	background: linear-gradient(90deg, var(--primary), var(--accent));
	-webkit-background-clip: text;
	background-clip: text;
	color: transparent;
    position: absolute;
    left: 20px;
    font-family: 'Space Grotesk', system-ui, sans-serif;
}
.brand-logo { height: 28px; width: auto; display: block; }
.sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0,0,0,0); white-space: nowrap; border: 0; }
.nav-links a {
	margin-left: 14px;
	color: var(--subtext);
	text-decoration: none;
	font-size: 14px;
    position: relative;
}
.nav-links a:hover { color: var(--text); }
.nav-links a::after {
    content: "";
    position: absolute;
    left: 0;
    right: 0;
    bottom: -6px;
    height: 2px;
    background: linear-gradient(90deg, var(--primary), var(--accent));
    transform: scaleX(0);
    transform-origin: left;
    transition: transform .25s ease;
}
.nav-links a:hover::after { transform: scaleX(1); }
.toggle { margin-left: 14px; border: 1px solid rgba(255,255,255,.14); background: transparent; color: var(--text); padding: 6px 10px; border-radius: 999px; font-weight: 600; font-size: 12px; cursor: pointer; }
.page.light .toggle { border-color: rgba(0,0,0,.15); }
.page.light .nav {
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.85), rgba(255, 255, 255, 0.4));
  border-bottom-color: rgba(0, 0, 0, 0.08);
}

/* 2. Style Navbar saat di-scroll dalam Light Mode */
.page.light .nav.scrolled {
  background: linear-gradient(180deg, rgba(255,255,255,.95), rgba(255,255,255,.85));
  border-bottom-color: rgba(0,0,0,.14);
}
.hero {
  position: relative;
	display: grid;
	place-items: center;
	padding: 64px 20px 48px;
	text-align: center;
	background: radial-gradient(800px 360px at 30% -30%, rgba(34, 197, 94, 0.25), transparent);
  min-height: 100vh;
  background-image: 
      linear-gradient(
          135deg, 
          hsla(160, 100%, 37%, 0.7), /* Hijau transparan */
          rgba(11, 11, 16, 0.9) 70%   /* Hitam/gelap transparan */
      ),
      url('/images/anargya.png'); 
  
  background-size: cover;
	background-position: center;
	background-repeat: no-repeat;
  transition: background-image 1.0s ease-in-out;
}
.hero::after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 250px;
  background: linear-gradient(to top, var(--bg) 0%, transparent 100%);
  z-index: 1; 
  pointer-events: none; 
}
.hero-content {
  position: relative; 
  z-index: 2;
}
.hero-content h1 {
	font-size: 40px;
	line-height: 1.1;
	margin: 0 0 10px;
    font-family: 'Space Grotesk', system-ui, sans-serif;
    letter-spacing: -0.02em;
}
.hero-content p {
	color: var(--subtext);
	margin: 0 0 18px;
}
.hero-cta { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
.page.light .hero {
  
  background-image: 
    linear-gradient(
      135deg, 
      hsla(160, 100%, 95%, 0.7), 
      rgba(255, 255, 255, 0.9) 70%   
    ),
    url('/images/anargya.png'); 
}
.btn {
	border: 1px solid rgba(255, 255, 255, 0.14);
	padding: 10px 16px;
	border-radius: 999px;
	text-decoration: none;
	color: var(--text);
	font-weight: 600;
	font-size: 14px;  
  transition: all 0.3s ease;
  will-change: transform, background, border-color;
}
.btn.primary {
	background: linear-gradient(90deg, var(--primary), var(--accent));
	border: none;
}
.btn.primary:hover {
  background: linear-gradient(90deg, #15803d, #4ade80);
  transform: translateY(-2px);
  box-shadow: 0 4px 10px rgba(22, 163, 74, 0.2);
}
.btn.ghost:hover {
  background: var(--primary); 
  border-color: var(--primary); 
  color: #FFF; 
  transform: translateY(-2px); 
  box-shadow: 0 4px 10px rgba(22, 163, 74, 0.2);
}
.btn.ghost { background: transparent; }
.btn.small { padding: 8px 12px; font-size: 13px; }

.section {
	padding: 32px 20px;
	max-width: 1100px;
	margin: 0 auto;
}
.section.muted { background: var(--muted); border-top: 1px solid rgba(255,255,255,.06); border-bottom: 1px solid rgba(255,255,255,.06); }
.section-title {
	font-size: 22px;
	margin: 0 0 14px;
    font-family: 'Space Grotesk', system-ui, sans-serif;
    letter-spacing: -0.01em;
    text-align: center; 
}
.section-text { color: var(--subtext); margin: 0 0 18px; }
.section-text.center { text-align: center; }

.stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
.stat { background: var(--card); padding: 14px; border-radius: 12px; text-align: center; border: 1px solid rgba(255,255,255,.06); }
.stat strong { 
  font-size: 18px; 
  display: block; 
  min-height: 1.2em; 
}
.stat span { color: var(--subtext); font-size: 12px; }

.cards { display: grid; grid-template-columns: 1fr; gap: 14px; }
.card { background: var(--card); padding: 18px; border-radius: 16px; border: 1px solid rgba(255,255,255,.08); 
transition: transform 0.3s ease, 
            border-color 0.3s ease, 
            box-shadow 0.3s ease;
will-change:transform;
}
.card:hover {
  transform: translateY(-8px); 
  border-color: var(--primary); 
  box-shadow: 0 10px 25px rgba(22, 163, 74, 0.2); 
}
.card-badge { display: inline-block; font-size: 11px; padding: 4px 8px; border-radius: 999px; background: rgba(124,58,237,.2); color: #d9c7ff; margin-bottom: 8px; }
.card-title { margin: 0 0 6px; font-size: 18px; }
.card-desc { color: var(--subtext); margin: 0 0 12px; }

.tabs { display: flex; gap: 8px; margin: 8px 0 14px; flex-wrap: wrap; }
.tab { background: transparent; color: var(--subtext); border: 1px solid rgba(255,255,255,.14); padding: 6px 10px; border-radius: 999px; font-size: 12px; cursor: pointer; }
.tab.active { color: var(--text); border-color: transparent; background: linear-gradient(90deg, var(--primary), var(--accent)); }
.page.light .tab { border-color: rgba(0,0,0,.15); }

.logo-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; align-items: center; }
.logo { height: 52px; width: auto; object-fit: contain; filter: saturate(120%); margin: 0 24px; }

.logo-slider { position: relative; overflow: hidden; border-radius: 12px; border: 1px solid rgba(255,255,255,.06); background: var(--card); padding: 12px 0; }
.logo-track { display: flex; align-items: center; gap: 48px; animation: slideLeft 25s linear infinite; will-change: transform; }

.team-grid { 
  display: flex; /* Ganti dari grid */
  flex-wrap: wrap; /* Agar rapi di mobile */
  justify-content: center; /* INI KUNCINYA: menengahkan kartu */
  gap: 12px; 
  margin-top: 14px; 
}
.team-card {
  display: block; 
  background: var(--card); 
  border: 1px solid rgba(255,255,255,.08); 
  border-radius: 24px; 
  overflow: hidden; 
  text-decoration: none; 
  transition: transform 0.3s ease, 
              border-color 0.3s ease, 
              box-shadow 0.3s ease;
  will-change: transform;
  width: 320px; 
  position: relative; 
}
.team-card:hover {
  border-color: var(--primary);
  box-shadow: 0 10px 25px rgba(22, 163, 74, 0.2); 
  transform: translateY(-8px); 
}
.team-card img {
  width: 100%; 
  height: 240px; 
  object-fit: cover; 
  display: block; 
  transition: transform 0.3s ease; 
}
.team-card:hover img {
  transform: scale(1.05);
}
.team-card figcaption { 
  padding: 12px; 
  font-weight: 700; 
  font-size: 12px; 
  letter-spacing: .6px; 
  color: var(--subtext); 
  background: var(--card); 
  text-align: center;
  border-top: 1px solid rgba(255,255,255,.08); 
  transition: color 0.3s ease, border-color 0.3s ease;
}
.team-card-image-wrapper {
  position: relative; 
  overflow: hidden;
}
.team-card:hover .team-card-image-wrapper img {
  transform: scale(1.05); /* Efek zoom-in pada gambar */
}
.team-card:hover figcaption {
  color: var(--primary);
  border-top-color: var(--primary);
}
.team-card-overlay-title {
  position: absolute;
  bottom: 0; 
  left: 0;
  width: 100%;
  text-align: center;
  
  font-family: 'Space Grotesk', system-ui, sans-serif;
  font-size: 1.75rem;
  font-weight: 700;
  color: #ffffff;
  background: linear-gradient(to top, rgba(0,0,0,0.7) 0%, transparent 100%);
  padding: 2.5rem 0.5rem 1.5rem;
  z-index: 2; 
  pointer-events: none; 
}
.team-intro {
  margin-top: 2.5rem; 
  margin-bottom: 1rem; 
}
.team-subtitle {
  font-size: 0.875rem; 
  font-weight: 700;
  color: var(--primary); 
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 0.5rem;
  text-align: center;
  font-family: 'Space Grotesk', system-ui, sans-serif;
}
.car-img { width: 100%; height: auto; display: block; border-radius: 12px; margin-bottom: 10px; object-fit: contain; background: var(--card); }

.news { list-style: none; padding: 0; margin: 0; display: grid; gap: 10px; }
.news-item { display: grid; grid-template-columns: 120px 1fr; gap: 12px; align-items: center; background: var(--card); padding: 12px; border-radius: 12px; border: 1px solid rgba(255,255,255,.06); cursor: pointer; transition: transform .2s ease, box-shadow .2s ease; }
.news-item:hover { transform: translateY(-2px); box-shadow: 0 8px 24px rgba(0,0,0,.25); }
.news-thumb { width: 120px; height: 72px; object-fit: cover; border-radius: 10px; background: #111; }
.news-wrap { display: grid; gap: 6px; }
.news-title { margin: 0 0 2px; font-size: 14px; }
.news-from { color: var(--subtext); font-size: 12px; }
.news-extra { margin-top: 6px; }

/* Testimonials */
.testimonial-grid {
  display: grid;
  grid-template-columns: 1fr 1fr; /* 2 kolom di desktop */
  gap: 1.5rem; /* Jarak antar kartu */
}

.testimonial-card {
  background: var(--card);
  border: 1px solid rgba(255,255,255,.08);
  border-radius: 16px;
  padding: 2rem;
  position: relative;
  /* ... transisi ... */
  transition: transform 0.3s ease, 
              border-color 0.3s ease, 
              box-shadow 0.3s ease;
  will-change: transform;
  flex-basis: 450px;  
  flex-grow: 1;      
  max-width: 520px; 
}

.testimonial-card:hover {
  transform: translateY(-8px); /* Bergerak (naik) */
  border-color: var(--primary); /* Berwarna hijau */
  box-shadow: 0 10px 25px rgba(22, 163, 74, 0.2); /* Timbul (glow) */
}

.quote-icon {
  width: 40px;
  height: 40px;
  background: var(--primary);
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-size: 2rem;
  font-weight: 700;
  color: var(--bg);
  margin-bottom: 1rem;
}

.t-quote {
  font-size: 1rem;
  font-style: italic;
  margin: 0 0 1.5rem;
  color: var(--text);
  line-height: 1.6;
}

.author-info {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.author-img {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  border: 2px solid var(--primary);
  object-fit: cover;
}

.t-name {
  font-weight: 700;
  margin: 0;
  color: var(--text);
}

.t-title {
  color: var(--primary); 
  margin: 2px 0 0;
  font-size: 0.875rem; 
  font-weight: 500;
}

.t-subtitle {
  color: var(--subtext);
  font-size: 0.75rem; 
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-top: 4px;
}

/* Support */
#support.support-section {
  background: var(--muted); 
  color: var(--text); 
  border-top: 1px solid rgba(255,255,255,.06); 
  border-bottom: 1px solid rgba(255,255,255,.06); 
}
#support .section-title {
  color: var(--primary); 
  text-transform: uppercase;
  font-size: 1.75rem; 
  margin-bottom: 2rem;
}
#support .section-text {
  color: var(--subtext); 
  max-width: 600px; 
}
#support .bank-info {
  font-weight: 600;
  color: var(--text); 
  margin: 1rem 0 1.5rem;
  line-height: 1.6;
}
.support { 
  display: flex; 
  flex-wrap: wrap; 
  gap: 2.5rem; 
  align-items: center; 
  justify-content: center; 
}
.support-cta {
  text-align: left; 
  max-width: 500px; 
}
.qr { 
  width: 160px; 
  height: 160px; 
  object-fit: contain; 
  background: var(--card); 
  border-radius: 12px; 
  animation: pulse 2.5s ease-in-out infinite; 
}
@keyframes pulse { 0%, 100% { box-shadow: 0 0 0 0 rgba(34,197,94,.35); } 50% { box-shadow: 0 0 0 12px rgba(34,197,94,0); } }

.contact { display: grid; gap: 8px; text-align: center; }
.contact-item { color: var(--text); text-decoration: none; font-size: 14px; }
.contact-item:hover { text-decoration: underline; }

.footer { text-align: center; color: var(--subtext); font-size: 12px; padding: 24px 12px 40px; }

.site-footer {
  background: #000000; 
  color: var(--subtext);
  padding: 4rem 2rem 2rem;
}

.footer-grid {
  display: grid;
 
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2.5rem;
  max-width: 1100px;
  margin: 0 auto 3rem;
}

.footer-column {
  display: flex;
  flex-direction: column;
}

.footer-column h4 {
  color: var(--text);
  font-family: 'Space Grotesk', system-ui, sans-serif;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  font-size: 1rem;
  margin-bottom: 1rem;
}
.footer-column p, .footer-column a {
  font-size: 0.875rem;
  text-decoration: none;
  color: var(--subtext);
  margin-bottom: 0.75rem;
  display: block;
  line-height: 1.6;
  transition: color 0.3s ease;
}
.footer-column a:hover,
.footer-column a.map-link {
  color: var(--primary); 
  text-decoration: underline;
}
.site-footer .brand {
  position: static;
  font-size: 1.75rem;
  margin-bottom: 1rem;
  display: inline-block;
  color: var(--text);
}
.section, .site-footer {
  opacity: 0;
  transform: translateY(60px) scale(0.95);
  transition: opacity 0.8s ease-out, transform 0.8s ease-out;
  will-change: opacity, transform;
}
.section.is-visible, .site-footer.is-visible {
  opacity: 1;
  transform: translateY(0) scale(1);
}
.social-links {
  display: flex;
  gap: 0.5rem;
  margin-top: 0.5rem;
}

.social-links a {
  padding: 8px;
  color: var(--subtext);
  text-decoration: none;
  transition: transform 0.3s ease; 
  line-height: 1; 
}
.social-links img {
  height: 24px; 
  width: auto;
  vertical-align: middle;
  filter: grayscale(1) brightness(1.5) contrast(1.5); 
  transition: filter 0.3s ease; 
}
.social-links a:hover {
  transform: translateY(-3px); 
}
.social-links a:hover img {
  filter: none; 
}

.footer-bottom-bar {
  text-align: center;
  font-size: 0.8rem;
  color: var(--subtext);
  padding-top: 2rem;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  margin-top: 2rem;
}

/* RESPONSIVE */
@keyframes dropIn { from { transform: translateY(-20px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
@keyframes shimmer { 0% { background-position: 0% 50%; } 100% { background-position: 200% 50%; } }
@media (min-width: 640px) {
	.hero-content h1 { font-size: 56px; }
	.section-title { font-size: 26px; }
	.cards { grid-template-columns: repeat(2, 1fr); }
	.logo-grid { grid-template-columns: repeat(3, 1fr); }
}
@media (min-width: 960px) {
	.hero { padding: 96px 20px 64px; }
	.stats { grid-template-columns: repeat(6, 1fr); }
	.cards { grid-template-columns: repeat(3, 1fr); }
	.logo-grid { grid-template-columns: repeat(6, 1fr); }
} 
@media (max-width: 768px) {
  .testimonial-grid {
    grid-template-columns: 1fr;   
  }
}
@keyframes slideLeft {
	0% { transform: translateX(0); }
	100% { transform: translateX(-50%); }
}
</style>
