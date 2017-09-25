<html lang="en">
<head>
  <title>Bootstrap Example</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
</head>
<body>
  
<div class="container">
  <center><table border="1px">
  <tr>
  <td><center><h1>Cadastrar Visitante</h1> <hr>    
  &nbsp&nbsp&nbsp&nbspNome:<input type="text" name="NOME"size="39px"; > &nbsp&nbsp&nbsp&nbsp CPF:<input type="text" name="CPF"size="20px"; >&nbsp&nbsp&nbsp&nbsp<p></p>
  &nbsp&nbsp&nbsp Data de Nascimento: <input type="text" name="DataNasc"size="20px"; >&nbsp&nbsp&nbsp&nbspTelefone:<input type="text" name="Telefone" size="20px"; >&nbsp&nbsp&nbsp&nbsp<p><p>
   Endereço:<input type="text" name="NOME" size="70px"; ><p><p><br>
   
</center><div align="right">
<button onclick="myFunction()">Salvar</button>
<script>
function myFunction() {
    var txt;
    if (confirm("Tem certeza disso?") == true) {
        txt = "You pressed OK!";
    } else {
        txt = "You pressed Cancel!";
    }
    document.getElementById("demo").innerHTML = txt;
}
</script><input type="button" name="botao-ok" value="Cancelar" onclick="location. href= '' ">

<p><p></td></tr></table></center>
</div>

</body>
</html>