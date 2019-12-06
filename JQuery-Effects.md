# Jquery Effects

$("#hide").click(function(){
  $("p").hide();
});

$("#show").click(function(){
  $("p").show();
}); 

$("button").click(function(){
  $("div").animate({left: '250px'});
});  