# Sistema de Biblioteca em C#

Aplicação de console em C# (.NET) para gerenciar livros, alunos e empréstimos de uma biblioteca. O projeto foi feito para praticar Programação Orientada a Objetos e a separação de responsabilidades no padrão MVC (Model, View, Controller).

## Funcionalidades

- Livros: cadastrar, consultar, alterar e excluir (ISBN, título, autor, gênero e páginas).
- Alunos: cadastrar, consultar, alterar e excluir (matrícula, nome, e-mail e telefone).
- Empréstimos: registrar um novo empréstimo, consultar e registrar a devolução.
- Relatórios: livros, alunos, empréstimos ativos e empréstimos atrasados.

O sistema inicia com dados de exemplo (livros, alunos e três empréstimos: um ativo, um encerrado e um atrasado), o que permite testar as consultas e os relatórios logo na primeira execução.

## Conceitos de POO aplicados

Encapsulamento: os atributos das classes de modelo são privados e acessados por propriedades (get e set).

Sobrecarga de construtores: os modelos têm um construtor completo, que cria o objeto já preenchido, e um construtor padrão, que cria o objeto vazio para receber os dados digitados. A classe Tela também usa sobrecarga para aceitar cores padrão ou personalizadas.

Associação entre classes: o EmprestimoController consulta o LivroController e o AlunoController para obter o título do livro e o nome do aluno. Em sentido contrário, os controllers de livro e de aluno consultam o EmprestimoController antes de permitir uma exclusão.

Injeção de dependência: o EmprestimoController recebe os outros dois controllers pelo construtor. Como os controllers de livro e de aluno também precisam dele, e isso criaria uma dependência circular, eles o recebem depois, pelo método AssociarEmprestimos.

Composição: cada controller possui e gerencia uma coleção de objetos do seu modelo, e cada view é composta por um objeto Tela, que fornece os recursos de desenho do console.

Responsabilidade única: o Model só guarda dados, a View só interage com o usuário e o Controller só aplica as regras de negócio.

Visibilidade controlada: métodos auxiliares, como Buscar, são privados. Apenas o necessário para as outras classes, como ConsultarTitulo e ExisteEmprestimoDoLivro, é público.

## Arquitetura

O projeto segue o padrão MVC adaptado a uma aplicação de console.

- Model: LivroModel, AlunoModel e EmprestimoModel representam as entidades e seus dados.
- View: LivroView, AlunoView e EmprestimoView exibem formulários e relatórios e leem a entrada do usuário.
- Controller: LivroController, AlunoController e EmprestimoController controlam o fluxo do CRUD, aplicam as regras de negócio e mantêm as coleções em memória.
- Tela: classe utilitária que desenha molduras, menus e textos centralizados no console.
- Program: ponto de entrada, que cria os objetos, liga as dependências e mostra o menu principal.

## Regras de negócio

- Um livro ou aluno que possua empréstimos, ativos ou encerrados, não pode ser excluído.
- Um livro com empréstimo ativo não pode ser emprestado novamente.
- Para registrar um empréstimo, o ISBN e a matrícula precisam estar cadastrados. O sistema mostra o título e o nome encontrados para conferência.
- A data do empréstimo é a data atual e a devolução prevista é de 15 dias depois.
- Ao registrar a devolução, o sistema grava a data efetiva e muda a situação do empréstimo de ativo para encerrado.
- Empréstimos encerrados são somente de consulta e não podem ser alterados nem excluídos, para preservar o histórico.
- Um empréstimo é considerado atrasado quando está ativo e a data de devolução prevista é anterior à data de hoje.

## Estrutura do projeto

Todos os arquivos ficam dentro da pasta Biblioteca, na raiz do repositório:

- Program.cs
- Tela.cs
- LivroModel.cs, LivroView.cs, LivroController.cs
- AlunoModel.cs, AlunoView.cs, AlunoController.cs
- EmprestimoModel.cs, EmprestimoView.cs, EmprestimoController.cs

## Como executar

Pré-requisitos: ter o .NET SDK instalado e usar um terminal com suporte a UTF-8, como o Windows Terminal, para exibir corretamente as molduras do menu.

Pela linha de comando:

    git clone https://github.com/<seu-usuario>/sistema-biblioteca-csharp-poo.git
    cd sistema-biblioteca-csharp-poo/Biblioteca
    dotnet run

Pelo Visual Studio: abra o projeto e pressione F5.

## Como usar

No menu principal, escolha Livros, Alunos, Empréstimos ou Relatórios. Em cada cadastro, informe a chave (ISBN, matrícula ou número do empréstimo). Se ela não existir, o sistema oferece o cadastro. Se existir, mostra os dados e pergunta se você deseja alterar, excluir ou voltar. Em Empréstimos, um empréstimo ativo existente permite registrar a devolução.

Para testar com os dados de exemplo, use os ISBNs 123 e 456 e as matrículas 123 e 456. O empréstimo número 3 está atrasado e aparece em Relatórios, Empréstimos atrasados.

## Limitações e melhorias futuras

- Persistência: os dados ficam em memória e se perdem ao fechar o programa. O próximo passo é salvar em arquivo ou em banco de dados.
- Validação de entrada: digitar letras onde se espera um número gera exceção. É preciso tratar isso com TryParse e try/catch.
- Herança e polimorfismo: criar uma classe base genérica de controller, já que Buscar, Relatorio e ExecutarCRUD seguem a mesma estrutura nos três controllers.
- Interfaces: criar uma interface de repositório para desacoplar os controllers do armazenamento.
- Usar um enum para a situação do empréstimo no lugar das strings "A" e "E".
- Testes unitários das regras de negócio.

## Autor

Seu Nome
GitHub: https://github.com/seu-usuario
