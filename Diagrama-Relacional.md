#### O Diagrama Relacional foi desenvolvido para representar a estrutura do banco de dados de forma visual, facilitando a compreensão das relações entre as tabelas e os dados. Foi utilizado o [dbdiagram.io](https://dbdiagram.io/d) para criação do diagrama, ele permite que você visualize as tabelas, seus campos, e as relações entre elas.

Abaixo está o exemplo do código utilizado no dbdiagram.io:

```sql
Table tblMedicamentos {
  id INTEGER [pk, increment, not null, note: "Identificador único do medicamento"]
  nome TEXT [not null, note: "Nome do medicamento (mínimo 1 caractere)"]
  quantidade INTEGER [not null, note: "Quantidade em estoque (deve ser ≥ 0)"]
  observacao TEXT [note: "Observações adicionais (opcional)"]
  data_criacao TEXT [not null, note: "Formato: YYYY-MM-DD HH:MM:SS"]

  Note: "Tabela referente a um medicamento do sistema"
}

Table tblMedicamentosAgendados {
  id INTEGER [pk, increment, not null, note: "Identificador único do agendamento"]
  hora TEXT [not null, note: "Formato HH:MM (24h), obrigatório"]
  dose TEXT [not null, note: "Dosagem a ser tomada (ex.: 500mg, 1 comprimido)"]
  intervalo INTEGER [not null, note: "Intervalo em horas entre doses"]
  dias INTEGER [not null, note: "Quantidade de dias de uso do medicamento (≥ 0)"]
  observacao TEXT [note: "Observações adicionais (opcional)"]
  medicamento_id INTEGER [ref: > tblMedicamentos.id, not null, note: "Referência ao medicamento correspondente"]
  data_criacao TEXT [not null, note: "Formato: YYYY-MM-DD HH:MM:SS"]

  Note: "Tabela para guardar a relação entre agendamento e medicamento"
}
```
Atualmente o sistema possui apenas duas tabelas: tblMedicamentos e tblMedicamentosAgendados.

Abaixo está exemplificado o Diagrama Relacional das duas tabelas existentes do sistema: 

<img width="928" height="425" alt="ImagemDiagramaRelacional" src="https://github.com/user-attachments/assets/a268a437-4e23-4566-8a51-f43d19d3c79f" />

#### Essas tabelas representam os dados principais do aplicativo, com tblMedicamentos guardando informações sobre os medicamentos e tblMedicamentosAgendados gerenciando os agendamentos de medicação dos usuários.

O relacionamento entre as tabelas tblMedicamentos e tblMedicamentosAgendados é de 1 para N (A letra N foi representada pelo asterisco(*) na imagem). Esse tipo de relacionamento indica "um para muitos", isso significa que um medicamento pode ter vários agendamentos, mas cada agendamento está associado a apenas um medicamento. Pode ser identificado esse detalhe através da referência do campo medicamento_id na tabela tblMedicamentosAgendados à chave primária id na tabela tblMedicamentos.

Para mais detalhes sobre os campos de cada tabela, consulte o [Dicionário de Dados](https://github.com/DiogenesCasale/MeAlerte/wiki/Dicion%C3%A1rio-de-dados). O dicionário descreve todos os atributos e as restrições de cada campo, ajudando no entendimento da estrutura e das regras do banco de dados.