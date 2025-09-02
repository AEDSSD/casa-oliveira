# Estudo de caso: Casa Oliveira


### Itens levantados
 * Estoque
 * Funcionário
 * Venda
 * Itens Vendidos
 * Pagamento
 * Cliente
 * Produto

## Modelo Conceitual

<img src="modeloconceitual.png">

## Normalizações do banco de dados Casa Oliveira

### Primeira Normalização
<img src="primeira-normalizacao.png">

### Segunda Normalização
<img src="segunda-normalizacao.png">

### Quarta Normalização
<img src="quarta-normalizacao.png">

## Modelo Lógico
<img src="modelo-logico-casaoliveira.png">

## Modelo Lógico
### Modelo de Entidade Relacional (MER)
<img src="modelo-logico-mer.png">

## Modelo Físico de banco de dados
### Scrips que gera o banco de dados
#### Formato SQL - Structure Query Language



### Criação e seleção do banco de dados
    ```sql
    -- Comando para criar banco de dados. Utilizaremos  o comando CREATE DATABASE
    CREATE DATABASE casaoliveira;
    -- o comando USE, seleciona o banco de dados que deseja trabalhar
    USE casaoliveira;
    ```

#### Criação das tabelas do banco de dados
    ```sql
        -- Criação da table Clientes
    CREATE TABLE Clientes(
    id_clientes int auto_increment primary key not null,
    nome_completo varchar(100) not null,
    cpf int unique not null,
    endereco varchar(200) not null,
    data_nascimento date  not null,
    telefone char(20),
    email varchar(100)
    );
    
    CREATE TABLE Funcionarios(
    id_funcionarios int auto_increment primary key not null,
    nome_completo varchar(100) not null,
    cpf int unique not null,
    endereco varchar(200) not null,
    telefone char(30) not null,
    estado_civil enum('Casado(a)','Solteiro(a)','Viúvo(a)','União Estável','Outros'),
    dependetes int not null,
    data_nascimento date not null,
    cargo varchar(30) not null,
    turno int not null,
    salario decimal(7,2) not null,
    email varchar(100) not null
    );


    CREATE TABLE produtos(
    id_produtos int auto_increment primary key not null,
    nome_produtos varchar(50) not null,
    preco_custos decimal(8,2) not null,
    tipo_produtos varchar(40) not null,
    marca varchar(50) not null,
    fornecedor varchar(255) not null,
    preco_venda decimal(6,2) not null
    );

    CREATE TABLE  estoques(
    id_estoques int auto_increment primary key not null,
    lotes int not null,
    data_entrada date default current_timestamp,
    quantidade int not null,
    setor varchar(40) not null
    );

    CREATE TABLE vendas(
    id_vendas int auto_increment primary key not null,
    data date default current_timestamp,
    hora time default current_timestamp,
    clientes int not null,
    funcionarios int not null,
    total decimal(8,2) not null
    );

    CREATE TABLE Itens_Vendidos(
    id_itens_vendidos int auto_increment primary key not null,
    quantidade int default 1 not null,
    vendas int not null,
    codigo_produtos int not null,
    desconto decimal(5,2),
    subtotal decimal(6,2) not null
    );

    CREATE TABLE pagamentos(
    id_pagamentos int auto_increment primary key not null,
    valor_pago decimal(8,2) not null,
    bandeiras varchar(20),
    forma_pagamento enum('Pix','Dinheiro','Credito','Débito','Alimentação','Refeição'),
    data_hora datetime default current_timestamp,
    troco decimal(5,2),
    vendas int not null
    );

    CREATE TABLE lotes(
    id_lotes int auto_increment primary key not null,
    produtos int not null,
    data_fabricacao date not null,
    data_validade date not null
    );


    ```
#### Aliteração das tabelas; Criação dos relacionamentos
    ```sql
    /*
    Vamos criar os relacionamentos entre as tabelas.
    Começamos com a tabela estoque, que faz relação com
    a tabela de lotes. Os dados são trocados entre os
    campos lotes(tabela estoque) e id_lotes(tabela lotes).

    Alteramos a estrutura da tabela estoque para adicionar
    uma chave estrangeira e, tembém uma restrição com um
    nome para identificador o relacionamento.
    o comando add contraint indica a adição da restrição
    do relaciomento seguido pelo nome da restriçã.
    Veja que foi adotado o padrão fk-> para indicar
    chave estrangeira e pk-> para indicar chave primária
    o comando Foreign Key diz qual o campo é chave estrangeira
    e o comando references indica qual é tabela e o compo
    que são chave primária 
    */
    ALTER TABLE estoques
    ADD CONSTRAINT `fk_estoques_pk_lotes` 
    FOREIGN KEY estoques (`lotes`)
    REFERENCES lotes(`id_lotes`);

    /*
    ALTER TABLE vendas → modifica a tabela chamada vendas.

    ADD CONSTRAINT fk_vendas_pk_clientes → cria uma restrição (constraint) com esse nome.

    FOREIGN KEY (clientes) → define que a coluna clientes da tabela vendas será a chave estrangeira.

    REFERENCES clientes(id_clientes) → indica que essa chave estrangeira faz referência à coluna id_clientes da tabela clientes.
    */
    ALTER TABLE vendas
    ADD CONSTRAINT `fk_vendas_pk_clientes`
    FOREIGN KEY vendas (`clientes`)
    REFERENCES clientes(`id_clientes`);

    ALTER TABLE vendas
    ADD CONSTRAINT `fk_vendas_pk_funcionarios`
    FOREIGN KEY vendas (`funcionarios`)
    REFERENCES funcionarios(`id_funcionarios`);
    
    ALTER TABLE itens_vendidos
    ADD CONSTRAINT `fk_itens_vendidos_pk_produtos`
    FOREIGN KEY itens_vendidos (`codigo_produtos`)
    REFERENCES produtos(`id_produtos`);
    
    ALTER TABLE itens_vendidos
    ADD CONSTRAINT `fk_itens_vedidos_pk_vendas`
    FOREIGN KEY itens_vendidos(`vendas`)
    REFERENCES vendas(`id_vendas`);

    ALTER TABLE pagamentos
    ADD CONSTRAINT `fk_pagamentos_pk_vendas`
    FOREIGN KEY pagamentos (`vendas`)
    REFERENCES vendas (`id_vendas`);
    
    ALTER TABLE lotes
    ADD CONSTRAINT `fk_lotes_pk_produtos`
    FOREIGN KEY lotes (`produtos`)
    REFERENCES produtos(`id_produtos`);
    ```