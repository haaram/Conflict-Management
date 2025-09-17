<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>갈등관리 스타일 진단</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- Chart.js 라이브러리 추가 -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        body {
            font-family: 'Noto Sans KR', sans-serif;
        }
        /* Custom radio button style */
        .custom-radio:checked {
            background-color: #3b82f6; /* bg-blue-500 */
            border-color: #3b82f6; /* border-blue-500 */
        }
        .custom-radio:checked::after {
            content: '';
            display: block;
            width: 0.5rem;
            height: 0.5rem;
            border-radius: 9999px;
            background-color: white;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
        }
        .custom-radio {
            -webkit-appearance: none;
            -moz-appearance: none;
            appearance: none;
            width: 1rem;
            height: 1rem;
            border: 2px solid #d1d5db; /* border-gray-300 */
            border-radius: 9999px;
            position: relative;
            cursor: pointer;
            outline: none;
            transition: background-color 0.2s, border-color 0.2s;
        }
        /* AI Chat Loader Style */
        .loader {
            width: 24px;
            height: 24px;
            border: 3px solid #f3f3f3;
            border-radius: 50%;
            border-top: 3px solid #3498db;
            -webkit-animation: spin 1s linear infinite;
            animation: spin 1s linear infinite;
        }
        @-webkit-keyframes spin {
            0% { -webkit-transform: rotate(0deg); }
            100% { -webkit-transform: rotate(360deg); }
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">

    <div class="container mx-auto p-4 sm:p-6 md:p-8 max-w-4xl">
        <header class="text-center mb-8">
            <h1 class="text-3xl md:text-4xl font-bold text-gray-900">갈등관리 스타일 진단</h1>
            <p class="mt-2 text-md md:text-lg text-gray-600">자신의 갈등 해결 방식을 알아보고, 더 나은 대인관계를 만들어가세요.</p>
        </header>

        <main class="bg-white p-6 sm:p-8 rounded-2xl shadow-lg">
            <div id="introduction">
                <h2 class="text-xl font-semibold mb-4 text-blue-600">진단 안내</h2>
                <p class="mb-6 text-gray-700">총 30개의 문항이 제시됩니다. 각 문항은 두 개의 선택지로 구성되어 있습니다. 자신의 평소 생각이나 행동과 더 가깝다고 생각되는 쪽을 하나만 선택해주세요. 모든 문항에 답해야 정확한 결과를 얻을 수 있습니다.</p>
                <button id="start-btn" class="w-full bg-blue-600 text-white font-bold py-3 px-6 rounded-lg hover:bg-blue-700 transition-colors duration-300 focus:outline-none focus:ring-4 focus:ring-blue-300">
                    진단 시작하기
                </button>
            </div>

            <form id="diagnosis-form" class="hidden">
                <div id="questions-container" class="space-y-8">
                    <!-- Questions will be dynamically added here -->
                </div>
                <div class="mt-10 text-center">
                    <button type="submit" class="w-full md:w-auto bg-green-600 text-white font-bold py-3 px-8 rounded-lg hover:bg-green-700 transition-colors duration-300 focus:outline-none focus:ring-4 focus:ring-green-300">
                        결과 보기
                    </button>
                </div>
            </form>

            <div id="result-container" class="hidden mt-8">
                <!-- Results will be displayed here -->
            </div>
        </main>
        
        <footer class="text-center mt-8">
            <p class="text-sm text-gray-500">Thomas-Kilmann Conflict Mode Instrument (TKI) 모델을 기반으로 합니다.</p>
        </footer>
    </div>

    <script>
        let myPrimaryStyleKey = null; // Variable to store the user's primary style
        let chatHistory = []; // Variable to store chat history

        const questions = [
            { q: 1, a: { text: "나는 가끔 문제해결의 책임을 상대방이 지도록 내버려 두곤 한다.", style: '라' }, b: { text: "나는 서로가 동의하지 않는 일들에 대해 협상하기 보다 서로가 동의하는 일들에 대해 강조한다.", style: '마' } },
            { q: 2, a: { text: "나는 타협적인 문제해결책을 모색하려고 한다.", style: '다' }, b: { text: "나는 상대방과 나의 관심사를 모두 충족시키려고 시도한다.", style: '나' } },
            { q: 3, a: { text: "나는 대체로 나의 목적을 달성하기 위해 끝까지 밀고 나간다.", style: '가' }, b: { text: "나는 아마 상대방의 감정을 상하지 않게 하고 서로간의 관계를 유지하려고 노력할 것이다.", style: '마' } },
            { q: 4, a: { text: "나는 타협적인 해결책을 모색하려고 한다.", style: '다' }, b: { text: "나는 때때로 상대방이 바라는 바를 위해서 내 자신이 바라는 바를 희생한다.", style: '마' } },
            { q: 5, a: { text: "나는 해결책을 찾기 위해 끊임없이 상대방의 도움을 요청한다.", style: '나' }, b: { text: "나는 불필요한 긴장을 피하려고 한다.", style: '라' } },
            { q: 6, a: { text: "나는 나에게 불편한 자리를 회피하려고 한다.", style: '라' }, b: { text: "나는 어떤 논쟁에서든 나의 입장을 관철시키려고 한다.", style: '가' } },
            { q: 7, a: { text: "나는 논쟁의 소지가 있는 문제에 대해서는 그 결정을 나중으로 미루려고 한다.", style: '라' }, b: { text: "나는 상대방이 양보하도록 하기 위해 나의 모든 영향력을 동원한다.", style: '가' } },
            { q: 8, a: { text: "나는 나의 아이디어를 관철시키기 위해 노력한다.", style: '가' }, b: { text: "나는 상대방과 나의 모든 관심사를 즉각적으로 해결하려고 한다.", style: '나' } },
            { q: 9, a: { text: "나는 거의 예외없이 나의 목표를 추구한다.", style: '가' }, b: { text: "나는 문제에 대한 해결책이 발견될 때까지는 그 문제에 대한 논의를 미룬다.", style: '라' } },
            { q: 10, a: { text: "나는 서로의 차이점을 즉각적으로 해결하려고 한다.", style: '나' }, b: { text: "나는 상대방의 기분을 좋게 해주고 우호적인 관계를 유지하려고 한다.", style: '마' } },
            { q: 11, a: { text: "나는 상대방의 감정을 진정시켜 주려고 노력하며, 그 결과로써 우리의 관계를 보존하려고 한다.", style: '마' }, b: { text: "나는 나의 주장이 정당함을 상대방에게 납득시키려고 노력한다.", style: '가' } },
            { q: 12, a: { text: "나는 상대방의 의견과 나의 의견의 중간을 절충하는 입장을 제안한다.", style: '다' }, b: { text: "나는 논쟁의 소지가 될 만한 주제는 가능한 한 피한다.", style: '라' } },
            { q: 13, a: { text: "나는 논쟁을 피하려고 한다.", style: '라' }, b: { text: "나는 우리가 가진 모든 관심사를 다 해결할 수 있는 해결책을 찾으려고 노력한다.", style: '나' } },
            { q: 14, a: { text: "나는 내가 원하는 바를 단호하게 주장한다.", style: '가' }, b: { text: "나는 상대방이 만족하도록 노력한다.", style: '마' } },
            { q: 15, a: { text: "나는 나의 목적을 달성하기 위해 집요하게 노력한다.", style: '가' }, b: { text: "나는 타협안을 제안한다.", style: '다' } },
            { q: 16, a: { text: "나는 상대방의 기분을 맞춰주려고 노력한다.", style: '마' }, b: { text: "나는 때로는 어떤 주제에 대한 논쟁을 피하는 것이 현명하다고 생각한다.", style: '라' } },
            { q: 17, a: { text: "나는 약간의 손해를 감수하더라도 타협하려고 한다.", style: '다' }, b: { text: "나는 어떤 논쟁에서는 침묵을 지키려고 한다.", style: '라' } },
            { q: 18, a: { text: "나는 상대방이 자신의 입장을 견지하는 데서 기쁨을 느낀다면 그렇게 하도록 할 것이다.", style: '마' }, b: { text: "나는 상대방이 나의 입장을 존중해 준다면 나도 그 사람의 입장을 유지하도록 허용할 것이다.", style: '다' } },
            { q: 19, a: { text: "나는 모든 관심사와 문제들을 곧바로 터 놓고 이야기 하려고 시도할 것이다.", style: '나' }, b: { text: "나는 어떤 문제에 대해서 충분히 숙고할 시간이 있을 때까지 그것을 미루어 두려고 한다.", style: '라' } },
            { q: 20, a: { text: "나는 서로간의 차이를 해소 시키려고 시도한다.", style: '나' }, b: { text: "나는 이해 득실상 양자 모두에게 공정한 입장을 찾으려고 한다.", style: '다' } },
            { q: 21, a: { text: "나는 협상해 가는 과정에서 상대방이 바라는 바를 배려해 주고 있다.", style: '마' }, b: { text: "나는 문제를 항상 직접 터놓고 토론하는 편이다.", style: '나' } },
            { q: 22, a: { text: "나는 상대방의 입장과 나의 입장간의 중간지점을 찾으려고 한다.", style: '다' }, b: { text: "나는 내가 하고 싶은 바를 주장한다.", style: '가' } },
            { q: 23, a: { text: "나는 우리 모두가 바라는 바를 만족시키는데 항상 관심을 갖는다.", style: '나' }, b: { text: "나는 가끔 문제해결의 책임을 상대방이 지도록 내버려 두곤 한다.", style: '라' } },
            { q: 24, a: { text: "나는 만약 상대방의 입장이 그에게 매우 중요하다면 나의 생각은 잠시 접어둘 것이다.", style: '마' }, b: { text: "나는 상대방으로 하여금 타협하도록 노력한다.", style: '다' } },
            { q: 25, a: { text: "나는 상대방에게 나의 생각이 옳다는 것을 납득시키려고 노력한다.", style: '가' }, b: { text: "나는 상대방과 나의 모든 걱정거리를 해소하려고 노력한다.", style: '나' } },
            { q: 26, a: { text: "나는 상대방에게 타협안을 제안한다.", style: '다' }, b: { text: "나는 거의 항상 상대방의 욕구를 충족시키려고 노력한다.", style: '마' } },
            { q: 27, a: { text: "나는 종종 의견 차이가 있는 논쟁을 피한다.", style: '나' }, b: { text: "나는 거의 항상 상대방의 욕구를 만족시키려고 노력한다.", style: '마' } },
            { q: 28, a: { text: "나는 나의 목표를 달성하기 위해 끈질기게 노력한다.", style: '가' }, b: { text: "나는 상대방과 나의 모든 관심사를 해결하려고 한다.", style: '나' } },
            { q: 29, a: { text: "나는 서로의 입장의 중간지점을 찾으려고 한다.", style: '다' }, b: { text: "나는 나의 주장이 관철되도록 노력한다.", style: '가' } },
            { q: 30, a: { text: "나는 의견차이가 있을 때 침묵하는 편이다.", style: '라' }, b: { text: "나는 상대방의 기분을 좋게 해주려고 노력한다.", style: '마' } }
        ];

        const styleInfo = {
            '가': { name: '경쟁형', description: '자신의 목표 달성을 가장 중요하게 생각하며, 상대방을 설득하거나 이기려고 하는 유형입니다. 자기 주장이 뚜렷하고 적극적이지만, 자칫하면 관계에 갈등을 일으킬 수 있습니다. 신속한 결정이 필요할 때 유용합니다.' },
            '나': { name: '통합형', description: '자신과 상대방 모두의 목표를 만족시키는 해결책(Win-Win)을 찾으려고 노력하는 유형입니다. 문제를 깊이 파고들어 창의적인 대안을 모색하며, 관계 증진에도 긍정적입니다. 시간과 노력이 많이 필요할 수 있습니다.' },
            '다': { name: '타협형', description: '서로 조금씩 양보하여 중간 지점에서 합의점을 찾으려는 유형입니다. 신속하고 공평한 해결책을 찾을 수 있지만, 양측 모두 완전히 만족하지는 못할 수 있습니다. 복잡하지 않은 문제에 효과적입니다.' },
            '라': { name: '회피형', description: '갈등 상황 자체를 피하거나 문제 해결을 미루려는 유형입니다. 당장의 감정적 소모는 피할 수 있지만, 문제가 해결되지 않고 남아 더 큰 갈등으로 번질 수 있습니다. 사소한 문제이거나 준비할 시간이 필요할 때 사용될 수 있습니다.' },
            '마': { name: '순응형', description: '자신의 욕구보다 상대방의 욕구를 우선시하고, 상대방의 의견에 맞춰주려는 유형입니다. 조화로운 관계를 유지하는 데 도움이 되지만, 자신의 의견을 충분히 표현하지 못해 불만이 쌓일 수 있습니다. 자신이 틀렸음을 알았을 때나, 상대방에게 더 중요한 문제일 때 효과적입니다.' }
        };

        const startBtn = document.getElementById('start-btn');
        const introduction = document.getElementById('introduction');
        const diagnosisForm = document.getElementById('diagnosis-form');
        const questionsContainer = document.getElementById('questions-container');
        const resultContainer = document.getElementById('result-container');

        startBtn.addEventListener('click', () => {
            introduction.classList.add('hidden');
            diagnosisForm.classList.remove('hidden');
            renderQuestions();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        });

        function renderQuestions() {
            let questionsHTML = '';
            questions.forEach((item, index) => {
                questionsHTML += `
                    <div class="p-5 border border-gray-200 rounded-lg bg-gray-50/50">
                        <p class="font-semibold text-lg mb-4 text-gray-800">${index + 1}. 다음 중 당신과 더 가까운 설명은 무엇인가요?</p>
                        <div class="space-y-3">
                            <label for="q${item.q}a" class="flex items-center p-3 rounded-md border-2 border-gray-200 hover:border-blue-400 has-[:checked]:border-blue-500 has-[:checked]:bg-blue-50 transition-all cursor-pointer">
                                <input type="radio" id="q${item.q}a" name="q${item.q}" value="a" class="custom-radio mr-4 flex-shrink-0">
                                <span class="text-gray-700">${item.a.text}</span>
                            </label>
                            <label for="q${item.q}b" class="flex items-center p-3 rounded-md border-2 border-gray-200 hover:border-blue-400 has-[:checked]:border-blue-500 has-[:checked]:bg-blue-50 transition-all cursor-pointer">
                                <input type="radio" id="q${item.q}b" name="q${item.q}" value="b" class="custom-radio mr-4 flex-shrink-0">
                                <span class="text-gray-700">${item.b.text}</span>
                            </label>
                        </div>
                    </div>
                `;
            });
            questionsContainer.innerHTML = questionsHTML;
        }

        diagnosisForm.addEventListener('submit', function(event) {
            event.preventDefault();
            
            const formData = new FormData(diagnosisForm);
            const answers = {};
            let allAnswered = true;

            for (let i = 1; i <= questions.length; i++) {
                const answer = formData.get(`q${i}`);
                if (!answer) {
                    allAnswered = false;
                    break;
                }
                answers[`q${i}`] = answer;
            }

            if (!allAnswered) {
                alert('모든 문항에 답변해주세요.');
                return;
            }

            calculateAndShowResults(answers);
        });
        
        function calculateAndShowResults(answers) {
            const scores = { '가': 0, '나': 0, '다': 0, '라': 0, '마': 0 };
            
            questions.forEach(q => {
                const selectedOption = answers[`q${q.q}`];
                const style = q[selectedOption].style;
                scores[style]++;
            });

            const sortedScores = Object.entries(scores)
                .map(([style, score]) => ({ style, score }))
                .sort((a, b) => b.score - a.score);
            
            const maxScore = sortedScores[0].score;
            const primaryStyles = sortedScores.filter(s => s.score === maxScore);
            myPrimaryStyleKey = primaryStyles[0].style;

            let resultHTML = `
                <h2 class="text-2xl md:text-3xl font-bold text-center mb-6 text-gray-900">진단 결과</h2>
                <div class="mb-8 p-6 bg-blue-50 border-l-4 border-blue-500 rounded-r-lg">
                    <h3 class="text-xl font-semibold text-blue-800 mb-2">당신의 주된 갈등관리 스타일은 <br class="sm:hidden" /> <span class="text-blue-600">${primaryStyles.map(s => styleInfo[s.style].name).join(', ')}</span> 입니다.</h3>
                    <p class="text-gray-700">${styleInfo[primaryStyles[0].style].description}</p>
                </div>
                
                <h3 class="text-xl font-semibold mb-4 text-center text-gray-800">종합 분석 그래프</h3>
                <div class="w-full max-w-md mx-auto my-6">
                    <canvas id="resultChart"></canvas>
                </div>

                <div class="space-y-4 mt-8">
            `;
            
            ['가', '나', '다', '라', '마'].forEach((styleKey) => {
                const info = styleInfo[styleKey];
                const score = scores[styleKey];
                resultHTML += `
                    <div class="p-4 border rounded-lg">
                       <div class="flex justify-between items-center">
                           <span class="font-semibold text-lg">${info.name}</span>
                           <span class="font-bold text-lg text-gray-700">${score}점</span>
                       </div>
                       <p class="mt-1 text-sm text-gray-600">${info.description}</p>
                    </div>
                `;
            });

            resultHTML += `</div>
            
            <div id="team-coach-container" class="mt-12 p-6 bg-gray-100 rounded-xl">
                <div id="coach-setup">
                    <h3 class="text-xl font-bold mb-4 text-center text-gray-800">AI 커뮤니케이션 코칭</h3>
                    <p class="text-center text-gray-600 mb-6">팀원의 갈등관리 스타일을 선택하고 AI와 함께 대화 실습을 시작해보세요.</p>
                    <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
                        <select id="team-member-style" class="w-full sm:w-auto p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                            <option value="" disabled selected>팀원의 스타일 선택</option>
                            <option value="가">${styleInfo['가'].name}</option>
                            <option value="나">${styleInfo['나'].name}</option>
                            <option value="다">${styleInfo['다'].name}</option>
                            <option value="라">${styleInfo['라'].name}</option>
                            <option value="마">${styleInfo['마'].name}</option>
                        </select>
                        <button id="start-ai-coach-btn" class="w-full sm:w-auto bg-indigo-600 text-white font-bold py-3 px-6 rounded-lg hover:bg-indigo-700 transition-colors">AI 코칭 시작</button>
                    </div>
                </div>
                <div id="ai-coach-chat" class="hidden">
                     <h3 class="text-xl font-bold mb-2 text-center text-gray-800">AI 대화 실습</h3>
                     <div id="scenario" class="p-4 mb-4 bg-indigo-50 text-indigo-800 rounded-lg text-center"></div>
                     <div id="chat-box" class="h-64 overflow-y-auto p-4 border rounded-lg bg-white mb-4 space-y-4"></div>
                     <div id="ai-feedback" class="p-3 mb-4 bg-yellow-50 text-yellow-800 rounded-lg min-h-[50px] hidden"></div>
                     <div class="flex gap-2">
                        <input type="text" id="user-input" class="flex-grow p-2 border rounded-lg" placeholder="메시지를 입력하세요...">
                        <button id="send-btn" class="bg-blue-500 text-white font-bold py-2 px-4 rounded-lg hover:bg-blue-600">전송</button>
                     </div>
                </div>
            </div>

            <div class="mt-8 text-center">
                <button onclick="window.location.reload()" class="bg-gray-600 text-white font-bold py-3 px-8 rounded-lg hover:bg-gray-700 transition-colors duration-300">
                    다시 진단하기
                </button>
            </div>`;

            diagnosisForm.classList.add('hidden');
            resultContainer.innerHTML = resultHTML;
            resultContainer.classList.remove('hidden');

            const ctx = document.getElementById('resultChart').getContext('2d');
            new Chart(ctx, {
                type: 'radar',
                data: {
                    labels: [styleInfo['가'].name, styleInfo['나'].name, styleInfo['다'].name, styleInfo['라'].name, styleInfo['마'].name],
                    datasets: [{
                        label: '나의 갈등관리 스타일',
                        data: [scores['가'], scores['나'], scores['다'], scores['라'], scores['마']],
                        backgroundColor: 'rgba(59, 130, 246, 0.2)',
                        borderColor: 'rgba(59, 130, 246, 1)',
                        borderWidth: 2,
                        pointBackgroundColor: 'rgba(59, 130, 246, 1)',
                        pointBorderColor: '#fff',
                        pointHoverBackgroundColor: '#fff',
                        pointHoverBorderColor: 'rgba(59, 130, 246, 1)'
                    }]
                },
                options: { scales: { r: { suggestedMin: 0, suggestedMax: 12, ticks: { stepSize: 2 }, pointLabels: { font: { size: 14, weight: 'bold' } } } }, plugins: { legend: { position: 'top' } } }
            });

            document.getElementById('start-ai-coach-btn').addEventListener('click', startAiCoaching);
            document.getElementById('send-btn').addEventListener('click', sendChatMessage);
            document.getElementById('user-input').addEventListener('keyup', (event) => {
                if (event.key === 'Enter') {
                    sendChatMessage();
                }
            });


            resultContainer.scrollIntoView({ behavior: 'smooth' });
        }

        function getScenario(myStyle, teamStyle) {
            return `중요한 프로젝트 마감일이 다가오는데, 팀의 핵심 업무 방향에 대해 당신과 팀원의 의견이 다릅니다. 당신(${styleInfo[myStyle].name})은(는) 이 문제를 해결해야 합니다. AI는 ${styleInfo[teamStyle].name} 유형의 팀원 역할을 맡습니다. 대화를 시작해보세요.`;
        }

        function startAiCoaching() {
            const teamMemberStyle = document.getElementById('team-member-style').value;
            if (!teamMemberStyle) {
                alert("팀원의 스타일을 먼저 선택해주세요.");
                return;
            }
            
            document.getElementById('coach-setup').classList.add('hidden');
            const chatInterface = document.getElementById('ai-coach-chat');
            chatInterface.classList.remove('hidden');

            const scenarioText = getScenario(myPrimaryStyleKey, teamMemberStyle);
            document.getElementById('scenario').textContent = scenarioText;
            
            chatHistory = [{ role: "user", parts: [{ text: `대화 시나리오: ${scenarioText}` }] }];
        }

        async function sendChatMessage() {
            const userInput = document.getElementById('user-input');
            const message = userInput.value.trim();
            if (!message) return;

            const chatBox = document.getElementById('chat-box');
            chatBox.innerHTML += `<div class="text-right"><span class="bg-blue-500 text-white rounded-lg py-2 px-4 inline-block">나: ${message}</span></div>`;
            userInput.value = '';
            chatBox.scrollTop = chatBox.scrollHeight;

            chatHistory.push({ role: "user", parts: [{ text: message }] });

            const feedbackDiv = document.getElementById('ai-feedback');
            feedbackDiv.classList.remove('hidden');
            feedbackDiv.innerHTML = `<div class="flex items-center justify-center"><div class="loader mr-2"></div> AI가 응답과 피드백을 생성 중입니다...</div>`;

            const teamMemberStyle = document.getElementById('team-member-style').value;
            
            const systemPrompt = `당신은 직장 내 갈등 상황을 시뮬레이션하는 AI 역할극 파트너입니다. 당신은 '${styleInfo[teamMemberStyle].name}' 유형의 성향을 가진 팀원 역할을 맡게 됩니다. 사용자의 메시지에 대해 당신의 성향에 맞춰 현실적으로 응답해주세요. 그리고 응답 후에는, 사용자의 마지막 메시지가 당신의 성향을 가진 사람에게 어떻게 들렸을지에 대한 짧고 건설적인 피드백을 제공해야 합니다. 항상 JSON 형식으로 응답하고, 'inCharacterResponse' 필드에는 역할극 응답을, 'feedback' 필드에는 피드백을 담아주세요.`;

            try {
                 const apiKey = "";
                 const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;

                const payload = {
                    contents: chatHistory,
                    systemInstruction: { parts: [{ text: systemPrompt }] },
                    generationConfig: {
                        responseMimeType: "application/json",
                        responseSchema: {
                            type: "OBJECT",
                            properties: {
                                "inCharacterResponse": { "type": "STRING", "description": "AI's role-play response." },
                                "feedback": { "type": "STRING", "description": "Constructive feedback on the user's message." }
                            },
                            required: ["inCharacterResponse", "feedback"]
                        }
                    }
                };

                const response = await fetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });
                
                if (!response.ok) {
                    throw new Error(`API call failed with status: ${response.status}`);
                }

                const result = await response.json();
                const aiResponseText = result.candidates[0].content.parts[0].text;
                const aiResponseJson = JSON.parse(aiResponseText);

                const { inCharacterResponse, feedback } = aiResponseJson;
                
                chatHistory.push({ role: "model", parts: [{ text: inCharacterResponse }] });

                chatBox.innerHTML += `<div><span class="bg-gray-200 text-gray-800 rounded-lg py-2 px-4 inline-block">팀원 (AI): ${inCharacterResponse}</span></div>`;
                chatBox.scrollTop = chatBox.scrollHeight;

                feedbackDiv.innerHTML = `<p><span class="font-bold">AI 코치 피드백:</span> ${feedback}</p>`;

            } catch (error) {
                console.error("Error calling Gemini API:", error);
                feedbackDiv.innerHTML = `<p class="text-red-500">AI 코칭 중 오류가 발생했습니다. 잠시 후 다시 시도해주세요.</p>`;
            }
        }
    </script>
</body>
</html>


