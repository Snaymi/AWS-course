# Segurança e Boas Práticas

## Responsabilidade compartilhada

A AWS protege a infraestrutura física e o serviço; o cliente continua responsável por sistema operacional, dados, identidade, regras de rede e configuração dos recursos. A divisão exata varia por serviço.

## Identidade e acesso

Use IAM com menor privilégio, grupos e funções específicas. Prefira IAM Roles para aplicações em EC2 e evite chaves permanentes. Proteja a conta raiz, habilite autenticação forte e revise permissões.

## Rede e conexão

Security Groups devem permitir somente portas e origens necessárias. Restrinja SSH e RDP, prefira Session Manager quando possível e mantenha chaves privadas fora do Git. Atualize o sistema e remova regras temporárias.

## Dados e observabilidade

Considere criptografia de volumes e snapshots, proteção do Metadata Service, logs de acesso e alarmes. Não coloque segredos em User Data, scripts, imagens ou logs. Use tags para proprietário, ambiente e retenção.

## Checklist de segurança

- [ ] Menor privilégio aplicado.
- [ ] MFA e proteção da conta raiz revisadas.
- [ ] IAM Role usada em vez de credencial fixa.
- [ ] Portas abertas somente quando necessárias.
- [ ] SSH e RDP não liberados globalmente sem justificativa.
- [ ] Chaves privadas fora do repositório.
- [ ] EBS e snapshots avaliados para criptografia.
- [ ] Sistema, agente e serviços atualizados.
- [ ] Logs, status checks e alertas configurados conforme o objetivo.
- [ ] Recursos ociosos e custos revisados.
