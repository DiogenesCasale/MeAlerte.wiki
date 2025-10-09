Este caso de uso ocorre quando o usuário marca que tomou um medicamento agendado.

Para maiores informações sobre o requisito, consulte o [RF18](https://github.com/DiogenesCasale/MeAlerte/wiki/RF18).

## Autores:
Usuário.

## Pré-condição:
- O usuário deve estar logado.
- Deve existir um agendamento ativo.

## Pós-condição:
- O sistema registra a dose como “tomada” e atualiza o status do agendamento.
- O estoque do medicamento é atualizado, se configurado.