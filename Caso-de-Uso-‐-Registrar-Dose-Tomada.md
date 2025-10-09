Este caso de uso ocorre quando o usuário marca que tomou um medicamento agendado.

Para maiores informações sobre o requisito, consulte o [RF18](https://github.com/DiogenesCasale/MeAlerte/wiki/RF18).

## Autores:
Usuário.

## Pré-condição:
- O usuário deve estar logado no aplicativo.
- Deve acessar a tela **Agendamentos** ou **Detalhes do Medicamento**.
- Deve existir um agendamento ativo para o medicamento.

## Pós-condição:
- Se confirmado, o sistema registra a dose como “tomada” e atualiza o status do agendamento.
- O estoque do medicamento é atualizado, se configurado.
- Caso a operação seja cancelada, nenhum dado é alterado.
- Um toast ou alerta confirma a ação.