Este caso de uso ocorre quando o usuário deseja visualizar o histórico de doses tomadas.

Para maiores informações sobre o requisito, consulte o [RF19](https://github.com/DiogenesCasale/MeAlerte/wiki/RF19).

## Autores:
Usuário.

## Pré-condição:
- O usuário deve estar logado no aplicativo.
- Deve acessar a tela **Histórico de Doses**.
- Deve existir ao menos uma dose registrada como tomada.

## Pós-condição:
- O sistema exibe a lista de doses tomadas, filtradas por data e medicamento.
- Um toast ou alerta indica se a operação foi concluída com sucesso.