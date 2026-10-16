# UnB RU – Wiki

Sistema de gerenciamento para o Restaurante Universitário da UnB.

## Integrantes
| Nome | Matrícula |
| --- | --- |
| Anna Luiza Novaes Jansen Silva | 232024573 |
| Evelyn Soares Pereira | 170102785 |
| Gustavo Henrique Gomes Barbosa | 232002771 |
| José Antônio Alcântara da Silva de Andrade | 232013031 |
| Luca Valderramos Cirino | 211066140 |

## Sprint 1

### Papéis
Scrum Master: José Antônio Alcântara da Silva de Andrade
Product Owner: Evelyn Soares Pereira

### Funcionalidades e regras de negócio
O sistema tem quatro tipos de usuário: estudante, operador (funcionário na catraca), administrador e visitante não logado. Cada funcionalidade abaixo é uma issue da Sprint 1; as regras vêm dos cenários discutidos nas issues e do Figma.
 
| Funcionalidade | Usuário | Regras de negócio |
| --- | --- | --- |
| Cadastro de Usuário | Visitante (não logado) | Cadastro com matrícula (9dígitos), nome e senha; não aceita matrícula inválida nem estudante já cadastrado; senha com pelo menos 8 caracteres; login com matrícula e senha corretas |
| Recarga de Saldo | Estudante | Adiciona créditos via PIX ou cartão de crédito; não aceita valor menor ou igual a zero; não aceita número, validade ou CVV do cartão inválidos |
| Extrato e Histórico | Estudante | Vê o extrato de recargas e o histórico de refeições; sem transações, vê "Nenhuma movimentação até agora" |
| Autenticação do Funcionário | Operador | Faz login na aplicação de controle com ID e senha; não entra com ID inválido, senha incorreta ou operador inexistente |
| Configuração de Ponto de Acesso | Operador | Logo após o login, escolhe o restaurante e a catraca que vai operar; não inicia sem escolher uma catraca |
| Validação de Entrada | Aplicação de controle | Lê a identificação do aluno, verifica o saldo, libera a catraca e debita uma refeição; bloqueia aluno sem saldo ou inválido |
| Histórico Local da Catraca | Operador | Vê apenas os acessos da catraca que está operando, o mais recente primeiro; sem acessos, vê mensagem de histórico vazio |
| Gestão de Restaurantes e Catracas | Administrador | Cadastra, edita e remove restaurantes e catracas; não aceita nome ou campus inválidos nem restaurante ou catraca já existente |
| Relatório Global de Acessos | Administrador | Vê o histórico completo de acessos do campus, filtrável e agrupável por restaurante e por catraca; funcionário, estudante e não logado não acessam |
| Cardápio da refeição atual | Estudante | Vê o cardápio da refeição em andamento (padrão, ovolactovegetariana e vegetariana estrita); fora de refeição, vê o da próxima |
| Exportação em PDF do Histórico do Estudante | Estudante | Exporta o extrato e histórico de refeições em PDF; sem dados, vê mensagem de que não há extrato |
| Exportação em PDF do Relatório de Operação | Administrador | Exporta o relatório global de operação para auditoria interna; sem dados, vê mensagem de que não há o que exportar |
| Inscrição Única no FastPass | Estudante | Se inscreve no sorteio gratuito escolhendo um único time-frame por refeição; não se inscreve duas vezes |
| Notificação de Sorteio | Estudante | É avisado se foi ou não sorteado 1h antes da abertura da refeição; quem não se inscreveu não recebe aviso |
| Validação Rigorosa FastPass | Aplicação de controle | Verifica se o estudante sorteado chegou dentro do time-frame; se sim, libera a catraca e debita o saldo; se não, bloqueia |
| Gestão de Turnos e Time-frames | Administrador | Define quantos time-frames quiser, para quais refeições quiser e com a duração que quiser, dentro do horário da refeição |
| Controle de escopo de página | Dono do sistema | Cada tipo de usuário só acessa as próprias páginas |

### Responsáveis e pontos
| Issue | Responsável | Pontos propostos |
| --- | --- | --- |
| Cadastro | - | - |
| Recarga | - | - |
| Extrato | - | - |
| Login do operador | - | - |
| Configuração de ponto | - | - |
| Validação de entrada | - | - |
| Histórico local | - | - |
| Gestão | - | - |
| Relatório global | - | - |
| Cardápio | - | - |
| PDF do extrato | - | - |
| PDF do relatório | - | - |
| Inscrição FastPass | - | - |
| Notificação do sorteio | - | - |
| Validação FastPass | - | - |
| Turnos e time-frames | - | - |
| Escopo de página | - | - |

### Política de commits, branches e revisão
O roteiro sugere Conventional Commits, uma branch por sprint e revisão de cada PR por outro aluno. O que segue é o que já aparece no repositório; a política oficial do grupo é .
 
**Commits.** Padrão Conventional Commits: um tipo, dois-pontos e a descrição.
 
- Exemplos do próprio repositório: `refactor: Esqueleto do projeto`, `docs: README.md atualizado`.
- Tipos comuns: `feat`, `fix`, `docs`, `test`, `refactor`.

**Branches.** Cada nível entra no de cima por Pull Request.
 
1. Branch de trabalho, criada a partir da branch da sprint (no repositório: `skeletron`, `cucumbering`).
2. Branch da sprint: `sprint-1-1`.
3. Ao fim da sprint: tag de Release e PR da `sprint-1-1` para a `main` do repositório principal (neatzzy), com o título "Sprint 1" e nome e matrícula de todos no comentário.

**Revisão.** Todo PR para a branch da sprint é revisado por outro integrante do grupo antes do merge.

### Uso de IA
- **IA:** 
- **Onde:** 
- **Estratégia:** 

## Próximas sprints
(vazio por enquanto; na Sprint 2 entra uma seção ou um link para a página "Sprint 2")