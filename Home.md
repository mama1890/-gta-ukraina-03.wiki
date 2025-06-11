Welcome to the -gta-ukraina-03 wiki!
<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8">
  <title>Про нас — Міністерство охорони здоров’я України</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <nav>
      <a href="index.html">Головна</a>
      <a href="about.html" class="active">Про нас</a>
      <a href="appointment.html">Запис до лікаря</a>
      <a href="chief.html">Кабінет головного лікаря</a>
      <a href="login.html">Вхід</a>
<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8">
  <title>Вхід — Міністерство охорони здоров’я України</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <nav>
      <a href="index.html">Головна</a>
      <a href="about.html">Про нас</a>
      <a href="appointment.html">Запис до лікаря</a>
      <a href="chief.html">Кабінет головного лікаря</a>
      <a href="login.html" class="active">Вхід</a>
    </nav>
  </header>
  <main>
    <h1>Вхід до сайту</h1>
    <form id="loginForm">
      <label for="login">Логін:</label><br>
      <input type="text" id="login" name="login" required><br><br>
      <label for="password">Пароль:</label><br>
      <input type="password" id="password" name="password" required><br><br>
      <button type="submit" class="btn">Увійти</button>
    </form>
    <div id="loginSuccess" style="display:none; color:green; margin-top: 20px;">
      Вітаємо! Ви успішно увійшли на сайт.
    </div>
  </main>
  <footer>
    &copy; 2025 Міністерство охорони здоров’я України
  </footer>
  <script>
    document.addEventListener('DOMContentLoaded', function() {
      const form = document.getElementById('loginForm');
      const successMsg = document.getElementById('loginSuccess');
      if (form) {
        form.addEventListener('submit', function(e) {
          e.preventDefault();
          form.style.display = 'none';
          successMsg.style.display = 'block';
        });
      }
    });
  </script>
