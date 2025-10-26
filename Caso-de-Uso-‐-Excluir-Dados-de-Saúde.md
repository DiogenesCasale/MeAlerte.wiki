Este caso de uso ocorre quando o usuário deseja remover permanentemente um registro de saúde.

Para maiores informações sobre o requisito, consulte o [RF17](https://github.com/DiogenesCasale/MeAlerte/wiki/RF17).

## Autores:
Usuário.

## Pré-condição:
- O usuário deve estar logado no aplicativo.
- Deve acessar a tela "Perfil" (localizada na barra de navegação inferior) e selecionar a opção **Dados de Saúde** e selecionar um tipo de dado na tela.
- Deve existir pelo menos um registro de saúde.
- O usuário deve selecionar o registro que deseja excluir.

## Pós-condição:
- Se a exclusão for confirmada, o registro é removido permanentemente do banco de dados.
- A lista de dados de saúde é atualizada na tela.
- Caso o usuário cancele a exclusão, nenhum dado é alterado.
- Um toast ou alerta confirma a exclusão ou cancelamento.