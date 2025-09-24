Este caso de uso ocorre quando o usuário acessa a tela de Medicamentos do sistema, ou utiliza o campo de pesquisa da tela para buscar medicamentos já cadastrados. 

Para maiores informações sobre o requisito, consulte o [RF04](https://github.com/DiogenesCasale/MeAlerte/wiki/RF04).

## Autores:  
Sistema. 

## Pré-condição:
- O usuário deve estar na tela de Medicamentos (localizada na barra de navegação na parte inferior do aplicativo).
- O banco de dados deve conter medicamentos previamente cadastrados.

## Pós-condição:
- O sistema irá exibir todos os medicamentos cadastrados àquele perfil.
- O usuário pode utilizar a barra de Pesquisa na tela para buscar medicamentos já cadastrados no aplicativo (a busca será atualizado em tempo real na tela, filtrando os medicamentos pelo texto digitado - Ele irá buscar todos os medicamentos que contém a palavra digitada).
- O usuário é informado visualmente sobre medicamentos já cadastrados.