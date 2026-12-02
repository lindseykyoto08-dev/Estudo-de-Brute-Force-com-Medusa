# Criando um Ataque Brute Force de Senhas com Medusa e Kali Linux

## Objetivo

O objetivo deste projeto é documentar os estudos sobre ataques de força bruta, Password Spraying e Credential Stuffing, utilizando as ferramentas apresentadas nas aulas da DIO.

A proposta é compreender como esses ataques funcionam, conhecer as ferramentas utilizadas e identificar formas de prevenção.

## Conceitos estudados

### Brute Force

É um tipo de ataque que tenta descobrir uma senha testando várias combinações de caracteres até encontrar a correta.

### Password Spraying

É uma técnica que utiliza uma mesma senha em várias contas diferentes, tentando evitar bloqueios por excesso de tentativas em uma única conta.

### Credential Stuffing

Consiste em utilizar combinações de usuários e senhas que foram expostas em vazamentos de dados para tentar acessar outros serviços.

## Ferramentas estudadas

- Kali Linux: distribuição Linux utilizada em atividades de segurança da informação.
- Medusa: ferramenta utilizada para testar autenticações em diferentes serviços.
- Metasploitable 2: máquina virtual criada para estudos de segurança e testes em laboratório.
- DVWA: aplicação web vulnerável utilizada para praticar segurança de aplicações.
- Nmap: ferramenta utilizada para descoberta de hosts e identificação de serviços.
- Smbclient: ferramenta utilizada para acessar e interagir com compartilhamentos SMB.
- Hydra, Ncrack, John, WPScan e Patator: ferramentas apresentadas durante as aulas para diferentes atividades de testes de segurança.

## Ambiente de laboratório proposto

O ambiente apresentado no desafio utiliza:

- Kali Linux.
- Metasploitable 2.
- DVWA.
- VirtualBox.
- Rede interna ou Host-Only para manter as máquinas isoladas.

Os testes devem ser realizados somente em ambiente próprio e autorizado.

## Cenários propostos no desafio

### 1. Ataque de força bruta em FTP

O objetivo é compreender como o Medusa pode ser utilizado para testar combinações de usuários e senhas em um serviço FTP.

O cenário utiliza o serviço FTP da máquina Metasploitable 2 e listas de usuários e senhas.

A validação do acesso deve ser feita verificando se uma combinação de credenciais consegue autenticar no serviço.

### 2. Tentativas automatizadas em formulário web

O objetivo é estudar como funcionam as tentativas automatizadas de login em formulários web.

O cenário utiliza o DVWA, uma aplicação vulnerável criada para fins educacionais.

A atividade permite compreender os riscos de formulários de autenticação sem proteções adequadas contra tentativas repetidas.

### 3. Enumeração SMB e Password Spraying

O objetivo é compreender como funciona a identificação de usuários e os testes de autenticação em serviços SMB.

O cenário utiliza a máquina Metasploitable 2 e a ferramenta Smbclient para verificar o acesso aos compartilhamentos.

O Password Spraying permite estudar o risco de utilizar senhas fracas ou repetidas em várias contas.

## Listas de usuários e senhas

Para representar as listas utilizadas nesse tipo de atividade, foram preparados arquivos de exemplo na pasta `wordlists` deste repositório.

- `usuarios.txt`: contém nomes fictícios de usuários.
- `senhas.txt`: contém senhas fictícias para fins de estudo.

Esses exemplos não representam credenciais reais.

## Medidas de prevenção

Algumas medidas que ajudam a reduzir os riscos desses ataques são:

- Utilizar senhas fortes e diferentes para cada serviço.
- Ativar autenticação multifator (MFA).
- Limitar o número de tentativas de login.
- Monitorar tentativas de autenticação suspeitas.
- Bloquear ou atrasar temporariamente novas tentativas após falhas consecutivas.
- Desativar serviços que não são necessários.
- Manter sistemas e aplicações atualizados.

## Conclusão

O estudo permitiu conhecer diferentes técnicas de ataques relacionados a senhas e entender como ferramentas como Medusa, Nmap e Smbclient são utilizadas em atividades de segurança.

Também foi possível compreender a importância de proteger os serviços de autenticação, utilizar senhas seguras e monitorar tentativas de acesso suspeitas.

## Referências

- DIO: https://www.dio.me/
- Kali Linux: https://www.kali.org/
- DVWA: http://www.dvwa.co.uk/
- Medusa: http://www.foofus.net/jmk/medusa/medusa.html
- Nmap: https://nmap.org/book/
- GitHub: https://github.com/
