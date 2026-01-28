<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Телегина Ольга Алексеевна - Главный бухгалтер</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Montserrat:wght@500;600;700;800&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --primary: #2563eb;
            --primary-dark: #1d4ed8;
            --secondary: #7c3aed;
            --accent: #0ea5e9;
            --success: #10b981;
            --warning: #f59e0b;
            --dark: #1e293b;
            --light: #f8fafc;
            --gray: #64748b;
            --light-gray: #e2e8f0;
            --gradient: linear-gradient(135deg, #2563eb 0%, #7c3aed 100%);
            --gradient-light: linear-gradient(135deg, rgba(37, 99, 235, 0.1) 0%, rgba(124, 58, 237, 0.1) 100%);
            --card-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.08);
            --transition: all 0.3s ease;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Inter', sans-serif;
            line-height: 1.6;
            color: var(--dark);
            background-color: var(--light);
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Заголовок с градиентом и прозрачностью */
        .hero {
            padding: 80px 0 60px;
            background: var(--gradient-light);
            margin-bottom: 60px;
            position: relative;
            overflow: hidden;
        }
        
        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: var(--gradient);
            opacity: 0.05;
            z-index: -1;
        }
        
        .hero-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }
        
        @media (max-width: 992px) {
            .hero-content {
                grid-template-columns: 1fr;
                gap: 30px;
            }
        }
        
        .hero-text h1 {
            font-family: 'Montserrat', sans-serif;
            font-size: 3.2rem;
            font-weight: 800;
            margin-bottom: 10px;
            background: var(--gradient);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            letter-spacing: -0.5px;
            line-height: 1.2;
        }
        
        .hero-subtitle {
            font-size: 1.8rem;
            color: var(--dark);
            margin-bottom: 20px;
            font-weight: 600;
        }
        
        .hero-info {
            background: white;
            border-radius: 16px;
            padding: 30px;
            box-shadow: var(--card-shadow);
        }
        
        .contact-item {
            display: flex;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 20px;
            border-bottom: 1px solid var(--light-gray);
        }
        
        .contact-item:last-child {
            margin-bottom: 0;
            padding-bottom: 0;
            border-bottom: none;
        }
        
        .contact-icon {
            width: 50px;
            height: 50px;
            background: var(--gradient);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.2rem;
            margin-right: 20px;
            flex-shrink: 0;
        }
        
        .contact-text strong {
            display: block;
            margin-bottom: 5px;
            color: var(--dark);
        }
        
        .contact-text span {
            color: var(--gray);
        }
        
        /* Основная информация */
        .main-info {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            margin-bottom: 60px;
        }
        
        @media (max-width: 768px) {
            .main-info {
                grid-template-columns: 1fr;
            }
        }
        
        .card {
            background: white;
            border-radius: 16px;
            padding: 30px;
            box-shadow: var(--card-shadow);
            border: 1px solid rgba(226, 232, 240, 0.8);
        }
        
        .card-title {
            font-family: 'Montserrat', sans-serif;
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 25px;
            color: var(--dark);
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .card-title i {
            color: var(--primary);
        }
        
        .highlight {
            background: var(--gradient-light);
            padding: 5px 12px;
            border-radius: 6px;
            font-weight: 600;
            color: var(--primary-dark);
            border-left: 3px solid var(--primary);
            display: inline-block;
            margin-bottom: 10px;
        }
        
        /* Карточки навыков с анимацией */
        .skills-section {
            margin-bottom: 60px;
        }
        
        .section-title {
            font-family: 'Montserrat', sans-serif;
            font-size: 2.2rem;
            font-weight: 700;
            margin-bottom: 40px;
            color: var(--dark);
            text-align: center;
            position: relative;
        }
        
        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: var(--gradient);
            border-radius: 2px;
        }
        
        .skills-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 25px;
        }
        
        @media (max-width: 576px) {
            .skills-container {
                grid-template-columns: 1fr;
            }
        }
        
        .skill-card {
            background: white;
            border-radius: 16px;
            padding: 25px;
            box-shadow: var(--card-shadow);
            transition: var(--transition);
            border: 1px solid rgba(226, 232, 240, 0.8);
            position: relative;
            overflow: hidden;
        }
        
        .skill-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 5px;
            background: var(--gradient);
        }
        
        .skill-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px -10px rgba(0, 0, 0, 0.15);
        }
        
        .skill-card h3 {
            font-size: 1.3rem;
            margin-bottom: 15px;
            color: var(--dark);
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .skill-card h3 i {
            color: var(--primary);
        }
        
        /* Сетка инструментов в виде тегов */
        .tools-section {
            margin-bottom: 60px;
        }
        
        .tools-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            margin-top: 25px;
        }
        
        .tool-tag {
            background: var(--gradient-light);
            color: var(--primary-dark);
            padding: 10px 18px;
            border-radius: 50px;
            font-size: 0.95rem;
            font-weight: 500;
            border: 1px solid rgba(37, 99, 235, 0.2);
            transition: var(--transition);
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .tool-tag:hover {
            background: var(--primary);
            color: white;
            transform: translateY(-3px);
        }
        
        .tool-tag i {
            font-size: 0.9rem;
        }
        
        /* Примеры кейсов в выделенных блоках */
        .cases-section {
            margin-bottom: 60px;
        }
        
        .cases-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 30px;
        }
        
        @media (max-width: 768px) {
            .cases-container {
                grid-template-columns: 1fr;
            }
        }
        
        .case-card {
            background: white;
            border-radius: 16px;
            overflow: hidden;
            box-shadow: var(--card-shadow);
            transition: var(--transition);
            border: 1px solid rgba(226, 232, 240, 0.8);
        }
        
        .case-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 40px -10px rgba(0, 0, 0, 0.15);
        }
        
        .case-header {
            background: var(--gradient);
            color: white;
            padding: 25px;
            position: relative;
        }
        
        .case-header h3 {
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 5px;
        }
        
        .case-company {
            font-size: 0.9rem;
            opacity: 0.9;
        }
        
        .case-content {
            padding: 25px;
        }
        
        .case-content p {
            margin-bottom: 15px;
            color: var(--gray);
        }
        
        .case-highlight {
            background: var(--gradient-light);
            padding: 15px;
            border-radius: 10px;
            margin-top: 15px;
            border-left: 4px solid var(--primary);
        }
        
        .case-highlight strong {
            color: var(--primary-dark);
        }
        
        /* Опыт работы */
        .experience-section {
            margin-bottom: 60px;
        }
        
        .timeline {
            position: relative;
            max-width: 900px;
            margin: 0 auto;
        }
        
        .timeline::before {
            content: '';
            position: absolute;
            left: 30px;
            top: 0;
            bottom: 0;
            width: 3px;
            background: var(--light-gray);
        }
        
        @media (min-width: 768px) {
            .timeline::before {
                left: 50%;
                transform: translateX(-50%);
            }
        }
        
        .timeline-item {
            position: relative;
            margin-bottom: 40px;
            padding-left: 70px;
        }
        
        @media (min-width: 768px) {
            .timeline-item {
                width: 50%;
                padding-left: 0;
                padding-right: 40px;
            }
            
            .timeline-item:nth-child(odd) {
                margin-left: auto;
                padding-left: 40px;
                padding-right: 0;
            }
            
            .timeline-item:nth-child(even) {
                text-align: right;
            }
        }
        
        .timeline-marker {
            position: absolute;
            left: 22px;
            top: 0;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: var(--primary);
            border: 4px solid white;
            box-shadow: 0 0 0 3px var(--primary);
            z-index: 1;
        }
        
        @media (min-width: 768px) {
            .timeline-item:nth-child(odd) .timeline-marker {
                left: auto;
                right: -10px;
            }
            
            .timeline-item:nth-child(even) .timeline-marker {
                left: -10px;
            }
        }
        
        .timeline-content {
            background: white;
            border-radius: 12px;
            padding: 25px;
            box-shadow: var(--card-shadow);
        }
        
        .timeline-title {
            font-size: 1.3rem;
            color: var(--dark);
            margin-bottom: 10px;
        }
        
        .timeline-subtitle {
            color: var(--primary);
            font-weight: 600;
            margin-bottom: 15px;
        }
        
        .timeline-details {
            color: var(--gray);
        }
        
        .timeline-period {
            background: var(--gradient-light);
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            color: var(--primary-dark);
            display: inline-block;
            margin-bottom: 10px;
        }
        
        /* Дополнительная информация */
        .additional-info {
            background: white;
            border-radius: 16px;
            padding: 30px;
            margin-bottom: 60px;
            box-shadow: var(--card-shadow);
            border-left: 5px solid var(--primary);
        }
        
        .additional-info h2 {
            font-family: 'Montserrat', sans-serif;
            font-size: 1.8rem;
            margin-bottom: 20px;
            color: var(--dark);
        }
        
        .additional-info p {
            margin-bottom: 15px;
            color: var(--gray);
        }
        
        /* Адаптивность для мобильных устройств */
        @media (max-width: 768px) {
            .hero {
                padding: 50px 0 40px;
            }
            
            .hero-text h1 {
                font-size: 2.2rem;
            }
            
            .hero-subtitle {
                font-size: 1.4rem;
            }
            
            .section-title {
                font-size: 1.8rem;
            }
            
            .hero-info {
                padding: 20px;
            }
            
            .contact-item {
                flex-direction: column;
                align-items: flex-start;
                gap: 10px;
            }
            
            .contact-icon {
                margin-right: 0;
                margin-bottom: 10px;
            }
            
            .card {
                padding: 20px;
            }
        }
        
        @media (max-width: 480px) {
            .hero-text h1 {
                font-size: 1.8rem;
            }
            
            .hero-subtitle {
                font-size: 1.2rem;
            }
            
            .section-title {
                font-size: 1.6rem;
            }
            
            .tool-tag {
                padding: 8px 14px;
                font-size: 0.85rem;
            }
            
            .timeline::before {
                left: 20px;
            }
            
            .timeline-item {
                padding-left: 50px;
            }
            
            .timeline-marker {
                left: 12px;
            }
        }
        
        /* Анимации */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .fade-in {
            opacity: 0;
            animation: fadeIn 0.8s ease forwards;
        }
        
        .delay-1 { animation-delay: 0.1s; }
        .delay-2 { animation-delay: 0.2s; }
        .delay-3 { animation-delay: 0.3s; }
        .delay-4 { animation-delay: 0.4s; }
        
        /* Кнопка для печати/скачивания */
        .print-btn {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 60px;
            height: 60px;
            background: var(--gradient);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            box-shadow: 0 5px 15px rgba(37, 99, 235, 0.3);
            cursor: pointer;
            z-index: 100;
            transition: var(--transition);
        }
        
        .print-btn:hover {
            transform: scale(1.1);
        }
        
        @media (max-width: 768px) {
            .print-btn {
                bottom: 20px;
                right: 20px;
                width: 50px;
                height: 50px;
                font-size: 1.2rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Заголовок с градиентом -->
        <section class="hero fade-in">
            <div class="hero-content">
                <div class="hero-text">
                    <h1>Телегина Ольга Алексеевна</h1>
                    <div class="hero-subtitle">Главный бухгалтер</div>
                    <p style="color: var(--gray); margin-top: 20px;">Опытный главный бухгалтер с более чем 26-летним стажем, специализирующийся на строительной отрасли и оптимизации налогового учета. Эксперт в области внедрения ИИ в бизнес-процессы и восстановления бухгалтерского учета.</p>
                </div>
                
                <div class="hero-info fade-in delay-1">
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-phone"></i>
                        </div>
                        <div class="contact-text">
                            <strong>+7 (912) 9952030</strong>
                            <span>Предпочитаемый способ связи</span>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-envelope"></i>
                        </div>
                        <div class="contact-text">
                            <strong>otelegina@mail.ru</strong>
                            <span>Электронная почта</span>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fab fa-telegram"></i>
                        </div>
                        <div class="contact-text">
                            <strong>@TeleginaOA</strong>
                            <span>Telegram</span>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-map-marker-alt"></i>
                        </div>
                        <div class="contact-text">
                            <strong>Тюмень</strong>
                            <span>Проживает, не готова к переезду, готова к редким командировкам</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>
        
        <!-- Основная информация -->
        <section class="main-info">
            <div class="card fade-in delay-1">
                <h2 class="card-title"><i class="fas fa-bullseye"></i> Цели и предпочтения</h2>
                <p><span class="highlight">Главный бухгалтер</span></p>
                <p><strong>Специализации:</strong> Бухгалтер</p>
                <p><strong>Тип занятости:</strong> Полная занятость</p>
                <p><strong>Формат работы:</strong> На месте работодателя</p>
                <p><strong>Желательное время в пути до работы:</strong> Не имеет значения</p>
                <p><strong>Опыт работы:</strong> 26 лет 11 месяцев</p>
                <p><strong>Гражданство:</strong> Россия, есть разрешение на работу: Россия</p>
            </div>
            
            <div class="card fade-in delay-2">
                <h2 class="card-title"><i class="fas fa-user-tie"></i> Личная информация</h2>
                <p><strong>Пол:</strong> Женщина</p>
                <p><strong>Возраст:</strong> 45 лет</p>
                <p><strong>Дата рождения:</strong> 21 декабря 1980</p>
                <p><strong>Опыт вождения:</strong> Имеется собственный автомобиль, права категории B</p>
                <p><strong>Образование:</strong> Высшее</p>
                <p><strong>ВУЗ:</strong> Тюменский государственный университет, Финансы и кредит</p>
            </div>
        </section>
        
        <!-- Ключевые навыки в карточках -->
        <section class="skills-section">
            <h2 class="section-title fade-in">Ключевые навыки</h2>
            <div class="skills-container">
                <div class="skill-card fade-in delay-1">
                    <h3><i class="fas fa-calculator"></i> Бухгалтерский учет</h3>
                    <p>Полный цикл бухгалтерского и налогового учета, подготовка отчетности, аудит, знание ПБУ и ФСБУ.</p>
                </div>
                
                <div class="skill-card fade-in delay-2">
                    <h3><i class="fas fa-chart-line"></i> Налоговый учет и оптимизация</h3>
                    <p>Оптимизация налогообложения, налоговое планирование, сопровождение проверок, работа с НДС.</p>
                </div>
                
                <div class="skill-card fade-in delay-3">
                    <h3><i class="fas fa-users-cog"></i> Управление и руководство</h3>
                    <p>Руководство бухгалтерской службой, постановка бизнес-процессов, обучение персонала, согласование договоров.</p>
                </div>
            </div>
        </section>
        
        <!-- Инструменты и технологии -->
        <section class="tools-section">
            <h2 class="section-title fade-in">Инструменты и технологии</h2>
            <div class="card fade-in delay-1">
                <div class="tools-grid">
                    <span class="tool-tag"><i class="fas fa-desktop"></i> 1С:Бухгалтерия</span>
                    <span class="tool-tag"><i class="fas fa-users"></i> 1С:Зарплата и управление персоналом</span>
                    <span class="tool-tag"><i class="fas fa-shopping-cart"></i> 1С:Торговля</span>
                    <span class="tool-tag"><i class="fas fa-building"></i> 1С:Предприятие 8</span>
                    <span class="tool-tag"><i class="fas fa-file-contract"></i> Контур-Экстерн</span>
                    <span class="tool-tag"><i class="fas fa-exchange-alt"></i> СБиС</span>
                    <span class="tool-tag"><i class="fas fa-file-signature"></i> Диадок</span>
                    <span class="tool-tag"><i class="fas fa-file-export"></i> Электронный документооборот</span>
                    <span class="tool-tag"><i class="fas fa-balance-scale"></i> Консультант Плюс</span>
                    <span class="tool-tag"><i class="fas fa-gavel"></i> Гарант</span>
                    <span class="tool-tag"><i class="fas fa-book"></i> Система Главбух</span>
                    <span class="tool-tag"><i class="fas fa-cogs"></i> Битрикс</span>
                    <span class="tool-tag"><i class="fas fa-percentage"></i> НДС+</span>
                </div>
            </div>
        </section>
        
        <!-- Ключевые кейсы и достижения -->
        <section class="cases-section">
            <h2 class="section-title fade-in">Ключевые достижения</h2>
            <div class="cases-container">
                <div class="case-card fade-in delay-1">
                    <div class="case-header">
                        <h3>Внедрение ИИ в бизнес-процессы</h3>
                        <div class="case-company">Специализированный застройщик</div>
                    </div>
                    <div class="case-content">
                        <p>Внедрение искусственного интеллекта в бизнес-процессы и управленческой тактики, разработка форм управленческого учета.</p>
                        <div class="case-highlight">
                            <strong>Результат:</strong> Повышение эффективности финансового управления строительным холдингом.
                        </div>
                    </div>
                </div>
                
                <div class="case-card fade-in delay-2">
                    <div class="case-header">
                        <h3>Оптимизация налогообложения</h3>
                        <div class="case-company">ВМ Недвижимость</div>
                    </div>
                    <div class="case-content">
                        <p>Оптимизировано налогообложение путем оспаривания кадастровой стоимости недвижимых объектов, правильного присвоения ОКОФ.</p>
                        <div class="case-highlight">
                            <strong>Результат:</strong> Существенное снижение налоговой нагрузки на компанию.
                        </div>
                    </div>
                </div>
                
                <div class="case-card fade-in delay-3">
                    <div class="case-header">
                        <h3>Восстановление учета</h3>
                        <div class="case-company">ООО Форсаер-Тюмень</div>
                    </div>
                    <div class="case-content">
                        <p>Восстановление учета за прошлые периоды со сдачей уточненных деклараций. Успешное прохождение налоговых и аудиторских проверок.</p>
                        <div class="case-highlight">
                            <strong>Результат:</strong> Приведение бухгалтерии в полное соответствие с законодательством.
                        </div>
                    </div>
                </div>
            </div>
        </section>
        
        <!-- Опыт работы -->
        <section class="experience-section">
            <h2 class="section-title fade-in">Опыт работы</h2>
            <div class="timeline">
                <div class="timeline-item fade-in delay-1">
                    <div class="timeline-marker"></div>
                    <div class="timeline-content">
                        <div class="timeline-period">Текущее место работы</div>
                        <h3 class="timeline-title">Специализированный застройщик</h3>
                        <div class="timeline-subtitle">Генеральный директор и главный бухгалтер</div>
                        <p class="timeline-details">Руководство персоналом и организация работы группы компаний, занимающихся строительством многоквартирных домов. Разработка и реализация стратегии развития предприятия, анализ и согласование заключаемых договоров.</p>
                    </div>
                </div>
                
                <div class="timeline-item fade-in delay-2">
                    <div class="timeline-marker"></div>
                    <div class="timeline-content">
                        <h3 class="timeline-title">Специализированный застройщик</h3>
                        <div class="timeline-subtitle">Главный бухгалтер</div>
                        <p class="timeline-details">Участие в разработке схемы работы в строительном холдинге, анализ налоговых рисков, постановка бухгалтерского и налогового учёта с учётом требований градостроительного кодекса и 214-ФЗ.</p>
                    </div>
                </div>
                
                <div class="timeline-item fade-in delay-3">
                    <div class="timeline-marker"></div>
                    <div class="timeline-content">
                        <h3 class="timeline-title">ВМ Недвижимость</h3>
                        <div class="timeline-subtitle">Главный бухгалтер</div>
                        <p class="timeline-details">Ведение бухгалтерского и налогового учёта (ОСНО, УСН). Анализ и восстановление учёта, составлена учётная политика. Оптимизировано налогообложение.</p>
                    </div>
                </div>
            </div>
        </section>
        
        <!-- Дополнительная информация -->
        <section class="additional-info fade-in delay-4">
            <h2>Дополнительная информация</h2>
            <p>Опыт работы на руководящих должностях с 2006 года. Постоянно обучаюсь, повышаю квалификацию ежегодно, имею аттестат профессионального бухгалтера.</p>
            <p>Оптимизирую расходы на уплату налогов, используя максимум легальных инструментов: налоговые льготы, правильная структура бизнеса, агентские договора, налоговые вычеты.</p>
            <p>Восстановлю учет, помогу наладить учет во вновь образованной организации на любой системе налогообложения, систематизирую документооборот и выстрою процесс взаимодействия между отделами.</p>
            <p>В сентябре 2019 года стала победителем в конкурсе 1С:ИТС, присвоен статус "Лучший пользователь 1С". Обучение и подготовка кадров в области бухгалтерского учёта.</p>
        </section>
    </div>
    
    <!-- Кнопка для печати -->
    <div class="print-btn" onclick="window.print()">
        <i class="fas fa-print"></i>
    </div>

    <script>
        // Анимация элементов при прокрутке
        document.addEventListener('DOMContentLoaded', function() {
            const fadeElements = document.querySelectorAll('.fade-in');
            
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.style.opacity = 1;
                        entry.target.style.transform = 'translateY(0)';
                    }
                });
            }, { threshold: 0.1 });
            
            fadeElements.forEach(el => {
                el.style.opacity = 0;
                el.style.transform = 'translateY(20px)';
                el.style.transition = 'opacity 0.8s ease, transform 0.8s ease';
                observer.observe(el);
            });
            
            // Анимация карточек навыков при наведении
            const skillCards = document.querySelectorAll('.skill-card');
            skillCards.forEach(card => {
                card.addEventListener('mouseenter', function() {
                    this.style.transform = 'translateY(-10px)';
                });
                
                card.addEventListener('mouseleave', function() {
                    this.style.transform = 'translateY(0)';
                });
            });
            
            // Анимация тегов инструментов
            const toolTags = document.querySelectorAll('.tool-tag');
            toolTags.forEach(tag => {
                tag.addEventListener('mouseenter', function() {
                    this.style.transform = 'translateY(-3px)';
                });
                
                tag.addEventListener('mouseleave', function() {
                    this.style.transform = 'translateY(0)';
                });
            });
            
            // Анимация карточек кейсов
            const caseCards = document.querySelectorAll('.case-card');
            caseCards.forEach(card => {
                card.addEventListener('mouseenter', function() {
                    this.style.transform = 'translateY(-8px)';
                });
                
                card.addEventListener('mouseleave', function() {
                    this.style.transform = 'translateY(0)';
                });
            });
        });
        
        // Адаптация для мобильных устройств
        function checkMobile() {
            if (window.innerWidth <= 768) {
                document.body.classList.add('mobile');
            } else {
                document.body.classList.remove('mobile');
            }
        }
        
        window.addEventListener('load', checkMobile);
        window.addEventListener('resize', checkMobile);
    </script>
</body>
</html>
