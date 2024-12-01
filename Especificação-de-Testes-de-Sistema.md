## 1\. Especificação de Testes de Sistema
## 2\. Teste de Casos de Uso
### 2\.1. CSUE1 - Adicionar Aluno
#### Tabela de Cenários

|**Cenários**|**Sequência de Fluxos**||
| :- | :-: | :-: |
|Cenário 01|Fluxo principal||
|Cenário 02|Fluxo principal|Fluxo alternativo 6.a|
|Cenário 03|Fluxo principal|Fluxo alternativo 6.b|
#### Tabela de Decisão

|**Cenários**|**Cenário 01**|**Cenário 02**|**Cenário 03**|
| :- | :- | :- | :- |
|Dados do Aluno|Válido|Inválido|Faltando|
|Pós-condição|Cadastrado|<p>Erro: dados inválidos </p><p>Sistema solicita a correção</p>|<p>Erro: faltando dados </p><p>Sistema solicita o preenchimento dos dados obrigatórios</p>|
#### Casos de Teste

|**Identificador do Caso de Teste:**|CSUE1 - Adicionar Aluno - Cenário 01|
| :- | :- |
|**Pré-condições:**|1\. O aluno não deve estar cadastrado|
|**Ações do usuário:**|1\. Executar o teste:<br> &nbsp;&nbsp;&nbsp;- Inserir os dados válidos<br> &nbsp;&nbsp;&nbsp;- Clicar no botão "Confirmar cadastro"|
|**Pós-condições:**|1\. Verificar se a filiação do aluno foi confirmada e o número de filiado foi gerado|

|**Identificador do Caso de Teste:**|CSUE1 - Adicionar Aluno - Cenário 02|
| :- | :- |
|**Pré-condições:**|1\. O aluno não deve estar cadastrado|
|**Ações do usuário:**|1\. Executar o teste fornecendo dados inválidos do aluno:<br> &nbsp;&nbsp;&nbsp;- Inserir dados inválidos.<br> &nbsp;&nbsp;&nbsp;- Clicar no botão "Confirmar cadastro"|
|**Pós-condições:**|1\. Sistema exibe um alerta sobre o erro e solicita os dados válidos|

|**Identificador do Caso de Teste:**|CSUE1 - Adicionar Aluno - Cenário 03|
| :- | :- |
|**Pré-condições:**|1\. O aluno não deve estar cadastrado|
|**Ações do usuário:**|1\. Executar o teste com dados obrigatórios do aluno incompletos:<br> &nbsp;&nbsp;&nbsp;- Inserir dados incompletos<br> &nbsp;&nbsp;&nbsp;- Clicar no botão "Confirmar cadastro"|
|**Pós-condições:**|1\. Sistema informa que os dados obrigatórios não foram fornecidos e solicita o preenchimento dos mesmos|
### 2\.2. CSUE2 - Buscar Alunos
#### Tabela de Cenários

|**Cenários**|**Sequência de Fluxos**||
| :- | :-: | :-: |
|Cenário 01|Fluxo principal||
|Cenário 02|Fluxo principal|Fluxo alternativo 4.a|
#### Tabela de Decisão

|**Cenários**|**Cenário 01**|**Cenário 02**|
| :- | :- | :- |
|Dados do Aluno|Encontrados|Não encontrados|
|Pós-condição|Exibe dados do aluno|<p>Erro: Não foi encontrado nenhum aluno </p><p>O sistema solicita uma nova busca</p>|
#### Casos de Teste

|**Identificador do Caso de Teste:**|CSUE2 - Buscar Aluno - Cenário 01|
| :- | :- |
|**Pré-condições:**|1\. Já ter certificado de que um aluno está cadastrado.<br>2\. O secretário deve estar na página inicial|
|**Ações do usuário:**|1\. Executar o teste com dados válidos:<br>- Inserir os dados do aluno<br>- Clicar no botão "Buscar"|
|**Pós-condições:**|1\. O sistema deve exibir a lista dos possíveis alunos|

|**Identificador do Caso de Teste:**|CSUE2 - Buscar Aluno - Cenário 02|
| :- | :- |
|**Pré-condições:**|1\. Buscar por um aluno inexistente|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir dados de um aluno não cadastrado</p><p>- Clicar no botão "Buscar"</p>|
|**Pós-condições:**|1\. Verificar se o sistema informa que o aluno não foi encontrado|
### 2\.3. CSUE3 - Atualizar Aluno
#### Tabela de Cenários

