# Requisitos Funcionais
Descrevem funcionalidades do sistema.

## RF01 - Iniciar Aplicativo

Realiza a listagem na tela inicial dos medicamentos agendados a serem tomados na data atual, de acordo com o perfil padrão do usuário. Caso não exista perfil cadastrado, o aplicativo inicia com uma mensagem de boas-vindas e direciona para a tela de criação de perfil. 
Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Iniciar-Aplicativo) para mais detalhes.

## RF02 - Adicionar Medicamento

Permite o cadastro de um novo medicamento vinculado ao perfil selecionado, com informações como nome, tipo, estoque e observações. O sistema registra os dados no banco e exibe mensagem de sucesso ou falha. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Medicamento) para mais detalhes.

## RF03 - Atualizar Medicamento

Permite a alteração dos dados de um medicamento existente vinculado ao perfil selecionado, atualizando as informações no banco de dados e exibindo mensagem de sucesso ou falha. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Medicamento) para mais detalhes.

## RF04 - Listar Medicamentos

Realiza a listagem de todos os medicamentos cadastrados para o perfil selecionado, exibindo-os organizados por nome e data de criação. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Medicamentos) para mais detalhes.

## RF05 - Excluir Medicamento

Permite a exclusão lógica de um medicamento vinculado ao perfil selecionado, removendo-o da listagem e exibindo mensagem de sucesso ou falha. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Medicamento) para mais detalhes.

## RF06 - Adicionar Perfil

Permite o cadastro de um novo perfil no sistema, com informações como nome, data de nascimento, gênero e imagem. O sistema grava os dados no banco e exibe mensagem de sucesso ou falha. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Perfil) para mais detalhes.

## RF07 - Atualizar Perfil

Permite a edição das informações do perfil selecionado, como nome, gênero, data de nascimento e imagem, atualizando os dados no banco e exibindo mensagem de sucesso ou falha. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Perfil) para mais detalhes.

## RF08 - Listar Perfis

Realiza a listagem de todos os perfis cadastrados no sistema, exibindo-os em ordem alfabética e por data de criação, permitindo ao usuário selecionar qual perfil deseja utilizar. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Perfis) para mais detalhes.

## RF09 - Excluir Perfil

Permite a exclusão de um perfil selecionado, desde que exista mais de um perfil cadastrado. O sistema remove o registro do banco e exibe mensagem de sucesso ou falha. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Perfil) para mais detalhes.

## RF10 - Adicionar Agendamento

Permite o cadastro de um novo agendamento de medicamento para o perfil selecionado, com informações como medicamento, dose, horário, intervalo, datas e observações. O sistema grava o agendamento no banco e exibe mensagem de sucesso ou falha. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Agendamento) para mais detalhes.

## RF11 - Atualizar Agendamento

Permite a atualização das informações de um agendamento existente vinculado ao perfil selecionado, possibilitando editar dose, horário, intervalo, data de fim e observações. O sistema atualiza o registro no banco e exibe mensagem de sucesso ou falha. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Agendamento) para mais detalhes.

## RF12 - Listar Agendamentos

Realiza a listagem dos agendamentos de medicamentos cadastrados para o perfil selecionado, exibindo-os na tela inicial conforme a data escolhida no calendário. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Agendamentos) para mais detalhes.

## RF13 - Excluir Agendamento

Permite a exclusão de um agendamento vinculado ao perfil selecionado, podendo optar por remover apenas um horário ou todo o agendamento. O sistema atualiza o banco e exibe mensagem de sucesso ou falha. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Agendamento) para mais detalhes.

## RF14 - Adicionar Dados de Saúde

Permite o registro de novos dados de saúde (ex: peso, altura, glicemia, etc) vinculados ao perfil selecionado. O sistema grava as informações no banco e exibe mensagem de sucesso ou falha. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Dados-de-Sa%C3%BAde) para mais detalhes.

## RF15 - Atualizar Dados de Saúde

Permite a edição de um registro de dado de saúde existente vinculado ao perfil selecionado, atualizando os valores e observações no banco e exibindo mensagem de sucesso ou falha. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Dados-de-Sa%C3%BAde) para mais detalhes.

## RF16 - Listar Dados de Saúde

Realiza a listagem dos dados de saúde registrados para o perfil selecionado, exibindo-os na tela de “Dados de Saúde” e apresentando gráficos para acompanhamento histórico, quando aplicável. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Dados-de-Sa%C3%BAde) para mais detalhes.

## RF17 - Excluir Dados de Saúde

Permite a exclusão de um registro de dado de saúde associado ao perfil selecionado, removendo-o do histórico e exibindo mensagem de sucesso ou falha. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Dados-de-Sa%C3%BAde) para mais detalhes.

## RF18 - Registrar Dose Tomada

Permite ao usuário marcar uma dose de medicamento como “Tomada” para o perfil selecionado. O sistema registra automaticamente a data e hora da tomada, armazenando no banco e exibindo mensagem de sucesso ou falha. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Registrar-Dose-Tomada) para mais detalhes.

## RF19 - Adicionar Reposição de Estoque

Permite registrar movimentações de estoque (reposição ou saída) de medicamentos vinculados ao perfil selecionado, atualizando a quantidade disponível e exibindo mensagem de sucesso ou falha. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Reposi%C3%A7%C3%A3o-de-Estoque) para mais detalhes.

## RF20 - Listar Histórico de Estoque

Realiza a listagem do histórico de movimentações de entrada e saída de medicamentos vinculados ao perfil selecionado, permitindo filtros por medicamento e período. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Hist%C3%B3rico-de-Estoque) para mais detalhes.

## RF21 - Alterar Tema do Aplicativo

Permite ao perfil selecionado alterar o tema visual do aplicativo (claro, escuro ou padrão do sistema), aplicando a mudança imediatamente. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Alterar-Tema-do-Aplicativo) para mais detalhes.

## RF22 - Exibir Notificações

Realiza o envio de notificações de lembretes de agendamentos vinculados a um perfil, apresentando informações como nome do perfil, nome do medicamento, dose e horário. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Exibir-Notifica%C3%A7%C3%B5es) para mais detalhes.

## RF23 - Compartilhar Mensagem do Perfil

Permite ao usuário compartilhar uma mensagem personalizada previamente configurada no Perfil, contendo informações como nome do perfil, medicamento, horário do agendamento e demais dados definidos. Na tela "Início" (Home), ao selecionar um agendamento, o usuário pode acessar a opção “Compartilhar”, podendo copiar a mensagem configurada ou enviá-la diretamente por meio de aplicativos externos, como WhatsApp. O sistema monta a mensagem com base nas configurações do perfil e executa o compartilhamento conforme a opção escolhida. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Compartilhar-Mensagem-Do-Perfil). para mais detalhes.

## RF24 - Gerar Relatórios
Permite ao usuário gerar e visualizar relatórios sobre os agendamentos, doses tomadas, notificações e dados de saúde associados ao perfil. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Gerar-Relat%C3%B3rios) para mais detalhes.

## RF25 - Backup de Dados
Permite ao usuário realizar backup dos dados do aplicativo, podendo restaura-los se necessário. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Backup-De-Dados) para mais detalhes.

## RF26 - Apagar Todos os Dados
Permite ao usuário excluir todos os dados do aplicativo, removendo tabelas, dados de perfil, histórico e arquivos locais. Consulte [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Apagar-Todos-Os-Dados) para mais detalhes.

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


