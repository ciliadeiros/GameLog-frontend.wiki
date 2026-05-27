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