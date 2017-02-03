A conexão será recuperada pela aplicação via JNDI a partir da configuração feita no Wildfly, deixando desta forma, o container responsável pela criação das conexões e controle das transações por meio de JTA.

Neste exemplo foi utilizado o MySQL, no entanto, para efetuar a configuração para outros Bancos de Dados diferentes deve-se seguir o mesmo procedimento atentando-se às informações exclusivas do fornecedor da ferramenta. 

A configuração será realizada em 3 etapas:

1. Adicionar o driver de conexão e sua respectiva conexão aos módulos do Wildfly;
2. Referenciar o driver no arquivo de configuração do Wildfly;
3. Definir os dados de conexão no arquivo de configuração do Wildfly.

##1. Adicionar o driver de conexão e sua respectiva conexão aos módulos do Wildfly;

1.1. Primeiramente faça o download do driver de conexão do Banco de Dados a ser utilizado. Neste exemplo foi utilizado o mysql-connector-java-5.1.40-bin.jar;

1.2. Em seguida, pelo explorer ou console, acesse para o diretório onde o Wildfly foi instalado em sua máquina e, a partir daí, acesse o caminho **_modules_** > **_system_** > **_layers_** > **_base_** e, caso ainda não exista, crie o diretório **com** e navegue para dentro dele;

1.3. Dentro do diretório **com** crie o diretório **mysql** e navegue para dentro dele;

1.4. Cole o arquivo .jar referente ao driver de conexão neste diretório;

1.5. Neste mesmo diretório crie um arquivo chamado **module.xml**;

1.6. Insira o código a seguir no corpo do arquivo **module.xml**:

```
<?xml version="1.0" encoding="UTF-8"?>
<module xmlns="urn:jboss:module:1.3" name="com.mysql">
    <resources>
        <resource-root path="mysql-connector-java-5.1.40-bin.jar"/>
    </resources>
    <dependencies>
        <module name="javax.api"/>
    </dependencies>
</module>
```

**Obs.**: É importante reforçar que, caso o Banco de Dados não seja MySQL deve-se atentar para o caminho de diretórios a ser criado nesta configuração. Cada driver deve ser configurado com o caminho correspondente ao seu fornecedor.

##2. Referenciar o driver no arquivo de configuração do Wildfly;

Localize as tags **drivers** e insira o código a seguir entre elas:

```
<driver name="mysql" module="com.mysql">
    <xa-datasource-class>com.mysql.jdbc.Driver</xa-datasource-class>
</driver>
```

##3. Definir os dados de conexão no arquivo de configuração do Wildfly.

Neste caso foi utilizado o arquivo **standalone-full.xml** pois precisaremos de recursos que, na versão padrão(standalone.xml), não estão disponíveis - perceba que neste caso o arquivo standalone-full.xml deverá ser o arquivo referenciado na IDE de desenvolvimento ao adicionar este servidor na aba **Servers**. 

O código a seguir deverá ser inserido entre as tags **datasources**:
```
<datasource jndi-name="java:jboss/datasources/ionaDS" pool-name="ionaDS">
    <connection-url>jdbc:mysql://localhost:3306/iona</connection-url>
    <driver>mysql</driver>
    <pool>
        <min-pool-size>10</min-pool-size>
        <max-pool-size>20</max-pool-size>
    </pool>
    <security>
        <user-name>user</user-name>
        <password>password</password>
    </security>
</datasource>
```