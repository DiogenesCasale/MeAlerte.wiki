<img width="913" height="800" alt="image" src="https://github.com/user-attachments/assets/51a96b89-40d6-4664-8101-61c6cd969a3a" />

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
Tela para editar medicamentos cadastrados.

**Funções:**
- Carrega dados existentes e salva alterações.
- Usa `MedicationController` para persistência.

---

### MedicationListScreen
Exibe a lista de medicamentos cadastrados.

**Funções:**
- Mostra informações resumidas (nome, estoque, tipo).
- Acesso rápido para editar ou excluir.

---

### AddProfileScreen / _AddProfileScreenState
Tela para criar novos perfis de usuários (pacientes).

**Funções:**
- Campos: nome, idade, gênero, foto.
- Salva via `ProfileController`.

---

### EditProfileScreen / _EditProfileScreenState
Tela para editar perfis existentes.

**Funções:**
- Exibe dados atuais e permite alterações.
- Atualiza via `ProfileController`.

---

### ProfileListScreen
Lista todos os perfis cadastrados.

**Funções:**
- Exibe cartões de perfis.
- Opções para editar ou deletar.

---

### HealthDataDetailScreen
Tela para visualizar detalhes de dados de saúde registrados.

**Funções:**
- Mostra gráficos e métricas.
- Acesso via `HealthDataController`.

---

### AddHealthDataScreen / _AddHealthDataScreenState
Tela para adicionar novos dados de saúde (ex: pressão, glicose).

---

### EditHealthDataScreen / _EditHealthDataScreenState
Permite editar dados de saúde existentes.

---

### HealthDataDashboardScreen
Painel com resumo visual dos principais dados de saúde.

---

### AddEditAnnotationScreen / _AddEditAnnotationScreenState
Tela para adicionar ou editar anotações relacionadas a medicamentos ou eventos.

---

### AnnotationsListScreen
Lista de anotações salvas pelo usuário.

---

### NotificationListScreen
Tela que exibe o histórico de notificações de lembretes e doses tomadas.

---

### SettingsScreen / _SettingsScreenState
Tela de configurações gerais do aplicativo.

**Funções:**
- Permite alterar sons, temas e notificações.
- Controlada por `SettingsController` e `ThemeController`.

---

### SoundSelectionScreen / _SoundSelectionScreenState
Tela para escolher o som de notificação.

---

### MainLayout / _MainLayoutState
Layout principal da aplicação, contendo a navegação entre as telas via `BottomNavigationBar`.

---

## ⚙️ Controllers

Gerenciam o estado e as operações de negócio, utilizando o padrão **GetX**.

### DatabaseController
Responsável por conectar e gerenciar o banco de dados local SQLite.

**Métodos:**
- `get database`: Inicializa e retorna a instância do banco.
- `createTables()`: Cria as tabelas principais.
- CRUD para medicamentos, agendamentos e perfis.

---

### SchedulesController
Gerencia todos os agendamentos de medicamentos.

**Métodos:**
- `addSchedule()`, `updateSchedule()`, `deleteSchedule()`
- `getTodayDoses()`: Retorna doses do dia atual.

---

### MedicationController
Gerencia medicamentos e controle de estoque.

---

### NotificationController
Gerencia notificações locais, incluindo agendamento e cancelamento.

---

### ProfileController
Gerencia os perfis dos usuários.

---

### HealthDataController
Gerencia os dados de saúde registrados (pressão, glicose, etc.).

---

### SettingsController
Gerencia preferências do usuário, como tema, som e notificações.

---

### AnnotationController
Gerencia as anotações criadas pelos usuários.

---

### GlobalStateController
Controla variáveis globais compartilhadas entre telas (ex: usuário ativo).

---

### ThemeController
Controla o tema atual do app (claro/escuro).

---

## 💾 Modelos (Models)

### Medication
Representa um medicamento cadastrado.

**Atributos:**
- `id`, `name`, `type`, `dosage`, `quantity`

---

