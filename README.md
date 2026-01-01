

<!DOCTYPE html>

<html lang="en">

<head>

\    <meta charset="UTF-8">

\    <meta name="viewport" content="width=device-width, initial-scale=1.0">

\    <title>Jevy Empire - Premium Beauty \\\& Wellness Center | Awka, Anambra</title>

\    <meta name="description" content="Premium beauty and wellness services in Awka, Anambra State. Professional pedicure, manicure, lash extensions,

makeup, facials, and more. Book your luxury experience today!">



\    <!-- Google Fonts -->

\    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700\\\&family=Poppins:wght@300;400;500;600;700\\\&display=swap"

rel="stylesheet">



\    <!-- Font Awesome -->

\    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">



\    <style>

\        :root {

\            --primary-color: #E91E63;

\            --secondary-color: #F06292;

\            --accent-color: #FFB3D9;

\            --dark-color: #1A1A1A;

\            --light-color: #FFF8F8;

\            --white: #ffffff;

\            --gradient-1: linear-gradient(135deg, #E91E63 0%, #F06292 100%);

\            --gradient-2: linear-gradient(135deg, #F06292 0%, #FFB3D9 100%);

\            --shadow-1: 0 10px 30px rgba(233, 30, 99, 0.2);

\            --shadow-2: 0 20px 60px rgba(233, 30, 99, 0.3);

\        }



\        \\\* {

\            margin: 0;

\            padding: 0;

\            box-sizing: border-box;

\        }



\        body {

\            font-family: 'Poppins', sans-serif;

\            line-height: 1.6;

\            color: var(--dark-color);

\            overflow-x: hidden;

\            scroll-behavior: smooth;

\        }



\        /\\\* Loading Screen \\\*/

\        .loading-screen {

\            position: fixed;

\            top: 0;

\            left: 0;

\            width: 100%;

\            height: 100%;

\            background: var(--gradient-1);

\            display: flex;

\            flex-direction: column;

\            justify-content: center;

\            align-items: center;

\            z-index: 10000;

\            transition: opacity 0.5s ease;

\        }



\        .loading-screen.fade-out {

\            opacity: 0;

\            pointer-events: none;

\        }



\        .loading-logo {

\            font-family: 'Playfair Display', serif;

\            font-size: 3rem;

\            color: var(--white);

\            margin-bottom: 1rem;

\            animation: pulse 2s infinite;

\        }



\        .loading-spinner {

\            width: 50px;

\            height: 50px;

\            border: 3px solid rgba(255, 255, 255, 0.3);

\            border-top: 3px solid var(--white);

\            border-radius: 50%;

\            animation: spin 1s linear infinite;

\        }



\        @keyframes pulse {

\            0%, 100% { transform: scale(1); }

\            50% { transform: scale(1.05); }

\        }



\        @keyframes spin {

\            0% { transform: rotate(0deg); }

\            100% { transform: rotate(360deg); }

\        }



\        /\\\* Custom Scrollbar \\\*/

\        ::-webkit-scrollbar {

\            width: 8px;

\        }



\        ::-webkit-scrollbar-track {

\            background: var(--light-color);

\        }



\        ::-webkit-scrollbar-thumb {

\            background: var(--gradient-1);

\            border-radius: 4px;

\        }



\        ::-webkit-scrollbar-thumb:hover {

\            background: var(--gradient-2);

\        }



\        /\\\* Header \\\*/

\        header {

\            background: rgba(255, 255, 255, 0.95);

\            backdrop-filter: blur(10px);

\            position: fixed;

\            width: 100%;

\            top: 0;

\            z-index: 1000;

\            box-shadow: var(--shadow-1);

\            transition: all 0.3s ease;

\        }



\        header.scrolled {

\            background: rgba(255, 255, 255, 0.98);

\            box-shadow: var(--shadow-2);

\        }



\        .container {

\            max-width: 1400px;

\            margin: 0 auto;

\            padding: 0 2rem;

\        }



\        .header-content {

\            display: flex;

\            justify-content: space-between;

\            align-items: center;

\            padding: 1rem 0;

\        }



\        .logo {

\            font-family: 'Playfair Display', serif;

\            font-size: 2.2rem;

\            font-weight: 700;

\            background: var(--gradient-1);

\            -webkit-background-clip: text;

\            -webkit-text-fill-color: transparent;

\            background-clip: text;

\        }



\        .logo i {

\            -webkit-text-fill-color: var(--primary-color);

\        }



\        nav ul {

\            display: flex;

\            list-style: none;

\            gap: 2.5rem;

\            align-items: center;

\        }



\        nav a {

\            color: var(--dark-color);

\            text-decoration: none;

\            font-weight: 500;

\            font-size: 1rem;

\            position: relative;

\            transition: all 0.3s ease;

\        }



\        nav a::after {

\            content: '';

\            position: absolute;

\            bottom: -5px;

\            left: 0;

\            width: 0;

\            height: 2px;

\            background: var(--gradient-1);

\            transition: width 0.3s ease;

\        }



\        nav a:hover::after {

\            width: 100%;

\        }



\        nav a:hover {

\            color: var(--primary-color);

\        }



\        .cta-header {

\            background: var(--gradient-1);

\            color: var(--white);

\            padding: 0.8rem 2rem;

\            border-radius: 50px;

\            text-decoration: none;

\            font-weight: 600;

\            transition: all 0.3s ease;

\            box-shadow: var(--shadow-1);

\        }



\        .cta-header:hover {

\            transform: translateY(-2px);

\            box-shadow: var(--shadow-2);

\        }



\        .mobile-menu {

\            display: none;

\            font-size: 1.5rem;

\            cursor: pointer;

\            color: var(--primary-color);

\        }



\        /\\\* Hero Section \\\*/

\        .hero {

\            min-height: 100vh;

\            display: flex;

\            align-items: center;

\            background: linear-gradient(rgba(26, 26, 26, 0.7), rgba(26, 26, 26, 0.7)),

\                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 800"><defs><linearGradient id="grad1"

x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" style="stop-color:%23FFF8F8;stop-opacity:0.1" /><stop offset="100%"

style="stop-color:%23F06292;stop-opacity:0.1" /></linearGradient></defs><rect fill="url(%23grad1)" width="1200" height="800"/><circle cx="200"

cy="200" r="100" fill="%23E91E63" opacity="0.05"/><circle cx="800" cy="600" r="150" fill="%23F06292" opacity="0.05"/><circle cx="1000" cy="300" r="80"

fill="%23FFB3D9" opacity="0.05"/></svg>');

\            background-size: cover;

\            background-position: center;

\            background-attachment: fixed;

\            position: relative;

\            overflow: hidden;

\        }



\        .hero::before {

\            content: '';

\            position: absolute;

\            top: 0;

\            left: 0;

\            width: 100%;

\            height: 100%;

\            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><circle cx="20" cy="20" r="2"

fill="%23ffffff" opacity="0.1"/><circle cx="80" cy="40" r="1.5" fill="%23ffffff" opacity="0.1"/><circle cx="40" cy="70" r="1" fill="%23ffffff"

opacity="0.1"/><circle cx="90" cy="90" r="2.5" fill="%23ffffff" opacity="0.1"/><circle cx="10" cy="90" r="1.5" fill="%23ffffff"

opacity="0.1"/></svg>');

\            animation: float 20s infinite linear;

\        }



\        @keyframes float {

\            0% { transform: translateY(0) translateX(0); }

\            25% { transform: translateY(-20px) translateX(10px); }

\            50% { transform: translateY(-40px) translateX(0); }

\            75% { transform: translateY(-20px) translateX(-10px); }

\            100% { transform: translateY(0) translateX(0); }

\        }



\        .hero-content {

\            position: relative;

\            z-index: 2;

\            text-align: center;

\            color: var(--white);

\            animation: fadeInUp 1s ease;

\        }



\        .hero h1 {

\            font-family: 'Playfair Display', serif;

\            font-size: 4.5rem;

\            font-weight: 700;

\            margin-bottom: 1.5rem;

\            line-height: 1.2;

\            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);

\        }



\        .hero .subtitle {

\            font-size: 1.5rem;

\            margin-bottom: 1rem;

\            opacity: 0.9;

\            color: var(--accent-color);

\        }



\        .hero p {

\            font-size: 1.2rem;

\            margin-bottom: 3rem;

\            max-width: 600px;

\            margin-left: auto;

\            margin-right: auto;

\            opacity: 0.8;

\        }



\        .cta-buttons {

\            display: flex;

\            gap: 1.5rem;

\            justify-content: center;

\            flex-wrap: wrap;

\            animation: fadeInUp 1s ease 0.3s backwards;

\        }



\        .btn {

\            padding: 1.2rem 3rem;

\            border-radius: 50px;

\            text-decoration: none;

\            font-weight: 600;

\            font-size: 1.1rem;

\            transition: all 0.3s ease;

\            display: inline-flex;

\            align-items: center;

\            gap: 0.5rem;

\            position: relative;

\            overflow: hidden;

\        }



\        .btn::before {

\            content: '';

\            position: absolute;

\            top: 0;

\            left: -100%;

\            width: 100%;

\            height: 100%;

\            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);

\            transition: left 0.5s;

\        }



