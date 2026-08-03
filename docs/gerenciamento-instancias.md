# Gerenciamento de Instâncias

## Fluxo de operação

Planeje a região, a AMI, o tipo, a rede, o Security Group, o armazenamento e as tags. Após iniciar, acompanhe os status checks antes de conectar. Registre alterações para que o laboratório seja reproduzível.

## Ações do ciclo de vida

| Ação | Resultado | Cuidados |
| --- | --- | --- |
| Iniciar | Coloca uma instância parada em execução. | Confirme IP e serviços. |
| Parar | Desliga e mantém a instância. | EBS pode continuar gerando custo. |
| Reinicializar | Reinicia o sistema operacional. | Pode causar indisponibilidade breve. |
| Hibernar | Preserva memória quando suportado. | Depende de tipo, AMI e configuração. |
| Encerrar | Remove a instância definitivamente. | Pode apagar o volume raiz. |

> [!WARNING]
> Encerrar uma instância pode remover definitivamente recursos associados.

## Imagens, volumes e endereços

Uma imagem criada a partir da instância pode servir de base para novas instâncias. Snapshots protegem volumes EBS em um ponto no tempo, mas precisam de política de retenção e custos controlados. Antes de anexar um volume, confirme zona, dispositivo e montagem no sistema operacional.

O endereço público pode mudar depois de parar e iniciar. Elastic IP fornece estabilidade, mas deve ser liberado quando não for necessário. Tags tornam busca, inventário e automação mais confiáveis.

## Alteração e acompanhamento

Alterar o tipo costuma exigir que a instância esteja parada e pode mudar capacidade, rede e custo. Acompanhe estado, status checks, console output, logs e métricas. Nunca considere uma instância pronta apenas porque está em `running`.

## Limpeza

Ao terminar, remova ou encerre a instância conforme o objetivo, revise volumes, snapshots, Elastic IP, alarmes e regras temporárias. Registre o que foi mantido e por quê.