### ScheduledMedication
Representa um agendamento de medicamento com horário e frequência.

---

### TakenDose / TodayDose / ScheduledDose
Modelos usados para representar doses tomadas e pendentes.

---

### Profile
Representa um perfil de usuário/paciente.

---

### HealthData
Armazena dados biométricos e de saúde do usuário.

---

### NotificationModel
Representa uma notificação local agendada.

---

### Annotation
Modelo para anotações e lembretes textuais.

---

### StockHistory
Histórico de alterações no estoque de medicamentos.

---

## 🔔 Serviços e Helpers

### NotificationService
Serviço responsável por agendar e exibir notificações locais.

---

### ProfileHelper
Classe utilitária para manipulação e formatação de dados de perfil.

---


---

## Documentação detalhada de métodos (exemplos principais)

### DatabaseController
Classe responsável por gerenciar a conexão com o banco de dados SQLite, execução de migrações e operações CRUD para as principais tabelas.

**Atributos:**
- `instance (DatabaseController)`: Instância singleton da classe.
- `_database (Database?)`: Referência privada para a conexão SQLite.

**Principais métodos e descrições**

#### Future<Database> get database
Retorna a instância do banco de dados; inicializa e abre o banco caso não exista.

**Entrada:** Nenhuma.  
**Retorno:** `Future<Database>` - instância pronta do banco.

#### Future<Database> _initDB(String filePath)
Inicializa o banco de dados criando o arquivo físico e executando `_createDB` ou `_onUpgrade` conforme necessário.

**Entrada:**  
- `filePath (String)`: Nome/ caminho do arquivo de banco de dados.
**Retorno:** `Future<Database>` - objeto Database inicializado.

#### Future<void> _onUpgrade(Database db, int oldVersion, int newVersion)
Responsável por executar as migrações entre versões do schema do banco.

**Entrada:**  
- `db (Database)`: Instância do banco.
- `oldVersion (int)`: Versão atual do banco.  
- `newVersion (int)`: Versão-alvo para atualização.  
**Retorno:** `Future<void>` - operação assíncrona de migração.

#### Future<Medication> createMedication(Medication medication)
Insere um novo medicamento na tabela `tblMedicamentos`.

**Entrada:**  
- `medication (Medication)`: Objeto do medicamento a ser salvo.  
**Retorno:** `Future<Medication>` - O objeto do medicamento com o `id` gerado pelo banco.

#### Future<List<Medication>> getAllMedications()
Retorna todos os medicamentos cadastrados, ordenados por nome.

**Entrada:** Nenhuma.  
**Retorno:** `Future<List<Medication>>` - Lista de medicamentos.

#### Future<ScheduledMedication> createScheduledMedication(ScheduledMedication scheduledMedication)
Insere um novo agendamento na tabela `tblMedicamentosAgendados`.

**Entrada:**  
- `scheduledMedication (ScheduledMedication)`: O objeto do agendamento a ser salvo.  
**Retorno:** `Future<ScheduledMedication>` - O objeto do agendamento com o `id` gerado.

#### Future<void> updateScheduledMedication(ScheduledMedication scheduledMedication)
Atualiza um agendamento existente na tabela `tblMedicamentosAgendados`.

**Entrada:**  
- `scheduledMedication (ScheduledMedication)`: O objeto do agendamento com os dados atualizados.  
**Retorno:** `Future<void>` - Operação assíncrona sem retorno.

#### Future<void> deleteScheduledMedication(int id)
Exclui um agendamento da tabela `tblMedicamentosAgendados` com base no seu id.

**Entrada:**  
- `id (int)`: ID do agendamento a ser excluído.  
**Retorno:** `Future<void>` - Operação assíncrona sem retorno.

#### Future<Map<String, List<TodayDose>>> getTodayDoses()
Busca agendamentos ativos e calcula quais doses são devidas no dia corrente, agrupando por horário (ex.: "08:00").

**Entrada:** Nenhuma.  
**Retorno:** `Future<Map<String, List<TodayDose>>>` - Mapa onde as chaves são horários e os valores são listas de doses.

