# Excluir Medicamento

## Descrição
Permite ao usuário remover um medicamento cadastrado no aplicativo.  
O sistema deve exibir uma mensagem de confirmação antes de realizar a exclusão.  
A ação é **irreversível**: o registro será removido logicamente do banco de dados SQLite (`app_remedio_v4.db`), marcando o campo `deletado` como `1` na tabela `tblMedicamentos`.  
Após a exclusão, a lista de medicamentos é atualizada automaticamente na tela inicial.

## Recursos Necessários
- Conexão ativa com o banco de dados SQLite (`app_remedio_v4.db`).
- Acesso à tabela `tblMedicamentos`.
- Função `deleteMedication(int id)` no `MedicationController`.
- Diálogo de confirmação na interface do usuário.

## Entradas
- Ação do usuário ao selecionar a opção "excluir", simbolizada pelo ícone de exclusão (lixeira) destacada em vermelho.
- Confirmação do usuário na mensagem de alerta:  
  **"Deseja realmente excluir o medicamento "NomeDoMedicamento"? Esta ação não pode ser desfeita."**

## Origem
Ação do usuário ao clicar nos 3 pontinhos ao lado de um medicamento listado e selecionar a opção "excluir", simbolizada pelo ícone de exclusão (lixeira) destacada em vermelho.

## Saída
- Mensagem de confirmação solicitando que o usuário confirme a exclusão.
- **Se confirmado:**
  - O medicamento é removido logicamente do banco de dados.
  - A lista da tela Medicamentos é atualizada.
  - Mensagem de sucesso é exibida.
- **Se cancelado:**
  - Nenhuma alteração é feita.
  - O medicamento permanece listado.

## Destino
Tela Medicamentos do aplicativo, exibindo:
- Lista de medicamentos atualizada (em caso de exclusão confirmada).
- Lista inalterada (em caso de cancelamento).

## Ação (Fluxo Principal)
1. O usuário, na tela Medicamentos, clica nos 3 pontinhos ao lado de um medicamento listado e seleciona a opção "excluir", simbolizada pelo ícone de exclusão (lixeira) destacada em vermelho.
2. O sistema exibe um diálogo de confirmação:  
   **"Deseja realmente excluir o medicamento "NomeDoMedicamento"? Esta ação não pode ser desfeita."**
3. O usuário pode escolher entre:
   - **Confirmar:**
     1. O sistema chama o método `deleteMedication(int id)` do `MedicationController`.
     2. O método executa um `UPDATE` na tabela `tblMedicamentos`, definindo o campo `deletado = 1` para o registro correspondente ao `id`.
     3. O sistema chama `fetchAllMedications()` para atualizar a lista exibida.
     4. O sistema exibe uma mensagem de sucesso confirmando a exclusão.
   - **Cancelar:**
     - O sistema fecha o diálogo de confirmação.
     - Nenhuma alteração é feita.

## Pré-condição
- O usuário deve estar logado no aplicativo.
- O usuário deve estar na tela Medicamentos (localizada na barra de navegação inferior) do aplicativo.
- O medicamento a ser excluído deve existir no banco de dados.

## Pós-condição
- **Se a exclusão for confirmada:**  
  O medicamento é removido logicamente do banco de dados (`deletado = 1`) e a lista é atualizada.
- **Se a exclusão for cancelada:**  
  Nenhuma alteração é feita e o medicamento permanece listado.

## Efeitos Colaterais
- A exclusão é **irreversível** — não há possibilidade de recuperar o medicamento excluído.
- Caso ocorra falha na operação de exclusão (ex.: problema no banco de dados):
  - O medicamento permanecerá listado.
  - Uma mensagem de erro tratada deve ser exibida.
- Medicamentos marcados como `deletado = 1` **não devem aparecer** em listagens do aplicativo.

## Diagrama de Sequência:  
```mermaid
sequenceDiagram
    title RF05 – Excluir Medicamento
    actor Usuário
    participant TelaInicial as Tela Inicial
    participant MedicationController as MedicationController
    participant DatabaseController as DatabaseController
    participant BancoDeDados as Banco de Dados (SQLite)

    Usuário->>+TelaInicial: 1. Clica no ícone de exclusão
    TelaInicial-->>-Usuário: 2. Exibe diálogo de confirmação

    alt Confirmação da Exclusão

        Usuário->>+TelaInicial: 3. Confirma a exclusão
        TelaInicial->>+MedicationController: 4. deleteMedication(id)
        
        MedicationController->>+DatabaseController: 5. Obtém instância do banco
        DatabaseController->>+BancoDeDados: 6. Executa exclusão
        BancoDeDados-->>-DatabaseController: 7. Retorna sucesso
        DatabaseController-->>-MedicationController: 8. Confirmação da exclusão

        MedicationController->>MedicationController: 9. fetchAllMedications()
        
        MedicationController->>+DatabaseController: 10. Solicita lista atualizada
        DatabaseController->>+BancoDeDados: 11. Executa consulta
        BancoDeDados-->>-DatabaseController: 12. Retorna nova lista de medicamentos
        DatabaseController-->>-MedicationController: 13. Entrega lista atualizada
        
        MedicationController-->>-TelaInicial: 14. Retorna lista atualizada para a UI
        TelaInicial-->>-Usuário: 15. Exibe mensagem de sucesso e atualiza a lista

    else Cancelamento

        Usuário->>+TelaInicial: 3a. Cancela a exclusão
        TelaInicial->>TelaInicial: 4a. Fecha o diálogo de confirmação
        Note right of TelaInicial: Nenhuma alteração é realizada.
        deactivate TelaInicial

    end
```
Após o usuário acionar a função clicaExcluirMedicamento(medicamentoId), o Sistema deve exibir um exibeDialogoConfirmacao(). Se o usuário confirmar a ação através da função clicaConfirmarExclusao(), o Sistema deve chamar seu método interno excluiMedicamento(). Com a confirmação interna de registroExcluido, o Sistema deve exibir uma exibeMensagemSucesso() e a exibeTelaInicialWidget(atualizada) ao usuário. Caso o usuário acione a função clicaCancelar(), nenhuma alteração deve ser realizada.