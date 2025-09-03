# Pacotes

## app_remedio

Agrupa todas as classes e funcionalidades do projeto.

---
## controllers

Agrupa as classes responsáveis por gerenciar o estado e a lógica de negócio da aplicação.

### Classes

### DatabaseController

Classe responsável por gerenciar a conexão com o banco de dados SQLite e encapsular todas as operações de CRUD (Criar, Ler, Atualizar, Deletar) para as tabelas de medicamentos e agendamentos. Utiliza o padrão Singleton para garantir uma única instância de conexão.

**Atributos**

  - `instance` (DatabaseController): Instância estática única da classe.
  - `_database` (Database?): Objeto da conexão com o banco de dados.

**Métodos de Inicialização**

**`Future<Database> get database`**
Getter que retorna a instância do banco de dados. Se o banco ainda não foi inicializado, ele chama o método `_initDB` para criar e abrir a conexão.

  - **Entrada**: Nenhuma
  - **Retorno**: `Future<Database>` - A instância do banco de dados pronta para uso.

**`Future _createDB(Database db, int version)`**
Método chamado durante a criação do banco de dados. É responsável por executar os comandos SQL que criam as tabelas `tblMedicamentos` e `tblMedicamentosAgendados`.

  - **Entrada**:
      - `db` (Database): A instância do banco de dados.
      - `version` (int): O número da versão do banco.
  - **Retorno**: Nenhuma (operação assíncrona)

**Métodos para Medicamentos**

**`Future<Medication> createMedication(Medication medication)`**
Insere um novo medicamento na tabela `tblMedicamentos`.

  - **Entrada**:
      - `medication` (Medication): O objeto do medicamento a ser salvo.
  - **Retorno**: `Future<Medication>` - O objeto do medicamento com o `id` gerado pelo banco.

**`Future<List<Medication>> getAllMedications()`**
Retorna uma lista com todos os medicamentos cadastrados, ordenados pelo nome.

  - **Entrada**: Nenhuma
  - **Retorno**: `Future<List<Medication>>` - A lista de todos os medicamentos.

**Métodos para Medicamentos Agendados**

**`Future<ScheduledMedication> createScheduledMedication(ScheduledMedication scheduledMedication)`**
Insere um novo agendamento na tabela `tblMedicamentosAgendados`.

  - **Entrada**:
      - `scheduledMedication` (ScheduledMedication): O objeto do agendamento a ser salvo.
  - **Retorno**: `Future<ScheduledMedication>` - O objeto do agendamento com o `id` gerado.

**`Future<void> updateScheduledMedication(ScheduledMedication scheduledMedication)`**
Atualiza um agendamento existente na tabela `tblMedicamentosAgendados`.

  - **Entrada**:
      - `scheduledMedication` (ScheduledMedication): O objeto do agendamento com os dados atualizados.
  - **Retorno**: Nenhuma (operação assíncrona)

**`Future<void> deleteScheduledMedication(int id)`**
Exclui um agendamento da tabela `tblMedicamentosAgendados` com base no seu `id`.

  - **Entrada**:
      - `id` (int): ID do agendamento a ser excluído.
  - **Retorno**: Nenhuma (operação assíncrona)

**`Future<Map<String, List<TodayDose>>> getTodayDoses()`**
Busca todos os agendamentos ativos e calcula, com base na data e hora atuais, quais doses devem ser administradas no dia corrente. Ele processa os intervalos de cada agendamento para gerar a lista de horários.

  - **Entrada**: Nenhuma
  - **Retorno**: `Future<Map<String, List<TodayDose>>>` - Um mapa onde as chaves são os horários (ex: "08:00") e os valores são as listas de doses para aquele horário.

-----

### MedicationController

Classe que gerencia o estado da interface do usuário (UI) e interage com o `DatabaseController` para realizar as operações de negócio.

**Atributos Observáveis**

  - `groupedDoses` (Map\<String, List\<TodayDose\>\>): Lista de doses do dia, agrupadas por horário.
  - `allMedications` (List\<Medication\>): Lista de todos os medicamentos cadastrados.
  - `filteredMedications` (List\<Medication\>): Lista de medicamentos filtrada pela busca do usuário.
  - `isLoading` (bool): Sinalizador que indica se uma operação de carregamento de dados está em andamento.

**Métodos**

**`Future<void> fetchTodayDoses()`**
Busca as doses agendadas para o dia atual no `DatabaseController` e atualiza o estado `groupedDoses`.

  - **Entrada**: Nenhuma
  - **Retorno**: Nenhuma (operação assíncrona)

