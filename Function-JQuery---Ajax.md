# Function JQuery + Ajax

```
$.ajax({
      url: 'script.php', //caminho do arquivo a ser executado
      dataType: 'html', //tipo do retorno
      type: 'post', //metodo de envio
      data: nome:nome, //valores enviados ao script
      beforeSend: function(){
          //função chamada antes de realizar o ajax
          $("#dados").html("Verificando...");
      },
      complete: function(){
          //função executada depois de terminar o ajax
      },
      success: function(data, textStatus){
              //retorno dos dados
              $("#dados").html(data, textStatus);
          },
      error: function(xhr,er){
              //tratamento de erro
      }
  });
```

in PHP,
```
echo(call_user_func(array($classname, $method)));
```
