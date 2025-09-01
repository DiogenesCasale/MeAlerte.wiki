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

#### HomeScreen
Classe responsável pela construção da tela principal (dashboard) do aplicativo.
##### **Métodos**
###### `Widget build(BuildContext context)`
Constrói e retorna a árvore de widgets que compõe a interface visual da tela. A tela contém atalhos para as principais funcionalidades e um resumo de atividades.
- **Entrada:**
    - `context` (BuildContext): O contexto de construção do Flutter.
- **Retorno:** `Widget`: A tela renderizada.

#### MedicationListScreen
Classe responsável por exibir a lista de agendamentos de medicamentos para o dia atual.
##### **Métodos**
###### `Widget build(BuildContext context)`
Constrói a interface da tela, que observa o `MedicationController` para exibir uma lista de doses agrupadas por horário. Permite interações como marcar uma dose como tomada.
- **Entrada:**
    - `context` (BuildContext): O contexto de construção do Flutter.
- **Retorno:** `Widget`: A tela renderizada.

#### AddMedicationScreen
Classe responsável por exibir o formulário de cadastro de um novo tratamento.
##### **Métodos**
###### `Widget build(BuildContext context)`
Constrói a interface do formulário, que permite ao usuário selecionar um medicamento, definir a dose, frequência e duração do tratamento.
- **Entrada:**
    - `context` (BuildContext): O contexto de construção do Flutter.
- **Retorno:** `Widget`: A tela renderizada.