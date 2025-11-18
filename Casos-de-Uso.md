Os casos de uso descrevem o comportamento básico do sistema. A figura abaixo exibe o diagrama de casos de uso do sistema.

<img width="1245" height="719" alt="image" src="https://github.com/user-attachments/assets/a600cbd2-0294-4eb5-a97a-de646187e5ba" />

O único ator neste sistema é o usuário, que utiliza o sistema de forma irrestrita. O sistema apresentará apenas notificações dos agendamentos cadastrados pelo usuário.

# Casos de Uso

## RF01. Iniciar Aplicativo

O usuário inicia o aplicativo para visualizar a tela inicial("Home") com a listagem dos medicamentos a serem tomados no dia do perfil padrão (caso não exista perfil padrão, iniciará com o último logado no aplicativo).

Se não existir perfil criado, o sistema irá exibir uma mensagem de boas vindas, com uma breve explicação do sistema. Após isso, irá exibir a tela de criação de um perfil.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Iniciar-Aplicativo).

## RF02. Adicionar Medicamento

O usuário cadastra um medicamento para o perfil selecionado. Ao clicar no botão "+" (localizado no canto inferior direito da tela), selecionar a opção "Novo Medicamento", e informar dados de um novo medicamento (foto, nome, tipo do medicamento, quantidade em estoque e observações). 

Os campos Nome, Tipo e Estoque são obrigatórios, e os demais são opcionais.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Medicamento).

## RF03. Atualizar Medicamento
 
O usuário estando com um perfil selecionado, acessa a tela de "Medicamentos", clica nos 3 pontinhos ao lado do medicamento desejado, clica na opção "Editar" e altera as informações que desejar (foto, nome, tipo, estoque, observações).

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Medicamento).

## RF04. Listar Medicamentos
 
O sistema na tela de "Medicamentos", apresenta ao usuário todos os medicamentos cadastrados do perfil selecionado, organizados primeiramente por nome, e depois por data e horário de sua criação.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Medicamentos).

## RF05. Excluir Medicamento
 
O usuário estando com um perfil selecionado, acessa a tela de "Medicamentos", clica nos 3 pontinhos ao lado do medicamento desejado, clica na opção "Excluir" e confirma a exclusão.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Medicamento).

## RF06. Adicionar Perfil

O usuário estando com um perfil selecionado, acessa a tela de "Gerenciar Perfis", e ao clicar no botão "+" (localizado no canto inferior direito da tela), informa os dados de um novo perfil (foto, nome, data de nascimento e gênero) para cria-lo no sistema. 

O campo Nome é obrigatório, e os demais são opcionais.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Perfil).

## RF07. Atualizar Perfil

O usuário estando com um perfil selecionado, na tela de "Perfil", clica na opção "Editar Perfil" para editar o próprio perfil logado, ou acessa a opção "Gerenciar Perfis" e então seleciona um perfil existente para alterar informações como foto, nome, data de nascimento e gênero.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Perfil).


## RF08. Listar Perfis

O sistema na tela de "Gerenciar Perfis", apresenta ao perfil logado todos os perfis cadastrados no aplicativo, listando-os primeiramente em ordem alfabética, e depois, em data de criação.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Perfis).


## RF09. Excluir Perfil

O usuário estando com um perfil selecionado, na tela de "Gerenciar Perfis", seleciona um perfil existente e opta por removê-lo permanentemente do sistema.

Caso só exista um perfil criado no aplicativo, essa opção ficará desabilitada.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Perfil).


## RF10. Adicionar Agendamento

O usuário acessando com um perfil, clica no botão "+" (localizado no canto inferior direito), e seleciona a opção de "Adicionar Agendamento", após clicar nesse item, ele informa os dados de um novo agendamento (seleciona um medicamento - caso não exista, terá a opção de adicionar um novo medicamento, Dose, Hora Início, Intervalo(em horas), Data Início, Data Fim e Observações), para assim, criar um novo lembrete de agendamento no sistema.

Os campos Medicamento, Dose, Hora Início, Intervalo, Data Início, Data Fim são obrigatórios, somente o campo Observações é opcional.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Agendamento).


## RF11. Atualizar Agendamento

O usuário acessando com um perfil, na tela "Início" (Home), seleciona um agendamento existente, marca como tomado, ou desmarca como tomado (se for o caso). Além disso, pode clicar em cima do agendamento desejado, clicar na opção "Editar Agendamento" (localizada no canto inferior da tela) e alterar informações como Dose, Hora Início, Intervalo, Data Fim ou Observaçõs.

Caso o usuário for alterar informações do agendamento clicando na opção "Editar Agendamento", ao salvar, pode optar por editar somente o horário selecionado, ou todos os horários do agendamento.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Agendamento).


## RF12. Listar Agendamentos

O sistema apresenta ao usuário na tela inicial (Home) todos os agendamentos cadastrados para o perfil selecionado, organizando-os por data e horário. Essa listagem será realizada toda vez que o usuário mudar de dia no Calendário da tela.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Agendamentos).


## RF13. Excluir Agendamento

O usuário acessando com um perfil, na tela "Início" (Home), seleciona um agendamento existente, clica na opção "Deletar Agendamento" (localizada no canto inferior da tela) e opta por remover somente o horário do agendamento, ou todo o agendamento do sistema.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Agendamento).


