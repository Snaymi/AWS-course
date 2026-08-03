# Troubleshooting

| Sintoma | Possível causa | Como verificar | Possível solução |
| --- | --- | --- | --- |
| Timeout no SSH | Rota, IP ou regra ausente | Estado, sub-rede e Security Group | Corrigir rota e origem autorizada. |
| Porta 22 bloqueada | Regra ou firewall do sistema | Regras e serviço SSH | Liberar apenas a origem necessária. |
| IP público ausente | Sub-rede/configuração sem IP | Atributos da interface | Usar caminho privado, bastion controlado ou Session Manager. |
| Usuário SSH incorreto | Usuário depende da AMI | Documentação da imagem | Usar o usuário da distribuição. |
| Chave recusada | Permissão/formato incorreto | Arquivo local e mensagem SSH | Ajustar permissão e par correto. |
| Instância não inicializada | Falha de AMI ou User Data | Console output e logs | Corrigir imagem ou script e recriar se necessário. |
| Status check falha | Problema de sistema ou infraestrutura | Status checks | Aguardar, reiniciar ou investigar o diagnóstico. |
| Web não inicia | Serviço parado | `systemctl status nginx` | Iniciar serviço e verificar logs. |
| Porta 80 bloqueada | Security Group ou firewall | Regras e firewall local | Liberar HTTP somente quando necessário. |
| Disco cheio | Dados ou logs excessivos | `df -h` | Limpar, rotacionar ou expandir volume. |
| Volume não montado | Dispositivo ou montagem ausente | `lsblk` e `mount` | Montar com cuidado e atualizar configuração persistente. |
| DNS indisponível | Propagação ou configuração | Resolver e testar rede | Conferir DNS e aguardar propagação. |
| Metadata não responde | Token/configuração do serviço | Configuração do Metadata Service | Usar o método recomendado e permissões adequadas. |
| Custo inesperado | Recursos esquecidos | Inventário por região | Encerrar, liberar e revisar orçamento. |
| Recurso não encontrado | Região diferente | Região do console/CLI | Selecionar a região correta. |

Não desative controles de segurança como primeira tentativa. Colete mensagens e contexto antes de alterar o ambiente.
