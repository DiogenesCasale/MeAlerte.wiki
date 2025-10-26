Este caso de uso ocorre quando o usuário deseja visualizar os registros de saúde cadastrados.

Para maiores informações sobre o requisito, consulte o [RF16](https://github.com/DiogenesCasale/MeAlerte/wiki/RF16).

## Autores:
Usuário.

## Pré-condição:
- O usuário deve estar logado no aplicativo.
- Deve acessar a tela "Perfil" (localizada na barra de navegação inferior) e selecionar a opção **Dados de Saúde**.
- Deve existir pelo menos um registro de saúde.

## Pós-condição:
- O sistema exibe todos os registros de saúde.
- O usuário pode selecionar um tipo de dado, e após isso, um registro para editar ou excluir.
- Um toast ou alerta indica se a operação de listagem foi bem-sucedida ou se não há dados disponíveis.