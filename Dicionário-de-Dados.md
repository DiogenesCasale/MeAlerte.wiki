# 📦 Base de Dados

A base de dados do sistema possui o nome `app_remedio_v4.db`.  
Ela é implementada em **SQLite**, um banco leve e embarcado, ideal para aplicações móveis offline.  

O acesso ao banco é feito diretamente pelo aplicativo **Flutter**, usando a biblioteca **sqflite** para manipulação dos dados.  
Dessa forma, **não há necessidade de usuário, senha ou configuração de servidor** — cada instalação do app tem seu próprio arquivo de banco de dados.

---

# 🗂️ Tabelas

A seguir, o dicionário de dados atualizado com base na implementação atual.

---

## 📑 tblMedicamentos

Tabela responsável por armazenar os medicamentos cadastrados pelo usuário.

| Nome            | Tipo    | Anulável | Atributos Especiais | Restrições                          | Descrição                                      |
|-----------------|---------|----------|--------------------|-------------------------------------|------------------------------------------------|
| id              | INTEGER | Não      | PK, AUTOINCREMENT  | Único                              | Identificador único do medicamento             |
| nome            | TEXT    | Não      | -                  | Obrigatório, mínimo 1 caractere     | Nome do medicamento                            |
| estoque         | INTEGER | Não      | -                  | Deve ser ≥ 0                        | Quantidade disponível                          |
| tipo            | TEXT    | Não      | -                  | Valor padrão `'comprimido'`         | Tipo do medicamento (comprimido, cápsula etc.) |
| observacao      | TEXT    | Sim      | -                  | Opcional                           | Observações adicionais                         |
| caminhoImagem   | TEXT    | Sim      | -                  | Opcional                           | Caminho da imagem associada                    |
| idPerfil        | INTEGER | Não      | FK                 | Referência a `tblPerfil (id)`       | Identifica a quem pertence o medicamento       |
| deletado        | INTEGER | Não      | -                  | Valor padrão 0                     | Marca exclusão lógica                          |
| dataCriacao     | TEXT    | Não      | -                  | ISO-8601                           | Data de criação do registro                    |
| dataAtualizacao | TEXT    | Sim      | -                  | ISO-8601                           | Última atualização do registro                 |

---

## 📑 tblMedicamentosAgendados

Tabela responsável pelos horários/doses agendadas para cada medicamento.

| Nome            | Tipo    | Anulável | Atributos Especiais | Restrições                          | Descrição                                  |
|-----------------|---------|----------|--------------------|-------------------------------------|--------------------------------------------|
| id              | INTEGER | Não      | PK, AUTOINCREMENT  | Único                              | Identificador único do agendamento         |
| hora            | TEXT    | Não      | -                  | Formato `HH:MM`                    | Horário previsto para uso                  |
| dose            | REAL    | Não      | -                  | Deve ser > 0                        | Dosagem da medicação                       |
| intervalo       | INTEGER | Não      | -                  | Valor em horas                     | Intervalo de repetição                     |
| dias            | INTEGER | Não      | -                  | Deve ser ≥ 0                        | Quantidade de dias de uso                  |
| observacao      | TEXT    | Sim      | -                  | Opcional                           | Observações adicionais                      |
| idMedicamento   | INTEGER | Não      | FK                 | Referência a `tblMedicamentos (id)` | Medicamento ao qual o agendamento pertence |
| idPerfil        | INTEGER | Não      | FK                 | Referência a `tblPerfil (id)`       | Perfil ao qual o agendamento pertence      |
| dataInicio      | TEXT    | Sim      | -                  | ISO-8601                           | Data de início do ciclo de doses           |
| dataFim         | TEXT    | Sim      | -                  | ISO-8601                           | Data de término do ciclo de doses          |
| paraSempre      | INTEGER | Não      | -                  | Valor padrão 0 (booleano 0/1)       | Indica se o agendamento é recorrente indefinidamente |
| deletado        | INTEGER | Não      | -                  | Valor padrão 0                     | Exclusão lógica                             |
| dataCriacao     | TEXT    | Não      | -                  | ISO-8601                           | Data de criação do registro                |
| dataAtualizacao | TEXT    | Sim      | -                  | ISO-8601                           | Última atualização do registro             |

---

## 📑 tblPerfil

Tabela para gerenciamento dos perfis de usuário (ex.: diferentes pessoas no mesmo app).

| Nome            | Tipo    | Anulável | Atributos Especiais | Restrições             | Descrição                              |
|-----------------|---------|----------|--------------------|----------------------|----------------------------------------|
| id              | INTEGER | Não      | PK, AUTOINCREMENT  | Único               | Identificador único do perfil          |
| nome            | TEXT    | Não      | -                  | Obrigatório         | Nome do perfil (usuário/paciente)      |
| dataNascimento  | TEXT    | Sim      | -                  | Opcional            | Data de nascimento                     |
| genero          | TEXT    | Sim      | -                  | Opcional            | Gênero do perfil                        |
| peso            | REAL    | Sim      | -                  | Opcional            | Peso em kg                              |
| caminhoImagem   | TEXT    | Sim      | -                  | Opcional            | Foto associada ao perfil                |
| deletado        | INTEGER | Não      | -                  | Valor padrão 0      | Exclusão lógica                         |
| dataCriacao     | TEXT    | Não      | -                  | ISO-8601           | Data de criação do perfil               |
| dataAtualizacao | TEXT    | Não      | -                  | ISO-8601           | Última atualização do perfil            |

---

## 📑 tblDosesTomadas

Tabela para registrar quando as doses realmente foram tomadas.

| Nome            | Tipo    | Anulável | Atributos Especiais | Restrições                          | Descrição                               |
|-----------------|---------|----------|--------------------|-------------------------------------|-----------------------------------------|
| id              | INTEGER | Não      | PK, AUTOINCREMENT  | Único                              | Identificador único do registro         |
| idAgendamento   | INTEGER | Não      | FK                 | Referência a `tblMedicamentosAgendados (id)` | Agendamento correspondente       |
| idPerfil        | INTEGER | Não      | FK                 | Referência a `tblPerfil (id)`       | Perfil que tomou a dose                 |
| dataTomada      | TEXT    | Não      | -                  | ISO-8601                           | Data em que a dose foi tomada           |
| horarioTomada   | TEXT    | Não      | -                  | HH:MM                              | Horário real em que a dose foi tomada   |
| horarioAgendado | TEXT    | Não      | -                  | HH:MM                              | Horário previsto originalmente          |
| observacao      | TEXT    | Sim      | -                  | Opcional                           | Observação sobre a dose (ex.: atraso)   |
| deletado        | INTEGER | Não      | -                  | Valor padrão 0                     | Exclusão lógica                          |
| dataCriacao     | TEXT    | Não      | -                  | ISO-8601                           | Data de criação do registro             |
| dataAtualizacao | TEXT    | Não      | -                  | ISO-8601                           | Última atualização do registro          |
