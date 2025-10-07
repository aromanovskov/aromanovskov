<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Салон красоты "Ботэ" | Профессиональный колорист Алиса</title>
    <style>
        :root {
            --primary: #d4af37;
            --secondary: #8a2be2;
            --accent: #ff69b4;
            --light: #f9f3f3;
            --dark: #333;
            --text: #444;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--light);
            color: var(--text);
            line-height: 1.6;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Шапка сайта */
        header {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            display: flex;
            align-items: center;
        }
        
        .logo span {
            color: var(--accent);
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
            font-weight: 500;
            transition: all 0.3s ease;
            padding: 0.5rem 0;
            position: relative;
        }
        
        nav ul li a:hover {
            color: var(--accent);
        }
        
        nav ul li a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: 0;
            left: 0;
            background-color: var(--accent);
            transition: width 0.3s ease;
        }
        
        nav ul li a:hover::after {
            width: 100%;
        }
        
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: white;
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        /* Герой-секция */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1560066984-138dadb4c035?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 5rem 0;
            text-align: center;
        }
        
        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }
        
        .hero p {
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto 2rem;
        }
        
        .btn {
            display: inline-block;
            background: var(--accent);
            color: white;
            padding: 0.8rem 2rem;
            border-radius: 30px;
            text-decoration: none;
            font-weight: bold;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
        }
        
        .btn:hover {
            background: var(--secondary);
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        
        /* Основной контент */
        section {
            padding: 4rem 0;
        }
        
        section:nth-child(even) {
            background-color: white;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            position: relative;
        }
        
        .section-title::after {
            content: '';
            position: absolute;
            width: 80px;
            height: 3px;
            background: var(--primary);
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
        }
        
        /* Календарь записи */
        .calendar-container {
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
            justify-content: center;
        }
        
        .calendar {
            flex: 1;
            min-width: 300px;
            background: white;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            padding: 1.5rem;
        }
        
        .calendar-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1rem;
        }
        
        .calendar-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 5px;
        }
        
        .calendar-day {
            text-align: center;
            font-weight: bold;
            padding: 0.5rem 0;
        }
        
        .calendar-date {
            text-align: center;
            padding: 0.8rem 0;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.2s ease;
        }
        
        .calendar-date:hover {
            background: var(--light);
        }
        
        .calendar-date.selected {
            background: var(--primary);
            color: white;
        }
        
        .time-slots {
            flex: 1;
            min-width: 300px;
            background: white;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            padding: 1.5rem;
        }
        
        .time-slot {
            display: inline-block;
            padding: 0.8rem 1.5rem;
            margin: 0.5rem;
            background: var(--light);
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.2s ease;
        }
        
        .time-slot:hover {
            background: var(--primary);
            color: white;
        }
        
        .time-slot.selected {
            background: var(--secondary);
            color: white;
        }
        
        .booking-form {
            margin-top: 2rem;
            display: none;
        }
        
        .form-group {
            margin-bottom: 1.5rem;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
        }
        
        .form-group input, .form-group textarea, .form-group select {
            width: 100%;
            padding: 0.8rem;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
        }
        
        /* О мастере */
        .about-master {
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
            align-items: center;
        }
        
        .master-photo {
            flex: 1;
            min-width: 300px;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .master-photo img {
            width: 100%;
            height: auto;
            display: block;
        }
        
        .master-info {
            flex: 2;
            min-width: 300px;
        }
        
        .master-info h3 {
            color: var(--secondary);
            margin-bottom: 1rem;
        }
        
        .master-info ul {
            margin: 1rem 0 1rem 1.5rem;
        }
        
        /* Услуги */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
        }
        
        .service-card {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }
        
        .service-card:hover {
            transform: translateY(-5px);
        }
        
        .service-image {
            height: 200px;
            overflow: hidden;
        }
        
        .service-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }
        
        .service-card:hover .service-image img {
            transform: scale(1.1);
        }
        
        .service-content {
            padding: 1.5rem;
        }
        
        .service-price {
            color: var(--primary);
            font-weight: bold;
            font-size: 1.2rem;
            margin: 0.5rem 0;
        }
        
        /* Колористика */
        .coloristics-content {
            max-width: 800px;
            margin: 0 auto;
        }
        
        .color-wheel {
            width: 200px;
            height: 200px;
            border-radius: 50%;
            background: conic-gradient(red, yellow, lime, aqua, blue, magenta, red);
            margin: 2rem auto;
            position: relative;
        }
        
        /* Новости и акции */
        .news-promo-container {
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
        }
        
        .news, .promotions {
            flex: 1;
            min-width: 300px;
        }
        
        .news-item, .promo-item {
            background: white;
            border-radius: 10px;
            padding: 1.5rem;
            margin-bottom: 1.5rem;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }
        
        .news-date, .promo-date {
            color: var(--primary);
            font-size: 0.9rem;
            margin-bottom: 0.5rem;
        }
        
        /* Бонусная программа */
        .bonus-steps {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 2rem;
            margin-top: 2rem;
        }
        
        .bonus-step {
            flex: 1;
            min-width: 200px;
            text-align: center;
            padding: 1.5rem;
            background: white;
            border-radius: 10px;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }
        
        .step-number {
            width: 40px;
            height: 40px;
            background: var(--primary);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1rem;
            font-weight: bold;
        }
        
        /* Контакты */
        .contacts-container {
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
        }
        
        .contact-info {
            flex: 1;
            min-width: 300px;
        }
        
        .contact-item {
            display: flex;
            align-items: center;
            margin-bottom: 1.5rem;
        }
        
        .contact-icon {
            width: 40px;
            height: 40px;
            background: var(--primary);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 1rem;
        }
        
        .map {
            flex: 1;
            min-width: 300px;
            height: 300px;
            border-radius: 10px;
            overflow: hidden;
        }
        
        .map iframe {
            width: 100%;
            height: 100%;
            border: none;
        }
        
        /* Подвал */
        footer {
            background: var(--dark);
            color: white;
            padding: 3rem 0 1.5rem;
        }
        
        .footer-content {
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
            margin-bottom: 2rem;
        }
        
        .footer-section {
            flex: 1;
            min-width: 200px;
        }
        
        .footer-section h3 {
            margin-bottom: 1.5rem;
            position: relative;
            padding-bottom: 0.5rem;
        }
        
        .footer-section h3::after {
            content: '';
            position: absolute;
            width: 50px;
            height: 2px;
            background: var(--primary);
            bottom: 0;
            left: 0;
        }
        
        .footer-links {
            list-style: none;
        }
        
        .footer-links li {
            margin-bottom: 0.8rem;
        }
        
        .footer-links a {
            color: #ccc;
            text-decoration: none;
            transition: color 0.3s ease;
        }
        
        .footer-links a:hover {
            color: var(--primary);
        }
        
        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 1rem;
        }
        
        .social-link {
            width: 40px;
            height: 40px;
            background: rgba(255,255,255,0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s ease;
        }
        
        .social-link:hover {
            background: var(--primary);
            transform: translateY(-3px);
        }
        
        .copyright {
            text-align: center;
            padding-top: 1.5rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            font-size: 0.9rem;
            color: #aaa;
        }
        
        /* Адаптивность */
        @media (max-width: 768px) {
            .mobile-menu-btn {
                display: block;
            }
            
            nav ul {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background: var(--secondary);
                flex-direction: column;
                padding: 1rem 0;
            }
            
            nav ul.show {
                display: flex;
            }
            
            nav ul li {
                margin: 0;
                text-align: center;
            }
            
            nav ul li a {
                display: block;
                padding: 1rem;
            }
            
            .hero h1 {
                font-size: 2.2rem;
            }
            
            .section-title {
                font-size: 1.8rem;
            }
        }
        
        /* Стили для админ-панели */
        .admin-panel {
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 1000;
        }
        
        .admin-btn {
            background: var(--primary);
            color: white;
            border: none;
            border-radius: 50%;
            width: 60px;
            height: 60px;
            font-size: 1.5rem;
            cursor: pointer;
            box-shadow: 0 3px 10px rgba(0,0,0,0.2);
            transition: all 0.3s ease;
        }
        
        .admin-btn:hover {
            transform: scale(1.1);
        }
        
        .admin-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            z-index: 1001;
            align-items: center;
            justify-content: center;
        }
        
        .admin-modal-content {
            background: white;
            padding: 2rem;
            border-radius: 10px;
            width: 90%;
            max-width: 600px;
            max-height: 90vh;
            overflow-y: auto;
        }
        
        .admin-tabs {
            display: flex;
            margin-bottom: 1rem;
            border-bottom: 1px solid #ddd;
        }
        
        .admin-tab {
            padding: 0.8rem 1.5rem;
            cursor: pointer;
            border-bottom: 3px solid transparent;
        }
        
        .admin-tab.active {
            border-bottom-color: var(--primary);
            font-weight: bold;
        }
        
        .admin-tab-content {
            display: none;
        }
        
        .admin-tab-content.active {
            display: block;
        }
    </style>