|**Cenários**|**Sequência de Fluxos**||
| :- | :-: | :-: |
|Cenário 01|Fluxo principal||
|Cenário 02|Fluxo principal|Fluxo alternativo 3.a|
|Cenário 03|Fluxo principal|Fluxo alternativo 6.a|
|Cenário 04|Fluxo principal|Fluxo alternativo 6.b|
#### Tabela de Decisão

|**Cenários**|**Cenário 01**|**Cenário 02**|**Cenário 03**|**Cenário 04**|
| :- | :- | :- | :- | :- |
|Dados do Aluno|Localizado e válido|Não localizado|Inválido|Faltando|
|Pós-condição|Acesso Atualizado|Procura o aluno com os dados conhecidos|<p>Erro: dados inválidos </p><p>Sistema solicita a correção</p>|Erro: faltando dados Sistema solicita o preenchimento dos dados obrigatórios|
#### Casos de Teste

|**Identificador do Caso de Teste:**|CSUE3 - Atualizar Aluno - Cenário 01|
| :- | :- |
|**Pré-condições:**|1\. Certificar que o aluno esteja cadastrado|
|**Ações do usuário:**|1\. Executar o teste:<br>&nbsp;&nbsp;&nbsp; - Inserir o N° de registro do aluno<br>&nbsp;&nbsp;&nbsp;- Atualizar com os novos dados do aluno<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Atualizar Dados”|
|**Pós-condições:**|1\. O sistema atualiza os dados do aluno|

|**Identificador do Caso de Teste:**|CSUE3 - Buscar Aluno - Cenário 02|
| :- | :- |
|**Pré-condições:**|1\. Certificar que o aluno esteja cadastrado|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Clicar no botão "Procurar Aluno"</p><p>- Inserir dados já conhecidos acerca do aluno</p><p>- Clicar no botão "Buscar"</p>|
|**Pós-condições:**|1\. O sistema exibe uma lista dos possíveis alunos à procura|

|**Identificador do Caso de Teste:**|CSUE3 - Atualizar Aluno - Cenário 03|
| :- | :- |
|**Pré-condições:**|Certificar que o aluno esteja cadastrado|
|**Ações do usuário:**|<p>1 Executar o teste:</p><p>- Inserir o N° de registro do aluno</p><p>- Inserir dados inválidos</p><p>- Clicar no botão "Atualizar Dados"</p>|
|**Pós-condições:**|O sistema alerta sobre o erro e solicita a correção dos dados inseridos|

|**Identificador do Caso de Teste:**|CSUE3 - Atualizar Aluno - Cenário 04|
| :- | :- |
|**Pré-condições:**|Certificar que o aluno esteja cadastrado|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir o N° de registro do aluno</p><p>- Não inserir os dados obrigatórios</p><p>- Clicar no botão "Atualizar Dados"</p>|
|**Pós-condições:**|1\. O sistema informa que os dados obrigatórios não foram fornecidos e solicitou o preenchimento dos mesmos|
### 2\.4. CSUE4 - Adicionar Professor
#### Tabela de Cenários

|**Cenários**|**Sequência de Fluxos**||
| :- | :-: | :-: |
|Cenário 01|Fluxo principal||
|Cenário 02|Fluxo principal|Fluxo alternativo 4.4.a|
|Cenário 03|Fluxo principal|Fluxo alternativo 7.a|
|Cenário 04|Fluxo principal|Fluxo alternativo 7.b|
#### Tabela de Decisão

|**Cenários**|**Cenário 01**|**Cenário 02**|**Cenário 03**|**Cenário 04**|
| :- | :- | :- | :- | :- |
|Dados do Professor|Encontrados e válidos|Não Encontrados|Inválido|Faltando|
|Pós-condição|Professor adicionado|Erro: professor não encontrado|<p>Erro: dados inválidos </p><p>Sistema solicita a correção</p>|<p>Erro: faltando dados </p><p>Sistema solicita o preenchimento dos dados obrigatórios</p>|
#### Casos de Teste

