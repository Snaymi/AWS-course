# Checklist do Laboratório EC2

## Antes de iniciar

- [ ] Confirmar a região selecionada.
- [ ] Verificar permissões da conta.
- [ ] Definir o objetivo do laboratório.
- [ ] Planejar as portas necessárias.
- [ ] Evitar dados sensíveis.
- [ ] Definir tags e critério de limpeza.

## Criação e segurança

- [ ] Escolher AMI compatível.
- [ ] Escolher tipo adequado ao estudo.
- [ ] Configurar par de chaves ou Session Manager.
- [ ] Revisar VPC, sub-rede e IP público.
- [ ] Restringir Security Group.
- [ ] Revisar EBS, criptografia e `Delete on termination`.

## Conexão e validação

- [ ] Aguardar `running` e status checks saudáveis.
- [ ] Conectar usando método documentado.
- [ ] Validar hostname, disco, memória e rede.
- [ ] Confirmar serviço web e portas necessárias.
- [ ] Registrar resultados sem segredos.

## Monitoramento e documentação

- [ ] Observar CPU, rede, disco e logs.
- [ ] Registrar alterações e decisões.
- [ ] Adicionar somente capturas reais e censuradas.
- [ ] Conferir links e referências.

## Encerramento e revisão

- [ ] Parar ou encerrar a instância conforme o objetivo.
- [ ] Remover recursos temporários.
- [ ] Revisar EBS, snapshots, Elastic IP e alarmes.
- [ ] Conferir custos e orçamento.
- [ ] Revisar o conteúdo do repositório.
- [ ] Executar `git diff --check` e `git status`.