**`Future<void> fetchAllMedications()`**
Busca todos os medicamentos cadastrados no banco de dados e atualiza os estados `allMedications` e `filteredMedications`.

  - **Entrada**: Nenhuma
  - **Retorno**: Nenhuma (operação assíncrona)

**`void searchMedications(String query)`**
Filtra a lista `allMedications` com base em uma string de busca e atualiza o estado `filteredMedications` para a UI.

  - **Entrada**:
      - `query` (String): O texto a ser usado para filtrar os nomes dos medicamentos.
  - **Retorno**: Nenhuma

**`Future<void> addNewMedication(String name, int stock, String? observacao)`**
Cria um novo medicamento no banco de dados através do `DatabaseController` e, em seguida, atualiza a lista de medicamentos na UI.

  - **Entrada**:
      - `name` (String): Nome do novo medicamento.
      - `stock` (int): Quantidade inicial em estoque.
      - `observacao` (String?): Observação opcional.
  - **Retorno**: Nenhuma (operação assíncrona)

**`Future<void> addScheduledMedication(ScheduledMedication scheduledMedication)`**
Cadastra um novo tratamento no banco de dados e atualiza a lista de doses agendadas na UI.

  - **Entrada**:
      - `scheduledMedication` (ScheduledMedication): Objeto contendo os detalhes do novo tratamento.
  - **Retorno**: Nenhuma (operação assíncrona)

**`Future<void> updateScheduledMedication(ScheduledMedication scheduledMedication)`**
Atualiza um tratamento existente no banco e atualiza a lista de doses agendadas.

  - **Entrada**:
      - `scheduledMedication` (ScheduledMedication): Objeto do tratamento com os dados atualizados.
  - **Retorno**: Nenhuma (operação assíncrona)

**`Future<void> deleteScheduledMedication(int id)`**
Exclui um tratamento do banco de dados pelo seu ID e atualiza a lista de doses agendadas.

  - **Entrada**:
      - `id` (int): ID do tratamento a ser excluído.
  - **Retorno**: Nenhuma (operação assíncrona)

-----

### ThemeController

Classe que gerencia o estado do tema da aplicação (claro ou escuro), persistindo a escolha do usuário no armazenamento local do dispositivo.

**Atributos Observáveis**

  - `isDarkMode` (bool): Sinalizador que indica se o tema escuro está ativo.

**Métodos**

**`Future<void> _loadTheme()`**
Método privado chamado na inicialização do controller. Carrega a preferência de tema salva no `SharedPreferences` e atualiza o estado `isDarkMode`.

  - **Entrada**: Nenhuma
  - **Retorno**: Nenhuma (operação assíncrona)

**`Future<void> toggleTheme()`**
Alterna o valor do estado `isDarkMode`, salva a nova preferência no `SharedPreferences` e força uma atualização da UI de toda a aplicação para refletir a mudança de tema.

  - **Entrada**: Nenhuma
  - **Retorno**: Nenhuma (operação assíncrona)
---
## models

Agrupa as classes que representam as estruturas de dados (entidades) da aplicação.

### Classes

### ActionButtonModel
Classe que representa o modelo de dados para um botão de ação, tipicamente usado em um menu flutuante expansível (Floating Action Button). Ela define as propriedades essenciais de cada botão.

**Atributos**
- `onPressed` (VoidCallback): A função a ser executada quando o botão é pressionado.
- `icon` (Widget): O ícone a ser exibido no botão.
- `label` (String?): O texto opcional de rótulo para o botão.
- `backgroundColor` (Color?): A cor de fundo opcional do botão.

**Construtores e Métodos**

**`ActionButtonModel({required this.onPressed, required this.icon, this.label, this.backgroundColor})`**
Construtor principal para criar uma instância de `ActionButtonModel`.
- **Entrada**:
    - `onPressed` (VoidCallback): Função de callback obrigatória.
    - `icon` (Widget): Widget do ícone obrigatório.
    - `label` (String?): Rótulo opcional.
    - `backgroundColor` (Color?): Cor de fundo opcional.
- **Retorno**: Um novo objeto `ActionButtonModel`.

---

### Medication
Classe que representa um medicamento no sistema. Contém as informações do catálogo de medicamentos, como nome e quantidade em estoque.

**Atributos**
- `id` (int?): Identificador único do medicamento no banco de dados.
- `nome` (String): Nome do medicamento.
- `quantidade` (int): Quantidade disponível em estoque.
- `observacao` (String?): Observações adicionais sobre o medicamento.
- `dataCriacao` (String?): Data de cadastro do medicamento, em formato ISO 8601.

**Construtores e Métodos**

