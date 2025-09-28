# RottenPotatoes

Uma aplicação web para avaliação e classificação de filmes, desenvolvida em Ruby on Rails.

## Sobre a Aplicação

RottenPotatoes é uma aplicação web que permite aos usuários gerenciar uma lista de filmes com funcionalidades de:
- Visualizar lista de filmes
- Adicionar novos filmes
- Editar informações de filmes existentes
- Excluir filmes
- Ordenar filmes por título ou data de lançamento


## Tecnologias Utilizadas

- **Ruby on Rails** 8.0.3
- **SQLite3** para banco de dados
- **Bootstrap** 4.0 para estilização
- **Puma** como servidor web
- **Turbo** para interações dinâmicas

## Instalação e Configuração

### Pré-requisitos

Certifique-se de ter instalado em sua máquina:
- Ruby 3.0+
- Rails 8.0+
- SQLite3
- Git

### Passo a Passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/vmg192/RottenPotatoes
   cd RottenPotatoes
   ```

2. **Instale as dependências:**
   ```bash
   bundle install
   ```

3. **Configure o banco de dados:**
   ```bash
   rails db:create
   rails db:migrate
   rails db:seed
   ```

4. **Inicie o servidor:**
   ```bash
   rails server
   ```

5. **Acesse a aplicação:**
   Abra seu navegador e vá para `http://localhost:3000`

## Como Usar

### Navegação Principal
- **Página inicial:** Lista todos os filmes cadastrados
- **Adicionar filme:** Clique em "Add Movie" para cadastrar um novo filme
- **Ver detalhes:** Clique no título de qualquer filme para ver seus detalhes
- **Editar:** Na página de detalhes, clique em "Edit" para modificar as informações
- **Excluir:** Na página de detalhes, clique em "Delete" para remover o filme

### Sistema de Ordenação
- **Por título:** Clique em "Movie Title" no cabeçalho da tabela
- **Por data:** Clique em "Release Date" no cabeçalho da tabela
- **Indicação visual:** A coluna ordenada aparece em vermelho e negrito




