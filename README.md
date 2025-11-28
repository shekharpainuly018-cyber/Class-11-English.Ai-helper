# Class-11-English.Ai-helper
Help to clear concept of English of literature and grammar  While Studying 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NCERT English Mastery</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>NCERT English Mastery</h1>
        <p>Class 11 English: Grammar, Vocabulary & Q&A</p>
        <nav>
            <a href="#grammar">Grammar</a>
            <a href="#vocab">Vocabulary</a>
            <a href="#qa">Q&A Practice</a>
            <a href="#resources">Resources</a>
        </nav>
    </header>

    <section id="home">
        <h2>Welcome!</h2>
        <p>Learn English with interactive lessons from Class 11 NCERT (Hornbill & Snapshots). Track your progress below.</p>
        <div id="progress">Score: <span id="score">0</span>/10</div>
    </section>

    <section id="grammar">
        <h2>Grammar Lessons</h2>
        <div class="lesson">
            <h3>Tenses (From NCERT)</h3>
            <p>Example: "She writes a letter." (Present Simple)</p>
            <p>Rule: Use for habits or facts.</p>
        </div>
        <div class="lesson">
            <h3>Parts of Speech</h3>
            <p>Example: Noun - "Book"; Verb - "Run".</p>
            <p>Rule: Nouns name things, verbs show action.</p>
        </div>
    </section>

    <section id="vocab">
        <h2>Vocabulary Builder</h2>
        <div class="flashcard" onclick="flipCard(this)">
            <div class="front">Word: Altruistic</div>
            <div class="back">Meaning: Selflessly concerned for others (From Snapshots).</div>
        </div>
        <div class="flashcard" onclick="flipCard(this)">
            <div class="front">Word: Benevolent</div>
            <div class="back">Meaning: Kind and well-meaning.</div>
        </div>
    </section>

    <section id="qa">
        <h2>Q&A Practice (MCQs from NCERT)</h2>
        <div class="quiz">
            <p>1. What is the past tense of "go"? (Hornbill)</p>
            <button onclick="checkAnswer(1, 'went')">A) Went</button>
            <button onclick="checkAnswer(1, 'gone')">B) Gone</button>
            <button onclick="checkAnswer(1, 'going')">C) Going</button>
        </div>
        <div class="quiz">
            <p>2. Identify the noun: "The quick brown fox jumps." (Grammar)</p>
            <button onclick="checkAnswer(2, 'fox')">A) Fox</button>
            <button onclick="checkAnswer(2, 'jumps')">B) Jumps</button>
            <button onclick="checkAnswer(2, 'quick')">C) Quick</button>
        </div>
        <p id="feedback"></p>
    </section>

    <section id="resources">
        <h2>Resources</h2>
        <p>Download NCERT Books: <a href="https://ncert.nic.in/textbook.php" target="_blank">ncert.nic.in</a></p>
        <p>Practice More: Search for "Class 11 English exercises".</p>
    </section>

    <footer>
        <p>&copy; 2023 NCERT English Mastery. For educational use only.</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f4f4f4;
    color: #333;
}
header {
    background-color: #007bff;
    color: white;
    text-align: center;
    padding: 20px;
}
nav a {
    color: white;
    margin: 0 15px;
    text-decoration: none;
}
section {
    padding: 20px;
    margin: 20px;
    background: white;
    border-radius: 8px;
}
.lesson, .flashcard {
    margin: 10px 0;
    padding: 10px;
    border: 1px solid #ddd;
    cursor: pointer;
}
.flashcard .back {
    display: none;
}
.quiz button {
    margin: 5px;
    padding: 10px;
    background: #28a745;
    color: white;
    border: none;
    cursor: pointer;
}
.quiz button:hover {
    background: #218838;
}
footer {
    text-align: center;
    padding: 10px;
    background: #007bff;
    color: white;
}
let score = 0;
const correctAnswers = {1: 'went', 2: 'fox'};

function flipCard(card) {
    const back = card.querySelector('.back');
    back.style.display = back.style.display === 'block' ? 'none' : 'block';
}

function checkAnswer(question, answer) {
    if (answer === correctAnswers[question]) {
        score++;
        document.getElementById('feedback').innerText = 'Correct! Score updated.';
    } else {
        document.getElementById('feedback').innerText = 'Wrong. Try again.';
    }
    document.getElementById('score').innerText = score;
}
