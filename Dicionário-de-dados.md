# Base de dados

A base de dados do sistema deve possuir o nome `DBMeAlerte.db`.  
Ela será implementada utilizando **SQLite**, por ser um banco de dados leve, embarcado e adequado para aplicações móveis.  

O banco será acessado diretamente pelo aplicativo desenvolvido em **Flutter**, utilizando bibliotecas de integração (como `sqflite` ou `drift`) para manipulação dos dados.  

Diferente de sistemas que utilizam servidores de banco de dados (como SQL Server ou MySQL), o **SQLite não necessita de configuração de usuário, senha ou porta de conexão**. O arquivo do banco é criado e gerenciado localmente no dispositivo do usuário.  

Cada instalação do aplicativo possuirá sua própria base de dados armazenada localmente, garantindo funcionamento mesmo **offline**.  

# Tabelas

A seguir são descritas as tabelas a serem modeladas no banco de dados.

## tblMedicamentos

Tabela referente a um medicamento do sistema.

| Nome       | Tipo    | Anulável | Atributos Especiais       | Restrições                              | Descrição                           |
|------------|---------|----------|--------------------------|---------------------------------------|-----------------------------------|
| id         | INTEGER | Não      | PK, AUTOINCREMENT        | Único                                 | Identificador único do medicamento |
| nome       | TEXT    | Não      | -                        | Mínimo 1 caractere, obrigatório       | Nome do medicamento                |
| quantidade | INTEGER | Não      | -                        | Deve ser ≥ 0, obrigatório              | Quantidade disponível em estoque  |
| observacao | TEXT    | Sim      | -                        | Opcional                              | Observações adicionais sobre o medicamento |
| data_criacao | TEXT  | Não      | -                        | Formato `YYYY-MM-DD HH:MM:SS`, obrigatório | Data e hora de criação do registro |

---

## tblMedicamentosAgendamentos

Tabela para guardar a relação entre agendamento e medicamento.

| Nome           | Tipo    | Anulável | Atributos Especiais       | Restrições                                     | Descrição                                     |
|----------------|---------|----------|--------------------------|------------------------------------------------|-----------------------------------------------|
| id             | INTEGER | Não      | PK, AUTOINCREMENT        | Único                                          | Identificador único do agendamento             |
| hora           | TEXT    | Não      | -                        | Formato `HH:MM` (24h), obrigatório             | Horário previsto para o uso do medicamento     |
| dose           | TEXT    | Não      | -                        | Obrigatório                                    | Dosagem a ser tomada (ex.: 500mg, 1 comprimido)|
| intervalo      | INTEGER | Não      | -                        | Valor em horas, obrigatório                    | Intervalo de repetição entre doses              |
| dias           | INTEGER | Não      | -                        | Deve ser ≥ 0, obrigatório                       | Quantidade de dias de uso do medicamento        |
| observacao     | TEXT    | Sim      | -                        | Opcional                                       | Observações adicionais sobre o medicamento      |
| medicamento_id | INTEGER | Não      | -                        | Obrigatório a existência em tblMedicamentos   | Referência ao medicamento correspondente        |
| data_criacao   | TEXT    | Não      | -                        | Formato `YYYY-MM-DD HH:MM:SS`, obrigatório     | Data e hora de criação do registro               |

