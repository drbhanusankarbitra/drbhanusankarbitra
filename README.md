<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dr. Bitra Bhanu Sankar | Academic Portfolio</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Source+Sans+Pro:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #1a365d;
            --secondary: #2d3748;
            --accent: #2b6cb0;
            --light: #f7fafc;
            --gray: #718096;
            --light-gray: #e2e8f0;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Source Sans Pro', sans-serif;
            line-height: 1.6;
            color: var(--secondary);
            background-color: var(--light);
        }
        
        h1, h2, h3, h4 {
            font-family: 'Playfair Display', serif;
            font-weight: 600;
            color: var(--primary);
            margin-bottom: 1rem;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        /* Header & Navigation */
        header {
            background-color: var(--primary);
            color: white;
            padding: 1.5rem 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }
        
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo h1 {
            font-size: 1.8rem;
            color: white;
            margin: 0;
        }
        
        .logo p {
            font-size: 0.9rem;
            color: var(--light-gray);
            margin: 0;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 1.5rem;
        }
        
        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 600;
            transition: color 0.3s;
            padding: 0.5rem 0;
        }
        
        nav ul li a:hover {
            color: #90cdf4;
            border-bottom: 2px solid #90cdf4;
        }
        
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: white;
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(26, 54, 93, 0.9), rgba(26, 54, 93, 0.8)), url('https://images.unsplash.com/photo-1523050854058-8df90110c9f1?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 5rem 0;
            text-align: center;
        }
        
        .hero-content h2 {
            font-size: 2.8rem;
            color: white;
            margin-bottom: 0.5rem;
        }
        
        .hero-content p {
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto 2rem;
            color: var(--light-gray);
        }
        
        .hero-highlights {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 2rem;
            margin-top: 2rem;
        }
        
        .highlight-item {
            background-color: rgba(255, 255, 255, 0.1);
            padding: 1.5rem;
            border-radius: 8px;
            min-width: 200px;
        }
        
        .highlight-item i {
            font-size: 2rem;
            margin-bottom: 1rem;
            color: #90cdf4;
        }
        
        /* Main Content Sections */
        section {
            padding: 4rem 0;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            position: relative;
        }
        
        .section-title:after {
            content: '';
            position: absolute;
            width: 80px;
            height: 4px;
            background-color: var(--accent);
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
        }
        
        .card {
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
            padding: 2rem;
            margin-bottom: 2rem;
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px rgba(0, 0, 0, 0.1);
        }
        
        /* Personal Details */
        .personal-details {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 1.5rem;
        }
        
        .detail-item {
            display: flex;
            align-items: flex-start;
            margin-bottom: 1rem;
        }
        
        .detail-item i {
            color: var(--accent);
            margin-right: 1rem;
            margin-top: 0.2rem;
            min-width: 20px;
        }
        
        /* Qualifications Table */
        .table-container {
            overflow-x: auto;
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 1rem;
        }
        
        th, td {
            padding: 1rem;
            text-align: left;
            border-bottom: 1px solid var(--light-gray);
        }
        
        th {
            background-color: var(--primary);
            color: white;
            font-weight: 600;
        }
        
        tr:nth-child(even) {
            background-color: #f8fafc;
        }
        
        /* Timeline */
        .timeline {
            position: relative;
            max-width: 800px;
            margin: 0 auto;
        }
        
        .timeline:before {
            content: '';
            position: absolute;
            left: 50%;
            top: 0;
            bottom: 0;
            width: 2px;
            background-color: var(--accent);
            transform: translateX(-50%);
        }
        
        .timeline-item {
            display: flex;
            margin-bottom: 2rem;
            position: relative;
        }
        
        .timeline-item:nth-child(odd) {
            flex-direction: row-reverse;
        }
        
        .timeline-content {
            width: 45%;
            padding: 1.5rem;
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
        }
        
        .timeline-item:nth-child(odd) .timeline-content {
            margin-left: 5%;
        }
        
        .timeline-item:nth-child(even) .timeline-content {
            margin-right: 5%;
        }
        
        .timeline-dot {
            position: absolute;
            left: 50%;
            top: 20px;
            width: 20px;
            height: 20px;
            background-color: var(--accent);
            border-radius: 50%;
            transform: translateX(-50%);
            z-index: 1;
        }
        
        /* Skills */
        .skills-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
        }
        
        .skill-category h4 {
            margin-bottom: 1rem;
            color: var(--primary);
        }
        
        .skill-item {
            margin-bottom: 1rem;
        }
        
        .skill-name {
            display: flex;
            justify-content: space-between;
            margin-bottom: 0.3rem;
        }
        
        .skill-bar {
            height: 8px;
            background-color: var(--light-gray);
            border-radius: 4px;
            overflow: hidden;
        }
        
        .skill-level {
            height: 100%;
            background-color: var(--accent);
            border-radius: 4px;
        }
        
        /* Publications */
        .publications-list {
            list-style-type: none;
        }
        
        .publications-list li {
            padding: 1rem 0;
            border-bottom: 1px solid var(--light-gray);
            position: relative;
            padding-left: 1.5rem;
        }
        
        .publications-list li:before {
            content: '📘';
            position: absolute;
            left: 0;
            top: 1.2rem;
        }
        
        /* Awards */
        .awards-container {
            display: flex;
            flex-wrap: wrap;
            gap: 1.5rem;
            justify-content: center;
        }
        
        .award-card {
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
            padding: 1.5rem;
            width: 300px;
            text-align: center;
            border-top: 4px solid var(--accent);
        }
        
        .award-card i {
            font-size: 2rem;
            color: var(--accent);
            margin-bottom: 1rem;
        }
        
        /* Contact */
        .contact-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }
        
        .contact-info .detail-item {
            margin-bottom: 1.5rem;
        }
        
        .contact-form input, .contact-form textarea {
            width: 100%;
            padding: 0.8rem;
            margin-bottom: 1rem;
            border: 1px solid var(--light-gray);
            border-radius: 4px;
            font-family: 'Source Sans Pro', sans-serif;
        }
        
        .contact-form button {
            background-color: var(--accent);
            color: white;
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 4px;
            cursor: pointer;
            font-weight: 600;
            transition: background-color 0.3s;
        }
        
        .contact-form button:hover {
            background-color: var(--primary);
        }
        
        /* Footer */
        footer {
            background-color: var(--primary);
            color: white;
            padding: 2.5rem 0;
            text-align: center;
        }
        
        .footer-content {
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        
        .social-links {
            display: flex;
            gap: 1.5rem;
            margin: 1.5rem 0;
        }
        
        .social-links a {
            color: white;
            font-size: 1.5rem;
            transition: color 0.3s;
        }
        
        .social-links a:hover {
            color: #90cdf4;
        }
        
        .copyright {
            margin-top: 1.5rem;
            color: var(--light-gray);
            font-size: 0.9rem;
        }
        
        /* Responsive Design */
        @media (max-width: 768px) {
            .header-container {
                flex-direction: column;
                align-items: flex-start;
            }
            
            nav {
                width: 100%;
                margin-top: 1rem;
            }
            
            nav ul {
                flex-direction: column;
                display: none;
            }
            
            nav ul.show {
                display: flex;
            }
            
            nav ul li {
                margin: 0.5rem 0;
            }
            
            .mobile-menu-btn {
                display: block;
                position: absolute;
                top: 1.5rem;
                right: 1rem;
            }
            
            .hero-content h2 {
                font-size: 2.2rem;
            }
            
            .timeline:before {
                left: 20px;
            }
            
            .timeline-item {
                flex-direction: row !important;
            }
            
            .timeline-content {
                width: calc(100% - 60px);
                margin-left: 60px !important;
                margin-right: 0 !important;
            }
            
            .timeline-dot {
                left: 20px;
            }
        }
    </style>
</head>
<body>
    <!-- Header & Navigation -->
    <header>
        <div class="container header-container">
            <div class="logo">
                <h1>Dr. Bitra Bhanu Sankar</h1>
                <p>Academic Portfolio | Educator | Researcher</p>
            </div>
            <button class="mobile-menu-btn" id="mobileMenuBtn">
                <i class="fas fa-bars"></i>
            </button>
            <nav>
                <ul id="navMenu">
                    <li><a href="#home">Home</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="#academic">Academic Profile</a></li>
                    <li><a href="#research">Research</a></li>
                    <li><a href="#activities">Activities</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container hero-content">
            <h2>Dr. B. Bhanu Sankar</h2>
            <p>Assistant Professor (Pedagogy of English) | Researcher | Academic Consultant</p>
            <p>Dedicated to excellence in teaching, research, and community service in Education and English Studies</p>
            <div class="hero-highlights">
                <div class="highlight-item">
                    <i class="fas fa-graduation-cap"></i>
                    <h3>Ph.D. in Education</h3>
                    <p>Acharya Nagarjuna University, 2024</p>
                </div>
                <div class="highlight-item">
                    <i class="fas fa-chalkboard-teacher"></i>
                    <h3>9+ Years Experience</h3>
                    <p>Teaching & Academic Mentorship</p>
                </div>
                <div class="highlight-item">
                    <i class="fas fa-book"></i>
                    <h3>15+ Publications</h3>
                    <p>Research in Education & ELT</p>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about">
        <div class="container">
            <h2 class="section-title">About Me</h2>
            <div class="card">
                <h3>Personal Details</h3>
                <div class="personal-details">
                    <div>
                        <div class="detail-item">
                            <i class="fas fa-user"></i>
                            <div>
                                <strong>Name:</strong> Dr. B. Bhanu Sankar
                            </div>
                        </div>
                        <div class="detail-item">
                            <i class="fas fa-birthday-cake"></i>
                            <div>
                                <strong>Date of Birth:</strong> 14 August 1989
                            </div>
                        </div>
                        <div class="detail-item">
                            <i class="fas fa-map-marker-alt"></i>
                            <div>
                                <strong>Address:</strong> Rajavolu Post, Cherukupalli Mandal,<br>
                                Bapatla District, Andhra Pradesh – 522259
                            </div>
                        </div>
                    </div>
                    <div>
                        <div class="detail-item">
                            <i class="fas fa-envelope"></i>
                            <div>
                                <strong>Email:</strong> bhanusankankarbitra123@gmail.com<br>
                                dr.bhanusankar@gmail.com
                            </div>
                        </div>
                        <div class="detail-item">
                            <i class="fas fa-phone"></i>
                            <div>
                                <strong>Phone:</strong> 7981808379
                            </div>
                        </div>
                        <div class="detail-item">
                            <i class="fas fa-users"></i>
                            <div>
                                <strong>Community:</strong> BC–B (Padmasali)
                            </div>
                        </div>
                        <div class="detail-item">
                            <i class="fas fa-pray"></i>
                            <div>
                                <strong>Religion:</strong> Hindu
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="card">
                <h3>Career Objective</h3>
                <p>To excel as an innovative academician, contribute to high-quality teaching, research, and community service, and strengthen the field of Education and English Studies through impactful publications, consultancy, and academic leadership.</p>
            </div>
            
            <div class="card">
                <h3>Personal Strengths</h3>
                <div class="skills-container">
                    <div class="skill-item">
                        <div class="skill-name">
                            <span>Innovative Academician</span>
                        </div>
                    </div>
                    <div class="skill-item">
                        <div class="skill-name">
                            <span>Strong Mentoring Abilities</span>
                        </div>
                    </div>
                    <div class="skill-item">
                        <div class="skill-name">
                            <span>Ethical & Disciplined</span>
                        </div>
                    </div>
                    <div class="skill-item">
                        <div class="skill-name">
                            <span>Research-Oriented</span>
                        </div>
                    </div>
                    <div class="skill-item">
                        <div class="skill-name">
                            <span>Technology Integration in Pedagogy</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Academic Profile Section -->
    <section id="academic">
        <div class="container">
            <h2 class="section-title">Academic Profile</h2>
            
            <div class="card">
                <h3>Present Position</h3>
                <div class="detail-item">
                    <i class="fas fa-briefcase"></i>
                    <div>
                        <strong>Assistant Professor (Pedagogy of English)</strong><br>
                        KSK College of Education, Bhattiprolu (2015–2024, Part-Time)
                    </div>
                </div>
            </div>
            
            <div class="card">
                <h3>Educational Qualifications</h3>
                <div class="table-container">
                    <table>
                        <thead>
                            <tr>
                                <th>Degree</th>
                                <th>Institution</th>
                                <th>Year</th>
                                <th>Percentage</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td>Ph.D. in Education</td>
                                <td>Acharya Nagarjuna University</td>
                                <td>2024</td>
                                <td>–</td>
                            </tr>
                            <tr>
                                <td>M.Ed.</td>
                                <td>Acharya Nagarjuna University</td>
                                <td>2015</td>
                                <td>80%</td>
                            </tr>
                            <tr>
                                <td>M.A. English</td>
                                <td>Acharya Nagarjuna University</td>
                                <td>2014</td>
                                <td>57%</td>
                            </tr>
                            <tr>
                                <td>M.Sc. Electronics</td>
                                <td>BEC, Bapatla</td>
                                <td>2011</td>
                                <td>72%</td>
                            </tr>
                            <tr>
                                <td>B.Sc (MECs)</td>
                                <td>SVRM College, Nagaram</td>
                                <td>2009</td>
                                <td>68%</td>
                            </tr>
                            <tr>
                                <td>Intermediate (MPC)</td>
                                <td>MRR & AVS Jr. College, Bhattiprolu</td>
                                <td>2006</td>
                                <td>65%</td>
                            </tr>
                            <tr>
                                <td>S.S.C</td>
                                <td>TMR High School, Bhattiprolu</td>
                                <td>2004</td>
                                <td>62%</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            
            <div class="card">
                <h3>Teaching & Academic Experience</h3>
                <div class="timeline">
                    <div class="timeline-item">
                        <div class="timeline-dot"></div>
                        <div class="timeline-content">
                            <h4>Assistant Professor – Pedagogy of English</h4>
                            <p><strong>KSK College of Education, Bhattiprolu (2015–2024)</strong></p>
                            <ul>
                                <li>Conducted advanced pedagogical training for B.Ed students</li>
                                <li>Designed curriculum aligned with NEP 2020 and NCTE frameworks</li>
                                <li>Mentored students for TET, DSC, CTET, and competitive examinations</li>
                                <li>Guided more than 60 student research projects</li>
                            </ul>
                        </div>
                    </div>
                    
                    <div class="timeline-item">
                        <div class="timeline-dot"></div>
                        <div class="timeline-content">
                            <h4>Assistant Professor – Electronics</h4>
                            <p><strong>SVRM College, Nagaram (2016–2021)</strong></p>
                            <ul>
                                <li>Designed and taught undergraduate electronics modules</li>
                                <li>Successfully mentored students in innovation and research-based learning</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="card">
                <h3>Skills</h3>
                <div class="skills-container">
                    <div class="skill-category">
                        <h4>Academic & Teaching</h4>
                        <div class="skill-item">
                            <div class="skill-name">
                                <span>Curriculum Design</span>
                            </div>
                            <div class="skill-bar">
                                <div class="skill-level" style="width: 95%"></div>
                            </div>
                        </div>
                        <div class="skill-item">
                            <div class="skill-name">
                                <span>Academic Advising</span>
                            </div>
                            <div class="skill-bar">
                                <div class="skill-level" style="width: 90%"></div>
                            </div>
                        </div>
                        <div class="skill-item">
                            <div class="skill-name">
                                <span>Content Development</span>
                            </div>
                            <div class="skill-bar">
                                <div class="skill-level" style="width: 85%"></div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="skill-category">
                        <h4>Research & Technology</h4>
                        <div class="skill-item">
                            <div class="skill-name">
                                <span>Research & Publication</span>
                            </div>
                            <div class="skill-bar">
                                <div class="skill-level" style="width: 95%"></div>
                            </div>
                        </div>
                        <div class="skill-item">
                            <div class="skill-name">
                                <span>Educational Technology (ICT)</span>
                            </div>
                            <div class="skill-bar">
                                <div class="skill-level" style="width: 90%"></div>
                            </div>
                        </div>
                        <div class="skill-item">
                            <div class="skill-name">
                                <span>SPSS & Data Interpretation</span>
                            </div>
                            <div class="skill-bar">
                                <div class="skill-level" style="width: 85%"></div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="skill-category">
                        <h4>Professional</h4>
                        <div class="skill-item">
                            <div class="skill-name">
                                <span>Communication</span>
                            </div>
                            <div class="skill-bar">
                                <div class="skill-level" style="width: 90%"></div>
                            </div>
                        </div>
                        <div class="skill-item">
                            <div class="skill-name">
                                <span>Leadership</span>
                            </div>
                            <div class="skill-bar">
                                <div class="skill-level" style="width: 85%"></div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Research Section -->
    <section id="research">
        <div class="container">
            <h2 class="section-title">Research & Publications</h2>
            
            <div class="card">
                <h3>Research Consultancy</h3>
                <div class="detail-item">
                    <i class="fas fa-search"></i>
                    <div>
                        <strong>Founder & Director – JournIQ Research Consultancy</strong><br>
                        <p>Providing guidance in research design, data analysis, academic writing, and publication support for scholars and institutions.</p>
                    </div>
                </div>
            </div>
            
            <div class="card">
                <h3>Selected Research Publications</h3>
                <ul class="publications-list">
                    <li>A Study on ICT Awareness of Undergraduate Students</li>
                    <li>ICT Awareness and Attitude Towards ICT of Undergraduate Students – A Relational Study</li>
                    <li>A Study on Attitude Towards ICT of Undergraduate Students</li>
                    <li>Gender Narratives in Local Folklore and Oral Traditions of Guntur: A Feminist Interpretation</li>
                    <li>Mental Health Among Secondary School Students in Guntur District</li>
                    <li>Additional research papers in Education, ELT, ICT, and Educational Psychology (10+ papers)</li>
                </ul>
            </div>
            
            <div class="card">
                <h3>Research Interests</h3>
                <div style="display: flex; flex-wrap: wrap; gap: 1rem;">
                    <span style="background-color: #e6f2ff; padding: 0.5rem 1rem; border-radius: 20px; font-weight: 600;">ICT in Education</span>
                    <span style="background-color: #e6f2ff; padding: 0.5rem 1rem; border-radius: 20px; font-weight: 600;">ELT Pedagogy</span>
                    <span style="background-color: #e6f2ff; padding: 0.5rem 1rem; border-radius: 20px; font-weight: 600;">Educational Psychology</span>
                    <span style="background-color: #e6f2ff; padding: 0.5rem 1rem; border-radius: 20px; font-weight: 600;">Gender Studies</span>
                    <span style="background-color: #e6f2ff; padding: 0.5rem 1rem; border-radius: 20px; font-weight: 600;">Mental Health in Adolescents</span>
                    <span style="background-color: #e6f2ff; padding: 0.5rem 1rem; border-radius: 20px; font-weight: 600;">Folklore Studies</span>
                </div>
            </div>
            
            <div class="card">
                <h3>Awards & Honours</h3>
                <div class="awards-container">
                    <div class="award-card">
                        <i class="fas fa-trophy"></i>
                        <h4>Best Researcher 2025</h4>
                        <p>APMPA</p>
                    </div>
                    <div class="award-card">
                        <i class="fas fa-award"></i>
                        <h4>Dr. APJ Abdul Kalam National Award 2025</h4>
                        <p>For contributions to Education</p>
                    </div>
                    <div class="award-card">
                        <i class="fas fa-star"></i>
                        <h4>Emerging Young Academician</h4>
                        <p>Honoured for contributions to ELT and Educational Research</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Academic Activities Section -->
    <section id="activities">
        <div class="container">
            <h2 class="section-title">Academic Activities</h2>
            
            <div class="card">
                <h3>Seminars, Conferences & Workshops Attended</h3>
                <div class="timeline">
                    <div class="timeline-item">
                        <div class="timeline-dot"></div>
                        <div class="timeline-content">
                            <h4>Resource Person – UGC National Seminar</h4>
                            <p><strong>NEP 2020: Perspectives and Challenges, ANU (22–23 March 2022)</strong></p>
                        </div>
                    </div>
                    
                    <div class="timeline-item">
                        <div class="timeline-dot"></div>
                        <div class="timeline-content">
                            <h4>UGC National Conference</h4>
                            <p><strong>Psychological Capital, ANU (6–7 Feb 2025)</strong></p>
                        </div>
                    </div>
                    
                    <div class="timeline-item">
                        <div class="timeline-dot"></div>
                        <div class="timeline-content">
                            <h4>International Conference</h4>
                            <p><strong>Psychological Competencies for Global Youth, St. Joseph's College (28–29 March 2025)</strong></p>
                        </div>
                    </div>
                    
                    <div class="timeline-item">
                        <div class="timeline-dot"></div>
                        <div class="timeline-content">
                            <h4>UGC National Workshop</h4>
                            <p><strong>Psychological Counselling, ANU (8–9 Feb 2022)</strong></p>
                        </div>
                    </div>
                    
                    <div class="timeline-item">
                        <div class="timeline-dot"></div>
                        <div class="timeline-content">
                            <h4>UGC National Conference</h4>
                            <p><strong>Skill Development, SVRM College (16–17 Dec 2016)</strong></p>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="card">
                <h3>Professional Memberships</h3>
                <ul style="list-style-type: none;">
                    <li style="padding: 0.5rem 0;"><i class="fas fa-check" style="color: var(--accent); margin-right: 0.5rem;"></i> Member, National & International Educational and ELT Forums</li>
                    <li style="padding: 0.5rem 0;"><i class="fas fa-check" style="color: var(--accent); margin-right: 0.5rem;"></i> Research Consultant for multiple academic institutions</li>
                </ul>
            </div>
            
            <div class="card">
                <h3>Scouts, NSS & Social Service</h3>
                <ul>
                    <li>Participated in Scouts & Guides (6th–10th Class)</li>
                    <li>Completed Basic Scout Master Training</li>
                    <li>Active participant in NSS during degree studies</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <div class="container">
            <h2 class="section-title">Contact Me</h2>
            <div class="contact-container">
                <div class="contact-info">
                    <div class="card">
                        <h3>Get in Touch</h3>
                        <div class="detail-item">
                            <i class="fas fa-envelope"></i>
                            <div>
                                <strong>Email</strong><br>
                                bhanusankankarbitra123@gmail.com<br>
                                dr.bhanusankar@gmail.com
                            </div>
                        </div>
                        <div class="detail-item">
                            <i class="fas fa-phone"></i>
                            <div>
                                <strong>Phone</strong><br>
                                7981808379
                            </div>
                        </div>
                        <div class="detail-item">
                            <i class="fas fa-map-marker-alt"></i>
                            <div>
                                <strong>Address</strong><br>
                                Rajavolu Post, Cherukupalli Mandal,<br>
                                Bapatla District, Andhra Pradesh – 522259
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="contact-form">
                    <div class="card">
                        <h3>Send Message</h3>
                        <form id="messageForm">
                            <input type="text" placeholder="Your Name" required>
                            <input type="email" placeholder="Your Email" required>
                            <input type="text" placeholder="Subject" required>
                            <textarea rows="5" placeholder="Your Message" required></textarea>
                            <button type="submit">Send Message</button>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container footer-content">
            <h3>Dr. Bitra Bhanu Sankar</h3>
            <p>Academic Portfolio | Assistant Professor | Researcher</p>
            <div class="social-links">
                <a href="mailto:bhanusankankarbitra123@gmail.com"><i class="fas fa-envelope"></i></a>
                <a href="tel:+917981808379"><i class="fas fa-phone"></i></a>
                <a href="#"><i class="fab fa-linkedin"></i></a>
                <a href="#"><i class="fab fa-researchgate"></i></a>
            </div>
            <div class="copyright">
                <p>&copy; 2024 Dr. B. Bhanu Sankar. All Rights Reserved.</p>
                <p>Academic Portfolio</p>
            </div>
        </div>
    </footer>

    <script>
        // Mobile Menu Toggle
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const navMenu = document.getElementById('navMenu');
        
        mobileMenuBtn.addEventListener('click', function() {
            navMenu.classList.toggle('show');
        });
        
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    // Close mobile menu if open
                    navMenu.classList.remove('show');
                    
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Form submission handler
        const messageForm = document.getElementById('messageForm');
        if(messageForm) {
            messageForm.addEventListener('submit', function(e) {
                e.preventDefault();
                alert('Thank you for your message! I will get back to you soon.');
                this.reset();
            });
        }
        
        // Highlight active nav link on scroll
        window.addEventListener('scroll', function() {
            const sections = document.querySelectorAll('section');
            const navLinks = document.querySelectorAll('nav ul li a');
            
            let currentSection = '';
            
            sections.forEach(section => {
                const sectionTop = section.offsetTop - 100;
                const sectionHeight = section.clientHeight;
                if(window.pageYOffset >= sectionTop && window.pageYOffset < sectionTop + sectionHeight) {
                    currentSection = section.getAttribute('id');
                }
            });
            
            navLinks.forEach(link => {
                link.classList.remove('active');
                if(link.getAttribute('href') === `#${currentSection}`) {
                    link.classList.add('active');
                }
            });
        });
    </script>
</body>
</html>
