Olá!

Bem vindos a página de solução de erros da Automação de Emails do Abraço Cultural! Aqui você pode ver os principais erros e como solucioná-los.

> ### 1. O script começou a rodar e exibiu uma mensagem de erro

- Verifique se não há células vazias no meio da página **Email Config**. Se você começar a preencher uma linha, tem que preencher todas as colunas daquela linha ou o script dá erro. Se tiver alguma linha que você ainda não tem algo pronto, coloque um marcador e troque depois.
- Verifique se todos os nomes das páginas na página **Email Config** estão realmente idênticos os nomes das páginas em cada aba.
- Verifique se em cada uma das páginas, o nome das colunas esteja na primeira linha

> ### 2. O script rodou inteiro mas não mandou nenhum email

- Verifique se os nomes das colunas na página **Email Config** estão idênticos aos títulos das colunas nas páginas

> ### 3. O script rodou e preencheu a célula do email enviado com **E-mail inválido: Vazio**

- Verifique se o nome da coluna que indica onde estão os destinatários na página **Email Config** está idêntico ao nome da coluna na planilha
- Se a página estiver usando um *IMPORT* de outra planilha, pode ser que a função não tenha carregado completamente. Para solucionar, apague o *=* antes do *IMPORT* e depois coloque o *=* de novo. Isso vai fazer com que a importação de dados seja feita de novo e o script reconheça todos os dados da planilha

> ### 4. O email foi enviado mas os campos variáveis não foram preenchidos

- Verifique se o nome da coluna está escrito idêntico ao campo no rascunho 
- Verifique se a variável está dentro de duplos colchetes corretamente: {{NOME DA COLUNA}}  

Algumas vezes isso pode ser um bug do GMAIL se o rascunho foi escrito antes da planilha. Para corrigir:  

- Apague o campo variável não sendo capturado e reescreva (melhor reescrever mesmo e não copiar e colar)  
- Abra um novo rascunho e copie todo o texto e assunto e delete o rascunho anterior  

