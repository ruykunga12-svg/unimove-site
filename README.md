# unimove-site
<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Unimove - Transporte Universitário</title>
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
  <style>
    * {margin:0; padding:0; box-sizing:border-box;}
    body {font-family: 'Roboto', sans-serif; line-height: 1.6; color: #333; background: #f8f9fa;}
    a {text-decoration:none; color: inherit;}

    header {background: linear-gradient(135deg, #007BFF, #00BFFF); color:white; padding:80px 20px; text-align:center;}
    header h1 {font-size:3rem; margin-bottom:10px;}
    header p {font-size:1.3rem; margin-bottom:20px;}
    .btn {background:#FFC107; color:#333; padding:12px 25px; border:none; border-radius:8px; font-weight:bold; cursor:pointer; transition:0.3s;}
    .btn:hover {background:#e0a800; color:white;}

    section {padding:80px 20px; max-width:1100px; margin:0 auto;}
    h2 {color:#007BFF; margin-bottom:40px; text-align:center; font-size:2rem;}

    /* Planos */
    .plans {display:flex; flex-wrap:wrap; justify-content:center; gap:25px;}
    .plan {border-radius:15px; padding:25px; width:270px; text-align:center; box-shadow:0 8px 20px rgba(0,0,0,0.1); background:white; transition: transform 0.3s;}
    .plan:hover {transform: translateY(-5px);}
    .plan h3 {margin-bottom:15px; color:#007BFF;}
    .plan p {margin-bottom:15px;}
    .plan .price {font-size:1.6rem; font-weight:bold; margin-bottom:20px;}

    /* Features */
    .features {display:flex; flex-wrap:wrap; gap:25px; justify-content:center;}
    .feature {flex:1 1 250px; background:white; padding:25px; border-radius:15px; box-shadow:0 6px 15px rgba(0,0,0,0.1); text-align:center; transition: transform 0.3s;}
    .feature:hover {transform: translateY(-5px);}
    .feature h3 {margin-bottom:15px; color:#007BFF;}

    /* Funcionalidades do App */
    .app-features {display:flex; flex-wrap:wrap; gap:25px; justify-content:center;}
    .app-card {
      flex:1 1 250px; background:white; padding:25px; border-radius:15px; box-shadow:0 6px 20px rgba(0,0,0,0.15);
      transition: transform 0.3s; text-align:left;
    }
    .app-card:hover {transform: translateY(-5px);}
    .app-card h3 {color:#007BFF; margin-bottom:15px;}
    .badge {display:inline-block; padding:4px 8px; border-radius:5px; font-size:0.8rem; font-weight:bold; margin-bottom:10px;}
    .badge.normal {background:#28a745; color:white;} /* verde */
    .badge.premium {background:#FFD700; color:#333;} /* dourado */

    /* Formulario */
    form {display:flex; flex-direction:column; gap:15px; max-width:450px; margin:0 auto;}
    input, textarea {padding:12px; border-radius:8px; border:1px solid #ccc; width:100%;}
    input:focus, textarea:focus {outline:none; border-color:#007BFF;}

    footer {background:#007BFF; color:white; text-align:center; padding:25px;}

    @media(max-width:768px){
      .plans, .features, .app-features {flex-direction:column; align-items:center;}
    }
  </style>
</head>
<body>

<header>
  <h1>Unimove</h1>
  <p>Movimenta o Futuro da Educação em Angola</p>
  <button class="btn" onclick="document.getElementById('contacto').scrollIntoView({behavior:'smooth'})">Assina Já</button>
</header>

<section id="sobre">
  <h2>Sobre a Unimove</h2>
  <p>O UNIMOVE é um aplicativo de transporte exclusivo para estudantes universitários em Angola, começando por Talatona. 
  Oferecemos transporte seguro, organizado, pontual e sustentável, integrando tecnologia, inteligência artificial e benefícios digitais.</p>
</section>

<section id="planos">
  <h2>Planos Mensais</h2>
  <div class="plans">
    <div class="plan">
      <h3>Normal Próximo</h3>
      <p>Transporte diário básico, reserva pelo app</p>
      <div class="price">35.000 Kz</div>
      <button class="btn" onclick="window.location.href='https://wa.me/2449XXXXXXXX'">Assinar</button>
    </div>
    <div class="plan">
      <h3>Normal Distante</h3>
      <p>Transporte diário básico, reserva pelo app</p>
      <div class="price">40.000 Kz</div>
      <button class="btn" onclick="window.location.href='https://wa.me/2449XXXXXXXX'">Assinar</button>
    </div>
    <div class="plan">
      <h3>Premium Próximo</h3>
      <p>Transporte com ar-condicionado, prioridade de embarque</p>
      <div class="price">45.000 Kz</div>
      <button class="btn" onclick="window.location.href='https://wa.me/2449XXXXXXXX'">Assinar</button>
    </div>
    <div class="plan">
      <h3>Premium Distante</h3>
      <p>Transporte VIP, rota direta, internet gratuita no veículo</p>
      <div class="price">50.000 Kz</div>
      <button class="btn" onclick="window.location.href='https://wa.me/2449XXXXXXXX'">Assinar</button>
    </div>
  </div>
</section>

<section id="features">
  <h2>Funcionalidades do App</h2>
  <div class="app-features">
    <div class="app-card">
      <h3>Tela Inicial / Login</h3>
      <span class="badge normal">Normal</span> <span class="badge premium">Premium</span>
      <ul>
        <li>Login, Cadastro, Esqueci a senha</li>
        <li>Selecionar pacote (Normal ou Premium)</li>
        <li>Pacote define benefícios: Wi-Fi, ar-condicionado, prioridade</li>
      </ul>
    </div>
    <div class="app-card">
      <h3>Painel do Estudante</h3>
      <span class="badge normal">Normal</span> <span class="badge premium">Premium</span>
      <ul>
        <li>Cartão Digital: QR/NFC, saldo e histórico</li>
        <li>Mapa de Rotas: veículos próximos e tempo de chegada</li>
        <li>Benefícios / Descontos</li>
        <li>Notificações e Botão SOS</li>
      </ul>
    </div>
    <div class="app-card">
      <h3>Cartão Digital</h3>
      <span class="badge premium">Premium</span>
      <ul>
        <li>Check-in via QR/NFC</li>
        <li>Histórico de viagens</li>
        <li>Saldo / Pacote Atual</li>
        <li>Upgrade/Downgrade de Pacote</li>
      </ul>
    </div>
    <div class="app-card">
      <h3>Mapa de Rotas</h3>
      <span class="badge normal">Normal</span> <span class="badge premium">Premium</span>
      <ul>
        <li>Localizar veículo</li>
        <li>Zoom In / Zoom Out</li>
        <li>Ver rota detalhada</li>
        <li>Filtro de lotação e prioridade para Premium</li>
      </ul>
    </div>
    <div class="app-card">
      <h3>Benefícios / Pontos</h3>
      <span class="badge normal">Normal</span> <span class="badge premium">Premium</span>
      <ul>
        <li>Ver parceiros</li>
        <li>Usar desconto automaticamente</li>
        <li>Ver pontos acumulados</li>
        <li>Trocar pontos por upgrades ou brindes (Premium tem mais benefícios)</li>
      </ul>
    </div>
    <div class="app-card">
      <h3>Notificações Inteligentes</h3>
      <ul>
        <li>Marcar como lida, Ver detalhes</li>
        <li>Ativar / Desativar tipos de notificação</li>
      </ul>
    </div>
    <div class="app-card">
      <h3>Botão SOS</h3>
      <span class="badge premium">Premium</span>
      <ul>
        <li>SOS envia localização em tempo real</li>
        <li>Cancelar SOS</li>
        <li>Visualizar status do alerta</li>
      </ul>
    </div>
    <div class="app-card">
      <h3>Seleção de Pacote</h3>
      <ul>
        <li>Escolher Normal ou Premium</li>
        <li>Confirmar ou alterar pacote a qualquer momento</li>
      </ul>
    </div>
  </div>
</section>

<section id="contacto">
  <h2>Contacte-nos</h2>
  <form onsubmit="alert('Mensagem enviada!'); return false;">
    <input type="text" placeholder="Nome" required>
    <input type="email" placeholder="Email" required>
    <textarea placeholder="Mensagem" rows="5" required></textarea>
    <button type="submit" class="btn">Enviar
