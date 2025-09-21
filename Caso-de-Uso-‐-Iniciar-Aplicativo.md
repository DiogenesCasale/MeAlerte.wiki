Este caso de uso ocorre quando o usuário deseja abrir o aplicativo.  

Para maiores informações sobre o requisito, consulte o [RF01](https://github.com/DiogenesCasale/MeAlerte/wiki/RF01).

## Autores:
Usuário.

## Pré-condição:  
- O aplicativo deve estar instalado no dispositivo.  
- O usuário deve abrir o aplicativo.

## Pós-condição:  
- A tela inicial é exibida com as informações dos medicamentos a serem tomados no dia. Caso não exista nenhum perfil cadastrado, o aplicativo irá iniciar na tela de cadastro de perfil.
- Caso não haja medicamentos cadastrados para a data atual e perfil do usuário, o sistema exibirá a seguinte mensagem: “Nenhum Agendamento para hoje.”. Além disso, terá um botão “+ Agendar Medicamento” abaixo da frase, para que o usuário clique e adicione um novo agendamento.
