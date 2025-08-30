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

