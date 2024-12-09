Servidores EC2

# Cobrança do serviço EC2

## On-demand ($$$)

- Serviço ao preço cheio
- Não necessita de contratação antecipada
- Uso sob-demanda

## Reserved ($$)

- Contratação de período de forma antecipada
- Possível desconto de 75%

## Spot Instance ($)

- Leilão de preço por instâncias ociosas na AWS
- Possível desconto de 90%
- AWS pode interromper instância a qualquer momento

## Dedicated Instance ($$$$)

- Virtual Machine 
- Uso exclusivo

## Dedicated Hosts ($$$$$)

- Server
- Uso exclusivo

## Saving Plans

- Planos com precificação sob-medida
- Orçamento para planos de uso por período previamente estimado


# Período de cobrança no serviço EC2

## Imagens comerciais

- Máquinas com sistemas operacionais Windows, Red Hat, SUSE, etc
- Versões que sejam Enterprise edition 
- Cobrança por hora
- Mínimo de cobrança: 1 hora
- Exemplos: 10 minutos ativo = cobrado por 1 hora, 1h10 minutos ativo = cobrado por 2 horas

## Imagens Linux

- Máquinas com sistemas operacionais Linux versão AWS, Ubuntu, etc
- Versões que sejam comunity edition
- Cobrança por segundos
- Mínimo de cobrança: 1 minuto

## Volume EBS

- Disco usado para armazenar o sistema operacional ou manter os arquivos em disco  (dependendo da configuração)
- Cobrança por segundos
- Mínimo de cobrança: 1 minuto 


# Instâncias Reservadas 

As Reserved Instance são instancias contradas por um período de tempo pré determinado (1 a 3 anos), possibilitando valores melhores de contratação, e se dividem em duas opções:

## Standard

- versão mais econômica 
- opções de mudanças menos flexíveis, como mudar Zona de Disponibilidade, Tipo da Instância e Tipo de Rede

## Convertible

- versão um pouco mais cara
- mais opções de mudanças, como Sistema Operacional, família do tipo da instância, além das opções presentes na Standard 


# Os tipos de Saving Plans

## Compute Plans

- Contratos de 1 a 3 anos
- Planos para Fargate, Lambda e EC2
- Disponível para qualquer região,  família de Tipo de instância, tamanho, sistema operacional

## EC2 Plans

- Contratos de 1 a 3 anos
- Restrito ao serviço EC2
- Precisa selecionar Região e família do tipo de instância 
- Liberado para qualquer tamanho e sistema operacional 


# Ciclos de vida das instâncias e seus estados

## Estados possíveis para sua instância 

- Pending
- Running
- Rebooting
- Stopping
- Stopped
- Hibernating (depende do tipo de instância)
- Shuting Down
- Terminated

<elaborar desenho com ciclo de vida>


# Placement Group: Agrupamento de máquinas 

Organização de máquinas entre zonas de Disponibilidade.

- Cluster
- Partition
- Spread