---

### SchedulesController
Controlador que gerencia a lógica de agendamentos, interação com `DatabaseController` e `NotificationService`.

**Atributos (observados):**
- `_dbController`: Referência ao `DatabaseController.instance`.
- `_notificationService`: Referência ao `NotificationService` para agendar notificações.
- `selectedDate (Rx<DateTime>)`: Data atualmente selecionada.
- `schedules (RxList<ScheduledMedication>)`: Lista reativa de agendamentos.

**Principais métodos e descrições**

#### Future<void> fetchSchedulesForSelectedDate()
Busca do banco todos os agendamentos referentes à `selectedDate` e popula a lista `schedules`.

**Entrada:** Nenhuma (usa `selectedDate`).  
**Retorno:** `Future<void>` - Operação assíncrona.

#### Future<void> addSchedule(ScheduledMedication scheduledMedication)
Adiciona um novo agendamento ao banco e agenda notificações relacionadas.

**Entrada:**  
- `scheduledMedication (ScheduledMedication)`: Objeto do novo agendamento.  
**Retorno:** `Future<void>` - Operação assíncrona.

#### Future<void> updateSchedule(ScheduledMedication scheduledMedication)
Atualiza um agendamento existente no banco e reprograma notificações se necessário.

**Entrada:**  
- `scheduledMedication (ScheduledMedication)`: Objeto com dados atualizados.  
**Retorno:** `Future<void>` - Operação assíncrona.

#### Future<void> deleteSchedule(int id)
Remove o agendamento e cancela notificações associadas.

**Entrada:**  
- `id (int)`: ID do agendamento.  
**Retorno:** `Future<void>` - Operação assíncrona.

#### Future<void> backfillMissedNotifications()
Método que reconstrói/agende novamente notificações que foram perdidas ou não criadas (backfill).

**Entrada:** Nenhuma.  
**Retorno:** `Future<void>` - Operação assíncrona.

---

### MedicationController
Gerencia CRUD e histórico/estoque de medicamentos.

**Principais métodos e descrições**

#### Future<Medication> createMedication(Medication medication)
Cria um novo medicamento na tabela de medicamentos através do `DatabaseController`.

**Entrada:**  
- `medication (Medication)`: Objeto com os dados do medicamento.  
**Retorno:** `Future<Medication>` - Objeto com `id` atribuído.

#### Future<void> updateMedication(Medication medication)
Atualiza os dados de um medicamento existente.

**Entrada:**  
- `medication (Medication)`: Objeto com atualizações.  
**Retorno:** `Future<void>` - Operação assíncrona.

#### Future<void> deleteMedication(int id)
Marca ou remove o medicamento do banco (dependendo da estratégia de soft-delete do schema).

**Entrada:**  
- `id (int)`: ID do medicamento.  
**Retorno:** `Future<void>` - Operação assíncrona.

#### Future<void> restockMedication(int medicationId, double amount, {String? note})
Adiciona quantidade ao estoque e registra um `StockHistory` com o motivo/observação.

**Entrada:**  
- `medicationId (int)`: ID do medicamento.  
- `amount (double)`: Quantidade a adicionar.  
- `note (String?)`: Observação opcional.  
**Retorno:** `Future<void>` - Operação assíncrona.

---

### NotificationService
Serviço responsável por interação direta com as APIs de notificações locais (ex.: flutter_local_notifications) para agendar, mostrar e cancelar notificações.

**Principais métodos e descrições**

#### Future<void> init()
Inicializa o plugin de notificações, configura canais e callbacks onSelectNotification.

**Entrada:** Nenhuma.  
**Retorno:** `Future<void>` - Operação assíncrona.

#### Future<int> scheduleNotification({required int id, required String title, required String body, required DateTime scheduledDate, String? payload})
Agenda uma notificação para uma data/hora específica.

