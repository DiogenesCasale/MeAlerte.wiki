Este caso de uso ocorre quando o usuário define a data e hora de um agendamento de medicamento.

Para maiores informações sobre o requisito, consulte o [RF27](https://github.com/DiogenesCasale/MeAlerte/wiki/RF27).

## Autores:
Usuário.

## Pré-condição:
- O usuário deve estar logado no aplicativo.
- Deve estar criando ou editando um agendamento.
- Deve acessar a tela **Agendamento de Medicamento**.

## Pós-condição:
- A data e hora selecionadas são salvas no registro do agendamento.
- Caso o usuário cancele, nenhum dado é alterado.
- Um toast ou alerta confirma a ação.
