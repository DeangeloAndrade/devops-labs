# Análise do Diagnóstico Linux - Semana 02

## Objetivo

Este documento interpreta os dados coletados no arquivo `resultado-diagnostico.md`, simulando uma análise técnica inicial em um ambiente Linux.

## Resumo da análise

Foram verificados os seguintes pontos:

- Identificação do ambiente
- Uso de disco
- Uso de memória
- Processos em execução
- Interfaces de rede
- Conectividade externa
- Teste HTTP/HTTPS

## Pontos analisados

### 1. Identificação do ambiente

Foi validado o usuário atual, hostname, kernel/sistema operacional e diretório de execução.

Esse tipo de validação é importante para confirmar se estamos analisando o ambiente correto.

### 2. Uso de disco

O comando `df -h` foi utilizado para verificar o consumo de disco.

Em ambientes corporativos, disco cheio pode causar falhas em aplicações, bancos de dados, logs e serviços.

### 3. Uso de memória

O comando `free -h` foi utilizado para verificar o consumo de memória.

Esse dado ajuda a identificar possíveis gargalos, consumo excessivo ou necessidade de investigação de processos.

### 4. Processos

O comando `ps aux | head -15` foi utilizado para listar processos em execução.

Essa análise ajuda a entender quais processos estão ativos no ambiente.

### 5. Rede

O comando `ip addr` foi utilizado para verificar interfaces de rede e endereços IP.

Essa etapa é importante para validar conectividade e configuração de rede.

### 6. Conectividade

O comando `ping -c 4 google.com` foi usado para testar conectividade externa.

Esse teste ajuda a confirmar se o ambiente consegue resolver nomes DNS e acessar a internet.

### 7. Teste HTTP/HTTPS

O comando `curl -I https://github.com` foi usado para validar acesso HTTP/HTTPS.

Esse teste é útil para confirmar se o servidor consegue acessar serviços externos, APIs, repositórios ou endpoints.

## Conclusão

A coleta realizada representa uma análise inicial de troubleshooting Linux.

Esse tipo de diagnóstico é essencial antes de reiniciar serviços, alterar configurações ou escalar um incidente.

Em um ambiente real, essa documentação poderia ser anexada a um chamado, usada em uma análise de incidente ou compartilhada com o time técnico.
