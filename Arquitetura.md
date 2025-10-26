#  Arquitetura do Sistema

O **MeAlerte – Gerenciamento de Medicamentos** foi projetado com uma **arquitetura monolítica com modularização interna**, visando **simplicidade**, **desempenho offline** e **compatibilidade multiplataforma** (Android e iOS).  

---

##  Estrutura em Camadas

O sistema é dividido em três principais camadas:  

- **Camada de Apresentação (Front-end)**  
  - Desenvolvida em **Flutter**, utilizando a biblioteca **Material Design** para manter uma interface acessível, minimalista e intuitiva.  
  - Navegação feita por **barra inferior**, com ícones simples e acessíveis.  
  - Responsável por exibir telas de **ínicio**, **histórico**, **relatórios** e **configurações**.  

- **Camada de Lógica de Negócio (Controladores)**  
  - Implementada em **Dart** com o padrão **MVC** e gerenciamento de estado com **GetX**.  
  - Responsável por regras de negócio, como:  
    - Cadastro, atualização e exclusão de perfis, medicamentos, agendamentos, anotações e dados de saúde.
    - Controle de lembretes e notificações.  
    - Validação de dados antes de salvar no banco.  

- **Camada de Dados (Persistência)**  
  - Utiliza o banco **SQLite**, acessado via pacote **sqflite**.  
  - Armazena localmente todos os dados de medicamentos, horários agendados, perfis de usuários, registros de doses tomadas e entradas/saídas de estoque do medicamento, garantindo funcionamento mesmo sem internet.
  - Estrutura simples: 
    - **tblPerfil** → Armazena os perfis de usuários, com informações como nome, data de nascimento, gênero e imagem associada.
    - **tblMedicamentos** → Armazena os medicamentos cadastrados, incluindo nome, estoque, tipo, observações e vínculo com um perfil.
    - **tblMedicamentosAgendados** → Registra os agendamentos de medicamentos, com horários, doses, intervalos, dias de uso e referências ao medicamento e perfil.
    - **tblDosesTomadas** → Registra as doses tomadas, vinculadas a um agendamento e perfil, incluindo data e horário real da tomada.
    - **tblDadosSaude** → Armazena os dados de monitoramento de saúde (como pressão arterial, glicemia, etc.), vinculados a um perfil, permitindo acompanhar métricas ao longo do tempo.
    - **tblEstoqueMedicamento** → Controla o estoque de medicamentos, registrando movimentações (entradas/saídas), quantidade e relação com perfis e doses tomadas.
    - **tblNotificacoes** → Armazena as notificações geradas pela aplicação, relacionadas aos agendamentos e perfis, com título, mensagem e status de leitura.
    - **tblAnotacoes** → Guarda as anotações criadas pelo usuário, vinculadas a um perfil, permitindo registrar informações gerais ou observações pessoais.
---

<!-- ##  Notificações

- Implementadas com o pacote **flutter_local_notifications**.  
- Funcionam **offline**, disparando lembretes sonoros e visuais no horário programado.  
- Pop-ups de confirmação para garantir que o usuário reconheceu a notificação.  

--- -->

##  Justificativas da Arquitetura

- **Monolítica com modularização interna** → reduz complexidade, ideal para aplicativos simples e de uso offline.  
- **Flutter** → único código para Android e iOS, com bom desempenho e suporte à acessibilidade.  
- **SQLite** → banco leve e confiável, embutido no próprio dispositivo, sem dependência de servidor.  
- **GetX** → facilita a separação de responsabilidades, simplificando manutenção e testes.  

---

Para mais informações sobre ferramentas, consulte [Tecnologias](https://github.com/DiogenesCasale/MeAlerte/wiki/Tecnologias).
