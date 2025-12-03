# Tecnologias Utilizadas
O aplicativo MeAlerte foi desenvolvido com foco em criar uma solução multiplataforma, eficiente e acessível para as plataformas Android e iOS. Abaixo, apresentamos as principais tecnologias utilizadas, suas versões e funcionalidades.

## O software foi desenvolvido em **Flutter** (Framework de Desenvolvimento) - versão: 3.9.0: 
- Flutter é um framework de código aberto mantido pelo Google, utilizado para desenvolver aplicativos nativos para Android, iOS, web e desktop a partir de uma única base de código. Ele utiliza o motor gráfico Skia para renderização, garantindo interfaces fluidas e consistentes.

## Utilizando a linguagem **Dart (versão 3.9.0)**, com suporte às plataformas **Android** e **iOS**:
- Dart é uma linguagem de programação otimizada para desenvolvimento de interfaces de usuário, criada pelo Google. É fortemente tipada, suporta programação assíncrona e é compilada para código nativo, garantindo alta performance.

## Para o armazenamento local de dados, é utilizado **SQLite**:
- SQLite é um banco de dados relacional leve e embutido, ideal para dispositivos móveis devido ao seu baixo consumo de recursos. Ele suporta operações SQL padrão e não requer um servidor externo. Acessado por meio do pacote **sqflite** (Pacote de Integração com SQLite - versão 2.3.0):

## O projeto foi desenvolvido utilizando **diversas bibliotecas do Flutter** (com algumas que possuem pacotes nativos para o Dart) para facilitar o desenvolvimento e agregar funcionalidades específicas. Abaixo, segue a lista das bibliotecas utilizadas, com uma breve descrição de cada uma:

### **sqflite** - ^2.3.0
- **Objetivo**: Banco de dados local SQLite.
- **Descrição**: Biblioteca essencial para manipulação de dados locais utilizando SQLite no Flutter. Permite a criação de tabelas, inserção de dados, consultas e manipulação de registros de forma rápida e eficiente.

### **path** - ^1.8.3
- **Objetivo**: Manipulação de caminhos de arquivos.
- **Descrição**: Utilizada para trabalhar com caminhos de arquivos de forma mais segura e plataforma-independente, facilitando o armazenamento e a recuperação de arquivos do dispositivo.

### **intl** - ^0.20.2
- **Objetivo**: Internacionalização.
- **Descrição**: Biblioteca utilizada para internacionalizar o aplicativo, fornecendo suporte para diferentes idiomas e formatos de data e hora. Permite que o app seja facilmente traduzido e adaptado para diferentes regiões.

### **get** - ^4.6.6
- **Objetivo**: Injeção de dependências.
- **Descrição**: Facilita a gestão de estado, navegação e injeção de dependências. A biblioteca oferece uma forma simples de gerenciar e acessar as dependências, otimizando o fluxo de dados e funcionalidades no app.

### **shared_preferences** - ^2.2.2
- **Objetivo**: Armazenamento de configurações e preferências.
- **Descrição**: Permite armazenar dados simples de chave-valor no dispositivo, como configurações do usuário ou preferências de app (por exemplo, tema escuro/claro, dados do perfil, etc.).

### **image_picker** - ^1.2.0
- **Objetivo**: Seleção de imagens.
- **Descrição**: Biblioteca para selecionar imagens ou vídeos da galeria ou capturar uma foto diretamente da câmera. Usada, por exemplo, para permitir que o usuário faça upload de fotos de perfil ou outros documentos.

### **path_provider** - ^2.1.5
- **Objetivo**: Acesso a diretórios no dispositivo.
- **Descrição**: Permite acessar diretórios específicos do sistema, como o diretório de documentos ou de cache, para salvar e manipular arquivos no dispositivo de forma segura.

### **local_auth** - ^2.1.8
- **Objetivo**: Autenticação biométrica e por senha.
- **Descrição**: Bibliotecas para integrar autenticação biométrica (como impressão digital ou reconhecimento facial) e a senha do dispositivo, aumentando a segurança do aplicativo.

### **scrollable_positioned_list** - ^0.3.8
- **Objetivo**: Listas com rolagem personalizada.
- **Descrição**: Permite criar listas roláveis com posições personalizadas. Usada no projeto para permitir rolagem precisa em telas como a de agendamentos, facilitando a navegação.

### **package_info_plus** - ^9.0.0
- **Objetivo**: Informações do pacote.
- **Descrição**: Utilizada para obter informações sobre o pacote do aplicativo, como versão, número de build e outras configurações do app.

