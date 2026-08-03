# Conceitos do Amazon EC2

## Definição

Amazon Elastic Compute Cloud (EC2) fornece capacidade computacional redimensionável. Uma instância é uma máquina virtual criada a partir de uma AMI, conectada a uma rede virtual e apoiada por recursos de armazenamento.

## Virtualização e capacidade

A plataforma abstrai o hardware físico e apresenta vCPUs, memória, rede e discos conforme o tipo escolhido. Famílias gerais, de computação, memória, armazenamento e aceleração atendem perfis diferentes. A escolha deve partir do workload, não apenas do menor tamanho.

| Recurso | Pergunta de planejamento |
| --- | --- |
| vCPU | O processo precisa de paralelismo ou frequência? |
| Memória | O sistema mantém dados em memória? |
| Armazenamento | Precisa de desempenho, capacidade ou persistência? |
| Rede | Qual tráfego e latência são esperados? |

## AMIs e inicialização

Uma AMI reúne sistema operacional, software e configurações de inicialização. AMIs oficiais, próprias ou compartilhadas devem ser avaliadas quanto a origem, atualização e compatibilidade. User Data pode automatizar tarefas iniciais, mas deve ser idempotente e não conter segredos.

## Rede e localização

Regiões são áreas geográficas independentes; zonas de disponibilidade são localidades isoladas dentro delas. A seleção afeta latência, disponibilidade, serviços e custos. VPC, sub-redes, rotas, interfaces de rede e Security Groups compõem o caminho de comunicação.

## Outros conceitos

- **Tenancy:** define como o hardware é compartilhado ou dedicado, de acordo com requisitos e suporte do tipo.
- **Tags:** identificam ambiente, projeto, proprietário e finalidade.
- **Metadata Service:** fornece dados da instância; deve ser protegido e usado com as configurações de segurança recomendadas.
- **EBS:** fornece blocos persistentes e independentes do ciclo de CPU.

## Comparação de serviços

| Serviço | Abstração | Uso típico |
| --- | --- | --- |
| EC2 | Máquina virtual administrada pelo usuário | Controle de sistema e aplicações persistentes. |
| Lambda | Função gerenciada por eventos | Execuções curtas sem administrar servidor. |
| ECS | Orquestração de contêineres | Aplicações empacotadas em containers. |
| Lightsail | Experiência simplificada | Projetos menores com configuração guiada. |

EC2 oferece controle, mas transfere ao usuário mais decisões de sistema, segurança, atualização e capacidade.
