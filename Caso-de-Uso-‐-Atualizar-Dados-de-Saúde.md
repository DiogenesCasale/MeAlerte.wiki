
Este caso de uso ocorre quando o usuário deseja modificar informações de saúde já registradas.

Para maiores informações sobre o requisito, consulte o [RF15](https://github.com/DiogenesCasale/MeAlerte/wiki/RF15).

## Autores:
Usuário.

## Pré-condição:
- O usuário deve estar logado no aplicativo.
- Deve acessar a tela "Perfil" (localizada na barra de navegação inferior), selecionar a opção **Dados de Saúde** e selecionar um tipo de dado na tela.
- Deve existir pelo menos um registro de saúde cadastrado.
- O usuário deve selecionar o registro que deseja atualizar.

## Pós-condição:
- Se a atualização for confirmada, os dados são salvos no banco de dados.
- Estatísticas de saúde são recalculadas automaticamente.
- Caso o usuário cancele a atualização, os dados originais permanecem intactos.
- Um toast ou alerta confirma o sucesso ou falha da operação.