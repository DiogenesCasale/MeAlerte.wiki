# Requisitos Funcionais
Descrevem funcionalidades do sistema.

## RF01 - Iniciar Aplicativo
Realiza a listagem na tela inicial do aplicativo dos medicamentos a serem tomados na data atual, cadastrados pelo perfil do usuário. Caso não exista nenhum perfil cadastrado, o aplicativo irá iniciar na tela de cadastro de perfil.
Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Iniciar-Aplicativo) para mais detalhes.

## RF02 - Adicionar Medicamento
Realiza o cadastro do medicamento no banco de dados com as informações fornecidas pelo usuário, exibindo uma mensagem de falha ou sucesso. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Medicamento) para mais detalhes.

## RF03 - Atualizar Medicamento
Realiza a alteração no banco de dados das informações do medicamento selecionado pelo usuário, exibindo uma mensagem de falha ou sucesso. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Medicamento) para mais detalhes.

## RF04 - Listar Medicamentos
Realiza a listagem dos medicamentos já cadastrados no sistema quando o usuário entra na tela de Medicamentos. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Medicamentos) para mais detalhes.

## RF05 - Excluir Medicamento
Realiza a exclusão no banco de dados do medicamento selecionado pelo usuário, exibindo uma mensagem de falha ou sucesso. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Medicamento) para mais detalhes.

## RF06 - Adicionar Perfil
Realiza o cadastro de um novo perfil no banco de dados com as informações fornecidas pelo usuário, exibindo uma mensagem de falha ou sucesso. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Perfil) para mais detalhes.

## RF07 - Atualizar Perfil
Realiza a alteração no banco de dados das informações do perfil selecionado pelo usuário, exibindo uma mensagem de falha ou sucesso. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Perfil) para mais detalhes.

## RF08 - Listar Perfis
Realiza a listagem dos perfis já cadastrados no sistema quando o usuário entra na tela de Gerenciar Perfis. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Perfis) para mais detalhes.

## RF09 - Excluir Perfil
Realiza a exclusão no banco de dados do perfil selecionado pelo usuário, exibindo uma mensagem de falha ou sucesso. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Perfil) para mais detalhes.

## RF10 - Adicionar Agendamento
Realiza o cadastro de um novo agendamento no banco de dados com as informações fornecidas pelo usuário, exibindo uma mensagem de falha ou sucesso. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Agendamento) para mais detalhes.

## RF11 - Atualizar Agendamento
Realiza a alteração no banco de dados das informações do agendamento selecionado pelo usuário, exibindo uma mensagem de falha ou sucesso. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Agendamento) para mais detalhes.

## RF12 - Listar Agendamentos
Realiza a listagem dos agendamentos cadastrados no sistema, exibidos na tela inicial do aplicativo de acordo com a data selecionada no calendário. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Agendamentos) para mais detalhes.

## RF13 - Excluir Agendamento
Realiza a exclusão no banco de dados do agendamento selecionado pelo usuário, exibindo uma mensagem de falha ou sucesso. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Agendamento) para mais detalhes.

# Requisitos Não Funcionais

Descrevem propriedades do sistema.

## RNF01 – Linguagens de Programação  
O sistema deve ser desenvolvido utilizando o framework **Flutter**, com código escrito em **Dart** na versão **3.9.0 ou superior**.

## RNF02 – Ambiente de Execução  
O sistema deve ser compatível com dispositivos móveis **Android** (a partir da API 24 – Android 7.0 Nougat, 2016) e **iOS** (a partir da versão 13, 2019), exigindo no mínimo **4GB de RAM** e **57MB de espaço livre em armazenamento**.

## RNF03 – Usabilidade e Design  
O sistema deve apresentar uma interface amigável, responsiva e consistente, seguindo os seguintes critérios verificáveis:

- Utilização dos princípios do **Material Design** (Android) e **Human Interface Guidelines** (iOS).  
- Elementos de interface (botões, campos, listas) devem ter tamanho mínimo de **48x48dp** para facilitar o toque.  
- Contraste mínimo de **4.5:1** entre texto e fundo, conforme recomendações de acessibilidade.  
- **Feedback visual claro** para ações do usuário (ex: botões com efeito de toque, campos destacados em caso de erro).  
- **Navegação intuitiva**, com menus e ícones padronizados.  
- Textos em **fonte legível (mínimo 14sp)** e linguagem simples, adequada ao **público idoso**.

## RNF04 – Tratamento e Mensagens de Erro  
O sistema deve tratar todas as situações de erro de forma **amigável**, exibindo mensagens **claras, compreensíveis e específicas** para o usuário, evitando termos técnicos ou mensagens genéricas. As mensagens devem indicar a **causa do problema sempre que possível**.

**Exemplos práticos**:

- Campo obrigatório não preenchido:
  > “Por favor, corrija os campos destacados.”

  > Após exibir essa mensagem, os campos obrigatórios ficaram sinalizados em vermelho. Em baixo de cada campo irá aparecer que o campo é obrigatório.

- Falha ao excluir medicamento (quando o mesmo tiver agendamentos)
  > “Não é possível excluir este medicamento pois existem agendamentos vinculados a ele. Exclua ou finalize os agendamentos primeiro.”

- Falha ao salvar um novo medicamento por falta de espaço:
  > “Não foi possível salvar o medicamento. O armazenamento do dispositivo está cheio. Libere espaço e tente novamente.”


