<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Оценка осведомленности об экологическом следе курения | Опрос</title>
    <meta name="description" content="Пройдите онлайн-опрос для оценки уровня осведомленности об экологическом следе курения. Узнайте, как курение влияет на окружающую среду.">
    <meta name="keywords" content="экологический след курения, опрос, экология, курение, окружающая среда, окурки, загрязнение">
    <meta name="author" content="Кашпрук Дарья Сергеевна, группа ИС-13к">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }
        
        body {
            background-color: #f5f9f5;
            color: #333;
            line-height: 1.5;
            padding: 15px;
            max-width: 800px;
            margin: 0 auto;
        }
        
        header {
            background-color: #2d5e2f;
            color: white;
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 20px;
            text-align: center;
        }
        
        h1 {
            font-size: 22px;
            margin-bottom: 10px;
        }
        
        .subtitle {
            font-size: 16px;
            opacity: 0.9;
        }
        
        .author-info {
            background-color: #e8f5e9;
            padding: 12px;
            border-radius: 6px;
            margin-bottom: 20px;
            font-size: 14px;
            border-left: 4px solid #2d5e2f;
        }
        
        .progress-container {
            background-color: white;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 15px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }
        
        .progress-bar {
            height: 8px;
            background-color: #e0e0e0;
            border-radius: 4px;
            margin-top: 8px;
            overflow: hidden;
        }
        
        .progress {
            height: 100%;
            background-color: #4caf50;
            width: 10%;
            transition: width 0.3s;
        }
        
        .question-container {
            background-color: white;
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 15px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            display: none;
        }
        
        .question-container.active {
            display: block;
        }
        
        .question-number {
            color: #2d5e2f;
            font-weight: bold;
            margin-bottom: 8px;
            font-size: 15px;
        }
        
        .question-text {
            font-size: 16px;
            margin-bottom: 18px;
        }
        
        .options {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        
        .option {
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .option:hover {
            background-color: #f1f8f1;
        }
        
        .option.selected {
            border-color: #4caf50;
            background-color: #e8f5e9;
        }
        
        .buttons {
            display: flex;
            justify-content: space-between;
            margin-top: 20px;
        }
        
        button {
            padding: 10px 18px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 14px;
            transition: all 0.2s;
        }
        
        .btn-prev {
            background-color: #f1f1f1;
        }
        
        .btn-next {
            background-color: #2d5e2f;
            color: white;
        }
        
        .btn-submit {
            background-color: #ff9800;
            color: white;
        }
        
        .results-container {
            background-color: white;
            padding: 20px;
            border-radius: 8px;
            margin-top: 20px;
            display: none;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }
        
        .results-container h2 {
            color: #2d5e2f;
            margin-bottom: 15px;
            text-align: center;
        }
        
        .score {
            font-size: 28px;
            text-align: center;
            font-weight: bold;
            color: #2d5e2f;
            margin: 15px 0;
        }
        
        .level {
            text-align: center;
            font-size: 18px;
            margin-bottom: 20px;
            color: #ff9800;
        }
        
        .facts {
            background-color: #f9f9f9;
            padding: 15px;
            border-radius: 6px;
            margin-top: 15px;
            font-size: 14px;
        }
        
        .fact {
            margin-bottom: 10px;
            padding-left: 10px;
            border-left: 3px solid #81c784;
        }
        
        .restart-btn {
            display: block;
            margin: 20px auto 0;
            background-color: #2d5e2f;
            color: white;
        }
        
        footer {
            text-align: center;
            margin-top: 25px;
            padding: 15px;
            color: #666;
            font-size: 13px;
            border-top: 1px solid #ddd;
        }
        
        @media (max-width: 600px) {
            body {
                padding: 10px;
            }
            
            h1 {
                font-size: 20px;
            }
            
            .buttons {
                flex-direction: column;
                gap: 10px;
            }
            
            button {
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>Оценка осведомленности об экологическом следе курения</h1>
        <p class="subtitle">Пройдите короткий опрос из 8 вопросов</p>
    </header>
    
    <div class="author-info">
        <p><strong>Автор:</strong> Кашпрук Дарья Сергеевна</p>
        <p><strong>Группа:</strong> ИС-13к</p>
        <p><strong>Тема:</strong> Экологический след курения</p>
    </div>
    
    <div class="progress-container">
        <div>Прогресс: <span id="current-question">1</span> из <span id="total-questions">8</span></div>
        <div class="progress-bar">
            <div class="progress" id="progress-bar"></div>
        </div>
    </div>
    
    <form id="survey-form">
        <!-- Вопросы будут добавлены JavaScript -->
    </form>
    
    <div class="results-container" id="results-container">
        <h2>Результаты опроса</h2>
        <div class="score" id="score">0/8</div>
        <div class="level" id="level"></div>
        
        <div class="facts">
            <h3>Факты об экологическом следе курения:</h3>
            <div class="fact">Ежегодно в окружающую среду попадает более 10 миллиардов окурков</div>
            <div class="fact">Окурки разлагаются более 10 лет, выделяя токсины в почву и воду</div>
            <div class="fact">Для производства одной пачки сигарет требуется около 100 литров воды</div>
            <div class="fact">Окурки составляют более 40% всего мусора на улицах городов</div>
            <div class="fact">Производство табака приводит к вырубке миллионов деревьев ежегодно</div>
        </div>
        
        <button class="restart-btn" id="restart-btn">Пройти опрос еще раз</button>
    </div>
    
    <footer>
        <p>© 2023 Опрос об экологическом следе курения</p>
        <p>Кашпрук Дарья Сергеевна, группа ИС-13к</p>
        <p>Сайт предназначен для оценки уровня осведомленности населения</p>
    </footer>

    <script>
        // Вопросы для опроса
        const questions = [
            {
                question: "Знаете ли вы, что такое 'экологический след курения'?",
                options: [
                    "Да, хорошо знаком(а) с понятием",
                    "Слышал(а), но не знаю подробностей",
                    "Нет, не знаком(а) с этим термином"
                ],
                correct: 0
            },
            {
                question: "Сколько окурков, по вашим оценкам, попадает в окружающую среду ежегодно?",
                options: [
                    "Менее 1 миллиарда",
                    "1-5 миллиардов",
                    "Более 10 миллиардов"
                ],
                correct: 2
            },
            {
                question: "Сколько времени требуется для разложения окурка?",
                options: [
                    "Несколько недель",
                    "1-5 лет",
                    "Более 10 лет"
                ],
                correct: 2
            },
            {
                question: "Как производство табака влияет на леса?",
                options: [
                    "Практически не влияет",
                    "Вырубаются небольшие участки",
                    "Ежегодно вырубаются миллионы деревьев"
                ],
                correct: 2
            },
            {
                question: "Содержат ли окурки токсичные вещества?",
                options: [
                    "Нет, это просто фильтр",
                    "Содержат только никотин",
                    "Да, содержат тысячи вредных химических соединений"
                ],
                correct: 2
            },
            {
                question: "Какой процент городского мусора составляют окурки?",
                options: [
                    "Менее 10%",
                    "Около 25%",
                    "Более 40%"
                ],
                correct: 2
            },
            {
                question: "Сколько воды требуется для производства одной пачки сигарет?",
                options: [
                    "Около 10 литров",
                    "Примерно 50 литров",
                    "Более 100 литров"
                ],
                correct: 2
            },
            {
                question: "Можно ли перерабатывать окурки?",
                options: [
                    "Нет, это невозможно",
                    "Да, но технология не развита",
                    "Да, существуют технологии переработки"
                ],
                correct: 2
            }
        ];
        
        // Переменные для отслеживания состояния
        let currentQuestionIndex = 0;
        let userAnswers = new Array(questions.length).fill(null);
        
        // Инициализация опроса
        document.addEventListener('DOMContentLoaded', function() {
            initSurvey();
            updateProgress();
            showQuestion(currentQuestionIndex);
        });
        
        // Инициализация формы
        function initSurvey() {
            const form = document.getElementById('survey-form');
            
            questions.forEach((question, index) => {
                const questionDiv = document.createElement('div');
                questionDiv.className = `question-container ${index === 0 ? 'active' : ''}`;
                questionDiv.id = `question-${index}`;
                
                questionDiv.innerHTML = `
                    <div class="question-number">Вопрос ${index + 1}</div>
                    <div class="question-text">${question.question}</div>
                    <div class="options">
                        ${question.options.map((option, optionIndex) => `
                            <div class="option" data-index="${optionIndex}">
                                ${option}
                            </div>
                        `).join('')}
                    </div>
                    <div class="buttons">
                        <button type="button" class="btn-prev" ${index === 0 ? 'disabled' : ''} onclick="prevQuestion()">Назад</button>
                        ${index === questions.length - 1 ? 
                            '<button type="button" class="btn-submit" onclick="submitSurvey()">Завершить</button>' : 
                            '<button type="button" class="btn-next" onclick="nextQuestion()">Далее</button>'
                        }
                    </div>
                `;
                
                form.appendChild(questionDiv);
            });
            
            // Обработчики для выбора ответов
            document.querySelectorAll('.option').forEach(option => {
                option.addEventListener('click', function() {
                    const questionIndex = parseInt(this.closest('.question-container').id.split('-')[1]);
                    const optionIndex = parseInt(this.getAttribute('data-index'));
                    
                    // Снимаем выделение
                    const options = this.closest('.options').querySelectorAll('.option');
                    options.forEach(opt => opt.classList.remove('selected'));
                    
                    // Выделяем выбранный
                    this.classList.add('selected');
                    
                    // Сохраняем ответ
                    userAnswers[questionIndex] = optionIndex;
                });
            });
        }
        
        // Показать вопрос
        function showQuestion(index) {
            document.querySelectorAll('.question-container').forEach(question => {
                question.classList.remove('active');
            });
            
            document.getElementById(`question-${index}`).classList.add('active');
            updateProgress();
            
            // Восстанавливаем выбранный ответ
            if (userAnswers[index] !== null) {
                const options = document.querySelectorAll(`#question-${index} .option`);
                options[userAnswers[index]].classList.add('selected');
            }
        }
        
        // Следующий вопрос
        function nextQuestion() {
            if (currentQuestionIndex < questions.length - 1) {
                currentQuestionIndex++;
                showQuestion(currentQuestionIndex);
            }
        }
        
        // Предыдущий вопрос
        function prevQuestion() {
            if (currentQuestionIndex > 0) {
                currentQuestionIndex--;
                showQuestion(currentQuestionIndex);
            }
        }
        
        // Обновление прогресса
        function updateProgress() {
            const progressPercent = ((currentQuestionIndex + 1) / questions.length) * 100;
            document.getElementById('progress-bar').style.width = `${progressPercent}%`;
            document.getElementById('current-question').textContent = currentQuestionIndex + 1;
            document.getElementById('total-questions').textContent = questions.length;
        }
        
        // Отправка опроса
        function submitSurvey() {
            const unanswered = userAnswers.filter(answer => answer === null).length;
            
            if (unanswered > 0) {
                if (confirm(`Вы ответили не на все вопросы. Осталось ${unanswered} без ответа. Завершить опрос?`)) {
                    showResults();
                }
            } else {
                showResults();
            }
        }
        
        // Показать результаты
        function showResults() {
            let score = 0;
            
            userAnswers.forEach((answer, index) => {
                if (answer === questions[index].correct) {
                    score++;
                }
            });
            
            const percentage = (score / questions.length) * 100;
            let level;
            
            if (percentage >= 87.5) level = "Отличная осведомленность!";
            else if (percentage >= 62.5) level = "Хорошая осведомленность";
            else if (percentage >= 37.5) level = "Средняя осведомленность";
            else level = "Низкая осведомленность";
            
            document.getElementById('score').textContent = `${score}/${questions.length}`;
            document.getElementById('level').textContent = level;
            
            document.getElementById('survey-form').style.display = 'none';
            document.getElementById('results-container').style.display = 'block';
            document.getElementById('progress-container').style.display = 'none';
            
            // Прокрутка к результатам
            document.getElementById('results-container').scrollIntoView({behavior: 'smooth'});
        }
        
        // Перезапуск опроса
        document.getElementById('restart-btn').addEventListener('click', function() {
            currentQuestionIndex = 0;
            userAnswers = new Array(questions.length).fill(null);
            
            document.querySelectorAll('.option').forEach(option => {
                option.classList.remove('selected');
            });
            
            document.getElementById('survey-form').style.display = 'block';
            document.getElementById('results-container').style.display = 'none';
            document.getElementById('progress-container').style.display = 'block';
            
            showQuestion(0);
            window.scrollTo({top: 0, behavior: 'smooth'});
        });
    </script>
</body>
</html>
