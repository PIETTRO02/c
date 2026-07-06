<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Gerador de Senhas</title>

<style>
body{
    font-family: Arial, Helvetica, sans-serif;
    background:#f0f4f8;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    margin:0;
}

.container{
    background:#fff;
    padding:30px;
    border-radius:12px;
    box-shadow:0 5px 15px rgba(0,0,0,.2);
    width:400px;
    text-align:center;
}

h1{
    color:#1565c0;
}

#senha{
    margin:20px 0;
    padding:12px;
    border:2px solid #1565c0;
    border-radius:8px;
    font-size:20px;
    font-weight:bold;
    word-break:break-all;
}

button{
    padding:12px 20px;
    margin:8px;
    border:none;
    border-radius:8px;
    background:#1565c0;
    color:white;
    cursor:pointer;
    font-size:16px;
}

button:hover{
    background:#0d47a1;
}
</style>

</head>
<body>

<div class="container">

<h1>Gerador de Senhas</h1>

<p>Clique no botão para gerar uma senha segura.</p>

<div id="senha">Clique em "Gerar Senha"</div>

<button onclick="gerarSenha()">Gerar Senha</button>
<button onclick="copiarSenha()">Copiar Senha</button>

</div>

<script>

function gerarSenha(){

const caracteres =
"ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%&*";

let senha="";

for(let i=0;i<16;i++){
senha += caracteres.charAt(Math.floor(Math.random()*caracteres.length));
}

document.getElementById("senha").innerText = senha;

}

function copiarSenha(){

const texto=document.getElementById("senha").innerText;

navigator.clipboard.writeText(texto);

alert("Senha copiada!");

}

</script>

</body>
</html>