|**Identificador do Caso de Teste:**|CSUE4 - Adicionar Professor - Cenário 01|
| :- | :- |
|**Pré-condições:**|<p>1\. O professor deve solicitar o seu cadastro ao secretário</p><p>2\. O professor deve ser autorizado a ministrar aula pela Federação</p>|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- O secretário seleciona a opção “Cadastrar Professor ”</p><p>1\.1. Caso o sistema tenha o solicitante como aluno:</p><p>- O secretário seleciona a opção “Buscar Filiado”</p><p>- O secretário insere os dados do Professor </p><p>- O secretário seleciona o botão “Buscar”</p><p>- O secretário seleciona o Professor desejado</p><p>1\.2. Caso o sistema não tenha o professor cadastrado:</p><p>- o secretário adiciona os dados do solicitante</p><p>2\. O secretário seleciona as Entidades nas quais o professor irá ministrar</p><p>3\. O secretário aperta o botão “Confirmar Cadastro” </p>|
|**Pós-condições:**|1\.  O sistema deve informar que está registrado o novo professor|

|**Identificador do Caso de Teste:**|CSUE4 - Adicionar Professor - Cenário 02|
| :- | :- |
|**Pré-condições:**|1. O professor não deve estar cadastrado|
|**Ações do usuário:**|<p>2\. Executar o teste:</p><p>- Inserir os dados de um professor não cadastrado</p><p>- Clicar no botão "Buscar"</p><p></p>|
|**Pós-condições:**|1. O sistema deve informar que não foi encontrado nenhum resultado para a busca|

|**Identificador do Caso de Teste:**|CSUE4 - Adicionar Professor - Cenário 03|
| :- | :- |
|**Pré-condições:**|1. O professor deve estar cadastrado|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir o N° de registro do professor</p><p>- Inserir os dados inválidos</p><p>- Clicar no botão "Buscar"</p>|
|**Pós-condições:**|1. O sistema deve informar que foram inseridos dados inválidos e solicitar a correção dos mesmos|

|**Identificador do Caso de Teste:**|CSUE4 - Adicionar Professor - Cenário 04|
| :- | :- |
|**Pré-condições:**|1. O professor deve estar cadastrado|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir o N° de registro do professor</p><p>- Não inserir os dados obrigatórios</p><p>- Clicar no botão "Buscar ="</p>|
|**Pós-condições:**|1. O sistema deve informar que os dados obrigatórios não foram fornecidos e solicitar o preenchimento dos mesmos|
### 2\.5. CSUE5 - Buscar Professor
#### Tabela de Cenários

|**Cenários**|**Sequência de Fluxos**||
| :- | :-: | :-: |
|Cenário 01|Fluxo principal||
|Cenário 02|Fluxo principal|Fluxo alternativo 4.a|
#### Tabela de Decisão

|**Cenários**|**Cenário 01**|**Cenário 02**|
| :- | :- | :- |
|Dados do Professor|Encontrados|Não encontrados|
|Pós-condição|Exibe dados do professor|<p>Erro: Não foi encontrado nenhum professor </p><p>O sistema solicita uma nova busca</p>|
#### Casos de Teste

|**Identificador do Caso de Teste:**|CSUE5 - Buscar Professor - Cenário 01|
| :- | :- |
|**Pré-condições:**|1. O professor deve estar cadastrado|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir os dados de um professor</p><p>- Clicar no botão "Buscar"</p>|
|**Pós-condições:**|1. O sistema deve exibir a lista dos possíveis professores|

|**Identificador do Caso de Teste:**|CSUE5 - Buscar Professor - Cenário 02|
| :- | :- |
|**Pré-condições:**|1. O professor não pode estar cadastrado|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir os dados de um professor não cadastrado</p><p>- Clicar no botão "Buscar"</p>|
|**Pós-condições:**|1. O sistema deve informar que nenhum professor foi encontrado com os dados fornecidos|
### 2\.6. CSUE6 - Atualizar Professor
#### Tabela de Cenários

|**Cenários**|**Sequência de Fluxos**||
| :- | :-: | :-: |
|Cenário 01|Fluxo principal||
|Cenário 02|Fluxo principal|Fluxo alternativo 3.a|
|Cenário 03|Fluxo principal|Fluxo alternativo 6.a|
|Cenário 04|Fluxo principal|Fluxo alternativo 6.b|
#### Tabela de Decisão

|**Cenários**|**Cenário 01**|**Cenário 02**|**Cenário 03**|**Cenário 04**|
| :- | :- | :- | :- | :- |
|Dados do Professor|Localizado e válido|Não localizado|Inválido|Faltando|
|Pós-condição|Acesso Atualizado|Erro: professor não encontrado|<p>Erro: dados inválidos </p><p>Sistema solicita a correção</p>|<p>Erro: faltando dados </p><p>Sistema solicita o preenchimento dos dados obrigatórios</p>|
#### Casos de Teste

