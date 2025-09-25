<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Infográfico: Transformação Digital do Detran</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #F0F4F8;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 500px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 400px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 400px;
            }
        }
        .flowchart-step {
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 1rem;
            border-radius: 0.5rem;
            color: white;
            min-height: 100px;
            font-weight: 600;
        }
        .flowchart-arrow {
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            color: #0A9396;
            transform: rotate(90deg);
        }
         @media (min-width: 1024px) {
            .flowchart-arrow {
                transform: rotate(0deg);
            }
        }
    </style>
</head>
<body class="text-gray-800">
    <header class="bg-[#005F73] text-white p-8 text-center shadow-lg">
        <h1 class="text-4xl md:text-5xl font-black tracking-tight">Transformação Digital do Detran</h1>
        <p class="text-xl md:text-2xl mt-2 font-light">Rumo ao Futuro: Inovação e Crescimento para o Cidadão</p>
    </header>

    <main class="container mx-auto p-4 md:p-8">
        
        <section id="introduction" class="mb-12">
            <div class="bg-white rounded-lg shadow-md p-6 md:p-8">
                <h2 class="text-3xl font-bold text-[#005F73] mb-4">A necessidade da Modernização</h2>
                <p class="text-lg mb-6">O projeto de transformação digital visa modernizar integralmente os processos dos Departamentos Estaduais de Trânsito. O objetivo é claro: promover maior eficiência operacional, integrar sistemas de forma inteligente, garantir a segurança total dos dados e, fundamentalmente, melhorar a experiência do cidadão com serviços mais rápidos, seguros e acessíveis.</p>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 text-center">
                    <div class="bg-gray-100 p-6 rounded-lg">
                        <span class="text-6xl font-black text-[#EE9B00]">90%</span>
                        <p class="text-lg font-semibold mt-2">dos Serviços serão 100% Digitais</p>
                    </div>
                    <div class="bg-gray-100 p-6 rounded-lg">
                        <span class="text-6xl font-black text-[#CA6702]">50%</span>
                        <p class="text-lg font-semibold mt-2">de Redução no Tempo Médio de Atendimento</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="deliverables" class="mb-12">
             <div class="bg-white rounded-lg shadow-md p-6 md:p-8">
                <h2 class="text-3xl font-bold text-[#005F73] mb-4">Principais Entregas do Projeto</h2>
                <p class="text-lg mb-8">Para alcançar a modernização, o projeto se concentra em entregas estratégicas que formam a base de um Detran mais eficiente e focado no futuro. Estas são as áreas de maior investimento e esforço, visando um impacto direto na qualidade e segurança dos serviços prestados.</p>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
                    <div>
                        <div class="chart-container">
                            <canvas id="deliverablesChart"></canvas>
                        </div>
                    </div>
                    <div class="space-y-4">
                        <div class="flex items-start">
                            <span class="text-2xl font-bold text-[#0A9396] mr-3 mt-1">✓</span>
                            <div>
                                <h3 class="text-xl font-bold">Digitalização e Nuvem</h3>
                                <p>Serviços totalmente online com migração para uma infraestrutura escalável e segura.</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <span class="text-2xl font-bold text-[#EE9B00] mr-3 mt-1">✓</span>
                            <div>
                                <h3 class="text-xl font-bold">Segurança e Prevenção</h3>
                                <p>Políticas robustas, auditorias constantes e sistemas para prevenção de fraudes.</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <span class="text-2xl font-bold text-[#94D2BD] mr-3 mt-1">✓</span>
                            <div>
                                <h3 class="text-xl font-bold">Inteligência de Dados</h3>
                                <p>Painéis de BI e relatórios para decisões estratégicas baseadas em dados.</p>
                            </div>
                        </div>
                         <div class="flex items-start">
                            <span class="text-2xl font-bold text-[#CA6702] mr-3 mt-1">✓</span>
                            <div>
                                <h3 class="text-xl font-bold">Acesso Unificado</h3>
                                <p>Um portal web e um aplicativo móvel integrando todos os serviços ao cidadão.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="methodology" class="mb-12">
            <div class="bg-white rounded-lg shadow-md p-6 md:p-8">
                <h2 class="text-3xl font-bold text-[#005F73] mb-4">Nossa Metodologia de Implementação</h2>
                <p class="text-lg mb-8">A implementação segue um roteiro estruturado em cinco fases, garantindo que cada passo da transformação seja executado com precisão, segurança e alinhamento com as necessidades de cada Detran.</p>
                <div class="grid grid-cols-1 lg:grid-cols-9 gap-4 items-center">
                    <div class="lg:col-span-2">
                        <div class="flowchart-step bg-[#005F73]">1. Diagnóstico e Planejamento</div>
                    </div>
                    <div class="flowchart-arrow">→</div>
                    <div class="lg:col-span-2">
                        <div class="flowchart-step bg-[#0A9396]">2. Infraestrutura e Segurança</div>
                    </div>
                     <div class="flowchart-arrow">→</div>
                    <div class="lg:col-span-2">
                        <div class="flowchart-step bg-[#94D2BD]">3. Digitalização e Automação</div>
                    </div>
                    <div class="w-full lg:col-span-9 flex justify-center text-4xl text-[#0A9396] my-4 transform rotate-90 lg:rotate-90">→</div>
                     <div class="lg:col-start-8 lg:col-span-2">
                        <div class="flowchart-step bg-[#EE9B00]">4. Integração e Interoperabilidade</div>
                    </div>
                     <div class="flowchart-arrow">→</div>
                    <div class="lg:col-start-5 lg:col-span-2">
                        <div class="flowchart-step bg-[#CA6702]">5. Treinamento e Sustentação</div>
                    </div>
                </div>
            </div>
        </section>

        <section id="results" class="mb-12">
            <div class="bg-white rounded-lg shadow-md p-6 md:p-8">
                <h2 class="text-3xl font-bold text-[#005F73] mb-4">Resultados Esperados</h2>
                <p class="text-lg mb-8">A transformação digital trará melhorias mensuráveis em todas as áreas de atuação do Detran. O impacto será percebido tanto na gestão interna quanto, principalmente, na qualidade do serviço oferecido à sociedade, criando um ecossistema de trânsito mais eficiente, transparente e seguro.</p>
                 <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
                    <div class="order-2 md:order-1 space-y-4">
                        <div class="flex items-start">
                             <span class="text-2xl font-bold text-[#0A9396] mr-3 mt-1">🎯</span>
                            <div>
                                <h3 class="text-xl font-bold">Eficiência Operacional</h3>
                                <p>Redução de custos com infraestrutura e processos manuais.</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                             <span class="text-2xl font-bold text-[#94D2BD] mr-3 mt-1">🎯</span>
                            <div>
                                <h3 class="text-xl font-bold">Transparência e Confiança</h3>
                                <p>Maior clareza na gestão e comunicação com a sociedade.</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                             <span class="text-2xl font-bold text-[#EE9B00] mr-3 mt-1">🎯</span>
                            <div>
                                <h3 class="text-xl font-bold">Segurança Aprimorada</h3>
                                <p>Detecção proativa de fraudes e inconsistências documentais.</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                             <span class="text-2xl font-bold text-[#CA6702] mr-3 mt-1">🎯</span>
                            <div>
                                <h3 class="text-xl font-bold">Cidadão Satisfeito</h3>
                                <p>Atendimento 100% digital, reduzindo filas e tempo de espera.</p>
                            </div>
                        </div>
                    </div>
                    <div class="order-1 md:order-2">
                        <div class="chart-container">
                            <canvas id="resultsChart"></canvas>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <footer class="bg-[#005F73] text-white p-6 text-center mt-8">
        <p class="font-bold">Uma iniciativa para uma gestão mais moderna e eficiente.</p>
        <p class="text-sm mt-2">Projeto de Transformação Digital do Detran</p>
    </footer>
    
    <script>
        function wrapLabels(label, maxWidth) {
            if (typeof label !== 'string' || label.length <= maxWidth) {
                return label;
            }
            const words = label.split(' ');
            const lines = [];
            let currentLine = '';
            words.forEach(word => {
                if ((currentLine + word).length > maxWidth) {
                    lines.push(currentLine.trim());
                    currentLine = '';
                }
                currentLine += word + ' ';
            });
            lines.push(currentLine.trim());
            return lines;
        }

        const tooltipTitleCallback = (tooltipItems) => {
            const item = tooltipItems[0];
            let label = item.chart.data.labels[item.dataIndex];
            if (Array.isArray(label)) {
                return label.join(' ');
            }
            return label;
        };
        
        const deliverablesData = {
            labels: ['Tecnologia e Digitalização', 'Segurança e Prevenção', 'Inteligência de Dados', 'Acesso e Usabilidade'],
            datasets: [{
                label: 'Foco do Projeto',
                data: [45, 25, 15, 15],
                backgroundColor: [
                    '#0A9396',
                    '#EE9B00',
                    '#94D2BD',
                    '#CA6702'
                ],
                borderColor: '#FFFFFF',
                borderWidth: 4,
                hoverOffset: 8
            }]
        };

        const deliverablesConfig = {
            type: 'doughnut',
            data: deliverablesData,
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        position: 'bottom',
                        labels: {
                            padding: 20,
                            font: {
                                size: 14
                            }
                        }
                    },
                    tooltip: {
                        callbacks: {
                           title: tooltipTitleCallback
                        }
                    }
                },
                cutout: '60%'
            }
        };

        const resultsDataRaw = {
            labels: ['Satisfação do Cidadão', 'Eficiência Operacional', 'Redução de Custos', 'Transparência', 'Segurança Anti-Fraude', 'Integração de Dados'],
            datasets: [
                {
                    label: 'Antes',
                    data: [40, 30, 25, 35, 45, 20],
                    borderColor: '#AE2012',
                    backgroundColor: 'rgba(174, 32, 18, 0.2)',
                    borderWidth: 2,
                    pointBackgroundColor: '#AE2012',
                    pointRadius: 4
                },
                {
                    label: 'Depois',
                    data: [90, 85, 75, 80, 95, 90],
                    borderColor: '#0A9396',
                    backgroundColor: 'rgba(10, 147, 150, 0.2)',
                    borderWidth: 2,
                    pointBackgroundColor: '#0A9396',
                    pointRadius: 4
                }
            ]
        };

        const resultsData = {
            ...resultsDataRaw,
            labels: resultsDataRaw.labels.map(label => wrapLabels(label, 16))
        };

        const resultsConfig = {
            type: 'radar',
            data: resultsData,
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        position: 'bottom'
                    },
                    tooltip: {
                        callbacks: {
                           title: tooltipTitleCallback
                        }
                    }
                },
                scales: {
                    r: {
                        angleLines: {
                            color: '#E0E0E0'
                        },
                        grid: {
                            color: '#E0E0E0'
                        },
                        pointLabels: {
                            font: {
                                size: 13
                            },
                            color: '#333'
                        },
                        ticks: {
                            backdropColor: 'rgba(255, 255, 255, 0.75)',
                            stepSize: 20
                        },
                        suggestedMin: 0,
                        suggestedMax: 100
                    }
                }
            }
        };

        window.onload = function() {
            const deliverablesCtx = document.getElementById('deliverablesChart').getContext('2d');
            new Chart(deliverablesCtx, deliverablesConfig);

            const resultsCtx = document.getElementById('resultsChart').getContext('2d');
            new Chart(resultsCtx, resultsConfig);
        };
    </script>
</body>
</html>
