Este caso de uso ocorre quando o usuário deseja visualizar relatórios resumidos sobre o uso do aplicativo, incluindo histórico de medicamentos, doses tomadas, notificações e dados de saúde associados ao perfil ativo.

Para maiores informações sobre o requisito, consulte o [RF24](https://github.com/DiogenesCasale/MeAlerte/wiki/RF24).

## Autores:
Usuário.

## Pré-condição:
- O usuário deve estar logado.
- O usuário deve ter um perfil selecionado.
- Deve existir algum dado registrado (doses, agendamentos, dados de saúde, notificações ou histórico).

## Pós-condição:
- O sistema exibe o relatório selecionado (medicamentos, doses, dados de saúde, notificações etc.).
- O relatório é apresentado na interface conforme filtros escolhidos.
- Caso não existam dados suficientes, o sistema exibe mensagem "Nenhuma dose encontrada no período selecionado".
