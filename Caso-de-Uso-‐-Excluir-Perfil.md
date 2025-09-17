Este caso de uso ocorre quando o usuário deseja remover permanentemente um perfil do sistema.  

Para maiores informações sobre o requisito, consulte o [RF09](https://github.com/DiogenesCasale/MeAlerte/wiki/RF09).

## Autores:
Usuário.

## Pré-condição:
- O usuário deve estar logado no aplicativo.
- Deve existir ao menos um perfil cadastrado.
- O usuário deve estar na lista de perfis.

## Pós-condição:
- O perfil selecionado é removido do banco de dados.
- O sistema exibe a lista de perfis sem o perfil excluído.
- O usuário é informado sobre o resultado da operação (sucesso ou falha).
