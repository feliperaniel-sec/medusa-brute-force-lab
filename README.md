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

Durante a execução, foram apresentados avisos como `WARNING: Invalid method`, indicando problemas na interpretação de parâmetros pelo módulo HTTP. Portanto, este comando está registrado como o comando utilizado durante a atividade, mas não deve ser tratado como uma configuração validada ou como exemplo de comando funcional.

**Resultado obtido:**

Durante a execução, o Medusa apresentou nove registros `ACCOUNT FOUND`, envolvendo quatro nomes de usuários:

- `user`
- `msfadmin`
- `admin`
- `root`

Entretanto, também foram apresentados avisos relacionados a métodos inválidos.

Por esse motivo, os resultados foram registrados como combinações reportadas pela ferramenta, mas não devem ser considerados credenciais confirmadas sem validação manual na tela de autenticação do DVWA.

**Análise:**

A atividade permitiu observar como ferramentas automatizadas podem testar combinações de usuários e senhas em aplicações web.

Também demonstrou a importância de interpretar corretamente as mensagens apresentadas pela ferramenta, pois um resultado automatizado não deve ser considerado válido sem a devida verificação.

**Evidência:**

![Resultado do teste DVWA](imagens/resultados-dvwa.png.png )
![Resultado do teste DVWA](imagens/resultado-dvwa.png.png)

---

### 5.3. Enumeração de usuários no serviço SMB

**Objetivo:** identificar usuários e informações disponibilizadas pelo serviço SMB do ambiente de laboratório, utilizando técnicas de enumeração.

**Comando utilizado:**

```bash
enum4linux -a 192.168.56.103 | tee enum4_output.txt
```

**Resultado obtido:**

Durante a enumeração, foi possível identificar diversos nomes de usuários e seus respectivos RIDs.

Entre os nomes identificados estão:

- `root`
- `admin`
- `msfadmin`
- `service`
- `www-data`
- `postgres`
- `mysql`
- `backup`
- `nobody`
- `sshd`

A identificação desses nomes não confirma que todas as contas estejam habilitadas para autenticação ou que suas credenciais sejam válidas.

**Análise:**

A enumeração de usuários pode fornecer informações que facilitam etapas posteriores de uma avaliação de segurança, pois permite identificar nomes de contas existentes no serviço.

Por isso, é importante restringir o acesso às informações administrativas e evitar a exposição desnecessária de dados sobre usuários e recursos da rede.

**Evidência:**

![Resultado da enumeração SMB](imagens/resultados-usuários-SMB.png.png)

---

### 5.4. Teste de autenticação no serviço SMB

**Objetivo:** verificar se as combinações de usuários e senhas utilizadas nos testes permitiam autenticação no serviço SMB.

**Comandos utilizados:**

```bash
echo -e "user\nmsfadmin\nservice\nroot" > users.txt

echo -e "password\n123456\nWelcome123\nmsfadmin" > pass.txt

medusa -h 192.168.56.103 -U users.txt -P pass.txt -M smbnt -t 2 -T 50

smbclient -L //192.168.56.103 -U msfadmin
```

**Resultado obtido:**

Durante a execução do Medusa, foi identificada uma combinação de credenciais aceita pelo serviço SMB.

- Serviço: SMBNT
- Endereço do alvo: `192.168.56.103`
- Usuário identificado: `msfadmin`
- Resultado: `SUCCESS`
- Recurso: `ADMIN$`
- Permissão indicada pela ferramenta: `Access Allowed`

A senha foi omitida deste relatório para evitar a exposição de credenciais.

**Análise:**

O resultado apresentado pelo Medusa indica que a autenticação foi bem-sucedida e que o acesso ao recurso administrativo `ADMIN$` foi permitido.

Esse resultado merece atenção porque o acesso a compartilhamentos administrativos pode representar um risco significativo quando contas possuem senhas fracas ou permissões excessivas.

A atividade também demonstrou como informações obtidas durante a enumeração de usuários podem contribuir para a análise da segurança de um serviço SMB.

**Evidência:**

![Resultado da autenticação SMB](imagens/resultado-smb.png.png)

---

## 6. Análise geral dos resultados

As atividades realizadas permitiram observar diferentes aspectos da segurança de serviços de rede e aplicações web.

Os principais resultados foram:

| Atividade | Resultado |
|---|---|
| FTP | Uma combinação de credenciais identificada pelo Medusa. |
| DVWA HTTP | Nove registros `ACCOUNT FOUND`, sem confirmação manual das credenciais devido aos avisos apresentados. |
| Enumeração SMB | Identificação de diversos nomes de usuários e respectivos RIDs. |
| Autenticação SMB | Uma combinação identificada com autenticação bem-sucedida e acesso permitido ao recurso `ADMIN$`. |

Os testes demonstraram que senhas fracas, exposição de informações sobre usuários e permissões administrativas podem aumentar os riscos de comprometimento de um sistema.

Também foi possível compreender a importância de analisar as mensagens das ferramentas e validar os resultados antes de tirar conclusões.

## 7. Medidas de prevenção

Para reduzir os riscos de ataques de força bruta e acessos não autorizados, algumas medidas de segurança são recomendadas:

- Utilizar senhas fortes, longas e exclusivas.
- Evitar senhas previsíveis ou relacionadas ao nome do usuário.
- Implementar bloqueio temporário após várias tentativas incorretas de autenticação.
- Utilizar autenticação multifator (MFA), quando disponível.
- Monitorar registros de autenticação e atividades suspeitas.
- Restringir o acesso a serviços FTP e SMB.
- Desabilitar contas e serviços que não são utilizados.
- Aplicar o princípio do menor privilégio.
- Restringir o acesso a compartilhamentos administrativos.
- Manter sistemas e serviços atualizados.

## 8. Conclusão

A realização deste projeto proporcionou uma experiência prática com a ferramenta Medusa e com técnicas utilizadas em testes de segurança da informação.

Durante as atividades, foram realizados testes de autenticação nos serviços FTP, HTTP e SMB, além de uma etapa de enumeração de usuários.

Os resultados permitiram compreender como credenciais fracas e informações expostas podem facilitar tentativas de acesso não autorizado.

Além disso, o projeto contribuiu para o desenvolvimento de conhecimentos práticos sobre Kali Linux, serviços de rede, autenticação e análise de segurança.

A atividade reforçou a importância de utilizar ferramentas de segurança de maneira responsável e sempre em ambientes autorizados.

## 9. Referências

- Medusa: https://github.com/foofus/medusa
- Kali Linux: https://www.kali.org/docs/
- DVWA: https://github.com/digininja/DVWA

---

**Projeto desenvolvido para fins educacionais e de aprendizado em Cibersegurança.**
