# Base de Dados

A base de dados do sistema possui o nome `app_remedio_v4.db`.  
Ela é implementada em **SQLite**, um banco leve e embarcado, ideal para aplicações móveis offline.  

O acesso ao banco é feito diretamente pelo aplicativo **Flutter**, usando a biblioteca **sqflite** para manipulação dos dados.  
Dessa forma, **não há necessidade de usuário, senha ou configuração de servidor** — cada instalação do app tem seu próprio arquivo de banco de dados.

---

# Tabelas

A seguir, o dicionário de dados atualizado com base na implementação atual.

---

## tblMedicamentos

Tabela responsável por armazenar os medicamentos cadastrados pelo usuário.

| Nome            | Tipo    | Anulável | Atributos Especiais | Restrições                        | Descrição                                      |
|-----------------|---------|----------|--------------------|------------------------------------|------------------------------------------------|
| id              | INTEGER | Não      | PK, AUTOINCREMENT  | Único                              | Identificador único do medicamento             |
| nome            | TEXT    | Não      | -                  | Obrigatório, mínimo 1 caractere    | Nome do medicamento                            |
| estoque         | INTEGER | Não      | -                  | Deve ser ≥ 0                       | Quantidade disponível                          |
| tipo            | TEXT    | Não      | -                  | Valor padrão `'comprimido'`        | Tipo do medicamento (comprimido, cápsula etc.) |
| observacao      | TEXT    | Sim      | -                  | Opcional                           | Observações adicionais                         |
| caminhoImagem   | TEXT    | Sim      | -                  | Opcional                           | Caminho da imagem associada                    |
| idPerfil        | INTEGER | Não      | FK                 | Referência a `tblPerfil (id)`      | Identifica a quem pertence o medicamento       |
| deletado        | INTEGER | Não      | -                  | Valor padrão 0                     | Marca exclusão lógica                          |
| dataCriacao     | TEXT    | Não      | -                  | ISO-8601                           | Data de criação do registro                    |
| dataAtualizacao | TEXT    | Sim      | -                  | ISO-8601                           | Última atualização do registro                 |

---

## tblMedicamentosAgendados

Tabela responsável pelos horários/doses agendadas para cada medicamento.

| Nome            | Tipo    | Anulável | Atributos Especiais| Restrições                        | Descrição                                            |
|-----------------|---------|----------|--------------------|------------------------------------|------------------------------------------------------|
| id              | INTEGER | Não      | PK, AUTOINCREMENT  | Único                              | Identificador único do agendamento                   |
| hora            | TEXT    | Não      | -                  | Formato `HH:MM`                    | Horário previsto para uso                            |
| dose            | REAL    | Não      | -                  | Deve ser > 0                       | Dosagem da medicação                                 |
| intervalo       | INTEGER | Não      | -                  | Valor em horas                     | Intervalo de repetição                               |
| dias            | INTEGER | Não      | -                  | Deve ser ≥ 0                       | Quantidade de dias de uso                            |
| observacao      | TEXT    | Sim      | -                  | Opcional                           | Observações adicionais                               |
| idMedicamento   | INTEGER | Não      | FK                 | Referência a `tblMedicamentos (id)`| Medicamento ao qual o agendamento pertence           |
| idPerfil        | INTEGER | Não      | FK                 | Referência a `tblPerfil (id)`      | Perfil ao qual o agendamento pertence                |
| dataInicio      | TEXT    | Sim      | -                  | ISO-8601                           | Data de início do ciclo de doses                     |
| dataFim         | TEXT    | Sim      | -                  | ISO-8601                           | Data de término do ciclo de doses                    |
| paraSempre      | INTEGER | Não      | -                  | Valor padrão 0 (booleano 0/1)      | Indica se o agendamento é recorrente indefinidamente |
| deletado        | INTEGER | Não      | -                  | Valor padrão 0                     | Exclusão lógica                                      |
| dataCriacao     | TEXT    | Não      | -                  | ISO-8601                           | Data de criação do registro                          |
| dataAtualizacao | TEXT    | Sim      | -                  | ISO-8601                           | Última atualização do registro                       |

---

## tblPerfil

Tabela responsável por armazenar os dados de cada perfil do usuário.

