### **4. Requisitos Funcionais** 
#### **4.1 Funcionalidades Principais** 
**4.1.1 Características Essenciais** 

- Cadastro de Alunos (Inserção, Atualização, Busca e Deleção) 
- Cadastro de Professores (Inserção, Atualização, Busca e Deleção) 
- Cadastro de Entidades (Inserção, Atualização, Busca e Deleção) 

**4.1.2 Características de Alto Valor** 

- Emissão de relatórios de Alunos, Entidades e Professores 
- Emissão da Carteira de Filiado 
- Relatório de aniversariantes do mês 
#### **4.2 Atores** 

|**Nome do Ator**|**Descrição**|
| :-: | :-: |
|Secretário|Responsável pela utilização direta do sistema, cadastrando aluno, professores, entidades e emitindo carteira de filiados. |
|Professor |<p>Informa seus dados para que o Secretário possa cadastrá-lo; </p><p>Recebe a carteira de filiado gerada pelo sistema. </p>|
|Aluno|<p>Informa seus dados para que o Secretário possa cadastrá-lo; </p><p>Recebe a carteira de filiado gerada pelo sistema.</p>|
#### **4.2.1 Ator: Secretário**
Esta pessoa é responsável pela utilização direta do sistema, cadastrando alunos, professores, entidades e emitindo carteira de filiados. 

A esta pessoa não é necessário ter um alto grau de escolaridade, bastando um grau equivalente ao Ensino Médio. Mas é preciso que tenha familiaridade com o sistema operacional Microsoft Windows, além de habilidades de digitação. Esta pessoa será treinada para utilizar o sistema.

**4.2.2 Ator: Professor**

#### Esta pessoa não irá interagir diretamente com o sistema. É responsável por informar os dados para que o Secretário possa cadastrá-lo no sistema e receber a carteira assim gerada.
**4.2.3 Ator: Aluno**

#### Esta pessoa não irá interagir diretamente com o sistema. É responsável por informar os dados para que o Secretário possa cadastrá-lo no sistema e receber a carteira assim gerada.
#### **4.3 Casos de Uso** 

|**Nome do Caso de Uso**|**Prioridade**|**Nº**|**Descrição**|
| :-: | :-: | :-: | :-: |
|Adicionar Aluno|E|1|Este caso de uso permite ao Secretário adicionar um novo aluno no sistema |
|Atualizar Aluno|E|2|Este caso de uso permite ao Secretário atualizar os dados de um aluno|
|Apagar Aluno|E|3|Este caso de uso permite ao Secretário apagar do sistema o registro de um aluno|
|Buscar Aluno|E|4|Este caso de uso permite ao Secretário buscar dados de alunos a partir de seu número de registro|
|Adicionar Professor|E|5|Este caso de uso permite ao Secretário adicionar um novo professor no sistema|
|Atualizar Professor|E|6|Este caso de uso permite ao Secretário atualizar os dados de um professor|
|Apagar Professor|E|7|Este caso de uso permite ao Secretário apagar do sistema o registro de um professor|
|Buscar Professor|E|8|Este caso de uso permite ao Secretário buscar dados de professor a partir de seu número de registro|
|Adicionar Entidade|E|9|Este caso de uso permite ao Secretário adicionar uma nova entidade no sistema|
|Atualizar Entidade|E|10|Este caso de uso permite ao Secretário atualizar os dados de uma entidade|
|Apagar Entidade|E|11|Este caso de uso permite ao Secretário apagar do sistema o registro de uma entidade|
|Buscar Entidade|E|12|Este caso de uso permite ao Secretário buscar dados de uma entidade a partir de seu CNPJ|
|Emitir Relatórios |H|13|Permite emitir relatórios referentes a Alunos, Professores e Entidades  |
|Emitir de Carteira de Filiado |H|14|Permite emissão de primeira ou segunda via da carteira de filiado(Professor ou Aluno)|
|Relatório de aniversariantes do mês |H|15|Permite a emissão de relatório do filiados que aniversariam no mês corrente |
#### **4.4 Aplicações** 

<table><tr><th colspan="1" rowspan="2"><b>Nome da Aplicação</b> </th><th colspan="1"><b>Descrição</b> </th></tr>
<tr><td colspan="1"><b>Casos de Uso</b></td></tr>
<tr><td colspan="1" rowspan="2">FPIJ-App</td><td colspan="1">Aplicação desktop para gerenciar as  transações de inserção, edição, busca e deleção de Filiados e Entidades.</td></tr>
<tr><td colspan="1">Utiliza os Casos de Uso: E1, E2, E3, E4, E5, E6, E7, E8, E9, E10, E11, E12, H13, H14, H15</td></tr>
</table>


**4.5 Requisitos detalhados de Casos de Uso**
**4.5.1 FPIJ-App – Requisitos**

Esta seção lista todos os requisitos detalhados para FPIJ-App

|**Cód. do Requisito** |**Descrição** |
| :-: | :-: |
|E1-1|O Sistema deve permitir ao Secretário inserir, buscar, editar e deletar Alunos|
|E2-1|O Sistema deve permitir ao Secretário inserir, buscar, editar e deletar Professores|
|E3-1|O Sistema deve permitir ao Secretário inserir, buscar, editar e deletar Entidades|
|||