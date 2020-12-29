Welcome to the SquareEmotions wiki!

Para importar para o IDE Eclipse, o código fonte deste projecto deverá efectuar o unzip do projecto SquareEmotions.zip para uma pasta especifica e em seguida seguir as instruções que se apresentam :

Nota: Deverá primeiro proceder à desencriptação do package acima (e antes de unzip), através do comando openssl, usando as instruções descritas em 2. nesta página.

Emoções2 Portal App was written in pure Java Web Applications, and it can easily be opened in Eclipse.

To open it in Eclipse:

 Start Eclipse.

File->New->Java Project
Project Name:  EmocoesQuadrado
Contents: Create Project from Existing Source. On Eclipse 3.4 and higher, uncheck the box labelled " Use default location"
Browse to My Documents/your unzip folder/EmocoesQuadrado
Click Finish
NOTE:  In Step #9, the Eclipse project name MUST be the same as the unziped project name.

 

NOTE:  Be sure that the Project Properties in Eclipse have your JDK set to 5!  You will get an error to the effect of
java.lang.UnsupportedClassVersionError: Bad version number in .class file

If the Eclipse JDK is different from WaveMaker's (which is 5).


Francisco Gonçalves (c) f.goncalves@gmail.com in 28-12-2020

**Instalação Inicial da Aplicação Portal Emoções2**

Notas para uma instalação nova (fresh install) 

1. Requisitos Hw e  Sistemas

  a) hardware - Cpu Dual Core min 1.5 Ghz e min 2 Gb memória, Disk space min 50 Gb

  b) Sistema operativo Linux (recomenda-se base Ubuntu ou Debian), NodeJs,  php5,  phmyadmin, mysql 5.5 (ou em alternativa MariaDb ) e tomcat7

  c) o default port para Mysql é o 3306 e a base de dados por default deverá residir no 'localhost'

     Para alterar estes defaults e após instalação descrita em 2. editar (com cuidado!) o file na linha que a seguir se apresenta, substituindo     eventualmente o hostname / Ipname, o MySql port e/ou o nome Base dados (por default SquareEmotions): 

       # vi /var/lib/tomcat7/webapps/EmocoesQuadrado/WEB-INF/classes/SquareEmotionsDB.properties 

          SquareEmotionsDB.connectionUrl=jdbc\:mysql\://localhost\:3306/SquareEmotions?useUnicode\=yes&characterEncoding\=UTF-8&zeroDateTimeBehavior\=convertToNull

   Se necessário proceder à alteração do ip do host, port mysql e/ou nome Base Dados (por omissão são usados os valores de default especificados na     instalação.

 2. Através do admin do Tomcat7 instalar o binário da aplicação web EmocoesQuadrado.war

    Nota : Deverá em primeiro lugar proceder à desencriptação deste ficheiro através do comando openssl, seguindo as instruções descrita em 2. nesta página.

 3. Criar base dados mysql

     mysql > create database SquareEmotions;

4. Importar base de dados fresh install :

    # myql -uroot -ppass SquareEmotions < SquareEmotions.sql.empty

  Nota: Deverá primeiro proceder à desencriptação deste ficheiro através do comando openssl, seguindo as instruções descrita em 2.  nesta página

   e em seguida dar permissões ao utilizador da app para aceder à base dados

    MYSQL > GRANT ALL PRIVILEGES ON *.* TO 'emocoes2'@'localhost' IDENTIFIED BY 'password' WITH GRANT OPTION;

   onde password do user emocoes2 pode ser encontrada nesta página, desincripando o documento mencionado em 2. nesta página.

5. Dar permissões de execução a varios scripts invocados pelo elabsJavaServices

    # chmod 777 /var/lib/tomcat7/webapps/EmocoesQuadrado/*.sh

6. Para invocar a aplicação web no seu Browser Firefox, Chrome ou outro da sua preferência, aponte para o endereço seguinte :

   http://localhost:port-number-tomcat/EmocoesQuadrado

   O utilizador para acesso inicial é : admin e a password emocoes2

Documento elaborado em 15 Dec 2014

Mais informações por favor contactar info@softelabs.pt
