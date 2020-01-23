# Handling Ajax and PHP Variables

```
...
function transferVar1() {
    var sl_radioRegin = protRegin;
    $.ajax({
        type: "POST",
        url: "../classes/request.php",
        data:{
            sl_radioRegin: sl_radioRegin
            },
            success: function (result) {
                $('#result').html(result);
            },
            error: function (result) {
                $('#result').html(result);
            }              
    });
}

<?php
    // Form 1
    $frm_radioRegin = $_POST['sl_radioRegin'];
    if($frm_radioRegin == '') {
        throw new Exception('Recebido valor em branco!');
    } else {
        echo "Regin: " . $frm_radioRegin; 
    }
    // Form 1
?>
...
```