Os casos de uso descrevem o comportamento básico do sistema. A figura abaixo exibe o diagrama de casos de uso do sistema.

<img width="1140" height="625" alt="image" src="https://github.com/user-attachments/assets/c051e144-8b6f-428e-a334-5f63986f2e75" />

O único ator neste sistema é o próprio usuário, que utiliza o sistema de forma irrestrita.

# Casos de Uso

## RF01. Iniciar Aplicativo

O usuário inicia o aplicativo para visualizar a tela inicial com a listagem dos medicamentos a serem tomados no dia.
Caso não exista nenhum perfil cadastrado, o aplicativo irá iniciar na tela de cadastro de perfil.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Iniciar-Aplicativo).

## RF02. Adicionar Medicamento

O usuário ao clicar no botão "+" (localizado no canto inferior direito da tela) e selecionar a opção "Novo Medicamento", informa dados de um novo medicamento (foto, nome, tipo do medicamento, quantidade em estoque e observações). Os campos Nome, Tipo e Estoque são obrigatórios, e os demais são opcionais.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Medicamento).

## RF03. Atualizar Medicamento
 
O usuário seleciona um medicamento existente na tela de Medicamentos e altera as informações que desejar (foto, nome, tipo, estoque, observações).

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Medicamento).

## RF04. Listar Medicamentos
 
O sistema na tela de Medicamentos, apresenta ao usuário todos os medicamentos cadastrados, organizados primeiramente por nome, e depois por data e horário de sua criação.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Medicamentos).

## RF05. Excluir Medicamento
 
O usuário na tela de Medicamentos seleciona um medicamento existente e opta por removê-lo permanentemente do sistema.  

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Medicamento).

## RF06. Adicionar Perfil

O usuário na tela de Gerenciar Perfis, só clicar no botão "+" no canto inferior direito da tela, informa os dados de um novo perfil (foto, nome, data de nascimento e gênero) para cria-lo no sistema. O campo Nome é obrigatório, e os demais são opcionais.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Perfil).

## RF07. Atualizar Perfil

O usuário na tela de Perfil tem como clicar na opção "Editar Perfil" para editar o próprio perfil logado, ou acessar a opção "Gerenciar Perfis" e então selecionar um perfil existente para alterar informações como foto, nome, data de nascimento e gênero.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Perfil).


## RF08. Listar Perfis

O sistema na tela de "Gerenciar Perfis" apresenta ao usuário todos os perfis cadastrados, listando-os em ordem alfabética e de criação.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Perfis).


## RF09. Excluir Perfil

O usuário na tela de Gerenciar Perfis seleciona um perfil existente e opta por removê-lo permanentemente do sistema.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Perfil).


## RF10. Adicionar Agendamento

O usuário ao clicar no "+" localizado no canto inferior direito, terá a opção de "Adicionar Agendamento", após clicar ele irá informar os dados de um novo agendamento (selecionar um medicamento, Dose, Hora Início, Intervalo(em horas), Data Início, Data Fim e Observações) para criar um novo lembrete de medicamento no sistema. Os campos Medicamento, Dose, Hora Início, Intervalo, Data Início, Data Fim são obrigatórios, somente o campo Observações é opcional.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Agendamento).


## RF11. Atualizar Agendamento

O usuário na tela Início (Home), seleciona um agendamento existente, pode marcar como tomado, ou desmarcar (se for o caso). Além disso, pode clicar na opção "Editar Agendamento" e altera informações como Dose, Hora Início, Intervalo, Data Fim ou Observações.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Agendamento).


## RF12. Listar Agendamentos

O sistema apresenta ao usuário na tela inicial (Home) todos os agendamentos cadastrados organizando-os por data e horário. Essa listagem será realizada toda vez que o usuário mudar de dia no Calendário da tela.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Agendamentos).


## RF13. Excluir Agendamento

