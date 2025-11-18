Este caso de uso ocorre quando o usuário deseja apagar permanentemente todos os dados do aplicativo a partir da tela "Perfil" na aba "Backup", removendo perfis, agendamentos, histórico, dados de saúde e arquivos de backup.

Para maiores informações sobre o requisito, consulte o [RF26](https://github.com/DiogenesCasale/MeAlerte/wiki/RF26).

## Autores:
Usuário.

## Pré-condição:
- O usuário deve estar logado.
- O usuário deve acessar a tela de Backup.
- O usuário deve confirmar a exclusão de todos os dados na mensagem de alerta "Confirmar Limpeza".
- O aplicativo deve ter permissão para excluir os arquivos locais.

## Pós-condição:
- Todas as tabelas e dados do banco são limpos.
- Arquivos de backup gerados pelo app são apagados.
- O sistema retorna ao estado inicial (como recém-instalado).
- O usuário é informado sobre a conclusão da operação.
