 Botão de Upload com Progresso Animado (Animated Upload Progress Button)

Este projeto demonstra a criação de um botão de interface que se transforma em uma barra de progresso animada durante a simulação de um envio de arquivo (upload). A animação do progresso reutiliza o conceito de scaleX e background-position de um efeito de hover de um vídeo popular, aplicando-o de forma funcional.

✨ Destaques do Projeto

Reaproveitamento de Conceito: O efeito visual de preenchimento (visto em muitos tutoriais de hover) é adaptado para indicar o progresso de 0% a 100%.

Animação de Listras (Stripes): Durante o envio, a barra de progresso exibe listras em movimento, dando um feedback visual de "processamento ativo".

Fundo Imersivo: Um gradiente de malha (Mesh Gradient) animado é usado no fundo da página, criando um ambiente moderno e vibrante.

Transição de Estados: O botão possui três estados bem definidos:

Idle (Espera): Upload File

Uploading (Enviando): Mostra a porcentagem em tempo real e a barra se move.

Completed (Concluído): Fica com uma cor sólida de sucesso (verde) e mostra o ícone de check.

🛠️ Tecnologias Utilizadas

O projeto é inteiramente baseado em tecnologias web padrão e é contido em um único arquivo HTML:

HTML5: Estrutura base da aplicação.

CSS3:

Uso de CSS Variables (--progress-width) para controle dinâmico via JavaScript.

Animações CSS (@keyframes) para o fundo da página e as listras do progresso.

Uso de repeating-linear-gradient para o efeito de listras.

Glassmorphism (filtro backdrop-filter: blur()) no cartão principal.

JavaScript: Simula o processo de upload e atualiza a variável CSS do progresso.

Lucide Icons: Para os ícones vetoriais (shopping-cart, cloud-upload, check).

⚙️ Como Usar/Testar

Clone o repositório (se estiver no GitHub) ou salve o arquivo upload_progress_button.html localmente.

Abra o arquivo upload_progress_button.html diretamente no seu navegador.

Clique no botão "Upload File" para iniciar a simulação de progresso.

🤝 Contribuições

Sinta-se à vontade para sugerir melhorias, como:

Adicionar um estado de Erro (vermelho).

Refatorar o código JavaScript para ser um Componente Reutilizável.

Implementar a funcionalidade real de seleção de arquivo (<input type="file">).# upload