\        .btn:hover::before {

\            left: 100%;

\        }



\        .btn-primary {

\            background: var(--gradient-1);

\            color: var(--white);

\            box-shadow: var(--shadow-1);

\        }



\        .btn-primary:hover {

\            transform: translateY(-3px);

\            box-shadow: var(--shadow-2);

\        }



\        .btn-secondary {

\            background: transparent;

\            color: var(--white);

\            border: 2px solid var(--white);

\        }



\        .btn-secondary:hover {

\            background: var(--white);

\            color: var(--primary-color);

\        }



\        @keyframes fadeInUp {

\            from {

\                opacity: 0;

\                transform: translateY(50px);

\            }

\            to {

\                opacity: 1;

\                transform: translateY(0);

\            }

\        }



\        /\\\* Services Section \\\*/

\        .services {

\            padding: 8rem 0;

\            background: var(--light-color);

\            position: relative;

\        }



\        .section-title {

\            text-align: center;

\            margin-bottom: 5rem;

\            position: relative;

\        }



\        .section-title h2 {

\            font-family: 'Playfair Display', serif;

\            font-size: 3.5rem;

\            color: var(--primary-color);

\            margin-bottom: 1rem;

\            position: relative;

\            display: inline-block;

\        }



\        .section-title h2::after {

\            content: '';

\            position: absolute;

\            bottom: -10px;

\            left: 50%;

\            transform: translateX(-50%);

\            width: 80px;

\            height: 4px;

\            background: var(--gradient-2);

\            border-radius: 2px;

\        }



\        .section-title p {

\            color: var(--dark-color);

\            font-size: 1.2rem;

\            opacity: 0.8;

\        }



\        .services-grid {

\            display: grid;

\            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));

\            gap: 2rem;

\            margin-top: 4rem;

\        }



\        .service-category {

\            background: var(--white);

\            border-radius: 20px;

\            padding: 2rem;

\            box-shadow: var(--shadow-1);

\            transition: all 0.3s ease;

\        }



\        .service-category:hover {

\            transform: translateY(-10px);

\            box-shadow: var(--shadow-2);

\        }



\        .category-header {

\            text-align: center;

\            margin-bottom: 2rem;

\            padding-bottom: 1rem;

\            border-bottom: 2px solid var(--accent-color);

\        }



\        .category-icon {

\            font-size: 3rem;

\            background: var(--gradient-1);

\            -webkit-background-clip: text;

\            -webkit-text-fill-color: transparent;

\            background-clip: text;

\            margin-bottom: 1rem;

\        }



\        .category-title {

\            font-size: 1.8rem;

\            color: var(--primary-color);

\            font-weight: 600;

\            margin-bottom: 0.5rem;

\        }



\        .category-subtitle {

\            color: #666;

\            font-size: 0.9rem;

\        }



