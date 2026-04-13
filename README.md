🎬 Efeitos e Animações com jQuery

Este projeto foi criado com o objetivo de estudar e praticar efeitos e animações utilizando jQuery, explorando interações simples e encadeamento de funções.

📚 Conceitos abordados
fadeOut() → desaparecimento suave de elementos
fadeIn() → reaparecimento suave
slideToggle() → efeito de abrir/fechar
Eventos de clique (click)
Funções de callback
Encadeamento de animações
🧠 Código estudado
$(function(){

    /*
    $('.box1').fadeOut(2000,function(){
        $('.box2').fadeIn(1000,function(){
            console.log("Terminamos nossa animação!");
        });
    });
    */

    $('.box1').click(function(){
        $('.box2').slideToggle();
    });

});
🔍 Explicação passo a passo
🟦 1. Estrutura principal
$(function(){ ... });
Garante que o código só execute quando o DOM estiver carregado.
Equivalente ao document.ready.
🟦 2. Animação encadeada (comentada no código)
$('.box1').fadeOut(2000,function(){
    $('.box2').fadeIn(1000,function(){
        console.log("Terminamos nossa animação!");
    });
});
O que acontece aqui:
.box1 desaparece em 2 segundos
Depois disso, .box2 aparece em 1 segundo
Ao final, uma mensagem é exibida no console

💡 Isso é chamado de callback — uma função que executa após a outra terminar.

🟦 3. Evento de clique com animação
$('.box1').click(function(){
    $('.box2').slideToggle();
});
Comportamento:
Ao clicar em .box1:
.box2 abre ou fecha suavemente
Se estiver visível → esconde
Se estiver escondido → mostra
🎯 Objetivo do projeto

Este estudo tem como foco:

Entender como funcionam animações no jQuery
Aprender a controlar eventos do usuário
Criar interações visuais simples para interfaces web
🚀 Possíveis melhorias

Você pode evoluir esse projeto adicionando:

Velocidades personalizadas (slow, fast)
Efeitos combinados (fade + slide)
Botões para controlar animações
Animações com .animate()
Integração com CSS para efeitos mais modernos
🛠️ Tecnologias utilizadas
HTML5
CSS3
JavaScript
jQuery
📌 Observação

Este projeto faz parte do meu processo de aprendizado. A ideia é entender a lógica por trás das animações, e não apenas copiar código.
