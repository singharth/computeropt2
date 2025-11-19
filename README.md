<!DOCTYPE html>
<html>
<head>
  <title>Arth - Portfolio</title>
  <link rel="stylesheet" href="style.css">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.3/css/all.min.css">
</head>
<body>
  <header>
    <nav>
      <ul>
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>
  <main>
    <section id="home">
      <h1>Welcome to my portfolio!</h1>
      <p>I'm Arth, a coding enthusiast with a passion for building innovative tech solutions.</p>
    </section>
    <section id="about">
      <h1>About Me</h1>
      <p>Hi, I'm Arth, a coding enthusiast with a passion for building innovative tech solutions. I have a solid foundation in HTML, CSS, JS, and Python basics, and I'm always eager to learn more.</p>
    </section>
    <section id="projects">
      <h1>My Projects</h1>
      <ul id="project-list">
      </ul>
    </section>
    <section id="contact">
      <h1>Get in Touch</h1>
      <p>Email: <a href="mailto:kumarsingharth@gmail.com">kumarsingharth@gmail.com</a></p>
      <div class="ARTHPPT">
        <a href="https://drive.google.com/file/d/1-abFBiMrvqo4De0kCdLqSBGQR4CcFi2A/view?usp=sharing" target="_blank">
          <i class="fas fa-file-powerpoint"></i> Computer arth kumar
        </a>
      </div>
    </section>
  </main>
  <script src="script.js"></script>
  <script>
    // Add project items dynamically
    const projectList = document.getElementById('project-list');
    const projects = [
      {
        title: 'Project 1',
        description: 'This is project 1',
        link: '#'
      },
      {
        title: 'Project 2',
        description: 'This is project 2',
        link: '#'
      }
    ];

    projects.forEach(project => {
      const projectItem = document.createElement('li');
      projectItem.classList.add('project-item');
      projectItem.innerHTML = `
        <h2>${project.title}</h2>
        <p>${project.description}</p>
        <a href="${project.link}">View Project</a>
      `;
      projectList.appendChild(projectItem);
    });

    // Add smooth scrolling to navigation links
    const navLinks = document.querySelectorAll('nav a');
    navLinks.forEach(link => {
      link.addEventListener('click', event => {
        event.preventDefault();
        const targetId = link.getAttribute('href');
        const targetElement = document.querySelector(targetId);
        targetElement.scrollIntoView({ behavior: 'smooth' });
      });
    });
  </script>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
    }

    header {
      background-color: #333;
      color: #fff;
      padding: 1em;
      text-align: center;
    }

    nav ul {
      list-style: none;
      margin: 0;
      padding: 0;
      display: flex;
      justify-content: space-between;
    }

    nav li {
      margin-right: 20px;
    }

    nav a {
      color: #fff;
      text-decoration: none;
    }

    main {
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 2em;
    }

    section {
      background-color: #f7f7f7;
      padding: 1em;
      margin-bottom: 20px;
      box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
      width: 80%;
    }

    #project-list {
      list-style: none;
      padding: 0;
      margin: 0;
    }

    .project-item {
      background-color: #fff;
      padding: 1em;
      margin-bottom: 10px;
      box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
    }

    .project-item h2 {
      margin-top: 0;
    }

    .ARTHPPT {
      font-size: 24px;
      font-weight: bold;
      text-align: center;
      padding: 20px;
      background-color: #333;
      color: #fff;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
      width: 200px;
      margin: 20px auto;
      cursor: pointer;
      transition: background-color 0.3s ease-in-out;
    }

    .ARTHPPT:hover {
      background-color: #444;
    }

    .ARTHPPT a {
      color: #fff;
      text-decoration: none;
    }
  </style>
</body>
</html>
