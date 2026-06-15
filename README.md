### AppFit

Aplicativo de registro de atividades físicas desenvolvido em **.NET MAUI**, permitindo cadastrar, editar, excluir e pesquisar atividades, com armazenamento local em **SQLite** e arquitetura baseada no padrão **MVVM**.

#### Principais funcionalidades

* Cadastro de atividades físicas com descrição, data, peso e observações.
* Listagem das atividades registradas.
* Edição e exclusão de registros.
* Pesquisa de atividades por descrição.
* Atualização da lista com pull-to-refresh.
* Navegação organizada por abas através do Shell.

#### Tecnologias e conceitos utilizados

* Arquitetura MVVM com `INotifyPropertyChanged`.
* Uso de `ICommand` para separar interface e lógica de negócio.
* Persistência local de dados com SQLite assíncrono.
* Data Binding bidirecional entre View e ViewModel.
* Navegação por abas utilizando `Shell` e `TabBar`.
* `RefreshView` e menus de contexto em listas.
* Implementação de Singleton para gerenciamento do banco de dados.
* Pesquisa de registros utilizando consultas SQL com `LIKE`.

#### Estrutura do projeto

* **Models/Atividade.cs**: modelo de dados das atividades físicas.
* **Helpers/SQLiteDatabaseHelper.cs**: operações CRUD e acesso ao SQLite.
* **ViewModels/CadastroAtividadeViewModel.cs**: lógica de cadastro e edição.
* **ViewModels/ListaAtividadesViewModel.cs**: gerenciamento da listagem.
* **Views/CadastroAtividade.xaml(.cs)**: tela de cadastro.
* **Views/ListaAtividades.xaml(.cs)**: tela de listagem e pesquisa.
* **Views/Sobre.xaml(.cs)**: informações sobre o aplicativo.

O projeto proporcionou experiência prática com MVVM, Data Binding, comandos (`ICommand`), navegação por Shell e persistência local de dados, reforçando boas práticas de desenvolvimento de aplicativos móveis com .NET MAUI.
