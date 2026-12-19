# Modelo de relatório de testes de QA e UX

Exemplo do formato em que entrego testes de sites, sistemas e chatbots. O sistema "AtendeDemo", os testes e os resultados são **fictícios**: serve só para mostrar a estrutura do relatório.

![Início do relatório](prints/capa.png)

## Proposta e documentação

- [Slide de proposta (PDF)](propostas/slide-proposta.pdf): resumo de uma página para apresentar ao cliente.
- [Documento "como funciona" (PDF)](propostas/documento-como-funciona.pdf): explicação detalhada do que o projeto faz, como funciona e o que o cliente precisa fornecer.

## O que o relatório traz

- **Resumo no topo:** veredito, bugs por gravidade e resultado das respostas da IA, numa olhada só.
- **Escopo e ambiente:** o que foi testado, em quais navegadores e aparelhos.
- **Bugs:** um bloco por problema, com passos para reproduzir, esperado e obtido lado a lado, impacto e evidência, classificado por gravidade (crítica, alta, média). Neste modelo a evidência é uma ilustração com dados inventados; no relatório real são prints ou gravações com data e hora.
- **Usabilidade:** tabela com tela, problema, princípio de UX afetado e sugestão de correção.
- **Respostas da IA:** cenários reais de conversa (erros de digitação, mudança de assunto, pergunta fora do cadastro) e o resultado de cada um (acertou, parcial ou errou).
- **Parecer final:** se está pronto para uso e a ordem recomendada de correção.

## Arquivos

- `index.html`: o relatório em HTML (abre em qualquer navegador, inclusive no celular; usa a fonte IBM Plex via Google Fonts).
- `relatorio-modelo-qa-ux.pdf`: a mesma versão em PDF (A4, 3 páginas), como é entregue ao cliente.
- `prints/`: imagens do relatório.
