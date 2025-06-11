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