# Pacotes

## app_remedio

Agrupa todas as classes e funcionalidades do projeto.

---
## controllers

Agrupa as classes responsáveis por gerenciar o estado e a lógica de negócio da aplicação.

### Classes

#### MedicationController

Classe que gerencia o estado da interface do usuário (UI) e interage com o `DatabaseController` para realizar as operações de negócio.

##### **Atributos Observáveis**
- `groupedDoses` (Map<String, List<ScheduledDose>>): Lista de doses do dia, agrupadas por horário.
- `allMedications` (List<Medication>): Lista de todos os medicamentos cadastrados.
- `isLoading` (bool): Sinalizador que indica se uma operação de carregamento de dados está em andamento.

##### **Métodos**

###### `Future<void> onInit()`
Método do ciclo de vida do GetX, chamado quando o controller é inicializado. Ele orquestra a busca inicial de dados.
- **Entrada:** Nenhuma
- **Retorno:** Nenhuma (operação assíncrona)

###### `Future<void> fetchScheduledDoses()`
Busca as doses agendadas para o dia atual no banco de dados e atualiza o estado `groupedDoses`.
- **Entrada:** Nenhuma
- **Retorno:** Nenhuma (operação assíncrona)

###### `Future<void> fetchAllMedications()`
Busca todos os medicamentos cadastrados no banco de dados e atualiza o estado `allMedications`.
- **Entrada:** Nenhuma
- **Retorno:** Nenhuma (operação assíncrona)

###### `Future<void> addNewMedication(String name, int stock)`
Cadastra um novo medicamento no banco de dados e atualiza a lista de medicamentos na UI.
- **Entrada:**
    - `name` (String): Nome do novo medicamento.
    - `stock` (int): Quantidade inicial em estoque.
- **Retorno:** Nenhuma (operação assíncrona)

###### `Future<void> addTreatment(Treatment treatment)`
Cadastra um novo tratamento no banco de dados e atualiza a lista de doses agendadas na UI.
- **Entrada:**
    - `treatment` (Treatment): Objeto `Treatment` contendo os detalhes do novo tratamento.
- **Retorno:** Nenhuma (operação assíncrona)

###### `Future<void> markDoseAsTaken(int treatmentId, DateTime scheduledTime)`
Marca uma dose específica como "tomada" no banco de dados e atualiza a UI para refletir a mudança.
- **Entrada:**
    - `treatmentId` (int): ID do tratamento ao qual a dose pertence.
    - `scheduledTime` (DateTime): Data e hora exatas da dose que foi agendada.
- **Retorno:** Nenhuma (operação assíncrona)

---
## database

Agrupa as classes responsáveis pela comunicação com o banco de dados.

### Classes

#### DatabaseController
Classe que gerencia a conexão com o banco de dados SQLite e encapsula todas as operações de leitura e escrita (CRUD).

##### **Métodos**

###### `Future<Database> get database`
Ponto de acesso principal ao banco de dados. Retorna a instância do banco, inicializando-a na primeira chamada (padrão Singleton).
- **Entrada:** Nenhuma
- **Retorno:** `Future<Database>`: A instância ativa do banco de dados SQLite.

###### `Future<Medication> createMedication(Medication medication)`
Insere um novo registro na tabela `medicamentos`.
- **Entrada:**
    - `medication` (Medication): O objeto `Medication` a ser salvo.
- **Retorno:** `Future<Medication>`: O objeto `Medication` com o `id` preenchido pelo banco de dados.

###### `Future<List<Medication>> getAllMedications()`
Busca e retorna todos os registros da tabela `medicamentos`.
- **Entrada:** Nenhuma
- **Retorno:** `Future<List<Medication>>`: Uma lista contendo todos os medicamentos.

###### `Future<Treatment> createTreatment(Treatment treatment)`
Insere um novo registro na tabela `tratamentos`.
- **Entrada:**
    - `treatment` (Treatment): O objeto `Treatment` a ser salvo.
- **Retorno:** `Future<Treatment>`: O objeto `Treatment` com o `id` preenchido pelo banco de dados.

###### `Future<void> markDoseAsTaken(int treatmentId, DateTime scheduledTime)`
Insere um registro na tabela `doses_historico` para marcar uma dose como tomada.
- **Entrada:**
    - `treatmentId` (int): ID do tratamento.
    - `scheduledTime` (DateTime): Horário agendado da dose.
- **Retorno:** Nenhuma (operação assíncrona)

---
## models

Agrupa as classes que representam as estruturas de dados (entidades) da aplicação.

### Classes

#### Medication
Classe que representa um medicamento e seu estoque.

##### **Atributos**
- `id` (int): Identificador único do medicamento.
- `nome` (String): Nome do medicamento.
- `quantidadeEstoque` (int): Quantidade disponível.
- `observacao` (String): Observações adicionais.

##### **Métodos**

###### `static Medication fromMap(Map<String, dynamic> map)`
Cria um objeto `Medication` a partir de um mapa (geralmente vindo do banco de dados).
- **Entrada:**
    - `map` (Map<String, dynamic>): Mapa com os dados do medicamento.
- **Retorno:** `Medication`: Uma nova instância de `Medication`.

###### `Map<String, dynamic> toMap()`
Converte o objeto `Medication` em um mapa para ser salvo no banco de dados.
- **Entrada:** Nenhuma
- **Retorno:** `Map<String, dynamic>`: Mapa com os dados do objeto.


#### Treatment
Classe que representa um tratamento, associando um medicamento a uma posologia.

##### **Atributos**
- `id` (int): Identificador único do tratamento.
- `medicamentoId` (int): ID do medicamento associado.
- `dose` (String): Descrição da dose (ex: "1 comprimido").
- `dataHoraInicio` (String): Data e hora de início do tratamento.
- `intervaloHoras` (int): Intervalo entre as doses.
- `duracaoDias` (int): Duração total do tratamento em dias.

##### **Métodos**

###### `static Treatment fromMapWithMedication(Map<String, dynamic> map)`
Cria um objeto `Treatment` a partir de um mapa.
- **Entrada:**
    - `map` (Map<String, dynamic>): Mapa com os dados do tratamento.
- **Retorno:** `Treatment`: Uma nova instância de `Treatment`.

###### `Map<String, dynamic> toMap()`
Converte o objeto `Treatment` em um mapa para ser salvo no banco de dados.
- **Entrada:** Nenhuma
- **Retorno:** `Map<String, dynamic>`: Mapa com os dados do objeto.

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