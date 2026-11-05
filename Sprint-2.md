### Features Essenciais
| Feature | Issue | Pontos | Responsável | Regras de negócio |
| :--- | :--- | :--- | :--- | :--- |
| login_admin | #43 | 1 | Anna Luiza | Matrícula de 7 dígitos e senha de pelo menos 8 caracteres; recusa matrícula inválida ou inexistente e senha incorreta; após o login, vai para Restaurantes |
| login_operator | #44 | 1 | Anna Luiza | Mesmas regras do admin; após o login, vai para a Configuração de Ponto |
| login_student | #45 | 1 | Anna Luiza | Matrícula no formato AA SS DDDDD (ano 00–26, semestre 10 ou 20); após o login, vai para o portal do estudante |

### Features Complementares
| Feature | Issue | Pontos | Responsável | Regras de negócio |
| :--- | :--- | :--- | :--- | :--- |
| accesspoint_setup | #29 | 1 | Anna Luiza | Exige login de operador; recusa nenhuma catraca escolhida, catraca inativa e catraca já em operação; ao trocar de catraca, a anterior é liberada automaticamente |
| accesspoint_logout | #28 | 1 | Anna Luiza | Pede confirmação antes de desconectar; ao confirmar, a catraca volta a ficar ativa; é possível cancelar |

### Features Bônus
| Feature | Issue | Pontos | Responsável | Regras de negócio |
| :--- | :--- | :--- | :--- | :--- |