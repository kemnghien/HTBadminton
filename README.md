<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <title>Quiz Cầu Lông</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 flex items-center justify-center min-h-screen">

  <div class="bg-white shadow-lg rounded-2xl p-6 w-full max-w-lg">
    <h1 class="text-2xl font-bold text-center mb-4">Quiz Cầu Lông 🎯</h1>
    <div id="quiz-container">
      <div id="question" class="text-lg font-semibold mb-4"></div>
      <div id="answers" class="space-y-2"></div>
      <div id="feedback" class="mt-4 font-semibold"></div>
      <button id="next-btn" class="hidden mt-4 px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600">
        Câu tiếp theo
      </button>
    </div>
  </div>

  <script>
    const questions = [
      {
        question: "Sân cầu lông đánh đơn có chiều rộng bao nhiêu mét?",
        answers: ["4.88m", "5.18m", "6.10m", "5.00m"],
        correct: 0
      },
      {
        question: "Pha cầu kết thúc nhanh và mạnh gọi là gì?",
        answers: ["Smash", "Drop shot", "Clear", "Drive"],
        correct: 0
      },
      {
        question: "Quả cầu lông tiêu chuẩn có bao nhiêu lông?",
        answers: ["14", "16", "18", "20"],
        correct: 1
      },
      {
        question: "Ai là tay vợt cầu lông nam nổi tiếng của Malaysia?",
        answers: ["Linh Dan", "Viktor Axelsen", "Lee Chong Wei", "Kento Momota"],
        correct: 2
      },
      {
        question: "Cầu lông là môn thể thao có nguồn gốc từ quốc gia nào?",
        answers: ["Anh", "Trung Quốc", "Malaysia", "Ấn Độ"],
        correct: 3
      }
    ];

    let currentQuestion = 0;
    let score = 0;

    const questionEl = document.getElementById("question");
    const answersEl = document.getElementById("answers");
    const feedbackEl = document.getElementById("feedback");
    const nextBtn = document.getElementById("next-btn");

    function loadQuestion() {
      const q = questions[currentQuestion];
      questionEl.textContent = `Câu ${currentQuestion + 1}: ${q.question}`;
      answersEl.innerHTML = "";
      feedbackEl.textContent = "";
      nextBtn.classList.add("hidden");

      q.answers.forEach((answer, index) => {
        const btn = document.createElement("button");
        btn.textContent = answer;
        btn.className = "w-full text-left px-4 py-2 bg-gray-200 rounded-lg hover:bg-gray-300";
        btn.onclick = () => checkAnswer(index);
        answersEl.appendChild(btn);
      });
    }

    function checkAnswer(index) {
      const q = questions[currentQuestion];
      const buttons = answersEl.querySelectorAll("button");
      buttons.forEach((btn, i) => {
        if (i === q.correct) {
          btn.classList.add("bg-green-400", "text-white");
        }
        if (i === index && i !== q.correct) {
          btn.classList.add("bg-red-400", "text-white");
        }
        btn.disabled = true;
      });

      if (index === q.correct) {
        feedbackEl.textContent = "✅ Chính xác!";
        score++;
      } else {
        feedbackEl.textContent = "❌ Sai mất rồi!";
      }
      nextBtn.classList.remove("hidden");
    }

    nextBtn.onclick = () => {
      currentQuestion++;
      if (currentQuestion < questions.length) {
        loadQuestion();
      } else {
        showResult();
      }
    };

    function showResult() {
      quizContainer.innerHTML = `
        <h2 class="text-xl font-bold text-center mb-4">Kết quả 🎉</h2>
        <p class="text-center text-lg">Bạn trả lời đúng ${score}/${questions.length} câu.</p>
        <button onclick="location.reload()" class="mt-4 w-full px-4 py-2 bg-green-500 text-white rounded-lg hover:bg-green-600">Chơi lại</button>
      `;
    }

    const quizContainer = document.getElementById("quiz-container");
    loadQuestion();
  </script>

</body>
</html>
