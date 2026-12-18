## Desafio Brute Force de Senhas com Medusa e Kali Linux Curso Santander - Cibersegurança do Zero a prática - Maikovs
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
Comando utilizado: **ifconfig**
<br>
<br>
  <img width="721" height="400" alt="image" src="https://github.com/user-attachments/assets/deb22cfc-8120-4c01-a0d7-eb5108de0253" /> 

## Verificação do host com Nmap

Após identificar o endereço IP do alvo, utilizei a ferramenta Nmap para realizar uma varredura inicial, com o objetivo de verificar se o host estava ativo e acessível na rede.

Essa etapa foi importante para confirmar a comunicação entre minha máquina Kali Linux e a máquina Metasploitable 2 antes de iniciar os testes de segurança.
<br>
<br>
Comando utilizado: **sudo nmap -sn 10.0.2.3**
<br>
<br>
<img width="570" height="158" alt="image" src="https://github.com/user-attachments/assets/a861f473-4067-499a-914f-ea79a4345450" />
<br>
<br>
## Varredura e enumeração de portas com Nmap

Após confirmar que o host estava ativo na rede, dei continuidade ao processo de reconhecimento, utilizando o Nmap para realizar uma varredura e identificar as portas abertas no endereço IP do alvo.

Essa etapa permitiu identificar quais serviços estavam disponíveis na máquina Metasploitable 2, fornecendo informações importantes para orientar as próximas etapas dos testes de segurança.
<br>
<br>
Comando utilizado: **sudo nmap -sS -sV -F --reason -oN scan.txt**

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
Comando utilizado: **echo -e "user\nmsfadmin\nadmin\nroot\nservice" > usuarios.txt** 

Comando utilizado: **echo -e "user\nmsfadmin\nadmin\nroot\nservice\npasswd\npassword" > senhas.txt**
<br>
<br>
<img width="711" height="103" alt="image" src="https://github.com/user-attachments/assets/48bcb84a-d028-4395-87bf-5663688f05f4" />

## Realização dos testes com o Medusa

Após criar as wordlists personalizadas, comecei a realizar os testes de autenticação utilizando a ferramenta Medusa.

Nessa etapa, configurei a ferramenta para utilizar o endereço IP da máquina alvo, o módulo correspondente ao serviço FTP e as listas de usuários e senhas criadas anteriormente.

O objetivo foi simular tentativas de autenticação por força bruta e observar como o serviço FTP se comportava diante dessas tentativas.

Comando utilizado: **sudo medusa -h 10.0.2.3 -U usuarios.txt -P senhas.txt -M ftp -t 6**
<br>
<br>
<img width="872" height="457" alt="image" src="https://github.com/user-attachments/assets/97a76e47-b8c2-409b-ac11-1856066269f7" />

## Resultado final e sucesso de Força Bruta

Após obter um resultado positivo com a ferramenta **Medusa**, realizei um novo teste de autenticação diretamente pelo cliente FTP no terminal do Kali Linux.

O objetivo foi verificar se as credenciais identificadas durante a simulação eram realmente válidas.
<br>
<br>
<img width="550" height="280" alt="image" src="https://github.com/user-attachments/assets/56522b8e-7203-481a-82a6-702e0c9c0b88" />
<br>
<br>
Feito isso, consegui efetuar Login utilizando as informações coletadas pelo Medusa!

## Automação de tentativas em formulário Web (DVWA)

Nesta etapa, o laboratório foi expandido para uma aplicação Web vulnerável, utilizando o **DVWA (Damn Vulnerable Web Application)**.

O objetivo foi estudar e simular tentativas automatizadas de autenticação em formulários Web, compreendendo como ataques de força bruta podem explorar mecanismos de autenticação.

Utilizei o **Burp Suite**, através do módulo Proxy, para interceptar e analisar as requisições HTTP realizadas durante a interação com o formulário Web do DVWA.

O objetivo foi compreender como os dados enviados pelo navegador são transmitidos ao servidor e identificar os parâmetros envolvidos no processo de autenticação.
<br>
<br>
<img width="1919" height="873" alt="image" src="https://github.com/user-attachments/assets/252095db-27f8-4835-9899-93797eea707e" />
<br>
<br>
Após configurar a interceptação com o Burp Suite, realizei uma tentativa de login com credenciais inválidas no formulário Brute Force do DVWA.

O objetivo foi obter uma requisição correspondente a uma tentativa de autenticação malsucedida (**FAIL**), permitindo analisar o comportamento da aplicação diante de credenciais incorretas.

Após coletar as informações necessárias sobre o formulário de autenticação e analisar as requisições HTTP através do Burp Suite, utilizei a ferramenta **Medusa** em conjunto com as Wordlists personalizadas para realizar a simulação de ataque de força bruta contra o ambiente DVWA.

O objetivo foi automatizar as tentativas de autenticação, utilizando combinações de usuários e senhas previamente definidas nas listas criadas durante o laboratório.

Comando utilizado: **medusa -h 10.0.2.3 -U users.txt -P pass.txt -M http \
         -m PAGE:'/dvwa/login.php' \
         -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
         -m 'FAIL=Login failed' -t 6**
