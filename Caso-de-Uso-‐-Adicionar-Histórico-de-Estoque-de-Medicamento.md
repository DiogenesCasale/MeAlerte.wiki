Este caso de uso ocorre quando o sistema ou usuário registra uma alteração no estoque de um medicamento.

Para maiores informações sobre o requisito, consulte o [RF20](https://github.com/DiogenesCasale/MeAlerte/wiki/RF20).

## Autores:
Usuário, Sistema.

## Pré-condição:
- O usuário deve estar logado no aplicativo.
- Deve acessar a tela **Estoque de Medicamentos**.
- O medicamento deve estar cadastrado no sistema.

## Pós-condição:
- Se confirmado, o registro de alteração é salvo no histórico de estoque.
- O estoque atual do medicamento é atualizado.
- Caso a operação seja cancelada, nenhum dado é alterado.
- Um toast ou alerta confirma o sucesso da ação.