### **url_launcher** - ^6.2.6
- **Objetivo**: Abrir links externos.
- **Descrição**: Facilita a abertura de links no navegador ou em outros aplicativos (como chamar números de telefone, abrir links de e-mail, etc.).

### **share_plus** - ^9.0.0
- **Objetivo**: Compartilhamento de conteúdo.
- **Descrição**: Permite que o usuário compartilhe conteúdo (texto, imagens, arquivos) com outros aplicativos instalados no dispositivo, como redes sociais, e-mail, etc.

### **flutter_local_notifications** - ^19.4.2
- **Objetivo**: Notificações locais.
- **Descrição**: Permite o envio de notificações locais para o usuário, com suporte a agendamento e personalização, útil para alertas e lembretes sobre medicamentos.

### **timezone** - ^0.10.1
- **Objetivo**: Manipulação de fusos horários.
- **Descrição**: A biblioteca lida com fusos horários para garantir que as notificações sejam enviadas no horário correto, mesmo quando o dispositivo está em fusos horários diferentes.

### **fl_chart** - ^1.1.1
- **Objetivo**: Gráficos.
- **Descrição**: Usada para gerar gráficos e visualizações de dados, especialmente útil para mostrar informações sobre saúde (como gráficos de pressão arterial, por exemplo).

### **permission_handler** - ^11.3.1
- **Objetivo**: Solicitação de permissões.
- **Descrição**: Biblioteca para solicitar permissões em tempo de execução, como acesso à câmera, localização, armazenamento e outras permissões sensíveis no dispositivo.

### **jbh_ringtone** - ^1.0.3
- **Objetivo**: Tocar toques personalizados.
- **Descrição**: Permite tocar toques personalizados nas notificações, oferecendo uma experiência diferenciada ao usuário.

### **device_info_plus** - ^10.1.2
- **Objetivo**: Informações do dispositivo.
- **Descrição**: Fornece detalhes sobre o dispositivo, como modelo, sistema operacional, versão e outros dados importantes para otimização e diagnóstico.

### **pdf** – ^3.11.3

- **Objetivo**: Criação e manipulação de PDFs.
- **Descrição**: Biblioteca utilizada para gerar documentos em PDF diretamente no Flutter. Permite criar layouts personalizados com textos, imagens, tabelas e outros elementos gráficos. É ideal para gerar relatórios, comprovantes, documentos exportáveis e conteúdos impressos dentro do próprio app.

### **printing** – ^5.13.1

- **Objetivo**: Impressão e geração de arquivos no Android/iOS.
- **Descrição**: Trabalha em conjunto com a biblioteca pdf, permitindo visualizar, compartilhar e enviar documentos PDF para impressão em dispositivos físicos. Também possibilita salvar arquivos gerados no dispositivo, tornando o fluxo de geração de relatórios e documentos mais completo e integrado ao sistema do usuário.

### **csv** – ^6.0.0

- **Objetivo**: Exportação e leitura de dados em CSV.
- **Descrição**: Biblioteca utilizada para criar, ler e manipular arquivos no formato CSV (Comma-Separated Values). É especialmente útil para exportar listas, tabelas, relatórios e dados estruturados de forma simples, permitindo que o usuário abra essas informações em aplicativos externos como Excel, Google Sheets, LibreOffice, entre outros.

## Outras Ferramentas:
- **IDE:** O desenvolvimento foi realizado utilizando Visual Studio Code (versão 1.103.2), com plugins para Flutter e Dart que facilitam a codificação, depuração e testes.

- **EMULADOR:** Android Studio (versão 2025.1.2 Patch 2) foi utilizado para emulação de dispositivos Android, permitindo testes em diferentes configurações de hardware e sistemas operacionais. O emulador integrado do Android Studio oferece suporte robusto para simular cenários reais de uso, como diferentes tamanhos de tela e versões do sistema operacional.

- **Controle de Versão:** O projeto utiliza Git, hospedado no GitHub, para versionamento e colaboração entre os membros da equipe.

## Este projeto é licenciado sob os termos da **Licença MIT**:

A Licença MIT é uma licença de software livre permissiva, o que significa que ela impõe restrições mínimas na reutilização de software coberto. Essencialmente, você pode fazer o que quiser com o software, desde que inclua o aviso original de direitos autorais e uma cópia da licença em qualquer cópia ou parte substancial do software. Para visualizar o texto completo da licença, consulte o arquivo [LICENSE](https://github.com/DiogenesCasale/MeAlerte/blob/dev/LICENSE).
