Este caso de uso ocorre quando o usuário está cadastrando ou editando algum medicamento no sistema. 

Para maiores informações sobre o requisito, consulte o [RF04](https://github.com/DiogenesCasale/MeAlerte/wiki/RF04).

## Autores:  
Sistema. 

## Pré-condição:
- O usuário deve estar logado no aplicativo.
- O usuário deve estar na tela Medicamentos (localizada na barra de navegação inferior).
- O banco de dados deve conter medicamentos previamente cadastrados para o perfil do usuário.

## PPós-condição:
- O usuário visualiza a lista atualizada de medicamentos cadastrados.
- O sistema garante que apenas medicamentos não deletados sejam exibidos.
- O usuário pode selecionar um medicamento para visualizar detalhes, editar ou excluir.