|**Identificador do Caso de Teste:**|CSUE6 - Atualizar Professor - Cenário 01|
| :- | :- |
|**Pré-condições:**|1. O professor deve estar cadastrado|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir o N° de registro do professor</p><p>- Atualizar com os novos dados do professor</p><p>`    `- Clicar no botão "Atualizar Dados"</p>|
|**Pós-condições:**|1. O sistema deve atualizar os dados do professor|

|**Identificador do Caso de Teste:**|CSUE6 - Atualizar Professor - Cenário 02|
| :- | :- |
|**Pré-condições:**|1. O professor deve estar cadastrado|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Clicar no botão "Procurar Professor"</p><p>- Inserir dados já conhecidos acerca do professor</p><p>- Clicar no botão "Buscar"</p>|
|**Pós-condições:**|1. O sistema deve exibir uma lista dos possíveis professores à procura|

|**Identificador do Caso de Teste:**|CSUE6 - Atualizar Professor - Cenário 03|
| :- | :- |
|**Pré-condições:**|1. O professor deve estar cadastrado|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir o N° de registro do professor</p><p>- Inserir dados inválidos</p><p>- Clicar no botão "Atualizar dados"</p><p>3\. Verificar se o sistema alerta sobre o erro e solicitou a correção dos dados inseridos</p>|
|**Pós-condições:**|1. O sistema deve alertar sobre o erro e solicitar a correção dos dados inseridos|

|**Identificador do Caso de Teste:**|CSUE6 - Atualizar Professor - Cenário 04|
| :- | :- |
|**Pré-condições:**|1. O professor deve estar cadastrado|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir o N° de registro do professor</p><p>- Não inserir os dados obrigatórios</p><p>- Clicar no botão "Atualizar Dados"</p>|
|**Pós-condições:**|1. O sistema deve informar que os dados obrigatórios não foram fornecidos e solicitar o preenchimento dos mesmos|
### 2\.7. CSUE7 - Adicionar Entidade
#### Tabela de Cenários

|**Cenários**|**Sequência de Fluxos**||
| :- | :-: | :-: |
|Cenário 01|Fluxo principal||
|Cenário 02|Fluxo principal|Fluxo alternativo 7.a|
|Cenário 03|Fluxo principal|Fluxo alternativo 7.b|
#### Tabela de Decisão

|**Cenários**|**Cenário 01**|**Cenário 02**|**Cenário 03**|
| :- | :- | :- | :- |
|Dados da Entidade|Válido|Inválido|Faltando|
|Pós-condição|Cadastrado|<p>Erro: dados inválidos </p><p>Sistema solicita a correção</p>|<p>Erro: faltando dados </p><p>Sistema solicita o preenchimento dos dados obrigatórios</p>|
#### Casos de Teste

|**Identificador do Caso de Teste:**|CSUE7 - Cadastro de Entidade - Cenário 1|
| :- | :- |
|**Pré-condições:**|1. A entidade não deve estar cadastrada|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir os dados válidos</p><p>- Clicar no botão "Confirmar cadastro"</p>|
|**Pós-condições:**|1. O sistema deve confirmar o cadastro da entidade|

|**Identificador do Caso de Teste:**|CSUE7 - Cadastro de Entidade - Cenário 2|
| :- | :- |
|**Pré-condições:**|1. A entidade não deve estar cadastrada|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir dados inválidos.</p><p>- Clicar no botão "Confirmar cadastro"</p><p>3\. Verificar se o sistema alerta sobre o erro e solicitou os dados válidos</p>|
|**Pós-condições:**|1. O sistema deve alertar sobre o erro e solicitar os dados válidos|

|**Identificador do Caso de Teste:**|CSUE7 - Cadastro de Entidade - Cenário 3|
| :- | :- |
|**Pré-condições:**|1. A entidade não deve estar cadastrada|
|**Ações do usuário:**|<p>1\. Executar o teste com dados obrigatórios da entidade incompletos:</p><p>- Inserir dados incompletos</p><p>- Clicar no botão "Confirmar cadastro"</p>|
|**Pós-condições:**|1. O sistema deve informar que os dados obrigatórios não foram fornecidos e solicitar o preenchimento dos mesmos|
### 2\.8. CSUE8 - Buscar Entidade
#### Tabela de Cenários

