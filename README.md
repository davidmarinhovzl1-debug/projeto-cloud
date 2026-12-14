# Projeto Cloud Computing

## Identificação
- Aluno: David Marinho
- Número: 22505843
- Instituição: ISLA Gaia
- Ano letivo: 2026/2027
- Versão: v1.0

## Aplicação
https://app.davidmarinho.me

## Infraestrutura
- Microsoft Azure
- Máquina virtual: proj-david
- Ubuntu Server 24.04 LTS
- Standard B2ats v2
- Região: Austria East
- Swap: 1 GB

## Tecnologias
- HTML e CSS
- Docker e Docker Compose
- Nginx como proxy inverso
- Let's Encrypt e Certbot
- Azure NSG, UFW e Fail2ban

## Arquitetura

Navegador → DNS → Azure NSG → UFW
→ Nginx (HTTPS 443)
→ Docker (127.0.0.1:8080)
→ Aplicação web (porta 80 do contentor)

## Segurança
- SSH exclusivamente por chave
- Login root desativado
- SSH restrito por IP no Azure NSG
- Portas autorizadas: 22, 80 e 443
- Contentor acessível apenas localmente
- Atualizações automáticas
- Redirecionamento HTTP para HTTPS
- Renovação automática do certificado
- Versão do Nginx ocultada externamente
- HSTS
- Content-Security-Policy
- Permissions-Policy
- X-Frame-Options
- X-Content-Type-Options
- Referrer-Policy

## Executar a aplicação

    sudo docker compose up -d --build

## Testes realizados
- HTTP: 301 Moved Permanently
- HTTPS: 200 OK
- Renovação do certificado: sucesso
- Reinício da VM: sucesso
- Arranque automático do contentor: sucesso
- Security Headers: A+

Testes realizados em 14/12/2026.

## Estado
Parte 1 implementada e operacional.
Preparada para a Parte 2: deploy automatizado.
