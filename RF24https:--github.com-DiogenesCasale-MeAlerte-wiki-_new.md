# Gerar Relatórios

## Descrição
Este requisito descreve o processo pelo qual o sistema permite ao usuário visualizar um relatório detalhado sobre as doses tomadas, perdidas e excluídas dentro de um período específico.  
O usuário pode selecionar períodos pré-definidos (7 dias, 30 dias, 90 dias) ou definir um período personalizado.  
O sistema busca os dados no banco, monta a lista de eventos, calcula estatísticas de adesão e exibe o resultado.  
Caso não existam dados no período selecionado, o sistema exibe a mensagem: **"Nenhuma dose encontrada no período selecionado".**

## Recursos Necessários

**Banco de Dados e Tabelas:**
- `app_remedio_v4.db`
- `tblDosesTomadas`
- `tblMedicamentosAgendados`
- `tblMedicamentos`

**Controladores:**
- `ReportController` — coordena geração do relatório  
- `ProfileController` — fornece o perfil selecionado  
- `DatabaseController` — consulta o banco de dados  

**Funções Principais:**
- `changePeriod(ReportPeriod period)`
- `setCustomPeriod(DateTime start, DateTime end)`
- `fetchReport()`
- `_calculateStatistics()`
- `reloadReport()`
- `getPeriodDescription()`

**Modelos:**
- `ReportData` — contém lista de doses e estatísticas

## Entradas

**Parâmetros fornecidos pelo usuário:**
- Perfil selecionado
- Período escolhido:
  - Semana (7 dias)
  - Mês (30 dias)
  - 3 meses (90 dias)
  - Personalizado (intervalo definido pelo usuário)

**Dados do banco:**
- Doses tomadas
- Doses perdidas
- Doses excluídas

## Saídas
- Exibição da lista de doses do período selecionado.
- Estatísticas de adesão:
  - Percentual de doses tomadas
  - Quantidade de doses perdidas
  - Total de agendamentos no período
- Em caso de ausência de dados, exibe:
  - **"Nenhuma dose encontrada no período selecionado".**

## Regras de Negócio e Validações
- O sistema só exibe relatório se existir um perfil selecionado.
- Caso o período seja personalizado, a data inicial não pode ser maior que a final.
- As estatísticas são calculadas somente após o carregamento completo dos dados.
- Se o usuário alterar o período, o relatório é recarregado automaticamente.
- Doses excluídas não contam para adesão, mas podem constar na lista dependendo da implementação.

## Fluxo Principal
1. O usuário acessa a tela de “Relatório de Doses”.
2. Seleciona o período desejado (pré-definido ou personalizado).
3. A interface chama `changePeriod()` ou `setCustomPeriod()`.
4. O `ReportController` executa `fetchReport()` para buscar informações no banco.
5. O `DatabaseController` retorna registros de doses tomadas, perdidas e excluídas.
6. O `ReportController` organiza os dados em `ReportData` e executa `_calculateStatistics()`.
7. A interface exibe:
   - Lista de doses
   - Estatísticas de adesão  
   **Ou**  
   - A mensagem de ausência de dados

## Fluxos Alternativos e Exceções
- **A1:** Não existe perfil ativo → Tela exibe aviso e impede geração do relatório.
- **A2:** Período personalizado inválido → Exibe erro e solicita nova entrada.
- **A3:** Banco retorna vazio → Exibe “Nenhuma dose encontrada no período selecionado”.
- **A4:** Erro ao ler banco → Exibe erro genérico e orienta tentar novamente.
- **A5:** Usuário altera o perfil → O relatório é recarregado automaticamente.

## Pré-condições
- Deve haver um perfil selecionado.
- O banco de dados deve estar acessível.
- O período selecionado deve ser válido.

## Pós-condições
- Relatório gerado e exibido ao usuário.
- Estatísticas ficam disponíveis para consulta.
- Caso o período ou perfil seja alterado, o relatório é recarregado.

## Efeitos Colaterais
- Consultas em períodos longos consomem mais recursos.
- Mudanças frequentes de período podem gerar múltiplas consultas ao banco.
- Em períodos longos, a lista pode carregar mais lentamente dependendo do dispositivo.

## Diagrama de Sequência


```mermaid
sequenceDiagram
    title RF24 – Gerar Relatórios

    actor Usuario as Usuário
    participant View as Interface (Relatório)
    participant Report as ReportController
    participant Profile as ProfileController
    participant DBController as DatabaseController
    participant DB as SQLite (Doses & Agendamentos)

    Usuario ->> View: Acessa tela de Relatório
    View -->> Usuario: Exibe opções de período

    Usuario ->> View: Seleciona período
    View ->> Report: changePeriod() ou setCustomPeriod()

    Report ->> Profile: getSelectedProfile()
    Profile -->> Report: Retorna perfil ativo

    Report ->> Report: fetchReport()

    Report ->> DBController: Buscar doses no período
    DBController ->> DB: SELECT doses tomadas/perdidas
    DB -->> DBController: Lista de registros
    DBController -->> Report: Dados brutos

    Report ->> Report: _calculateStatistics()

    alt Existem dados
        Report -->> View: Retorna reportData e estatísticas
        View -->> Usuario: Exibe relatório completo
    else Nenhum dado encontrado
        Report -->> View: Retorna vazio
        View -->> Usuario: Exibe mensagem "Nenhuma dose encontrada"
    end