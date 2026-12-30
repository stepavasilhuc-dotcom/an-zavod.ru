[index.html.html](https://github.com/user-attachments/files/37012579/index.html.html)
<!DOCTYPE html>
<html lang="ru" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Центр реабилитации «Воля» — с. Александро-Невский Завод</title>
  <link rel="icon" type="image/jpeg" href="https://i.postimg.cc/PrR6NgFH/An-zavod.jpg" />
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            cream: '#FBF8F3',
            sand: '#F2ECE1',
            emerald: {
              deep: '#133C32',
              mid: '#1F5648',
              soft: '#E6EFEA',
            },
            sage: '#7A9A8B',
            terracotta: {
              DEFAULT: '#C86D51',
              hover: '#B25A40',
            },
            ink: '#1C2522',
          },
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
        },
      },
    };
  </script>
</head>
<body class="bg-cream text-ink font-sans antialiased selection:bg-emerald-soft selection:text-emerald-deep">

  <!-- Шапка сайта -->
  <header class="sticky top-0 z-50 bg-cream/95 backdrop-blur-md border-b border-emerald-deep/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
      <a href="#" class="flex items-center gap-3 shrink-0">
        <img
          src="https://i.postimg.cc/PrR6NgFH/An-zavod.jpg"
          alt="Логотип Центр реабилитации Воля АН-Завод"
          class="w-12 h-12 rounded-xl object-cover shadow-sm border border-emerald-deep/10"
        />
        <div class="leading-tight">
          <div class="font-extrabold text-lg text-emerald-deep tracking-tight">ВОЛЯ</div>
          <div class="text-[11px] font-semibold uppercase tracking-wider text-sage">с. АН-Завод • ОГБУ</div>
        </div>
      </a>

      <nav class="hidden lg:flex items-center gap-6 text-sm font-medium text-ink/80">
        <a href="#for-whom" class="hover:text-emerald-deep transition">Для кого мы</a>
        <a href="#methods" class="hover:text-emerald-deep transition">Методы</a>
        <a href="#steps" class="hover:text-emerald-deep transition">Этапы пути</a>
        <a href="#team" class="hover:text-emerald-deep transition">Специалисты</a>
        <a href="#partners" class="hover:text-emerald-deep transition">Партнёры</a>
        <a href="#faq" class="hover:text-emerald-deep transition">Вопросы</a>
        <a href="#contacts" class="hover:text-emerald-deep transition">Контакты</a>
      </nav>

      <div class="flex items-center gap-3">
        <button
          onclick="openModal()"
          class="hidden sm:inline-flex items-center gap-2 bg-terracotta hover:bg-terracotta-hover text-white text-sm font-semibold px-5 py-2.5 rounded-full shadow-sm transition"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
          </svg>
          Анонимная консультация
        </button>

        <button
          id="mobileMenuBtn"
          aria-label="Открыть меню"
          class="lg:hidden p-2 rounded-xl border border-emerald-deep/15 text-emerald-deep hover:bg-emerald-soft transition"
        >
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
          </svg>
        </button>
      </div>
    </div>

    <!-- Мобильное меню -->
    <div id="mobileMenu" class="hidden lg:hidden bg-cream border-t border-emerald-deep/10 px-4 py-4 space-y-2 shadow-lg">
      <a href="#for-whom" class="block py-2 px-3 rounded-lg hover:bg-emerald-soft font-medium">Для кого мы</a>
      <a href="#methods" class="block py-2 px-3 rounded-lg hover:bg-emerald-soft font-medium">Методы</a>
      <a href="#steps" class="block py-2 px-3 rounded-lg hover:bg-emerald-soft font-medium">Этапы пути</a>
      <a href="#team" class="block py-2 px-3 rounded-lg hover:bg-emerald-soft font-medium">Специалисты</a>
      <a href="#partners" class="block py-2 px-3 rounded-lg hover:bg-emerald-soft font-medium">Партнёры</a>
      <a href="#faq" class="block py-2 px-3 rounded-lg hover:bg-emerald-soft font-medium">Вопросы</a>
      <a href="#contacts" class="block py-2 px-3 rounded-lg hover:bg-emerald-soft font-medium">Контакты</a>
      <button
        onclick="openModal()"
        class="w-full mt-2 bg-terracotta text-white font-semibold py-3 rounded-full"
      >
        Анонимная консультация
      </button>
    </div>
  </header>

  <!-- Полноэкранный Hero-блок -->
  <section class="relative w-full min-h-[calc(100vh-80px)] flex items-center overflow-hidden">
    <img
      src="https://i.postimg.cc/3Rqy2ZMJ/Gemini-Generated-Image-60b950924d4c2727.jpg"
      alt="Счастливая семья на природе"
      class="absolute inset-0 w-full h-full object-cover object-[center_20%]"
    />
    <div class="absolute inset-0 bg-gradient-to-r from-cream/95 via-cream/75 to-transparent"></div>

    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 w-full">
      <div class="max-w-2xl">
        <div class="inline-flex items-center gap-2 bg-white/85 backdrop-blur-sm border border-emerald-deep/10 text-emerald-deep text-xs font-semibold px-4 py-2 rounded-full mb-6 shadow-sm">
          <span class="w-2 h-2 rounded-full bg-terracotta"></span>
          ОГБУ «РЦППИСРМ «Воля» • с. Александро-Невский Завод
        </div>

        <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-emerald-deep leading-[1.08] tracking-tight mb-6">
          Перезагрузка жизни.<br />
          Безопасное пространство<br />
          для тех, кто готов меняться
        </h1>

        <p class="text-lg sm:text-xl text-ink/85 leading-relaxed mb-8 max-w-xl">
          Бесплатная государственная социальная реабилитация и психологическая помощь для молодежи, подростков и их семей в Иркутской области. Анонимно. С уважением. Без осуждения.
        </p>

        <div class="flex flex-col sm:flex-row gap-4">
          <button
            onclick="selectAudience('youth')"
            class="bg-terracotta hover:bg-terracotta-hover text-white font-semibold px-8 py-4 rounded-full shadow-lg shadow-terracotta/25 transition text-center"
          >
            Я хочу изменить жизнь →
          </button>
          <button
            onclick="selectAudience('parents')"
            class="bg-white/90 hover:bg-white text-emerald-deep border border-emerald-deep/20 font-semibold px-8 py-4 rounded-full shadow-sm transition text-center"
          >
            Я родитель / близкий
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- Информационная панель под Hero -->
  <section class="bg-emerald-deep text-white py-10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-12 gap-8 items-center">
      <div class="md:col-span-4">
        <div class="text-xs uppercase tracking-widest text-sage font-semibold mb-2">Эко-пространство • 14–35 лет</div>
        <h2 class="text-2xl sm:text-3xl font-bold leading-snug">
          Это не мрачная клиника.<br />Это место, где тебя слышат.
        </h2>
        <p class="text-white/75 mt-2 text-sm sm:text-base">
          Свежий воздух, природа Куйтунского района, спорт, честные разговоры без нотаций и поддержка специалистов, которые на твоей стороне.
        </p>
      </div>
      <div class="md:col-span-5 grid grid-cols-3 gap-3 sm:gap-4">
        <div class="bg-white/10 rounded-2xl p-4">
          <div class="text-2xl sm:text-3xl font-extrabold">0 ₽</div>
          <div class="text-[11px] sm:text-xs text-white/75 mt-1">Стоимость курса для жителей области</div>
        </div>
        <div class="bg-white/10 rounded-2xl p-4">
          <div class="text-2xl sm:text-3xl font-extrabold">24/7</div>
          <div class="text-[11px] sm:text-xs text-white/75 mt-1">Круглосуточное наблюдение</div>
        </div>
        <div class="bg-white/10 rounded-2xl p-4">
          <div class="text-2xl sm:text-3xl font-extrabold">Анонимно</div>
          <div class="text-[11px] sm:text-xs text-white/75 mt-1">Конфиденциальное обращение</div>
        </div>
      </div>
      <div class="md:col-span-3 flex md:justify-end">
        <a
          href="tel:+79140010728"
          class="w-full md:w-auto inline-flex items-center justify-center gap-3 bg-terracotta hover:bg-terracotta-hover text-white font-semibold px-6 py-4 rounded-2xl transition shadow-md"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
          </svg>
          <div>
            <div class="text-[10px] uppercase tracking-wider text-white/80">Горячая линия</div>
            <div class="text-sm font-bold">+7 (914) 001-07-28</div>
          </div>
        </a>
      </div>
    </div>
  </section>

  <!-- Для кого мы -->
  <section id="for-whom" class="py-20 bg-cream">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-2xl mx-auto mb-10">
        <span class="text-xs font-bold uppercase tracking-widest text-terracotta">Два маршрута помощи</span>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-deep mt-2">С кем мы работаем</h2>
        <p class="text-ink/70 mt-3">Мы понимаем, что зависимость затрагивает не только одного человека, но и всю семью. Выберите вашу ситуацию:</p>
      </div>

      <div class="flex justify-center mb-10">
        <div class="inline-flex bg-sand p-1.5 rounded-full border border-emerald-deep/10">
          <button
            id="tabYouth"
            onclick="switchTab('youth')"
            class="px-6 py-2.5 rounded-full text-sm font-semibold transition bg-emerald-deep text-white shadow-sm"
          >
            Для подростков и молодёжи
          </button>
          <button
            id="tabParents"
            onclick="switchTab('parents')"
            class="px-6 py-2.5 rounded-full text-sm font-semibold transition text-emerald-deep hover:bg-white/60"
          >
            Для родителей и близких
          </button>
        </div>
      </div>

      <div id="contentYouth" class="grid md:grid-cols-3 gap-6">
        <div class="bg-white rounded-3xl p-7 border border-emerald-deep/10 shadow-sm">
          <div class="w-12 h-12 rounded-2xl bg-emerald-soft text-emerald-deep flex items-center justify-center font-bold text-xl mb-5">01</div>
          <h3 class="font-bold text-xl text-emerald-deep mb-2">Устал от замкнутого круга</h3>
          <p class="text-ink/75 text-sm leading-relaxed">Алкоголь, наркотики, вейпы или токсичное окружение забирают силы, деньги и мечты. Здесь не будут читать нотации — помогут найти опору внутри себя.</p>
        </div>
        <div class="bg-white rounded-3xl p-7 border border-emerald-deep/10 shadow-sm">
          <div class="w-12 h-12 rounded-2xl bg-emerald-soft text-emerald-deep flex items-center justify-center font-bold text-xl mb-5">02</div>
          <h3 class="font-bold text-xl text-emerald-deep mb-2">Живое комьюнити</h3>
          <p class="text-ink/75 text-sm leading-relaxed">Спорт, творческие мастерские, походы, настольные игры, трудотерапия и трезвые ребята рядом, которые проходят похожий путь.</p>
        </div>
        <div class="bg-white rounded-3xl p-7 border border-emerald-deep/10 shadow-sm">
          <div class="w-12 h-12 rounded-2xl bg-emerald-soft text-emerald-deep flex items-center justify-center font-bold text-xl mb-5">03</div>
          <h3 class="font-bold text-xl text-emerald-deep mb-2">Возврат к целям</h3>
          <p class="text-ink/75 text-sm leading-relaxed">Помогаем восстановить учёбу, наладить отношения с родителями, освоить полезные навыки и уверенно выйти в самостоятельную трезвую жизнь.</p>
        </div>
      </div>

      <div id="contentParents" class="hidden grid md:grid-cols-3 gap-6">
        <div class="bg-white rounded-3xl p-7 border border-emerald-deep/10 shadow-sm">
          <div class="w-12 h-12 rounded-2xl bg-sand text-terracotta flex items-center justify-center font-bold text-xl mb-5">01</div>
          <h3 class="font-bold text-xl text-emerald-deep mb-2">Тревога и бессилие</h3>
          <p class="text-ink/75 text-sm leading-relaxed">Если разговоры не помогают, а доверие разрушено — мы подскажем, как выстроить здоровые границы и мотивировать близкого на помощь.</p>
        </div>
        <div class="bg-white rounded-3xl p-7 border border-emerald-deep/10 shadow-sm">
          <div class="w-12 h-12 rounded-2xl bg-sand text-terracotta flex items-center justify-center font-bold text-xl mb-5">02</div>
          <h3 class="font-bold text-xl text-emerald-deep mb-2">Работа с созависимостью</h3>
          <p class="text-ink/75 text-sm leading-relaxed">Проводим индивидуальные консультации и семейные группы поддержки для родителей, жён и близких. Вы тоже заслуживаете заботы и восстановления.</p>
        </div>
        <div class="bg-white rounded-3xl p-7 border border-emerald-deep/10 shadow-sm">
          <div class="w-12 h-12 rounded-2xl bg-sand text-terracotta flex items-center justify-center font-bold text-xl mb-5">03</div>
          <h3 class="font-bold text-xl text-emerald-deep mb-2">Безопасность 24/7</h3>
          <p class="text-ink/75 text-sm leading-relaxed">Бесплатная программа, круглосуточное наблюдение, прозрачный режим дня, официальные специалисты и регулярная обратная связь для семьи.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Методы психотерапии -->
  <section id="methods" class="py-20 bg-sand/60">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="max-w-2xl mb-12">
        <span class="text-xs font-bold uppercase tracking-widest text-terracotta">Научный и человечный подход</span>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-deep mt-2">Современные методы работы</h2>
        <p class="text-ink/75 mt-3">Мы сочетаем доказательную психотерапию, социальную адаптацию и поддержку сообщества.</p>
      </div>

      <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <div class="bg-white rounded-3xl p-7 border border-emerald-deep/10">
          <h3 class="font-bold text-lg text-emerald-deep mb-2">КПТ (Когнитивно-поведенческая терапия)</h3>
          <p class="text-sm text-ink/75 leading-relaxed">Помогает распознать триггеры срыва, изменить разрушительные мысли и выработать здоровые реакции на стресс.</p>
        </div>
        <div class="bg-white rounded-3xl p-7 border border-emerald-deep/10">
          <h3 class="font-bold text-lg text-emerald-deep mb-2">Индивидуальная психотерапия</h3>
          <p class="text-sm text-ink/75 leading-relaxed">Конфиденциальные встречи с психологом для проработки травм, тревожности, чувства вины и поиска внутренней мотивации.</p>
        </div>
        <div class="bg-white rounded-3xl p-7 border border-emerald-deep/10">
          <h3 class="font-bold text-lg text-emerald-deep mb-2">Групповая терапия и тренинги</h3>
          <p class="text-sm text-ink/75 leading-relaxed">Развитие навыков общения, эмоционального интеллекта, умения говорить «нет» и просить о помощи в безопасном кругу.</p>
        </div>
        <div class="bg-white rounded-3xl p-7 border border-emerald-deep/10">
          <h3 class="font-bold text-lg text-emerald-deep mb-2">Семейная системная терапия</h3>
          <p class="text-sm text-ink/75 leading-relaxed">Работа с созависимостью, восстановление доверия и здоровых границ между подростком и родителями.</p>
        </div>
        <div class="bg-white rounded-3xl p-7 border border-emerald-deep/10">
          <h3 class="font-bold text-lg text-emerald-deep mb-2">Арт-терапия и телесные практики</h3>
          <p class="text-sm text-ink/75 leading-relaxed">Безопасный способ выразить сложные эмоции через творчество, дыхательные техники и физическую активность.</p>
        </div>
        <div class="bg-white rounded-3xl p-7 border border-emerald-deep/10">
          <h3 class="font-bold text-lg text-emerald-deep mb-2">Социальная ресоциализация</h3>
          <p class="text-sm text-ink/75 leading-relaxed">Восстановление режима дня, трудовые навыки, волонтёрство, профориентация и сопровождение после выпуска.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Этапы пути -->
  <section id="steps" class="py-20 bg-cream">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-2xl mx-auto mb-14">
        <span class="text-xs font-bold uppercase tracking-widest text-terracotta">Прозрачный маршрут</span>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-deep mt-2">4 этапа восстановления</h2>
      </div>

      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <div class="bg-white rounded-3xl p-6 border border-emerald-deep/10">
          <div class="text-4xl font-extrabold text-emerald-soft mb-4">1</div>
          <h3 class="font-bold text-lg text-emerald-deep mb-2">Анонимный звонок</h3>
          <p class="text-sm text-ink/75">Знакомимся, отвечаем на вопросы, снимаем тревогу и согласуем первую консультацию.</p>
        </div>
        <div class="bg-white rounded-3xl p-6 border border-emerald-deep/10">
          <div class="text-4xl font-extrabold text-emerald-soft mb-4">2</div>
          <h3 class="font-bold text-lg text-emerald-deep mb-2">Адаптация</h3>
          <p class="text-sm text-ink/75">Мягкое знакомство с режимом, наставниками и группой. Диагностика состояния и постановка целей.</p>
        </div>
        <div class="bg-white rounded-3xl p-6 border border-emerald-deep/10">
          <div class="text-4xl font-extrabold text-emerald-soft mb-4">3</div>
          <h3 class="font-bold text-lg text-emerald-deep mb-2">Основной курс</h3>
          <p class="text-sm text-ink/75">Глубокая индивидуальная и групповая терапия, работа с семьёй, спорт, творчество и круглосуточное наблюдение.</p>
        </div>
        <div class="bg-white rounded-3xl p-6 border border-emerald-deep/10">
          <div class="text-4xl font-extrabold text-emerald-soft mb-4">4</div>
          <h3 class="font-bold text-lg text-emerald-deep mb-2">Постреабилитация</h3>
          <p class="text-sm text-ink/75">Возвращение в социум с поддержкой наставников, профилактика срывов и помощь с учёбой или работой.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Специалисты -->
  <section id="team" class="py-20 bg-emerald-soft/60">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="max-w-2xl mb-12">
        <span class="text-xs font-bold uppercase tracking-widest text-terracotta">Команда ОГБУ «РЦППИСРМ «Воля»</span>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-deep mt-2">Кто будет рядом с вами</h2>
        <p class="text-ink/75 mt-3">Мультидисциплинарная команда подразделения в с. Александро-Невский Завод с круглосуточным наблюдением.</p>
      </div>

      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <div class="bg-white rounded-3xl p-6 border border-emerald-deep/10 group">
          <div class="w-full h-56 rounded-2xl overflow-hidden mb-4 bg-emerald-soft">
            <img
              src="https://i.postimg.cc/Mpn4z7qq/16cb966a-5252-4684-b2c8-dc769c88f781.jpg"
              alt="Басмуров Сергей Вениаминович"
              class="w-full h-full object-cover object-top transition-transform duration-300 ease-out group-hover:scale-110"
            />
          </div>
          <h3 class="font-bold text-emerald-deep leading-snug">Басмуров Сергей Вениаминович</h3>
          <p class="text-xs text-sage font-semibold mt-1">Руководитель реабилитационного процесса</p>
          <p class="text-sm text-ink/75 mt-3">Первичная консультация, сопровождение семей и организация реабилитационного процесса.</p>
        </div>

        <div class="bg-white rounded-3xl p-6 border border-emerald-deep/10 group">
          <div class="w-full h-56 rounded-2xl overflow-hidden mb-4 bg-emerald-soft">
            <img
              src="https://i.postimg.cc/YCsrPztr/7a5bcdba-9ec3-4e62-8f18-d9145ab80aa1.jpg"
              alt="Агафонов Роман Борисович"
              class="w-full h-full object-cover object-top transition-transform duration-300 ease-out group-hover:scale-110"
            />
          </div>
          <h3 class="font-bold text-emerald-deep leading-snug">Агафонов Роман Борисович</h3>
          <p class="text-xs text-sage font-semibold mt-1">Клинический психолог</p>
          <p class="text-sm text-ink/75 mt-3">Индивидуальные и групповые сессии, КПТ, работа с тревожностью и профилактика срывов.</p>
        </div>

        <div class="bg-white rounded-3xl p-6 border border-emerald-deep/10 group">
          <div class="w-full h-56 rounded-2xl overflow-hidden mb-4 bg-emerald-soft">
            <img
              src="https://i.postimg.cc/VkYGK5Y4/Vrac-narkolog.jpg"
              alt="Врач нарколог-психиатр"
              class="w-full h-full object-cover object-top transition-transform duration-300 ease-out group-hover:scale-110"
            />
          </div>
          <h3 class="font-bold text-emerald-deep leading-snug">Врач нарколог-психиатр</h3>
          <p class="text-xs text-sage font-semibold mt-1">Медицинский контроль • 24/7</p>
          <p class="text-sm text-ink/75 mt-3">Круглосуточное наблюдение за состоянием подопечных, диагностика, оценка рисков и медицинское сопровождение.</p>
        </div>

        <div class="bg-white rounded-3xl p-6 border border-emerald-deep/10">
          <div class="w-14 h-14 rounded-2xl bg-sage text-white flex items-center justify-center font-bold text-lg mb-4">Н</div>
          <h3 class="font-bold text-emerald-deep">Консультанты-наставники</h3>
          <p class="text-xs text-sage font-semibold mt-1">Поддержка и наблюдение 24/7</p>
          <p class="text-sm text-ink/75 mt-3">Круглосуточное сопровождение в быту, спорте, трудовых и творческих активностях каждый день.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Партнёры -->
  <section id="partners" class="py-20 bg-white border-y border-emerald-deep/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-2xl mx-auto mb-12">
        <span class="text-xs font-bold uppercase tracking-widest text-terracotta">Сообщество и поддержка</span>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-deep mt-2">Наши партнёры</h2>
      </div>

      <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-6">
        <div class="bg-cream rounded-3xl p-6 border border-emerald-deep/10 flex flex-col items-center text-center justify-center hover:shadow-md transition">
          <img src="https://i.postimg.cc/BQvXvydZ/Vola.jpg" alt="ОГБУ РЦППИСРМ Воля" class="h-20 w-auto object-contain rounded-lg mb-4" />
          <div class="text-sm font-bold text-emerald-deep">ОГБУ «РЦППИСРМ „Воля“»</div>
        </div>

        <div class="bg-cream rounded-3xl p-6 border border-emerald-deep/10 flex flex-col items-center text-center justify-center hover:shadow-md transition">
          <img src="https://i.postimg.cc/W48BtWRj/tild3431-3136-4237-b539-616463646238-photo-2021-01-30-11.png" alt="АНО Азбука семьи" class="h-20 w-auto object-contain mb-4" />
          <div class="text-sm font-bold text-emerald-deep">АНО «Азбука семьи»</div>
        </div>

        <div class="bg-cream rounded-3xl p-6 border border-emerald-deep/10 flex flex-col items-center text-center justify-center hover:shadow-md transition">
          <img src="https://i.postimg.cc/7ZwD6TCc/image.png" alt="#ДоброНаБайкале" class="h-20 w-auto object-contain rounded-lg mb-4" />
          <div class="text-sm font-bold text-emerald-deep">#ДоброНаБайкале</div>
        </div>

        <div class="bg-cream rounded-3xl p-6 border border-emerald-deep/10 flex flex-col items-center text-center justify-center hover:shadow-md transition">
          <img src="https://i.postimg.cc/G2s6zc89/3dv4sid4ii5b9fqs3agq3d9sh5onqits.jpg" alt="Добро.рф" class="h-20 w-auto object-contain rounded-lg mb-4" />
          <div class="text-sm font-bold text-emerald-deep">Добро.рф</div>
        </div>

        <div class="bg-cream rounded-3xl p-6 border border-emerald-deep/10 flex flex-col items-center text-center justify-center hover:shadow-md transition col-span-2 md:col-span-1">
          <img src="https://i.postimg.cc/NjWNBLgH/novye-ludi.jpg" alt="АНО Новые Люди" class="h-20 w-auto object-contain rounded-lg mb-4" />
          <div class="text-sm font-bold text-emerald-deep">АНО «Новые Люди»</div>
        </div>
      </div>
    </div>
  </section>

  <!-- FAQ -->
  <section id="faq" class="py-20 bg-cream">
    <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-12">
        <span class="text-xs font-bold uppercase tracking-widest text-terracotta">Важные детали</span>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-deep mt-2">Частые вопросы</h2>
      </div>

      <div class="space-y-4">
        <div class="bg-white rounded-2xl border border-emerald-deep/10 overflow-hidden">
          <button onclick="toggleFaq(this)" class="w-full px-6 py-5 text-left font-bold text-emerald-deep flex justify-between items-center gap-4">
            <span>Есть ли в центре круглосуточное наблюдение?</span>
            <span class="text-xl text-terracotta">+</span>
          </button>
          <div class="hidden px-6 pb-5 text-sm text-ink/75 leading-relaxed">
            Да, в центре организовано круглосуточное наблюдение (24/7): специалисты и наставники постоянно находятся рядом с участниками программы, следят за режимом дня, безопасностью и самочувствием.
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-emerald-deep/10 overflow-hidden">
          <button onclick="toggleFaq(this)" class="w-full px-6 py-5 text-left font-bold text-emerald-deep flex justify-between items-center gap-4">
            <span>Сколько стоит реабилитация?</span>
            <span class="text-xl text-terracotta">+</span>
          </button>
          <div class="hidden px-6 pb-5 text-sm text-ink/75 leading-relaxed">
            Для жителей Иркутской области программа в государственном учреждении ОГБУ «РЦППИСРМ «Воля» бесплатна.
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-emerald-deep/10 overflow-hidden">
          <button onclick="toggleFaq(this)" class="w-full px-6 py-5 text-left font-bold text-emerald-deep flex justify-between items-center gap-4">
            <span>Ставят ли на учёт после обращения?</span>
            <span class="text-xl text-terracotta">+</span>
          </button>
          <div class="hidden px-6 pb-5 text-sm text-ink/75 leading-relaxed">
            Нет, консультация и социальная реабилитация проходят конфиденциально. Мы не передаём данные третьим лицам.
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-emerald-deep/10 overflow-hidden">
          <button onclick="toggleFaq(this)" class="w-full px-6 py-5 text-left font-bold text-emerald-deep flex justify-between items-center gap-4">
            <span>Что делать, если подросток или близкий не хочет лечиться?</span>
            <span class="text-xl text-terracotta">+</span>
          </button>
          <div class="hidden px-6 pb-5 text-sm text-ink/75 leading-relaxed">
            Начните с себя — позвоните нашим специалистам. Мы поможем выстроить правильный диалог без давления и ультиматумов, чтобы у близкого появилась собственная мотивация.
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Контакты и форма -->
  <section id="contacts" class="py-20 bg-sand/70">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-10 items-start">
      <div>
        <span class="text-xs font-bold uppercase tracking-widest text-terracotta">Мы на связи</span>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-deep mt-2 mb-6">Контакты подразделения</h2>

        <div class="space-y-4 text-sm sm:text-base">
          <div class="bg-white rounded-2xl p-5 border border-emerald-deep/10">
            <div class="text-xs font-semibold text-sage uppercase">Адрес</div>
            <div class="font-semibold text-emerald-deep mt-1">Иркутская область, Куйтунский район, с. Александро-Невский Завод</div>
          </div>
          <div class="bg-white rounded-2xl p-5 border border-emerald-deep/10">
            <div class="text-xs font-semibold text-sage uppercase">Телефон для записи и вопросов</div>
            <a href="tel:+79140010728" class="font-bold text-lg text-emerald-deep hover:text-terracotta transition mt-1 inline-block">+7 (914) 001-07-28</a>
          </div>
          <div class="bg-white rounded-2xl p-5 border border-emerald-deep/10">
            <div class="text-xs font-semibold text-sage uppercase">Официальная группа ВКонтакте</div>
            <a href="https://vk.ru/an_zavod" target="_blank" rel="noopener" class="font-semibold text-terracotta hover:underline mt-1 inline-block">vk.ru/an_zavod →</a>
          </div>
        </div>
      </div>

      <div class="bg-white rounded-3xl p-8 border border-emerald-deep/10 shadow-sm">
        <h3 class="text-2xl font-bold text-emerald-deep mb-2">Анонимная заявка</h3>
        <p class="text-sm text-ink/70 mb-6">Оставьте имя и контакт — психолог перезвонит и ответит на все вопросы.</p>

        <form onsubmit="handleFormSubmit(event)" class="space-y-4">
          <input type="text" required placeholder="Ваше имя (можно псевдоним)" class="w-full px-4 py-3.5 rounded-xl border border-emerald-deep/15 bg-cream/60 focus:outline-none focus:border-emerald-deep" />
          <input type="tel" required placeholder="Телефон или Telegram" class="w-full px-4 py-3.5 rounded-xl border border-emerald-deep/15 bg-cream/60 focus:outline-none focus:border-emerald-deep" />
          <select class="w-full px-4 py-3.5 rounded-xl border border-emerald-deep/15 bg-cream/60 focus:outline-none focus:border-emerald-deep">
            <option>Помощь нужна мне</option>
            <option>Я родитель / близкий</option>
            <option>Просто задать вопрос</option>
          </select>
          <textarea rows="3" placeholder="Кратко опишите ситуацию (необязательно)" class="w-full px-4 py-3.5 rounded-xl border border-emerald-deep/15 bg-cream/60 focus:outline-none focus:border-emerald-deep"></textarea>
          <button type="submit" class="w-full bg-terracotta hover:bg-terracotta-hover text-white font-semibold py-4 rounded-full transition shadow-md">
            Отправить анонимно
          </button>
          <p class="text-[11px] text-ink/50 text-center">Данные не передаются третьим лицам.</p>
        </form>
      </div>
    </div>
  </section>

  <!-- Футер -->
  <footer class="bg-emerald-deep text-white py-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-6">
      <div class="flex items-center gap-3">
        <img
          src="https://i.postimg.cc/PrR6NgFH/An-zavod.jpg"
          alt="Логотип Воля"
          class="w-11 h-11 rounded-xl object-cover border border-white/20"
        />
        <div>
          <div class="font-bold text-lg">Центр реабилитации «Воля»</div>
          <div class="text-xs text-white/70">ОГБУ «РЦППИСРМ «Воля» • с. Александро-Невский Завод</div>
        </div>
      </div>
      <div class="text-xs text-white/60 text-center md:text-right">
        © 2026 Все права защищены. Помощь оказывается бесплатно и конфиденциально.
      </div>
    </div>
  </footer>

  <!-- Модальное окно -->
  <div id="consultModal" class="hidden fixed inset-0 z-50 bg-black/50 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-7 relative shadow-2xl">
      <button onclick="closeModal()" aria-label="Закрыть" class="absolute top-4 right-4 w-9 h-9 rounded-full bg-sand text-emerald-deep font-bold hover:bg-emerald-soft">×</button>
      <h3 class="text-2xl font-bold text-emerald-deep mb-2">Анонимная консультация</h3>
      <p class="text-sm text-ink/70 mb-5">Мы бережно выслушаем и подскажем первые шаги.</p>
      <form onsubmit="handleFormSubmit(event)" class="space-y-4">
        <input type="text" required placeholder="Ваше имя" class="w-full px-4 py-3 rounded-xl border border-emerald-deep/15 bg-cream/60" />
        <input type="tel" required placeholder="Номер телефона" class="w-full px-4 py-3 rounded-xl border border-emerald-deep/15 bg-cream/60" />
        <button type="submit" class="w-full bg-terracotta hover:bg-terracotta-hover text-white font-semibold py-3.5 rounded-full transition">
          Жду звонка специалиста
        </button>
      </form>
    </div>
  </div>

  <script>
    const mobileMenuBtn = document.getElementById('mobileMenuBtn');
    const mobileMenu = document.getElementById('mobileMenu');
    mobileMenuBtn.addEventListener('click', () => {
      mobileMenu.classList.toggle('hidden');
    });

    function switchTab(type) {
      const tabYouth = document.getElementById('tabYouth');
      const tabParents = document.getElementById('tabParents');
      const contentYouth = document.getElementById('contentYouth');
      const contentParents = document.getElementById('contentParents');

      if (type === 'youth') {
        tabYouth.className = 'px-6 py-2.5 rounded-full text-sm font-semibold transition bg-emerald-deep text-white shadow-sm';
        tabParents.className = 'px-6 py-2.5 rounded-full text-sm font-semibold transition text-emerald-deep hover:bg-white/60';
        contentYouth.classList.remove('hidden');
        contentParents.classList.add('hidden');
      } else {
        tabParents.className = 'px-6 py-2.5 rounded-full text-sm font-semibold transition bg-emerald-deep text-white shadow-sm';
        tabYouth.className = 'px-6 py-2.5 rounded-full text-sm font-semibold transition text-emerald-deep hover:bg-white/60';
        contentParents.classList.remove('hidden');
        contentYouth.classList.add('hidden');
      }
    }

    function selectAudience(type) {
      switchTab(type);
      document.getElementById('for-whom').scrollIntoView({ behavior: 'smooth' });
    }

    function toggleFaq(btn) {
      const content = btn.nextElementSibling;
      const sign = btn.querySelector('span:last-child');
      content.classList.toggle('hidden');
      sign.textContent = content.classList.contains('hidden') ? '+' : '−';
    }

    function openModal() {
      document.getElementById('consultModal').classList.remove('hidden');
    }

    function closeModal() {
      document.getElementById('consultModal').classList.add('hidden');
    }

    function handleFormSubmit(e) {
      e.preventDefault();
      alert('Спасибо! Ваша анонимная заявка принята. Специалист свяжется с вами в ближайшее время.');
      e.target.reset();
      closeModal();
    }
  </script>
</body>
</html>
