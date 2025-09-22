Este caso de uso ocorre quando o usuário deseja remover permanentemente um medicamento do sistema.  

Para maiores informações sobre o requisito, consulte o [RF05](https://github.com/DiogenesCasale/MeAlerte/wiki/RF05).

## Autores:
Usuário.

## Pré-condição:  
- O usuário deve estar logado no aplicativo.
- O usuário deve estar na tela Medicamentos (localizada na barra de navegação inferior) do aplicativo.
- O medicamento que será excluído deve existir no banco de dados.

## Pós-condição:  
- Se a exclusão for confirmada, o medicamento é removido permanentemente do banco de dados.
- A lista de medicamentos na tela de Medicamentos é atualizada para refletir a exclusão.
- Se a exclusão for cancelada, nenhum dado é alterado.
