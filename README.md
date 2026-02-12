# Escrit-rio-de-Arquitetura-HESA
quero criar um site para captação de cliente e solicitação de serviço
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HESA - Arquiteto Hesrai Almeida Ferreira</title>
    <style>
        :root { --dark: #0a0a0a; --gold: #c5a059; --white: #ffffff; }
        body { margin: 0; font-family: 'Inter', sans-serif; background: var(--dark); color: var(--white); }
        
        /* Cabeçalho */
        nav { display: flex; justify-content: space-between; padding: 25px 5%; background: rgba(0,0,0,0.9); border-bottom: 1px solid #222; position: sticky; top: 0; z-index: 100; }
        .logo { font-weight: 800; letter-spacing: 4px; font-size: 1.4rem; }

        /* Banner Principal */
        .hero { height: 90vh; display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; background: linear-gradient(rgba(0,0,0,0.6), #0a0a0a), url('https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format&fit=crop&q=80&w=1920'); background-size: cover; }
        .hero h1 { font-size: 3.5rem; margin-bottom: 10px; text-transform: uppercase; }
        .hero p { font-size: 1.2rem; color: #aaa; letter-spacing: 2px; }

        /* Seções */
        .grid-info { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px; padding: 80px 10%; }
        .box { border: 1px solid #1a1a1a; padding: 40px; transition: 0.3s; background: #0f0f0f; }
        .box:hover { border-color: var(--gold); }
        .box h2 { color: var(--gold); margin-top: 0; }

        /* Botão WhatsApp */
        .btn-zap { position: fixed; bottom: 30px; right: 30px; background: #25d366; color: white; padding: 18px 25px; border-radius: 50px; text-decoration: none; font-weight: bold; box-shadow: 0 10px 30px rgba(37, 211, 102, 0.3); transition: 0.3s; z-index: 1000; }
        .btn-zap:hover { transform: scale(1.1); }
    </style>
</head>
<body>

<nav>
    <div class="logo">HESA</div>
    <div style="font-size: 0.8rem; letter-spacing: 1px;">MARATAÍZES • ESPÍRITO SANTO</div>
</nav>

<section class="hero">
    <h1>HESRAI ALMEIDA</h1>
    <p>ARQUITETURA & ENGENHARIA DE ALTO PADRÃO</p>
</section>

<section class="grid-info">
    <div class="box">
        <h2>Consultoria Virtual</h2>
        <p>Atendimento online para todo o Brasil. Estudo de viabilidade e projetos remotos com precisão técnica.</p>
        <a href="https://wa.me/5528999935957?text=Olá+Hesrai,+gostaria+de+uma+consultoria+virtual." style="color:white; font-size:0.8rem;">SOLICITAR AGORA →</a>
    </div>
    <div class="box">
        <h2>Presencial</h2>
        <p>Rua Valter Rody, 23, Barra de Marataízes - ES. Atendimento exclusivo para gestão de obra e projetos estruturais.</p>
        <a href="https://www.google.com/maps/search/?api=1&query=Rua+Valter+Rody+23+Marataízes" target="_blank" style="color:white; font-size:0.8rem;">VER NO MAPA →</a>
    </div>
    <div class="box">
        <h2>Pilar HESA</h2>
        <p>Especialistas em estruturas pré-moldadas e aprovação rigorosa junto ao CBMES (Corpo de Bombeiros).</p>
    </div>
</section>

<a href="https://wa.me/5528999935957" class="btn-zap">Falar com Hesrai no WhatsApp</a>

</body>
</html>
