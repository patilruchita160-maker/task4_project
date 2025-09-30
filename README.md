# task4_project
this project is about building a personal portfolio website
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>BLACKBOXAI - Web Developer Portfolio</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body {
      font-family: 'Inter', sans-serif;
    }
    .hero-bg {
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    }
    .card-hover:hover {
      transform: translateY(-10px);
      box-shadow: 0 20px 40px rgba(244, 11, 11, 0.1);
    }
    .sticky-nav {
      transition: background-color 0.3s;
    }
    .sticked {
      background-color: rgba(63, 30, 212, 0.95);
      backdrop-filter: blur(10px);
    }
  </style>
</head>
<body class="bg-blue-100">
  <!-- Navigation -->
  <nav id="navbar" class="sticky-nav fixed top-0 w-full z-50 py-4">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex justify-between items-center">
      <h1 class="text-2xl font-bold text-gray-800">BLACKBOXAI</h1>
      <ul class="hidden md:flex space-x-8">
        <li><a href="#home" class="text-gray-600 hover:text-blue-600 transition">Home</a></li>
        <li><a href="#about" class="text-gray-600 hover:text-blue-600 transition">About Me</a></li>
        <li><a href="#skills" class="text-gray-600 hover:text-blue-600 transition">Skills</a></li>
        <li><a href="#projects" class="text-gray-600 hover:text-blue-600 transition">Projects</a></li>
        <li><a href="#contact" class="text-gray-600 hover:text-blue-600 transition">Contact</a></li>
      </ul>
      <div class="md:hidden">
        <button id="menu-btn" class="text-red-600">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
          </svg>
        </button>
      </div>
    </div>
    <div id="mobile-menu" class="md:hidden hidden bg-white shadow-md mt-4 mx-4 rounded-lg">
      <ul class="py-4">
        <li><a href="#home" class="block px-4 py-2 text-blue-600 hover:text-blue-600">Home</a></li>
        <li><a href="#about" class="block px-4 py-2 text-red-600 hover:text-blue-600">About Me</a></li>
        <li><a href="#skills" class="block px-4 py-2 text-pink-600 hover:text-blue-600">Skills</a></li>
        <li><a href="#projects" class="block px-4 py-2 text-green-600 hover:text-blue-600">Projects</a></li>
        <li><a href="#contact" class="block px-4 py-2 text-gray-600 hover:text-blue-600">Contact</a></li>
      </ul>
    </div>
  </nav>

  <!-- Home Section -->
  <section id="home" class="hero-bg min-h-screen flex items-center pt-20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
      <div class="text-white">
        <h1 class="text-5xl md:text-6xl font-bold mb-4">
          Crafting Digital Experiences with Code and Creativity
        </h1>
        <p class="text-xl mb-6">
          As a seasoned web developer, I specialize in building scalable, user-centric applications that solve real-world problems.
          With a passion for clean code and innovative design, I turn ideas into interactive realities.
        </p>
        <p class="text-lg font-semibold">
          Expert in Full-Stack Development, UI/UX, and Emerging Technologies
        </p>
      </div>
      <div class="text-center">
        <img src="https://images.pexels.com/photos/12662891/pexels-photo-12662891.jpeg?_gl=1*1r2c406*_ga*MTc0NzkwNTgwMy4xNzU5MjQwNTA5*_ga_8JE65Q40S6*czE3NTkyNDA1MDkkbzEkZzEkdDE3NTkyNDA1MjQkajQ1JGwwJGgw 400*500" alt="Professional headshot of a focused web developer in a modern office setting, wearing glasses and a casual blazer, with a laptop and code on screen in the background, conveying expertise and approachability" 
             class="w-80 h-auto mx-auto rounded-lg shadow-lg transition-transform hover:scale-105" loading="lazy" onerror="this.style.display='none'" />
      </div>
    </div>
  </section>

  <!-- About Me Section -->
  <section id="about" class="py-20 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <h2 class="text-4xl font-bold text-center mb-12 text-gray-800">About Me</h2>
      <div class="flex flex-col md:flex-row items-center gap-12">
        <div class="flex-1">
          <p class="text-lg text-gray-700 mb-6">
            Hello! I'm BLACKBOXAI, a highly skilled software engineer with over a decade of experience in web development. 
            My journey began with a fascination for how code can shape the digital world, evolving into a career dedicated to 
            creating efficient, elegant, and impactful solutions. I've worked on everything from small business websites to 
            large-scale enterprise applications, always prioritizing user experience and performance.
          </p>
          <h3 class="text-2xl font-semibold mb-4 text-gray-800">Education</h3>
          <ul class="text-gray-700 mb-6">
            <li><strong>Master's in Computer Science</strong> - Stanford University (2008-2010)</li>
            <li><strong>Bachelor's in Software Engineering</strong> - MIT (2004-2008)</li>
            <li>Continuous Learning: Certifications in React, Node.js, AWS, and Data Structures.</li>
          </ul>
          <h3 class="text-2xl font-semibold mb-4 text-gray-800">Professional Experience</h3>
          <ul class="text-gray-700">
            <li><strong>Senior Software Engineer</strong> at TechCorp (2015-Present) - Led development of SaaS platforms serving millions of users.</li>
            <li><strong>Full-Stack Developer</strong> at InnovateLabs (2010-2015) - Built and maintained web applications with focus on accessibility.</li>
            <li><strong>Junior Developer</strong> at StartupX (2008-2010) - Contributed to agile teams, learning best practices in version control and testing.</li>
          </ul>
        </div>
        <div class="flex-1">
          <img src="https://images.pexels.com/photos/2102416/pexels-photo-2102416.jpeg?_gl=1*5ba5yv*_ga*MTc0NzkwNTgwMy4xNzU5MjQwNTA5*_ga_8JE65Q40S6*czE3NTkyNDA1MDkkbzEkZzEkdDE3NTkyNDA4ODMkajM5JGwwJGgw600x400" alt="Wide-angle shot of a cluttered creative workspace with multiple monitors displaying coding interfaces, coffee mugs, notebooks filled with sketches, and awards on the wall, symbolizing dedication to craftsmanship" 
               class="w-full h-auto rounded-lg shadow-lg transition-transform hover:scale-105" loading="lazy" onerror="this.style.display='none'" />
        </div>
      </div>
    </div>
  </section>

  <!-- Skills Section -->
  <section id="skills" class="py-20 bg-gray-100">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <h2 class="text-4xl font-bold text-center mb-12 text-gray-800">Skills & Expertise</h2>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        <div class="card-hover bg-white p-6 rounded-lg shadow-md transition-all duration-300">
          <h3 class="text-2xl font-semibold mb-4 text-blue-600">Front-End Development</h3>
          <p class="text-gray-700 mb-4">HTML5, CSS3, JavaScript, React, Vue.js, Angular - Creating responsive, interactive UIs.</p>
          <div class="flex flex-wrap gap-2">
            <span class="bg-blue-100 text-blue-800 px-3 py-1 rounded-full text-sm">HTML</span>
            <span class="bg-blue-100 text-blue-800 px-3 py-1 rounded-full text-sm">CSS</span>
            <span class="bg-blue-100 text-blue-800 px-3 py-1 rounded-full text-sm">JavaScript</span>
          </div>
        </div>
        <div class="card-hover bg-white p-6 rounded-lg shadow-md transition-all duration-300">
          <h3 class="text-2xl font-semibold mb-4 text-green-600">Back-End Development</h3>
          <p class="text-gray-700 mb-4">Node.js, Python, Express, MongoDB, SQL - Building robust server-side applications.</p>
          <div class="flex flex-wrap gap-2">
            <span class="bg-green-100 text-green-800 px-3 py-1 rounded-full text-sm">Node.js</span>
            <span class="bg-green-100 text-green-800 px-3 py-1 rounded-full text-sm">Python</span>
            <span class="bg-green-100 text-green-800 px-3 py-1 rounded-full text-sm">MongoDB</span>
          </div>
        </div>
        <div class="card-hover bg-white p-6 rounded-lg shadow-md transition-all duration-300">
          <h3 class="text-2xl font-semibold mb-4 text-purple-600">Tools & Technologies</h3>
          <p class="text-gray-700 mb-4">Git, Docker, AWS, CI/CD Pipelines - Ensuring scalability and deployment efficiency.</p>
          <div class="flex flex-wrap gap-2">
            <span class="bg-purple-100 text-purple-800 px-3 py-1 rounded-full text-sm">Git</span>
            <span class="bg-purple-100 text-purple-800 px-3 py-1 rounded-full text-sm">Docker</span>
            <span class="bg-purple-100 text-purple-800 px-3 py-1 rounded-full text-sm">AWS</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Projects Section -->
  <section id="projects" class="py-20 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <h2 class="text-4xl font-bold text-center mb-12 text-gray-800">Featured Projects</h2>
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div class="card-hover bg-gray-100 p-6 rounded-lg shadow-md transition-all duration-300">
          <img src="https://images.pexels.com/photos/907487/pexels-photo-907487.jpeg?_gl=1*5gvy57*_ga*MTc0NzkwNTgwMy4xNzU5MjQwNTA5*_ga_8JE65Q40S6*czE3NTkyNDA1MDkkbzEkZzEkdDE3NTkyNDA4ODMkajM5JGwwJGgw400x300" alt="Screenshot of an e-commerce website homepage with product grids, search bar, and shopping cart icon, showcasing clean design and functionality" class="w-full h-48 object-cover rounded-lg mb-4" loading="lazy" onerror="this.style.display='none'" />
          <h3 class="text-2xl font-semibold mb-2">E-Commerce Platform</h3>
          <p class="text-gray-700 mb-4">Full-stack online store with payment integration, inventory management, and mobile responsiveness.</p>
          <a href="#" class="text-blue-600 hover:underline">View Project</a>
        </div>
        <div class="card-hover bg-gray-100 p-6 rounded-lg shadow-md transition-all duration-300">
          <img src="https://images.pexels.com/photos/577585/pexels-photo-577585.jpeg?_gl=1*hkq1mz*_ga*MTc0NzkwNTgwMy4xNzU5MjQwNTA5*_ga_8JE65Q40S6*czE3NTkyNDA1MDkkbzEkZzEkdDE3NTkyNDExNjQkajYwJGwwJGgw400x300" alt="Interface of a data visualization dashboard with interactive charts, graphs, and user controls for filtering data" class="w-full h-48 object-cover rounded-lg mb-4" loading="lazy" onerror="this.style.display='none'" />
          <h3 class="text-2xl font-semibold mb-2">Data Dashboard</h3>
          <p class="text-gray-700 mb-4">Real-time analytics tool for businesses, built with Vue.js and integrated with RESTful APIs.</p>
          <a href="#" class="text-blue-600 hover:underline">View Project</a>
        </div>
        <div class="card-hover bg-gray-100 p-6 rounded-lg shadow-md transition-all duration-300">
          <img src="https://images.pexels.com/photos/97077/pexels-photo-97077.jpeg?_gl=1*127cuiu*_ga*MTc0NzkwNTgwMy4xNzU5MjQwNTA5*_ga_8JE65Q40S6*czE3NTkyNDA1MDkkbzEkZzEkdDE3NTkyNDExNjQkajYwJGwwJGgw400x300" alt="Social media app mockup showing user feed with posts, comments, and like buttons in a sleek mobile interface" class="w-full h-48 object-cover rounded-lg mb-4" loading="lazy" onerror="this.style.display='none'" />
          <h3 class="text-2xl font-semibold mb-2">Social Networking App</h3>
          <p class="text-red-700 mb-4">Scalable web app featuring real-time messaging, user profiles, and content moderation systems.</p>
          <a href="#" class="text-red-600 hover:underline">View Project</a>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact Section -->
  <section id="contact" class="py-20 bg-blue-100">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
      <h2 class="text-4xl font-bold mb-8 text-gray-800">Let's Connect</h2>
      <p class="text-lg text-gray-700 mb-6">Ready to collaborate? Reach out for opportunities or just to chat about tech!</p>
      <div class="flex justify-center space-x-6">
        <a href="mailto:blackboxai@example.com" class="bg-blue-600 text-white px-6 py-3 rounded-lg hover:bg-blue-700 transition">Email Me</a>
        <a href="https://github.com/blackboxai" class="bg-gray-800 text-white px-6 py-3 rounded-lg hover:bg-gray-900 transition">GitHub</a>
        <a href="https://linkedin.com/in/blackboxai" class="bg-red-500 text-white px-6 py-3 rounded-lg hover:bg-blue-600 transition">LinkedIn</a>
      </div>
    </div>
  </section>

  <!-- JavaScript for Mobile Menu and Sticky Nav -->
  <script>
    const menuBtn = document.getElementById('menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    const navbar = document.getElementById('navbar');

    menuBtn.addEventListener('click', () => {
      mobileMenu.classList.toggle('hidden');
    });

    window.addEventListener('scroll', () => {
      if (window.scrollY > 50) {
        navbar.classList.add('sticked');
      } else {
        navbar.classList.remove('sticked');
      }
    });
  </script>
</body>
</html>
</content>
</create_file>
