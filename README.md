<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>🎮 Level Up Gamer – Do Player ao Pro</title>
  <style>
    body { font-family: Arial, sans-serif; background: #0d1117; color: #f0f6fc; margin:0; }
    header { background: linear-gradient(90deg, #e74c3c, #9b59b6); padding:40px 20px; text-align:center; }
    header h1 { margin:0; font-size:2.8rem; }
    header img { width:80px; margin-bottom:10px; }
    .container { max-width:1000px; margin:40px auto; padding:20px; }
    .section { background:#1c1f26; padding:30px; border-radius:12px; margin-bottom:30px; box-shadow:0 0 20px rgba(0,0,0,0.5); text-align:center; }
    h2 { color:#e74c3c; margin-bottom:20px; }
    p { font-size:1.1rem; line-height:1.6; }
    table { width:100%; border-collapse: collapse; margin-top:20px; }
    table th, table td { border:1px solid #444; padding:12px; text-align:center; }
    table th { background:#e74c3c; color:#fff; }
    table tr:nth-child(even){ background:#161b22; }
    .cta button { background:#e74c3c; border:none; padding:15px 25px; color:#fff; font-size:1rem; border-radius:8px; cursor:pointer; transition:0.3s; margin-top:10px; }
    .cta button:hover { background:#c0392b; }
    a.whatsapp-link { color:#25D366; font-weight:bold; text-decoration:none; font-size:1.2rem; }
  </style>
</head>
<body>
  <header>
    <img src="https://img.icons8.com/color/96/000000/controller.png" alt="Controle Gamer">
    <h1>🎮 Level Up Gamer – Do Player ao Pro</h1>
  </header>

  <div class="container">

    <!-- Sobre o Curso -->
    <div class="section" id="courseSection">
      <h2>Sobre o Curso</h2>
      <p>O <strong>Level Up Gamer</strong> é o curso ideal para jogadores que querem evoluir suas habilidades e alcançar o próximo nível. Aprenda técnicas usadas por pro players, estratégias avançadas, treine reflexos e raciocínio rápido e desenvolva a mentalidade gamer vencedora.</p>
      <img src="https://cdn.pixabay.com/photo/2017/01/31/13/14/computer-2026084_1280.png" alt="Imagem gamer" style="width:100%; border-radius:12px; margin-top:15px;">
    </div>

    <!-- Cronograma -->
    <div class="section" id="scheduleSection">
      <h2>📅 Cronograma de Lançamentos</h2>
      <table>
        <tr><th>Módulo</th><th>Conteúdo</th><th>Data</th></tr>
        <tr><td>1</td><td>Fundamentos do Jogo Competitivo</td><td>10/10/2025</td></tr>
        <tr><td>2</td><td>Estratégias Avançadas e Táticas</td><td>17/10/2025</td></tr>
        <tr><td>3</td><td>Treinamento de Reflexos e Raciocínio Rápido</td><td>24/10/2025</td></tr>
        <tr><td>4</td><td>Comunicação e Jogo em Equipe</td><td>31/10/2025</td></tr>
        <tr><td>5</td><td>Mindset Gamer e Preparação Mental</td><td>07/11/2025</td></tr>
        <tr><td>-</td><td>Encerramento com Torneio Online Exclusivo</td><td>14/11/2025</td></tr>
      </table>
    </div>

    <!-- Confirmação de Assinatura -->
    <div class="section" id="confirmSection">
      <h2>📩 Confirmação de Assinatura</h2>
      <p>Obrigado por se inscrever! Clique no botão abaixo para confirmar sua assinatura e acessar o método de pagamento.</p>
      <div class="cta">
        <button onclick="showPayment()">Confirmar Assinatura</button>
      </div>
    </div>

    <!-- Pagamento via WhatsApp -->
    <div class="section" id="paymentSection" style="display:none;">
      <h2>Pagamento via WhatsApp</h2>
      <p>Para finalizar sua assinatura do curso <strong>Level Up Gamer</strong>, acesse o link abaixo e envie qualquer mensagem:</p>
      <a href="https://WA.me/555391012624" target="_blank" class="whatsapp-link">Clique aqui para enviar mensagem no WhatsApp</a>
    </div>

  </div>

  <script>
    function showPayment() {
      document.getElementById('courseSection').style.display='none';
      document.getElementById('scheduleSection').style.display='none';
      document.getElementById('confirmSection').style.display='none';
      document.getElementById('paymentSection').style.display='block';
  
