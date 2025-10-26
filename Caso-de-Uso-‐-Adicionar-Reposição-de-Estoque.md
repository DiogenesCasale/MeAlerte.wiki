Este caso de uso ocorre quando o usuário deseja registrar uma nova reposição de medicamento no estoque.

Para maiores informações sobre o requisito, consulte o [RF19](https://github.com/DiogenesCasale/MeAlerte/wiki/RF19).

## Autores:
Usuário.

## Pré-condição:
- O usuário deve estar logado no aplicativo.
- Deve existir ao menos um medicamento cadastrado.
- O usuário deve estar na tela **Inicial**(Home) ou Medicamentos.

## Pós-condição:
- A nova reposição é registrada no banco de dados, atualizando o estoque do medicamento.
- O sistema exibe a nova quantidade atualizada do medicamento.
- O usuário é informado sobre o resultado da operação (sucesso ou falha).