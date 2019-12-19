# JQuery Mask

## CDN
```
<!-- Import JQuery Mask -->
  <script type="text/javascript"src="https://cdnjs.cloudflare.com/ajax/libs/jquery.mask/1.14.16/jquery.mask.min.js"></script>
```
## Code JQuery
```
jQuery(function(){
    jQuery("#nascimento").mask("99/99/9999");
    jQuery("#cep").mask("99999-999");
    jQuery("#cpf").mask("999.999.999-99");
    jQuery("#cnpj").mask("99.999.999/9999-99");
    jQuery("#telefone").mask("(99) 9999-9999");
    jQuery("#fax").mask("(99) 9999-9999");
    jQuery("#inscricao-estadual").mask("999.999.999.999");
});

```
## Decimal Code
```
function decimalMask() {
    $(document).ready(function(){
        $("#qtdLoc2").mask("9.999.999,99", { reverse : true});
    });
}

decimalMask();
```