</head>
<body>
    <!-- Шапка сайта -->
    <header>
        <div class="container header-content">
            <div class="logo">Салон <span>Ботэ</span></div>
            <button class="mobile-menu-btn">☰</button>
            <nav>
                <ul>
                    <li><a href="#home">Главная</a></li>
                    <li><a href="#booking">Запись</a></li>
                    <li><a href="#about">О мастере</a></li>
                    <li><a href="#services">Услуги</a></li>
                    <li><a href="#coloristics">Колористика</a></li>
                    <li><a href="#news">Новости</a></li>
                    <li><a href="#promotions">Акции</a></li>
                    <li><a href="#bonus">Бонусы</a></li>
                    <li><a href="#contacts">Контакты</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Герой-секция -->
    <section class="hero" id="home">
        <div class="container">
            <h1>Профессиональный колорист Алиса</h1>
            <p>Преобразите свой образ с помощью искусства колористики. Индивидуальный подход и только профессиональные материалы.</p>
            <a href="#booking" class="btn">Записаться онлайн</a>
        </div>
    </section>

    <!-- Календарь записи -->
    <section id="booking">
        <div class="container">
            <h2 class="section-title">Онлайн запись</h2>
            <div class="calendar-container">
                <div class="calendar">
                    <div class="calendar-header">
                        <button id="prev-month">←</button>
                        <h3 id="current-month">Май 2023</h3>
                        <button id="next-month">→</button>
                    </div>
                    <div class="calendar-grid" id="calendar-dates">
                        <!-- Даты будут добавлены через JavaScript -->
                    </div>
                </div>
                <div class="time-slots">
                    <h3>Выберите время</h3>
                    <div id="available-times">
                        <!-- Временные слоты будут добавлены через JavaScript -->
                    </div>
                    <div class="booking-form" id="booking-form">
                        <h3>Заполните данные</h3>
                        <div class="form-group">
                            <label for="client-name">Ваше имя</label>
                            <input type="text" id="client-name" required>
                        </div>
                        <div class="form-group">
                            <label for="client-phone">Телефон</label>
                            <input type="tel" id="client-phone" required>
                        </div>
                        <div class="form-group">
                            <label for="client-service">Услуга</label>
                            <select id="client-service">
                                <option value="coloring">Окрашивание</option>
                                <option value="correction">Коррекция цвета</option>
                                <option value="care">Уход за волосами</option>
                                <option value="consultation">Консультация</option>
                            </select>
                        </div>
                        <button class="btn" id="submit-booking">Записаться</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- О мастере -->
    <section id="about">
        <div class="container">
            <h2 class="section-title">О мастере</h2>
            <div class="about-master">
                <div class="master-photo">
                    <img src="https://images.unsplash.com/photo-1595476108010-b4d1f102b1e1?ixlib=rb-1.2.1&auto=format&fit=crop&w=634&q=80" alt="Алиса - профессиональный колорист">
                </div>
                <div class="master-info">
                    <h3>Алиса - ваш персональный колорист</h3>
                    <p>Специалист с многолетним опытом работы в области колористики. Прошла обучение у ведущих мировых экспертов и регулярно повышает квалификацию.</p>
                    <p>Использую только профессиональные материалы премиум-класса: L'Oréal Professionnel, Wella Professionals, Schwarzkopf Professional.</p>
                    <h4>Почему стоит выбрать окрашивание у меня:</h4>
                    <ul>
                        <li>Индивидуальный подбор цвета с учетом вашего цветотипа</li>
                        <li>Современные щадящие технологии окрашивания</li>
                        <li>Профессиональный уход за волосами после процедуры</li>
                        <li>Гарантия качества и долговечности цвета</li>
                        <li>Консультация по дальнейшему уходу за волосами</li>
                    </ul>
                    <p>Моя цель - не просто изменить цвет ваших волос, а создать гармоничный образ, который подчеркнет вашу индивидуальность.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Услуги -->
    <section id="services">
        <div class="container">
            <h2 class="section-title">Услуги и цены</h2>
            <div class="services-grid" id="services-container">
                <!-- Услуги будут добавлены через JavaScript -->
            </div>
        </div>
    </section>

    <!-- Колористика -->
    <section id="coloristics">
        <div class="container">
            <h2 class="section-title">Что такое колористика</h2>
            <div class="coloristics-content">
                <p>Колористика — это искусство и наука о цвете, которая изучает взаимодействие цветов, их сочетаемость и влияние на восприятие образа.</p>
                <p>В парикмахерском искусстве колористика играет ключевую роль, позволяя создавать гармоничные цветовые решения, которые подчеркивают индивидуальность клиента, корректируют недостатки внешности и создают целостный образ.</p>
                
                <div class="color-wheel"></div>
                
                <h3>Основные принципы колористики:</h3>
                <ul>
                    <li><strong>Цветовой круг</strong> - основа для понимания взаимодействия цветов</li>
                    <li><strong>Тон, насыщенность и светлота</strong> - три основных характеристики цвета</li>
                    <li><strong>Теплые и холодные оттенки</strong> - их влияние на восприятие образа</li>
                    <li><strong>Контраст и нюанс</strong> - принципы сочетания цветов</li>
                </ul>
                
                <p>Профессиональный колорист не просто красит волосы, а создает целостный образ, учитывая цвет кожи, глаз, природный цвет волос и стиль клиента.</p>
                
                <h3>Преимущества профессионального окрашивания:</h3>
                <ul>
                    <li>Индивидуальный подбор оттенка</li>
                    <li>Сохранение здоровья волос</li>
                    <li>Долговечность цвета</li>
                    <li>Гармоничный переход при отрастании</li>
                    <li>Возможность коррекции неудачного предыдущего окрашивания</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Новости -->
    <section id="news">
        <div class="container">
            <h2 class="section-title">Новости</h2>
            <div class="news-promo-container">
                <div class="news" id="news-container">
                    <!-- Новости будут добавлены через JavaScript -->
                </div>
                <div class="promotions" id="promotions">
                    <h3 class="section-title">Акции</h3>
                    <div id="promotions-container">
                        <!-- Акции будут добавлены через JavaScript -->
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Бонусная программа -->
    <section id="bonus">
        <div class="container">
            <h2 class="section-title">Бонусная программа</h2>
            <p style="text-align: center; max-width: 800px; margin: 0 auto 2rem;">Станьте постоянным клиентом и получайте выгоду от каждого визита!</p>
            <div class="bonus-steps">
                <div class="bonus-step">
                    <div class="step-number">1</div>
                    <h3>Регистрация</h3>
                    <p>Запишитесь на первую процедуру и получите бонусную карту</p>
                </div>
                <div class="bonus-step">
                    <div class="step-number">2</div>
                    <h3>Накопление</h3>
                    <p>За каждую процедуру получайте бонусные баллы (10% от суммы)</p>
                </div>
                <div class="bonus-step">
                    <div class="step-number">3</div>
                    <h3>Использование</h3>
                    <p>Оплачивайте до 50% стоимости следующей процедуры бонусами</p>
                </div>
                <div class="bonus-step">
                    <div class="step-number">4</div>
                    <h3>Привилегии</h3>
                    <p>Участвуйте в закрытых акциях и получайте специальные предложения</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Контакты -->
    <section id="contacts">
        <div class="container">
            <h2 class="section-title">Контакты</h2>
            <div class="contacts-container">
                <div class="contact-info">
                    <div class="contact-item">
                        <div class="contact-icon">📍</div>
                        <div>
                            <h3>Адрес</h3>
                            <p>г. Калининград, ул. Толстикова, 17<br>Салон красоты «Ботэ»</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">📞</div>
                        <div>
                            <h3>Телефон</h3>
                            <p>+7 (981) 456-00-01</p>
                            <small>Также доступен в WhatsApp</small>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">⏰</div>
                        <div>
                            <h3>Часы работы</h3>
                            <p>Пн-Пт: 9:00 - 20:00<br>Сб-Вс: 10:00 - 18:00</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">✉️</div>
                        <div>
                            <h3>Email</h3>
                            <p>aromanovskova@mail.ru</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">📱</div>
                        <div>
                            <h3>Telegram</h3>
                            <p>@aromanovskova</p>
                        </div>
                    </div>
                    <div class="social-links">
                        <a href="https://wa.me/79814560001" class="social-link" target="_blank">WhatsApp</a>
                        <a href="https://t.me/aromanovskova" class="social-link" target="_blank">Telegram</a>
                        <a href="https://vk.com/aromanovskova" class="social-link" target="_blank">VK</a>
                        <a href="https://www.avito.ru/kaliningrad/predlozheniya_uslug/professionalnyy_kolorist_2568888789" class="social-link" target="_blank">Avito</a>
                    </div>
                </div>
                <div class="map">
                    <iframe src="https://yandex.ru/maps/22/kaliningrad/?ll=20.511994%2C54.717237&mode=search&oid=1029257895&ol=biz&z=16" width="100%" height="100%" style="border:0;" allowfullscreen="" loading="lazy"></iframe>
                </div>
            </div>
        </div>
    </section>

    <!-- Подвал -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>Салон Ботэ</h3>
                    <p>Профессиональные услуги колориста с индивидуальным подходом к каждому клиенту.</p>
                </div>
                <div class="footer-section">
                    <h3>Быстрые ссылки</h3>
                    <ul class="footer-links">
                        <li><a href="#home">Главная</a></li>
                        <li><a href="#booking">Запись</a></li>
                        <li><a href="#services">Услуги</a></li>
                        <li><a href="#contacts">Контакты</a></li>
                    </ul>
                </div>
                <div class="footer-section">
                    <h3>Контакты</h3>
                    <ul class="footer-links">
                        <li>Калининград, ул. Толстикова, 17</li>
                        <li>+7 (981) 456-00-01</li>
                        <li>aromanovskova@mail.ru</li>
                    </ul>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 Салон красоты "Ботэ". Все права защищены.</p>
            </div>
        </div>
    </footer>

    <!-- Админ-панель -->
    <div class="admin-panel">
        <button class="admin-btn" id="admin-btn">⚙️</button>
    </div>

    <div class="admin-modal" id="admin-modal">
        <div class="admin-modal-content">
            <h2>Панель управления сайтом</h2>
            <div class="admin-tabs">
                <div class="admin-tab active" data-tab="services">Услуги</div>
                <div class="admin-tab" data-tab="news">Новости</div>
                <div class="admin-tab" data-tab="promotions">Акции</div>
            </div>
            
            <div class="admin-tab-content active" id="services-tab">
                <h3>Управление услугами</h3>
                <div class="form-group">
                    <label>Название услуги</label>
                    <input type="text" id="admin-service-name">
                </div>
                <div class="form-group">
                    <label>Описание</label>
                    <textarea id="admin-service-desc"></textarea>
                </div>
                <div class="form-group">
                    <label>Цена</label>
                    <input type="text" id="admin-service-price">
                </div>
                <button class="btn" id="add-service">Добавить услугу</button>
                <div id="services-list">
                    <!-- Список услуг для редактирования -->
                </div>
            </div>
            
            <div class="admin-tab-content" id="news-tab">
                <h3>Управление новостями</h3>
                <div class="form-group">
                    <label>Заголовок новости</label>
                    <input type="text" id="admin-news-title">
                </div>
                <div class="form-group">
                    <label>Текст новости</label>
                    <textarea id="admin-news-text"></textarea>
                </div>
                <button class="btn" id="add-news">Добавить новость</button>
                <div id="news-list">
                    <!-- Список новостей для редактирования -->
                </div>
            </div>
            
            <div class="admin-tab-content" id="promotions-tab">
                <h3>Управление акциями</h3>
                <div class="form-group">
                    <label>Название акции</label>
                    <input type="text" id="admin-promo-title">
                </div>
                <div class="form-group">
                    <label>Описание акции</label>
                    <textarea id="admin-promo-text"></textarea>
                </div>
                <button class="btn" id="add-promo">Добавить акцию</button>
                <div id="promo-list">
                    <!-- Список акций для редактирования -->
                </div>
            </div>
            
            <button class="btn" id="close-admin" style="margin-top: 20px; background: #666;">Закрыть</button>
        </div>
    </div>

    <script>
        // Данные для сайта
        let services = [
            {
                name: "Сложное окрашивание",
                description: "Многоцветное окрашивание с индивидуальным подбором оттенков",
                price: "от 3500 руб."
            },
            {
                name: "Коррекция цвета",
                description: "Коррекция неудачного окрашивания, выравнивание тона",
                price: "от 2500 руб."
            },
            {
                name: "Уход за волосами",
                description: "Профессиональные уходовые процедуры для восстановления волос",
                price: "от 1500 руб."
            },
            {
                name: "Консультация колориста",
                description: "Индивидуальная консультация по подбору цвета и уходу",
                price: "бесплатно"
            }
        ];

        let news = [
            {
                title: "Новая техника окрашивания",
                date: "15 мая 2023",
                content: "Теперь в нашем салоне доступна инновационная техника окрашивания, которая сохраняет здоровье волос и обеспечивает стойкий результат."
            },
            {
                title: "Расширение ассортимента красок",
                date: "10 апреля 2023",
                content: "Мы обновили палитру профессиональных красок, теперь доступны еще больше оттенков от ведущих брендов."
            }
        ];

        let promotions = [
            {
                title: "Скидка 20% на первое посещение",
                date: "до 30 июня 2023",
                content: "Для новых клиентов действует специальное предложение - скидка 20% на первую процедуру окрашивания."
            },
            {
                title: "Бесплатная консультация",
                date: "постоянно",
                content: "Запишитесь на бесплатную консультацию с колористом и получите индивидуальные рекомендации по уходу за волосами."
            }
        ];

        // Инициализация календаря
        let currentDate = new Date();
        let selectedDate = null;
        let selectedTime = null;

        function initCalendar() {
            updateCalendar();
            document.getElementById('prev-month').addEventListener('click', prevMonth);
            document.getElementById('next-month').addEventListener('click', nextMonth);
        }

        function updateCalendar() {
            const monthNames = ["Январь", "Февраль", "Март", "Апрель", "Май", "Июнь",
                "Июль", "Август", "Сентябрь", "Октябрь", "Ноябрь", "Декабрь"
            ];
            
            document.getElementById('current-month').textContent = 
                `${monthNames[currentDate.getMonth()]} ${currentDate.getFullYear()}`;
            
            const firstDay = new Date(currentDate.getFullYear(), currentDate.getMonth(), 1);
            const lastDay = new Date(currentDate.getFullYear(), currentDate.getMonth() + 1, 0);
            
            let calendarHTML = '';
            
            // Добавляем пустые ячейки для дней перед первым числом месяца
            for (let i = 0; i < firstDay.getDay(); i++) {
                calendarHTML += '<div class="calendar-date"></div>';
            }
            
            // Добавляем дни месяца
            for (let i = 1; i <= lastDay.getDate(); i++) {
                const date = new Date(currentDate.getFullYear(), currentDate.getMonth(), i);
                const isToday = isSameDay(date, new Date());
                const isSelected = selectedDate && isSameDay(date, selectedDate);
                
                calendarHTML += `
                    <div class="calendar-date ${isToday ? 'today' : ''} ${isSelected ? 'selected' : ''}" 
                         data-date="${date.toISOString()}">
                        ${i}
                    </div>
                `;
            }
            
            document.getElementById('calendar-dates').innerHTML = calendarHTML;
            
            // Добавляем обработчики событий для выбора даты
            document.querySelectorAll('.calendar-date[data-date]').forEach(dateEl => {
                dateEl.addEventListener('click', function() {
                    selectedDate = new Date(this.getAttribute('data-date'));
                    updateCalendar();
                    showTimeSlots();
                });
            });
        }

        function prevMonth() {
            currentDate.setMonth(currentDate.getMonth() - 1);
            updateCalendar();
        }

        function nextMonth() {
            currentDate.setMonth(currentDate.getMonth() + 1);
            updateCalendar();
        }

        function isSameDay(date1, date2) {
            return date1.getFullYear() === date2.getFullYear() &&
                   date1.getMonth() === date2.getMonth() &&
                   date1.getDate() === date2.getDate();
        }

        function showTimeSlots() {
            const timeSlots = ['10:00', '11:30', '13:00', '14:30', '16:00', '17:30'];
            let timeHTML = '';
            
            timeSlots.forEach(time => {
                timeHTML += `<div class="time-slot" data-time="${time}">${time}</div>`;
            });
            
            document.getElementById('available-times').innerHTML = timeHTML;
            
            // Добавляем обработчики событий для выбора времени
            document.querySelectorAll('.time-slot').forEach(slot => {
                slot.addEventListener('click', function() {
                    document.querySelectorAll('.time-slot').forEach(s => s.classList.remove('selected'));
                    this.classList.add('selected');
                    selectedTime = this.getAttribute('data-time');
                    showBookingForm();
                });
            });
        }

        function showBookingForm() {
            document.getElementById('booking-form').style.display = 'block';
            
            document.getElementById('submit-booking').addEventListener('click', function() {
                const name = document.getElementById('client-name').value;
                const phone = document.getElementById('client-phone').value;
                const service = document.getElementById('client-service').value;
                
                if (name && phone) {
                    alert(`Спасибо, ${name}! Вы записаны на ${selectedDate.toLocaleDateString()} в ${selectedTime}. Мы свяжемся с вами по номеру ${phone} для подтверждения.`);
                    
                    // Сброс формы
                    document.getElementById('client-name').value = '';
                    document.getElementById('client-phone').value = '';
                    document.getElementById('booking-form').style.display = 'none';
                    document.querySelectorAll('.time-slot').forEach(s => s.classList.remove('selected'));
                    selectedTime = null;
                } else {
                    alert('Пожалуйста, заполните все обязательные поля.');
                }
            });
        }

        // Заполнение услуг
        function renderServices() {
            let servicesHTML = '';
            
            services.forEach(service => {
                servicesHTML += `
                    <div class="service-card">
                        <div class="service-image">
                            <img src="https://images.unsplash.com/photo-1560066984-138dadb4c035?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="${service.name}">
                        </div>
                        <div class="service-content">
                            <h3>${service.name}</h3>
                            <p>${service.description}</p>
                            <div class="service-price">${service.price}</div>
                        </div>
                    </div>
                `;
            });
            
            document.getElementById('services-container').innerHTML = servicesHTML;
        }

        // Заполнение новостей и акций
        function renderNewsAndPromotions() {
            let newsHTML = '';
            let promotionsHTML = '';
            
            news.forEach(item => {
                newsHTML += `
                    <div class="news-item">
                        <div class="news-date">${item.date}</div>
                        <h3>${item.title}</h3>
                        <p>${item.content}</p>
                    </div>
                `;
            });
            
            promotions.forEach(item => {
                promotionsHTML += `
                    <div class="promo-item">
                        <div class="promo-date">${item.date}</div>
                        <h3>${item.title}</h3>
                        <p>${item.content}</p>
                    </div>
                `;
            });
            
            document.getElementById('news-container').innerHTML = newsHTML;
            document.getElementById('promotions-container').innerHTML = promotionsHTML;
        }

        // Админ-панель
        function initAdminPanel() {
            document.getElementById('admin-btn').addEventListener('click', function() {
                document.getElementById('admin-modal').style.display = 'flex';
                renderAdminServices();
                renderAdminNews();
                renderAdminPromotions();
            });
            
            document.getElementById('close-admin').addEventListener('click', function() {
                document.getElementById('admin-modal').style.display = 'none';
            });
            
            // Переключение вкладок
            document.querySelectorAll('.admin-tab').forEach(tab => {
                tab.addEventListener('click', function() {
                    document.querySelectorAll('.admin-tab').forEach(t => t.classList.remove('active'));
                    document.querySelectorAll('.admin-tab-content').forEach(c => c.classList.remove('active'));
                    
                    this.classList.add('active');
                    document.getElementById(`${this.getAttribute('data-tab')}-tab`).classList.add('active');
                });
            });
            
            // Добавление услуги
            document.getElementById('add-service').addEventListener('click', function() {
                const name = document.getElementById('admin-service-name').value;
                const desc = document.getElementById('admin-service-desc').value;
                const price = document.getElementById('admin-service-price').value;
                
                if (name && desc && price) {
                    services.push({ name, description: desc, price });
                    renderServices();
                    renderAdminServices();
                    
                    // Очистка полей
                    document.getElementById('admin-service-name').value = '';
                    document.getElementById('admin-service-desc').value = '';
                    document.getElementById('admin-service-price').value = '';
                }
            });
            
            // Добавление новости
            document.getElementById('add-news').addEventListener('click', function() {
                const title = document.getElementById('admin-news-title').value;
                const text = document.getElementById('admin-news-text').value;
                const date = new Date().toLocaleDateString('ru-RU');
                
                if (title && text) {
                    news.unshift({ title, date, content: text });
                    renderNewsAndPromotions();
                    renderAdminNews();
                    
                    // Очистка полей
                    document.getElementById('admin-news-title').value = '';
                    document.getElementById('admin-news-text').value = '';
                }
            });
            
            // Добавление акции
            document.getElementById('add-promo').addEventListener('click', function() {
                const title = document.getElementById('admin-promo-title').value;
                const text = document.getElementById('admin-promo-text').value;
                const date = "до " + new Date(new Date().setMonth(new Date().getMonth() + 1)).toLocaleDateString('ru-RU');
                
                if (title && text) {
                    promotions.unshift({ title, date, content: text });
                    renderNewsAndPromotions();
                    renderAdminPromotions();
                    
                    // Очистка полей
                    document.getElementById('admin-promo-title').value = '';
                    document.getElementById('admin-promo-text').value = '';
                }
            });
        }

        function renderAdminServices() {
            let servicesHTML = '<h4>Текущие услуги:</h4>';
            
            services.forEach((service, index) => {
                servicesHTML += `
                    <div class="admin-item">
                        <p><strong>${service.name}</strong> - ${service.price}</p>
                        <button class="btn small" onclick="deleteService(${index})">Удалить</button>
                    </div>
                `;
            });
            
            document.getElementById('services-list').innerHTML = servicesHTML;
        }

        function renderAdminNews() {
            let newsHTML = '<h4>Текущие новости:</h4>';
            
            news.forEach((item, index) => {
                newsHTML += `
                    <div class="admin-item">
                        <p><strong>${item.title}</strong> - ${item.date}</p>
                        <button class="btn small" onclick="deleteNews(${index})">Удалить</button>
                    </div>
                `;
            });
            
            document.getElementById('news-list').innerHTML = newsHTML;
        }

        function renderAdminPromotions() {
            let promotionsHTML = '<h4>Текущие акции:</h4>';
            
            promotions.forEach((item, index) => {
                promotionsHTML += `
                    <div class="admin-item">
                        <p><strong>${item.title}</strong> - ${item.date}</p>
                        <button class="btn small" onclick="deletePromotion(${index})">Удалить</button>
                    </div>
                `;
            });
            
            document.getElementById('promo-list').innerHTML = promotionsHTML;
        }

        // Функции удаления
        function deleteService(index) {
            services.splice(index, 1);
            renderServices();
            renderAdminServices();
        }

        function deleteNews(index) {
            news.splice(index, 1);
            renderNewsAndPromotions();
            renderAdminNews();
        }

        function deletePromotion(index) {
            promotions.splice(index, 1);
            renderNewsAndPromotions();
            renderAdminPromotions();
        }

        // Мобильное меню
        function initMobileMenu() {
            document.querySelector('.mobile-menu-btn').addEventListener('click', function() {
                document.querySelector('nav ul').classList.toggle('show');
            });
        }

        // Плавная прокрутка
        function initSmoothScroll() {
            document.querySelectorAll('nav a').forEach(anchor => {
                anchor.addEventListener('click', function(e) {
                    e.preventDefault();
                    
                    const targetId = this.getAttribute('href');
                    const targetElement = document.querySelector(targetId);
                    
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                    
                    // Закрываем мобильное меню после клика
                    document.querySelector('nav ul').classList.remove('show');
                });
            });
        }

        // Инициализация при загрузке страницы
        document.addEventListener('DOMContentLoaded', function() {
            initCalendar();
            renderServices();
            renderNewsAndPromotions();
            initAdminPanel();
            initMobileMenu();
            initSmoothScroll();
        });
    </script>
</body>
</html>
