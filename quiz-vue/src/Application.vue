<template>
  <div class="container">
    <h1 class="title">💻 Quiz Interativo de JavaScript</h1>

    <div v-if="!quizStarted" class="start-screen">
      <button class="button start" @click="startQuiz">Iniciar Quiz</button>
    </div>

    <div v-else-if="currentQuestionIndex < questions.length" class="quiz-screen">
      <div class="score-timer">
        <span>Pontuação: {{ score }}</span>
        <span>⏱ {{ timer }}s</span>
      </div>

      <h2 class="question">{{ currentQuestion.question }}</h2>

      <div class="answers-container">
        <button v-for="(answer, index) in currentQuestion.answers" :key="index" class="button answer"
          :class="getButtonClass(answer)" :disabled="answered" @click="selectAnswer(answer)">
          {{ answer.text }}
        </button>
      </div>

      <div class="controls">
        <button class="button hint" @click="showHint" :disabled="hintShown">💡 Dica</button>
        <button class="button next" v-if="answered" @click="nextQuestion">Próxima</button>
      </div>

      <p v-if="hintShown" class="hint-box">👉 {{ currentQuestion.hint }}</p>
    </div>

    <div v-else class="end-screen">
      <h2>Quiz Finalizado! 🎉</h2>
      <p>Sua pontuação final foi: <strong>{{ score }}</strong></p>
      <p>Você acertou {{ correctAnswers }} de {{ questions.length }} perguntas.</p>
      <h3>{{ feedbackMessage }}</h3>
      <button class="button restart" @click="restartQuiz">Reiniciar</button>
    </div>
  </div>
</template>

 <script>