**`static Medication fromMap(Map<String, dynamic> map)`**
Construtor de fábrica que cria um objeto `Medication` a partir de um `Map`, geralmente utilizado para desserializar dados vindos do banco de dados.
- **Entrada**:
    - `map` (Map<String, dynamic>): O mapa de dados do medicamento.
- **Retorno**: Uma nova instância de `Medication`.

**`Map<String, dynamic> toMap()`**
Converte o objeto `Medication` em um `Map`, útil para serializar os dados para salvar no banco de dados. A data de criação é preenchida automaticamente se for nula.
- **Entrada**: Nenhuma
- **Retorno**: `Map<String, dynamic>` representando o objeto `Medication`.

**`Medication copyWith({int? id})`**
Cria uma cópia do objeto `Medication`, permitindo substituir o `id` se necessário. É útil após a inserção no banco para obter o objeto completo com o ID gerado.
- **Entrada**:
    - `id` (int?): O novo ID para a cópia do objeto.
- **Retorno**: Uma nova instância de `Medication` com o `id` atualizado.

---

### ScheduledMedication
Classe que representa as regras de um tratamento ou agendamento de um medicamento. Define a dose, o horário de início, o intervalo entre as doses e a duração do tratamento.

**Atributos**
- `id` (int?): Identificador único do agendamento.
- `hora` (String): Hora de início do tratamento no formato "HH:MM".
- `dose` (double): Quantidade da dose a ser administrada.
- `intervalo` (int): Intervalo entre as doses, em horas.
- `dias` (int): Duração total do tratamento, em dias.
- `observacao` (String?): Observações adicionais sobre o tratamento.
- `medicamentoId` (int): Chave estrangeira que referencia o `id` do medicamento na tabela de medicamentos.
- `dataCriacao` (String?): Data de criação do agendamento.
- `medicationName` (String?): Campo auxiliar para armazenar o nome do medicamento ao realizar junções (joins) no banco de dados.

**Construtores e Métodos**

**`Map<String, dynamic> toMap()`**
Converte o objeto `ScheduledMedication` em um `Map` para ser salvo no banco de dados.
- **Entrada**: Nenhuma
- **Retorno**: `Map<String, dynamic>` representando o agendamento.

**`static ScheduledMedication fromMap(Map<String, dynamic> map)`**
Cria uma instância de `ScheduledMedication` a partir de um `Map` básico vindo do banco de dados.
- **Entrada**:
    - `map` (Map<String, dynamic>): O mapa de dados do agendamento.
- **Retorno**: Uma nova instância de `ScheduledMedication`.

**`static ScheduledMedication fromMapWithMedication(Map<String, dynamic> map)`**
Cria uma instância de `ScheduledMedication` a partir de um `Map` que inclui o nome do medicamento (campo `medicationName`), resultado de uma consulta com `JOIN`.
- **Entrada**:
    - `map` (Map<String, dynamic>): O mapa de dados do agendamento com o nome do medicamento.
- **Retorno**: Uma nova instância de `ScheduledMedication` com o nome do medicamento preenchido.

**`ScheduledMedication copyWith({int? id})`**
Cria uma cópia do objeto `ScheduledMedication`, permitindo substituir o `id`.
- **Entrada**:
    - `id` (int?): O novo ID para a cópia do objeto.
- **Retorno**: Uma nova instância de `ScheduledMedication`.

---

### TodayDose
Classe auxiliar (modelo de visualização) que representa uma dose específica a ser tomada no dia atual. É um objeto gerado dinamicamente a partir das regras de um `ScheduledMedication` e não corresponde a uma tabela no banco de dados.

**Atributos**
- `scheduledMedicationId` (int): O ID do agendamento (`ScheduledMedication`) que originou esta dose.
- `medicationName` (String): O nome do medicamento a ser tomado.
- `dose` (double): A quantidade da dose a ser administrada.
- `scheduledTime` (DateTime): O horário exato agendado para esta dose específica no dia atual.
- `observacao` (String?): As observações associadas ao tratamento.

---
## views

Agrupa as classes responsáveis pela construção da interface gráfica (telas).

### Classes

### AddMedicationScreen

Classe que representa a tela de adição de um novo agendamento de medicamento. Ela permite ao usuário buscar por um medicamento existente, cadastrar um novo, e preencher os detalhes do tratamento como dose, horário, intervalo e duração.

