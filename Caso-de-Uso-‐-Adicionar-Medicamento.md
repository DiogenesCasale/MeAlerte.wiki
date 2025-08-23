Este caso de uso ocorre quando o usuário deseja cadastrar um novo medicamento.  

Para maiores informações sobre o requisito, consulte o [RF02](https://github.com/DiogenesCasale/MeAlerte/wiki/RF02).

## Autores: 
Usuário  

## Pré-condição:  
- O usuário deve estar logado no aplicativo.
- O usuário deve estar na tela inicial do aplicativo.
- O usuário deve ter clicado no botão "Adicionar Medicamento" (com o ícone "+").
- A tela de cadastro do medicamento deve ser exibida com um ícone de seta para voltar e um botão de salvar.

## Pós-condição: 
- Após o usuário clicar no botão de salvar, o sistema verifica se está faltando algum preenchimento de campo obrigatório, e se as entradas de dados estão em formatos corretos.

**CENÁRIO DE FALHA:**
- Uma mensagem tratada de erro é exibida informando ao usuário o que está faltando/incorreto. O sistema permanece na tela de cadastro mostrando o campo que está com erro.

**CENÁRIO DE SUCESSO:**
- As informações inseridas pelo usuário do novo medicamento são salvas no banco de dados.
- O sistema exibe uma mensagem de sucesso confirmando que o medicamento foi adicionado.
- Se a data para tomar o medicamento for o dia atual, ele é exibido na listagem de medicamentos da tela inicial.
- A tela de cadastro é fechada e o usuário é redirecionado para a tela inicial.
