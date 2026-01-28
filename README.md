<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Телегина Ольга Алексеевна - Главный бухгалтер</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Montserrat:wght@500;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #4f46e5;
            --primary-dark: #3730a3;
            --secondary: #0ea5e9;
            --accent: #8b5cf6;
            --success: #10b981;
            --warning: #f59e0b;
            --dark: #1e293b;
            --light: #f8fafc;
            --gray: #64748b;
            --light-gray: #e2e8f0;
            --gradient: linear-gradient(135deg, #4f46e5 0%, #8b5cf6 50%, #0ea5e9 100%);
            --gradient-light: linear-gradient(135deg, rgba(79, 70, 229, 0.1) 0%, rgba(139, 92, 246, 0.1) 50%, rgba(14, 165, 233, 0.1) 100%);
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
            padding-bottom: 60px;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Заголовок с градиентом и прозрачностью */
        .hero {
            text-align: center;
            padding: 80px 20px 60px;
            background: var(--gradient-light);
            margin-bottom: 60px;
            border-radius: 0 0 30px 30px;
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
        
        .hero h1 {
            font-family: 'Montserrat', sans-serif;
            font-size: 3.2rem;
            font-weight: 800;
            margin-bottom: 10px;
            background: var(--gradient);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            letter-spacing: -0.5px;
        }
        
        .hero-subtitle {
            font-size: 1.5rem;
            color: var(--dark);
            margin-bottom: 30px;
            font-weight: 600;
        }
        
        .hero-info {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
            margin-top: 30px;
        }
        
        .info-item {
            display: flex;
            align-items: center;
            gap: 10px;
            background: white;
            padding: 12px 20px;
            border-radius: 50px;
            box-shadow: var(--card-shadow);
            font-weight: 500;
        }
        
        .info-item i {
            color: var(--primary);
        }
        
        /* Основная информация и контакты */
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
        
        .contact-list {
            list-style: none;
        }
        
        .contact-list li {
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .contact-list i {
            width: 24px;
            color: var(--primary);
        }
        
        .highlight {
            background: var(--gradient-light);
            padding: 5px 12px;
            border-radius: 6px;
            font-weight: 600;
            color: var(--primary-dark);
            border-left: 3px solid var(--primary);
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
        .tools-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            margin-top: 15px;
        }
        
        .tool-tag {
            background: var(--gradient-light);
            color: var(--primary-dark);
            padding: 8px 16px;
            border-radius: 50px;
            font-size: 0.9rem;
            font-weight: 500;
            border: 1px solid rgba(79, 70, 229, 0.2);
            transition: var(--transition);
        }
        
        .tool-tag:hover {
            background: var(--primary);
            color: white;
            transform: scale(1.05);
        }
        
        /* Примеры кейсов в выделенных блоках */
        .cases-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 30px;
            margin-bottom: 60px;
        }
        
        .case-card {
            background: white;
            border-radius: 16px;
            overflow: hidden;
            box-shadow: var(--card-shadow);
            transition: var(--transition);
        }
        
        .case-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 40px -10px rgba(0, 0, 0, 0.15);
        }
        
        .case-header {
            background: var(--gradient);
            color: white;
            padding: 20px;
            position: relative;
        }
        
        .case-header h3 {
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 5px;
        }
        
        .case-period {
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
        .timeline {
            position: relative;
            max-width: 1000px;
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
        
        /* Дополнительная информация */
        .additional-info {
            background: white;
            border-radius: 16px;
            padding: 30px;
            margin-top: 60px;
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
        
        /* Адаптивность */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .hero-subtitle {
                font-size: 1.2rem;
            }
            
            .section-title {
                font-size: 1.8rem;
            }
            
            .cases-container {
                grid-template-columns: 1fr;
            }
            
            .skills-container {
                grid-template-columns: 1fr;
            }
        }
        
        @media (max-width: 480px) {
            .hero h1 {
                font-size: 2rem;
            }
            
            .card {
                padding: 20px;
            }
            
            .info-item {
                width: 100%;
                justify-content: center;
            }
        }
        
        /* Анимации */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .fade-in {
            animation: fadeIn 0.8s ease forwards;
        }
        
        .delay-1 { animation-delay: 0.1s; }
        .delay-2 { animation-delay: 0.2s; }
        .delay-3 { animation-delay: 0.3s; }
        .delay-4 { animation-delay: 0.4s; }
    </style>
</head>
<body>
    <div class="container">
        <!-- Заголовок с градиентом -->
        <header class="hero fade-in">
            <h1>Телегина Ольга Алексеевна</h1>
            <div class="hero-subtitle">Главный бухгалтер</div>
            <div class="hero-info">
                <div class="info-item">
                    <i class="fas fa-venus"></i>
                    <span>Женщина, 45 лет</span>
                </div>
                <div class="info-item">
                    <i class="fas fa-birthday-cake"></i>
                    <span>Родилась 21 декабря 1980</span>
                </div>
                <div class="info-item">
                    <i class="fas fa-map-marker-alt"></i>
                    <span>Проживает: Тюмень</span>
                </div>
            </div>
        </header>
        
        <!-- Основная информация и контакты -->
        <section class="main-info">
            <div class="card fade-in delay-1">
                <h2 class="card-title"><i class="fas fa-id-card"></i> Контакты</h2>
                <ul class="contact-list">
                    <li><i class="fas fa-phone"></i> <strong>+7 (912) 9952030</strong> — предпочитаемый способ связи</li>
                    <li><i class="fas fa-envelope"></i> otelegina@mail.ru</li>
                    <li><i class="fab fa-telegram"></i> telegram: @TeleginaOA</li>
                    <li><i class="fas fa-passport"></i> Гражданство: Россия, есть разрешение на работу: Россия</li>
                    <li><i class="fas fa-suitcase"></i> Не готова к переезду, готова к редким командировкам</li>
                    <li><i class="fas fa-car"></i> Имеется собственный автомобиль, права категории B</li>
                </ul>
            </div>
            
            <div class="card fade-in delay-2">
                <h2 class="card-title"><i class="fas fa-bullseye"></i> Цели</h2>
                <p style="margin-bottom: 20px;"><span class="highlight">Главный бухгалтер</span></p>
                <p><strong>Специализации:</strong> Бухгалтер</p>
                <p><strong>Тип занятости:</strong> полная занятость</p>
                <p><strong>Формат работы:</strong> на месте работодателя</p>
                <p><strong>Желательное время в пути до работы:</strong> не имеет значения</p>
                <p><strong>Опыт работы:</strong> 26 лет 11 месяцев</p>
            </div>
        </section>
        
        <!-- Навыки в карточках -->
        <section class="skills-section">
            <h2 class="section-title fade-in">Ключевые навыки</h2>
            <div class="skills-container">
                <div class="skill-card fade-in delay-1">
                    <h3><i class="fas fa-calculator"></i> Бухгалтерский учет</h3>
                    <p>Полный цикл бухгалтерского и налогового учета, подготовка отчетности, аудит.</p>
                    <div class="tools-grid">
                        <span class="tool-tag">1С:Бухгалтерия</span>
                        <span class="tool-tag">1С:Зарплата</span>
                        <span class="tool-tag">Бухгалтерская отчетность</span>
                        <span class="tool-tag">ПБУ 18/02</span>
                        <span class="tool-tag">ФСБУ</span>
                    </div>
                </div>
                
                <div class="skill-card fade-in delay-2">
                    <h3><i class="fas fa-chart-line"></i> Налоговый учет</h3>
                    <p>Оптимизация налогообложения, налоговое планирование, сопровождение проверок.</p>
                    <div class="tools-grid">
                        <span class="tool-tag">Налоговая отчетность</span>
                        <span class="tool-tag">Оптимизация налогообложения</span>
                        <span class="tool-tag">Налоговые проверки</span>
                        <span class="tool-tag">Налоговое законодательство</span>
                        <span class="tool-tag">НДС+</span>
                    </div>
                </div>
                
                <div class="skill-card fade-in delay-3">
                    <h3><i class="fas fa-users-cog"></i> Управление</h3>
                    <p>Руководство бухгалтерской службой, постановка бизнес-процессов, обучение персонала.</p>
                    <div class="tools-grid">
                        <span class="tool-tag">Руководство коллективом</span>
                        <span class="tool-tag">Управление бухгалтерией</span>
                        <span class="tool-tag">Внутренний контроль</span>
                        <span class="tool-tag">Согласование договоров</span>
                        <span class="tool-tag">Моделирование бизнес-процессов</span>
                    </div>
                </div>
            </div>
        </section>
        
        <!-- Ключевые кейсы -->
        <section>
            <h2 class="section-title fade-in">Ключевые достижения</h2>
            <div class="cases-container">
                <div class="case-card fade-in delay-1">
                    <div class="case-header">
                        <h3>Внедрение ИИ в бизнес-процессы</h3>
                        <div class="case-period">Специализированный застройщик</div>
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
                        <div class="case-period">ВМ Недвижимость</div>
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
                        <div class="case-period">ООО Форсаер-Тюмень</div>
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
        <section style="margin-top: 60px;">
            <h2 class="section-title fade-in">Опыт работы</h2>
            <div class="timeline">
                <div class="timeline-item fade-in delay-1">
                    <div class="timeline-marker"></div>
                    <div class="timeline-content">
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
        
        <!-- Инструменты -->
        <section style="margin-top: 60px;">
            <h2 class="section-title fade-in">Инструменты и технологии</h2>
            <div class="card fade-in delay-1">
                <div class="tools-grid" style="justify-content: center;">
                    <span class="tool-tag">1С:Бухгалтерия</span>
                    <span class="tool-tag">1С:Зарплата и управление персоналом</span>
                    <span class="tool-tag">1С:Торговля</span>
                    <span class="tool-tag">1С:Предприятие 8</span>
                    <span class="tool-tag">Контур-Экстерн</span>
                    <span class="tool-tag">СБиС</span>
                    <span class="tool-tag">Диадок</span>
                    <span class="tool-tag">Электронный документооборот</span>
                    <span class="tool-tag">Консультант Плюс</span>
                    <span class="tool-tag">Гарант</span>
                    <span class="tool-tag">Система Главбух</span>
                    <span class="tool-tag">Битрикс</span>
                </div>
            </div>
        </section>
        
        <!-- Дополнительная информация -->
        <section class="additional-info fade-in delay-2">
            <h2>Дополнительная информация</h2>
            <p>Опыт работы на руководящих должностях с 2006 года. Постоянно обучаюсь, повышаю квалификацию ежегодно, имею аттестат профессионального бухгалтера.</p>
            <p>Оптимизирую расходы на уплату налогов, используя максимум легальных инструментов: налоговые льготы, правильная структура бизнеса, агентские договора, налоговые вычеты.</p>
            <p>Восстановлю учет, помогу наладить учет во вновь образованной организации на любой системе налогообложения, систематизирую документооборот и выстрою процесс взаимодействия между отделами.</p>
            <p>В сентябре 2019 года стала победителем в конкурсе 1С:ИТС, присвоен статус "Лучший пользователь 1С". Обучение и подготовка кадров в области бухгалтерского учёта.</p>
        </section>
    </div>

    <script>
        // Добавляем анимации при прокрутке
        document.addEventListener('DOMContentLoaded', function() {
            const fadeElements = document.querySelectorAll('.fade-in');
            
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.style.opacity = 1;
                        entry.target.style.transform = 'translateY(0)';
                    }
                });
            }, {
                threshold: 0.1
            });
            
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
                    this.style.transform = 'scale(1.05)';
                });
                
                tag.addEventListener('mouseleave', function() {
                    this.style.transform = 'scale(1)';
                });
            });
        });
    </script>
</body>
</html>