**Atributos (Estado)**

  - `controller` (MedicationController): Instância do controlador para interagir com a lógica de negócio.
  - `_formKey` (GlobalKey\<FormState\>): Chave para validação do formulário.
  - `_doseController` (TextEditingController): Controlador para o campo de texto da dose.
  - `_intervalController` (TextEditingController): Controlador para o campo de texto do intervalo.
  - `_durationController` (TextEditingController): Controlador para o campo de texto da duração.
  - `_observacaoController` (TextEditingController): Controlador para o campo de texto de observações.
  - `_medicationSearchController` (TextEditingController): Controlador para o campo de busca de medicamentos.
  - `_selectedMedication` (Medication?): O medicamento selecionado da lista de busca.
  - `_selectedTime` (TimeOfDay): A hora de início do tratamento selecionada.
  - `_overlayEntry` (OverlayEntry?): Componente de sobreposição para exibir a lista de sugestões de medicamentos.

**Métodos Principais**

**`Future<void> _addScheduledMedication()`**
Valida o formulário e, se válido, cria um novo objeto `ScheduledMedication` com os dados inseridos e o envia para o `MedicationController` para ser salvo no banco de dados.

  - **Entrada**: Nenhuma
  - **Retorno**: Nenhuma (operação assíncrona)

**`void _showAddMedicationDialog()`**
Exibe um diálogo (modal) que permite ao usuário cadastrar um novo medicamento (nome, quantidade, observação) diretamente da tela de agendamento.

  - **Entrada**: Nenhuma
  - **Retorno**: Nenhuma

**`void _showDropdown()`**
Cria e exibe um `OverlayEntry` (dropdown) abaixo do campo de busca de medicamentos, mostrando os resultados filtrados fornecidos pelo `MedicationController`.

  - **Entrada**: Nenhuma
  - **Retorno**: Nenhuma

**`void _hideDropdown()`**
Remove o `OverlayEntry` (dropdown) da tela.

  - **Entrada**: Nenhuma
  - **Retorno**: Nenhuma

**`void _onMedicationSelected(Medication medication)`**
Callback chamado quando um usuário seleciona um medicamento da lista de sugestões. Atualiza o estado da tela com o medicamento escolhido e fecha o dropdown.

  - **Entrada**:
      - `medication` (Medication): O objeto do medicamento que foi selecionado.
  - **Retorno**: Nenhuma

-----

### EditMedicationScreen

Classe que representa a tela de edição de um agendamento de medicamento existente. Permite ao usuário alterar dose, horário de início, intervalo, duração e observações de um tratamento.

**Atributos (Estado)**

  - `dose` (TodayDose): Objeto da dose que será editada, recebido como parâmetro.
  - `controller` (MedicationController): Instância do controlador para interagir com a lógica de negócio.
  - `_formKey` (GlobalKey\<FormState\>): Chave para validação do formulário.
  - `_doseController` (TextEditingController): Controlador para o campo de texto da dose.
  - `_intervalController` (TextEditingController): Controlador para o campo de texto do intervalo.
  - `_durationController` (TextEditingController): Controlador para o campo de texto da duração.
  - `_observacaoController` (TextEditingController): Controlador para o campo de texto de observações.
  - `_selectedTime` (TimeOfDay): A hora de início do tratamento selecionada.
  - `_scheduledMedication` (ScheduledMedication?): O objeto completo do agendamento, carregado do banco.
  - `_isLoading` (bool): Sinalizador que indica se os dados do agendamento estão sendo carregados.

**Métodos Principais**

**`Future<void> _loadScheduledMedication()`**
Busca no banco de dados o agendamento completo (`ScheduledMedication`) com base no ID da dose recebida e preenche os campos do formulário com os dados existentes.

  - **Entrada**: Nenhuma
  - **Retorno**: Nenhuma (operação assíncrona)

**`void _updateMedication()`**
Valida o formulário e, se válido, cria um novo objeto `ScheduledMedication` com os dados atualizados e o envia para o `MedicationController` para ser atualizado no banco de dados.

  - **Entrada**: Nenhuma
  - **Retorno**: Nenhuma (operação assíncrona)

**`Future<void> _selectTime()`**
Abre o seletor de tempo nativo do Flutter para permitir que o usuário escolha um novo horário de início para o tratamento e atualiza o estado da tela.

  - **Entrada**: Nenhuma
  - **Retorno**: Nenhuma (operação assíncrona)

-----

### HomeScreen

Classe que representa a tela inicial (dashboard) do aplicativo. Exibe atalhos para as funcionalidades principais e um resumo de dados.

**Atributos**

  - `themeController` (ThemeController): Instância do controlador para gerenciar o tema da aplicação (claro/escuro).

**Métodos Principais**

