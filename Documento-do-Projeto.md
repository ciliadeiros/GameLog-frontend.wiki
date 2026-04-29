# Visão Geral do Projeto

O GameLog consiste em uma plataforma web que tem como objetivo solucionar um problema comum entre jogadores: a dispersão de jogos digitais entre diferentes plataformas. Uma vez que o jogador utiliza de diversos serviços, como Steam, Epic Games, PlayStation, Xbox e Nintendo, torna-se difícil gerenciar e acompanhar os jogos, gerando uma experiência desorganizada e pouco eficiente. Por isso, a plataforma visa centralizar essas mídias em um único espaço customizável, permitindo ao usuário ter maior controle sobre seus jogos e tomar decisões sobre o que deve jogar com mais facilidade.

O público-alvo do sistema são jogadores digitais, especialmente os mais engajados, que consomem jogos em múltiplas plataformas e desejam uma forma centralizada de organizar sua biblioteca e acompanhar seu progresso. Considerando o crescimento do mercado de games e o grande número de usuários ativos no mundo, o sistema atende a uma demanda relevante e em constante expansão.

Entre as principais funcionalidades do GameLog estão: a criação de uma biblioteca pessoal e customizável de jogos, onde o usuário pode registrar e visualizar seus títulos por progresso/status (como jogando, finalizado ou abandonado), avaliação, data de lançamento, tempo de gameplay e gênero; um sistema de avaliações que destaca os jogos mais bem avaliados; a possibilidade de adicionar reviews e comentários sobre os títulos, compartilhando com os demais usuários a sua experiência e consumindo as opiniões dos demais para ganhar uma visão geral sobre a mídia. Dessa forma, cada usuário poderá possuir seu próprio backlog de games e assegurar a organização e controle desses.

***

# Modelagem de Dados - Versão Inicial
<img width="781" height="640" alt="BancoGlog" src="https://github.com/user-attachments/assets/6c01bfb3-41b8-47bb-9df5-b25fdeec9a93" />

***

# Definição dos Endpoints
| Método | Rota | Descrição |
|--------|------|----------|
| GET | /home | Página Inicial |
| GET | /games | Retorna os jogos cadastrados |
| GET | /games/{id} | Retorna detalhes sobre um jogo específico |
| POST | /games | Cadastro de um novo jogo |
| PUT | /games/{id} | Atualiza os dados de um jogo |
| DELETE | /games/{id} | Remove um jogo do sistema |
| GET | /library | Lista a biblioteca do usuário |
| POST | /library | Adiciona um jogo à biblioteca do usuário |
| GET | /library/{id} | Retorna detalhes de um jogo específico na biblioteca |
| PUT | /library/{id} | Atualiza dados do jogo do usuário |
| PATCH | /library/{id} | Atualiza o status do jogo do usuário |
| PATCH | /library/{id}/time | Atualiza o tempo jogado do jogo do usuário |
| PATCH | /library/{id}/progress | Atualiza o progresso do jogo do usuário |
| DELETE | /library/{id} | Remove um jogo da biblioteca do usuário |
| GET | /games/{id}/reviews | Lista de avaliações de um jogo |
| POST | /games/{id}/reviews | Cria uma avaliação para um jogo |
| GET | /reviews/{id} | Retorna uma avaliação específica |
| PUT | /reviews/{id} | Atualiza uma avaliação específica |
| DELETE | /reviews/{id} | Deleta uma avaliação específica |
| POST | /auth/register | Registro de usuário |
| POST | /auth/login | Login do usuário |
| POST | /auth/logout-all | Encerra sessões do usuário |
| POST | /auth/refresh | Gera novo token JWT |
| GET | /auth/me | Retorna usuário logado |
| POST | /users | Cadastra um novo usuário |
| GET | /users/{id} | Retorna dados de um usuário |
| PUT | /users/{id} | Atualiza dados de um usuário |
| DELETE | /users/{id} | Remove um usuário |
| GET | /users/{id}/library | Retorna a biblioteca de um usuário |
| GET | /users/{id}/reviews | Retorna avaliações feitas por um usuário |
| GET | /users/{id}/stats | Retorna estatísticas |
| GET | /library/{id}/progress | Consulta do progresso |
| PUT | /library/{id}/progress | Atualiza o progresso do jogo (%) |
| GET | /games/top-rated | Lista de jogos mais bem avaliados |
| GET | /games/search?q= | Busca de jogos por nome |
| GET | /games?genre=&platform=&year= | Filtro de jogos no catálogo |
| GET | /games?page=&limit= | Paginação |
| GET | /games/recommendations | Sugere jogos com base no histórico do usuário |
| GET | /library?status=&rating=&genre=&year=&timePlayed= | Filtra os jogos pelo status |
| GET | /library/check/{gameId} | Impedir duplicidade de jogos |
| GET | /games/{id}/rating | Retorna a nota de determinado jogo |
| POST | /games/{id}/rating | Dá nota a um jogo |
| PUT | /games/{id}/rating | Edita nota dada a um jogo |
| DELETE | /games/{id}/rating | Deleta a nota dada a um jogo |
| GET | /profile | Retorna perfil de usuário |
| PUT | /profile | Edita perfil |
| DELETE | /profile | Deleta o perfil |
| GET | /auth/permissions | Permissões |
| GET | /achievements | Listar conquistas disponíveis |
| GET | /users/{id}/achievements | Retorna conquistas de um usuário específico |
| POST | /achievements/unlock | Desbloqueia conquista |
| POST | /users/{id}/follow | Seguir outro usuário |
| DELETE | /users/{id}/follow | Deixar de seguir outro usuário |
| GET | /users/{id}/followers | Retorna seguidores do usuário |
| GET | /users/{id}/following | Retorna quem o usuário segue |
| GET | /feed | Feed com reviews e atividades |
| GET | /decide/next | Sugere automaticamente um próximo jogo |
| POST | /decide/filter | Sugere jogos com base em filtros |