\        .service-item {

\            display: flex;

\            justify-content: space-between;

\            align-items: center;

\            padding: 1rem 0;

\            border-bottom: 1px solid #f0f0f0;

\        }



\        .service-item:last-child {

\            border-bottom: none;

\        }



\        .service-name {

\            font-weight: 500;

\            color: var(--dark-color);

\        }



\        .service-price {

\            font-weight: 700;

\            color: var(--primary-color);

\            font-size: 1.1rem;

\        }



\        /\\\* Gallery Section \\\*/

\        .gallery {

\            padding: 8rem 0;

\            background: var(--white);

\        }



\        .gallery-grid {

\            display: grid;

\            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));

\            gap: 2rem;

\            margin-top: 4rem;

\        }



\        .gallery-item {

\            height: 350px;

\            border-radius: 20px;

\            position: relative;

\            overflow: hidden;

\            cursor: pointer;

\            transition: all 0.3s ease;

\            box-shadow: var(--shadow-1);

\        }



\        .gallery-item:nth-child(1) {

\            background: linear-gradient(135deg, #E91E63 0%, #F06292 100%);

\        }



\        .gallery-item:nth-child(2) {

\            background: linear-gradient(135deg, #F06292 0%, #FFB3D9 100%);

\        }



\        .gallery-item:nth-child(3) {

\            background: linear-gradient(135deg, #FFB3D9 0%, #FFCDD2 100%);

\        }



\        .gallery-item:nth-child(4) {

\            background: linear-gradient(135deg, #E1BEE7 0%, #F8BBD9 100%);

\        }



\        .gallery-item:nth-child(5) {

\            background: linear-gradient(135deg, #F48FB1 0%, #FCE4EC 100%);

\        }



\        .gallery-item:nth-child(6) {

\            background: linear-gradient(135deg, #E91E63 0%, #F06292 100%);

\        }



\        .gallery-item:hover {

\            transform: scale(1.05);

\            box-shadow: var(--shadow-2);

\        }



\        .gallery-overlay {

\            position: absolute;

\            top: 0;

\            left: 0;

\            width: 100%;

\            height: 100%;

\            background: rgba(0, 0, 0, 0.7);

\            display: flex;

\            align-items: center;

\            justify-content: center;

\            opacity: 0;

\            transition: all 0.3s ease;

\        }



\        .gallery-item:hover .gallery-overlay {

\            opacity: 1;

\        }



\        .gallery-content {

\            text-align: center;

\            color: var(--white);

\            transform: translateY(20px);

\            transition: all 0.3s ease;

\        }



\        .gallery-item:hover .gallery-content {

\            transform: translateY(0);

\        }



\        .gallery-content h3 {

\            font-size: 1.5rem;

\            margin-bottom: 1rem;

\        }



\        /\\\* About Section \\\*/

\        .about {

\            padding: 8rem 0;

\            background: var(--light-color);

\            position: relative;

\        }



\        .about-content {

\            display: grid;

\            grid-template-columns: 1fr 1fr;

\            gap: 5rem;

\            align-items: center;

\        }



\        .about-text h2 {

\            font-family: 'Playfair Display', serif;

\            font-size: 3rem;

\            color: var(--primary-color);

\            margin-bottom: 2rem;

\            line-height: 1.3;

\        }



\        .about-text p {

\            margin-bottom: 1.5rem;

\            color: #666;

\            font-size: 1.1rem;

\            line-height: 1.8;

\        }



\        .about-stats {

\            display: grid;

\            grid-template-columns: repeat(3, 1fr);

\            gap: 2rem;

\            margin-top: 3rem;

\        }



\        .stat-item {

\            text-align: center;

\            padding: 2rem;

\            background: var(--white);

\            border-radius: 15px;

\            box-shadow: var(--shadow-1);

\            transition: all 0.3s ease;

\        }



\        .stat-item:hover {

\            transform: translateY(-5px);

\            box-shadow: var(--shadow-2);

\        }



\        .stat-number {

\            font-size: 3rem;

\            font-weight: 700;

\            background: var(--gradient-1);

\            -webkit-background-clip: text;

\            -webkit-text-fill-color: transparent;

\            background-clip: text;

\            display: block;

\        }



\        .stat-label {

\            color: #666;

\            font-weight: 500;

\            margin-top: 0.5rem;

\        }



\        .about-image {

\            position: relative;

\            height: 600px;

\            border-radius: 20px;

\            overflow: hidden;

\            box-shadow: var(--shadow-2);

\        }



\        .about-image::before {

\            content: '';

\            position: absolute;

\            top: 0;

\            left: 0;

\            width: 100%;

\            height: 100%;

\            background: var(--gradient-1);

\            opacity: 0.1;

\        }



\        .about-image-content {

\            width: 100%;

\            height: 100%;

\            background: var(--gradient-2);

\            display: flex;

\            align-items: center;

\            justify-content: center;

\            font-size: 8rem;

\            color: var(--white);

\        }



\        /\\\* Contact Section \\\*/

\        .contact {

\            padding: 8rem 0;

\            background: var(--light-color);

\        }



\        .contact-content {

\            display: grid;

\            grid-template-columns: 1fr 1fr;

\            gap: 5rem;

\            margin-top: 4rem;

\        }



\        .contact-info h3 {

\            color: var(--primary-color);

\            margin-bottom: 2rem;

\            font-size: 2rem;

\            font-family: 'Playfair Display', serif;

\        }



\        .contact-item {

\            display: flex;

\            align-items: flex-start;

\            margin-bottom: 2.5rem;

\            padding: 1.5rem;

\            background: var(--white);

\            border-radius: 15px;

\            box-shadow: var(--shadow-1);

\            transition: all 0.3s ease;

\        }



\        .contact-item:hover {

\            transform: translateX(10px);

\            box-shadow: var(--shadow-2);

\        }



\        .contact-icon {

\            font-size: 1.5rem;

\            color: var(--primary-color);

\            margin-right: 1.5rem;

\            margin-top: 0.2rem;

\            min-width: 24px;

\        }



\        .contact-form {

\            background: var(--white);

\            padding: 3rem;

\            border-radius: 20px;

\            box-shadow: var(--shadow-2);

\        }



\        .form-group {

\            margin-bottom: 2rem;

\        }



\        .form-group label {

\            display: block;

\            margin-bottom: 0.8rem;

\            color: var(--dark-color);

\            font-weight: 500;

\        }



\        .form-group input,

\        .form-group textarea,

\        .form-group select {

\            width: 100%;

\            padding: 1rem;

\            border: 2px solid #e0e0e0;

\            border-radius: 10px;

\            font-size: 1rem;

\            font-family: inherit;

\            transition: all 0.3s ease;

\        }



\        .form-group input:focus,

\        .form-group textarea:focus,

\        .form-group select:focus {

\            outline: none;

\            border-color: var(--primary-color);

\            box-shadow: 0 0 0 3px rgba(233, 30, 99, 0.1);

\        }



\        .form-group textarea {

\            height: 150px;

\            resize: vertical;

\        }



\        /\\\* Footer \\\*/

\        footer {

\            background: var(--dark-color);

\            color: var(--white);

\            padding: 4rem 0 2rem;

\            text-align: center;

\        }



\        .footer-content {

\            margin-bottom: 3rem;

\        }



\        .footer-logo {

\            font-family: 'Playfair Display', serif;

\            font-size: 2.5rem;

\            margin-bottom: 2rem;

\            background: var(--gradient-2);

\            -webkit-background-clip: text;

\            -webkit-text-fill-color: transparent;

\            background-clip: text;

\        }



\        .footer-links {

\            display: flex;

\            justify-content: center;

\            gap: 3rem;

\            margin-bottom: 3rem;

\            flex-wrap: wrap;

\        }



\        .footer-links a {

\            color: var(--white);

\            text-decoration: none;

\            transition: color 0.3s ease;

\        }



\        .footer-links a:hover {

\            color: var(--accent-color);

\        }



\        .social-links {

\            display: flex;

\            justify-content: center;

\            gap: 1.5rem;

\            margin-bottom: 3rem;

\        }



\        .social-btn {

\            width: 50px;

\            height: 50px;

\            background: var(--gradient-1);

\            border-radius: 50%;

\            display: flex;

\            align-items: center;

\            justify-content: center;

\            color: var(--white);

\            text-decoration: none;

\            transition: all 0.3s ease;

\            font-size: 1.2rem;

\        }



\        .social-btn:hover {

\            transform: translateY(-5px) scale(1.1);

\            box-shadow: var(--shadow-2);

\        }



\        .copyright {

\            border-top: 1px solid #444;

\            padding-top: 2rem;

\            color: #999;

\        }



\        /\\\* Modal \\\*/

\        .modal {

\            display: none;

\            position: fixed;

\            z-index: 2000;

\            left: 0;

\            top: 0;

\            width: 100%;

\            height: 100%;

\            background: rgba(0, 0, 0, 0.8);

\            align-items: center;

\            justify-content: center;

\            animation: fadeIn 0.3s ease;

\        }



\        .modal-content {

\            background: var(--white);

\            padding: 3rem;

\            border-radius: 20px;

\            max-width: 500px;

\            width: 90%;

\            position: relative;

\            animation: slideIn 0.3s ease;

\        }



\        .close-modal {

\            position: absolute;

\            top: 20px;

\            right: 30px;

\            font-size: 2rem;

\            cursor: pointer;

\            color: #999;

\            transition: color 0.3s ease;

\        }



\        .close-modal:hover {

\            color: var(--primary-color);

\        }



\        @keyframes fadeIn {

\            from { opacity: 0; }

\            to { opacity: 1; }

\        }



\        @keyframes slideIn {

\            from { transform: translateY(-50px); opacity: 0; }

\            to { transform: translateY(0); opacity: 1; }

\        }



\        /\\\* Responsive Design \\\*/

\        @media (max-width: 1024px) {

\            .hero h1 {

\                font-size: 3.5rem;

\            }



\            .about-content,

\            .contact-content {

\                grid-template-columns: 1fr;

\                gap: 3rem;

\            }



\            .about-stats {

\                grid-template-columns: repeat(2, 1fr);

\            }

\        }



\        @media (max-width: 768px) {

\            nav {

\                display: none;

\            }



\            .mobile-menu {

\                display: block;

\            }



\            .hero h1 {

\                font-size: 2.5rem;

\            }



\            .hero p {

\                font-size: 1rem;

\            }



\            .section-title h2 {

\                font-size: 2.5rem;

\            }



\            .cta-buttons {

\                flex-direction: column;

\                align-items: center;

\            }



\            .services-grid,

\            .gallery-grid {

\                grid-template-columns: 1fr;

\            }



\            .about-stats {

\                grid-template-columns: 1fr;

\            }



\            .footer-links {

\                flex-direction: column;

\                gap: 1rem;

\            }

\        }



\        /\\\* Scroll Animations \\\*/

\        .fade-in {

\            opacity: 0;

\            transform: translateY(30px);

\            transition: all 0.6s ease;

\        }



\        .fade-in.visible {

\            opacity: 1;

\            transform: translateY(0);

\        }



\        .slide-in-left {

\            opacity: 0;

\            transform: translateX(-50px);

\            transition: all 0.6s ease;

\        }



\        .slide-in-left.visible {

\            opacity: 1;

\            transform: translateX(0);

\        }



\        .slide-in-right {

\            opacity: 0;

\            transform: translateX(50px);

\            transition: all 0.6s ease;

\        }



\        .slide-in-right.visible {

\            opacity: 1;

\            transform: translateX(0);

\        }

\    </style>

</head>

<body>

\    <!-- Loading Screen -->

\    <div class="loading-screen" id="loadingScreen">

\        <div class="loading-logo">

\            <i class="fas fa-gem"></i> Jevy Empire

\        </div>

\        <div class="loading-spinner"></div>

\    </div>



\    <!-- Header -->

\    <header id="header">

\        <div class="container">

\            <div class="header-content">

\                <div class="logo">

\                    <i class="fas fa-gem"></i> Jevy Empire

\                </div>

\                <nav>

\                    <ul>

\                        <li><a href="#home">Home</a></li>

\                        <li><a href="#services">Services</a></li>

\                        <li><a href="#gallery">Gallery</a></li>

\                        <li><a href="#about">About</a></li>

\                        <li><a href="#contact">Contact</a></li>

\                    </ul>

\                </nav>

\                <a href="tel:08100183338" class="cta-header">

\                    <i class="fas fa-phone"></i> Call Now

\                </a>

\                <div class="mobile-menu">

\                    <i class="fas fa-bars"></i>

\                </div>

\            </div>

\        </div>

\    </header>



\    <!-- Hero Section -->

\    <section id="home" class="hero">

\        <div class="container">

\            <div class="hero-content">

\                <p class="subtitle">Premium Beauty \\\& Wellness Center</p>

\                <h1>Elevate Your Beauty<br>with Jevy Empire</h1>

\                <p>Experience luxury beauty and wellness services in the heart of Awka, Anambra State. Where sophistication meets perfection.</p>

\                <div class="cta-buttons">

\                    <a href="#contact" class="btn btn-primary">

\                        <i class="fas fa-calendar-check"></i>

\                        Book Appointment

\                    </a>

\                    <a href="#services" class="btn btn-secondary">

\                        <i class="fas fa-star"></i>

\                        View Services

\                    </a>

\                </div>

\            </div>

\        </div>

\    </section>



\    <!-- Services Section -->

\    <section id="services" class="services">

\        <div class="container">

\            <div class="section-title fade-in">

\                <h2>Our Premium Services</h2>

\                <p>Exceptional beauty and wellness services tailored for you</p>

\            </div>

\            <div class="services-grid">

\                <!-- Nail Services -->

\                <div class="service-category fade-in">

\                    <div class="category-header">

\                        <div class="category-icon">

\                            <i class="fas fa-hand-sparkles"></i>

\                        </div>

\                        <h3 class="category-title">Nail Services</h3>

\                        <p class="category-subtitle">Professional nail care \\\& styling</p>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Pedicure</span>

\                        <span class="service-price">₦10,000</span>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Manicure</span>

\                        <span class="service-price">₦5,000</span>

\                    </div>

\                </div>



\                <!-- Hair Services -->

\                <div class="service-category fade-in">

\                    <div class="category-header">

\                        <div class="category-icon">

\                            <i class="fas fa-cut"></i>

\                        </div>

\                        <h3 class="category-title">Hair Services</h3>

\                        <p class="category-subtitle">Professional hair styling \\\& installation</p>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Wigging</span>

\                        <span class="service-price">₦10,000</span>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Installation</span>

\                        <span class="service-price">₦15,000</span>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Styling</span>

\                        <span class="service-price">₦10,000</span>

\                    </div>

\                </div>



\                <!-- Eye Services -->

\                <div class="service-category fade-in">

\                    <div class="category-header">

\                        <div class="category-icon">

\                            <i class="fas fa-eye"></i>

\                        </div>

\                        <h3 class="category-title">Eye Services</h3>

\                        <p class="category-subtitle">Professional eye enhancement</p>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Microblading</span>

\                        <span class="service-price">₦40,000</span>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Cluster Lashes</span>

\                        <span class="service-price">₦6,000</span>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Classic Set Lashes</span>

\                        <span class="service-price">₦10,000</span>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Hybrid Lashes</span>

\                        <span class="service-price">₦15,000</span>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Volume Lashes</span>

\                        <span class="service-price">₦25,000</span>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Mega Volume Lashes</span>

\                        <span class="service-price">₦25,000</span>

\                    </div>

\                </div>



\                <!-- Makeup Services -->

\                <div class="service-category fade-in">

\                    <div class="category-header">

\                        <div class="category-icon">

\                            <i class="fas fa-palette"></i>

\                        </div>

\                        <h3 class="category-title">Makeup Services</h3>

\                        <p class="category-subtitle">Professional makeup artistry</p>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Bridal Makeup</span>

\                        <span class="service-price">₦40,000</span>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Packing Gel</span>

\                        <span class="service-price">₦7,000</span>

\                    </div>

\                </div>



\                <!-- Facial Services -->

\                <div class="service-category fade-in">

\                    <div class="category-header">

\                        <div class="category-icon">

\                            <i class="fas fa-spa"></i>

\                        </div>

\                        <h3 class="category-title">Facial Services</h3>

\                        <p class="category-subtitle">Professional skincare treatments</p>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Herbal Facial</span>

\                        <span class="service-price">₦15,000</span>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Chemical Facial</span>

\                        <span class="service-price">₦20,000</span>

\                    </div>

\                </div>



\                <!-- Body Services -->

\                <div class="service-category fade-in">

\                    <div class="category-header">

\                        <div class="category-icon">

\                            <i class="fas fa-user"></i>

\                        </div>

\                        <h3 class="category-title">Body Services</h3>

\                        <p class="category-subtitle">Complete body care \\\& grooming</p>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Skin Tag Removal</span>

\                        <span class="service-price">₦10,000</span>

\                    </div>

\                    <div class="service-item">

\                        <span class="service-name">Waxing</span>

\                        <span class="service-price">₦20,000</span>

\                    </div>

\                </div>

\            </div>

\        </div>

\    </section>



\    <!-- Gallery Section -->

\    <section id="gallery" class="gallery">

\        <div class="container">

\            <div class="section-title slide-in-left">

\                <h2>Our Portfolio</h2>

\                <p>Showcasing our finest work and transformations</p>

\            </div>

\            <div class="gallery-grid">

\                <div class="gallery-item fade-in">

\                    <div class="gallery-overlay">

\                        <div class="gallery-content">

\                            <h3>Lash Extensions</h3>

\                            <p>Professional Volume Lashes</p>

\                        </div>

\                    </div>

\                </div>

\                <div class="gallery-item fade-in">

\                    <div class="gallery-overlay">

\                        <div class="gallery-content">

\                            <h3>Bridal Makeup</h3>

\                            <p>Stunning Wedding Look</p>

\                        </div>

\                    </div>

\                </div>

\                <div class="gallery-item fade-in">

\                    <div class="gallery-overlay">

\                        <div class="gallery-content">

\                            <h3>Microblading</h3>

\                            <p>Perfect Eyebrows</p>

\                        </div>

\                    </div>

\                </div>

\                <div class="gallery-item fade-in">

\                    <div class="gallery-overlay">

\                        <div class="gallery-content">

\                            <h3>Nail Art</h3>

\                            <p>Creative Nail Designs</p>

\                        </div>

\                    </div>

\                </div>

\                <div class="gallery-item fade-in">

\                    <div class="gallery-overlay">

\                        <div class="gallery-content">

\                            <h3>Hair Styling</h3>

\                            <p>Elegant Hair Designs</p>

\                        </div>

\                    </div>

\                </div>

\                <div class="gallery-item fade-in">

\                    <div class="gallery-overlay">

\                        <div class="gallery-content">

\                            <h3>Facial Treatment</h3>

\                            <p>Glowing Healthy Skin</p>

\                        </div>

\                    </div>

\                </div>

\            </div>

\        </div>

\    </section>



\    <!-- About Section -->

\    <section id="about" class="about">

\        <div class="container">

\            <div class="about-content">

\                <div class="about-text slide-in-left">

\                    <h2>Welcome to Jevy Empire</h2>

\                    <p>Located in the heart of Awka, Anambra State, Jevy Empire is your premier destination for luxury beauty and wellness services.

We pride ourselves on delivering exceptional results that exceed your expectations.</p>

\                    <p>Our team of skilled professionals is dedicated to providing personalized services in a relaxing and hygienic environment. From

nail care to advanced beauty treatments, we use only the finest products and latest techniques.</p>

\                    <p>At Jevy Empire, we believe that beauty is an art form, and we are committed to helping you look and feel your absolute best.

Our comprehensive range of services ensures that all your beauty and wellness needs are met under one roof.</p>



\                    <div class="about-stats">

\                        <div class="stat-item">

\                            <span class="stat-number">1000+</span>

\                            <div class="stat-label">Happy Clients</div>

\                        </div>

\                        <div class="stat-item">

\                            <span class="stat-number">15+</span>

\                            <div class="stat-label">Services</div>

\                        </div>

\                        <div class="stat-item">

\                            <span class="stat-number">5★</span>

\                            <div class="stat-label">Average Rating</div>

\                        </div>

\                    </div>

\                </div>

\                <div class="about-image slide-in-right">

\                    <div class="about-image-content">

\                        <i class="fas fa-gem"></i>

\                    </div>

\                </div>

\            </div>

\        </div>

\    </section>



\    <!-- Contact Section -->

\    <section id="contact" class="contact">

\        <div class="container">

\            <div class="section-title slide-in-left">

\                <h2>Book Your Luxury Experience</h2>

\                <p>Contact us to schedule your appointment today</p>

\            </div>

\            <div class="contact-content">

\                <div class="contact-info">

\                    <h3>Visit Our Studio</h3>



\                    <div class="contact-item slide-in-left">

\                        <span class="contact-icon">

\                            <i class="fas fa-map-marker-alt"></i>

\                        </span>

\                        <div>

\                            <strong>Location</strong><br>

\                            Shop A71, De Signature Plaza<br>

\                            UNIZIK Junction, Awka<br>

\                            Anambra State, Nigeria

\                        </div>

\                    </div>



\                    <div class="contact-item slide-in-left">

\                        <span class="contact-icon">

\                            <i class="fas fa-phone"></i>

\                        </span>

\                        <div>

\                            <strong>Phone</strong><br>

\                            08100183338<br>

\                            Call or WhatsApp

\                        </div>

\                    </div>



\                    <div class="contact-item slide-in-left">

\                        <span class="contact-icon">

\                            <i class="fab fa-whatsapp"></i>

\                        </span>

\                        <div>

\                            <strong>WhatsApp</strong><br>

\                            08100183338<br>

\                            Quick responses guaranteed

\                        </div>

\                    </div>



\                    <div class="contact-item slide-in-left">

\                        <span class="contact-icon">

\                            <i class="fas fa-clock"></i>

\                        </span>

\                        <div>

\                            <strong>Business Hours</strong><br>

\                            Monday - Saturday: 8:00 AM - 7:00 PM<br>

\                            Sunday: 10:00 AM - 5:00 PM

\                        </div>

\                    </div>



\                    <div class="contact-item slide-in-left">

\                        <span class="contact-icon">

\                            <i class="fas fa-credit-card"></i>

\                        </span>

\                        <div>

\                            <strong>Payment Options</strong><br>

\                            Cash, Bank Transfer, POS<br>

\                            All major payment methods accepted

\                        </div>

\                    </div>

\                </div>



\                <div class="contact-form slide-in-right">

\                    <h3 style="color: var(--primary-color); margin-bottom: 2rem; font-family: 'Playfair Display', serif;">

\                        <i class="fas fa-calendar-check"></i> Book Appointment

\                    </h3>

\                    <form id="bookingForm">

\                        <div class="form-group">

\                            <label for="name">Full Name \\\*</label>

\                            <input type="text" id="name" name="name" required>

\                        </div>

\                        <div class="form-group">

\                            <label for="phone">Phone Number \\\*</label>

\                            <input type="tel" id="phone" name="phone" required>

\                        </div>

\                        <div class="form-group">

\                            <label for="service">Service Required \\\*</label>

\                            <select id="service" name="service" required>

\                                <option value="">Select a service</option>

\                                <option value="pedicure">Pedicure - ₦10,000</option>

\                                <option value="wigging">Wigging - ₦10,000</option>

\                                <option value="installation">Installation - ₦15,000</option>

\                                <option value="microblading">Microblading - ₦40,000</option>

\                                <option value="cluster-lashes">Cluster Lashes - ₦6,000</option>

\                                <option value="classic-lashes">Classic Set Lashes - ₦10,000</option>

\                                <option value="hybrid-lashes">Hybrid Lashes - ₦15,000</option>

\                                <option value="volume-lashes">Volume Lashes - ₦25,000</option>

\                                <option value="mega-volume-lashes">Mega Volume Lashes - ₦25,000</option>

\                                <option value="styling">Styling - ₦10,000</option>

\                                <option value="bridal-makeup">Bridal Makeup - ₦40,000</option>

\                                <option value="packing-gel">Packing Gel - ₦7,000</option>

\                                <option value="herbal-facial">Herbal Facial - ₦15,000</option>

\                                <option value="chemical-facial">Chemical Facial - ₦20,000</option>

\                                <option value="manicure">Manicure - ₦5,000</option>

\                                <option value="skin-tag-removal">Skin Tag Removal - ₦10,000</option>

\                                <option value="waxing">Waxing - ₦20,000</option>

\                            </select>

\                        </div>

\                        <div class="form-group">

\                            <label for="date">Preferred Date \\\*</label>

\                            <input type="date" id="date" name="date" required>

\                        </div>

\                        <div class="form-group">

\                            <label for="time">Preferred Time</label>

\                            <select id="time" name="time">

\                                <option value="">Select time</option>

\                                <option value="9am">9:00 AM</option>

\                                <option value="10am">10:00 AM</option>

\                                <option value="11am">11:00 AM</option>

\                                <option value="12pm">12:00 PM</option>

\                                <option value="1pm">1:00 PM</option>

\                                <option value="2pm">2:00 PM</option>

\                                <option value="3pm">3:00 PM</option>

\                                <option value="4pm">4:00 PM</option>

\                                <option value="5pm">5:00 PM</option>

\                                <option value="6pm">6:00 PM</option>

\                            </select>

\                        </div>

\                        <div class="form-group">

\                            <label for="message">Special Requests / Notes</label>

\                            <textarea id="message" name="message" placeholder="Please describe any special requirements or preferences..."></textarea>

\                        </div>

\                        <button type="submit" class="btn btn-primary" style="width: 100%; justify-content: center;">

\                            <i class="fas fa-paper-plane"></i>

\                            Send Booking Request

\                        </button>

\                    </form>

\                </div>

\            </div>

\        </div>

\    </section>



\    <!-- Footer -->

\    <footer>

\        <div class="container">

\            <div class="footer-content">

\                <div class="footer-logo">

\                    <i class="fas fa-gem"></i> Jevy Empire

\                </div>



\                <div class="footer-links">

\                    <a href="#home">Home</a>

\                    <a href="#services">Services</a>

\                    <a href="#gallery">Gallery</a>

\                    <a href="#about">About</a>

\                    <a href="#contact">Contact</a>

\                </div>



\                <div class="social-links">

\                    <a href="#" class="social-btn" title="Facebook">

\                        <i class="fab fa-facebook-f"></i>

\                    </a>

\                    <a href="#" class="social-btn" title="Instagram">

\                        <i class="fab fa-instagram"></i>

\                    </a>

\                    <a href="#" class="social-btn" title="WhatsApp">

\                        <i class="fab fa-whatsapp"></i>

\                    </a>

\                    <a href="#" class="social-btn" title="TikTok">

\                        <i class="fab fa-tiktok"></i>

\                    </a>

\                </div>



\                <p>\\\© 2024 Jevy Empire. All rights reserved.</p>

\            </div>

\            <div class="copyright">

\                <p>Made with ❤️ in Awka, Anambra State | Premium Beauty \\\& Wellness Center</p>

\            </div>

\        </div>

\    </footer>



\    <!-- Booking Confirmation Modal -->

\    <div id="bookingModal" class="modal">

\        <div class="modal-content">

\            <span class="close-modal">\\\×</span>

\            <div style="text-align: center;">

\                <i class="fas fa-check-circle" style="font-size: 4rem; color: var(--primary-color); margin-bottom: 1rem;"></i>

\                <h2 style="color: var(--primary-color); margin-bottom: 1rem; font-family: 'Playfair Display', serif;">

\                    Booking Request Sent Successfully! 🎉

\                </h2>

\                <p style="margin-bottom: 1rem;">Thank you for choosing <strong>Jevy Empire</strong>!</p>

\                <p style="margin-bottom: 1.5rem;">We've received your appointment request and will contact you within 2 hours to confirm your

booking.</p>



\                <div style="background: var(--light-color); padding: 1.5rem; border-radius: 10px; margin: 1.5rem 0;">

\                    <strong style="color: var(--primary-color);">For urgent bookings or same-day appointments:</strong><br>

\                    <a href="tel:08100183338" style="color: var(--primary-color); font-size: 1.2rem; text-decoration: none;">

\                        📞 08100183338

\                    </a>

\                </div>



\                <button class="btn btn-primary" onclick="closeModal()" style="margin-top: 1rem;">

\                    <i class="fas fa-check"></i> Got it!

\                </button>

\            </div>

\        </div>

\    </div>



\    <script>

\        // Loading Screen

\        window.addEventListener('load', function() {

\            setTimeout(() => {

\                document.getElementById('loadingScreen').classList.add('fade-out');

\                setTimeout(() => {

\                    document.getElementById('loadingScreen').style.display = 'none';

\                }, 500);

\            }, 1500);

\        });



\        // Header Scroll Effect

\        window.addEventListener('scroll', function() {

\            const header = document.getElementById('header');

\            if (window.scrollY > 100) {

\                header.classList.add('scrolled');

\            } else {

\                header.classList.remove('scrolled');

\            }

\        });



\        // Smooth Scrolling for Navigation Links

\        document.querySelectorAll('a\\\[href^="#"]').forEach(anchor => {

\            anchor.addEventListener('click', function (e) {

\                e.preventDefault();

\                const target = document.querySelector(this.getAttribute('href'));

\                if (target) {

\                    target.scrollIntoView({

\                        behavior: 'smooth',

\                        block: 'start'

\                    });

\                }

\            });

\        });



\        // Scroll Animations

\        const observerOptions = {

\            threshold: 0.1,

\            rootMargin: '0px 0px -50px 0px'

\        };



\        const observer = new IntersectionObserver(function(entries) {

\            entries.forEach(entry => {

\                if (entry.isIntersecting) {

\                    entry.target.classList.add('visible');

\                }

\            });

\        }, observerOptions);



\        // Observe all animated elements

\        document.querySelectorAll('.fade-in, .slide-in-left, .slide-in-right').forEach(el => {

\            observer.observe(el);

\        });



\        // Form Submission

\        const bookingForm = document.getElementById('bookingForm');

\        const modal = document.getElementById('bookingModal');

\        const closeModalBtn = document.querySelector('.close-modal');



\        bookingForm.addEventListener('submit', function(e) {

\            e.preventDefault();



\            // Get form data

\            const formData = new FormData(this);

\            const name = formData.get('name');

\            const phone = formData.get('phone');

\            const service = formData.get('service');

\            const date = formData.get('date');

\            const time = formData.get('time') || 'Not specified';



\            // Create WhatsApp message

\            const message = `🏪 \\\*BOOKING REQUEST - JEVY EMPIRE\\\* 🏪



👤 \\\*Name:\\\* ${name}

📱 \\\*Phone:\\\* ${phone}

💄 \\\*Service:\\\* ${service}

📅 \\\*Date:\\\* ${date}

🕒 \\\*Time:\\\* ${time}



📝 \\\*Additional Notes:\\\* ${formData.get('message') || 'None'}



Please confirm my appointment. Thank you! 💖`;



\            const whatsappNumber = '2348100183338'; // Nigeria format

\            const whatsappURL = `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(message)}`;



\            // Show confirmation modal

\            modal.style.display = 'flex';



\            // Auto-open WhatsApp after 2 seconds

\            setTimeout(() => {

\                window.open(whatsappURL, '\\\_blank');

\            }, 2000);



\            // Reset form

\            this.reset();

\        });



\        // Close modal functions

\        function closeModal() {

\            modal.style.display = 'none';

\        }



\        closeModalBtn.addEventListener('click', closeModal);



\        window.addEventListener('click', function(e) {

\            if (e.target === modal) {

\                closeModal();

\            }

\        });



\        // Gallery item interactions

\        document.querySelectorAll('.gallery-item').forEach(item => {

\            item.addEventListener('click', function() {

\                const style = this.querySelector('h3').textContent;

\                const description = this.querySelector('p').textContent;



\                alert(`✨ ${style} ✨\\\\n\\\\n${description}\\\\n\\\\nInterested in this service? Book your appointment now with Jevy Empire!`);

\            });

\        });



\        // Service category interactions

\        document.querySelectorAll('.service-category').forEach(category => {

\            category.addEventListener('click', function() {

\                const categoryTitle = this.querySelector('.category-title').textContent;

\                // Scroll to contact form

\                document.getElementById('contact').scrollIntoView({ behavior: 'smooth' });



\                setTimeout(() => {

\                    alert(`Interested in our ${categoryTitle}? Book your appointment now!`);

\                }, 800);

\            });

\        });



\        // Parallax effect for hero section

\        window.addEventListener('scroll', function() {

\            const scrolled = window.pageYOffset;

\            const hero = document.querySelector('.hero');

\            if (hero) {

\                hero.style.transform = `translateY(${scrolled \\\* 0.5}px)`;

\            }

\        });



\        // Counter animation for stats

\        function animateCounter(element, target, duration = 2000) {

\            let start = 0;

\            const increment = target / (duration / 16);



\            function updateCounter() {

\                start += increment;

\                if (start < target) {

\                    element.textContent = Math.floor(start);

\                    requestAnimationFrame(updateCounter);

\                } else {

\                    element.textContent = target;

\                }

\            }

\            updateCounter();

\        }



\        // Trigger counter animation when stats are visible

\        const statsObserver = new IntersectionObserver(function(entries) {

\            entries.forEach(entry => {

\                if (entry.isIntersecting) {

\                    const numberElement = entry.target.querySelector('.stat-number');

\                    if (numberElement \\\&\\\& !numberElement.classList.contains('animated')) {

\                        numberElement.classList.add('animated');

\                        const target = parseInt(numberElement.textContent.replace(/\\\\D/g, ''));

\                        if (target) {

\                            numberElement.textContent = '0';

\                            setTimeout(() => {

\                                animateCounter(numberElement, target);

\                            }, 200);

\                        }

\                    }

\                }

\            });

\        }, { threshold: 0.5 });



\        document.querySelectorAll('.stat-item').forEach(stat => {

\            statsObserver.observe(stat);

\        });



\        // Add loading animation to buttons

\        document.querySelectorAll('.btn').forEach(btn => {

\            btn.addEventListener('click', function(e) {

\                if (this.type !== 'submit') {

\                    const ripple = document.createElement('span');

\                    ripple.style.position = 'absolute';

\                    ripple.style.borderRadius = '50%';

\                    ripple.style.background = 'rgba(255,255,255,0.6)';

\                    ripple.style.transform = 'scale(0)';

\                    ripple.style.animation = 'ripple 0.6s linear';

\                    ripple.style.left = (e.offsetX - 10) + 'px';

\                    ripple.style.top = (e.offsetY - 10) + 'px';

\                    ripple.style.width = '20px';

\                    ripple.style.height = '20px';



\                    this.appendChild(ripple);



\                    setTimeout(() => {

\                        ripple.remove();

\                    }, 600);

\                }

\            });

\        });



\        // Add CSS for ripple effect

\        const style = document.createElement('style');

\        style.textContent = `

\            @keyframes ripple {

\                to {

\                    transform: scale(4);

\                    opacity: 0;

\                }

\            }

\            .btn {

\                position: relative;

\                overflow: hidden;

\            }

\        `;

\        document.head.appendChild(style);



\        console.log('✨ Jevy Empire website loaded successfully! ✨');

\    </script>

</body>

</html>
