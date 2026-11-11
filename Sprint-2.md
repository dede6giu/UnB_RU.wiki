### Features Essenciais
| Feature | Issue | Pontos | Responsável | Regras de negócio |
| :--- | :--- | :--- | :--- | :--- |
| login_admin | #43 | 1 | Anna Luiza | Matrícula de 7 dígitos e senha de pelo menos 8 caracteres; recusa matrícula inválida ou inexistente e senha incorreta; após o login, vai para Restaurantes |
| login_operator | #44 | 1 | Anna Luiza | Mesmas regras do admin; após o login, vai para a Configuração de Ponto |
| login_student | #45 | 1 | Anna Luiza | Matrícula no formato AA SS DDDDD (ano 00–26, semestre 10 ou 20); após o login, vai para o portal do estudante |
| wallet_add | #59 | 3 | Evelyn Soares | Pacotes de refeições ou outra quantidade,a R$ 4,50 cada; pagamento por PIX ou cartão de crédito; os dados do cartão só são conferidos; com erro, continua na recarga com a mensagem e o saldo não muda; com sucesso, continua na recarga com o saldo novo e a recarga aparece no extrato |

### Features Complementares
| Feature | Issue | Pontos | Responsável | Regras de negócio |
| :--- | :--- | :--- | :--- | :--- |
| accesspoint_setup | #29 | 1 | Anna Luiza | Exige login de operador; recusa nenhuma catraca escolhida, catraca inativa e catraca já em operação; ao trocar de catraca, a anterior é liberada automaticamente |
| accesspoint_logout | #28 | 1 | Anna Luiza | Pede confirmação antes de desconectar; ao confirmar, a catraca volta a ficar ativa; é possível cancelar |
| history_student | #40 | 3 | Evelyn Soares | Lançamentos do mais novo para o mais antigo, com data e hora, tipo, meio e valor; cards de total gasto, refeições realizadas e total recarregado; filtros por período e por tipo; 10 lançamentos por página, mantendo os filtros |
| history_student_export | #41 | 2 | Evelyn Soares | Exporta em PDF todos os lançamentos dos filtros escolhidos, com nome, matrícula, filtros, data da exportação, totais e saldo; sem lançamentos no filtro, volta para o extrato com um aviso |


### Features Bônus
| Feature | Issue | Pontos | Responsável | Regras de negócio |
| :--- | :--- | :--- | :--- | :--- |


# Uso de IA
| Integrante | Ferramenta | Parte do projeto | Estratégia |
|---|---|---|---|
| Evelyn Soares | Claude Code, modelo Claude Opus 5.5 (Anthropic) | #59 Recarga de saldo, #40 Extrato e histórico, #41 Exportar extrato em PDF | Antes de pedir qualquer código, eu lia a issue, a `.feature` e ia conferindo o modelo que fizemos no relatório. <br> Para os TDDs, primeiro escrevi a ideia, alguns poucos pseudocódigos e pedia ajuda da IA com a sintaxe, que eu ainda estou aprendendo. Depois que a IA escreveu o primeiro teste eu revisei e pedi explicação linha por linha o que eu ainda não sabia, e aceitei. Depois do primeiro teste já dava pra entender o formato e os outros foram mais rápidos. <br>Só aprovava uma mudança depois de entender. Testei tudo no navegador e os problemas que não consegui resolver sozinha, depurei junto com o Claude.<br>Exemplo de prompt: "Escreve o primeiro teste vermelho spec do model Student e me explica linha por linha"|
| Anna Luiza | | | |
| Gustavo Henrique | | | |
| José Antônio | | | |
| Luca | | | |
