TestesComJUnit

Projeto de estudos em Java utilizando JUnit para implementação e execução de testes unitários.
Não há conexão com banco de dados real — os testes utilizam mocks para simular a persistência de dados.

📂 Estrutura do Projeto

— src/br/com/axwel/dao

    ClienteDao, ContratoDao: Implementações simuladas de DAOs

    IClienteDao, IContratoDao: Interfaces para abstração

— src/br/com/axwel/mocks

    ClienteDaoMock, ContratoDaoMock: Mocks que substituem a persistência em banco

— src/br/com/axwel/service

    ClienteService, Contrato Service: Serviços que utilizam os DAOs

— test/br/com/axwel/service/testes

    ClienteServiceTest, ContratoServiceTest: Testes unitários

    AllTests: Suite para rodar todos os testes

🛠️ Tecnologias

— Java 11 

— JUnit 4 para testes



📌 Observações

O projeto não utiliza banco de dados real, apenas mocks.

O foco é praticar boas práticas de testes unitários em Java.

Pode ser facilmente adaptado para utilizar um banco de dados real futuramente