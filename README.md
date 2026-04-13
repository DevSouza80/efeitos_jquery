🎬 Efeitos e Animações com jQuery

Projeto simples desenvolvido para estudar efeitos e animações utilizando jQuery, focando em interações básicas e compreensão da lógica por trás das animações.

📚 Conceitos abordados
fadeOut() → desaparecimento suave
fadeIn() → aparecimento suave
slideToggle() → abrir/fechar elemento
Evento de clique (click)
Callback (função após animação)
Encadeamento de animações

💻 Código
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

🔍 Explicação
📌 1. $(function(){})

Executa o código apenas quando o HTML estiver completamente carregado.

📌 2. fadeOut + fadeIn (com callback)
.box1 desaparece em 2 segundos
Depois .box2 aparece em 1 segundo
Ao final, exibe mensagem no console

👉 Isso é um callback, ou seja, uma função executada após outra terminar.

📌 3. Evento de clique
Ao clicar na .box1, a .box2 abre ou fecha com efeito suave
Se estiver visível → esconde
Se estiver escondido → mostra
🎯 Objetivo

Aprender na prática:

Como funcionam animações no jQuery
Como reagir a eventos do usuário
Como criar interações simples para interfaces web
🚀 Melhorias futuras
Adicionar mais efeitos com .animate()
Controlar velocidade das animações
Criar botões para diferentes interações
Combinar jQuery com CSS animations
🛠️ Tecnologias
HTML5
CSS3
JavaScript
jQuery
📌 Observação

Este projeto faz parte do meu aprendizado. O foco é entender a lógica das animações e melhorar minhas habilidades em JavaScript e jQuery.