## RF14. Adicionar Dados de Saúde

O usuário acessando com um perfil, na tela de "Perfil", acessa a opção "Dados de Saúde", clica no botão “Adicionar Primeiro Registro” (que irá aparecer no centro da tela, somente caso não tiver nenhum registro), ou clica no botão "+" (localizado no canto inferior direito da tela). Após isso, informa o Tipo de Dado (Peso, Altura, Colesterol, etc)  e coloca as informações de Valor, Data e Hora, e Observações (opcional). 

**OBS:** Somente o tipo de dado "Pressão Arterial" não terá o campo Valor, invés disso aparecerá dois campos "Sistólica" e "Diastólica", para informar o valor.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Dados-de-Saúde).


## RF15. Atualizar Dados de Saúde

O usuário acessando com um perfil, na tela de "Perfil", clica na opção "Dados de Saúde", seleciona o tipo de dado desejado,  e na listagem do "Histórico de Registros", clica nos 3 pontinhos do registro, seleciona a opção "Editar" e altera os campos desejados.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Dados-de-Saúde).

## RF16. Listar Dados de Saúde

O sistema apresenta ao usuário na tela de "Dados de Saúde"(Dashboard de Saúde), todos os tipos de dados de saúde  cadastrados do perfil selecionado. Além disso, caso o usuário selecione algum tipo de dado que contenha mais de um registro, o sistema exibirá um gráfico de linhas para o usuário visualizar as mudanças dos dados ao longo do período.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Dados-de-Saúde).


## RF17. Excluir Dados de Saúde

O usuário acessando com um perfil, na tela de "Perfil", clica na opção "Dados de Saúde", seleciona o tipo de dado desejado,  e na listagem do "Histórico de Registros", clica nos 3 pontinhos do registro, seleciona a opção "Excluir" e confirma a exclusão.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Dados-de-Saúde).


## RF18. Registrar Dose Tomada

O usuário acessando com um perfil, na tela inicial("Home"), marca uma dose de medicamento do perfil como “Tomada", clicando em cima do ícone ao lado esquerdo do agendamento, ou selecionando o agendamento e clicando na opção "Marcar como Tomado" (localizado no canto inferior da tela).  

O sistema registra automaticamente a data e hora da tomada, associando o evento ao medicamento e perfil selecionado.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Registrar-Dose-Tomada).

## RF19. Adicionar Reposição de Estoque

O usuário acessando com um perfil, estando na tela Inicial("Home") ou na tela "Medicamentos" clica no botão "+", seleciona a opção "Nova Reposição/Saída", seleciona um medicamento cadastrado do perfil, e adiciona uma nova Reposição (colocando um valor positivo no campo Quantidade), ou adiciona uma Saída (colocando um valor negativo no campo Quantidade).

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Reposição-de-Estoque).


## RF20. Listar Histórico de Estoque

O usuário acessando com um perfil, na tela de "Perfil", seleciona a opção "Histórico", e o sistema exibirá toda a movimentação de entrada e saída de todos os medicamentos cadastrados do perfil no mês atual. O usuário pode estar filtrando o medicamento e período desejado.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Histórico-de-Estoque).

## RF21. Alterar Tema do Aplicativo

O usuário acessando com um perfil, na tela "Perfil", acessa a opção "Configurações do App", e em "Aparência", pode alternar entre os temas do aplicativo: claro, escuro e padrão do sistema operacional. O sistema aplica imediatamente o novo estilo visual.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Alterar-Tema-do-Aplicativo).


## RF22. Exibir Notificações

O sistema exibe mensagens de lembretes dos agendamentos de medicamentos nas notificações do celular do usuário (caso o usuário permita a exibição de notificações do aplicativo). As notificações terão o texto do lembrete composto pelo nome do perfil, medicamento, dose e horário respectivo do agendamento.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Exibir-Notificações).

## RF23. Compartilhar Mensagem do Medicamento

O usuário, na tela de "Perfil", pode configurar uma mensagem personalizada com informações básicas do perfil (nome do perfil, medicamento, hora do agendamento, etc...). Ao acessar a tela "Início"(Home), pode selecionar um agendamento, e clicar na opção "Compartilhar", então poderá copiar a mensagem configurada, ou compartilhar direto através do aplicativo externo do WhatsApp.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Compartilhar-Mensagem-Do-Perfil).

## RF24 – Gerar Relatórios
Permite ao usuário visualizar relatórios resumidos de uso, incluindo histórico de agendamentos, doses tomadas, notificações e dados de saúde associados ao perfil.  

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Gerar-Relatórios).

## RF25 – Backup de Dados
Disponibiliza ao usuário opções de exportar e restaurar todos os dados do aplicativo, incluindo backup completo e backup por perfil, utilizando arquivos JSON. Também inclui gerenciamento dos arquivos de backup.
  
Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Backup-De-Dados).

## RF26 – Apagar Todos os Dados
Permite ao usuário excluir completamente todas as informações do aplicativo através da aba "Backup", removendo tabelas, dados de perfil, histórico e arquivos locais.  

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Apagar-Todos-Os-Dados).

