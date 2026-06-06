# Semana 02 - Linux Essencial para DevOps

## Objetivo

Este laboratório tem como objetivo praticar comandos Linux usados em ambientes reais de infraestrutura, suporte, cloud e DevOps.

## Cenário real de empresa

Imagine que uma aplicação hospedada em um servidor Linux começou a apresentar lentidão.

Antes de reiniciar serviços ou escalar o problema, um profissional de DevOps ou infraestrutura precisa verificar informações básicas do ambiente, como sistema operacional, disco, memória, processos, rede e conectividade.

Este laboratório simula essa primeira análise técnica.

## Perguntas que este laboratório ajuda a responder

- Em qual servidor ou ambiente estou?
- Qual usuário estou usando?
- Onde estou no sistema de arquivos?
- O disco está cheio?
- A memória está sendo muito usada?
- Quais processos estão rodando?
- A rede está funcionando?
- Consigo testar conexão HTTP?
- Como documentar uma análise técnica no Git?

## Comandos que serão praticados

- `whoami` - mostra o usuário atual
- `hostname` - mostra o nome da máquina
- `pwd` - mostra o diretório atual
- `ls -la` - lista arquivos e pastas com detalhes
- `df -h` - mostra uso de disco
- `free -h` - mostra uso de memória
- `ps aux` - lista processos em execução
- `top` - monitora processos em tempo real
- `ip addr` - mostra interfaces de rede
- `ping` - testa conectividade
- `curl` - testa requisições HTTP/HTTPS
- `uname -a` - mostra informações do sistema operacional

## Relação com DevOps

Antes de automatizar deploys, criar containers ou trabalhar com infraestrutura como código, é necessário entender como diagnosticar um ambiente Linux.

Esses comandos são usados em rotinas reais de troubleshooting, sustentação, cloud, pipelines e análise de incidentes.
