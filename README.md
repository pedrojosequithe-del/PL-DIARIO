<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>PL DIÁRIO</title>

  <style>
    body {
      font-family: Arial;
      background: #111;
      color: white;
      text-align: center;
    }

    h1 {
      margin-top: 20px;
    }

    .regras {
      margin-top: 10px;
      font-size: 18px;
      color: #ccc;
    }

    .barra {
      width: 80%;
      background: #333;
      margin: 20px auto;
      border-radius: 20px;
      overflow: hidden;
    }

    .progresso {
      height: 25px;
      width: 0%;
      background: limegreen;
      line-height: 25px;
    }

    .btn {
      margin-top: 20px;
      padding: 12px 25px;
      background: limegreen;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      font-size: 16px;
    }

    form {
      display: none;
      margin-top: 20px;
    }

    input {
      padding: 10px;
      margin: 5px;
      border-radius: 10px;
      border: none;
    }

    ul {
      list-style: none;
      padding: 0;
    }
  </style>
</head>

<body>

  <h1>PL DIÁRIO</h1>

  <div class="regras">
    💰 Inscrição: R$5 <br>
    🔫 Kill: R$3 <br>
    🏆 Vitória: R$10
  </div>

  <div class="barra">
    <div class="progresso" id="barra">0/10</div>
  </div>

  <button class="btn" onclick="mostrarForm()">Fazer inscrição</button>

  <form id="form">
    <input type="text" id="nome" placeholder="Seu nome" required><br>
    <input type="text" id="telefone" placeholder="Telefone" required><br>
    <input type="text" id="nick" placeholder="Nick Brawl Stars" required><br>
    <button class="btn" type="submit">Enviar</button>
  </form>

  <h3>Jogadores inscritos:</h3>
  <ul id="lista"></ul>

  <script>
    let inscritos = 0;
    let max = 10;

    function mostrarForm() {
      document.getElementById("form").style.display = "block";
    }

    const form = document.getElementById("form");
    const barra = document.getElementById("barra");
    const lista = document.getElementById("lista");

    form.addEventListener("submit", function(e) {
      e.preventDefault();

      if (inscritos >= max) {
        alert("Limite atingido!");
        return;
      }

      let nick = document.getElementById("nick").value;

      inscritos++;

      let porcentagem = (inscritos / max) * 100;
      barra.style.width = porcentagem + "%";
      barra.innerText = inscritos + "/10";

      let li = document.createElement("li");
      li.innerText = nick;
      lista.appendChild(li);

      form.reset();
    });
  </script>

</body>
</html>