export default {
    name: 'Application',
    data() {
        return {
            quizStarted: false,
            currentQuestionIndex: 0,
            answered: false,
            correctAnswers: 0,
            score: 0,
            timer: 10,
            timerInterval: null,
            hintShown: false,
            lastWasWrong: false,

            questions: [
                {
                    question: "O que significa o Vue.js ser “progressivo”?",
                    hint: "Pense em algo que pode ser adotado aos poucos.",
                    answers: [
                        { text: "É atualizado automaticamente a cada versão", correct: false },
                        { text: "Pode ser adotado gradualmente em projetos existentes", correct: true },
                        { text: "Funciona apenas em novos projetos", correct: false },
                        { text: "Exige o uso completo da estrutura", correct: false },
                    ],
                },
                {
                    question: "Qual diretiva é usada no Vue.js para exibir dados dinamicamente na tela?",
                    hint: "Pensa na diretiva que substitui o conteúdo de um elemento com o valor da variável.",
                    answers: [
                        { text: "v-model", correct: false },
                        { text: "v-show", correct: false },
                        { text: "v-bind", correct: false },
                        { text: "v-text", correct: true }
                    ]
                },
                {
                    question: "O que caracteriza o sistema de “reatividade” no Vue.js?",
                    hint: "Pensa em como o Vue lida com mudanças de dados.",
                    answers: [
                        { text: "Atualiza automaticamente a interface quando os dados mudam", correct: true },
                        { text: "Exige atualização manual do DOM", correct: false },
                        { text: "Bloqueia alterações de estado durante o ciclo de vida", correct: false },
                        { text: "Depende de bibliotecas externas para reagir às mudanças", correct: false }
                    ],
                },
                {
                    question: "O que é um componente no Vue.js?",
                    hint: "Serve para reutilizar partes da interface.",
                    answers: [
                        { text: "Um arquivo HTML fixo", correct: false },
                        { text: "Uma parte independente e reutilizável da interface", correct: true },
                        { text: "Uma variável global", correct: false },
                        { text: "Um estilo CSS", correct: false },
                    ],
                },
                {
                    question: "Como se passa uma informação do componente pai para o componente filho?",
                    hint: "Pense na forma de comunicação entre componentes.",
                    answers: [
                        { text: "Usando props", correct: true },
                        { text: "Através de variáveis globais", correct: false },
                        { text: "Por meio de data()", correct: false },
                        { text: "Usando setTimeout()", correct: false }
                    ],
                },
                {
                    question: "O que faz a diretiva v-bind nos componentes Vue?",
                    hint: "Está relacionada à ligação de atributos HTML a dados do componente.",
                    answers: [
                        { text: "Cria eventos personalizados", correct: false },
                        { text: "Vincula atributos HTML a dados do componente", correct: true },
                        { text: "Define estilos CSS inline", correct: false },
                        { text: "Controla loops dentro de templates", correct: false }
                    ],
                },
                {
                    question: "Como o componente filho pode enviar informações de volta ao pai?",
                    hint: "Pense em como os componentes podem se comunicar.",
                    answers: [
                        { text: "Através de variáveis globais", correct: false },
                        { text: "Por meio de props", correct: false },
                        { text: "Alterando diretamente o data do pai", correct: false },
                        { text: "Usando eventos personalizados com $emit", correct: true }
                    ],
                },
                {
                    question: "O que é um “slot” em Vue.js?",
                    hint: "É como se fosse um 'buraco' no componente que tu pode preencher com conteúdo.",
                    answers: [
                        { text: "Um espaço reservado para conteúdo dinâmico em componentes", correct: true },
                        { text: "Um tipo de diretiva para loops", correct: false },
                        { text: "Um método para manipular eventos", correct: false },
                        { text: "Um tipo de variável local", correct: false }
                    ],
                },
                {
                    question: "Qual é o nome do slot usado quando nenhum nome é especificado?",
                    hint: "Quando não nomeias o slot, o Vue usa um tipo de slot padrão pra inserir o conteúdo.",
                    answers: [
                        { text: "Slot global", correct: false },
                        { text: "Slot principal", correct: false },
                        { text: "Slot padrão", correct: true },
                        { text: "Slot vazio", correct: false }
                    ],
                },
                {
                    question: "Como são chamados os slots que possuem nomes específicos atribuídos a eles?",
                    hint: "Esses slots permitem que tu definas diferentes áreas de conteúdo dentro de um componente.",
                    answers: [
                        { text: "Slots personalizados", correct: false },
                        { text: "Slots nomeados", correct: true },
                        { text: "Slots dinâmicos", correct: false },
                        { text: "Slots fixos", correct: false }
                    ],
                },
                {
                    question: "Qual é a principal vantagem de usar slots em componentes Vue.js?",
                    hint: "Pensa na reutilização e personalização do conteúdo.",
                    answers: [
                        { text: "Aumentam a complexidade do componente", correct: false },
                        { text: "Impedem a personalização do conteúdo", correct: false },
                        { text: "Permitem a reutilização de código", correct: true },
                        { text: "Exigem mais código para serem implementados", correct: false }
                    ],
                },
                {
                    question: "Como se define um slot nomeado em um componente Vue.js?",
                    hint: "Pensa no atributo usado para identificar o slot.",
                    answers: [
                        { text: "Através do atributo 'id' no elemento <slot>", correct: false },
                        { text: "Por meio do atributo 'class' no elemento <slot>", correct: false },
                        { text: "Usando o atributo 'type' no elemento <slot>", correct: false },
                        { text: "Usando o atributo 'name' no elemento <slot>", correct: true }
                    ],
                },
                {
                    question: "Para que servem os “scoped slots”?",
                    hint: "Eles permitem que o conteúdo inserido acesse dados internos do componente filho.",
                    answers: [
                        { text: "Servem para estilizar componentes", correct: false },
                        { text: "São usados para criar eventos personalizados", correct: false },
                        { text: "Controlam a renderização condicional", correct: false },
                        { text: "Permitem passar dados do componente filho para o pai", correct: true }
                    ],
                },
                {
                    question: "O que é uma Promise em JavaScript?",
                    hint: "É uma forma de lidar com tarefas como requisições ou temporizadores.",
                    answers: [
                        { text: "Um objeto que representa a eventual conclusão ou falha de uma operação assíncrona", correct: true },
                        { text: "Uma função que bloqueia a execução do código", correct: false },
                        { text: "Uma função síncrona que retorna valores imediatamente", correct: false },
                        { text: "Um tipo de laço de repetição", correct: false }
                    ],
                },
                {
                    question: "Quais são os três estados possíveis de uma Promise?",
                    hint: "Pensa nos estados que uma operação assíncrona pode ter.",
                    answers: [
                        { text: "Iniciada, Em andamento, Concluída", correct: false },
                        { text: "Pendente, Resolvida, Rejeitada", correct: true },
                        { text: "Aberta, Fechada, Cancelada", correct: false },
                        { text: "Ativa, Inativa, Finalizada", correct: false }
                    ],
                },
                {
                    question: "Qual método é usado para tratar uma Promise resolvida com sucesso?",
                    hint: "É o método que recebe o resultado quando a Promise é cumprida.",
                    answers: [
                        { text: ".catch()", correct: false },
                        { text: ".finally()", correct: false },
                        { text: ".then()", correct: true },
                        { text: ".resolve()", correct: false }
                    ],
                },
                {
                    question: "O que faz o async/await em relação às Promises?",
                    hint: "É o método que permite escrever código de forma mais simples.",
                    answers: [
                        { text: "Permite escrever código assíncrono de forma mais legível", correct: true },
                        { text: "Bloqueia a execução do código", correct: false },
                        { text: "Transforma uma Promise em uma função síncrona", correct: false },
                        { text: "Elimina a necessidade de tratar erros", correct: false },
                    ],
                },
                {
                    question: "Qual a principal vantagem das Promises em relação aos callbacks tradicionais?",
                    hint: "Pensa na organização e clareza do código.",
                    answers: [
                        { text: "Aumentar a complexidade do código", correct: false },
                        { text: "Evitar o callback hell e melhorar a legibilidade do código", correct: true },
                        { text: "Impedir a execução de código assíncrono", correct: false },
                        { text: "Exigir mais código para serem implementadas", correct: false }
                    ],
                },
            ],
        };
    },

    computed: {
        currentQuestion() {
            return this.questions[this.currentQuestionIndex];
        },

        feedbackMessage() {
            if (this.score >= 100) return "Excelente! 🔥";
            if (this.score >= 70) return "Muito bom! 😄";
            if (this.score >= 40) return "Pode melhorar 😉";
            return "Continue praticando! 💪";
        },
    },

    methods: {
        startQuiz() {
            this.quizStarted = true;
            this.resetTimer();
        },

        resetTimer() {
            clearInterval(this.timerInterval);
            this.timer = 10;
            this.timerInterval = setInterval(() => {
                this.timer--;
                if (this.timer === 0) {
                    clearInterval(this.timerInterval);
                    this.handleTimeout();
                }
            }, 1000);
        },

        selectAnswer(answer) {
            this.answered = true;
            clearInterval(this.timerInterval);

            if (answer.correct) {
                this.correctAnswers++;
                this.score += 10;
                if (this.timer > 5) this.score += 5; // bônus por rapidez
                this.lastWasWrong = false;
            } else {
                this.score -= 5;
                if (this.lastWasWrong) this.score -= 5; // penalidade dupla
                this.lastWasWrong = true;
            }
        },

        handleTimeout() {
            this.answered = true;
            this.score -= 5;
            this.lastWasWrong = true;
        },

        nextQuestion() {
            this.answered = false;
            this.hintShown = false;
            this.currentQuestionIndex++;
            if (this.currentQuestionIndex < this.questions.length) {
                this.resetTimer();
            }
        },

        showHint() {
            this.hintShown = true;
            this.score -= 2; // penalidade leve por usar dica
        },

        getButtonClass(answer) {
            if (!this.answered) return "";
            return answer.correct ? "correct" : "incorrect";
        },

        restartQuiz() {
            this.quizStarted = false;
            this.currentQuestionIndex = 0;
            this.score = 0;
            this.correctAnswers = 0;
            this.hintShown = false;
            this.lastWasWrong = false;
            clearInterval(this.timerInterval);
        },
    }
}
</script>

  <style>
  * {
    box-sizing: border-box;
    padding: 0;
    margin: 0;
    font-family: "Poppins", sans-serif;
  }

  body {
    background: linear-gradient(135deg, #1b1b2f, #162447);
    color: #fff;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
  }

  .container {
    background: #1f4068;
    padding: 30px;
    border-radius: 16px;
    box-shadow: 0 4px 30px rgba(0, 0, 0, 0.4);
    width: 90%;
    max-width: 700px;
    text-align: center;
    transition: all 0.3s ease;
  }

  .title {
    font-size: 1.8rem;
    margin-bottom: 20px;
    color: #e43f5a;
  }

  .answers-container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin: 20px 0;
  }

  .button {
    background: #e43f5a;
    border: none;
    border-radius: 8px;
    color: #fff;
    font-weight: 600;
    padding: 12px;
    cursor: pointer;
    transition: transform 0.2s, background 0.3s;
  }

  .button:hover:not(:disabled) {
    background: #ff2e63;
    transform: scale(1.05);
  }

  .answer.correct {
    background: #06d6a0;
  }

  .answer.incorrect {
    background: #ef476f;
  }

  .score-timer {
    display: flex;
    justify-content: space-between;
    font-size: 1rem;
    margin-bottom: 10px;
  }

  .hint-box {
    margin-top: 10px;
    background: rgba(255, 255, 255, 0.1);
    border-left: 4px solid #ffd166;
    padding: 8px;
    border-radius: 6px;
    font-size: 0.9rem;
  }

  .end-screen h2 {
    margin-bottom: 10px;
    color: #06d6a0;
  }

  .restart {
    background: #118ab2;
  }

  .start {
    font-size: 1.2rem;
    padding: 14px 28px;
  }

</style>