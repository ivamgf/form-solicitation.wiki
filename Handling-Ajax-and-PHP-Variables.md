# Handling Ajax and PHP Variables

Estou tentando passar valores através de duas variáveis no AJAX para um arquivo PHP, porem não esta dando certo. se eu colocar data: { idUsuario: "5", idEscolha: "1", } da certo. O que esta errado?

```
...
$(document).ready(function(){

    $("#botao").click(function(){

        var url = "InserirEscolha.php";`

$.ajax({
    var idUsuario = "5";
    var idEscolha = "1";
  type: 'post',
  url: 'UpdateVisto.php',
  data: { idUsuario: idUsuario, idEscolha: idEscolha, }
});

        $.post(url, function(result) {

        });

    });
});

<?php
$idUsuario = $_POST['idUsuario'];
$idEscolha = $_POST['idEscolha'];

include "config_sistema.php";

$query = mysql_query("INSERT INTO usuario_escolha
            (id_usuario, id_escolha)
            VALUES('{idUsuario}','{$idEscolha}')");

if ($query){
    header("Location: perfil.php?ID=$idUsuario");
}
?>
...
```
