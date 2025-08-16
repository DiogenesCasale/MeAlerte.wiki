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

| Nome            | Tipo     | Anulável | Mapeada | Atributos Especiais              | Restrições                                    | Descrição |
|-----------------|----------|----------|---------|----------------------------------|-----------------------------------------------|-----------|
| id              | INTEGER  | Não      | Sim     | PK, AUTOINCREMENT                | Único                                         | Identificador único do medicamento |
| nome            | TEXT     | Não      | Sim     |                                  | Mínimo 1 caractere, obrigatório               | Nome do medicamento |
| hora            | TEXT     | Não      | Sim     |                                  | Formato `HH:MM` (24h), obrigatório            | Horário previsto para o uso do medicamento |
| dose            | TEXT     | Não      | Sim     |                                  | Obrigatório                                   | Dosagem a ser tomada (ex.: 500mg, 1 comprimido) |
| intervalo       | INTEGER  | Não      | Sim     |                                  | Valor em horas, obrigatório                   | Intervalo de repetição entre doses |
| duracao         | INTEGER  | Não      | Sim     |                                  | Valor em dias, obrigatório                    | Quantidade de dias de uso do medicamento |
| qtde_disponivel | INTEGER  | Não      | Sim     |                                  | Deve ser ≥ 0, obrigatório                     | Quantidade disponível em estoque |
| observacao      | TEXT     | Sim      | Sim     |                                  | Opcional                                      | Observações adicionais sobre o medicamento |
