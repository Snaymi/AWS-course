# Gerenciamento de Instâncias Amazon EC2 na AWS

Documentação desenvolvida como parte de um desafio prático da DIO. O projeto consolida conceitos de Amazon EC2 em material de estudo, sem afirmar a execução de operações reais em uma conta AWS.

## Sobre o desafio

O objetivo é consolidar conhecimentos sobre Amazon EC2, organizar processos técnicos e criar um material útil para estudos futuros. A documentação também demonstra boas práticas de organização de um projeto Markdown versionado no GitHub. O conteúdo é educacional e não representa um ambiente de produção.

## Objetivos de aprendizagem

- Compreender o funcionamento do Amazon EC2 e seu ciclo de vida.
- Entender AMIs, tipos de instância, regiões e zonas de disponibilidade.
- Configurar grupos de segurança e compreender o armazenamento EBS.
- Conhecer formas de conexão, métricas, estados e monitoramento.
- Aplicar práticas de segurança, custo e governança.
- Documentar processos técnicos de forma repetível.
- Utilizar Git e GitHub na entrega de documentação.

## Tecnologias e serviços abordados

| Item | Descrição |
| --- | --- |
| Amazon EC2 | Serviço de computação com capacidade redimensionável. |
| Amazon Machine Image | Modelo usado para iniciar uma instância. |
| Amazon EBS | Armazenamento em blocos persistente para EC2. |
| Security Groups | Firewall virtual associado à instância. |
| Elastic IP | Endereço IPv4 público estático associável a recursos. |
| IAM | Serviço de identidades e permissões da AWS. |
| Amazon CloudWatch | Métricas, logs, alarmes e observabilidade. |
| AWS Systems Manager | Administração sem depender de SSH público. |
| Git | Controle de versão distribuído. |
| GitHub | Plataforma para hospedar e colaborar em repositórios. |
| Markdown | Formato leve usado para estruturar a documentação. |

## O que é o Amazon EC2

EC2 significa *Elastic Compute Cloud*. É um serviço que fornece máquinas virtuais, chamadas instâncias, sob demanda na nuvem. O usuário escolhe capacidade de CPU, memória, rede e armazenamento conforme o objetivo do sistema.

Em vez de comprar e manter um servidor físico, é possível iniciar uma instância quando necessário e encerrá-la depois. A cobrança depende dos serviços e recursos utilizados, por isso o planejamento e a limpeza fazem parte do laboratório. Diferentemente da hospedagem compartilhada, EC2 oferece mais controle sobre sistema operacional, rede, permissões e ciclo de vida, mas também exige mais responsabilidade operacional.

## Principais conceitos

- **Instância:** máquina virtual em execução a partir de uma AMI.
- **AMI:** imagem com sistema operacional e configurações iniciais.
- **Tipo de instância:** combinação de vCPU, memória, rede e características de armazenamento.
- **Região:** área geográfica AWS que contém várias zonas.
- **Zona de disponibilidade:** localização isolada dentro de uma região.
- **Par de chaves:** credencial usada em determinados métodos de acesso; a chave privada nunca deve ser publicada.
- **Grupo de segurança:** conjunto de regras de tráfego de entrada e saída associado à interface de rede.
- **Volume EBS:** dispositivo de armazenamento em blocos que pode persistir além da execução.
- **IP público:** endereço acessível pela Internet, sujeito a mudanças em certos ciclos.
- **Elastic IP:** endereço público estático que pode ser reassociado, com custos e regras aplicáveis.
- **IAM Role:** identidade temporária atribuída à instância para acessar serviços sem chaves fixas.
- **User Data:** script executado durante a inicialização, conforme a AMI e o sistema.
- **Tags:** pares chave-valor para identificação, automação e rateio.

## Ciclo de vida de uma instância

| Estado | Significado | Gera cobrança de computação? | Observação |
| --- | --- | --- | --- |
| `pending` | Está sendo preparada. | Pode iniciar conforme o tipo de cobrança. | Aguarde a transição. |
| `running` | Está disponível para uso. | Sim, conforme o modelo aplicável. | Verifique saúde e acesso. |
| `stopping` | Está sendo parada. | Depende do processo e do recurso. | Não interrompa a operação sem necessidade. |
| `stopped` | Está desligada e pode ser iniciada. | Normalmente não para computação. | EBS e outros recursos podem continuar cobrando. |
| `shutting-down` | O encerramento foi solicitado. | Pode haver processamento final. | A ação é destrutiva. |
| `terminated` | Foi encerrada definitivamente. | Não. | Recursos associados podem ter sido removidos. |

Valores e condições variam por região, tipo e configuração. Parar não elimina volumes EBS, snapshots ou outros recursos automaticamente.

## Etapas gerais de um laboratório EC2

1. Acessar o console AWS e selecionar uma região.
2. Iniciar uma instância e escolher uma AMI.
3. Escolher um tipo adequado ao laboratório.
4. Configurar par de chaves, rede e Security Group.
5. Revisar armazenamento, adicionar tags e conferir o resumo.
6. Iniciar e aguardar o estado `running`.
7. Conectar, validar o ambiente e acompanhar métricas.
8. Interromper ou encerrar os recursos ao terminar.

Estas são instruções de estudo. Este repositório não provisiona instâncias automaticamente.

## Exemplo de configuração didática