| Nome                | Tipo    | Anulável | Atributos Especiais | Restrições          | Descrição                               |
|---------------------|---------|----------|---------------------|---------------------|-----------------------------------------|
| id                  | INTEGER | Não      | PK, AUTOINCREMENT   | Único               | Identificador único do perfil           |
| nome                | TEXT    | Não      | -                   | Obrigatório         | Nome do perfil                          |
| dataNascimento      | TEXT    | Sim      | -                   | Opcional            | Data de nascimento                      |
| genero              | TEXT    | Sim      | -                   | Opcional            | Gênero (Masculino,Feminino,Outro)       |
| caminhoImagem       | TEXT    | Sim      | -                   | Opcional            | Foto associada ao perfil                |
| deletado            | INTEGER | Não      | -                   | Valor padrão 0      | Exclusão lógica                         |
| dataCriacao         | TEXT    | Não      | -                   | ISO-8601            | Data de criação do perfil               |
| dataAtualizacao     | TEXT    | Não      | -                   | ISO-8601            | Última atualização do perfil            |
| perfilPadrao        | INTEGER | Não      | -                   | Valor padrão 0      | Indica o principal perfil do usuário    |
| mensagemCompartilhar| TEXT    | Não      | -                   | Valor padrão ''     | Mensagem                                |

---

## tblDosesTomadas

Tabela responsável por registrar as doses marcadas como tomadas, referenciando a tblMedicamentosAgendados e tblPerfil.

| Nome            | Tipo    | Anulável | Atributos Especiais | Restrições                                   | Descrição                               |
|-----------------|---------|----------|---------------------|----------------------------------------------|-----------------------------------------|
| id              | INTEGER | Não      | PK, AUTOINCREMENT   | Único                                        | Identificador único do registro         |
| idAgendamento   | INTEGER | Não      | FK                  | Referência a `tblMedicamentosAgendados (id)` | Agendamento correspondente              |
| idPerfil        | INTEGER | Não      | FK                  | Referência a `tblPerfil (id)`                | Perfil que tomou a dose                 |
| dataTomada      | TEXT    | Não      | -                   | ISO-8601                                     | Data em que a dose foi tomada           |
| horarioTomada   | TEXT    | Não      | -                   | HH:MM                                        | Horário real em que a dose foi tomada   |
| horarioAgendado | TEXT    | Não      | -                   | HH:MM                                        | Horário previsto originalmente          |
| observacao      | TEXT    | Sim      | -                   | Opcional                                     | Observação sobre a dose (ex.: atraso)   |
| deletado        | INTEGER | Não      | -                   | Valor padrão 0                               | Exclusão lógica                         |
| dataCriacao     | TEXT    | Não      | -                   | ISO-8601                                     | Data de criação do registro             |
| dataAtualizacao | TEXT    | Não      | -                   | ISO-8601                                     | Última atualização do registro          |

---

## tblDadosSaude

Tabela responsável por guardar os dados de monitoramento da saúde do usuário.

| Nome            | Tipo    | Anulável | Atributos Especiais | Restrições                                   | Descrição                               |
|-----------------|---------|----------|---------------------|----------------------------------------------|-----------------------------------------|
| id              | INTEGER | Não      | PK, AUTOINCREMENT   | Único                                        | Identificador único do registro         |
| idPerfil        | INTEGER | Não      | FK                  | Referência a `tblPerfil (id)`                | Perfil correspondente                   |
| tipo            | TEXT    | Não      | -                   | Obrigatório                                  |                                         |
| valor           | REAL    | Sim      | -                   | Opcional                                     |                                         |
| valorSistolica  | REAL    | Sim      | -                   | Opcional                                     | Medida da pressão do usuário            |
| valorDiastolica | REAL    | Sim      | -                   | Opcional                                     | Medida da pressão do usuário            |
| unidade         | TEXT    | Sim      | -                   | Opcional                                     |                                         |
| observacao      | TEXT    | Sim      | -                   | Opcional                                     | Observações sobre o registro feito      |
| dataRegistro    | TEXT    | Não      | -                   | ISO-8601                                     | Data em que os dados foram registrados  |
| deletado        | INTEGER | Não      | -                   | Valor padrão 0                               | Exclusão lógica                         |
| dataCriacao     | TEXT    | Não      | -                   | ISO-8601                                     | Data de criação do dado                 |
| dataAtualizacao | TEXT    | Não      | -                   | ISO-8601                                     | Última atualização do registro          |

---

## tblEstoqueMedicamento

Tabela que contém os dados relacionados ao controle da quantidade de remédios presente no estoque.

| Nome            | Tipo    | Anulável | Atributos Especiais | Restrições                                   | Descrição                               |
|-----------------|---------|----------|---------------------|----------------------------------------------|-----------------------------------------|
| id              | INTEGER | Não      | PK, AUTOINCREMENT   | Único                                        | Identificador único do registro         |
| idMedicamento   | INTEGER | Não      | FK                  | Referência a `tblMedicamentos (id)`          | Medicamento correspondente              |
| idPerfil        | INTEGER | Não      | FK                  | Referência a `tblPerfil (id)`                | Perfil correspondente                   |
| idDoseTomada    | INTEGER | Sim      | -                   |                                              |                                         |
| tipo            | TEXT    | Não      | -                   | Obrigatório                                  | Tipo de remédio em estoque              |
| quantidade      | INTEGER | Não      | -                   | Obrigatório                                  | quantidade do remédio em estoque        |
| deletado        | INTEGER | Não      | -                   | Valor padrão 0                               | Exclusão lógica                         |
| dataCriacao     | TEXT    | Não      | -                   | ISO-8601                                     | Data de criação do estoque              |

