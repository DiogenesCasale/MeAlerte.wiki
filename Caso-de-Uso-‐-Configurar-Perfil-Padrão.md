Este caso de uso ocorre quando o usuário define qual perfil será carregado automaticamente ao iniciar o aplicativo.

Para maiores informações sobre o requisito, consulte o [RF22](https://github.com/DiogenesCasale/MeAlerte/wiki/RF22).

## Autores:
Usuário.

## Pré-condição:
- O usuário deve estar logado no aplicativo.
- Deve acessar a tela **Perfis**.
- O usuário deve ter ao menos um perfil cadastrado.

## Pós-condição:
- O perfil selecionado é salvo como padrão e carregado automaticamente nas próximas inicializações.
- Caso a ação seja cancelada, nenhum dado é alterado.
- Um toast ou alerta confirma o sucesso ou cancelamento.