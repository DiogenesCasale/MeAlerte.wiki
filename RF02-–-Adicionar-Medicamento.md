# RF02 – Adicionar Medicamento

## Descrição
Este requisito é realizado quando o usuário deseja cadastrar um novo medicamento no aplicativo. O sistema deve exibir uma tela de cadastro que permita informar os dados obrigatórios e opcionais do medicamento, validar as informações inseridas e salvar os registros no banco de dados.  

## Entradas
O usuário deve informar os seguintes dados:
- **Nome do medicamento** (obrigatório)
- **Dosagem** (obrigatório)
- **Horário da dose** (obrigatório)
- **Intervalo de repetição entre as doses** (obrigatório)
- **Quantidade de dias para uso** (obrigatório)
- **Quantidade em estoque** (obrigatório)
- **Observações adicionais** (opcional)

## Origem
Este requisito é iniciado quando o usuário aciona o botão de adicionar (ícone “+”) localizado no canto inferior direito da tela inicial e seleciona a opção **Adicionar Medicamento**.

## Saída
- **Em caso de sucesso:**
  - Exibição de mensagem confirmando o cadastro do medicamento.
  - Atualização imediata da lista de medicamentos na tela inicial, caso o medicamento tenha doses para a data atual.
- **Em caso de falha:**
  - Exibição de mensagem de erro clara.
  - Destaque visual dos campos com erro para correção.

## Destino
- **Sucesso:** o usuário é redirecionado para a tela inicial, que exibe a lista de medicamentos atualizada.
- **Falha:** o usuário permanece na tela de cadastro com os campos inválidos destacados.

## Ação (Fluxo Principal)
1. O usuário, estando na tela inicial, clica no botão (ícone “+”) e seleciona **Adicionar Medicamento**.
2. O sistema exibe a tela de cadastro contendo os campos necessários, botão **Salvar** e botão para voltar.
3. O usuário preenche os campos obrigatórios e opcionais.
4. O usuário aciona o botão **Salvar**.
5. O sistema executa a validação dos dados informados:
   - **Cenário de falha:**  
     - Exibe mensagem de erro clara.  
     - Destaca os campos com erro para correção.  
     - Mantém o usuário na tela de cadastro.  
   - **Cenário de sucesso:**  
     - Persiste os dados no banco de dados SQLite.  
     - Exibe mensagem de sucesso confirmando o cadastro.  
     - Atualiza imediatamente a lista de medicamentos, se aplicável.  
     - Redireciona o usuário para a tela inicial.

## Pré-condições
- O usuário deve estar logado no aplicativo.
- O usuário deve estar na tela inicial.

## Pós-condições
- O novo medicamento fica armazenado no banco de dados local.
- A tela inicial é atualizada para exibir o medicamento (caso a data de uso seja a atual).
- O usuário é informado sobre o resultado da operação.

## Efeitos colaterais
- Caso ocorra falha na comunicação com o banco de dados, o medicamento não será salvo e uma mensagem de erro tratada será exibida.
- Se o usuário sair da tela de cadastro antes de salvar, os dados preenchidos não serão persistidos.

## Diagrama de Sequência:  

```mermaid
   sequenceDiagram
    participant Usuario
    participant MedicationListScreen
    participant MedicationFormScreen
    participant MedicationController

    Usuario->>MedicationListScreen: onAddMedicationPressed()
    MedicationListScreen-->>Usuario: navegaPara(MedicationFormScreen)

    Usuario->>MedicationFormScreen: onSave(dadosDoFormulario)
    activate MedicationFormScreen

    MedicationFormScreen->>MedicationController: addMedication(dadosDoFormulario)
    activate MedicationController

    alt Dados inválidos
        MedicationController-->>MedicationFormScreen: retornoErroValidacao
        MedicationFormScreen-->>Usuario: exibeErroNaTela(erroDeValidacao)
    else Dados válidos
        MedicationController-->>MedicationController: validaDados()
        MedicationController-->>MedicationController: gravaMedicamento()
        Note right of MedicationController: Interage com o banco de dados<br/>para persistir o novo registro.
        MedicationController-->>MedicationFormScreen: registroSalvo
        MedicationFormScreen-->>Usuario: exibeMensagemSucesso()
        MedicationController-->>MedicationListScreen: atualizaLista()
        MedicationListScreen-->>Usuario: exibeTelaAtualizada()
    end

    deactivate MedicationController
    deactivate MedicationFormScreen

```
Após o usuário acionar a função onAddMedicationPressed(), a MedicationListScreen deve navegar para a MedicationFormScreen, exibindo o formulário de cadastro de medicamento.
Uma vez que o usuário preencha e submeta os dados através da função onSave(dadosDoFormulario), a MedicationFormScreen deve acionar o método addMedication() do MedicationController.

O MedicationController chama internamente validaDados().

- Se a validação for bem-sucedida, o método gravaMedicamento() deve ser executado para persistir o novo registro no banco de dados.

- Após o retorno de registroSalvo, a MedicationFormScreen deve exibir exibeMensagemSucesso() e a lista de medicamentos deve ser atualizada automaticamente, permitindo que a MedicationListScreen mostre a tela inicial atualizada para o usuário.

- Em caso de falha na validação, a MedicationFormScreen deve exibir exibeErroNaTela(erroDeValidacao) para o usuário.

