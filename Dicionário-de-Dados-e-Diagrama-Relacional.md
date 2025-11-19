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
| tipo            | TEXT    | Não      | -                  | Valor padrão                       | Tipo do medicamento (comprimido, cápsula etc.) |
| observacao      | TEXT    | Sim      | -                  | Opcional                           | Observações adicionais                         |
| caminhoImagem   | TEXT    | Sim      | -                  | Opcional                           | Caminho da imagem associada                    |
| idPerfil        | INTEGER | Não      | FK                 | Referência a `tblPerfil (id)`      | Identifica a quem pertence o medicamento       |
| deletado        | INTEGER | Não      | -                  | Valor padrão 0                     | Marca exclusão lógica                          |
| dataCriacao     | TEXT    | Não      | -                  | ISO-8601                           | Data de criação do registro                    |
| dataAtualizacao | TEXT    | Sim      | -                  | ISO-8601                           | Última atualização do registro                 |

---

## tblMedicamentosAgendados

Tabela responsável pelos horários/doses agendadas para cada medicamento.

| Nome            | Tipo    | Anulável | Atributos Especiais  | Restrições                         | Descrição                                          |
|-----------------|---------|----------|---------------------|------------------------------------|-----------------------------------------------------|
| id              | INTEGER | Não      | PK, AUTOINCREMENT   | Único                              | Identificador único do agendamento                  |
| hora            | TEXT    | Não      | -                   | Formato `HH:MM`                    | Horário previsto para uso                           |
| dose            | REAL    | Não      | -                   | Deve ser > 0                       | Dosagem da medicação                                |
| intervalo       | INTEGER | Não      | -                   | Valor em horas                     | Intervalo de repetição                              |
| dias            | INTEGER | Não      | -                   | Deve ser ≥ 0                       | Quantidade de dias de uso                           |
| observacao      | TEXT    | Sim      | -                   | Opcional                           | Observações adicionais                              |
| idMedicamento   | INTEGER | Não      | FK                  | Referência a `tblMedicamentos (id)`| Medicamento ao qual o agendamento pertence          |
| idPerfil        | INTEGER | Não      | FK                  | Referência a `tblPerfil (id)`      | Perfil ao qual o agendamento pertence               |
| idAgendamentoPai| INTEGER | Sim      | FK                  | Referência a `tblMedicamentosAgendados (id)`| Se presente, indica que esse horário foi desmembrado de outro| 
| dataInicio      | TEXT    | Sim      | -                   | ISO-8601                           | Data de início do ciclo de doses                    |
| dataFim         | TEXT    | Sim      | -                   | ISO-8601                           | Data de término do ciclo de doses                   |
| paraSempre      | INTEGER | Não      | -                   | Valor padrão 0 (booleano 0/1)      | Indica se o agendamento é recorrente indefinidamente|
| deletado        | INTEGER | Não      | -                   | Valor padrão 0                     | Exclusão lógica                                     |
| dataCriacao     | TEXT    | Não      | -                   | ISO-8601                           | Data de criação do registro                         |
| dataAtualizacao | TEXT    | Sim      | -                   | ISO-8601                           | Última atualização do registro                      |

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

Tabela responsável por guardar os dados de monitoramento de saúde do usuário.

Nome | Tipo | Anulável | Atributos Especiais | Restrições | Descrição
-- | -- | -- | -- | -- | --
id | INTEGER | Não | PK, AUTOINCREMENT | Único | Identificador único do registro
idPerfil | INTEGER | Não | FK | Referência a `tblPerfil (id)` | Perfil correspondente ao registro
tipo | TEXT | Não | - | Obrigatório | Tipo do dado de saúde (ex: pressão, glicemia, etc.)
valor | REAL | Sim | - | Opcional | Valor genérico associado ao tipo, se aplicável
valorSistolica | REAL | Sim | - | Opcional | Valor da pressão sistólica
valorDiastolica | REAL | Sim | - | Opcional | Valor da pressão diastólica
unidade | TEXT | Sim | - | Opcional | Unidade de medida usada no valor (ex: mmHg, mg/dL)
observacao | TEXT | Sim | - | Opcional | Observações sobre o registro
dataRegistro | TEXT | Não | - | ISO-8601 | Data em que os dados foram registrados
deletado | INTEGER | Não | - | Valor padrão 0 | Marca de exclusão lógica
dataCriacao | TEXT | Não | - | ISO-8601 | Data de criação do registro
dataAtualizacao | TEXT | Não | - | ISO-8601 | Última atualização do registro

---

## tblEstoqueMedicamento

Tabela que contém os dados relacionados ao controle da quantidade de remédios presente no estoque.