***

# Estrutura Inicial do Projeto

```
gamelog/

│
├── app/
│   ├── main.py                    # Ponto de entrada da API
│   ├── core/                     # Configurações globais
│   │   ├── config.py             # Variáveis de ambiente
│   │   ├── security.py           # JWT, autenticação
│   │   └── database.py           # Conexão com banco
│   │
│   ├── models/                   # Modelos do banco (ORM)
│   │   ├── user.py
│   │   ├── game.py
│   │   ├── review.py
│   │   ├── library.py
│   │   └── achievement.py
│   │
│   ├── schemas/                  # Validação (Pydantic)
│   │   ├── user.py
│   │   ├── game.py
│   │   ├── review.py
│   │   ├── library.py
│   │   └── decide.py
│   │
│   ├── routers/                  # Endpoints (rotas)
│   │   ├── auth.py
│   │   ├── users.py
│   │   ├── games.py
│   │   ├── library.py
│   │   ├── reviews.py
│   │   ├── decide.py
│   │   └── stats.py
│   │
│   ├── services/                 # Regras de negócio
│   │   ├── user_service.py
│   │   ├── game_service.py
│   │   ├── review_service.py
│   │   ├── library_service.py
│   │   ├── decide_service.py
│   │   └── stats_service.py
│   │
│   ├── repositories/             # Acesso ao banco (CRUD isolado)
│   │   ├── user_repository.py
│   │   ├── game_repository.py
│   │   ├── review_repository.py
│   │   └── library_repository.py
│   │
│   ├── utils/                    # Funções auxiliares
│   │   ├── ranking.py
│   │   ├── filters.py
│   │   └── helpers.py
│   │
│   └── tests/                    # Testes
│       ├── test_users.py
│       ├── test_games.py
│       └── test_decide.py
│
├── migrations/                  # Alembic (controle de banco)
│
├── .env                         # Variáveis de ambiente
├── requirements.txt             # Dependências
├── Dockerfile                   # Containerização
├── docker-compose.yml           # Serviços (API + DB)
└── README.md                    # Documentação
```

***

# Regras de Negócios e Requisitos

## Regras de Negócio

**RN001:** O sistema deve permitir apenas um cadastro por e-mail, não sendo permitido e-mails duplicados.

**RN002:** O usuário deve estar autenticado para acessar funcionalidades como biblioteca pessoal, avaliações e reviews.

**RN003:** O usuário só pode adicionar jogos à sua biblioteca pessoal se estiver autenticado.

**RN004:** Cada jogo adicionado à biblioteca deve possuir obrigatoriamente um status (quero jogar, jogando, finalizado ou abandonado).

**RN005:** Um mesmo jogo não pode possuir mais de um status simultaneamente na biblioteca de um usuário.

