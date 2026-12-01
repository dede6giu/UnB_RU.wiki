### Papéis
- Scrum Master: Gustavo Henrique Gomes Barbosa
- Product Owner: José Antônio Alcântara da Silva de Andrade
- Desenvolvedores: todos os membros da equipe
  - Anna Luiza Novaes Jansen Silva
  - Evelyn Soares Pereira
  - Gustavo Henrique Gomes Barbosa
  - José Antônio Alcântara da Silva de Andrade
  - Luca Valderramos Cirino

### Features entregues
| Feature | Issue | Pontos | Responsável | Regras de negócio |
| :--- | :--- | :---: | :--- | :--- |
| landing_page | #92 | 1 | Evelyn Soares | A página inicial (`/`) mostra o cardápio da próxima refeição e a entrada de cada perfil: login e cadastro do estudante, login do operador e do admin; funciona com ou sem login |
| validation_terminal | #131 | 1 | Evelyn Soares | O operador digita a matrícula no Terminal de Validação; com saldo, libera a entrada e debita R$ 4,50; sem saldo ou com matrícula não cadastrada, bloqueia com mensagem; recarregar a página não debita de novo |
| history_student (filtros do extrato) | #75 | 0 | Evelyn Soares | O extrato também filtra por refeição (café, almoço e jantar) e por restaurante; a refeição vem do turno gravado no acesso na hora da validação; a tabela mostra a refeição e o restaurante · catraca, e o PDF leva os filtros |

### Refatoração
Medida com a nota de complexidade de cada método no RubyCritic (flog, baseada em ABC). Os testes continuaram passando antes e depois de cada refatoração.

| Método | Antes | Depois | Issue | O que foi feito |
| :--- | :---: | :---: | :--- | :--- |
| `StatementPdf#render` | 48,7 | 5,1 | #108 | Dividido em métodos menores: criar o documento, cabeçalho, totais e tabela |
| `StatementsController#export_pdf` | 21,1 | 10,1 | #109 | Filtros repetidos viraram o método `filters`; a montagem do PDF foi para `statement_pdf` |
| `StatementsController#show` | 18,0 | 7,8 | #109 | A consulta dos lançamentos foi para `filtered_transactions` |
| `AccessControlController#check` | 16,4 | 13,8 | #131 | A regra de cobrar a refeição foi para `Student#pay_meal`, usada também pelo Terminal de Validação |
| `StatementsController#filtered_transactions` | 17,2 | 12,8 | #75 | Com os filtros novos o método subiu para 17,2; os filtros passaram a ser lidos uma vez só |
| `Shift#must_not_overlap_another_shift` | 27,9 | 7,2 | #152 | A busca dos outros turnos foi para `other_shifts` e a comparação dos horários para `overlaps?` |
| `RestaurantsController#update` e `TurnstilesController#update` | 20,1 | 7,1 | #115 | Retiradas as respostas em JSON geradas pelo scaffold, que o sistema não usa |
| `RestaurantsController#destroy` e `TurnstilesController#destroy` | 20,0 | 5,0 | #115 | Idem |
| `RestaurantsController#create` e `TurnstilesController#create` | 19,7 | 6,8 | #115 | Idem |
| `MenuCatalog#widget_menu_at` | 36,9 | 10,7 | #110 | A decisão de qual refeição mostrar foi para o novo widget_meal_at (18,8), com return antecipado, valores padrão no lugar de atribuições repetidas e o novo meal_starts_at no lugar do SERVING_WINDOWS.fetch(...).first repetido |
| `MenusController#show` | 24,7 | 13,2 | #111 | O carregamento de @menus e @current_meal_key foi para o novo método privado load_menus (12,7) |
| `AccessPointsController#create` | 29,8 | 12,9 | #112 | Extração da validação e da troca de catraca em métodos privados |
| `create` dos logins de admin, operador e estudante | 25,0 | 8,5 | #113 | |
| `StudentSessionsController#newacc` | 21,5 | 16,0 | #114 | |

Nota geral do RubyCritic: **86,18** antes das refatorações e **89,97** depois.

### Métricas

#### Cobertura dos testes (SimpleCov, RSpec)
Cobertura total: **96,39%**.

| Arquivo | Cobertura |
| :--- | :---: |
| `access_control_controller.rb` | 100% |
| `access_points_controller.rb` | 100% |
| `admin_sessions_controller.rb` | 100% |
| `application_controller.rb` | 100% |
| `home_controller.rb` | 100% |
| `menus_controller.rb` | 100% |
| `operator_sessions_controller.rb` | 100% |
| `recharges_controller.rb` | 100% |
| `restaurants_controller.rb` | 100% |
| `statements_controller.rb` | 100% |
| `student_portal_controller.rb` | 100% |
| `student_sessions_controller.rb` | 100% |
| `turnstiles_controller.rb` | 100% |
| `account.rb` | 100% |
| `credit_card.rb` | 100% |
| `menu_catalog.rb` | 97,4% |
| `recharge.rb` | 100% |
| `restaurant.rb` | 100% |
| `student.rb` | 100% |
| `transaction.rb` | 100% |
| `turnstile.rb` | 100% |
| `statement_pdf.rb` | 100% |

#### Documentação (RDoc)
**71,22%** das classes, módulos e métodos documentados (`bundle exec rdoc --coverage-report app/`). Cada método documentado tem o que faz, os argumentos, o retorno e os efeitos colaterais.

#### Happy path e sad path
Todas as features do Cucumber em uso têm cenários negativos, exceto a `cardapio_widget.feature`; como as features já definidas não podem ser alteradas, o sad path do cardápio entra no RSpec (#144). No RSpec, o PDF do extrato e a página inicial ganharam o sad path (#143).

### Velocity

| Sprint | Pontos planejados | Pontos entregues | % entregue |
| :--- | :---: | :---: | :---: |
| Sprint 1 | — | — | — |
| Sprint 2 | 29 | 21 | 72% |
| Sprint 3 | 22 | (no fim da sprint) | (no fim da sprint) |

As tarefas de refatoração, documentação, testes e bugs não têm pontos (só as features têm), e o foco desta sprint foi justamente refatoração e documentação.

### Uso de IA
| Integrante | Ferramenta | Parte do projeto | Estratégia |
|---|---|---|---|
| Evelyn Soares | Claude Code, modelo Claude Opus 5.5 (Anthropic) | #92 Página inicial, #131 Terminal de Validação, #75 Filtros do extrato, #36 e #37 FastPass (cotas e status do sorteio), tradução das features para português e correção de bugs | Usei o Claude Code como par de programação: para cada issue, eu definia o objetivo e o comportamento esperado com o prompt, e ele propunha o código.<br>Nas features novas, segui TDD: primeiro o teste vermelho, depois o código mínimo para passar, pedindo explicação linha por linha.<br>Na refatoração, medi a nota de cada método no RubyCritic antes e depois e dividi os métodos grandes em métodos menores; só aceitei a mudança quando os mesmos testes continuavam passando.<br>Nos bugs, reproduzia o erro no navegador, investigava a causa com a IA e escrevia primeiro um teste que mostrava o bug, para depois corrigir.<br>Na tradução, mantive o mesmo número de cenários e passos de cada feature e conferi que os mesmos cenários continuavam passando<br>Só aprovei mudanças depois de entender, conferir, testar e depois de rodar os comandos de cucumber, rspec, rdoc etc. |
| Anna Luiza | | | |
| Gustavo Henrique | | | |
| José Antônio | | | |
| Luca Cirino | | | |