Nome | Tipo | Anulável | Atributos Especiais | Restrições | Descrição
-- | -- | -- | -- | -- | --
id | INTEGER | Não | PK, AUTOINCREMENT | Único | Identificador único do registro
idMedicamento | INTEGER | Não | FK | Referência a `tblMedicamentos (id)` | Medicamento ao qual o controle de estoque pertence
idPerfil | INTEGER | Não | FK | Referência a `tblPerfil (id)` | Perfil responsável pelo estoque
idDoseTomada | INTEGER | Sim | - | Referência a `tblDosesTomadas (id)`| Identifica se a movimentação foi causada por uma dose
tipo | TEXT | Não | - | Obrigatório | Tipo de medicamento (ex: comprimido, cápsula, etc.)
quantidade | INTEGER | Não | - | Obrigatório, deve ser ≥ 0 | Quantidade do medicamento na movimentação
observacao | TEXT | Sim | - | Opcional | Observações sobre a movimentação
deletado | INTEGER | Não | - | Valor padrão 0 | Marca de exclusão lógica
dataCriacao | TEXT | Não | - | ISO-8601 | Data de criação do registro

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

---

## tblAnotacoes

Tabela onde são armazenadas as informações relacionadas à anotações da aplicação.

| Nome            | Tipo    | Anulável | Atributos Especiais | Restrições                                   | Descrição
|-----------------|---------|----------|---------------------|----------------------------------------------|-----------------------------------------|
|id               | INTEGER | Não      | PK, AUTOINCREMENT   | Único                                        | Identificador único da anotação         |
|idPerfil         | INTEGER | Não      | FK                  | Referência a `tblPerfil (id)`                | Perfil associado à anotação             |
|anotacao         | TEXT    | Não      | -                   | Obrigatório                                  | Texto da anotação                       |
|deletado         | INTEGER | Não      | -                   | Valor padrão 0                               | Exclusão lógica                         |
|dataCriacao      | TEXT    | Não      | -                   | ISO-8601                                     | Data de criação da anotação             | 
|dataAtualizacao  | TEXT    | Não      | -                   | ISO-8601                                     | Data da última atualização da anotação  |

---

## Configurações Locais (Fora do Banco de Dados)

Além das tabelas armazenadas no banco SQLite, o aplicativo utiliza um conjunto de informações que não são salvas no banco de dados, pois representam apenas preferências locais do usuário.

Essas configurações são armazenadas diretamente no dispositivo usando a biblioteca shared_preferences, que permite gravar dados simples no formato chave-valor. Por se tratarem de ajustes pessoais do usuário e não de dados estruturados, não fazem parte do modelo relacional e não possuem tabela no banco.


## Preferências do Aplicativo (armazenadas via shared_preferences)

### As seguintes informações são exemplos de dados armazenados localmente:

- Tema escolhido pelo usuário (claro, escuro ou seguindo o tema do sistema)

- Preferência para permitir ou não o envio de notificações

- Preferência para habilitar ou desabilitar o som das notificações

- Preferência para habilitar ou desabilitar a vibração

- Seleção de toque personalizado para alertas

- Indicação se o usuário já visualizou o tutorial inicial

- Outras preferências simples relacionadas ao comportamento visual e funcional do aplicativo

### Tecnologias Relacionadas:

- shared_preferences — responsável por armazenar as preferências locais

- flutter_local_notifications — utiliza algumas dessas preferências para configurar alertas

- jbh_ringtone — utiliza preferências de áudio e toque

#### Você pode estar consultando mais informações dessas e de outras tecnologias utilizadas clicando [aqui](https://github.com/DiogenesCasale/MeAlerte/wiki/Tecnologias).

---

# Diagrama Relacional

#### Foi desenvolvido para representar a estrutura do banco de dados de forma visual, facilitando a compreensão das relações entre as tabelas e os dados. Foi utilizado o [dbdiagram.io](https://dbdiagram.io/d) para criação do diagrama, ele permite que você visualize as tabelas, seus campos, e as relações entre elas.

Abaixo está o exemplo do código utilizado no dbdiagram.io:

```sql
Table tblPerfil {
  id INTEGER [pk, increment, not null, note: "Identificador único do perfil"]
  nome TEXT [not null, note: "Nome do perfil"]
  dataNascimento TEXT [note: "Data de nascimento do perfil (opcional)"]
  genero TEXT [note: "Gênero (Masculino, Feminino, Outro)"]
  caminhoImagem TEXT [note: "Foto associada ao perfil (opcional)"]
  deletado INTEGER [not null, default: 0, note: "Exclusão lógica (0: não deletado, 1: deletado)"]
  dataCriacao TEXT [not null, note: "Data de criação do perfil (ISO-8601)"]
  dataAtualizacao TEXT [not null, note: "Última atualização do perfil (ISO-8601)"]
  perfilPadrao INTEGER [not null, default: 0, note: "Indica o principal perfil do usuário"]
  mensagemCompartilhar TEXT [not null, default: "", note: "Mensagem padrão de compartilhamento"]

  Note: "Tabela para armazenar os dados de cada perfil de usuário"
}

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
  idAgendamentoPai INTEGER [ref: > tblMedicamentosAgendados.id, note: "Se presente, indica que esse horário foi desmembrado de outro agendamento"]
  dataInicio TEXT [note: "Data de início do ciclo de doses (ISO-8601)"]
  dataFim TEXT [note: "Data de término do ciclo de doses (ISO-8601)"]
  paraSempre INTEGER [not null, default: 0, note: "Indica se o agendamento é recorrente indefinidamente (0: não, 1: sim)"]
  deletado INTEGER [not null, default: 0, note: "Exclusão lógica (0: não deletado, 1: deletado)"]
  dataCriacao TEXT [not null, note: "Data de criação do registro (ISO-8601)"]
  dataAtualizacao TEXT [note: "Última atualização do registro (ISO-8601)"]

  Note: "Tabela para registrar os horários/doses agendadas para cada medicamento"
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

  Note: "Tabela responsável por registrar as doses marcadas como tomadas"
}

Table tblDadosSaude {
  id INTEGER [pk, increment, not null, note: "Identificador único do registro"]
  idPerfil INTEGER [not null, ref: > tblPerfil.id, note: "Perfil correspondente"]
  tipo TEXT [not null, note: "Tipo de dado (ex.: pressão arterial, glicose)"]
  valor REAL [note: "Valor da medida (opcional)"]
  valorSistolica REAL [note: "Pressão sistólica (opcional)"]
  valorDiastolica REAL [note: "Pressão diastólica (opcional)"]
  unidade TEXT [note: "Unidade de medida (ex: mmHg, mg/dL)"]
  observacao TEXT [note: "Observações adicionais (opcional)"]
  dataRegistro TEXT [not null, note: "Data em que os dados foram registrados (ISO-8601)"]
  deletado INTEGER [not null, default: 0, note: "Exclusão lógica (0: não deletado, 1: deletado)"]
  dataCriacao TEXT [not null, note: "Data de criação do dado (ISO-8601)"]
  dataAtualizacao TEXT [not null, note: "Última atualização do registro (ISO-8601)"]

  Note: "Tabela para registrar os dados de monitoramento da saúde do usuário"
}

Table tblEstoqueMedicamento {
  id INTEGER [pk, increment, not null, note: "Identificador único do registro"]
  idMedicamento INTEGER [not null, ref: > tblMedicamentos.id, note: "Medicamento correspondente"]
  idPerfil INTEGER [not null, ref: > tblPerfil.id, note: "Perfil correspondente"]
  idDoseTomada INTEGER [ref: > tblDosesTomadas.id, note: "Relacionamento com dose tomada (opcional)"]
  tipo TEXT [not null, note: "Tipo de remédio em estoque"]
  quantidade INTEGER [not null, note: "Quantidade do remédio em estoque (deve ser ≥ 0)"]
  observacao TEXT [note: "Observações sobre a movimentação (opcional)"]
  deletado INTEGER [not null, default: 0, note: "Exclusão lógica (0: não deletado, 1: deletado)"]
  dataCriacao TEXT [not null, note: "Data de criação do estoque (ISO-8601)"]

  Note: "Tabela para registrar o controle de estoque de medicamentos"
}

Table tblNotificacoes {
  id INTEGER [pk, increment, not null, note: "Identificador único da notificação"]
  idPerfil INTEGER [not null, ref: > tblPerfil.id, note: "Perfil correspondente"]
  idAgendamento INTEGER [not null, ref: > tblMedicamentosAgendados.id, note: "Agendamento correspondente"]
  horarioAgendado TEXT [not null, note: "Horário que a notificação aparece (HH:MM)"]
  titulo TEXT [not null, note: "Título da notificação"]
  mensagem TEXT [not null, note: "Mensagem apresentada pela notificação"]
  lida INTEGER [not null, default: 0, note: "Indica se a notificação foi lida (0: não, 1: sim)"]
  deletado INTEGER [not null, default: 0, note: "Exclusão lógica (0: não deletado, 1: deletado)"]
  dataCriacao TEXT [not null, note: "Data de criação da notificação (ISO-8601)"]

  Note: "Tabela onde são armazenadas as notificações da aplicação"
}

Table tblAnotacoes {
  id INTEGER [pk, increment, not null, note: "Identificador único da anotação"]
  idPerfil INTEGER [not null, ref: > tblPerfil.id, note: "Perfil associado à anotação"]
  anotacao TEXT [not null, note: "Texto da anotação"]
  deletado INTEGER [not null, default: 0, note: "Exclusão lógica (0: não deletado, 1: deletado)"]
  dataCriacao TEXT [not null, note: "Data de criação da anotação (ISO-8601)"]
  dataAtualizacao TEXT [not null, note: "Última atualização da anotação (ISO-8601)"]

  Note: "Tabela onde são armazenadas as anotações da aplicação"
}

```
Atualmente o sistema possui sete tabelas: tblMedicamentos, tblMedicamentosAgendados, tblPerfil, tblDosesTomadas, tblEstoqueMedicamento, tblNotificacoes, tblDadosSaude.