|**Cenários**|**Sequência de Fluxos**||
| :- | :-: | :-: |
|Cenário 01|Fluxo principal||
|Cenário 02|Fluxo principal|Fluxo alternativo 4.a|
#### Tabela de Decisão

|**Cenários**|**Cenário 01**|**Cenário 02**|
| :- | :- | :- |
|Dados da Entidade|Encontrados|Não encontrados|
|Pós-condição|Exibe dados da entidade|<p>Erro: Não foi encontrado nenhuma entidade </p><p>O sistema solicita uma nova busca</p>|
#### Casos de Teste

|**Identificador do Caso de Teste:**|CSUE8 - Busca de Entidade - Cenário 1|
| :- | :- |
|**Pré-condições:**|1. A entidade deve estar cadastrada|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir os dados de uma entidade</p><p>- Clicar no botão "Buscar"</p>|
|**Pós-condições:**|1. O sistema deve exibir uma lista das possíveis entidades|

|**Identificador do Caso de Teste:**|CSUE8 - Busca de Entidade - Cenário 2|
| :- | :- |
|**Pré-condições:**|1. A entidade não deve estar cadastrada|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir os dados de uma entidade não cadastrada</p><p>- Clicar no botão "Buscar"</p>|
|**Pós-condições:**|1. O sistema deve informar que nenhuma entidade foi encontrada com os dados fornecidos|
### 2\.9. CSUE9 - Atualizar Entidade
#### Tabela de Cenários

|**Cenários**|**Sequência de Fluxos**||
| :- | :-: | :-: |
|Cenário 01|Fluxo principal||
|Cenário 02|Fluxo principal|Fluxo alternativo 3.a|
|Cenário 03|Fluxo principal|Fluxo alternativo 6.a|
|Cenário 04|Fluxo principal|Fluxo alternativo 6.b|
#### Tabela de Decisão

|**Cenários**|**Cenário 01**|**Cenário 02**|**Cenário 03**|**Cenário 04**|
| :- | :- | :- | :- | :- |
|Dados da Entidade|Localizado e válido|Não localizado|Inválido|Faltando|
|Pós-condição|Acesso Atualizado|Erro: entidade não encontrada|<p>Erro: dados inválidos </p><p>Sistema solicita a correção</p>|<p>Erro: faltando dados </p><p>Sistema solicita o preenchimento dos dados obrigatórios</p>|
#### Casos de Teste

|**Identificador do Caso de Teste:**|CSUE09 - Atualizar Entidade - Cenário 1|
| :- | :- |
|**Pré-condições:**|1. A entidade já deve estar cadastrada|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir o N° de registro da entidade</p><p>- Atualizar com os novos dados da entidade</p><p>- Clicar no botão "Atualizar Dados"</p><p></p>|
|**Pós-condições:**|1. O sistema deve a atualizar os dados da entidade|

|**Identificador do Caso de Teste:**|CSUE09 - Atualizar Entidade - Cenário 2|
| :- | :- |
|**Pré-condições:**|1. A entidade já deve estar cadastrada|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Clicar no botão "Procurar Entidade"</p><p>- Inserir dados já conhecidos acerca da entidade</p><p>- Clicar no botão "Buscar"</p>|
|**Pós-condições:**|1. O sistema deve exibir uma lista das possíveis entidades à procura|

|**Identificador do Caso de Teste:**|CSUE09 - Atualizar Entidade - Cenário 3|
| :- | :- |
|**Pré-condições:**|1. A entidade já deve estar cadastrada|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir o N° de registro da entidade</p><p>- Inserir dados inválidos</p><p>- Clicar no botão "Atualizar Dados"</p>|
|**Pós-condições:**|1. O sistema deve informar que os dados estão inválidos e solicitar a correção dos dados inseridos|

|**Identificador do Caso de Teste:**|CSUE09 - Atualizar Entidade - Cenário 4|
| :- | :- |
|**Pré-condições:**|1. A entidade já deve estar cadastrada|
|**Ações do usuário:**|<p>1\. Executar o teste:</p><p>- Inserir o N° de registro da entidade</p><p>- Não inserir os dados obrigatórios</p><p>- Clicar no botão "Atualizar Dados"</p><p></p>|
|**Pós-condições:**|1. O sistema deve informar que os dados obrigatórios não foram fornecidos e solicitar o preenchimento dos mesmos|

