$(function() {
    $source=$(".colin-input-source");
    $output=$("#colin-sans,#colin-sans-condensed, #colin-serif");
    $source.keyup(function() {
       $output.text($source.val());
    });
});