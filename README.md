Anotações Modulo 1
AWS

Regions
Projetadas para serem isoladas o que proporciona maior tolerância a falhas e instabilidade.
Uma region é composta por 2 ou + zonas de disponibilidade
Elas são literalmente áreas geográficas.
Availability Zone
São data centers independentes fisicamente, conectados logicamente
>Dentro de uma Region pode haver várias Availability Zone
Tópicos a considerar para escolher uma Region
Compliance
Disponibilidade de serviços
custos
latência

Modelos Cloud
Pricing Flexível: Pago somente pelo meu uso.
Variedade de serviços:Computação, armazenamento, banco de dados, machine learning, análise de dados. 

SAAS Software com serviços, paga por uso dos serviços. EX: Netflix, ERP

PAAS Implementação. Construir. Plataforma como serviço.

IAAS Tudo que será migrado, construído do zero, infraestrutura e pertence a você. 

Práticas de segurança:
Guardar a conta root
Não compartilhar os dados da conta root
Autenticador 
Estabelecer barreiras de permissão para os usuários 

Computação em Nuvem
EC2 -Elastic Compute Cloud > IAAS
Maquinas virtuais  [Servidor]
Composta por {CPU/MEMORIA/DISCO/REDE/SISTEMA OPERACIONAL}
*Eescolher a EC2 correta é crucial para garantir efeciencia, escalabilidade, economia
Familias de Instancias
Escalar Recursos
*Vertical> acrescentar ou diminuir recursos de um memso nó (cpu/memoria/storage)
*Horizontal > aumentar o numero de recursos (adicionar +1 instancia)

Armazenamento EBS - Elastic Book Storage
É um storage que pode ser anexado nas estancias EC2, com ele é possivel ter expansão de forma rapida. Seria como um Hd externo

S3 Amazon Simple Storage Service
Ex o sem parar
Um lugar para movimentar/processar arquivos
É um serviço de armazenamento em nuvem 

Amazon Machine Image
Uma imagem de maquina virtual pré configurada

Snapshot EBS - Modelo IAAS
Um serviço de backup nativo que faz backup dos volumes do EBS em detrminado momento 

OBS
S3 > lAMBDA
EC2 > EBS
