# Projeto Cloud Computing

## Identificação
- Aluno: David Marinho
- Número: 22505843
- Instituição: ISLA Gaia
- Versão: v1.0

## Infraestrutura
- Microsoft Azure
- Ubuntu Server 24.04 LTS
- Standard B2ats v2
- Região: Austria East

## Tecnologias
- Docker e Docker Compose
- Nginx como proxy inverso
- SSH por chave
- Fail2ban
- Firewall UFW e Azure NSG

## Executar a aplicação

sudo docker compose up -d --build

## Arquitetura

Navegador -> DNS -> NSG -> UFW -> Nginx
-> Contentor Docker (127.0.0.1:8080)

## Estado

Aplicação disponível por HTTP.
Domínio e HTTPS ainda em configuração.
