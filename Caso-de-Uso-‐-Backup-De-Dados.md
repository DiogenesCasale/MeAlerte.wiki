Este caso de uso ocorre quando o usuário deseja exportar ou restaurar dados do aplicativo, incluindo backup completo, utilizando arquivos JSON armazenados no dispositivo.

Para maiores informações sobre o requisito, consulte o [RF25](https://github.com/DiogenesCasale/MeAlerte/wiki/RF25).

## Autores:
Usuário.

## Pré-condição:
- O usuário deve estar logado.
- O aplicativo deve possuir dados armazenados para gerar backup.
- O armazenamento local deve estar disponível para criação dos arquivos JSON.

## Pós-condição:
- O sistema gera arquivos de backup completos conforme a solicitação do usuário.
- Os arquivos são salvos na pasta Downloads sendo o padrão de backup do aplicativo (me_alerte_backup_YYYYMMDD_HHmmss.json).
- Em caso de restauração, os dados importados substituem todos os dados atuais pelos dados de backup.
- O sistema informa o usuário sobre o sucesso (Backup salvo na pasta Downloads!) ou erro do processo (Erro ao criar backup: $e).
