Este caso de uso ocorre quando o usuário deseja registrar informações de saúde, como pressão, glicemia ou peso.

Para maiores informações sobre o requisito, consulte o [RF14](https://github.com/DiogenesCasale/MeAlerte/wiki/RF14).

## Autores:
Usuário.

## Pré-condição:
- O usuário deve estar logado no aplicativo.
- Deve acessar a tela "Perfil" (localizada na barra de navegação inferior) e selecionar a opção **Dados de Saúde**.
- Deve haver pelo menos um perfil ativo.
- Os campos obrigatórios devem estar visíveis para preenchimento.

## Pós-condição:
- Se o cadastro for confirmado, os dados são salvos no banco de dados local.
- O sistema atualiza automaticamente as estatísticas relacionadas à saúde.
- Caso o cadastro seja cancelado, nenhum dado é alterado.
- Um toast ou alerta confirma o sucesso ou falha da operação.