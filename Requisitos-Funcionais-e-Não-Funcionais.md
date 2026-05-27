# Requisitos Funcionais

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

# Requisitos Não Funcionais

**RNF001:** O sistema deve ser uma aplicação web acessível.

**RNF002:** O sistema deve possuir interface intuitiva e de fácil usabilidade.

**RNF003:** O sistema deve apresentar bom desempenho no carregamento de páginas e dados.

**RNF004:** O sistema deve garantir segurança dos dados dos usuários (especialmente login e informações pessoais).

**RNF005:** O sistema deve suportar múltiplos usuários simultaneamente.

**RNF006:** O sistema deve ser responsivo (adaptável a diferentes tamanhos de tela).

**RNF007:** O sistema deve garantir persistência dos dados (armazenamento seguro da biblioteca, avaliações e reviews).

**RNF008:** O sistema deve possuir disponibilidade contínua (acessível a qualquer momento).

**RNF009:** O sistema deve permitir fácil manutenção e evolução.

***

# Regras de Negócio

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