LiterAlura

Catálogo de livros e autores com API "Gutendex"
Este projeto tem como objetivo construir um catálogo de livros e autores utilizando a API gratuita "Gutendex", que oferece acesso a mais de 70.000 livros da biblioteca on-line gratuita conhecida como Projeto Gutenberg. A API fornece informações relevantes como o título, os autores, os idiomas, o formato do texto e a quantidade de descargas dos livros.

Nesta etapa do desafio, implementaremos um aplicativo que interaja com o usuário, permitindo realizar consultas de livros, listar livros por idioma, obter informações sobre os autores e consultar autores vivos em um determinado ano. Além disso, usaremos uma base de dados PostgreSQL para armazenar livros e autores e realizaremos consultas estatísticas sobre eles.

Funcionalidades

1. Pesquisa de livro por título
O usuário poderá procurar um livro inserindo seu título. A aplicação terá uma consulta à API "Gutendex" e mostrará os seguintes dados do primeiro resultado:
Título
Autor
Idioma
Número de downloads

2. Lista de todos os livros
Todos os livros que o usuário procurou serão armazenados em uma lista para que o usuário possa lê-los em qualquer momento.

3. Lista de autores
Os autores dos livros pesquisados também serão salvos e o usuário poderá ver uma lista com todos os autores.

4. Listar autores vivos em um determinado ano
O usuário poderá consultar quais autores estão vivos em um ano específico, utilizando a data de nascimento e falecimento dos autores.

5. Exibir quantidade de livros em um idioma específico
O aplicativo permitirá consultar a quantidade de livros de um idioma específico armazenados na base de dados.

6. Base de dados PostgreSQL
Os dados de livros e autores serão salvos em uma base de dados PostgreSQL usando Spring Data JPA.
Será estabelecida uma relação entre os livros e seus autores, de forma que cada livro tenha associado um autor.

Estrutura do Projeto


Consultas derivadas:
Consulte para obter o número de livros por idioma.
Consulte para listar autores vivos em um ano específico.
Instalação e Uso 🚀
Pré-requisitos 📋
Conexão à internet
Navegador compatível com a web (Chrome, Firefox, etc.)
Editor de código como INTELLIJIDEA, VSCode ou qualquer outro editor compatível com Java.
JDK 17 ou superior.
PostgreSQL instalado e em funcionamento.
Instalação 🔧

Configure a base de dados PostgreSQL :

Crie uma base de dados chamada catalogo_librosem PostgreSQL.
Atualiza o arquivo application.propertiescom as credenciais de sua base de dados.
Compila e executa o aplicativo :

Abra o projeto em seu editor de código.
Execute o projeto Spring Bootpara iniciar o aplicativo.
Interação com o usuário :

O aplicativo é executado no console, onde o usuário poderá escolher entre as seguintes opções:
Buscar um livro por título.
Veja a lista de livros pesquisados.
Veja a lista de autores.
Consulte autores vivos em um ano específico.
Consulte a quantidade de livros em um idioma específico.
Exemplo de uso
Buscar um livro :
O usuário insere o título de um livro e o aplicativo mostra os dados correspondentes (título, autor, idioma e número de downloads).

Ver lista de livros :
O usuário pode ver uma lista de livros que você pesquisou anteriormente.

Listar autores :
O usuário pode ver uma lista dos autores dos livros que foram pesquisados.

Consultar autores vivos :
O usuário ingressa um ano e o aplicativo mostra os autores vivos nesse ano, dependendo dos dados de nascimento e falecimento.

Estatísticas por idioma :
O usuário pode consultar quantos livros existem em um idioma específico na base de dados.

Desenvolvimento e Considerações
Entidades e Relações
Relação entre livro e autor : Cada livro está relacionado a um único autor, e cada autor pode ter vários livros.
Base de dados : Usamos PostgreSQL para armazenar informações de livros e autores. Para cada livro, armazene seu título, idioma, número de descargas e seu autor associado.
Consultas Derivadas
Número de livros por idioma : Utilizamos as consultas derivadas do Spring Data JPA para contar quantos livros estão escritos em um idioma específico.
Autores vivos : Criamos uma consulta para obter os autores que estabeleceram vivos em um ano específico.
Testes
Faça testes exaustivos para garantir que todos os recursos do aplicativo funcionem corretamente. Alguns testes incluem:

Experimente a busca de livros com diferentes títulos.
Verifique se os autores estão exibidos corretamente.
Comprove a funcionalidade das consultas por idioma e por autores vivos.