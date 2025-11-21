# Portfolio

- Web Site do portfólio



<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Portfólio - Desenvolvedor</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Mariano – Desenvolvedor</h1>
    <nav>
      <a href="#sobre">Sobre</a>
      <a href="#projetos">Projetos</a>
      <a href="#contato">Contato</a>
    </nav>
  </header>

  <section id="sobre" class="section">
    <h2 class="subtitle">Sobre mim</h2>

    <div class="div_img"><img class="imagem" src="img/mariano_portfolio.jpeg" alt="Foto do Mariano"></div>


    <p class="texto">Olá! Me chamo Mariano, sou um desenvolvedor focado em HTML, CSS, JavaScript, Node.js, Express e MySQL. Gosto muito de tecnologia, além de sempre buscar soluções eficientes e obter mais conhecimento.</p>
    <p class="texto">Neste portfólio você encontrará alguns dos meus projetos, experiências e informações profissionais.</p>
    <div class="links">
      <a href="https://github.com/MarianoMatteV" target="_blank">GitHub</a>
      <a href="https://www.linkedin.com/in/mariano-matte-viegas-163221293/" target="_blank">LinkedIn</a>
    </div>
  </section>

  <hr>

  <section id="projetos" class="section">
    <h2 class="subtitle">Projetos</h2>
    <div id="repos"></div>
  </section>

  
  <footer>
    <section id="contato" class="section">
        <h2 class="contato">Contato</h2>
        <p>E-mail: mariano.matteviegas@gmail.com</p>
    </section>
  </footer>

  <script>
    async function loadRepos() {
    const res = await fetch('https://api.github.com/users/MarianoMatteV/repos');
    const data = await res.json();
    
    
    const container = document.getElementById('repos');
    if (!container) return;
    container.innerHTML = '';
    
    
    const descriptions = {
    'Basketeenprev_PP': 'O objetivo deste trabalho é conscientizar jovens que praticam basquete acerca das lesões através de um site informativo. As principais tecnologias utilizadas: HTML, CSS, JS, MySQL e Node.js.',
    'Portaria': 'O objetivo do trabalho era desenvolver um código para um sistema de portaria, tornando possível cadastrar os moradores e veículos, assim como alterar e deletar suas informações. As principais tecnologias utilizadas: HTML, CSS, JS, MySQL e Node.js.',
    'Socket_Io': 'O objetivo deste trabalho era desenvolver um chat funcional, na qual as principais tecnologias utilizadas foram HTML, CSS, JS, MySQL, Node.js e Socket.io.'
    };
    
    
    data.filter(repo => Object.keys(descriptions).includes(repo.name)).forEach(repo => {
    const div = document.createElement('div');
    div.className = 'repo-card';
    div.innerHTML = `
    <h3>${repo.name}</h3>
    <p>${descriptions[repo.name]}</p>
    <a href="${repo.html_url}" target="_blank">Ver no GitHub</a>
    `;
    container.appendChild(div);
    });
    }
    
    
    loadRepos();
    </script>
</body>
</html>
