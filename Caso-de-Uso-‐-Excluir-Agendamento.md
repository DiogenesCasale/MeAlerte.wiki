Este caso de uso ocorre quando o usuário deseja remover permanentemente um agendamento do sistema.  

Para maiores informações sobre o requisito, consulte o [RF13](https://github.com/DiogenesCasale/MeAlerte/wiki/RF13).

## Autores:
Usuário.

## Pré-condição:
- O usuário deve estar logado no aplicativo.
- Deve existir ao menos um agendamento cadastrado.
- O usuário deve estar na tela inicial (Home).

## Pós-condição:
- O agendamento selecionado é removido do banco de dados.
- O sistema exibe a lista de agendamentos sem o item que foi excluído.
- O usuário é informado sobre o resultado da operação (sucesso ou falha).