**RN006:** O usuário pode alterar o status de um jogo a qualquer momento.

**RN007:** O usuário só pode avaliar (atribuir nota) jogos que estejam presentes em sua biblioteca.

**RN008:** Cada usuário pode atribuir apenas uma nota por jogo, podendo editá-la posteriormente.

**RN009:** A nota atribuída a um jogo deve respeitar um intervalo pré-definido (por exemplo, de 0 a 10).

**RN010:** O usuário só pode escrever uma review para jogos que estejam em sua biblioteca.

**RN011:** Cada usuário pode escrever apenas uma review por jogo, podendo editá-la ou excluí-la posteriormente.

**RN012:** O tempo de gameplay informado deve ser um valor numérico positivo.

**RN013:** A nota média de um jogo deve ser calculada com base nas avaliações de todos os usuários.

**RN014:** O sistema só deve exibir jogos no catálogo que estejam previamente cadastrados no banco de dados.

**RN015:** Ao remover um jogo da biblioteca, todas as informações associadas a ele (status, avaliação, review e tempo de gameplay) devem ser desassociadas do usuário.

**RN016:** O sistema deve garantir que apenas o próprio usuário possa editar ou excluir suas informações (perfil, avaliações, reviews e biblioteca).

---

## Requisitos Funcionais

**RF001:** O sistema deve permitir que o usuário se cadastre na plataforma.

**RF002:** O sistema deve permitir que o usuário realize login na plataforma.

**RF003:** O sistema deve exibir um catálogo de jogos disponíveis.

**RF004:** Ao clicar em um jogo, o sistema deve permitir visualizar seus detalhes, tais como:

- Descrição;
- Desenvolvedor(es);
- Distribuidor(es);
- Data de lançamento;
- Plataformas onde está disponível;
- Gênero(s);
- Tempo estimado/médio de gameplay;
- Idiomas disponíveis;
- Classificação indicativa;
- Nota (média das avaliações);

**RF005:** O sistema deve permitir que o usuário adicione jogos à sua biblioteca pessoal.

**RF006:** O sistema deve permitir que o usuário remova jogos da sua biblioteca pessoal.

**RF007:** O sistema deve permitir visualizar a biblioteca pessoal do usuário.

**RF008:** O sistema deve permitir que o usuário defina o status/progresso de um jogo na sua biblioteca, podendo escolher – e mudar livremente – entre:

- Quero jogar;
- Jogando;
- Finalizado;
- Abandonado;

**RF009:** O sistema deve permitir que o usuário filtre a visualização dos jogos na sua biblioteca por:

- Avaliação (dada pelo usuário);
- Data de lançamento;
- Gênero;
- Progresso de jogo/status (quero jogar, jogando, finalizado e abandonado);
- Tempo de gameplay (do usuário);

**RF010:** O sistema deve permitir que o usuário atribua uma nota (avaliação) ao jogo na sua biblioteca.

**RF011:** O sistema deve permitir que o usuário atribua uma review (análise) ao jogo na sua biblioteca.

**RF012:** O sistema deve permitir que o usuário atribua o tempo de gameplay ao jogo na sua biblioteca.

**RF013:** O sistema deve exibir reviews de outros usuários ao final da página de detalhes de cada jogo.

**RF014:** O sistema deve permitir navegação entre as páginas: catálogo de jogos, minha biblioteca e perfil do usuário.

**RF015:** O sistema deve exibir o perfil do usuário.

**RF016:** O sistema deve exibir que, no perfil do usuário, este possa editar suas informações e realizar logout.

---

## Requisitos Não Funcionais

**RNF001:** O sistema deve ser uma aplicação web acessível.

**RNF002:** O sistema deve possuir interface intuitiva e de fácil usabilidade.

**RNF003:** O sistema deve apresentar bom desempenho no carregamento de páginas e dados.

**RNF004:** O sistema deve garantir segurança dos dados dos usuários (especialmente login e informações pessoais).

**RNF005:** O sistema deve suportar múltiplos usuários simultaneamente.

**RNF006:** O sistema deve ser responsivo (adaptável a diferentes tamanhos de tela).

**RNF007:** O sistema deve garantir persistência dos dados (armazenamento seguro da biblioteca, avaliações e reviews).

**RNF008:** O sistema deve possuir disponibilidade contínua (acessível a qualquer momento).

**RNF009:** O sistema deve permitir fácil manutenção e evolução.