<br>
<br>
<img width="978" height="783" alt="image" src="https://github.com/user-attachments/assets/c3ff8480-3a68-427b-bd5b-118b10d1980b" />
<br>
<br>
Após a execução dos testes automatizados com o Medusa e as Wordlists personalizadas, a ferramenta identificou com sucesso um conjunto de credenciais válidas no formulário de autenticação Web do DVWA.
<br>
<br>
<img width="1913" height="924" alt="image" src="https://github.com/user-attachments/assets/68c2f9ed-5a38-48a1-b219-af59bfd8db76" />
<br>
<br>
A autenticação foi realizada com sucesso, confirmando que as credenciais identificadas pelo Medusa eram válidas.

Após o login, obtive acesso autenticado à aplicação DVWA, podendo navegar pelas funcionalidades disponibilizadas ao usuário administrador no ambiente de laboratório.

## Enumeração e ataque em protocolo SMBClient

Nesta etapa, foi realizado um processo de enumeração do protocolo SMB (Server Message Block), com o objetivo de identificar e analisar as informações disponibilizadas por um serviço SMB em um ambiente de laboratório autorizado.

A atividade permitiu compreender como funciona a exposição de informações por meio desse protocolo e sua importância durante a fase de reconhecimento em testes de segurança cibernética.

Utilizei a ferramenta **Enum4linux**, para realizar a enumeração de informações relacionadas ao serviço SMB, em busca de:

- Informações do servidor SMB;

- Usuários identificados no ambiente;

- Grupos e informações de domínio.

Comando usado: **sudo enum4linux -a 10.0.2.3 | tee enum.txt**
<br>
<br>
<img width="871" height="623" alt="image" src="https://github.com/user-attachments/assets/264fb7e5-46eb-4845-affd-3ac9f31e3106" />
<br>
<br>
Após rodar o comando, a ferramenta Enum4linux iniciou o processo de enumeração do serviço SMB no endereço IP 10.0.2.3.

Durante a execução, a ferramenta começou a realizar consultas para coletar informações disponibilizadas pelo serviço, direcionando a saída do processo para o arquivo enum.txt.

Esse procedimento permitiu armazenar os dados coletados para análise posterior.
<br>
<br>
<img width="862" height="580" alt="image" src="https://github.com/user-attachments/assets/1b889c26-c62c-4e60-a4d1-460ac8007edb" />
<br>
<br>
Durante o processo de enumeração, a ferramenta Enum4linux identificou nomes de contas existentes no sistema, associados aos seus respectivos RIDs, e os dados coletados serviram como base para a etapa de análise de ataques de força bruta contra mecanismos de autenticação.

Iniciei a preparação das wordlists de usuários e senhas que seriam utilizadas na próxima etapa do laboratório. O objetivo dessa preparação foi estudar a técnica de Password Spraying, utilizada em avaliações de segurança para verificar a resistência dos mecanismos de autenticação contra tentativas de acesso com senhas comuns.
<br>
<br>
<img width="613" height="76" alt="image" src="https://github.com/user-attachments/assets/3efef050-f4b7-4cec-8c16-083f1945272e" />
<br>
<br>
Após preparar as wordlists de usuários e senhas, foi utilizada a ferramenta Medusa para realizar testes de autenticação no serviço SMB do ambiente de laboratório autorizado.

Comando utilizado: **medusa -h 10.0.2.3 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50**
<br>
<br>
<img width="888" height="447" alt="image" src="https://github.com/user-attachments/assets/97022fec-5ca8-4119-94e1-772ed64af6f0" />
<br>
<br>
A ferramenta identificou uma combinação de credenciais válida, possibilitando o acesso ao serviço analisado.

Agora podemos testar e realizar a autentição, utilizando o SMBClient, uma ferramenta de linha de comando que permite interagir com servidores SMB.
<br>
<br>
<img width="759" height="325" alt="image" src="https://github.com/user-attachments/assets/e6eb922d-5c7c-4b5d-be57-b1b73f3fa287" />
<br>
<br>
Após executar o SMBClient e informar a senha correspondente à conta identificada anteriormente, foi possível estabelecer uma conexão autenticada com o serviço SMB.

Com o acesso concedido, foi possível visualizar os arquivos e diretórios disponibilizados nos compartilhamentos do servidor.

Assim finalizando o meu estudo nesta parte!

O laboratório reforçou a importância de compreender as técnicas utilizadas em avaliações de segurança para identificar possíveis vulnerabilidades antes que sejam exploradas por agentes mal-intencionados.

Também permitiu eu perceber como uma combinação de credenciais comprometidas e permissões inadequadas pode resultar na exposição de arquivos e informações importantes.

## Considerações Finais

A realização deste laboratório prático, me proporcionou uma experiência importante para compreender como ataques de força bruta podem comprometer mecanismos de autenticação em serviços de rede.

## Principais conhecimentos adquiridos

- Compreensão do funcionamento do protocolo SMB;

- Identificação de usuários e informações por meio da enumeração;

- Criação e organização de wordlists no Linux;

- Conhecimento prático das ferramentas Enum4linux, Medusa e SMBClient, Nmap e DVWA;

- Compreensão das diferenças entre força bruta e Password Spraying;

- Análise dos riscos relacionados à exposição de credenciais;

- Entendimento da importância das permissões de acesso aos compartilhamentos.








