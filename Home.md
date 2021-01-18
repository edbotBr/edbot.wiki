# Introdução.
Seja bem-vindo a documentação do edBot. Um sistema voltado a replicação de apostas bet365.
Com edbot, é possível replicar suas apostas para uma lista de clientes e manter o controle sobre os mesmos, garantindo assim, mais segurança e rapidez nas tips enviadas por você.

## Entendendo o sistema

O Edbot é um sistema desenvolvido em javascript responsável por replicar apostas para uma lista de clientes previamente definida. O sistema consiste em uma comunicação triangular entre bet365, edbot.com.br e o cliente (tipster). O sistema é dividido em **edbot-copy** e **edbot-extension** onde a segunda é responsável por copiar as tips e o primeiro por mandar para os clientes registrados na plataforma. Cada Tipster tem uma área administrativa onde pode gerenciar seus clientes, uma dashboard simples onde ele pode encontrar:

* lista de clientes
* lista de apostas
* profile
* configurações

você pode cadastrar seus clientes diretamente em https://edbot.com.br/admin/clients e clicando no ícone de cadastro.
![icon](https://github.com/edbotBr/edbot/blob/main/assets/ed01.png?raw=true) 

Caso prefira, você também pode mandar seu "link de referido" direto para seu cliente se registrar, assim, o cliente já terá todo acesso necessário para acompanhar as entradas feitas pelo bot. Você pode achar o link de referido em seu perfil. https://edbot.com.br/admin/profile

![ed](https://github.com/edbotBr/edbot/blob/main/assets/ed02.png?raw=true) 
![ed2](https://github.com/edbotBr/edbot/blob/main/assets/ed03.png?raw=true)

## Cadastro

Para ter acesso ao sistema, inicialmente é necessário fazer um [cadastro](https://edbot.com.br/register) (entre em contato com um dos administradores através do e-mail edbot@edbot.com.br). Após liberado o seu acesso Tipster (administrativo) você pode acessar sua dashboard e iniciar o registro de seus clientes. (para consultar valores, entre em contato com um dos administradores atras do Telegram ou WhatsApp  +55 31 99499 8070)

## Baixando edbot

Para fazer o download, acesse a pagina de [releases](https://github.com/edbotBr/edbot/releases) onde estão hospedadas as ultimas versões (opte por baixar as versões last). Junto do bot vc tambem encontra a extensão usada no chrome para copiar as entradas feitas pelo tipster.

![ed4](https://github.com/edbotBr/edbot/blob/main/assets/ed04.png?raw=true)

Após feito os downloads, descompacte os arquivos com um extrator [winrar](https://www.win-rar.com/) ou [winzip](https://www.7-zip.org/download.html) ou outro de sua escolha. 

## instalando extensão

Para fazer a instalação da extensão do chrome, siga os passos citados abaixo.

1. Abra o gerenciador de extensões do seu Google Chrome clicando configurações e depois em abrir extensões.

![ed](https://github.com/edbotBr/edbot/blob/main/assets/ed05.png?raw=true)

2. Click em "modo desenvolvedor" no canto superior direito (Aparecerá uma barra de opções)

![ed2](https://github.com/edbotBr/edbot/blob/main/assets/ed06.png?raw=true)

3. Click em "Carregar sem compactação", feito isso, aparecerá a janela de navegação, vá até a pasta onde vc descompactou a extensão do Edbot.

![ed3](https://github.com/edbotBr/edbot/blob/main/assets/ed07.png?raw=true)

4. Feito isso, você verá a extensão carregada no seu navegador.

>- Obs: Verifique se não aparece nem uma mensagem de erro: ``Session_undefined``, caso apareça, feche o navegador e abra-o novamente executando todos os passos acima.

## cadastrando Cliente

Para efetuar o cadastro de seus clientes no sistema (caso você ja tenha uma lista de clientes pré-definida), primeiro deve se logar na plataforma do https://edbot.com.br/login, em seguida, abra a aba "Clientes", feito isso, clique no icone ![register](https://github.com/edbotBr/edbot/blob/main/assets/ed09.jpg?raw=true) Para abrir a janela de registro de clientes. 
Feito isso, insira os campos necessarios para o registro de seu cliente:

* Nome do usuario (requerido)
* email (requerido)
* CPF (Opcional)
* senha (requerido)
* Telefone (opcional)
* Valor da banca (Opcional)¹
* Usuario Bet365 (opcional)²
* Senha bet365 (opcional)²

![ed10](https://github.com/edbotBr/edbot/blob/main/assets/ed10.jpg?raw=true)

>- Obs: ¹Caso o valor da banca seja nulo (vazio) o Bot determinara automaticamente o valor das apostas como sendo as mesmas que o tipster inserir. ²Caso o tipster não insira os dados de acesso da bet365, o cliente deve inserir os mesmos ou não será possível operar em sua conta.

## executando e testando

Para fazer a primeira execução de teste, verifique se a extensão está devidamente instalada e o bot baixado na versão mais atual. Feito isso, descompacte o arquivo do bot onde achar mais adequado. 
 Em seguida, entre no diretório do bot e execute o arquivo app.exe.

![ed11](https://github.com/edbotBr/edbot/blob/main/assets/ed11.jpg?raw=true)

Veja que a janela do sistema é carregada, de inicio, é solicitado um login (email e senha) que são os mesmos usados para se logar na plataforma https://edbot.com.br/login. Insira seus dados de acesso e espera a dashboard ser carregada. 

>- AVISO: caso apareça a mensagem do Windows Defender Firewall pedindo o acesso ao aplicativo em redes publicas ou privadas, é recomendado que marque todas as opções, permitindo q a extensão se comunique com o bot na porta 8001.

![ed12](https://github.com/edbotBr/edbot/blob/main/assets/ed12.jpg?raw=true)

Depois de carregada a dashboard, você verá 3 cards com informações sobre:

- Clientes
- Apostas enviadas
- Logs do sistema

Onde o card de logs do sistema apresenta todas as execuções internas, processos e erros que o bot apresenta em seu processo de envio de apostas.

![ed13](https://github.com/edbotBr/edbot/blob/main/assets/ed13.jpg?raw=true)

feito isso, entre no site da bet365&copy; e faça login, e depois, escolha entre os varios mercados e modalidades. Antes de enviar a aposta, execute a extensão pré-instalada anteriormente. (Verifique a conexão no ``log do sistema``). Em seguida, efetue a aposta em um valor entre 0.5 e 500 para ser processado pelo bot.  

>- Obs: Recomendamos que faça uma aposta simples de inicio, assim vc poderá ver o log carregar as execuções para cada um de seus clientes antes de gerar as mensagens de conexão, deixando o sistema mais legível para q seja possível entender o que cada processo significa.

![ed14](https://github.com/edbotBr/edbot/blob/main/assets/ed14.jpg?raw=true)

>- IMPORTANTE: para uma boa execução do sistema, abra inicialmente o app do edbot, e so depois de carregado, execute a extensão. (verifique se apos abrir a extensão, o console é recarregado)

## entendendo console

Para iniciar o **entendimento do console** é preciso ter em mente que o console executa uma hierarquia de mensagens dividas em:
- Alta
- Média
- Baixa

ALTA: Significa que são mensagens importantes que precisam de extrema atenção (reportar ao desenvolvedor)

MEDIA: Significa mensagens de Aviso moderadas que não influenciam nos processos críticos como envio e fechamento de apostas, mas podem acarretar em 
       problemas futuros

BAIXA: Mensagens relacionadas a interface e conexão com a API grafica entre edbot.com.br e app edbot (não possuem relevância procedural do bot)\

as mensagens mais comuns são:

- ``socketConnection``: Referente a conexão entre a edbot.com.br e o bot.
- ``systemConnection``: Conexão de dados mediante a autenticação do tipster com a edbot.com.br.
- ``getBetDB``: Obtendo informações do banco de dados local (apostas enviadas, dados do tipster, dados de sessão, funções e etc).
- ``listClients``: Obtendo lista de clientes do Tipster.
- ``tipsterProfile``: Obtendo dados do tipster. (saldo, email, foto de perfil, numero de clientes, tema de cores e etc).
- ``betConnection``: Conexão com a bet365&copy;
- ``edbotConnection``: Conexão com os servidores de dados da EdBot.
- ``sendBet``: Envio de aposta.
- ``cashoutConnection``: Conexão com a API bet365&copy; e executando comando de cashout. (close bet)
- ``listBets``: Atualizando lista de apostas.








