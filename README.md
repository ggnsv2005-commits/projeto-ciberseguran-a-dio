# projeto-ciberseguran-a-dio
Projeto prático de cibersegurança com kali linux, Nmap, Medusa e DVWA
# Projeto de Cibersegurança — DIO

## 1. Objetivo
Este projeto tem como objetivo estudar conceitos de cibersegurança por meio de um laboratório controlado, identificando serviços ativos, testando autenticação e compreendendo medidas de proteção contra acessos não autorizados.

## 2. Ferramentas utilizadas
- Kali Linux
- Metasploitable 2
- DVWA (Damn Vulnerable Web Application)
- Nmap
- Medusa
- Oracle VirtualBox

## 3. Configuração do laboratório
Foi criada uma rede Host-Only no VirtualBox, permitindo a comunicação entre as máquinas virtuais sem expor o laboratório diretamente à rede externa.

- Kali Linux: 192.168.56.101
- Metasploitable 2: 192.168.56.102

A comunicação entre as máquinas foi verificada com o comando ping.

## 4. Identificação de serviços com Nmap
Foi realizada uma análise com o Nmap para identificar portas e serviços ativos no Metasploitable 2.

Portas identificadas:
- 21 — FTP
- 22 — SSH
- 23 — Telnet
- 25 — SMTP
- 53 — DNS
- 80 — HTTP

## 5. Teste no DVWA
Foi acessada a aplicação DVWA no ambiente de laboratório.

O nível de segurança foi configurado como LOW.

Na seção Brute Force, foi realizado um teste manual de autenticação com as credenciais de demonstração:
- Usuário: admin
- Senha: password

Resultado: acesso permitido. A aplicação exibiu a mensagem "Welcome to the password protected area admin".

## 6. Medidas de proteção recomendadas
- Utilizar senhas fortes e exclusivas.
- Limitar tentativas de login.
- Implementar autenticação multifator (MFA).
- Monitorar tentativas de acesso suspeitas.
- Utilizar protocolos seguros.
- Manter sistemas e aplicações atualizados.

## 7. Conclusão
A prática permitiu conhecer ferramentas de análise de rede, identificar serviços ativos e compreender os riscos de autenticação fraca.

Todos os testes foram realizados em ambiente virtual controlado, com finalidade educacional.

**Projeto desenvolvido para fins de estudo — DIO.**                                                                                                                ## 8. Verificação do módulo FTP com Medusa

Foi verificada a disponibilidade do serviço FTP no Metasploitable 2.

- IP de destino: 192.168.56.102
- Porta: 21
- Serviço: FTP
- Estado: OPEN
- Ferramenta: Medusa 2.3
- Módulo FTP: identificado e carregado com sucesso.

O módulo foi verificado, mas não foi realizado teste automatizado de autenticação.