---

## tblNotificacoes

Tabela onde são armazenadas as informações relacionadas à notificações da aplicação.

| Nome            | Tipo    | Anulável | Atributos Especiais | Restrições                                   | Descrição                               |
|-----------------|---------|----------|---------------------|----------------------------------------------|-----------------------------------------|
| id              | INTEGER | Não      | PK, AUTOINCREMENT   | Único                                        | Identificador único do registro         |
| idPerfil        | INTEGER | Não      | FK                  | Referência a `tblPerfil (id)`                | Perfil correspondente                   |
| idAgendamento   | INTEGER | Não      | FK                  | Referência a `tblMedicamentosAgendados (id)` | Agendamento correspondente              |
| horarioAgendado | TEXT    | Não      | -                   | HH:MM                                        | Horário que a notificação aparece       |
| titulo          | TEXT    | Não      | -                   | Obrigatório                                  | Nome dado à notificação                 |
| mensagem        | TEXT    | Não      | -                   | Obrigatório                                  | Mensagem apresentada pela notificação   |
| lida            | INTEGER | Não      | -                   | Valor padrão 0                               | Indica se a notificação foi lida ou não |
| deletado        | INTEGER | Não      | -                   | Valor padrão 0                               | Exclusão lógica                         |
| dataCriacao     | TEXT    | Não      | -                   | ISO-8601                                     | Data de criação da notificação          |


# Diagrama Relacional

#### Foi desenvolvido para representar a estrutura do banco de dados de forma visual, facilitando a compreensão das relações entre as tabelas e os dados. Foi utilizado o [dbdiagram.io](https://dbdiagram.io/d) para criação do diagrama, ele permite que você visualize as tabelas, seus campos, e as relações entre elas.

Abaixo está o exemplo do código utilizado no dbdiagram.io:

```sql
Table tblMedicamentos {
  id INTEGER [pk, increment, not null, note: "Identificador único do medicamento"]
  nome TEXT [not null, note: "Nome do medicamento (mínimo 1 caractere)"]
  estoque INTEGER [not null, note: "Quantidade disponível, deve ser ≥ 0"]
  tipo TEXT [not null, default: "comprimido", note: "Tipo do medicamento (comprimido, cápsula etc.)"]
  observacao TEXT [note: "Observações adicionais (opcional)"]
  caminhoImagem TEXT [note: "Caminho da imagem associada (opcional)"]
  idPerfil INTEGER [not null, ref: > tblPerfil.id, note: "Referência ao perfil do usuário"]
  deletado INTEGER [not null, default: 0, note: "Marca exclusão lógica (0: não deletado, 1: deletado)"]
  dataCriacao TEXT [not null, note: "Data de criação do registro (ISO-8601)"]
  dataAtualizacao TEXT [note: "Última atualização do registro (ISO-8601)"]

  Note: "Tabela referente aos medicamentos cadastrados pelo usuário"
}

Table tblMedicamentosAgendados {
  id INTEGER [pk, increment, not null, note: "Identificador único do agendamento"]
  hora TEXT [not null, note: "Formato HH:MM (24h), horário previsto para uso"]
  dose REAL [not null, note: "Dosagem da medicação, deve ser > 0"]
  intervalo INTEGER [not null, note: "Intervalo em horas entre doses"]
  dias INTEGER [not null, note: "Quantidade de dias de uso (≥ 0)"]
  observacao TEXT [note: "Observações adicionais (opcional)"]
  idMedicamento INTEGER [not null, ref: > tblMedicamentos.id, note: "Referência ao medicamento correspondente"]
  idPerfil INTEGER [not null, ref: > tblPerfil.id, note: "Referência ao perfil do usuário"]
  dataInicio TEXT [note: "Data de início do ciclo de doses (ISO-8601)"]
  dataFim TEXT [note: "Data de término do ciclo de doses (ISO-8601)"]
  paraSempre INTEGER [not null, default: 0, note: "Indica se o agendamento é recorrente indefinidamente (0: não, 1: sim)"]
  deletado INTEGER [not null, default: 0, note: "Exclusão lógica (0: não deletado, 1: deletado)"]
  dataCriacao TEXT [not null, note: "Data de criação do registro (ISO-8601)"]
  dataAtualizacao TEXT [note: "Última atualização do registro (ISO-8601)"]

  Note: "Tabela para registrar os horários/doses agendadas para cada medicamento"
}

Table tblPerfil {
  id INTEGER [pk, increment, not null, note: "Identificador único do perfil"]
  nome TEXT [not null, note: "Nome do perfil"]
  dataNascimento TEXT [note: "Data de nascimento do perfil (opcional)"]
  genero TEXT [note: "Gênero (Masculino, Feminino, Outro)"]
  caminhoImagem TEXT [note: "Foto associada ao perfil (opcional)"]
  deletado INTEGER [not null, default: 0, note: "Exclusão lógica (0: não deletado, 1: deletado)"]
  dataCriacao TEXT [not null, note: "Data de criação do perfil (ISO-8601)"]
  dataAtualizacao TEXT [not null, note: "Última atualização do perfil (ISO-8601)"]

  Note: "Tabela para armazenar os dados de cada perfil de usuário"
}

Table tblDosesTomadas {
  id INTEGER [pk, increment, not null, note: "Identificador único do registro"]
  idAgendamento INTEGER [not null, ref: > tblMedicamentosAgendados.id, note: "Referência ao agendamento correspondente"]
  idPerfil INTEGER [not null, ref: > tblPerfil.id, note: "Perfil que tomou a dose"]
  dataTomada TEXT [not null, note: "Data em que a dose foi tomada (ISO-8601)"]
  horarioTomada TEXT [not null, note: "Horário real em que a dose foi tomada (HH:MM)"]
  horarioAgendado TEXT [not null, note: "Horário agendado original para a dose (HH:MM)"]
  observacao TEXT [note: "Observação sobre a dose (opcional, ex.: atraso)"]
  deletado INTEGER [not null, default: 0, note: "Exclusão lógica (0: não deletado, 1: deletado)"]
  dataCriacao TEXT [not null, note: "Data de criação do registro (ISO-8601)"]
  dataAtualizacao TEXT [not null, note: "Última atualização do registro (ISO-8601)"]

  Note: "Tabela responsável por registrar as doses marcadas como tomadas, referenciando a tblMedicamentosAgendados e tblPerfil."
}
```
Atualmente o sistema possui sete tabelas: tblMedicamentos, tblMedicamentosAgendados, tblPerfil, tblDosesTomadas, tblDadosSaude, tblEstoqueMedicamentos e tblNotificações.

