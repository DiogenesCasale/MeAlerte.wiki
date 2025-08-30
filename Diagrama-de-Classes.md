# Sistema ExemploAula1

A imagem a seguir apresenta o diagrama de classes do sistema desenvolvido.

![Diagrama de Classes](image)

## Classes
### Medication
Classe que representa um medicamento no sistema.

**Atributos**

- `id` (inteiro, opcional): Identificador único do medicamento.
- `nome` (string): Nome do medicamento.
- `quantidadeEstoque` (inteiro): Quantidade disponível no estoque.
- `observacao` (string, opcional): Observações adicionais sobre o medicamento.

**Construtores e métodos**

- `Medication({this.id, required this.nome, required this.quantidadeEstoque, this.observacao})`: Construtor principal para criação de um objeto `Medication`.

- `static Medication fromMap(Map<String, dynamic> map)`: Construtor que cria um objeto `Medication` a partir de um `Map`, normalmente utilizado para ler dados do banco de dados.

- `Map<String, dynamic> toMap()`: Converte o objeto `Medication` em um `Map`, útil para salvar no banco de dados.

- `Medication copyWith({int? id})`: Cria uma cópia do objeto, permitindo substituir o `id` se necessário.

### Treatment
Classe que representa um tratamento de medicamento no sistema.

**Atributos**

- `id` (inteiro, opcional): Identificador único do tratamento.
- `medicamentoId` (inteiro): ID do medicamento associado ao tratamento.
- `dose` (string): Dose a ser administrada.
- `dataHoraInicio` (string): Data e hora de início do tratamento (formato ISO: `YYYY-MM-DDTHH:MM:SS`).
- `intervaloHoras` (inteiro): Intervalo entre doses em horas.
- `duracaoDias` (inteiro): Duração do tratamento em dias.
- `medicationName` (string, opcional): Nome do medicamento (utilizado para exibição).

**Construtores e métodos**

- `Treatment({this.id, required this.medicamentoId, required this.dose, required this.dataHoraInicio, required this.intervaloHoras, required this.duracaoDias, this.medicationName})`: Construtor principal.

- `Map<String, dynamic> toMap()`: Converte o objeto `Treatment` em um `Map`, útil para salvar no banco de dados.

- `static Treatment fromMapWithMedication(Map<String, dynamic> map)`: Construtor que cria um objeto `Treatment` a partir de um `Map`, incluindo o nome do medicamento.

- `Treatment copyWith({int? id, int? medicamentoId})`: Cria uma cópia do objeto, permitindo substituir `id` ou `medicamentoId` se necessário.

### DatabaseController
Classe responsável por gerenciar a conexão com o banco de dados SQLite e realizar operações de CRUD para medicamentos, tratamentos e histórico de doses.

**Atributos**

- `instance` (DatabaseController): Instância singleton da classe.
- `_database` (Database?, privado): Referência ao banco de dados SQLite.

**Construtores**

- `DatabaseController._init()`: Construtor privado utilizado para implementar o padrão singleton.

**Métodos**

#### Inicialização do Banco

- `Future<Database> get database`: Retorna a instância do banco de dados, inicializando se necessário.
- `Future<Database> _initDB(String filePath)`: Inicializa o banco de dados no caminho especificado.
- `Future _createDB(Database db, int version)`: Cria as tabelas do banco de dados:
  - `medicamentos`: armazena o estoque de medicamentos.
  - `tratamentos`: armazena os tratamentos prescritos.
  - `doses_historico`: registra o histórico de doses tomadas.

#### Métodos para Medicamentos

- `Future<Medication> createMedication(Medication medication)`: Adiciona um medicamento no banco e retorna o objeto com o `id` gerado.
- `Future<List<Medication>> getAllMedications()`: Retorna a lista de todos os medicamentos ordenados pelo nome.

#### Métodos para Tratamentos

- `Future<Treatment> createTreatment(Treatment treatment)`: Adiciona um tratamento no banco e retorna o objeto com o `id` gerado.

#### Métodos para Histórico de Doses

- `Future<void> markDoseAsTaken(int treatmentId, DateTime scheduledTime)`: Marca uma dose como tomada, registrando a data/hora real.
- `Future<Set<String>> getTakenDosesForToday()`: Retorna um conjunto de doses tomadas no dia atual, usando chaves únicas no formato `treatmentId_dataHora`.

#### Lógica Principal de Doses Agendadas

- `Future<Map<String, List<ScheduledDose>>> getGroupedScheduledDosesForToday()`: Gera todas as doses do dia atual, agrupadas por horário (`HH:mm`), indicando se a dose foi tomada (`isTaken`).

### MedicationController
Classe responsável por gerenciar o estado da interface do usuário (UI) e interagir com o `DatabaseController` para operações relacionadas a medicamentos, tratamentos e doses agendadas.

**Atributos Observáveis (para a UI)**

- `groupedDoses` (Map<String, List<ScheduledDose>>): Doses agendadas do dia, agrupadas por horário.
- `allMedications` (List<Medication>): Lista de todos os medicamentos cadastrados.
- `isLoading` (bool): Indica se os dados estão sendo carregados.

**Métodos**

- `void onInit()`: Chamado na inicialização do controller; busca os agendamentos do dia e todos os medicamentos.

- `Future<void> fetchScheduledDoses()`: Busca as doses agendadas do dia e atualiza o estado `groupedDoses`.

- `Future<void> fetchAllMedications()`: Busca todos os medicamentos cadastrados e atualiza o estado `allMedications`.

- `Future<void> addNewMedication(String name, int stock)`: Adiciona um novo medicamento ao banco e atualiza a lista de medicamentos.

- `Future<void> addTreatment(Treatment treatment)`: Adiciona um novo tratamento ao banco e atualiza as doses agendadas.

- `Future<void> markDoseAsTaken(int treatmentId, DateTime scheduledTime)`: Marca uma dose como tomada e atualiza a lista de doses agendadas.

