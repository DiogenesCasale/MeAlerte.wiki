<img width="913" height="800" alt="image" src="https://github.com/user-attachments/assets/51a96b89-40d6-4664-8101-61c6cd969a3a" />

[Para uma melhor visualização, clique aqui.](https://www.figma.com/board/UIuydy7kxZVZXuYVY1NYi9/DIAGRAMA-DE-CLASSES?node-id=0-1&t=34ImIT8TJ0FU88SR-1)
## 🏠 Estrutura Principal

### MeAlerteApp
Classe que representa o widget raiz da aplicação.

**Descrição:**  
É um `StatelessWidget` que configura o `GetMaterialApp`, base para toda a navegação, gerenciamento de estado e temas usando o pacote **GetX**.

**Métodos:**
- `Widget build(BuildContext context)`: Constrói o widget principal e define o tema claro/escuro, título e tela inicial (`SplashScreen`).

---

### SplashScreen / _SplashScreenState
Tela inicial exibida ao abrir o aplicativo.

**Descrição:**  
`SplashScreen` é um `StatefulWidget` que mostra o logo e o nome do app com animações de fade e escala, redirecionando o usuário após alguns segundos para o layout principal (`MainLayout`).

**Principais Métodos:**
- `initState()`: Inicializa as animações.
- `_startSplashScreen()`: Aguarda o tempo definido e redireciona o usuário.
- `build(BuildContext context)`: Constrói a interface com animações.
- `dispose()`: Libera o controlador de animação.

---

## 🖥️ Telas (Views / Screens)

Incluem todas as telas principais do app, responsáveis pela interação do usuário.

### AddScheduleScreen / _AddScheduleScreenState
Tela para adicionar novos agendamentos de medicamentos.

**Funções Principais:**
- Permite inserir medicamento, horário e frequência.
- Valida campos e salva no banco via `SchedulesController`.

---

### EditScheduleScreen / _EditScheduleScreenState
Tela para editar agendamentos existentes.

**Funções Principais:**
- Carrega dados atuais do agendamento.
- Permite editar e atualizar via `SchedulesController`.

---

### ScheduleListScreen
Lista todos os agendamentos ativos e concluídos.

**Funções:**
- Exibe lista com filtros e opções de edição/exclusão.
- Usa `ListView.builder` e `SchedulesController` para atualização em tempo real.

---

### AddMedicationScreen / _AddMedicationScreenState
Tela para cadastrar novos medicamentos.

**Funções:**
- Campos: nome, dosagem, tipo e quantidade.
- Salva via `MedicationController`.
- Exibe feedback visual com SnackBars.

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