**`Widget build(BuildContext context)`**
Constrói a interface da tela, que inclui um `AppBar`, uma seção de "Acesso rápido" com botões para navegação e uma seção de "Resumo" com cards informativos.

  - **Entrada**:
      - `context` (BuildContext): O contexto do widget.
  - **Retorno**: `Widget` - A interface construída da tela.

**`Widget _buildQuickAccessCard(...)`**
Método auxiliar que constrói os cartões de acesso rápido, como "Novo medicamento" e "Medicamentos".

  - **Entrada**:
      - `context` (BuildContext): O contexto do widget.
      - `title` (String): O título do cartão.
      - `icon` (IconData): O ícone a ser exibido.
      - `screen` (Widget): A tela para a qual o usuário será navegado ao tocar.
  - **Retorno**: `Widget` - O cartão de acesso rápido.

-----

### MedicationListScreen

Classe que representa a tela principal, exibindo a lista de doses de medicamentos agendadas para o dia selecionado. As doses são agrupadas por horário.

**Atributos**

  - `showAppBar` (bool): Flag que determina se o `AppBar` padrão deve ser exibido.
  - `controller` (MedicationController): Instância do controlador GetX para acessar os dados das doses (`groupedDoses`).
  - `themeController` (ThemeController): Instância do controlador de tema.

**Métodos Principais**

**`void _showDoseDetailsModal(BuildContext context, TodayDose dose)`**
Exibe um `ModalBottomSheet` com os detalhes completos de uma dose, como nome, dose, horário e observações, além de uma opção para editar o agendamento.

  - **Entrada**:
      - `context` (BuildContext): O contexto do widget.
      - `dose` (TodayDose): O objeto da dose cujos detalhes serão exibidos.
  - **Retorno**: Nenhuma

**`void _editMedication(TodayDose dose)`**
Navega para a tela `EditMedicationScreen`, passando a dose selecionada para edição.

  - **Entrada**:
      - `dose` (TodayDose): O objeto da dose a ser editada.
  - **Retorno**: Nenhuma

**`void _deleteMedication(TodayDose dose)`**
Exibe um diálogo de confirmação e, se confirmado, solicita ao `MedicationController` que exclua o agendamento completo associado àquela dose.

  - **Entrada**:
      - `dose` (TodayDose): O objeto da dose cujo agendamento será excluído.
  - **Retorno**: Nenhuma

-----

### SettingsScreen

Classe que representa a tela de configurações do aplicativo. Atualmente, permite ao usuário alternar entre o tema claro e escuro.

**Atributos**

  - `showBackButton` (bool): Flag que controla a visibilidade do botão de voltar no `AppBar`.
  - `themeController` (ThemeController): Instância do controlador para gerenciar o estado do tema.

**Métodos Principais**

**`Widget build(BuildContext context)`**
Constrói a interface da tela de configurações, que inclui seções para "Aparência" (com o switch de tema) e "Sobre" (com a versão do app).

  - **Entrada**:
      - `context` (BuildContext): O contexto do widget.
  - **Retorno**: `Widget` - A interface construída da tela.

**`Widget _buildSettingsTile(...)`**
Método auxiliar que cria um item de lista padronizado para as opções de configuração, contendo ícone, título, subtítulo e um widget de ação (como um `Switch`).

  - **Entrada**:
      - `icon` (IconData): Ícone do item.
      - `title` (String): Título do item.
      - `subtitle` (String?): Subtítulo opcional.
      - `trailing` (Widget?): Widget opcional à direita (ex: Switch).
      - `onTap` (VoidCallback?): Função a ser chamada ao tocar no item.
  - **Retorno**: `Widget` - O item de lista de configuração.

-----

### MainLayout

Classe que serve como a estrutura principal da interface do usuário após o login. Gerencia a navegação entre as telas principais através de uma barra de navegação inferior.

**Atributos (Estado)**

  - `_currentIndex` (int): O índice da tela atualmente selecionada na barra de navegação.
  - `_screens` (List\<Widget\>): A lista de telas que podem ser exibidas (`MedicationListScreen`, `SettingsScreen`).

**Métodos Principais**

**`void _onTabTapped(int index)`**
Callback chamado quando um item da barra de navegação inferior é tocado. Atualiza o `_currentIndex` para alternar a tela visível.

  - **Entrada**:
      - `index` (int): O índice do item que foi tocado.
  - **Retorno**: Nenhuma

**`Widget build(BuildContext context)`**
Constrói a estrutura da tela, utilizando um `IndexedStack` para manter o estado das telas ao alternar entre elas e um `BottomNavigationWidget` para a navegação.

  - **Entrada**:
      - `context` (BuildContext): O contexto do widget.
  - **Retorno**: `Widget` - A estrutura principal da UI.