</body>
</html>
    </nav>
  </header>
  <main>
    <h1>Про нас</h1>
    <p>
      Ми — <strong>Міністерство охорони здоров’я України</strong> — державна інституція, що відповідає за формування та реалізацію політики у сфері охорони здоров’я. Наша мета — забезпечити кожному громадянину України рівний доступ до якісної, безпечної та сучасної медичної допомоги.
    </p>
    <p>
      Ми працюємо над тим, щоб охорона здоров’я в Україні була ефективною, прозорою і орієнтованою на потреби людини.
    </p>
    <h2>Ми відповідаємо за:</h2>
    <ul>
      <li>
        <b>Розвиток системи охорони здоров’я:</b> реформуємо медичну сферу, щоб зробити її зручною для пацієнта та гідною для медичного працівника.
      </li>
      <li>
        <b>Захист здоров’я населення:</b> реалізуємо програми профілактики, вакцинації, боротьби з інфекціями та хронічними хворобами.
      </li>
      <li>
        <b>Цифровізацію медицини:</b> впроваджуємо електронні медичні сервіси через eHealth — зручно, швидко і прозоро.
      </li>
      <li>
        <b>Контроль якості ліків і медичних виробів:</b> дбаємо про безпечність та ефективність медикаментів, що потрапляють до українських аптек і лікарень.
      </li>
      <li>
        <b>Підтримку та навчання медичного персоналу:</b> впроваджуємо сучасні стандарти освіти та роботи лікарів.
      </li>
    </ul>
    <h2>Наші принципи</h2>
    <ul>
      <li>Пацієнт — у центрі системи.</li>
      <li>Рівний доступ до медичних послуг для всіх.</li>
      <li>Прозорість і відкритість у прийнятті рішень.</li>
      <li>Професійність та відповідальність.</li>
    </ul>
    <h2>Ми поруч</h2>
    <p>
      МОЗ України відкрито до співпраці з громадянами, медичною спільнотою, міжнародними партнерами та громадськими організаціями. Ми готові чути, змінюватися й діяти — для здорового майбутнього країни.
    </p>
  </main>
  <footer>
    &copy; 2025 Міністерство охорони здоров’я України
  </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8">
  <title>Вхід — Міністерство охорони здоров’я України</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <nav>
      <a href="index.html">Головна</a>
      <a href="about.html">Про нас</a>
      <a href="appointment.html">Запис до лікаря</a>
      <a href="chief.html">Кабінет головного лікаря</a>
      <a href="login.html" class="active">Вхід</a>
    </nav>
  </header>
  <main>
    <h1>Вхід до сайту</h1>
    <form id="loginForm">
      <label for="login">Логін:</label><br>
      <input type="text" id="login" name="login" required><br><br>
      <label for="password">Пароль:</label><br>
      <input type="password" id="password" name="password" required><br><br>
      <button type="submit" class="btn">Увійти</button>
    </form>
    <div id="loginSuccess" style="display:none; color:green; margin-top: 20px;">
      Вітаємо! Ви успішно увійшли на сайт.
    </div>
  </main>
  <footer>
    &copy; 2025 Міністерство охорони здоров’я України
  </footer>
  <script>
    document.addEventListener('DOMContentLoaded', function() {
      const form = document.getElementById('loginForm');
      const successMsg = document.getElementById('loginSuccess');
      if (form) {
        form.addEventListener('submit', function(e) {
          e.preventDefault();
          form.style.display = 'none';
          successMsg.style.display = 'block';
        });
      }
    });
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8">
  <title>Кабінет головного лікаря — Міністерство охорони здоров’я України</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <nav>
      <a href="index.html">Головна</a>
      <a href="about.html">Про нас</a>
      <a href="appointment.html">Запис до лікаря</a>
      <a href="chief.html" class="active">Кабінет головного лікаря</a>
      <a href="login.html">Вхід</a>
    </nav>
  </header>
  <main>
    <h1>Кабінет головного лікаря</h1>
    <div class="chief-info">
      <p>
        <strong>Вадим Тичина</strong> — головний лікар Міністерства охорони здоров’я України.
      </p>
      <p>
        Вадим Тичина — досвідчений управлінець і медик, який очолює команду МОЗ з ініціативою, відповідальністю та відкритістю. Під його керівництвом заклад впроваджує сучасні підходи до організації медичної допомоги, дбає про підвищення кваліфікації лікарів, розвиток електронної медицини та забезпечення пацієнтів якісними послугами.
      </p>
      <p>
        Головний лікар завжди відкритий до співпраці, нових ідей та прагне зробити систему охорони здоров’я України ефективною, прозорою і доступною для кожного громадянина.
      </p>
      <p>
        <em>“Моя мета — здоров’я кожної людини та довіра до української медицини!”</em>
      </p>
    </div>
  </main>
  <footer>
    &copy; 2025 Міністерство охорони здоров’я України
  </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8">
  <title>Про нас — Міністерство охорони здоров’я України</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <nav>
      <a href="index.html">Головна</a>
      <a href="about.html" class="active">Про нас</a>
      <a href="appointment.html">Запис до лікаря</a>
      <a href="chief.html">Кабінет головного лікаря</a>
      <a href="login.html">Вхід</a>
    </nav>
  </header>
  <main>
    <h1>Про нас</h1>
    <p>
      Ми — <strong>Міністерство охорони здоров’я України</strong> — державна інституція, що відповідає за формування та реалізацію політики у сфері охорони здоров’я. Наша мета — забезпечити кожному громадянину України рівний доступ до якісної, безпечної та сучасної медичної допомоги.
    </p>
    <p>
      Ми працюємо над тим, щоб охорона здоров’я в Україні була ефективною, прозорою і орієнтованою на потреби людини.
    </p>
    <h2>Ми відповідаємо за:</h2>
    <ul>
      <li>
        <b>Розвиток системи охорони здоров’я:</b> реформуємо медичну сферу, щоб зробити її зручною для пацієнта та гідною для медичного працівника.
      </li>
      <li>
        <b>Захист здоров’я населення:</b> реалізуємо програми профілактики, вакцинації, боротьби з інфекціями та хронічними хворобами.
      </li>
      <li>
        <b>Цифровізацію медицини:</b> впроваджуємо електронні медичні сервіси через eHealth — зручно, швидко і прозоро.
      </li>
      <li>
        <b>Контроль якості ліків і медичних виробів:</b> дбаємо про безпечність та ефективність медикаментів, що потрапляють до українських аптек і лікарень.
      </li>
      <li>
        <b>Підтримку та навчання медичного персоналу:</b> впроваджуємо сучасні стандарти освіти та роботи лікарів.
      </li>
    </ul>
    <h2>Наші принципи</h2>
    <ul>
      <li>Пацієнт — у центрі системи.</li>
      <li>Рівний доступ до медичних послуг для всіх.</li>
      <li>Прозорість і відкритість у прийнятті рішень.</li>
      <li>Професійність та відповідальність.</li>
    </ul>
    <h2>Ми поруч</h2>
    <p>
      МОЗ України відкрито до співпраці з громадянами, медичною спільнотою, міжнародними партнерами та громадськими організаціями. Ми готові чути, змінюватися й діяти — для здорового майбутнього країни.
    </p>
  </main>
  <footer>
    &copy; 2025 Міністерство охорони здоров’я України
  </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8">
  <title>Запис до лікаря — Міністерство охорони здоров’я України</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <nav>
      <a href="index.html">Головна</a>
      <a href="about.html">Про нас</a>
      <a href="appointment.html" class="active">Запис до лікаря</a>
      <a href="chief.html">Кабінет головного лікаря</a>
      <a href="login.html">Вхід</a>
    </nav>
  </header>
  <main>
    <h1>Запис до лікаря</h1>
    <form id="appointmentForm">
      <label for="fullname">Ваше ім'я:</label><br>
      <input type="text" id="fullname" name="fullname" required><br><br>
      <label for="phone">Телефон:</label><br>
      <input type="tel" id="phone" name="phone" required pattern="[0-9+\-() ]+"><br><br>
      <label for="doctor">Оберіть спеціаліста:</label><br>
      <select id="doctor" name="doctor" required>
        <option value="">-- Оберіть --</option>
        <option value="Терапевт">Терапевт</option>
        <option value="Педіатр">Педіатр</option>
        <option value="Кардіолог">Кардіолог</option>
        <option value="Хірург">Хірург</option>
        <option value="ЛОР">ЛОР</option>
        <option value="Офтальмолог">Офтальмолог</option>
        <option value="Гінеколог">Гінеколог</option>
      </select><br><br>
      <label for="date">Дата візиту:</label><br>
      <input type="date" id="date" name="date" required><br><br>
      <button type="submit" class="btn">Записатись</button>
    </form>
    <div id="appointmentSuccess" style="display:none; color:green; margin-top: 20px;">
      Дякуємо! Ваш запис прийнято. Ми зв'яжемося з вами для підтвердження.
    </div>
    <h2 style="margin-top:40px;">Список записів</h2>
    <table class="appointments-table" id="appointmentsTable">
      <thead>
        <tr>
          <th>Пацієнт</th>
          <th>Телефон</th>
          <th>Лікар</th>
          <th>Дата</th>
          <th>Статус</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Іваненко Марія</td>
          <td>+380501234567</td>
          <td>Терапевт</td>
          <td>2025-06-14</td>
          <td>Підтверджено</td>
        </tr>
        <tr>
          <td>Петренко Олег</td>
          <td>+380671112233</td>
          <td>Кардіолог</td>
          <td>2025-06-15</td>
          <td>Очікує підтвердження</td>
        </tr>
      </tbody>
    </table>
  </main>
  <footer>
    &copy; 2025 Міністерство охорони здоров’я України
  </footer>
  <script>
    document.addEventListener('DOMContentLoaded', function() {
      const form = document.getElementById('appointmentForm');
      const successMsg = document.getElementById('appointmentSuccess');
      const table = document.getElementById('appointmentsTable').getElementsByTagName('tbody')[0];
      if (form) {
        form.addEventListener('submit', function(e) {
          e.preventDefault();
          // Зчитуємо дані форми
          const fullname = document.getElementById('fullname').value.trim();
          const phone = document.getElementById('phone').value.trim();
          const doctor = document.getElementById('doctor').value;
          const date = document.getElementById('date').value;
          // Додаємо новий рядок у таблицю
          const newRow = table.insertRow(0);
          newRow.innerHTML = `<td>${fullname}</td>
                              <td>${phone}</td>
                              <td>${doctor}</td>
                              <td>${date}</td>
                              <td>Очікує підтвердження</td>`;
          form.reset();
          successMsg.style.display = 'block';
          setTimeout(() => { successMsg.style.display = 'none'; }, 3500);
        });
      }
    });
  </script>
</body>
</html>