| Item | Exemplo didático |
| --- | --- |
| AMI | Amazon Linux |
| Tipo de instância | Família adequada para laboratório |
| Armazenamento | Volume EBS |
| Protocolo de administração | SSH ou Session Manager |
| Acesso web | HTTP/HTTPS quando necessário |
| Tags | `Name`, `Environment` e `Project` |

## Segurança

Use o princípio do menor privilégio, limite portas ao necessário e evite SSH para `0.0.0.0/0`. Não armazene chaves privadas no repositório. Prefira IAM Roles e Session Manager quando disponíveis, mantenha o sistema atualizado, use tags e revise recursos ociosos. O usuário root não deve ser usado para tarefas diárias.

## Gerenciamento da instância

Iniciar torna uma instância parada disponível; interromper desliga sem apagá-la; reinicializar reinicia o sistema; hibernar preserva o estado de memória quando suportado; encerrar remove a instância e pode remover o volume raiz. **Encerrar é uma ação destrutiva.**

## Formas de conexão

- **EC2 Instance Connect:** acesso pelo console, sem administrar uma chave persistente, quando suportado; requer rede e permissões adequadas.
- **SSH:** controle tradicional em Linux; exige chave, usuário correto e porta restrita.
- **Session Manager:** sessão auditável sem abrir SSH público; requer agente e IAM Role configurados.
- **RDP:** administração gráfica de Windows; deve ser restrita e protegida.

## Armazenamento EBS

Volumes EBS são discos virtuais. O volume raiz contém o sistema inicial; volumes adicionais podem guardar dados. Snapshots são cópias usadas para recuperação ou criação de volumes. É possível anexar e desanexar volumes respeitando o sistema operacional. Parar uma instância não apaga o EBS; confira `Delete on termination` antes de encerrar.

## Monitoramento

Verifique status da instância, CPU, rede, uso de disco, logs e alarmes. CloudWatch centraliza métricas e pode apoiar alertas. Observabilidade ajuda a distinguir falhas de aplicação, sistema, rede e capacidade.

## Custos

Considere tempo de execução, volumes EBS, snapshots, transferência de dados e Elastic IP. Recursos esquecidos podem continuar gerando custos. Encerre o laboratório, revise a região e use alertas e orçamento. Não use valores exatos nesta documentação, pois preços e condições mudam.

## Arquitetura representativa

```mermaid
flowchart LR
    U[Usuário] -->|HTTPS| SG[Security Group]
    SG --> EC2[Instância EC2]
    EC2 --> EBS[Volume EBS]
    EC2 --> CW[Amazon CloudWatch]
    IAM[IAM Role] --> EC2
```

O usuário chega à instância por regras controladas do Security Group. A instância usa EBS para dados, CloudWatch para observabilidade e uma IAM Role para acessar serviços sem credenciais estáticas.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── conceitos-ec2.md
│   ├── gerenciamento-instancias.md
│   ├── seguranca-boas-praticas.md
│   ├── comandos-e-exemplos.md
│   ├── troubleshooting.md
│   └── checklist-laboratorio.md
└── images/
    └── README.md
```

Use os documentos complementares:

- [Conceitos do Amazon EC2](./docs/conceitos-ec2.md)
- [Gerenciamento de instâncias](./docs/gerenciamento-instancias.md)
- [Segurança e boas práticas](./docs/seguranca-boas-praticas.md)
- [Comandos e exemplos](./docs/comandos-e-exemplos.md)
- [Solução de problemas](./docs/troubleshooting.md)
- [Checklist do laboratório](./docs/checklist-laboratorio.md)
- [Orientações para imagens](./images/README.md)

## Principais aprendizados

Durante o estudo, foi possível compreender que EC2 oferece maior controle sobre o sistema operacional, Security Groups funcionam como firewall virtual, AMIs influenciam a configuração inicial e volumes e instâncias têm ciclos relacionados, porém distintos. Também se destaca que parar não é encerrar, custos devem ser acompanhados, tags apoiam governança, automação exige segurança e documentação favorece repetibilidade.

## Boas práticas

- Restringir acesso, portas e permissões.
- Planejar custos e limpar recursos ao final.
- Usar backup, snapshots e monitoramento conforme a necessidade.
- Padronizar nomes e tags.
- Atualizar o sistema e revisar acessos periodicamente.
- Registrar decisões, testes e procedimentos.

## Possíveis melhorias futuras

Automatização com Terraform ou CloudFormation, Auto Scaling, Load Balancer, alarmes, CI/CD, Session Manager e arquitetura em múltiplas zonas de disponibilidade estão fora do escopo inicial, mas são evoluções naturais.

## Capturas de tela

Capturas reais podem ser adicionadas posteriormente em [`/images`](./images). Sugestões: seleção da AMI, tipo de instância, Security Group, instância em execução, monitoramento, conexão e encerramento. Não invente imagens nem inclua links quebrados.

## Referências

- Documentação oficial do Amazon EC2.
- Documentação oficial de Security Groups.
- Documentação oficial do Amazon EBS.
- Documentação oficial do AWS Systems Manager.
- Documentação oficial do Amazon CloudWatch.
- Documentação oficial do GitHub.
- Guia de Markdown do GitHub.

## Autor

Desenvolvido por **Snaymi** como parte de um desafio prático da DIO.

## Status do projeto

Documentação inicial concluída.