O usuário na tela Início (Home), seleciona um agendamento existente, clica na opção "Deletar Agendamento" e opta por remover todo o agendamento permanentemente do sistema.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Agendamento).


## RF14. Adicionar Dados de Saúde

O usuário acessa a tela “Dados de Saúde” e clica no botão “Adicionar”. Ele informa dados como peso, altura, pressão arterial, frequência cardíaca e observações.  
Os campos Peso e Altura são obrigatórios.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Dados-de-Saúde).


## RF15. Atualizar Dados de Saúde

O usuário seleciona um registro existente de dados de saúde e altera os campos desejados (peso, altura, pressão arterial, frequência cardíaca, observações).

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Atualizar-Dados-de-Saúde).


## RF16. Listar Dados de Saúde

O sistema apresenta ao usuário todos os registros de dados de saúde cadastrados, organizados por data de registro (mais recentes primeiro).

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Dados-de-Saúde).


## RF17. Excluir Dados de Saúde

O usuário seleciona um registro de dados de saúde existente e opta por removê-lo permanentemente do sistema.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Excluir-Dados-de-Saúde).


## RF18. Registrar Dose Tomada

O usuário, na tela inicial (Home), marca uma dose de medicamento como “Tomada”.  
O sistema registra automaticamente a data e hora da tomada, associando o evento ao medicamento e perfil ativo.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Registrar-Dose-Tomada).


## RF19. Listar Doses Tomadas

O sistema exibe uma listagem histórica com todas as doses registradas como tomadas, organizadas por medicamento e data.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Doses-Tomadas).


## RF20. Adicionar Histórico de Estoque de Medicamento

O sistema registra automaticamente uma entrada no histórico de estoque sempre que o usuário adiciona, atualiza ou consome uma quantidade de medicamento.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Adicionar-Histórico-de-Estoque-de-Medicamento).


## RF21. Listar Histórico de Estoque de Medicamento

O sistema apresenta ao usuário, na tela de detalhes de um medicamento, todas as alterações de estoque registradas, com data, tipo de movimentação e quantidade.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Listar-Histórico-de-Estoque-de-Medicamento).


## RF22. Configurar Perfil Padrão

O usuário pode definir qual perfil será considerado padrão. Esse perfil será automaticamente selecionado ao iniciar o aplicativo.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Configurar-Perfil-Padrão).


## RF23. Compartilhar Mensagem do Perfil

O usuário, na tela de Perfil, pode compartilhar uma mensagem personalizada com informações básicas do perfil (nome, idade, dados de saúde, etc.) através de aplicativos externos (WhatsApp, e-mail, etc.).

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Compartilhar-Mensagem-do-Perfil).


## RF24. Alterar Tema do Aplicativo

O usuário pode alternar entre os modos claro e escuro do aplicativo nas configurações de tema, e o sistema aplica imediatamente o novo estilo visual.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Alterar-Tema-do-Aplicativo).


## RF25. Exibir Toast/Notificações

O sistema exibe mensagens rápidas (toast) para informar ações realizadas com sucesso, erros ou avisos importantes durante o uso do aplicativo.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Exibir-Toast-Notificações).


## RF26. Selecionar Imagem de Perfil

O usuário pode selecionar ou alterar a imagem do perfil utilizando a galeria de fotos do dispositivo.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Selecionar-Imagem-de-Perfil).


## RF27. Selecionar Data/Hora para Agendamento

O usuário, ao adicionar ou editar um agendamento, pode abrir um seletor de data e hora para escolher o horário exato da dose.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Selecionar-Data-Hora-para-Agendamento).


## RF28. Visualizar Estatísticas de Saúde

O usuário pode acessar a tela de estatísticas, onde o sistema apresenta gráficos e indicadores sobre o histórico de saúde e uso de medicamentos, como peso, pressão, doses tomadas e agendamentos ativos.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/DiogenesCasale/MeAlerte/wiki/Caso-de-Uso-%E2%80%90-Visualizar-Estatísticas-de-Saúde).
