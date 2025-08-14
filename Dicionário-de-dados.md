dasdsa
Nome | Tipo | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição
-- | -- | -- | -- | -- | -- | --
Id | Int | Não | Sim | PK, Identity(1,1) | - | Chave identificadora do usuário
Nome | Varchar(40) | Não | Sim | - | Mínimo 5 caracteres, máximo 40 caracteres | Nome do usuário
Login | Varchar(20) | Não | Sim | - | Mínimo 8 caracteres, máximo 20 caracteres | Nome do login do usuário, utilizado para entrar no sistema
Senha | Char(64) | Não | Sim | - | - | Hash da senha do usuário
Situação | Char(1) | Não | Sim | - | A - Ativo, I - Inativo | Indica a situação do usuário