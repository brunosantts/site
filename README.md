<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Loja Simples</title>

<style>
body {
  font-family: Arial;
  margin: 0;
  background: #f0f0f0;
}

header {
  background: #333;
  color: white;
  padding: 15px;
  text-align: center;
}

.container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  padding: 20px;
  gap: 20px;
}

.produto {
  background: white;
  width: 200px;
  padding: 15px;
  border-radius: 10px;
  text-align: center;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

.produto img {
  width: 100%;
  border-radius: 10px;
}

button {
  background: green;
  color: white;
  border: none;
  padding: 10px;
  margin-top: 10px;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background: darkgreen;
}

#carrinho {
  position: fixed;
  top: 10px;
  right: 10px;
  background: white;
  padding: 15px;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0,0,0,0.3);
}
</style>

</head>
<body>

<header>
  <h1>Minha Loja</h1>
</header>

<div id="carrinho">
  🛒 Itens: <span id="total">0</span>
</div>

<div class="container">

  <div class="produto">
    <img src="https://via.placeholder.com/200">
    <h3>Camiseta</h3>
    <p>R$ 50</p>
    <button onclick="comprar()">Comprar</button>
  </div>

  <div class="produto">
    <img src="https://via.placeholder.com/200">
    <h3>Tênis</h3>
    <p>R$ 120</p>
    <button onclick="comprar()">Comprar</button>
  </div>

  <div class="produto">
    <img src="https://via.placeholder.com/200">
    <h3>Boné</h3>
    <p>R$ 30</p>
    <button onclick="comprar()">Comprar</button>
  </div>

</div>

<script>
let total = 0;

function comprar() {
  total++;
  document.getElementById("total").innerText = total;
}
</script>

</body>
</html>
