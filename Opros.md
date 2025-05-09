<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Финансовый Instagram — Опросник</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 700px;
      margin: 40px auto;
      padding: 20px;
    
      background-size: cover;
      color: #222;
      background-color: #f9f9f9;
    }
    h2 {
      font-size: 20px;
      background-color: rgba(255,255,255,0.8);
      padding: 10px;
      border-radius: 10px;
    }
    label {
      display: block;
      margin: 10px 0;
      background-color: rgba(255,255,255,0.85);
      padding: 8px;
      border-radius: 8px;
    }
    button {
      margin-top: 20px;
      padding: 10px 20px;
      font-size: 16px;
      background-color: lightgreen;
      border: none;
      cursor: pointer;
      border-radius: 10px;
    }
    .result {
      margin-top: 30px;
      font-weight: bold;
      background-color: rgba(255,255,255,0.9);
      padding: 15px;
      border-radius: 10px;
    }
  </style>
</head>
<body>

  <h2 id="question">Вопрос</h2>
  <form id="quizForm">
    <div id="options"></div>
    <button type="button" onclick="nextQuestion()">Далее</button>
  </form>

  <div class="result" id="result"></div>

  <script>
    const questions = [
      { question: "Ты часто видишь рекламу у блогеров?", options: { "Почти каждый день": 2, "Иногда": 1, "Нет, редко": 0 } },
      { question: "Ты когда-нибудь покупал(а) вещь, потому что блогер её хвалил?", options: { "Да, несколько раз": 2, "Один-два раза": 1, "Никогда": 0 } },
      { question: "Увидев 'Скидка 20% только до конца дня!', что ты чувствуешь?", options: { "Хочется успеть купить!": 2, "Думаю, стоит ли оно того": 1, "Не ведусь на это": 0 } },
      { question: "📸 Пост: 'Эта бутылка воды с кристаллами — мой секрет энергии!'", options: { "Смотрю и заинтересовался(лась)": 2, "Посмотрел(а), но не купил(а)": 1, "Пропустил(а)": 0 } },
      { question: "Ты проверяешь отзывы и альтернативы перед покупкой?", options: { "Всегда проверяю": 0, "Иногда": 1, "Нет, сразу покупаю": 2 } },
      { question: "Как часто ты покупаешь вещи по наитию в интернете?", options: { "Редко или никогда": 0, "Иногда поддаюсь": 1, "Часто, импульсивно": 2 } },
      { question: "Ты замечаешь, когда блогер делает рекламу под видом совета?", options: { "Да, легко замечаю": 0, "Иногда": 1, "Нет, не обращаю внимания": 2 } },
      { question: "Ты сравниваешь цены в разных магазинах перед покупкой?", options: { "Да, всегда": 0, "Иногда": 1, "Нет, покупаю сразу": 2 } },
      { question: "Если ты хочешь что-то купить, что ты делаешь?", options: { "Обдумываю, откладываю": 0, "Сразу покупаю, если есть деньги": 2, "Зависит от настроения": 1 } },
      { question: "Ты следишь за своим бюджетом или тратами?", options: { "Да, веду записи": 0, "Периодически": 1, "Нет, не считаю": 2 } },
      { question: "Часто ли ты сожалеешь о покупках, сделанных после просмотра Instagram?", options: { "Да, часто": 2, "Иногда": 1, "Нет, не жалею": 0 } }
    ];

    let currentQuestion = 0;
    let score = 0;

    function loadQuestion() {
      const q = questions[currentQuestion];
      document.getElementById("question").innerText = q.question;

      const optionsDiv = document.getElementById("options");
      optionsDiv.innerHTML = "";

      Object.entries(q.options).forEach(([text, value]) => {
        const label = document.createElement("label");
        label.innerHTML = `
          <input type="radio" name="option" value="${value}">
          ${text}
        `;
        optionsDiv.appendChild(label);
      });
    }

    function nextQuestion() {
      const selected = document.querySelector('input[name="option"]:checked');
      if (!selected) {
        alert("Пожалуйста, выбери вариант.");
        return;
      }

      score += parseInt(selected.value);
      currentQuestion++;

      if (currentQuestion < questions.length) {
        loadQuestion();
      } else {
        showResult();
      }
    }

    function showResult() {
      let resultText = "";
      let tips = "";

      if (score <= 6) {
        resultText = "🧠 Ты — осознанный покупатель. Отлично держишь баланс!";
        tips = `
          <br><br>💡 Советы:<br>
          • Продолжай в том же духе — у тебя отличное критическое мышление.<br>
          • Используй возможности накоплений: откладывай часть карманных или подаренных денег.<br>
          • Ты уже умеешь отличать навязчивую рекламу — ты финансово осознанный пользователь!
        `;
      } else if (score <= 14) {
        resultText = "🤔 Иногда поддаёшься влиянию, но умеешь останавливаться.";
        tips = `
          <br><br>💡 Советы:<br>
          • Спроси себя перед покупкой: «Мне это действительно нужно?»<br>
          • Попробуй записывать траты, чтобы замечать импульсивные покупки.<br>
          • Создай список желаний и отложи покупки на 1–2 дня перед принятием решения.
        `;
      } else if (score <= 18) {
        resultText = "⚠ Ты в зоне риска. Блогеры могут легко убедить тебя купить лишнее.";
        tips = `
          <br><br>💡 Советы:<br>
          • Не верь сразу — ищи альтернативы и читай отзывы на независимых сайтах.<br>
          • Используй правило 24 часов: если хочешь — подожди день и снова подумай.<br>
          • Поставь себе лимит трат на неделю или месяц и старайся его не превышать.
        `;
      } else {
        resultText = "🚨 Ты легко ведёшься на рекламу. Учись говорить 'стоп!'";
        tips = `
          <br><br>💡 Советы:<br>
          • Блогеры зарабатывают на рекламе — это их работа, не позволяй им управлять твоими деньгами.<br>
          • Удали или ограничь просмотр страниц, вызывающих у тебя желание тратить.<br>
          • Попроси близких помочь тебе следить за расходами и вместе выработать финансовую привычку.
        `;
      }

      document.getElementById("quizForm").style.display = "none";
      document.getElementById("result").innerHTML = resultText + tips;
    }

    loadQuestion();
  </script>
</body>
</html>
