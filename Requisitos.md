# Requisitos Funcionais
Descrevem funcionalidades do sistema.

## RF01 - Iniciar Aplicativo
Realiza a listagem na tela inicial do aplicativo dos medicamentos a serem tomados na data atual, cadastrados pelo usuário. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Iniciar-Aplicativo) para mais detalhes.

## RF02 - Adicionar Medicamento
Realiza o cadastro do medicamento no banco de dados com as informações fornecidas pelo usuário, exibindo uma mensagem de falha ou sucesso. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Medicamento) para mais detalhes.

## RF03 - Atualizar Medicamento
Realiza a alteração no banco de dados das informações do medicamento selecionado pelo usuário, exibindo uma mensagem de falha ou sucesso. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Medicamento) para mais detalhes.

## RF04 - Listar Medicamentos
Realiza a listagem dos medicamentos já cadastrados no sistema quando o usuário entra na tela de cadastro do medicamento e clica no campo "Nome do Medicamento". Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Medicamentos) para mais detalhes.

## RF05 - Excluir Medicamento
Realiza a exclusão no banco de dados do medicamento selecionado pelo usuário, exibindo uma mensagem de falha ou sucesso. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Medicamento) para mais detalhes.

# Requisitos Não Funcionais
Descrevem propriedades do sistema.

## RNF01 - Linguagens de programação
O sistema deve ser escrito na linguagem de programação Flutter, utilizando a versão 3.9.0 do Dart ou superior.

## RNF02 - Ambiente de execução
O sistema deve ser executado em ambiente Android e/ou IOS, a partir da API 24 da versão 7.0 Nougat do Android (lançado em 2016) ou versão 13 do IOS (lançado em 2019), em dispositivos móveis com processamento de 4GB RAM ou superior e 53MB de espaço livre de armazenamento.

## RNF03 - Usabilidade
O sistema deve apresentar uma interface amigável, responsiva e consistente, seguindo os princípios de design de interfaces móveis (Material Design para Android e Human Interface Guidelines para iOS), de forma a garantir fácil utilização pelo usuário final, principalmente pelo fato de que o sistema será desenvolvido focado para idosos.

## RNF04 - Mensagem Tratada de Erros
O sistema deve tratar todas as situações de erro de forma amigável, exibindo mensagens claras e compreensíveis para o usuário, evitando termos técnicos ou mensagens genéricas. Por exemplo, caso haja falha ao salvar um novo medicamento devido ao dispositivo do usuário ter excedido o limite de armazenamento, o sistema deverá informar ao usuário que não foi possível salvar os dados e indicar a causa do problema de maneira compreensível, como: “Não foi possível salvar o medicamento.