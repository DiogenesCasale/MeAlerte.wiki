<img width="1370" height="621" alt="image" src="https://github.com/user-attachments/assets/d68b3e26-38c4-4095-a87b-da1f53b5a4e0" />


[Para uma melhor visualização, clique aqui.](https://www.figma.com/board/UIuydy7kxZVZXuYVY1NYi9/DIAGRAMA-DE-CLASSES?node-id=0-1&t=34ImIT8TJ0FU88SR-1)
## 🏠 Estrutura Principal

### MeAlerteApp
Classe que representa o widget raiz da aplicação.

**Descrição:**  
É um `StatelessWidget` que configura o `GetMaterialApp`, base para toda a navegação, gerenciamento de estado e temas usando o pacote **GetX**.

**Métodos:**
- `Widget build(BuildContext context)`: Constrói o widget principal e define o tema claro/escuro, título e tela inicial (`SplashScreen`).


## 🖥️ Telas (Views / Screens)

Incluem todas as telas principais do app, responsáveis pela interação do usuário.

### SplashScreen / _SplashScreenState
Tela inicial exibida ao abrir o aplicativo.

**Descrição:**  
`SplashScreen` é um `StatefulWidget` responsável por exibir o logotipo e o nome do aplicativo com animações de **fade** e **escala**, proporcionando uma introdução suave antes do redirecionamento.  
Durante a exibição, o widget utiliza o `ProfileController` para verificar se existem perfis de usuário salvos.  
Com base nessa verificação, o app redireciona automaticamente para a tela de **onboarding** (caso não haja perfis) ou para o **layout principal** (`MainLayout`).

**Principais Métodos:**
- `initState()`:  
  Inicializa os controladores e define as animações de entrada (`fade` e `scale`).  
  Em seguida, chama o método `_navigateToNextScreen()` para iniciar o processo de exibição e navegação.

- `_navigateToNextScreen()`:  
  Executa a animação da splash, aguarda o tempo mínimo de exibição (3 segundos) e determina o destino do usuário:  
  - Se não houver perfis cadastrados no `ProfileController`, redireciona para `OnboardingScreen`.  
  - Caso contrário, redireciona para `MainLayout`.  
  A transição entre telas utiliza **efeito de fade** com duração de 500ms.

- `build(BuildContext context)`:  
  Constrói a interface da tela inicial com `AnimatedBuilder`, integrando as animações de fade e escala.  
  O layout centraliza o logotipo e os textos com sombras e estilos adaptados ao tema claro/escuro do sistema.

- `dispose()`:  
  Libera os recursos do `AnimationController` ao destruir o estado, prevenindo vazamento de memória.

**Animações Utilizadas:**
- **Fade (0.0 → 1.0)**: Entrada gradual do conteúdo.  
- **Escala (0.5 → 1.0)**: Efeito elástico de crescimento do logotipo.  
- Controladas por `AnimationController` com duração total de **1500ms** e curvas de transição (`easeIn` e `elasticOut`).
---

### AddScheduleScreen / _AddScheduleScreenState
Tela responsável por criar novos agendamentos de medicamentos, permitindo definir dose, horário, intervalo, duração do tratamento e observações adicionais.

**Principais métodos e descrições**

#### void initState()
Inicializa os listeners e comportamentos da tela, incluindo o foco do campo de medicamento, contagem de caracteres de observação e fechamento automático do dropdown ao mudar o foco.

**Entrada:** Nenhuma.  
**Retorno:** `void`

#### void dispose()
Libera todos os controladores (`TextEditingController`, `FocusNode`, `ScrollController`) e remove o overlay ativo para evitar vazamentos de memória.

**Entrada:** Nenhuma.  
**Retorno:** `void`

#### void _showDropdown()
Cria e exibe um dropdown flutuante (`OverlayEntry`) com a lista de medicamentos filtrados. Permite selecionar, editar ou adicionar novos medicamentos.

**Entrada:** Nenhuma.  
**Retorno:** `void`

#### void _hideDropdown()
Remove o dropdown da tela caso esteja visível.

**Entrada:** Nenhuma.  
**Retorno:** `void`

#### Future<void> _addScheduledMedication()
Valida os campos do formulário e cria um novo objeto `ScheduledMedication`.  
Verifica seleção de medicamento, datas, dose e intervalo, exibindo mensagens de erro ou sucesso via `ToastService`.  
Redireciona para `MainLayout` após sucesso.

**Entrada:** Nenhuma.  
**Retorno:** `Future<void>`

#### void _onMedicationSelected(Medication medication)
Atualiza o campo de busca com o medicamento selecionado e remove o dropdown.

**Entrada:**  
- `medication (Medication)`: Objeto do medicamento selecionado.  
**Retorno:** `void`

#### void _onSearchChanged(String query)
Atualiza a lista de medicamentos filtrados conforme o texto digitado. Reseta o medicamento selecionado se o campo estiver vazio.

**Entrada:**  
- `query (String)`: Texto digitado pelo usuário.  
**Retorno:** `void`

#### Future<void> _selectTime()
Exibe o seletor de horário (`showTimePicker`) com tema adaptado e atualiza `_selectedTime`.

**Entrada:** Nenhuma.  
**Retorno:** `Future<void>`

#### Future<void> _selectStartDate()
Exibe o seletor de data para o início do tratamento e atualiza `_dataInicio`.  
Se a data final estiver definida e for anterior à nova data início, reseta `_dataFim`.

**Entrada:** Nenhuma.  
**Retorno:** `Future<void>`

#### Future<void> _selectEndDate()
Exibe o seletor de data para o fim do tratamento e atualiza `_dataFim`.  
É desabilitado quando a opção **Para Sempre** está marcada.

**Entrada:** Nenhuma.  
**Retorno:** `Future<void>`

#### Widget _buildDoseAndTimeRow()
Renderiza os campos **Dose** e **Hora de Início** lado a lado, incluindo validação da dose.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

#### Widget _buildTimePicker(String label, String value, VoidCallback onTap)
Renderiza um campo customizado de seleção de horário.

**Entrada:**  
- `label (String)`: Texto do label do campo.  
- `value (String)`: Valor exibido no campo.  
- `onTap (VoidCallback)`: Callback acionado ao tocar no campo.  
**Retorno:** `Widget`

#### Widget _buildResponsiveIntervalFields()
Renderiza o campo de entrada do intervalo entre doses com validação.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

#### Widget _buildDurationSelector()
Renderiza os campos de **Data Início**, **Data Fim** e checkbox **Para Sempre**, com validação dinâmica.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

#### Widget _buildObservationField()
Renderiza o campo de observações opcionais com contador de caracteres.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

---

### EditScheduleScreen / _EditScheduleScreenState
Tela responsável por editar agendamentos de medicamentos existentes, permitindo alterar dose, horário, observações e, dependendo do tipo de edição, aplicar mudanças em apenas um horário ou em todo o cronograma.

**Principais métodos e descrições**

#### void initState()
Inicializa o carregamento do medicamento agendado a partir do `SchedulesController`. Preenche campos do formulário com os valores existentes e adiciona listener para contar caracteres das observações.

**Entrada:** Nenhuma.  
**Retorno:** `void`

#### Future<void> _loadScheduledMedication()
Carrega os dados do medicamento agendado (`ScheduledMedication`) usando o `scheduledMedicationId` do objeto `TodayDose`. Preenche campos do formulário, data de início/fim, observações e estado de edição única (`isEditedSingle`).

**Entrada:** Nenhuma.  
**Retorno:** `Future<void>`

#### void dispose()
Libera os controladores (`TextEditingController`) usados pelo formulário para evitar vazamentos de memória.

**Entrada:** Nenhuma.  
**Retorno:** `void`

#### void _updateMedication()
Valida os campos do formulário (dose, intervalo, datas) e exibe o diálogo de confirmação para escolher se a alteração será aplicada em apenas um horário ou em todo o agendamento.

**Entrada:** Nenhuma.  
**Retorno:** `void`

#### void _showEditConfirmationDialog()
Exibe um `AlertDialog` perguntando ao usuário se deseja aplicar as alterações apenas para este horário ou para todos os horários futuros do medicamento.

**Entrada:** Nenhuma.  
**Retorno:** `void`

#### void _confirmEditSingle()
Confirma a edição apenas para o horário específico selecionado. Chama `updateSpecificDose` do `SchedulesController` e exibe mensagens de sucesso ou erro.

**Entrada:** Nenhuma.  
**Retorno:** `void`

#### void _confirmEditAll()
Confirma a edição para todos os horários futuros do medicamento. Chama `_performActualUpdate` para atualizar o `ScheduledMedication` completo.

**Entrada:** Nenhuma.  
**Retorno:** `void`

#### Future<void> _performActualUpdate()
Atualiza o `ScheduledMedication` com os novos valores de dose, intervalo, observações e datas, aplicando alterações em todo o agendamento.

**Entrada:** Nenhuma.  
**Retorno:** `Future<void>`

#### Future<void> _selectTime()
Exibe o seletor de horário (`showTimePicker`) e atualiza `_selectedTime` com o valor selecionado.

**Entrada:** Nenhuma.  
**Retorno:** `Future<void>`

#### Future<void> _selectEndDate()
Exibe o seletor de data para a data de fim do tratamento e atualiza `_dataFim`.

**Entrada:** Nenhuma.  
**Retorno:** `Future<void>`

#### Widget _buildDoseAndTimeRow()
Renderiza os campos **Dose** e **Hora de Início** lado a lado, com validação da dose.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

#### Widget _buildTimePicker(String label, String value, VoidCallback onTap)
Renderiza um campo de seleção de horário com estilo customizado.

**Entrada:**  
- `label (String)`: Texto do label do campo.  
- `value (String)`: Valor exibido no campo.  
- `onTap (VoidCallback)`: Callback ao tocar no campo.  
**Retorno:** `Widget`

#### Widget _buildDurationSelector()
Renderiza os campos de **Data Início**, **Data Fim** e checkbox **Para Sempre**, considerando se a edição é única ou geral.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

#### Widget _buildObservationField()
Renderiza o campo de observações com contador de caracteres e validação de limite máximo.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

#### Widget _buildWarningBanner()
Exibe um banner de aviso quando o horário está marcado como edição única (`isEditedSingle`), informando que alterações não podem afetar intervalo ou duração.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

---

### UsageReportScreen

Tela responsável por exibir o relatório de uso e previsão de duração dos medicamentos cadastrados. Lista todos os medicamentos, calcula automaticamente os dias restantes de estoque e permite visualizar o histórico completo de movimentações (entradas e saídas). Também apresenta alertas visuais quando o estoque está baixo.

**Principais métodos e descrições**

#### Widget build(BuildContext context)
Constrói toda a interface da tela, incluindo lista de medicamentos, carregamento reativo via GetX e exibição de estado vazio quando não há registros.

Entrada:
* context (BuildContext): Contexto atual da aplicação.
Retorno: Widget

#### Widget _buildUsageCard(dynamic medication, double daysRemaining)
Cria o card individual de cada medicamento, exibindo nome, estoque atual, previsão de dias restantes e botão para visualização de histórico.

Entrada:
* medication (dynamic): Dados completos do medicamento.
* daysRemaining (double): Quantidade estimada de dias restantes de estoque.
Retorno: Widget

#### void _showHistoryModal(int medicationId)
Exibe um modal inferior apresentando todo o histórico de movimentações do medicamento selecionado, incluindo entradas e saídas, com data e quantidade.

Entrada:
* medicationId (int): ID do medicamento para buscar o histórico.
Retorno: void

---

### DosesReportScreen

Tela responsável por apresentar o relatório de doses tomadas, perdidas e totais em um intervalo de datas selecionado. Permite filtrar períodos rápidos, definir datas personalizadas e visualizar estatísticas detalhadas, aderência e lista agrupada por dia. Também utiliza o controlador para atualização dinâmica das informações exibidas.

**Principais métodos e descrições**

#### Widget build(BuildContext context)
Constrói toda a interface da tela, incluindo filtros, estatísticas, indicador de aderência e lista das doses agrupadas por dia.

Entrada:
* context (BuildContext): Contexto atual da aplicação.
Retorno: Widget

#### Widget _buildPeriodChip(String label, ReportPeriod period, ReportController controller)
Cria um chip de seleção usado para alterar rapidamente o período do relatório.

Entrada:
* label (String): Texto exibido no chip.
* period (ReportPeriod): Período representado pelo chip.
* controller (ReportController): Controlador usado para atualizar o período.
Retorno: Widget

#### Widget _buildDateButton(BuildContext context, String label, DateTime date, Function(DateTime) onDateSelected)
Cria um botão de seleção de data utilizando o seletor nativo do Flutter.

Entrada:
* context (BuildContext): Contexto atual.
* label (String): Texto exibido no botão.
* date (DateTime): Data atual selecionada.
* onDateSelected (Function(DateTime)): Função chamada ao escolher nova data.
Retorno: Widget

#### Widget _buildStatCard(String label, String value, IconData icon, Color color)
Constrói um card exibindo um valor estatístico do relatório, acompanhado de ícone e título.

Entrada:
* label (String): Nome da estatística.
* value (String): Valor calculado.
* icon (IconData): Ícone representativo.
* color (Color): Cor associada ao card.
Retorno: Widget

#### Widget _buildDateGroup(String date, List<ReportData> doses)
Agrupa e exibe todas as doses referentes a uma mesma data.

Entrada:
* date (String): Data agrupada.
* doses (List<ReportData>): Lista de doses referentes à data.
Retorno: Widget

#### Widget _buildDoseCard(ReportData dose)
Exibe um card completo contendo detalhes de uma dose específica, incluindo horário, imagem, quantidade, status e observações.

Entrada:
* dose (ReportData): Dados completos da dose exibida.
Retorno: Widget

#### IconData _getAdherenceIcon(double rate)
Define qual ícone melhor representa a taxa de aderência atual.

Entrada:
* rate (double): Taxa de aderência calculada.
Retorno: IconData

#### Color _getAdherenceColor(double rate)
Define a cor que representa visualmente o nível de aderência.

Entrada:
* rate (double): Taxa de aderência calculada.
Retorno: Color

#### List<Color> _getAdherenceGradient(double rate)
Retorna o gradiente utilizado no card de aderência, baseado na taxa atual.

Entrada:
* rate (double): Taxa de aderência calculada.
Retorno: List<Color>

#### String _getAdherenceMessage(double rate)
Retorna uma mensagem correspondente ao nível de aderência do usuário.

Entrada:
* rate (double): Taxa de aderência.
Retorno: String

---

### ScheduleListScreen
Lista todos os agendamentos ativos e concluídos.

**Funções:**
- Exibe lista com filtros e opções de edição/exclusão.
- Usa `ListView.builder` e `SchedulesController` para atualização em tempo real.

---

### AddMedicationScreen / _AddMedicationScreenState
Tela responsável por adicionar um novo medicamento ao sistema, permitindo definir nome, tipo, estoque, observações e imagem do medicamento.

**Principais métodos e descrições**

#### void initState()
Adiciona listener ao campo de observações para atualizar a contagem de caracteres em tempo real.

**Entrada:** Nenhuma.  
**Retorno:** `void`

#### void dispose()
Libera os controladores (`TextEditingController`) do formulário para evitar vazamentos de memória.

**Entrada:** Nenhuma.  
**Retorno:** `void`

#### Future<void> _pickImage(ImageSource source)
Abre o seletor de imagem (`ImagePicker`) a partir da câmera ou galeria, salva a imagem no diretório seguro do app e atualiza `_imageFile` e `_savedImagePath`.

**Entrada:**  
- `source (ImageSource)`: Fonte da imagem (câmera ou galeria).  
**Retorno:** `Future<void>`

#### void _showImageSourceActionSheet()
Exibe um modal (`BottomSheet`) permitindo que o usuário escolha entre abrir a galeria ou câmera para selecionar uma imagem.

**Entrada:** Nenhuma.  
**Retorno:** `void`

#### Future<void> _saveMedication()
Valida os campos do formulário e cria um objeto `Medication`. Chama `addNewMedication` do `MedicationController`. Mostra mensagens de sucesso ou erro e navega de acordo com `showMedicationListScreen`.

**Entrada:** Nenhuma.  
**Retorno:** `Future<void>`

#### Widget _buildImagePicker()
Renderiza o componente para adicionar ou exibir a foto do medicamento. Exibe ícone e instrução caso nenhuma imagem esteja selecionada.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

#### Widget _buildTypeAndStockFields()
Renderiza os campos **Tipo do Medicamento** (Dropdown) e **Estoque** (TextField) lado a lado com validação.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

#### Widget _buildObservationField()
Renderiza o campo de observações do medicamento com contador de caracteres e validação de limite máximo.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

#### Widget _buildTextField({required TextEditingController controller, required String label, required String hint, String? suffixText, TextInputType keyboardType, String? Function(String?)? validator})
Cria um `TextFormField` customizado com estilo consistente para os formulários do app.

**Entrada:**  
- `controller (TextEditingController)`: Controlador do campo.  
- `label (String)`: Label do campo.  
- `hint (String)`: Placeholder do campo.  
- `suffixText (String?)`: Texto opcional exibido à direita do campo.  
- `keyboardType (TextInputType)`: Tipo de teclado a ser exibido.  
- `validator (String? Function(String?)?)`: Função de validação do campo.  
**Retorno:** `Widget`

#### InputDecoration _inputDecoration({String? hint, String? suffixText})
Retorna um `InputDecoration` padrão com cores, bordas e preenchimento consistentes com o tema do app.

**Entrada:**  
- `hint (String?)`: Texto de dica para o campo.  
- `suffixText (String?)`: Texto opcional à direita do campo.  
**Retorno:** `InputDecoration`

---

### EditMedicationScreen / _EditMedicationScreenState

Tela responsável por editar um medicamento existente no sistema, permitindo alterar nome, tipo, estoque, observações e imagem do medicamento. Pode redirecionar para a lista de medicamentos após salvar alterações, dependendo do parâmetro `showMedicationListScreen`.

**Principais métodos e descrições**

#### void initState()

Preenche os campos do formulário com os dados existentes do medicamento, carrega a imagem caso exista e adiciona listener ao campo de observações para atualizar a contagem de caracteres em tempo real.

**Entrada:** Nenhuma.
**Retorno:** `void`

#### void dispose()

Libera os controladores (`TextEditingController`) do formulário para evitar vazamentos de memória.

**Entrada:** Nenhuma.
**Retorno:** `void`

#### Future<void> _pickImage(ImageSource source)

Abre o seletor de imagem (`ImagePicker`) a partir da câmera ou galeria, copia a imagem para o diretório seguro do app e atualiza `_imageFile` e `_savedImagePath`.

**Entrada:**

* `source (ImageSource)`: Fonte da imagem (câmera ou galeria).
  **Retorno:** `Future<void>`

#### void _showImageSourceActionSheet()

Exibe um modal (`BottomSheet`) permitindo que o usuário escolha entre abrir a galeria, câmera ou remover a imagem existente.

**Entrada:** Nenhuma.
**Retorno:** `void`

#### Future<void> _updateMedication()

Valida os campos do formulário e atualiza o objeto `Medication` com os novos valores. Chama `updateMedication` do `MedicationController`, exibe mensagens de sucesso ou erro e navega de acordo com `showMedicationListScreen`.

**Entrada:** Nenhuma.
**Retorno:** `Future<void>`

#### Widget _buildImagePicker()

Renderiza o componente para adicionar, exibir ou remover a foto do medicamento. Exibe ícone e instrução caso nenhuma imagem esteja selecionada.

**Entrada:** Nenhuma.
**Retorno:** `Widget`

#### Widget _buildTypeAndStockFields()

Renderiza os campos **Tipo do Medicamento** (Dropdown) e **Estoque** (TextField) lado a lado com validação.

**Entrada:** Nenhuma.
**Retorno:** `Widget`

#### Widget _buildObservationField()

Renderiza o campo de observações do medicamento com contador de caracteres e validação de limite máximo de 250 caracteres.

**Entrada:** Nenhuma.
**Retorno:** `Widget`

#### Widget _buildTextField({required TextEditingController controller, required String label, required String hint, String? suffixText, TextInputType keyboardType, String? Function(String?)? validator})

Cria um `TextFormField` customizado com estilo consistente para os formulários do app.

**Entrada:**

* `controller (TextEditingController)`: Controlador do campo.
* `label (String)`: Label do campo.
* `hint (String)`: Placeholder do campo.
* `suffixText (String?)`: Texto opcional exibido à direita do campo.
* `keyboardType (TextInputType)`: Tipo de teclado a ser exibido.
* `validator (String? Function(String?)?)`: Função de validação do campo.
  **Retorno:** `Widget`

#### InputDecoration _inputDecoration({String? hint, String? suffixText})

Retorna um `InputDecoration` padrão com cores, bordas e preenchimento consistentes com o tema do app.

**Entrada:**

* `hint (String?)`: Texto de dica para o campo.
* `suffixText (String?)`: Texto opcional à direita do campo.
  **Retorno:** `InputDecoration`

---

### MedicationListScreen

Tela responsável por exibir a lista de medicamentos cadastrados no sistema. Permite pesquisar, adicionar, editar e excluir medicamentos, além de acessar ações rápidas para agendamentos e reposições.

**Principais métodos e descrições**

#### Widget build(BuildContext context)

Constrói a tela principal, incluindo AppBar (opcional), campo de pesquisa, lista de medicamentos agrupados por letra inicial, e FloatingActionButton com ações rápidas.

**Entrada:** `BuildContext context`
**Retorno:** `Widget`

#### Widget _buildMedicationGroup(String letter, List<Medication> medications)

Renderiza um grupo de medicamentos agrupados pela primeira letra do nome, com header e lista de itens.

**Entrada:**

* `letter (String)`: Letra inicial do grupo.
* `medications (List<Medication>)`: Lista de medicamentos pertencentes ao grupo.
  **Retorno:** `Widget`

#### Widget _buildMedicationItemCard(Medication medication)

Renderiza o card individual de cada medicamento, exibindo imagem ou ícone, nome, estoque, observações e opções de editar ou excluir.

**Entrada:**

* `medication (Medication)`: Objeto medicamento a ser exibido.
  **Retorno:** `Widget`

#### IconData _getMedicationIcon(MedicationType type)

Retorna o ícone padrão para o tipo de medicamento caso não haja imagem.

**Entrada:**

* `type (MedicationType)`: Tipo do medicamento.
  **Retorno:** `IconData`

#### void _clearSearch()

Limpa o campo de pesquisa e reinicia a lista de medicamentos exibida.

**Entrada:** Nenhuma.
**Retorno:** `void`

#### void _confirmDelete(Medication medication)

Exibe um diálogo de confirmação para excluir um medicamento e lida com diferentes resultados de exclusão, exibindo mensagens apropriadas.

**Entrada:**

* `medication (Medication)`: Objeto medicamento a ser excluído.
  **Retorno:** `void`

---

### AddProfileScreen / _AddProfileScreenState

Tela responsável por criar um novo perfil de usuário no aplicativo, permitindo definir nome, data de nascimento, gênero, foto, mensagem de compartilhamento e marcar o perfil como padrão.

**Principais métodos e descrições**

#### void dispose()

Libera os controladores (`TextEditingController`) utilizados no formulário para evitar vazamentos de memória.

**Entrada:** Nenhuma.
**Retorno:** `void`

#### Widget build(BuildContext context)

Constrói a interface da tela incluindo AppBar, formulário com foto do perfil, campos (nome, data de nascimento, gênero, mensagem de compartilhamento), botões de ação e integração com o `ProfileController` via `Get.find()`.

**Entrada:**

* `context (BuildContext)`: Contexto atual do widget.
  **Retorno:** `Widget`

#### Widget _buildPhotoSection(ProfileController controller)

Renderiza a seção de foto do perfil com `ProfileImageWidget` e botão para adicionar/alterar a imagem. Abre o modal de seleção de imagem ao tocar.

**Entrada:**

* `controller (ProfileController)`: Instância do controller de perfis obtida via `Get.find()`.
  **Retorno:** `Widget`

#### Widget _buildFormFields()

Renderiza os campos do formulário: Nome (obrigatório), Data de Nascimento (opcional), Switch de Perfil Padrão, Gênero (Dropdown), Mensagem de Compartilhamento (obrigatória) e botões de inserção de variáveis para a mensagem.

**Entrada:** Nenhuma.
**Retorno:** `Widget`

#### void _inserirVariavel(String variavel)

Insere uma variável (placeholder) na posição atual do cursor dentro do campo de mensagem de compartilhamento, preservando a seleção do texto e posicionando o cursor após a variável inserida.

**Entrada:**

* `variavel (String)`: Texto da variável a ser inserida.
  **Retorno:** `void`

#### Widget _buildActionButtons(ProfileController controller)

Renderiza os botões de ação para salvar o perfil e cancelar. O botão de salvar é reativo ao estado `isLoading` do controller e exibe um `CircularProgressIndicator` quando em carregamento.

**Entrada:**

* `controller (ProfileController)`: Instância do controller de perfis.
  **Retorno:** `Widget`

#### Future<void> _selectImage(ProfileController controller)

Exibe um `ModalBottomSheet` com opções para escolher imagem da galeria ou câmera. Chama `_pickImage` conforme a escolha.

**Entrada:**

* `controller (ProfileController)`: Instância do controller de perfis (não obrigatório para a lógica de seleção, mas passado para consistência com a UI).
  **Retorno:** `Future<void>`

#### Future<void> _pickImage(ImageSource source)

Abre o `ImagePicker` para selecionar imagem da câmera ou galeria, comprime e redimensiona a imagem, copia o arquivo para o diretório seguro do app e atualiza `_imagePath` com o caminho salvo.

**Entrada:**

* `source (ImageSource)`: Fonte da imagem (câmera ou galeria).
  **Retorno:** `Future<void>`

#### Future<void> _selectDate()

Abre um `showDatePicker` configurado para o locale pt-BR para selecionar a data de nascimento. Valida limites (1900 até hoje) e atualiza `_dataNascimento` com a data escolhida.

**Entrada:** Nenhuma.
**Retorno:** `Future<void>`

#### Future<void> _saveProfile(ProfileController controller)

Valida o formulário, converte a data de nascimento para ISO se presente, cria um objeto `Profile` com os dados preenchidos (`nome`, `dataNascimento`, `genero`, `caminhoImagem`, `perfilPadrao`, `mensagemCompartilhar`) e chama `controller.createProfile(profile)`. Se a criação for bem-sucedida, fecha a tela atual com `Get.back()`.

**Entrada:**

* `controller (ProfileController)`: Instância do controller responsável por criar o perfil.
  **Retorno:** `Future<void>`

---

**Campos/variáveis de estado importantes**

* `_formKey (GlobalKey<FormState>)`: Chave do formulário para validação.
* `_nomeController (TextEditingController)`: Controlador do campo Nome.
* `_mensagemCompartilharController (TextEditingController)`: Controlador do campo Mensagem de Compartilhamento, inicializado com `defaultMessageTemplate`.
* `_dataNascimento (DateTime?)`: Data de nascimento selecionada (opcional).
* `_selectedGenero (String?)`: Gênero selecionado (opcional).
* `_imagePath (String?)`: Caminho local da imagem do perfil salva.
* `_perfilPadrao (bool)`: Indica se o perfil será definido como padrão.
* `_generos (List<String>)`: Lista de opções de gênero (`['Masculino', 'Feminino', 'Outro']`).

---

**Validações e comportamentos relevantes**

* Nome: obrigatório, mínimo de 2 caracteres.
* Data de Nascimento: opcional, não pode ser uma data futura.
* Gênero: opcional (select).
* Mensagem de Compartilhamento: obrigatória (não pode ficar vazia).
* Seleção de imagem: imagem é salva no diretório de documentos do app com compressão/limite de largura.
* Ao salvar, a data é convertida para ISO (`toIso8601String`) quando presente.

---

**Observações de implementação**

* Usa `Get` para navegação e acesso ao `ProfileController`.
* `ProfileImageWidget` é utilizado para exibir/editar a foto do perfil.
* `WidgetsDefault` provê helpers reutilizáveis para construção de campos (text, date, etc.).
* `variaveis` contém placeholders que podem ser inseridos na mensagem de compartilhamento via `ActionChip`.

---

**Retornos/respostas de métodos externos esperadas**

* `controller.createProfile(profile)` deve retornar um `bool` indicando sucesso (`true`) ou falha (`false`).
* `WidgetsDefault.buildTextField` / `buildDateField` devem seguir as convenções de validação e receber `validator` quando necessário.

---

### EditProfileScreen / _EditProfileScreenState
Tela para editar perfis existentes.

**Funções:**
- Exibe dados atuais e permite alterações.
- Atualiza via `ProfileController`.

---

### ProfileListScreen

Tela responsável por **listar e gerenciar os perfis de usuário** do aplicativo.  
Permite visualizar o perfil atual, alternar entre perfis existentes, criar novos, editar ou excluir perfis.  
É acessível via **GetX** e utiliza o `ProfileController` para controle de estado reativo.


**Principais métodos e descrições**

#### Widget build(BuildContext context)

Constrói toda a interface da tela, incluindo a AppBar, o corpo com o cabeçalho e a lista de perfis, além do botão flutuante para adicionar novos perfis.  
Utiliza `Obx` para atualizar automaticamente a interface sempre que os dados do controlador (`ProfileController`) mudam.

**Entrada:**
- `context (BuildContext)`: Contexto atual da árvore de widgets.

**Retorno:** `Widget`


#### Widget _buildCurrentProfileHeader(ProfileController controller)

Renderiza o **cabeçalho da tela**, mostrando o perfil atualmente selecionado.  
Exibe nome, idade e imagem do perfil ativo, ou uma mensagem caso nenhum perfil esteja selecionado.  
Inclui também ícone de confirmação para o perfil atual.

**Entrada:**
- `controller (ProfileController)`: Controlador responsável por gerenciar o perfil ativo.

**Retorno:** `Widget`


#### Widget _buildProfilesList(ProfileController controller)

Gera a **lista de todos os perfis** cadastrados no sistema.  
Caso não existam perfis, exibe o estado vazio (`_buildEmptyState()`).  
Utiliza `ListView.separated` para renderizar cada item com espaçamento uniforme.

**Entrada:**
- `controller (ProfileController)`: Controlador responsável por prover a lista de perfis.

**Retorno:** `Widget`


#### Widget _buildProfileCard(dynamic profile, bool isCurrentProfile, ProfileController controller)

Cria um **cartão individual de perfil**, exibindo nome, idade, imagem e status (atual ou padrão).  
Inclui menu de opções (`PopupMenuButton`) para **selecionar**, **editar** ou **excluir** perfis, com restrições quando há apenas um perfil.

**Entrada:**
- `profile (dynamic)`: Objeto representando o perfil.
- `isCurrentProfile (bool)`: Indica se o perfil exibido é o atualmente ativo.
- `controller (ProfileController)`: Controlador usado para manipular seleção e exclusão.

**Retorno:** `Widget`


#### Widget _buildEmptyState()

Renderiza a tela exibida quando **não há perfis cadastrados**.  
Inclui ícone ilustrativo, mensagem explicativa e botão para criar o primeiro perfil.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

---

### HealthDataDetailScreen

Tela responsável por exibir **detalhes de dados de saúde** de um tipo específico (`HealthDataType`).  
Apresenta um gráfico de linha com os últimos registros, lista histórica dos dados e permite **editar ou excluir** cada registro individualmente.  
Utiliza **GetX** para controle de estado e reatividade através do `HealthDataController`.

**Principais métodos e descrições**

#### Widget build(BuildContext context)

Constrói a interface principal da tela, incluindo AppBar, gráfico de linha com últimos registros, cabeçalho de histórico e lista de registros.  
Filtra os dados pelo `dataType` fornecido e ordena do mais recente para o mais antigo.  

**Entrada:**
- `context (BuildContext)`: Contexto atual da árvore de widgets.

**Retorno:** `Widget`

#### Widget _buildLineChart(List<HealthData> data)

Renderiza o **gráfico de linha** usando `LineChart`.  
Mostra os últimos 30 registros do tipo de dado selecionado. Para `pressaoArterial`, exibe também a linha diastólica.  
Caso haja menos de 2 pontos de dados, exibe uma mensagem de dados insuficientes.

**Entrada:**
- `data (List<HealthData>)`: Lista de registros de saúde filtrados pelo tipo.

**Retorno:** `Widget`

#### LineChartBarData _createLineBar(List<FlSpot> spots, Color color)

Cria e configura uma **linha do gráfico** (`LineChartBarData`) com cor, espessura, curvas e área preenchida abaixo da linha.

**Entrada:**
- `spots (List<FlSpot>)`: Pontos que formarão a linha.
- `color (Color)`: Cor da linha e da área abaixo dela.

**Retorno:** `LineChartBarData`

#### Widget leftTitleWidgets(double value, TitleMeta meta)

Renderiza os **rótulos do eixo Y** do gráfico, convertendo valores para inteiro e aplicando estilo consistente com o tema.

**Entrada:**
- `value (double)`: Valor do eixo Y a ser exibido.
- `meta (TitleMeta)`: Meta informações fornecidas pelo gráfico.

**Retorno:** `Widget`

#### Widget _buildHealthDataItem(HealthData data, BuildContext context)

Renderiza cada item da **lista de registros de saúde**, exibindo valor, data e opções de menu (`PopupMenuButton`) para editar ou excluir o registro.

**Entrada:**
- `data (HealthData)`: Objeto com os dados do registro.
- `context (BuildContext)`: Contexto atual da árvore de widgets.

**Retorno:** `Widget`

#### void _showDeleteDialog(HealthData data, BuildContext context)

Exibe um **diálogo de confirmação** antes de excluir um registro.  
Chama `deleteHealthData` do `HealthDataController` se o usuário confirmar a exclusão.

**Entrada:**
- `data (HealthData)`: Registro de saúde a ser excluído.
- `context (BuildContext)`: Contexto atual da árvore de widgets.

**Retorno:** `void`

**Comportamentos adicionais:**
- O botão de voltar (`IconButton`) retorna à tela anterior via `Get.back()`.
- O gráfico exibe tooltip ao tocar nos pontos, mostrando valor e data do registro.
- A lista histórica mostra até todos os registros do tipo, permitindo edição e exclusão individuais.
- Cores, fontes e estilos seguem o tema do aplicativo (`textColor`, `primaryColor`, `scaffoldBackgroundColor`).

---

### AddHealthDataScreen / _AddHealthDataScreenState

Tela responsável por **adicionar novos registros de dados de saúde** para o perfil ativo.  
Permite selecionar o tipo de dado, informar valores, data e hora da medição, adicionar observações e salvar no sistema.  
Suporta diferentes tipos de dados, incluindo **pressão arterial**, que possui campos sistólica e diastólica separados.

**Principais métodos e descrições**

#### Widget build(BuildContext context)

Constrói a interface principal da tela, incluindo AppBar, formulário com campos dinâmicos e botão de salvar.  
Exibe os campos corretos dependendo do tipo de dado selecionado e utiliza `SingleChildScrollView` para compatibilidade com telas menores.

**Entrada:**
- `context (BuildContext)`: Contexto atual da árvore de widgets.

**Retorno:** `Widget`

#### Widget _buildTypeSelector()

Renderiza o **seletor de tipo de dado** (`DropdownButtonFormField`).  
Ao alterar o tipo, limpa os campos de valor correspondentes.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

#### Widget _buildValueInputs()

Renderiza os **campos de entrada de valor** dependendo do tipo selecionado:  
- Para **pressão arterial**, exibe campos para sistólica e diastólica.  
- Para outros tipos, exibe um único campo com unidade e ícone apropriado.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

#### Widget _buildDateTimeSelector()

Renderiza os campos de **data e hora** da medição.  
Permite escolher data via `showDatePicker` e hora via `showTimePicker`.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

#### Widget _buildObservationField()

Renderiza o campo de **observações opcionais** com limite de 200 caracteres.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

#### Widget _buildSaveButton()

Renderiza o **botão de salvar** com feedback visual de carregamento (`_isLoading`).  
Chama `_saveHealthData` ao ser pressionado.

**Entrada:** Nenhuma.  
**Retorno:** `Widget`

#### IconData _getIconForType(HealthDataType type)

Retorna o **ícone apropriado** para cada tipo de dado de saúde.

**Entrada:**
- `type (HealthDataType)`: Tipo de dado selecionado.

**Retorno:** `IconData`

#### Future<void> _selectDate()

Abre um **seletor de data** (`showDatePicker`) e atualiza `_selectedDate` com a data escolhida.

**Entrada:** Nenhuma.  
**Retorno:** `Future<void>`

#### Future<void> _selectTime()

Abre um **seletor de hora** (`showTimePicker`) e atualiza `_selectedTime` com a hora escolhida.

**Entrada:** Nenhuma.  
**Retorno:** `Future<void>`

#### Future<void> _saveHealthData()

Valida o formulário, cria um objeto `HealthData` com os valores informados e chama `addHealthData` do `HealthDataController`.  
Exibe mensagens de sucesso ou erro usando `ToastService`.  
Suporta campos específicos para pressão arterial e outros tipos de dados.

**Entrada:** Nenhuma.  
**Retorno:** `Future<void>`

#### void dispose()

Libera todos os controladores de texto (`TextEditingController`) para evitar vazamento de memória.

**Entrada:** Nenhuma.  
**Retorno:** `void`

**Comportamentos adicionais:**
- O botão de voltar (`IconButton`) retorna à tela anterior via `Get.back()`.
- Todos os campos seguem estilo consistente com o tema do app (`textColor`, `primaryColor`, `surfaceColor`).
- O formulário valida entradas numéricas e campos obrigatórios.
- Campos de data e hora inicializam com valores atuais (`DateTime.now()`, `TimeOfDay.now()`).

---

### EditHealthDataScreen / _EditHealthDataScreenState

Tela responsável por **editar um registro existente de dados de saúde**.  
Permite atualizar valores, data, hora e observações de um registro selecionado. Suporta todos os tipos de dados, incluindo **pressão arterial** com campos sistólica e diastólica.

**Principais métodos e descrições**

#### Widget build(BuildContext context)

Constrói a interface principal da tela, incluindo AppBar, formulário com campos preenchidos com os dados atuais e botão de salvar alterações.  
Exibe campos corretos dependendo do tipo de dado selecionado e usa `SingleChildScrollView` para compatibilidade com telas menores.

**Entrada:**
- `context (BuildContext)`: Contexto atual da árvore de widgets.

**Retorno:** `Widget`

#### void _initializeData()

Inicializa os controladores e variáveis de estado com os valores do `HealthData` passado.  
Configura:
- Tipo de dado selecionado (`_selectedType`)
- Data e hora do registro
- Valores dos campos (sistólica, diastólica ou único valor)
- Observações

**Entrada:** Nenhuma  
**Retorno:** `void`

#### Widget _buildTypeInfo()

Exibe um **resumo do tipo de dado** selecionado, com ícone e label.  
Este campo é apenas informativo e não é editável.

**Entrada:** Nenhuma  
**Retorno:** `Widget`

#### Widget _buildValueInputs()

Renderiza os **campos de valor** para edição.  
- Para **pressão arterial**, exibe campos sistólica e diastólica.  
- Para outros tipos, exibe um único campo com unidade e ícone.

**Entrada:** Nenhuma  
**Retorno:** `Widget`

#### Widget _buildDateTimeSelector()

Renderiza os campos de **data e hora** da medição, permitindo alteração via `showDatePicker` e `showTimePicker`.

**Entrada:** Nenhuma  
**Retorno:** `Widget`

#### Widget _buildObservationField()

Renderiza o campo de **observações opcionais** com limite de 200 caracteres.

**Entrada:** Nenhuma  
**Retorno:** `Widget`

#### Widget _buildSaveButton()

Renderiza o **botão de salvar alterações** com feedback visual de carregamento (`_isLoading`).  
Chama `_updateHealthData` ao ser pressionado.

**Entrada:** Nenhuma  
**Retorno:** `Widget`

#### IconData _getIconForType(HealthDataType type)

Retorna o **ícone apropriado** para cada tipo de dado de saúde.

**Entrada:**
- `type (HealthDataType)`: Tipo de dado selecionado

**Retorno:** `IconData`

#### Future<void> _selectDate()

Abre um **seletor de data** (`showDatePicker`) e atualiza `_selectedDate` com a data escolhida.

**Entrada:** Nenhuma  
**Retorno:** `Future<void>`

#### Future<void> _selectTime()

Abre um **seletor de hora** (`showTimePicker`) e atualiza `_selectedTime` com a hora escolhida.

**Entrada:** Nenhuma  
**Retorno:** `Future<void>`

#### Future<void> _updateHealthData()

Valida o formulário, atualiza o objeto `HealthData` com os valores informados e chama `updateHealthData` do `HealthDataController`.  
Exibe mensagens de sucesso ou erro usando `ToastService`.  
Suporta campos específicos para **pressão arterial** e outros tipos de dados.

**Entrada:** Nenhuma  
**Retorno:** `Future<void>`

#### void dispose()

Libera todos os controladores de texto (`TextEditingController`) para evitar vazamento de memória.

**Entrada:** Nenhuma  
**Retorno:** `void`

**Comportamentos adicionais:**
- Botão de voltar (`IconButton`) retorna à tela anterior via `Get.back()`.
- Campos de formulário iniciam preenchidos com os dados existentes do registro.
- O formulário valida entradas numéricas e campos obrigatórios.
- Campos de data e hora inicializam com valores do registro original.
- Todos os campos seguem o estilo do app (`textColor`, `primaryColor`, `surfaceColor`).

---

### HealthDataDashboardScreen

Tela principal de **dashboard de saúde**, exibindo um resumo dos registros de dados de saúde do usuário.  
Permite visualizar os últimos valores de cada tipo de dado, gráficos de evolução e navegar para detalhes ou adicionar novos registros.

**Herança:** `GetView<HealthDataController>`

#### Widget build(BuildContext context)

Constrói a interface principal da tela.  
- Chama `controller.loadHealthData()` após a construção da tela para garantir que os dados sejam carregados.
- Exibe:
  - Um `AppBar` com título, botão de voltar e estilo transparente.
  - Corpo (`body`) que reage às mudanças no `controller.healthDataList` usando `Obx`.
  - Um `FloatingActionButton` para adicionar um novo registro.

**Entrada:**
- `context (BuildContext)`: Contexto atual da árvore de widgets.

**Retorno:** `Widget`

#### Widget _buildDashboardBody()

Constrói a lista de **cards de cada tipo de dado de saúde**.  
- Para cada `HealthDataType`, filtra os registros correspondentes e ordena do mais recente para o mais antigo.
- Chama `_buildHealthCategoryCard` para renderizar cada card.

**Entrada:** Nenhuma  
**Retorno:** `Widget`

#### Widget _buildHealthCategoryCard(HealthDataType type, List<HealthData> data)

Renderiza um **card resumido de um tipo de dado de saúde**.  
- Mostra o último valor registrado e data/hora do registro.
- Se houver dados, exibe também um gráfico de evolução (sparkline) com os últimos 7 registros.
- Se não houver dados, exibe mensagem de estado vazio e instrução para adicionar o primeiro registro.
- Ao tocar no card:
  - Se houver dados, navega para `HealthDataDetailScreen`.
  - Se não houver dados, navega para `AddHealthDataScreen`.

**Entrada:**
- `type (HealthDataType)`: Tipo de dado a ser exibido.
- `data (List<HealthData>)`: Lista de registros do tipo.

**Retorno:** `Widget`

#### Widget _buildSparklineChart(List<HealthData> data)

Gera um **gráfico de linha simples** usando `fl_chart` para mostrar a evolução dos últimos 7 registros.  
- Para pressão arterial, utiliza o valor sistólico.
- Para outros tipos, utiliza o valor único do registro.
- Retorna `SizedBox.shrink()` se houver menos de 2 pontos para o gráfico.

**Entrada:**
- `data (List<HealthData>)`: Lista de registros para o gráfico.

**Retorno:** `Widget`

#### IconData _getIconForType(HealthDataType type)

Retorna o **ícone apropriado** para cada tipo de dado de saúde.

**Entrada:**
- `type (HealthDataType)`: Tipo de dado a ser exibido.

**Retorno:** `IconData`

#### Widget _buildEmptyState()

Exibe um **estado vazio** quando não há registros de saúde.  
- Mostra ícone, mensagem explicativa e botão para adicionar o primeiro registro.

**Entrada:** Nenhuma  
**Retorno:** `Widget`


---

### AddEditAnnotationScreen / _AddEditAnnotationScreenState

Tela responsável por adicionar ou editar uma anotação do usuário no sistema. Permite criar uma nova anotação ou editar uma existente, validando o conteúdo e salvando através do AnnotationController. Após salvar, exibe mensagens de sucesso ou erro usando o ToastService.

**Principais métodos e descrições**

#### void initState()
Preenche o campo de texto com a anotação existente caso a tela esteja em modo edição.

**Entrada:** Nenhuma.  
**Retorno:** void

#### void dispose()
Libera o controlador de texto (_textController) para evitar vazamentos de memória.

**Entrada:** Nenhuma.  
**Retorno:** void

#### Future<void> _saveAnnotation()
Valida o formulário e adiciona ou atualiza a anotação dependendo do modo (_isEditing). Mostra feedback ao usuário com mensagens de sucesso ou erro.

**Entrada:** Nenhuma.  
**Retorno:** Future<void

#### Widget build(BuildContext context)
Constrói a interface da tela, incluindo AppBar com título e botão de salvar, e o campo de texto para a anotação dentro de um formulário com validação.

**Entrada:** * context (BuildContext): Contexto atual da tela.  
**Retorno:** Widget

#### TextFormField _textController
Campo de texto expansível para digitar a anotação, com validação para não permitir valor vazio e estilo consistente com o tema do app.

**Entrada:** Controlador de texto (_textController).  
**Retorno:** Widget

---

### AnnotationsListScreen / _AnnotationsListScreenState

Tela responsável por exibir a lista de anotações do usuário, permitindo filtrar por datas, criar novas anotações e editar ou excluir as existentes. Utiliza o AnnotationController para gerenciar os dados e ToastService para exibir feedbacks ao usuário.

**Principais métodos e descrições**

#### void initState()
Define o período inicial de filtro de datas e carrega as anotações aplicando o filtro padrão (mês atual).

**Entrada:** Nenhuma.  
**Retorno:** void

#### void _applyDateFilterPreset(DateFilterPreset preset)
Aplica um filtro de datas pré-definido (hoje, mês atual, últimos 3/6 meses ou ano atual), atualiza o estado e notifica o controller para filtrar as anotações.

**Entrada:** * preset (DateFilterPreset): Preset de filtro de datas a ser aplicado.  
**Retorno:** void

#### Future<void> _pickDate({required bool isStartDate})
Abre o seletor de data (DatePicker) para selecionar data inicial ou final do filtro. Ajusta as datas para manter a consistência e atualiza o controller.

**Entrada:** * isStartDate (bool): Define se o seletor é para a data inicial ou final.  
**Retorno:** Future<void>

#### Widget build(BuildContext context)
Constrói a interface da tela, incluindo AppBar, filtros de datas, lista de anotações, estado vazio e botão flutuante para criar nova anotação.

**Entrada:** * context (BuildContext): Contexto atual da tela.  
**Retorno:** Widget

#### Widget _buildPresetFilters()
Renderiza os filtros de datas pré-definidos como ChoiceChips horizontais para seleção rápida.

**Entrada:** Nenhuma.  
**Retorno:** Widget

#### Widget _buildPresetChip(String label, DateFilterPreset preset)
Renderiza um ChoiceChip individual para um filtro de data preset, mostrando se está selecionado ou não.

**Entrada:** * label (String): Texto exibido no chip.  
* preset (DateFilterPreset): Preset de filtro associado ao chip.  
**Retorno:** Widget

#### Widget _buildDateFilterSelectors()
Renderiza os botões de seleção manual de data de início e fim, permitindo ao usuário escolher datas específicas.

**Entrada:** Nenhuma.  
**Retorno:** Widget

#### Widget _buildDateButton({required String label, required DateTime? date, required VoidCallback onPressed})
Cria um botão estilizado que exibe uma data e abre o DatePicker ao ser pressionado.

**Entrada:** * label (String): Texto do botão.  
* date (DateTime?): Data a ser exibida.  
* onPressed (VoidCallback): Função chamada ao pressionar o botão.  
**Retorno:** Widget

#### Widget _buildAnnotationCard(Annotation annotation, AnnotationController controller, BuildContext context)
Renderiza um card individual para cada anotação, mostrando texto, data de criação e opção de excluir. Ao tocar, abre a tela de edição da anotação.

**Entrada:** * annotation (Annotation): Objeto de anotação a ser exibido.  
* controller (AnnotationController): Controller responsável pelas operações da anotação.  
* context (BuildContext): Contexto atual da tela.  
**Retorno:** Widget

#### void _showDeleteDialog(Annotation annotation, AnnotationController controller, BuildContext context)
Exibe um diálogo de confirmação para excluir a anotação, chamando o controller e mostrando feedback via ToastService.

**Entrada:** * annotation (Annotation): Anotação a ser excluída.  
* controller (AnnotationController): Controller responsável pela exclusão.  
* context (BuildContext): Contexto atual da tela.  
**Retorno:** void

#### Widget _buildEmptyState()
Renderiza a interface para o estado vazio da lista de anotações, exibindo ícone, título e instruções.

**Entrada:** Nenhuma.  
**Retorno:** Widget

---

### NotificationListScreen

Tela responsável por exibir a lista de notificações do usuário, permitindo marcar como lidas, não lidas ou excluir notificações individuais ou todas de uma vez. Utiliza o NotificationController para gerenciar os dados e ToastService para exibir feedbacks ao usuário.

**Principais métodos e descrições**

#### Widget build(BuildContext context)
Constrói a interface da tela, incluindo AppBar com ações, lista de notificações com RefreshIndicator e estado de carregamento ou vazio.

**Entrada:** * context (BuildContext): Contexto atual da tela.  
**Retorno:** Widget

#### Widget _buildEmptyState()
Renderiza a interface de estado vazio, exibindo ícone, título e mensagem quando não há notificações.

**Entrada:** Nenhuma.  
**Retorno:** Widget

#### Widget _buildNotificationCard(NotificationModel notification, NotificationController controller)
Renderiza um card individual para cada notificação, mostrando título, mensagem, data e status de leitura. Permite interações como marcar como lida/não lida e abrir menu de opções.

**Entrada:** * notification (NotificationModel): Objeto de notificação a ser exibido.  
* controller (NotificationController): Controller responsável pelas operações da notificação.  
**Retorno:** Widget

#### void _handleMenuAction(String action, NotificationModel notification, NotificationController controller)
Gerencia as ações do menu popup da notificação, permitindo marcar como lida, não lida ou excluir.

**Entrada:** * action (String): Ação selecionada no menu.  
* notification (NotificationModel): Notificação alvo da ação.  
* controller (NotificationController): Controller responsável pelas operações da notificação.  
**Retorno:** void

#### void _showDeleteDialog(NotificationModel notification, NotificationController controller)
Exibe um diálogo de confirmação para excluir a notificação, chamando o controller e mostrando feedback via ToastService.

**Entrada:** * notification (NotificationModel): Notificação a ser excluída.  
* controller (NotificationController): Controller responsável pela exclusão.  
**Retorno:** void

#### void _showMarkAllAsReadDialog(BuildContext context, NotificationController controller)
Exibe um diálogo de confirmação para marcar todas as notificações como lidas, atualizando o estado e mostrando feedback via ToastService.

**Entrada:** * context (BuildContext): Contexto atual da tela.  
* controller (NotificationController): Controller responsável pela ação.  
**Retorno:** void

#### void _showCleanOldDialog(BuildContext context, NotificationController controller)
Exibe um diálogo de confirmação para limpar todas as notificações, chamando o controller para realizar a ação.

**Entrada:** * context (BuildContext): Contexto atual da tela.  
* controller (NotificationController): Controller responsável pela ação.  
**Retorno:** void

---

### SettingsScreen / _SettingsScreenState

Tela de configurações do aplicativo, permitindo ao usuário gerenciar notificações, aparência (tema) e informações sobre o app, como a versão atual. Utiliza SettingsController e ThemeController para gerenciar os estados e ToastService para feedbacks.

**Principais métodos e descrições**

#### Widget build(BuildContext context)
Constrói a interface principal da tela, incluindo AppBar, seções de notificações, aparência e sobre, com cards e opções interativas.

**Entrada:** * context (BuildContext): Contexto atual da tela.  
**Retorno:** Widget

#### Future<void> _loadVersionInfo()
Carrega a versão atual do aplicativo usando PackageInfo e atualiza a interface.

**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### Widget _buildSettingsRow({required IconData icon, required String title, String? subtitle, required Widget trailing, VoidCallback? onTap})
Constrói uma linha de configuração personalizada com ícone, título, subtítulo opcional e widget final (Switch, Dropdown, etc.). Permite ação ao tocar.

**Entrada:**  
* icon (IconData): Ícone da linha.  
* title (String): Título da configuração.  
* subtitle (String?): Subtítulo opcional.  
* trailing (Widget): Widget final (obrigatório).  
* onTap (VoidCallback?): Ação ao tocar na linha.  
**Retorno:** Widget

#### Widget _buildNotificationsCard()
Constrói o card de notificações, permitindo habilitar/desabilitar notificações, configurar som, tempo antes/depois e enviar notificação de teste.

**Entrada:** Nenhuma.  
**Retorno:** Widget

#### void _testNotification()
Envia uma notificação de teste usando NotificationService e exibe feedback via ToastService.

**Entrada:** Nenhuma.  
**Retorno:** void

#### Widget _buildSectionHeader(String title)
Cria um cabeçalho de seção estilizado para agrupar opções de configuração.

**Entrada:** * title (String): Título da seção.  
**Retorno:** Widget

#### Widget _buildSettingsTile({required IconData icon, required String title, String? subtitle, Widget? trailing, VoidCallback? onTap})
Constrói uma linha de configuração padrão usando ListTile, exibindo ícone, título, subtítulo opcional e ação ao tocar.

**Entrada:**  
* icon (IconData): Ícone da configuração.  
* title (String): Título da configuração.  
* subtitle (String?): Subtítulo opcional.  
* trailing (Widget?): Widget final opcional.  
* onTap (VoidCallback?): Ação ao tocar na linha.  
**Retorno:** Widget

#### Future<void> _pickSound()
Abre a interface de seleção de som de notificação. No Android, navega para SoundSelectionScreen; no iOS, mostra diálogo de opções padrão ou silencioso. Atualiza o SettingsController com a seleção.

**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### Widget _buildThemeOption(AppThemeMode mode, bool isSelected, VoidCallback onTap)
Constrói uma opção de tema para seleção (claro, escuro ou sistema), exibindo ícone, nome, descrição e seleção atual.

**Entrada:**  
* mode (AppThemeMode): Modo de tema.  
* isSelected (bool): Indica se está selecionado.  
* onTap (VoidCallback): Ação ao selecionar.  
**Retorno:** Widget

#### String _getThemeDisplayName(AppThemeMode mode)
Retorna o nome de exibição de cada modo de tema.

**Entrada:** * mode (AppThemeMode): Modo de tema.  
**Retorno:** String

#### IconData _getThemeIcon(AppThemeMode mode)
Retorna o ícone representativo de cada modo de tema.

**Entrada:** * mode (AppThemeMode): Modo de tema.  
**Retorno:** IconData

#### String _getThemeDescription(AppThemeMode mode)
Retorna uma descrição de cada modo de tema.

**Entrada:** * mode (AppThemeMode): Modo de tema.  
**Retorno:** String

---

### BackupScreen

Tela responsável por exibir e gerenciar as operações de backup e restauração do aplicativo. Permite criar um arquivo JSON com todos os dados do usuário e apagar permanentemente todas as informações do app. Utiliza BackupController para controlar as ações e estados, incluindo carregamento e processamento.

**Principais métodos e descrições**

#### Widget build(BuildContext context)
Constrói a interface principal da tela, incluindo AppBar, card informativo, seção de backup e zona de perigo.

**Entrada:**  
* context (BuildContext): Contexto atual da tela.  
**Retorno:** Widget

#### Widget _buildInfoCard()
Constrói o card informativo explicando o que está incluído no backup e como o usuário pode utilizá-lo.

**Entrada:** Nenhuma.  
**Retorno:** Widget

#### Widget _buildSectionHeader(String title)
Cria um cabeçalho de seção estilizado usado para separar visualmente as áreas da tela.

**Entrada:**  
* title (String): Título da seção.  
**Retorno:** Widget

#### Widget _buildBackupCard(BackupController controller)
Constrói o card que exibe a opção de criar backup, utilizando o controller para executar a operação.

**Entrada:**  
* controller (BackupController): Controlador responsável pelas ações de backup.  
**Retorno:** Widget

#### Widget _buildDangerCard(BackupController controller)
Constrói o card da zona de perigo, incluindo a opção de apagar permanentemente todos os dados do aplicativo.

**Entrada:**  
* controller (BackupController): Controlador responsável por gerenciar a remoção de dados.  
**Retorno:** Widget

#### Widget _buildActionTile({required IconData icon, required Color iconColor, required String title, required String subtitle, required VoidCallback onTap, required BackupController controller, bool isDanger = false})
Cria um item de ação reutilizável contendo ícone, título, subtítulo e comportamento ao tocar. Utiliza Obx para reagir ao estado de carregamento do controller, exibindo um indicador de progresso quando necessário.

**Entrada:**  
* icon (IconData): Ícone exibido ao lado da ação.  
* iconColor (Color): Cor principal do ícone.  
* title (String): Título da ação.  
* subtitle (String): Descrição breve da ação.  
* onTap (VoidCallback): Função executada ao tocar no item.  
* controller (BackupController): Controlador para verificar estado de carregamento.  
* isDanger (bool): Indica se o item representa uma ação crítica (opcional).  
**Retorno:** Widget

---

### ReportsScreen

**Principais métodos e descrições**

#### Widget build(BuildContext context)
Constrói a tela principal de relatórios utilizando um `DefaultTabController` com duas abas: "Doses" e "Uso e Estoque". Define o layout contendo `AppBar`, `TabBar` e `TabBarView`, além das cores e estilos aplicados. Retorna a estrutura completa da interface.

**Atributos e suas funções**

#### StatelessWidget
A classe estende `StatelessWidget`, indicando que a tela não mantém estado interno.

#### int length = 2
Define que o `DefaultTabController` terá duas abas.

#### AppBar appBar
Barra superior exibindo o título "Relatórios", com cores, estilos e o `TabBar` incorporado.

#### TabBar tabs
Contém duas abas: "Doses" e "Uso e Estoque", com cores personalizadas e indicador ativo.

#### TabBarView children
Gerencia o conteúdo exibido para cada aba, mostrando `DosesReportScreen` na primeira e `UsageReportScreen` na segunda.

---

### SoundSelectionScreen / _SoundSelectionScreenState

Tela para seleção de sons de notificação do aplicativo. Permite tocar, parar e selecionar um som, retornando o som selecionado para a tela anterior. Utiliza JbhRingtone para manipulação dos ringtones e ToastService para feedback de erros.

**Principais métodos e descrições**

#### Widget build(BuildContext context)
Constrói a interface principal da tela, incluindo AppBar, lista de sons e indicadores de carregamento.

**Entrada:** * context (BuildContext): Contexto atual da tela.  
**Retorno:** Widget

#### Future<void> _fetchNotificationSounds()
Busca os sons de notificação disponíveis no dispositivo usando o plugin JbhRingtone. Atualiza o estado da tela com os sons encontrados ou exibe erro caso falhe.

**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### void _togglePlay(JbhRingtoneModel sound)
Toca ou para o som selecionado. Se o som já está tocando, ele é interrompido; caso contrário, inicia a reprodução.

**Entrada:** * sound (JbhRingtoneModel): Objeto representando o som de notificação.  
**Retorno:** void

#### void dispose()
Método do ciclo de vida que interrompe qualquer som tocando quando a tela é fechada.

**Entrada:** Nenhuma.  
**Retorno:** void

---

### MainLayout / _MainLayoutState
Layout principal do aplicativo com navegação por abas. Utiliza IndexedStack para manter o estado das telas e BottomNavigationWidget para trocar entre as seções: agenda, medicamentos e perfil. Redireciona automaticamente para a tela de perfil se nenhum perfil estiver selecionado.

**Principais métodos e descrições**

#### Widget build(BuildContext context)
Constrói a interface principal, exibindo a tela atual do IndexedStack e a barra de navegação inferior se houver perfil ativo. Observa mudanças no perfil usando Obx.

**Entrada:** * context (BuildContext): Contexto atual da tela.  
**Retorno:** Widget

#### void _onTabTapped(int index)
Atualiza a aba selecionada e verifica se há perfil ativo.

**Entrada:** * index (int): Índice da aba selecionada.  
**Retorno:** void

#### void _checkProfile()
Verifica se há perfil selecionado no ProfileController. Se não houver, redireciona para a tela de perfil.

**Entrada:** Nenhuma.  
**Retorno:** void

#### void initState()
Inicializa o índice da aba e faz a verificação inicial do perfil após o primeiro frame renderizado.

**Entrada:** Nenhuma.  
**Retorno:** void

---

## ⚙️ Controllers

Gerenciam o estado e as operações de negócio, utilizando o padrão **GetX**.

### DatabaseController

Responsável pelo gerenciamento do banco de dados local SQLite do aplicativo.  
Implementa o padrão Singleton, garantindo apenas uma instância ativa do banco durante a execução.  
Gerencia criação de tabelas, migrações de versões e inicialização de esquemas.

**Principais métodos e descrições**

#### Future<Database> get database
Getter principal que retorna a instância do banco de dados.  
Se o banco ainda não estiver aberto, inicializa chamando `_initDB()`.

**Entrada:** Nenhuma.  
**Retorno:** Future<Database>

#### Future<Database> _initDB(String filePath)
Inicializa o banco de dados SQLite com o nome fornecido.  
Define a versão atual e executa o método de criação ou migração conforme necessário.

**Entrada:**  
* filePath (String): Nome do arquivo do banco de dados.  

**Retorno:** Future<Database>

#### Future<void> _createDBSchemaV1(Database db)
Cria as tabelas iniciais da versão 1 do banco (`tblMedicamentos` e `tblMedicamentosAgendados`).

**Entrada:**  
* db (Database): Instância atual do banco de dados.  

**Retorno:** Future<void>

#### Future<void> _onUpgrade(Database db, int oldVersion, int newVersion)
Controla o processo de migração entre versões do banco.  
Executa as funções de migração (_migrateToV2, _migrateToV3, etc.) em sequência conforme a versão anterior e a nova.

**Entrada:**  
* db (Database): Instância atual do banco de dados.  
* oldVersion (int): Versão anterior do banco.  
* newVersion (int): Nova versão a ser aplicada.  

**Retorno:** Future<void>

#### Future<void> _migrateToV2(Database db)
Migração da **v1 para v2**.  
Reestrutura tabelas de medicamentos e agendamentos, adicionando novos campos e triggers de atualização.

**Entrada:**  
* db (Database): Instância atual do banco.  

**Retorno:** Future<void>

#### Future<void> _migrateToV3(Database db)
Migração da **v2 para v3**.  
Adiciona novas tabelas (`tblPerfil`, `tblDadosSaude`) e relacionamentos com medicamentos e agendamentos.

**Entrada:**  
* db (Database): Instância atual do banco.  

**Retorno:** Future<void>

#### Future<void> _migrateToV4(Database db)
Migração da **v3 para v4**.  
Cria a tabela `tblDosesTomadas` e adiciona triggers para atualização automática da coluna `dataAtualizacao`.

**Entrada:**  
* db (Database): Instância atual do banco.  

**Retorno:** Future<void>


#### Future<void> _migrateToV5(Database db)
Migração da **v4 para v5**.  
Adiciona novas colunas à `tblPerfil`, cria tabelas (`tblEstoqueMedicamento`, `tblNotificacoes`, `tblAnotacoes`) e triggers correspondentes.

**Entrada:**  
* db (Database): Instância atual do banco.  

**Retorno:** Future<void>

---

### BackupController

Controlador responsável por gerenciar a criação, restauração e listagem de backups do aplicativo. Ele administra a leitura e escrita de arquivos, solicita permissões, usa autenticação biométrica e fornece feedback ao usuário durante cada processo. Também garante a integridade dos dados antes de sobrescrever arquivos existentes.

**Principais métodos e descrições**

#### Future<void> initialize()
Inicializa o controlador, verifica se o diretório de backups existe e o cria caso não exista. Em seguida, carrega a lista de backups atuais.

Entrada: Nenhuma.
Retorno: Future<void>

#### Future<void> loadBackups()
Carrega todos os backups disponíveis no diretório e atualiza a lista observável.

Entrada: Nenhuma.
Retorno: Future<void>

#### Future<void> createBackup(BuildContext context)
Cria um novo backup da base de dados do aplicativo, salva o arquivo no diretório definido e exibe feedback ao usuário.

Entrada:
* context (BuildContext): Contexto atual para mostrar diálogos e mensagens.
Retorno: Future<void>

#### Future<void> deleteBackup(String filePath)
Remove um arquivo de backup específico do sistema de arquivos e atualiza a lista de backups.

Entrada:
* filePath (String): Caminho do arquivo a ser apagado.
Retorno: Future<void>

#### Future<void> restoreBackup(BuildContext context, String filePath)
Restaura um backup escolhido pelo usuário. Isso inclui leitura do arquivo, validação opcional via biometria e substituição dos dados atuais pelos dados do backup. Em seguida, fornece feedback visual.

Entrada:
* context (BuildContext): Contexto atual para diálogos e mensagens.
* filePath (String): Caminho do arquivo de backup a ser restaurado.
Retorno: Future<void>

#### Future<bool> _requestBiometricAuth(BuildContext context)
Solicita autenticação biométrica ao usuário antes de prosseguir com uma ação sensível, como restaurar um backup. Exibe mensagens apropriadas em caso de falha.

Entrada:
* context (BuildContext): Contexto atual.
Retorno: bool

#### Future<String?> _getBackupDirectory()
Obtém o diretório padrão onde os backups devem ser armazenados, criando-o caso não exista.

Entrada: Nenhuma.
Retorno: String?

#### Future<void> _saveFileToDirectory(File sourceFile, String targetPath)
Salva um arquivo no diretório de backups, substituindo qualquer arquivo existente com o mesmo nome.

Entrada:
* sourceFile (File): Arquivo de origem.
* targetPath (String): Caminho final para salvar o arquivo.
Retorno: Future<void>

#### Future<void> _showSnack(BuildContext context, String message)
Exibe um Snackbar com a mensagem informada.

Entrada:
* context (BuildContext): Contexto do widget.
* message (String): Texto exibido.
Retorno: Future<void>

#### Future<bool> _confirmAction(BuildContext context, String title, String message)
Exibe um diálogo de confirmação antes de executar ações importantes, como sobrescrever dados.

Entrada:
* context (BuildContext): Contexto atual.
* title (String): Título do diálogo.
* message (String): Mensagem explicativa.
Retorno: bool

---

### ReportController

Controlador responsável por gerenciar a geração, filtragem e organização dos dados de relatório relacionados às doses de medicamentos. Ele realiza a busca no banco de dados, expande agendamentos, identifica doses tomadas, perdidas ou excluídas e calcula estatísticas de adesão, além de atualizar dinamicamente o período selecionado.

**Principais métodos e descrições**

#### Future<void> _initializeReport()
Inicializa o controlador, aguardando o carregamento do perfil e, após isso, executa a busca inicial dos dados do relatório.

Entrada: Nenhuma.
Retorno: Future<void>

#### Future<void> changePeriod(ReportPeriod period)
Atualiza o período selecionado do relatório e ajusta automaticamente as datas de início e fim com base na opção escolhida.

Entrada:
* period (ReportPeriod): Período selecionado.
Retorno: Future<void>

#### Future<void> setCustomPeriod(DateTime start, DateTime end)
Define um intervalo de datas personalizado informado pelo usuário e atualiza o relatório.

Entrada:
* start (DateTime): Data inicial.
* end (DateTime): Data final.
Retorno: Future<void>

#### Future<void> fetchReport()
Carrega todos os dados necessários para o relatório, incluindo doses tomadas, agendamentos, doses excluídas e identificação de doses perdidas. Também ordena os resultados e atualiza as estatísticas.

Entrada: Nenhuma.
Retorno: Future<void>

#### void _calculateStatistics()
Calcula estatísticas gerais do relatório, como total de doses, doses tomadas, doses perdidas e taxa de adesão.

Entrada: Nenhuma.
Retorno: void

#### Future<void> reloadReport()
Recarrega o relatório completo, útil quando há mudanças no perfil ou quando o usuário solicita atualização manual.

Entrada: Nenhuma.
Retorno: Future<void>

#### String getPeriodDescription()
Retorna uma descrição legível do período selecionado, incluindo intervalos personalizados quando aplicável.

Entrada: Nenhuma.
Retorno: String

---

### SchedulesController

Controlador responsável por gerenciar todos os agendamentos de medicamentos, incluindo carregamento de dados do banco, marcação e desmarcação de doses, atualização de estoque e reagendamento de notificações. Ele depende de outros controladores como ProfileController, MedicationController e NotificationController para realizar suas operações.

**Principais métodos e descrições**

#### void onInit()
Inicializa o controlador, aguardando o ProfileController estar disponível antes de carregar os dados do dia selecionado.
**Entrada:** Nenhuma.  
**Retorno:** void

#### Future<void> _waitForProfileAndInitialize()
Aguarda até que o perfil do usuário esteja carregado e disponível para uso, então chama _initializeData().
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### Future<void> _initializeData()
Inicializa os dados de agendamentos e notificações, chamando backfillMissedNotifications e fetchSchedulesForSelectedDate.
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### Future<void> reloadSchedules()
Recarrega os agendamentos da data selecionada.
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### Future<void> selectDate(DateTime date)
Atualiza a data selecionada e recarrega os agendamentos correspondentes.
**Entrada:** date (DateTime): Data a ser selecionada.  
**Retorno:** Future<void>

#### Future<void> addNewScheduled(ScheduledMedication scheduledMedication)
Adiciona um novo agendamento no banco e atualiza as doses do dia, reagendando notificações.
**Entrada:** scheduledMedication (ScheduledMedication): Novo agendamento.  
**Retorno:** Future<void>

#### Future<void> updateScheduled(ScheduledMedication scheduledMedication)
Atualiza um agendamento existente e refaz as notificações.
**Entrada:** scheduledMedication (ScheduledMedication): Agendamento atualizado.  
**Retorno:** Future<void>

#### Future<void> deleteScheduled(int id)
Marca um agendamento como deletado e atualiza a lista de doses do dia, reagendando notificações.
**Entrada:** id (int): ID do agendamento.  
**Retorno:** Future<void>

#### Future<void> markDoseAsTaken(TodayDose dose, {String? observacao})
Marca uma dose como tomada, registra no banco, reduz o estoque e cancela as notificações já enviadas para essa dose.
**Entrada:** 
- dose (TodayDose): Dose a ser marcada.  
- observacao (String?): Observação opcional.  
**Retorno:** Future<void>

#### Future<void> unmarkDoseAsTaken(int takenDoseId)
Desmarca uma dose tomada, restaura o estoque e atualiza a lista de doses do dia.
**Entrada:** takenDoseId (int): ID da dose tomada.  
**Retorno:** Future<void>

#### MedicationStatus _calculateDoseStatus(DateTime scheduledTime, bool hasTakenDose)
Calcula o status de uma dose baseada no horário atual e se ela já foi tomada.
**Entrada:** 
- scheduledTime (DateTime): Horário agendado da dose.  
- hasTakenDose (bool): Indica se a dose foi tomada.  
**Retorno:** MedicationStatus

#### Future<List<ScheduledMedication>> getAllScheduledFromDB()
Retorna todos os agendamentos ativos do perfil atual.
**Entrada:** Nenhuma.  
**Retorno:** Future<List<ScheduledMedication>>

#### Future<void> fetchSchedulesForSelectedDate()
Carrega e agrupa as doses do dia selecionado, calculando status e aplicando exceções de doses individuais.
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### Future<void> deleteSpecificDose(int scheduledMedicationId, DateTime doseDateTime)
Exclui uma dose específica de um dia, marcando-a como “pulada” no banco.
**Entrada:** 
- scheduledMedicationId (int): ID do agendamento.  
- doseDateTime (DateTime): Data e hora da dose.  
**Retorno:** Future<void>

#### Future<void> updateSpecificDose(TodayDose originalDose, {required double newDose, required String? newObservacao, required DateTime newDateTime})
Atualiza uma dose específica criando uma exceção no banco.
**Entrada:** 
- originalDose (TodayDose): Dose original a ser alterada.  
- newDose (double): Novo valor da dose.  
- newObservacao (String?): Observação opcional.  
- newDateTime (DateTime): Novo horário da dose.  
**Retorno:** Future<void>

#### Future<ScheduledMedication?> getScheduledMedicationById(int id)
Obtém os detalhes de um agendamento específico.
**Entrada:** id (int): ID do agendamento.  
**Retorno:** Future<ScheduledMedication?>

#### Future<void> rescheduleAllNotifications()
Cancela todas as notificações pendentes e recria com base nos agendamentos ativos.
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### Future<void> rescheduleNotificationsTaken(TodayDose dose)
Cancela notificações de uma dose já tomada e garante consistência com o restante.
**Entrada:** dose (TodayDose): Dose já tomada.  
**Retorno:** Future<void>

#### Future<void> backfillMissedNotifications()
Verifica notificações que não foram registradas e salva no banco para corrigir perdas.
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

---

### MedicationController

Controlador responsável por gerenciar os medicamentos do perfil do usuário, incluindo carregamento do banco de dados, busca, filtro, agrupamento, adição, atualização, exclusão e controle de estoque. Trabalha em conjunto com ProfileController e DatabaseController.

**Principais métodos e descrições**

#### void onInit()
Inicializa o controlador, criando o searchController, adicionando listener para monitorar texto da busca e aguardando ProfileController para inicializar dados.
**Entrada:** Nenhuma.  
**Retorno:** void

#### Future<void> _waitForProfileAndInitialize()
Aguarda até que o ProfileController esteja disponível e carregado, então chama _initializeData().
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### Future<void> _initializeData()
Carrega todos os medicamentos do perfil atual chamando fetchAllMedications().
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### void onClose()
Descarta o searchController para evitar memory leaks.
**Entrada:** Nenhuma.  
**Retorno:** void

#### Future<void> reloadMedications()
Recarrega a lista de medicamentos do banco.
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### void clearSearch()
Limpa o campo de busca e atualiza a lista de medicamentos exibidos.
**Entrada:** Nenhuma.  
**Retorno:** void

#### void searchMedications(String query)
Filtra os medicamentos pelo texto informado e atualiza groupedMedications.
**Entrada:** query (String): Texto da busca.  
**Retorno:** void

#### Future<void> fetchAllMedications()
Busca todos os medicamentos do perfil atual no banco, aplica filtros de busca e atualiza listas observáveis.
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### void _groupMedications(List<Medication> meds)
Agrupa medicamentos pela primeira letra do nome.
**Entrada:** meds (List<Medication>): Lista de medicamentos a serem agrupados.  
**Retorno:** void

#### Future<void> addNewMedication(Medication newMedication)
Adiciona um novo medicamento no banco e atualiza a lista.
**Entrada:** newMedication (Medication): Medicamento a ser adicionado.  
**Retorno:** Future<void>

#### Future<void> updateMedication(Medication updatedMedication)
Atualiza os dados de um medicamento existente.
**Entrada:** updatedMedication (Medication): Medicamento atualizado.  
**Retorno:** Future<void>

#### Future<int> deleteMedication(int id)
Marca um medicamento como deletado se não houver agendamentos ativos. Retorna 1 se houver agendamentos, 0 se deletado com sucesso.
**Entrada:** id (int): ID do medicamento.  
**Retorno:** Future<int>

#### Future<Medication?> getMedicationById(int id)
Retorna os dados de um medicamento específico.
**Entrada:** id (int): ID do medicamento.  
**Retorno:** Future<Medication?>

#### Future<void> addStock(int medicationId, double amountToAdd, {String? observacao})
Adiciona ou remove estoque de um medicamento e registra no histórico.
**Entrada:** 
- medicationId (int): ID do medicamento.  
- amountToAdd (double): Quantidade a adicionar (ou negativa para saída).  
- observacao (String?): Observação opcional.  
**Retorno:** Future<void>

#### Future<void> reduceStock(int medicationId, double doseAmount, int takenDoseId)
Reduz o estoque do medicamento quando uma dose é tomada, atualiza histórico e verifica alerta de estoque baixo.
**Entrada:** 
- medicationId (int): ID do medicamento.  
- doseAmount (double): Quantidade da dose.  
- takenDoseId (int): ID da dose tomada.  
**Retorno:** Future<void>

#### Future<List<StockHistory>> getStockHistory({int? medicationId, DateTime? startDate, DateTime? endDate})
Retorna o histórico de movimentações de estoque com filtros opcionais.
**Entrada:** 
- medicationId (int?): Filtra por medicamento.  
- startDate (DateTime?): Data inicial.  
- endDate (DateTime?): Data final.  
**Retorno:** Future<List<StockHistory>>

#### Future<void> restoreStock(int medicationId, double doseAmount, int takenDoseId)
Restaura o estoque de um medicamento quando uma dose é desmarcada como tomada.
**Entrada:** 
- medicationId (int): ID do medicamento.  
- doseAmount (double): Quantidade da dose.  
- takenDoseId (int): ID da dose tomada.  
**Retorno:** Future<void>

#### Future<bool> isLowStock(int medicationId, {int daysThreshold = 7})
Verifica se o medicamento está com estoque baixo considerando os agendamentos ativos.
**Entrada:** 
- medicationId (int): ID do medicamento.  
- daysThreshold (int): Quantidade mínima de dias de estoque para considerar como baixo.  
**Retorno:** Future<bool>

#### Future<double> getDaysRemaining(int medicationId)
Calcula quantos dias de medicamento ainda restam com base nos agendamentos ativos.
**Entrada:** medicationId (int): ID do medicamento.  
**Retorno:** Future<double>

---

### NotificationController

Controlador responsável por gerenciar as notificações do perfil do usuário, incluindo carregamento, marcação como lida/não lida, exclusão, limpeza de antigas e adição de novas notificações. Utiliza DatabaseController para operações no banco de dados e ProfileController para identificar o perfil atual.

**Principais métodos e descrições**

#### void onInit()
Inicializa o controlador, escuta mudanças no perfil usando `ever` e carrega as notificações inicialmente.
**Entrada:** Nenhuma.  
**Retorno:** void

#### Future<void> loadNotifications()
Carrega todas as notificações do perfil atual e atualiza `notifications` e `unreadCount`.
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### Future<int?> saveNotificationToDatabase({required int? idAgendamento, required String? horarioAgendado, required String titulo, required String mensagem, int? idPerfil})
Salva uma notificação no banco de dados e atualiza a lista exibida.
**Entrada:**  
- idAgendamento (int?): ID do agendamento vinculado (opcional).  
- horarioAgendado (String?): Horário do agendamento (opcional).  
- titulo (String): Título da notificação.  
- mensagem (String): Conteúdo da notificação.  
- idPerfil (int?): ID do perfil.  
**Retorno:** Future<int?> (ID da nova notificação ou null)

#### Future<void> markAsRead(int notificationId)
Marca uma notificação como lida e atualiza a UI instantaneamente.
**Entrada:** notificationId (int): ID da notificação.  
**Retorno:** Future<void>

#### Future<void> markAsUnread(int notificationId)
Marca uma notificação como não lida e atualiza a UI instantaneamente.
**Entrada:** notificationId (int): ID da notificação.  
**Retorno:** Future<void>

#### Future<void> deleteNotification(int notificationId)
Marca uma notificação como deletada (soft delete) e atualiza a UI.
**Entrada:** notificationId (int): ID da notificação.  
**Retorno:** Future<void>

#### Future<void> markAllAsRead()
Marca todas as notificações do perfil atual como lidas e atualiza a UI.
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### Future<void> cleanOldNotifications()
Marca notificações com mais de 30 dias como deletadas e atualiza a UI. Mostra toast informativo.
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### Future<void> clearAllNotifications()
Marca todas as notificações do perfil atual como deletadas (soft delete). Útil para testes. Atualiza a UI e mostra toast.
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

---

### ProfileController

Controlador responsável pelo gerenciamento de perfis de usuário, incluindo criação, atualização, exclusão, seleção do perfil atual, gerenciamento de imagens, autenticação e cache.

**Principais métodos e descrições**

#### void onInit()
Inicializa o controlador carregando todos os perfis e definindo o perfil atual.
**Entrada:** Nenhuma.  
**Retorno:** void

#### Future<void> _initializeProfiles()
Carrega todos os perfis e define o perfil atual.
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### Future<void> _loadProfiles()
Carrega todos os perfis não deletados do banco de dados e atualiza `profiles`.
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### Future<void> _loadCurrentProfile()
Carrega o perfil atual das preferências ou define o perfil padrão. Atualiza `currentProfile`.
**Entrada:** Nenhuma.  
**Retorno:** Future<void>

#### Future<void> setCurrentProfile(Profile profile)
Define o perfil atual, salva nas preferências e notifica outros controllers.
**Entrada:** profile (Profile): Perfil a ser definido como atual.  
**Retorno:** Future<void>

#### Future<void> _saveCurrentProfileId(int profileId)
Salva o ID do perfil atual nas preferências.
**Entrada:** profileId (int)  
**Retorno:** Future<void>

#### Future<bool> createProfile(Profile profile)
Cria um novo perfil, adiciona à lista e define como atual se for o primeiro perfil. Atualiza o perfil padrão e mostra toast de sucesso/erro.
**Entrada:** profile (Profile)  
**Retorno:** Future<bool>

#### Future<bool> updateProfile(Profile profile)
Atualiza um perfil existente no banco e na lista local, recarrega perfil atual se necessário, e atualiza a UI.
**Entrada:** profile (Profile)  
**Retorno:** Future<bool>

#### Future<bool> deleteProfile(Profile profile)
Exclui um perfil (soft delete) após confirmação com autenticação biométrica ou manual. Atualiza a UI.
**Entrada:** profile (Profile)  
**Retorno:** Future<bool>

#### Future<String?> pickImageFromGallery()
Seleciona uma imagem da galeria, salva no diretório do app e retorna o caminho.
**Entrada:** Nenhuma  
**Retorno:** Future<String?>

#### Future<String?> takePhotoFromCamera()
Captura uma imagem usando a câmera, salva no diretório do app e retorna o caminho.
**Entrada:** Nenhuma  
**Retorno:** Future<String?>

#### Future<String> _saveImageToAppDir(String imagePath)
Salva a imagem em um diretório específico do app.
**Entrada:** imagePath (String)  
**Retorno:** Future<String>

#### Future<void> deleteImage(String imagePath)
Remove uma imagem do armazenamento.
**Entrada:** imagePath (String)  
**Retorno:** Future<void>

#### Future<Profile?> getProfileById(int? id)
Retorna um perfil pelo ID, se existir.
**Entrada:** id (int?)  
**Retorno:** Future<Profile?>

#### void _clearImageCache()
Limpa o cache de imagens e força rebuilds dos widgets dependentes.
**Entrada:** Nenhuma  
**Retorno:** void

#### Future<void> _reloadCurrentProfile(int profileId)
Recarrega o perfil atual do banco de dados e força rebuilds.
**Entrada:** profileId (int)  
**Retorno:** Future<void>

#### Future<bool> _confirmDeleteWithAuth()
Confirma a exclusão de um perfil usando autenticação biométrica ou manual.
**Entrada:** Nenhuma  
**Retorno:** Future<bool>

#### Future<bool> _authenticateWithBiometrics()
Autenticação biométrica para exclusão de perfil.
**Entrada:** Nenhuma  
**Retorno:** Future<bool>

#### Future<bool> _showAuthFailedDialog()
Mostra diálogo quando a autenticação biométrica falha, oferecendo fallback.
**Entrada:** Nenhuma  
**Retorno:** Future<bool>

#### Future<bool> _authenticateWithManualConfirmation()
Autenticação manual (digitar "EXCLUIR") como fallback.
**Entrada:** Nenhuma  
**Retorno:** Future<bool>

#### String get defaultImagePath
Retorna o caminho da imagem padrão do perfil.
**Entrada:** Nenhuma  
**Retorno:** String

#### String? validateProfile({required String nome, String? dataNascimento, String? genero, double? peso})
Valida os dados do perfil e retorna mensagem de erro se algum dado for inválido.
**Entrada:**  
- nome (String)  
- dataNascimento (String?)  
- genero (String?)  
- peso (double?)  
**Retorno:** String? (mensagem de erro ou null se válido)

#### Future<void> refresh()
Recarrega todos os perfis e o perfil atual.
**Entrada:** Nenhuma  
**Retorno:** Future<void>

---

### HealthDataController

Controlador responsável pelo gerenciamento de dados de saúde do usuário, incluindo carregamento, adição, atualização, exclusão, filtragem, estatísticas e agrupamento.

**Principais métodos e descrições**

#### void onInit()
Inicializa o controlador aguardando que o `ProfileController` esteja disponível e carregando os dados de saúde.
**Entrada:** Nenhuma  
**Retorno:** void

#### void onClose()
Chamado quando o controller é descartado.
**Entrada:** Nenhuma  
**Retorno:** void

#### Future<void> _waitForProfileAndInitialize()
Aguarda a disponibilidade do `ProfileController` e inicializa os dados do perfil atual.
**Entrada:** Nenhuma  
**Retorno:** Future<void>

#### Future<void> _initializeData()
Carrega os dados de saúde do perfil atual chamando `loadHealthData()`.
**Entrada:** Nenhuma  
**Retorno:** Future<void>

#### Future<void> loadHealthData()
Carrega todos os dados de saúde do perfil atual do banco de dados e atualiza `healthDataList`.
**Entrada:** Nenhuma  
**Retorno:** Future<void>

#### Future<bool> addHealthData(HealthData healthData)
Adiciona um novo dado de saúde ao banco e atualiza a lista local.
**Entrada:** healthData (HealthData)  
**Retorno:** Future<bool> indicando sucesso ou falha

#### Future<bool> updateHealthData(HealthData healthData)
Atualiza um dado de saúde existente no banco e na lista local.
**Entrada:** healthData (HealthData)  
**Retorno:** Future<bool> indicando sucesso ou falha

#### Future<bool> deleteHealthData(int id)
Marca um dado de saúde como deletado (soft delete) e atualiza a lista local.
**Entrada:** id (int)  
**Retorno:** Future<bool> indicando sucesso ou falha

#### List<HealthData> getHealthDataByType(String tipo)
Retorna a lista de dados de saúde filtrada por tipo.
**Entrada:** tipo (String)  
**Retorno:** List<HealthData>

#### HealthData? getLatestHealthDataByType(String tipo)
Retorna o último registro de um tipo específico.
**Entrada:** tipo (String)  
**Retorno:** HealthData? (null se não houver registros)

#### List<HealthData> getHealthDataByDateRange(DateTime inicio, DateTime fim)
Retorna dados de saúde dentro de um intervalo de datas.
**Entrada:**  
- inicio (DateTime)  
- fim (DateTime)  
**Retorno:** List<HealthData>

#### Map<HealthDataType, List<HealthData>> getGroupedData()
Agrupa os dados de saúde por tipo (`HealthDataType`) e ordena cada grupo por data (mais recente primeiro).
**Entrada:** Nenhuma  
**Retorno:** Map<HealthDataType, List<HealthData>>

#### Map<String, dynamic> getHealthDataStats(String tipo)
Calcula estatísticas para um tipo específico de dado de saúde (total, último registro, média, mínimo, máximo).
**Entrada:** tipo (String)  
**Retorno:** Map<String, dynamic>

#### List<String> getRegisteredDataTypes()
Retorna todos os tipos de dados de saúde únicos registrados, ordenados.
**Entrada:** Nenhuma  
**Retorno:** List<String>

#### void clearData()
Limpa todos os dados de saúde carregados na memória.
**Entrada:** Nenhuma  
**Retorno:** void

---

### SettingsController

Controlador responsável pelo gerenciamento das configurações do aplicativo, utilizando `SharedPreferences` e observables para atualizar a UI automaticamente.

**Principais métodos e descrições**

#### void onInit()
Carrega as configurações salvas ao iniciar o controller.  
**Entrada:** Nenhuma  
**Retorno:** void

#### Future<void> _loadSettings()
Carrega as configurações armazenadas no `SharedPreferences` para os observables.  
**Entrada:** Nenhuma  
**Retorno:** Future<void>

#### void setNotificationsEnabled(bool value)
Ativa ou desativa as notificações e salva a configuração.  
**Entrada:** value (bool) — true para ativar, false para desativar  
**Retorno:** void

#### void setVibrate(bool value)
Ativa ou desativa a vibração das notificações e salva a configuração.  
**Entrada:** value (bool)  
**Retorno:** void

#### void setTimeBefore(int minutes)
Define o tempo em minutos antes do horário do medicamento para exibir a notificação e salva a configuração.  
**Entrada:** minutes (int)  
**Retorno:** void

#### void setTimeAfter(int minutes)
Define o tempo em minutos após o horário do medicamento para exibir a notificação e salva a configuração.  
**Entrada:** minutes (int)  
**Retorno:** void

#### void setReminderText(String text)
Define o texto da notificação e salva a configuração.  
**Entrada:** text (String)  
**Retorno:** void

#### Future<void> setNotificationSound(String? uri, String? title)
Define o som da notificação e salva a configuração. Caso o URI contenha parâmetros, eles são removidos. Comanda a recriação do canal de notificação para aplicar o novo som.  
**Entrada:**  
- uri (String?) — URI do som (pode ser nulo para som padrão)  
- title (String?) — Nome do som a ser exibido na UI (padrão: 'Padrão')  
**Retorno:** Future<void>

---

### AnnotationController

Controlador responsável pelo gerenciamento das anotações do usuário, incluindo criação, atualização, exclusão e filtros por data. Observa mudanças no perfil atual para atualizar automaticamente as anotações exibidas.

**Principais métodos e descrições**

#### void onInit()
Inicia o controller, configurando a reação a mudanças no perfil e carregando as anotações.  
**Entrada:** Nenhuma  
**Retorno:** void

#### void setDateFilter(DateTime newStartDate, DateTime newEndDate)
Define o filtro de período para as anotações e recarrega os dados.  
**Entrada:**  
- newStartDate (DateTime) — Data inicial do filtro  
- newEndDate (DateTime) — Data final do filtro  
**Retorno:** void

#### Future<void> loadAnnotations()
Carrega todas as anotações do perfil atual do banco de dados, aplicando filtros de data se definidos.  
**Entrada:** Nenhuma  
**Retorno:** Future<void>

#### Future<bool> addAnnotation(String textoAnotacao)
Adiciona uma nova anotação ao banco de dados e recarrega a lista.  
**Entrada:** textoAnotacao (String) — Conteúdo da anotação  
**Retorno:** Future<bool> — true se a operação for bem-sucedida, false caso contrário

#### Future<bool> updateAnnotation(Annotation anotacao)
Atualiza uma anotação existente no banco de dados e recarrega a lista.  
**Entrada:** anotacao (Annotation) — Objeto anotação com ID e novo conteúdo  
**Retorno:** Future<bool> — true se a operação for bem-sucedida, false caso contrário

#### Future<bool> deleteAnnotation(int id)
Marca uma anotação como deletada (soft delete) e recarrega a lista.  
**Entrada:** id (int) — ID da anotação a ser excluída  
**Retorno:** Future<bool> — true se a operação for bem-sucedida, false caso contrário

---

### GlobalStateController

Controlador responsável por gerenciar o estado global da aplicação, permitindo forçar rebuilds de toda a interface, notificar atualizações de perfil e tema, e limpar caches.

**Principais métodos e descrições**

#### void forceGlobalRebuild()
Força o rebuild global de toda a aplicação, notificando widgets que dependem da tag `'global_rebuild'`.  
**Entrada:** Nenhuma  
**Retorno:** void

#### void notifyProfileUpdate()
Notifica que o perfil foi atualizado, incrementando o contador interno e forçando rebuilds dos widgets relacionados.  
**Entrada:** Nenhuma  
**Retorno:** void

#### void notifyThemeUpdate()
Notifica que o tema foi atualizado, incrementando o contador interno e forçando rebuilds dos widgets relacionados.  
**Entrada:** Nenhuma  
**Retorno:** void

#### void clearAllCaches()
Força a limpeza completa de todos os caches internos da aplicação, acionando rebuilds múltiplos para garantir propagação.  
**Entrada:** Nenhuma  
**Retorno:** void

**Observables**
- `_forceRebuildCounter` — contador de rebuilds globais
- `_profileUpdateCounter` — contador de atualizações de perfil
- `_themeUpdateCounter` — contador de atualizações de tema

**Getters**
- `forceRebuildCounter` — retorna o valor atual do contador de rebuilds globais
- `profileUpdateCounter` — retorna o valor atual do contador de updates de perfil
- `themeUpdateCounter` — retorna o valor atual do contador de updates de tema

---

### ThemeController

Controlador responsável por gerenciar o tema visual do aplicativo, incluindo suporte a tema claro, escuro e padrão do sistema, além de notificar mudanças de tema para toda a aplicação.

**Principais métodos e descrições**

#### bool get isDarkMode
Retorna `true` se o tema escuro está ativo, considerando a escolha do usuário ou o tema do sistema.  
**Entrada:** Nenhuma  
**Retorno:** `bool`

#### Future<void> setThemeMode(AppThemeMode mode)
Define o modo de tema (claro, escuro ou sistema) e salva a preferência no dispositivo. Também aplica o tema imediatamente.  
**Entrada:** `AppThemeMode mode`  
**Retorno:** `Future<void>`

#### Future<void> toggleTheme()
Alterna ciclicamente entre os modos de tema: Claro → Escuro → Sistema → Claro…  
**Entrada:** Nenhuma  
**Retorno:** `Future<void>`

#### String get currentThemeName
Retorna o nome do tema atual em formato amigável para exibição na interface.  
**Entrada:** Nenhuma  
**Retorno:** `String`

**Funcionalidades internas**

- `_loadThemeFromPrefs()` — carrega a preferência de tema salva no dispositivo.
- `_applyTheme()` — aplica o tema visual no aplicativo usando GetX, notifica o `GlobalStateController`, ajusta a status bar e força rebuilds múltiplos para garantir propagação imediata.
- Observa mudanças no tema do sistema e aplica automaticamente caso o usuário esteja no modo "Padrão do Sistema".

**Observable**
- `themeMode` — modo de tema atual (`AppThemeMode`) como `Rx` para reatividade.

**Integração**
- Notifica mudanças para `GlobalStateController` usando `notifyThemeUpdate()`.
- Atualiza dinamicamente a status bar (`SystemChrome.setSystemUIOverlayStyle`) ao mudar o tema.

---

## 💾 Modelos (Models)

### Medication

Modelo que representa um medicamento no sistema, incluindo informações de estoque, tipo, perfil associado, imagem e observações.

**Atributos**

- `int? id` — Identificador único do medicamento (pode ser nulo para novos registros).  
- `String nome` — Nome do medicamento.  
- `double estoque` — Quantidade disponível em estoque.  
- `MedicationType tipo` — Tipo do medicamento (`comprimido`, `liquido`, `injecao`, `po`, `inalador`, `gotas`, `outros`). Padrão: `comprimido`.  
- `bool deletado` — Indica se o medicamento foi marcado como deletado. Padrão: `false`.  
- `int idPerfil` — ID do perfil associado ao medicamento.  
- `String? caminhoImagem` — Caminho para a imagem do medicamento (opcional).  
- `String? observacao` — Observações adicionais (opcional).  
- `String? dataCriacao` — Data de criação do registro (opcional).  
- `String? dataAtualizacao` — Data da última atualização do registro (opcional).

**Construtores**

- `Medication({...})` — Construtor principal.  
- `static Medication fromMap(Map<String, dynamic> map)` — Cria uma instância a partir de um mapa, útil para carregar dados do banco.  
- `Map<String, dynamic> toMap()` — Converte a instância em um mapa para salvar no banco.  
- `Medication copyWith({int? id})` — Cria uma cópia do medicamento, podendo alterar o ID.

**Métodos auxiliares**

- `static MedicationType _getMedicationTypeFromString(String type)` — Converte uma string em `MedicationType`.  
- `operator ==` e `hashCode` — Considera dois medicamentos iguais se tiverem o mesmo `id`.

---

### ScheduledMedication

Modelo que representa um agendamento de medicação, incluindo horário, dose, intervalo, datas de início/fim, medicamento associado e informações adicionais.

**Atributos**

- `int? id` — Identificador único do agendamento (pode ser nulo para novos registros).  
- `int idPerfil` — ID do perfil associado ao agendamento.  
- `String hora` — Hora do agendamento (formato `HH:MM`).  
- `double dose` — Quantidade numérica da dose.  
- `int intervalo` — Intervalo em horas entre doses.  
- `int dias` — Mantido para compatibilidade, padrão `0`.  
- `String? dataInicio` — Data de início do tratamento.  
- `String? dataFim` — Data de fim do tratamento.  
- `bool paraSempre` — Indica se o tratamento é contínuo.  
- `String? observacao` — Observações adicionais.  
- `int idMedicamento` — ID do medicamento associado.  
- `String? dataCriacao` — Data de criação do registro.  
- `String? dataAtualizacao` — Data da última atualização do registro.  
- `bool deletado` — Indica se o agendamento foi marcado como deletado (soft delete).  
- `String? medicationName` — Nome do medicamento (para joins).  
- `String? caminhoImagem` — Caminho da imagem do medicamento (para joins).  
- `int? idAgendamentoPai` — ID do agendamento pai (para tratamentos derivados).  

**Getters**

- `bool get isEditedSingle` — Retorna `true` se o agendamento tem um `idAgendamentoPai`, indicando que é um agendamento único derivado.

**Construtores**

- `ScheduledMedication({...})` — Construtor principal.  
- `static ScheduledMedication fromMap(Map<String, dynamic> map)` — Cria uma instância a partir de um mapa (banco de dados).  
- `static ScheduledMedication fromMapWithMedication(Map<String, dynamic> map)` — Cria uma instância com informações do medicamento (joins).  
- `Map<String, dynamic> toMap()` — Converte a instância em um mapa para salvar no banco.  
- `ScheduledMedication copyWith({...})` — Cria uma cópia do agendamento, permitindo substituir campos específicos.

---

### TakenDose

Modelo que representa uma dose que foi tomada por um perfil, incluindo informações de horário agendado, horário real da tomada e observações.

**Atributos**

- `int? id` — Identificador único da dose tomada (pode ser nulo para novos registros).  
- `int idAgendamento` — ID do agendamento associado (`ScheduledMedication`).  
- `String dataTomada` — Data em que a dose foi tomada (formato ISO).  
- `String horarioTomada` — Horário real em que a dose foi tomada (`HH:MM`).  
- `String horarioAgendado` — Horário que estava originalmente agendado (`HH:MM`).  
- `int idPerfil` — ID do perfil que tomou a dose.  
- `String? observacao` — Observações adicionais.  
- `bool deletado` — Indica se a dose foi marcada como deletada (soft delete).  
- `String? dataCriacao` — Data de criação do registro.  
- `String? dataAtualizacao` — Data da última atualização do registro.  

**Construtores**

- `TakenDose({...})` — Construtor principal.  
- `static TakenDose fromMap(Map<String, dynamic> map)` — Cria uma instância a partir de um mapa (banco de dados).  
- `Map<String, dynamic> toMap()` — Converte a instância em um mapa para salvar no banco.  
- `TakenDose copyWith({...})` — Cria uma cópia da dose tomada, permitindo substituir campos específicos.

---

### TodayDose

Modelo que representa uma dose programada para hoje, incluindo informações sobre o medicamento, horário agendado, status e referência à dose tomada (se houver).

**Atributos**

- `int scheduledMedicationId` — ID do agendamento associado (`ScheduledMedication`).  
- `int idMedicamento` — ID do medicamento (para controle de estoque).  
- `String medicationName` — Nome do medicamento.  
- `double dose` — Quantidade da dose.  
- `DateTime scheduledTime` — Horário programado da dose.  
- `String? observacao` — Observações adicionais sobre a dose.  
- `int idPerfil` — ID do perfil que deve tomar a dose.  
- `String? caminhoImagem` — Caminho da imagem do medicamento (opcional).  
- `MedicationStatus status` — Status da dose (`notTaken`, `taken`, `late`, `upcoming`, `missed`).  
- `int? takenDoseId` — ID da dose tomada, se já houver sido registrada.  

**Construtores**

- `TodayDose({...})` — Construtor principal.  
- `TodayDose copyWith({...})` — Cria uma cópia da dose, permitindo substituir campos específicos.

---

### Profile

Modelo que representa um perfil de usuário no sistema, contendo informações pessoais, preferências e status.

**Atributos**

- `int? id` — Identificador único do perfil.  
- `String nome` — Nome do usuário.  
- `String? dataNascimento` — Data de nascimento no formato ISO (`YYYY-MM-DD`).  
- `String? genero` — Gênero do usuário (opcional).  
- `String? caminhoImagem` — Caminho da imagem do perfil (opcional).  
- `bool deletado` — Indica se o perfil foi deletado (soft delete).  
- `String? dataCriacao` — Data de criação do perfil.  
- `String? dataAtualizacao` — Data da última atualização do perfil.  
- `bool perfilPadrao` — Indica se é o perfil padrão do usuário.  
- `String? mensagemCompartilhar` — Mensagem personalizada para compartilhamento (opcional).  

**Construtores**

- `Profile({...})` — Construtor principal.  
- `Profile.fromMap(Map<String, dynamic> map)` — Cria uma instância a partir de um `Map` (como dados do banco).  
- `toMap()` — Converte a instância para um `Map` (para salvar no banco).  
- `copyWith({...})` — Cria uma cópia do perfil, permitindo substituir campos específicos.

**Getters úteis**

- `bool hasImage` — Retorna `true` se o perfil possui uma imagem válida.  
- `int? idade` — Calcula a idade baseada na `dataNascimento`. Retorna `null` se a data não estiver disponível ou for inválida.

---

### HealthData

Modelo que representa um registro de dados de saúde de um perfil, incluindo valores simples ou de pressão arterial.

**Atributos**

- `int? id` — Identificador único do registro.  
- `int idPerfil` — ID do perfil ao qual o dado pertence.  
- `String tipo` — Tipo de dado de saúde (ex: peso, glicemia, pressão arterial).  
- `double? valor` — Valor do dado (quando aplicável).  
- `double? valorSistolica` — Valor sistólico (para pressão arterial).  
- `double? valorDiastolica` — Valor diastólico (para pressão arterial).  
- `String? unidade` — Unidade de medida (ex: kg, mg/dL).  
- `String? observacao` — Observações opcionais sobre o registro.  
- `String dataRegistro` — Data do registro no formato ISO (`YYYY-MM-DD`).  
- `bool deletado` — Indica se o registro foi deletado (soft delete).  
- `String? dataCriacao` — Data de criação do registro.  
- `String? dataAtualizacao` — Data da última atualização do registro.  

**Construtores**

- `HealthData({...})` — Construtor principal.  
- `HealthData.fromMap(Map<String, dynamic> map)` — Cria uma instância a partir de um `Map`.  
- `toMap()` — Converte a instância para um `Map` (para salvar no banco).  
- `copyWith({...})` — Cria uma cópia do registro, permitindo substituir campos específicos.

**Getters úteis**

- `String pressaoArterialFormatada` — Retorna a pressão arterial no formato `sistólica/diastólica mmHg`.  
- `String valorFormatado` — Retorna o valor formatado com a unidade, se existir.  
- `DateTime dataRegistroDateTime` — Retorna a data do registro como `DateTime`.

---

### NotificationModel

Modelo que representa uma notificação de um perfil, podendo estar associada a um agendamento.

**Atributos**

- `int id` — Identificador único da notificação.  
- `int idPerfil` — ID do perfil ao qual a notificação pertence.  
- `int? idAgendamento` — ID do agendamento relacionado, se existir.  
- `String? horarioAgendado` — Horário agendado referente à notificação (formato HH:MM).  
- `String titulo` — Título da notificação.  
- `String mensagem` — Conteúdo da notificação.  
- `bool lida` — Indica se a notificação foi lida.  
- `bool deletado` — Indica se a notificação foi deletada (soft delete).  
- `DateTime dataCriacao` — Data de criação da notificação.

**Construtores**

- `NotificationModel({...})` — Construtor principal.  
- `NotificationModel.fromMap(Map<String, dynamic> map)` — Cria uma instância a partir de um `Map` do banco, convertendo corretamente inteiros em booleanos e strings ISO em `DateTime`.  
- `copyWith({...})` — Cria uma cópia da notificação, permitindo substituir campos específicos.

---

### Annotation

Modelo que representa uma anotação de um perfil.

**Atributos**

- `int? id` — Identificador único da anotação.  
- `int idPerfil` — ID do perfil ao qual a anotação pertence.  
- `String anotacao` — Conteúdo da anotação.  
- `bool deletado` — Indica se a anotação foi deletada (soft delete).  
- `String dataCriacao` — Data de criação da anotação (ISO 8601).  
- `String dataAtualizacao` — Data da última atualização da anotação (ISO 8601).

**Construtores**

- `Annotation({...})` — Construtor principal.  
- `Annotation.fromMap(Map<String, dynamic> map)` — Cria uma instância a partir de um `Map` do banco, convertendo corretamente o campo `deletado` para booleano.  
- `toMap()` — Converte o objeto `Annotation` para um `Map` para persistência no banco.  

**Getters**

- `dataCriacaoDateTime` — Converte `dataCriacao` para um objeto `DateTime`.

---

### StockHistory

Modelo que representa o histórico de movimentação de estoque de um medicamento.

**Atributos**

- `int? id` — Identificador único do registro.  
- `int medicationId` — ID do medicamento relacionado.  
- `int profileId` — ID do perfil que realizou a movimentação.  
- `int? takenDoseId` — ID da dose tomada, se aplicável.  
- `StockMovementType type` — Tipo de movimentação (`entrada`, `saida`, etc.).  
- `double quantity` — Quantidade movimentada.  
- `DateTime creationDate` — Data de criação do registro.  
- `bool deletado` — Indica se o registro foi deletado (soft delete).  
- `String? observacao` — Observações adicionais sobre a movimentação.  
- `String? medicationName` — Nome do medicamento, útil para exibição (geralmente obtido via JOIN).

**Construtores**

- `StockHistory({...})` — Construtor principal.  
- `StockHistory.fromMap(Map<String, dynamic> map)` — Cria uma instância a partir de um `Map` do banco, convertendo corretamente `deletado` para booleano e `creationDate` para `DateTime`.  
- `toMap()` — Converte o objeto `StockHistory` para um `Map` para persistência no banco.

---

## 🔔 Serviços e Helpers

### NotificationService

Serviço singleton responsável por gerenciar notificações locais de medicamentos.  
Integra-se com `FlutterLocalNotificationsPlugin` e utiliza controllers para salvar notificações no banco e gerenciar perfis.

**Atributos principais**

- `_notificationsPlugin` — Instância do `FlutterLocalNotificationsPlugin`.  
- `_notificationController` — Controller responsável por manipular notificações no banco.  
- `_channelName` — Nome padrão do canal de notificações (Android).  
- `_channelDescription` — Descrição do canal de notificações (Android).  

**Singleton**

- `NotificationService._internal()` — Construtor interno privado.  
- `factory NotificationService()` — Retorna a instância única da classe.

**Métodos principais**

- `Future<void> init()` — Inicializa o serviço de notificações:
  - Solicita permissões de notificação e de alarme exato.
  - Inicializa os settings do plugin (Android e iOS).
  - Cria o canal de notificações para Android.
  - Inicializa timezones (`tz`).

- `Future<void> scheduleMedicationNotifications(TodayDose dose)` — Agenda notificações de medicamento considerando:
  - Lembrete antes do horário (`settings.timeBefore`).
  - Notificação de atraso (`settings.timeAfter`).
  - Som personalizado, vibrar, e payload com informações da dose.

- `Future<void> cancelMedicationNotifications(TodayDose dose)` — Cancela notificações agendadas para uma dose específica.

- `Future<void> _scheduleSingleNotification({...})` — Agendamento interno de uma única notificação, configurando som, canal e payload.

- `Future<void> recreateNotificationChannel({String? oldSoundUri, String? newSoundUri})` — Recria canal de notificações com novo som e reagenda todas as notificações.

- `Future<void> testNotification()` — Envia uma notificação de teste com payload e som configurado.

- `Future<bool> areNotificationsEnabled()` — Retorna se as permissões de notificação estão concedidas.

- `Future<void> cancelAllNotifications()` — Cancela todas as notificações agendadas.

**Privados importantes**

- `_onNotificationTapped(NotificationResponse response)` — Executado quando o usuário toca na notificação:
  - Salva a notificação no banco.
  - Marca como lida.
  - Atualiza o perfil ativo.

- `_requestNotificationPermissions()` — Solicita permissões necessárias para notificações e áudio/armazenamento.  
- `_createNotificationChannel({String? soundUri})` — Cria canal de notificações com som personalizado.  
- `_getChannelIdForSound(String? soundUri)` — Gera ID único de canal baseado no som selecionado.  
- `_generateNotificationId(int scheduledId, DateTime time, bool isReminderBefore)` — Gera um ID único para cada notificação.

---

### ProfileHelper

Helper estático para gerenciar e facilitar o acesso ao **perfil ativo** no aplicativo.  
Integra-se diretamente com o `ProfileController` e permite notificar outros controllers sobre mudanças de perfil.

**Atributos principais**

- `_profileController` — Instância do `ProfileController` obtida via `Get.find()`.

**Getters**

- `currentProfileId` — Retorna o ID do perfil atualmente ativo.  
  - Lança uma exceção se nenhum perfil estiver selecionado.

- `hasActiveProfile` — Retorna `true` se houver um perfil ativo, `false` caso contrário.

- `currentProfile` — Retorna o objeto `Profile` atualmente ativo ou `null` se nenhum perfil estiver ativo.

**Métodos principais**

- `notifyProfileChanged()` — Notifica outros controllers sobre a mudança de perfil:
  - `MedicationController` → atualiza lista de medicamentos.
  - `SchedulesController` → atualiza agenda de doses.
  - `GlobalStateController` → atualiza estado global do app.

- `executeWithProfile<T>(T Function() action)` — Executa uma ação **somente se houver um perfil ativo**.  
  - Exibe um snackbar de erro caso nenhum perfil esteja selecionado.

- `createWithProfile<T>(Future<T> Function(int profileId) createFunction)` — Wrapper para criar objetos (ex.: medicamentos) vinculados ao perfil ativo.  
  - Garante que a função receba o `profileId` correto.  
  - Exibe snackbar de erro caso nenhum perfil esteja selecionado.

**Privados importantes**

- `_notifyMedicationController()` — Chama `reloadMedications()` no `MedicationController`.
- `_notifySchedulesController()` — Chama `reloadSchedules()` no `SchedulesController`.
- `_notifyGlobalStateController()` — Chama `notifyProfileUpdate()` no `GlobalStateController`.

---