Abaixo está exemplificado o Diagrama Relacional com as tabelas existentes no sistema: 

<img width="1341" height="1064" alt="diagrama" src="https://github.com/user-attachments/assets/9298a126-3d9e-42f7-a98b-5198bd22a036" />

**OBS:** A letra N foi representada pelo asterisco(*) na imagem.

## Relacionamentos

1. tblMedicamentos ↔ tblMedicamentosAgendados: O relacionamento entre tblMedicamentos e tblMedicamentosAgendados é de 1 para N. Isso significa que um medicamento pode ter vários agendamentos, mas cada agendamento está associado a apenas um medicamento. Esse vínculo é feito pela chave estrangeira medicamento_id na tabela tblMedicamentosAgendados, que referencia a chave primária id na tabela tblMedicamentos.
2. tblPerfil ↔ tblMedicamentosAgendados: Existe um relacionamento de 1 para N entre tblPerfil e tblMedicamentosAgendados, ou seja, um perfil (usuário) pode ter vários agendamentos de medicamentos, mas cada agendamento está associado a apenas um perfil. Esse vínculo é feito pela chave estrangeira idPerfil em ambas as tabelas tblMedicamentosAgendados e tblMedicamentos, garantindo que os agendamentos sejam específicos para cada usuário.
3. tblPerfil ↔ tblDosesTomadas: O relacionamento entre tblPerfil e tblDosesTomadas é de 1 para N. Isso significa que um perfil (usuário) pode ter várias doses registradas, mas cada dose tomada está associada a um único perfil. Esse vínculo é feito pela chave estrangeira idPerfil na tabela tblDosesTomadas.
4. tblMedicamentosAgendados ↔ tblDosesTomadas: A relação entre tblMedicamentosAgendados e tblDosesTomadas é de 1 para N. Ou seja, um agendamento pode ter vários registros de doses tomadas, mas cada registro de dose está associado a apenas um agendamento. Esse vínculo é feito através da chave estrangeira idAgendamento na tabela tblDosesTomadas, que faz referência à chave primária id da tabela tblMedicamentosAgendados.
5. tblPerfil ↔ tblMedicamentos: Relacionamento 1 para N, indicando que cada perfil pode possuir diversos remédios, mas cada remédio deve ser apenas de um perfil. Esse vínculo é feito através da chave estrangeira idPerfil na tabela tblMedicamentos, que faz referência à chave primária id da tabela tblPerfil.

Para mais detalhes sobre os campos de cada tabela, consulte o [Dicionário de Dados](https://github.com/DiogenesCasale/MeAlerte/wiki/Dicion%C3%A1rio-de-dados). O dicionário descreve todos os atributos e as restrições de cada campo, ajudando no entendimento da estrutura e das regras do banco de dados.