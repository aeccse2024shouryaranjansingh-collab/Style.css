/* General Styles */
* { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', sans-serif; }
body { background-color: #f4f7f6; color: #333; line-height: 1.6; scroll-behavior: smooth; }

/* Navigation */
nav { display: flex; justify-content: space-between; padding: 20px 10%; background: #2c3e50; color: white; position: fixed; width: 100%; top: 0; z-index: 1000; }
nav ul { display: flex; list-style: none; }
nav ul li { margin-left: 20px; }
nav ul li a { color: white; text-decoration: none; font-weight: bold; }

/* Hero Section */
.hero { height: 100vh; display: flex; flex-direction: column; justify-content: center; align-items: center; background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1517694712202-14dd9538aa97?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80'); background-size: cover; color: white; text-align: center; }
.hero h1 span { color: #3498db; }
.btn { margin-top: 20px; padding: 10px 25px; background: #3498db; color: white; text-decoration: none; border-radius: 5px; transition: 0.3s; }
.btn:hover { background: #2980b9; }

/* Sections */
.section { padding: 80px 10%; text-align: center; }
.project-card { background: white; padding: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); display: inline-block; width: 300px; margin-top: 20px; }
.tech-stack { display: block; margin-top: 10px; font-size: 0.8rem; color: #3498db; font-weight: bold; }

footer { background: #2c3e50; color: white; text-align: center; padding: 20px; }

