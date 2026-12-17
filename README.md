# Desafio-DVWA-Dio-Cibersegurança - Maikovs
Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Este repositório documenta as minhas atividades práticas realizadas durante o curso Simulando Ataques de Brute Force com Medusa, da DIO (Digital Innovation One).
O objetivo é compreender o funcionamento de ataques de força bruta em ambientes controlados, utilizando ferramentas de segurança para estudar mecanismos de autenticação e identificar possíveis vulnerabilidades.

## Ferramentas utilizadas:

Para a realização deste laboratório, utilizei algumas ferramentas que foram essenciais para alcançar os resultados propostos:

- Kali Linux: sistema operacional utilizado para executar as ferramentas de segurança e realizar os testes.

- Metasploitable 2: máquina virtual vulnerável utilizada como ambiente de laboratório.

- Medusa: ferramenta utilizada para realizar testes de autenticação e simulações de ataques de força bruta.

- Enum4linux: ferramenta utilizada para enumeração de informações de serviços SMB.

- SMBClient: ferramenta utilizada para listar e acessar compartilhamentos SMB.

- DVWA (Damn Vulnerable Web Application): aplicação web intencionalmente vulnerável, utilizada para praticar testes de segurança.

- Wordlists personalizadas: listas de usuários e senhas criadas manualmente para utilização durante os testes.

## Primeiros passos:

Comecei instalando e configurando a máquina virtual Metasploitable 2, que foi utilizada como ambiente de testes durante o laboratório.

Após concluir a configuração, executei o comando ifconfig para visualizar as interfaces de rede da máquina e identificar seu endereço IP.

Com isso, consegui identificar o IP do alvo, que seria utilizado posteriormente para realizar os testes de segurança com as ferramentas do Kali Linux.
<br>
<br>
**Comando utilizado: ifconfig**

  <img width="721" height="400" alt="image" src="https://github.com/user-attachments/assets/deb22cfc-8120-4c01-a0d7-eb5108de0253" /> 

## Verificação do host com Nmap

Após identificar o endereço IP do alvo, utilizei a ferramenta Nmap para realizar uma varredura inicial, com o objetivo de verificar se o host estava ativo e acessível na rede.

Essa etapa foi importante para confirmar a comunicação entre minha máquina Kali Linux e a máquina Metasploitable 2 antes de iniciar os testes de segurança.
<br>
<br>
**Comando utilizado: sudo nmap -sn 10.0.2.3**

<img width="570" height="158" alt="image" src="https://github.com/user-attachments/assets/a861f473-4067-499a-914f-ea79a4345450" />

## Varredura e enumeração de portas com Nmap

Após confirmar que o host estava ativo na rede, dei continuidade ao processo de reconhecimento, utilizando o Nmap para realizar uma varredura e identificar as portas abertas no endereço IP do alvo.

Essa etapa permitiu identificar quais serviços estavam disponíveis na máquina Metasploitable 2, fornecendo informações importantes para orientar as próximas etapas dos testes de segurança.
<br>
<br>
**Comando utilizado: sudo nmap -sS -sV -F --reason -oN scan.txt**

<img width="818" height="503" alt="image" src="https://github.com/user-attachments/assets/2292276a-b3be-423d-bfdd-4f6045765f9a" />

## Escolha do serviço FTP - Porta 21

Após identificar as portas abertas e as versões dos serviços em execução na máquina alvo, decidi iniciar os testes pelo serviço **FTP (File Transfer Protocol)**, que utiliza, por padrão, a porta **21**.

A escolha foi baseada nas informações obtidas durante a varredura com o Nmap, que permitiram identificar o serviço disponível e direcionar os próximos testes de autenticação.

Comecei utilizando o comando **"ftp 10.0.2.3"** para realmente identificar se o serviço FTP estava disponível naquele IP.  
<br>
<img width="215" height="100" alt="image" src="https://github.com/user-attachments/assets/b711343f-1dd5-481d-be26-4ed91841cb65" />
<br>
<br>
Após isso decidi criar minha própria Wordlist, baseada nas informações e características do ambiente de laboratório.

Para isso, utilizei o comando echo no Kali Linux para criar arquivos contendo possíveis nomes de usuários e senhas.

Essa abordagem permitiu trabalhar com listas personalizadas, que posteriormente foram utilizadas pela ferramenta Medusa durante as simulações de tentativas de autenticação no serviço FTP.
<br>
<br>
**Comando utilizado: echo -e "user\nmsfadmin\nadmin\nroot\nservice" > usuarios.txt** 

**Comando utilizado: echo -e "user\nmsfadmin\nadmin\nroot\nservice\npasswd\npassword" > senhas.txt**
<br>
<br>
<img width="711" height="103" alt="image" src="https://github.com/user-attachments/assets/48bcb84a-d028-4395-87bf-5663688f05f4" />

## Realização dos testes com o Medusa

Após criar as wordlists personalizadas, comecei a realizar os testes de autenticação utilizando a ferramenta Medusa.

Nessa etapa, configurei a ferramenta para utilizar o endereço IP da máquina alvo, o módulo correspondente ao serviço FTP e as listas de usuários e senhas criadas anteriormente.

O objetivo foi simular tentativas de autenticação por força bruta e observar como o serviço FTP se comportava diante dessas tentativas.

**Comando utilizado: sudo medusa -h 10.0.2.3 -U usuarios.txt -P senhas.txt -M ftp -t 6**

<img width="872" height="457" alt="image" src="https://github.com/user-attachments/assets/97a76e47-b8c2-409b-ac11-1856066269f7" />

## Resultado final e sucesso de Força Bruta

Após obter um resultado positivo com a ferramenta **Medusa**, realizei um novo teste de autenticação diretamente pelo cliente FTP no terminal do Kali Linux.

O objetivo foi verificar se as credenciais identificadas durante a simulação eram realmente válidas.

<img width="550" height="280" alt="image" src="https://github.com/user-attachments/assets/56522b8e-7203-481a-82a6-702e0c9c0b88" />
<br>
<br>
Feito isso, consegui efetuar Login utilizando as informações coletadas pelo Medusa!