**Entrada:**  
- `id (int)`: Identificador único da notificação.  
- `title (String)`: Título da notificação.  
- `body (String)`: Corpo da notificação.  
- `scheduledDate (DateTime)`: Data e hora agendada.  
- `payload (String?)`: Dados adicionais opcionais.  
**Retorno:** `Future<int>` - ID retornado/persistido da notificação (se aplicável).

#### Future<void> cancelNotification(int id)
Cancela uma notificação agendada localmente pelo seu `id`.

**Entrada:**  
- `id (int)`: ID da notificação.  
**Retorno:** `Future<void>` - Operação assíncrona.

---

### NotificationController
Controller que gerencia o mapeamento entre `NotificationModel` e o `NotificationService`, além do histórico de notificações.

**Principais métodos**

#### Future<void> scheduleForModel(NotificationModel model)
Converte o `NotificationModel` para parâmetros do `NotificationService` e agenda a notificação.

**Entrada:**  
- `model (NotificationModel)`: Modelo contendo título, corpo, hora e payload.  
**Retorno:** `Future<void>` - Operação assíncrona.

#### Future<void> cancelByModel(NotificationModel model)
Cancela notificações baseadas em dados do modelo (ex.: id armazenado).

**Entrada:**  
- `model (NotificationModel)`: Modelo com referência para cancelar.  
**Retorno:** `Future<void>` - Operação assíncrona.

---

### ProfileController
Gerencia perfis (pacientes), seleção do perfil ativo e associação de dados (agendamentos, histórico).

**Principais métodos**

#### Future<Profile> createProfile(Profile profile)
Cria um novo perfil e retorna o registro com `id` gerado.

**Entrada:**  
- `profile (Profile)`: Dados do perfil a criar.  
**Retorno:** `Future<Profile>` - Perfil criado com ID.

#### Future<void> updateProfile(Profile profile)
Atualiza os dados de um perfil existente.

**Entrada:**  
- `profile (Profile)`: Perfil com alterações.  
**Retorno:** `Future<void>` - Operação assíncrona.

#### Future<void> deleteProfile(int id)
Exclui (ou marca como excluído) um perfil e realiza limpeza de dados relacionados se necessário.

**Entrada:**  
- `id (int)`: ID do perfil.  
**Retorno:** `Future<void>` - Operação assíncrona.

---

### HealthDataController
Controlador para gerenciar leituras biométricas e métricas de saúde.

**Principais métodos**

#### Future<void> addHealthData(HealthData data)
Insere um registro de dados de saúde no banco.

**Entrada:**  
- `data (HealthData)`: Objeto contendo tipo (pressão, glicose), valor, data/hora e observações.  
**Retorno:** `Future<void>` - Operação assíncrona.

#### Future<List<HealthData>> getHealthDataForProfile(int profileId, {DateTime? from, DateTime? to})
Retorna leituras filtradas por perfil e período.

**Entrada:**  
- `profileId (int)`, `from (DateTime?)`, `to (DateTime?)`.  
**Retorno:** `Future<List<HealthData>>` - Lista de leituras.

---

## Modelos (exemplos detalhados)

### ScheduledMedication
Modelo que representa um agendamento de medicação.

**Atributos (comuns):**
- `id (int?)`
- `medicamentoId (int)`
- `hora (String)` - horário no formato "HH:mm"
- `dose (double)`
- `intervalo (int)` - em minutos ou outra unidade conforme implementação
- `dias (String)` - representação dos dias da semana/periodicidade
- `dataInicio (String / DateTime?)`
- `dataFim (String / DateTime?)`
- `paraSempre (bool)` - se o agendamento não expira

**Métodos utilitários**
- `toMap()` / `fromMap(Map<String, dynamic>)` para persistência no SQLite.

---

### Medication
**Atributos:**
- `id (int?)`
- `nome (String)`
- `estoque (double)`
- `tipo (String)`
- `caminhoImagem (String?)`
- `observacao (String?)`
- `dataCriacao (String)`
- `dataAtualizacao (String)`

**Métodos:**
- `toMap()` / `fromMap(Map<String, dynamic>)`

---


