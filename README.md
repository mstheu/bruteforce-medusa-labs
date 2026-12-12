# bruteforce-medusa-labs




# Desafio DIO — Força Bruta com Medusa em Ambiente Controlado

 Objetivo

Simular ataques de força bruta em serviços vulneráveis, utilizando a ferramenta **Medusa** a partir de uma máquina **Kali Linux**, contra alvos propositalmente vulneráveis (**Metasploitable 2** e **DVWA**), em um laboratório totalmente isolado. O objetivo é compreender na prática como esse tipo de ataque funciona e quais medidas reduzem o risco em ambientes reais.

>  Este laboratório foi executado em ambiente **isolado e controlado**, apenas para fins educacionais. Testes de força bruta só devem ser realizados em sistemas próprios ou com autorização explícita.

---

 Ambiente de Testes

| Item | Detalhe |
|---|---|
| Hipervisor | VirtualBox |
| Máquina atacante | Kali Linux |
| Máquina alvo | Metasploitable 2 |
| Serviço web vulnerável | DVWA |
| Modo de rede | Rede Interna / Host-Only (isolada da internet) |
| IP do Kali | `192.168.X.X` |
| IP do Metasploitable | `192.168.X.X` |

![topologia da rede - adicionar print aqui]()

---

 Wordlists Utilizadas

**usuarios.txt**
```
admin
msfadmin
user
root
```

**senhas.txt**
```
123456
password
msfadmin
admin123
```

> As listas foram mantidas pequenas de propósito, apenas para fins de demonstração do processo.

---

 Testes Realizados

### 1. Força bruta em FTP

```bash
medusa -h 192.168.56.101 -U user -P pass -M ftp
```

![Resultado do ataque de força bruta em FTP](images/ftp_result.png)

**Resultado:**

O Medusa testou as combinações de usuário e senha das wordlists contra o serviço FTP do alvo (`192.168.56.101`). Após testar os 4 usuários com as 4 senhas da lista, encontrou uma credencial válida:

```
2026-12-12 11:02:16 ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

**Credencial encontrada:** `msfadmin` / `msfadmin`

### 2. Automação de tentativas em formulário web (DVWA)

```bash
medusa -h 192.168.56.101 -u admin -P pass -M web-form \
  -m FORM:"/dvwa/login.php" \
  -m DENY-SIGNAL:"login failed"
```

![Resultado do ataque automatizado no formulário de login do DVWA](images/dvwa_result.png)

**Resultado:**

O Medusa automatizou o envio do formulário de login do DVWA (`/dvwa/login.php`), identificando tentativas malsucedidas pelo texto "login failed" na resposta. Já na primeira senha testada, encontrou uma credencial válida:

```
2026-12-12 11:04:48 ACCOUNT FOUND: [web-form] Host: 192.168.56.101 User: admin Password: 123456 [SUCCESS]
```

**Credencial encontrada:** `admin` / `123456`

### 3. Password spraying em SMB

```bash
nxc smb 192.168.56.101 -u user -p pass --continue-on-success
```

> Para esse teste foi utilizado o **NetExec (nxc)**, alternativa moderna ao antigo CrackMapExec, que facilita o password spraying em SMB listando todas as combinações testadas e marcando as válidas com `[+]`.

![Resultado do password spraying em SMB](images/smb_result.png)

**Resultado:**

A ferramenta testou cada usuário da lista contra cada senha da lista (spraying), no serviço SMB (porta 445) do alvo Metasploitable. A flag `--continue-on-success` garante que o teste continue mesmo após achar uma credencial válida, permitindo ver todas as combinações. O host foi identificado como um sistema Unix com `SMBv1: True` e `Null Auth: True` — já um indício de configuração insegura por si só. Entre as combinações testadas, uma foi validada com sucesso:

```
[+] localdomain\msfadmin:msfadmin
```

**Credencial encontrada:** `msfadmin` / `msfadmin`

---

 Validação dos Acessos

| Serviço | Usuário | Senha | Status |
|---|---|---|---|
| FTP | msfadmin | msfadmin | ✅ Encontrada pelo Medusa |
| DVWA (web-form) | admin | 123456 | ✅ Encontrada pelo Medusa |
| SMB | msfadmin | msfadmin | ✅ Encontrada pelo NetExec |

*(Opcional: se quiser reforçar a documentação, faça o login manual em cada serviço com essas credenciais — ex: `ftp 192.168.56.101`, acessar o DVWA pelo navegador, e `nxc smb 192.168.56.101 -u msfadmin -p msfadmin` — e adicione um print de cada acesso confirmado.)*

---

 Recomendações de Mitigação

- Utilizar senhas fortes e únicas por serviço
- Implementar bloqueio de conta após X tentativas falhas (ex: `fail2ban`)
- Habilitar autenticação multifator (MFA) sempre que possível
- Limitar tentativas de login por IP/tempo (rate limiting)
- Desabilitar serviços desnecessários (ex: FTP anônimo, SMB exposto à internet)
- Monitorar e auditar logs de autenticação continuamente
- Utilizar CAPTCHA em formulários de login web

---

 Conclusão

Os três testes mostraram como senhas fracas e padronizadas comprometem rapidamente serviços diferentes (FTP, aplicação web e SMB). Em todos os casos, a credencial válida estava entre as primeiras tentativas de uma wordlist pequena e genérica — o que evidencia como um atacante real, com listas muito maiores (ex: `rockyou.txt`), teria ainda mais chance de sucesso contra senhas fracas.

O teste de SMB também mostrou um detalhe interessante: o host aceitava **SMBv1** e **Null Authentication**, duas configurações consideradas inseguras por padrão em ambientes atuais, o que amplia a superfície de ataque além da própria senha fraca.

*(Edite este parágrafo com suas próprias impressões: o que mais chamou sua atenção, dificuldades que teve configurando o ambiente, etc.)*

---

## 🔧 Ferramentas Utilizadas

- [Kali Linux](https://www.kali.org/)
- [Metasploitable 2](https://sourceforge.net/projects/metasploitable/)
- [DVWA](https://github.com/digininja/DVWA)
- [Medusa](https://github.com/jmk-foofus/medusa)
- [NetExec (nxc)](https://github.com/Pennyw0rth/NetExec)
- VirtualBox