Abaixo está exemplificado o Diagrama Relacional com as tabelas existentes no sistema: 

<img width="1213" height="1158" alt="Diagrama_Relacional" src="https://github.com/user-attachments/assets/6f77478f-7c67-4c30-83b0-fb1a52536615" />

**OBS:** A letra N foi representada pelo asterisco(*) na imagem.

# Relacionamentos entre Tabelas

### **tblMedicamentos ↔ tblMedicamentosAgendados**
- **Relacionamento 1 para N**.
- Um medicamento pode ter vários agendamentos associados a ele, mas cada agendamento se refere a um único medicamento.
- **Chave estrangeira**: `idMedicamento` em `tblMedicamentosAgendados` referencia a chave primária `id` de `tblMedicamentos`.

---

### **tblPerfil ↔ tblMedicamentosAgendados**
- **Relacionamento 1 para N**.
- Um perfil pode ter vários agendamentos de medicamentos, mas cada agendamento pertence a apenas um perfil (usuário).
- **Chave estrangeira**: `idPerfil` em `tblMedicamentosAgendados` e em `tblMedicamentos` faz referência à chave primária `id` de `tblPerfil`.

---

### **tblPerfil ↔ tblDosesTomadas**
- **Relacionamento 1 para N**.
- Um perfil (usuário) pode ter várias doses tomadas registradas, mas cada dose tomada está associada a um único perfil.
- **Chave estrangeira**: `idPerfil` em `tblDosesTomadas` faz referência à chave primária `id` de `tblPerfil`.

---

### **tblMedicamentosAgendados ↔ tblDosesTomadas**
- **Relacionamento 1 para N**.
- Um agendamento de medicamento pode ter vários registros de doses tomadas, mas cada registro de dose está associado a apenas um agendamento.
- **Chave estrangeira**: `idAgendamento` em `tblDosesTomadas` faz referência à chave primária `id` de `tblMedicamentosAgendados`.

---

### **tblPerfil ↔ tblMedicamentos**
- **Relacionamento 1 para N**.
- Cada perfil (usuário) pode ter vários medicamentos associados, mas cada medicamento pertence a apenas um perfil.
- **Chave estrangeira**: `idPerfil` em `tblMedicamentos` faz referência à chave primária `id` de `tblPerfil`.

---

### **tblMedicamentos ↔ tblEstoqueMedicamento**
- **Relacionamento 1 para N**.
- Um medicamento pode ter várias entradas no estoque, mas cada entrada no estoque refere-se a um único medicamento.
- **Chave estrangeira**: `idMedicamento` em `tblEstoqueMedicamento` faz referência à chave primária `id` de `tblMedicamentos`.

---

### **tblPerfil ↔ tblEstoqueMedicamento**
- **Relacionamento 1 para N**.
- Cada perfil (usuário) pode ter várias entradas no estoque de medicamentos, mas cada entrada no estoque pertence a um único perfil.
- **Chave estrangeira**: `idPerfil` em `tblEstoqueMedicamento` faz referência à chave primária `id` de `tblPerfil`.

---

### **tblMedicamentosAgendados ↔ tblNotificacoes**
- **Relacionamento 1 para N**.
- Cada agendamento de medicamento pode gerar várias notificações associadas, mas cada notificação está vinculada a um único agendamento.
- **Chave estrangeira**: `idAgendamento` em `tblNotificacoes` faz referência à chave primária `id` de `tblMedicamentosAgendados`.

---

### **tblPerfil ↔ tblNotificacoes**
- **Relacionamento 1 para N**.
- Um perfil (usuário) pode ter várias notificações relacionadas a diferentes agendamentos e eventos, mas cada notificação se refere a um único perfil.
- **Chave estrangeira**: `idPerfil` em `tblNotificacoes` faz referência à chave primária `id` de `tblPerfil`.

---

### **tblPerfil ↔ tblDadosSaude**
- **Relacionamento 1 para N**.
- Um perfil pode ter vários registros de dados de saúde, mas cada dado de saúde está associado a um único perfil.
- **Chave estrangeira**: `idPerfil` em `tblDadosSaude` faz referência à chave primária `id` de `tblPerfil`.
