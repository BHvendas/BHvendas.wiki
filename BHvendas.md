<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BHvendas - Personalizações e Moedas para Jogos</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .price-card {
            transition: all 0.3s ease;
        }
        .price-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }
        .emoji-bg {
            font-size: 2rem;
            margin-bottom: 0.5rem;
        }
        .whatsapp-btn {
            background-color: #25D366;
            transition: all 0.3s ease;
        }
        .whatsapp-btn:hover {
            background-color: #128C7E;
        }
        .pix-btn {
            background-color: #32BBAD;
            transition: all 0.3s ease;
        }
        .pix-btn:hover {
            background-color: #259C8E;
        }
        .review-card {
            transition: all 0.3s ease;
        }
        .review-card:hover {
            transform: scale(1.02);
        }
        .star-rating {
            color: #FFD700;
        }
    </style>
</head>
<body class="bg-gray-100 font-sans">
    <!-- Header -->
    <header class="bg-gradient-to-r from-blue-600 to-purple-600 text-white py-8">
        <div class="container mx-auto px-4 text-center">
            <h1 class="text-4xl md:text-5xl font-bold mb-2">BHvendas</h1>
            <p class="text-xl md:text-2xl">Personalizações e moedas para seu jogo favorito</p>
        </div>
    </header>

    <!-- Main Content -->
    <main class="container mx-auto px-4 py-8">
        <!-- Services Section -->
        <section class="mb-12">
            <h2 class="text-3xl font-bold text-center mb-8 text-gray-800">Nossos Serviços</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Personalization Services -->
                <div class="bg-white rounded-lg shadow-lg overflow-hidden price-card">
                    <div class="bg-gradient-to-r from-blue-500 to-purple-500 p-4 text-white">
                        <h3 class="text-xl font-bold text-center">Trabalhos de Personalização</h3>
                    </div>
                    <div class="p-4">
                        <ul class="space-y-2">
                            <li class="flex justify-between items-center border-b pb-2">
                                <span class="emoji-bg">⚡</span>
                                <span>W16</span>
                                <span class="font-bold">R$ 2,90</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span class="emoji-bg">📢</span>
                                <span>Buzinas</span>
                                <span class="font-bold">R$ 2,90</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span class="emoji-bg">💨</span>
                                <span>Fumaça</span>
                                <span class="font-bold">R$ 4,50</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span class="emoji-bg">🚨</span>
                                <span>Sirene</span>
                                <span class="font-bold">R$ 1,90</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span class="emoji-bg">👔</span>
                                <span>Roupas</span>
                                <span class="font-bold">R$ 1,25</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span class="emoji-bg">🏘️</span>
                                <span>Casas</span>
                                <span class="font-bold">R$ 1,00</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span class="emoji-bg">🕺</span>
                                <span>Danças</span>
                                <span class="font-bold">R$ 2,00</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span class="emoji-bg">🛞</span>
                                <span>Rodas</span>
                                <span class="font-bold">R$ 1,70</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span class="emoji-bg">🆔</span>
                                <span>Personalizar ID</span>
                                <span class="font-bold">R$ 2,00</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span class="emoji-bg">🏅</span>
                                <span>Mudar Vitórias</span>
                                <span class="font-bold">R$ 2,30</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span class="emoji-bg">❌</span>
                                <span>Mudar Derrotas</span>
                                <span class="font-bold">R$ 2,30</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span class="emoji-bg">👑</span>
                                <span>Colocar King</span>
                                <span class="font-bold">R$ 3,80</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span class="emoji-bg">🚘💸</span>
                                <span>Liberar Carros Pagos</span>
                                <span class="font-bold">R$ 3,00</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span class="emoji-bg">🟰</span>
                                <span>Clonar Conta</span>
                                <span class="font-bold">R$ 6,00</span>
                            </li>
                        </ul>
                    </div>
                </div>

                <!-- Gold Services -->
                <div class="bg-white rounded-lg shadow-lg overflow-hidden price-card">
                    <div class="bg-gradient-to-r from-yellow-500 to-amber-500 p-4 text-white">
                        <h3 class="text-xl font-bold text-center">🪙 Gold (Moeda do Jogo)</h3>
                    </div>
                    <div class="p-4">
                        <ul class="space-y-2">
                            <li class="flex justify-between items-center border-b pb-2">
                                <span>10K</span>
                                <span class="font-bold">R$ 2,25</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span>20K</span>
                                <span class="font-bold">R$ 2,50</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span>30K</span>
                                <span class="font-bold">R$ 3,65</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span>50K</span>
                                <span class="font-bold">R$ 3,90</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span>100K</span>
                                <span class="font-bold">R$ 4,15</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span>250K</span>
                                <span class="font-bold">R$ 4,40</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span>500K</span>
                                <span class="font-bold">R$ 4,65</span>
                            </li>
                        </ul>
                    </div>
                </div>

                <!-- Money and Plans -->
                <div class="bg-white rounded-lg shadow-lg overflow-hidden price-card">
                    <div class="bg-gradient-to-r from-green-500 to-emerald-500 p-4 text-white">
                        <h3 class="text-xl font-bold text-center">💸 Money (Moeda do Jogo)</h3>
                    </div>
                    <div class="p-4">
                        <ul class="space-y-2 mb-6">
                            <li class="flex justify-between items-center border-b pb-2">
                                <span>50M</span>
                                <span class="font-bold">R$ 1,60</span>
                            </li>
                            <li class="flex justify-between items-center border-b pb-2">
                                <span>❌ Deletar Amigos ou Conta</span>
                                <span class="font-bold text-green-600">Grátis</span>
                            </li>
                        </ul>

                        <div class="bg-gradient-to-r from-blue-500 to-purple-500 p-4 text-white rounded-lg mb-4">
                            <h3 class="text-xl font-bold text-center">🗓️📈 Planos de Gold e Money</h3>
                        </div>
                        <ul class="space-y-4">
                            <li class="bg-gray-50 p-3 rounded-lg">
                                <div class="font-bold">Diário: R$ 2,50</div>
                                <div class="text-sm">Máximo: 10K Gold</div>
                                <div class="text-sm">Máximo: 50M Money</div>
                            </li>
                            <li class="bg-gray-50 p-3 rounded-lg">
                                <div class="font-bold">Semanal: R$ 4,00</div>
                                <div class="text-sm">Máximo: 200K Gold</div>
                                <div class="text-sm">Máximo: 50M Money</div>
                            </li>
                            <li class="bg-gray-50 p-3 rounded-lg border-2 border-yellow-400">
                                <div class="font-bold">Permanente: R$ 15,00</div>
                                <div class="text-sm">Acesso Ilimitado</div>
                            </li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- Contact Buttons -->
        <section class="mb-12">
            <h2 class="text-3xl font-bold text-center mb-8 text-gray-800">Entre em Contato</h2>
            <div class="flex flex-col md:flex-row justify-center gap-6">
                <a href="https://wa.me/556791870782" target="_blank" class="whatsapp-btn text-white py-3 px-6 rounded-full flex items-center justify-center gap-2 text-lg font-semibold">
                    <i class="fab fa-whatsapp text-2xl"></i> WhatsApp
                </a>
                <button onclick="copyPix()" class="pix-btn text-white py-3 px-6 rounded-full flex items-center justify-center gap-2 text-lg font-semibold">
                    <i class="fas fa-qrcode text-2xl"></i> Copiar PIX
                </button>
            </div>
            <div id="pix-code" class="hidden">00020126330014BR.GOV.BCB.PIX0111060658711095204000053039865802BR5925Bruno Henrique Carrera Ga6009SAO PAULO62140510yq9kAV4uIT6304CFF9</div>
        </section>

        <!-- Reviews Section -->
        <section>
            <h2 class="text-3xl font-bold text-center mb-8 text-gray-800">Avaliações de Clientes</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Generate 9 review cards (3 rows) -->
                <div class="review-card bg-white p-6 rounded-lg shadow">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 rounded-full bg-gray-300 flex items-center justify-center text-xl font-bold mr-4">J</div>
                        <div>
                            <h4 class="font-bold">João Silva</h4>
                            <div class="star-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">Serviço rápido e eficiente! Comprei gold e recebi em minutos. Recomendo!</p>
                </div>
                
                <div class="review-card bg-white p-6 rounded-lg shadow">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 rounded-full bg-gray-300 flex items-center justify-center text-xl font-bold mr-4">M</div>
                        <div>
                            <h4 class="font-bold">Maria Oliveira</h4>
                            <div class="star-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star-half-alt"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">Personalizei meu carro e ficou incrível! Atendimento excelente.</p>
                </div>
                
                <div class="review-card bg-white p-6 rounded-lg shadow">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 rounded-full bg-gray-300 flex items-center justify-center text-xl font-bold mr-4">P</div>
                        <div>
                            <h4 class="font-bold">Pedro Santos</h4>
                            <div class="star-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">Comprei o plano permanente e valeu cada centavo! Sempre disponíveis.</p>
                </div>
                
                <div class="review-card bg-white p-6 rounded-lg shadow">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 rounded-full bg-gray-300 flex items-center justify-center text-xl font-bold mr-4">A</div>
                        <div>
                            <h4 class="font-bold">Ana Costa</h4>
                            <div class="star-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="far fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">Ótimo preço para as moedas, mais barato que outros sites.</p>
                </div>
                
                <div class="review-card bg-white p-6 rounded-lg shadow">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 rounded-full bg-gray-300 flex items-center justify-center text-xl font-bold mr-4">L</div>
                        <div>
                            <h4 class="font-bold">Lucas Pereira</h4>
                            <div class="star-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">Clonaram minha conta rapidamente, serviço discreto e profissional.</p>
                </div>
                
                <div class="review-card bg-white p-6 rounded-lg shadow">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 rounded-full bg-gray-300 flex items-center justify-center text-xl font-bold mr-4">C</div>
                        <div>
                            <h4 class="font-bold">Carla Mendes</h4>
                            <div class="star-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">Adorei as personalizações de dança e roupas, ficou perfeito!</p>
                </div>
                
                <div class="review-card bg-white p-6 rounded-lg shadow">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 rounded-full bg-gray-300 flex items-center justify-center text-xl font-bold mr-4">R</div>
                        <div>
                            <h4 class="font-bold">Rafael Alves</h4>
                            <div class="star-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star-half-alt"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">Comprei 500K de gold e recebi na hora, sem problemas.</p>
                </div>
                
                <div class="review-card bg-white p-6 rounded-lg shadow">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 rounded-full bg-gray-300 flex items-center justify-center text-xl font-bold mr-4">F</div>
                        <div>
                            <h4 class="font-bold">Fernanda Lima</h4>
                            <div class="star-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="far fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">Bom atendimento, mas demorou um pouco mais que o esperado.</p>
                </div>
                
                <div class="review-card bg-white p-6 rounded-lg shadow">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 rounded-full bg-gray-300 flex items-center justify-center text-xl font-bold mr-4">G</div>
                        <div>
                            <h4 class="font-bold">Gustavo Rocha</h4>
                            <div class="star-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">Melhor site para comprar moedas, preços justos e entrega rápida.</p>
                </div>
            </div>
            
            <!-- Review Counter -->
            <div class="mt-8 text-center">
                <div class="inline-block bg-blue-100 text-blue-800 px-4 py-2 rounded-full">
                    <span class="font-bold">123</span> avaliações positivas
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-8">
        <div class="container mx-auto px-4 text-center">
            <p class="mb-4">© 2023 BHvendas - Todos os direitos reservados</p>
            <p class="text-sm text-gray-400">Este site não está afiliado ao jogo mencionado. Todos os serviços são prestados por terceiros.</p>
        </div>
    </footer>

    <script>
        function copyPix() {
            const pixCode = document.getElementById('pix-code').textContent;
            navigator.clipboard.writeText(pixCode).then(() => {
                alert('Código PIX copiado para a área de transferência!');
            }).catch(err => {
                console.error('Erro ao copiar texto: ', err);
                // Fallback for browsers that don't support clipboard API
                const textarea = document.createElement('textarea');
                textarea.value = pixCode;
                document.body.appendChild(textarea);
                textarea.select();
                document.execCommand('copy');
                document.body.removeChild(textarea);
                alert('Código PIX copiado para a área de transferência!');
            });
        }
    </script>
</body>
</html>