# medusa-brute-force-lab
Projeto prático de Cibersegurança utilizando Kali Linux e Medusa para estudar testes de autenticação FTP, HTTP e SMB em um laboratório controlado com Metasploitable.
# Projeto: Testes de força bruta com Medusa e Kali Linux

## 1. Introdução

Este projeto foi desenvolvido como atividade prática de estudos em Cibersegurança, com o objetivo de compreender o funcionamento de testes de força bruta (*Brute Force*) e técnicas de enumeração de usuários em serviços de rede.

Para a realização dos testes, foi utilizado o Kali Linux, juntamente com a ferramenta Medusa, em um ambiente de laboratório controlado.

As atividades envolveram testes nos serviços FTP, HTTP (DVWA) e SMB, permitindo observar como credenciais fracas e configurações inadequadas podem representar riscos à segurança de sistemas.

Todos os testes foram realizados em ambiente próprio e autorizado, com finalidade exclusivamente educacional.

## 2. Objetivos

- Compreender o funcionamento de testes de força bruta.
- Conhecer e utilizar a ferramenta Medusa.
- Realizar testes controlados em serviços FTP, HTTP e SMB.
- Identificar usuários por meio de técnicas de enumeração.
- Analisar os resultados obtidos durante os testes.
- Compreender os riscos relacionados ao uso de senhas fracas.
- Identificar medidas de prevenção contra tentativas de acesso não autorizado.

## 3. Ambiente e configuração do laboratório

O ambiente foi configurado utilizando máquinas virtuais no Oracle VirtualBox, permitindo executar os testes de forma isolada e controlada.

**Ambiente utilizado:**

- Sistema operacional: Kali Linux
- Máquina de destino: Metasploitable
- Virtualização: Oracle VirtualBox
- Ferramenta principal: Medusa v2.3
- Endereço IP do alvo: `192.168.56.103`
- Serviços analisados: FTP, HTTP e SMB

## 4. Ferramentas utilizadas

### Kali Linux

Distribuição Linux voltada para testes de segurança da informação, auditoria e análise de vulnerabilidades.

### Medusa

Ferramenta utilizada para realizar testes de autenticação em diferentes serviços de rede.

### DVWA

Damn Vulnerable Web Application, aplicação web intencionalmente vulnerável, utilizada para fins de estudo e prática de segurança.

### Enumeração SMB

Técnica utilizada para identificar informações de usuários e recursos disponibilizados por serviços SMB.

## 5. Atividades realizadas

### 5.1. Teste de autenticação no serviço FTP

**Objetivo:** verificar a resistência da autenticação FTP utilizando combinações de usuários e senhas em um ambiente controlado.

**Comandos utilizados:**

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt

echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt

medusa -h 192.168.56.103 -U users.txt -P pass.txt -M ftp -t 6
```

**Resultado obtido:**

Durante a execução do Medusa, foi identificada uma combinação de credenciais aceita pelo serviço FTP.

- Serviço: FTP
- Endereço do alvo: `192.168.56.103`
- Usuário identificado: `msfadmin`
- Resultado: autenticação identificada com sucesso.

A senha foi omitida deste relatório para evitar a exposição de credenciais.

**Análise:**

O resultado demonstra como a utilização de senhas previsíveis ou fracas pode comprometer a segurança de serviços de autenticação.

A identificação de uma combinação válida evidencia a importância de utilizar senhas fortes e mecanismos de proteção contra tentativas repetidas de login.

**Evidência:**

![Resultado do teste FTP](imagens/resultado-ftp.png.png)

---

### 5.2. Teste de autenticação em aplicação web (DVWA)

**Objetivo:** estudar o comportamento da autenticação HTTP por meio de testes controlados utilizando o Medusa e a aplicação DVWA.

**Comando utilizado durante o teste:**

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt

echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt

medusa -h 192.168.56.103 -U users.txt -P pass.txt -M http \
-m PAGE:'\dvwa\login.php' \
-m FORM:'username=^USER^&password=^PASS^&login=login' \
-m 'FAIL=Login failed' -t 6
```

**Observação sobre o comando:**

Durante a execução, foram apresentados avisos como `WARNING: Invalid method`, indicando problemas na interpretação de parâmetros pelo
