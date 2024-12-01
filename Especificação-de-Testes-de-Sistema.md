## 1. Especificação de Testes de Sistema

## 2. Teste de Casos de Uso

### 2.1. CSU | E1 - Adicionar Aluno

#### Tabela de Cenários

| **Cenários** | **Sequência de Fluxos**              |                       |            
|:-------------|:------------------------------------:|:---------------------:|
| Cenário 01   | Fluxo principal                      |                       |
| Cenário 02   | Fluxo principal                      | Fluxo alternativo 6.a |
| Cenário 03   | Fluxo principal                      | Fluxo alternativo 6.b |

#### Tabela de Decisão

| **Cenários** | **Cenário 01** | **Cenário 02** | **Cenário 03** |           
|:----------|:---------|:----------|:----------|
| Dados do Aluno | Válido | Inválido | Faltando |
| Pós-condição | Cadastrado | Erro: dados inválidos <br> Sistema solicita a correção | Erro: faltando dados <br> Sistema solicita o preenchimento dos campos obrigatórios |

#### Casos de Teste

| **Identificador do Caso de Teste:** |        |
|:---------|:---------|
| Pré-condições: |  |
| Ações do usuário: |  |
| Pós-condições: |  |


##### Cenário 1
1. Certificar que o aluno não esteja previamente cadastrado
2. Realizar o teste fornecendo dados válidos do aluno:
   1. Verificar se os campos estão vazios
   2. Inserir os dados
   3. Clicar no botão "Confirmar cadastro"
3. Validar se a filiação do aluno foi confirmada e o número de filiado foi gerado

##### Cenário 2
1. Certificar que o aluno não esteja previamente cadastrado
2. Realizar o teste fornecendo dados inválidos do aluno:
   1. Verificar se os campos estão vazios
   2. Inserir dados inválidos.
   3. Clicar no botão "Confirmar cadastro"
3. Validar se foi exibida uma mensagem de erro solicitando dados válidos

##### Cenário 3
1. Certificar que o aluno não esteja previamente cadastrado.
2. Realizar o teste com dados obrigatórios do aluno incompletos:
   1. Verificar se os campos estão vazios
   2. Inserir dados incompletos.
   3. Clicar no botão "Confirmar cadastro"
3. Validar se foi exibida uma mensagem de erro solicitando o preenchimento completo dos dados obrigatórios

### 2.2. CSU | E2 - Buscar Alunos

#### Tabela de Cenários

| **Cenários** | **Sequência de Fluxos**              |                       |            
|:-------------|:------------------------------------:|:---------------------:|
| Cenário 01   | Fluxo principal                      |                       |
| Cenário 02   | Fluxo principal                      | Fluxo alternativo 4.a |


#### Tabela de Decisão

| **Cenários** | **Cenário 01** | **Cenário 02** |            
|:----------|:---------|:----------|
| Dados do Aluno | Encontrados | Não encontrados |
| Pós-condição | Exibe dados do aluno |Erro: Não foi encontrado nenhum aluno <br> O sistema solicita uma nova busca |

#### Casos de Teste

| **Identificador do Caso de Teste:** |        |
|:---------|:---------|
| Pré-condições: |  |
| Ações do usuário: |  |
| Pós-condições: |  |


#### Cenário 01

1. Confirmar que o aluno esteja cadastrado
2. Executar o teste com dados válidos:
   1. Inserir os dados do aluno
   2. Clicar no botão "Buscar"
3. Verificar se o sistema exibiu a lista dos possíveis alunos

#### Cenário 02
1. Buscar por um aluno inexistente
2. Executar o teste: 
   1. Inserir dados de um aluno não cadastrado
   2. Clicar no botão "Buscar"
3. Verificar se o sistema informa que o aluno não foi encontrado


### 2.3. CSU | E3 - Atualizar Aluno

#### Tabela de Cenários

| **Cenários** | **Sequência de Fluxos**              |                       |            
|:-------------|:------------------------------------:|:---------------------:|
| Cenário 01   | Fluxo principal                      |                       |
| Cenário 02   | Fluxo principal                      | Fluxo alternativo 3.a |
| Cenário 03   | Fluxo principal                      | Fluxo alternativo 6.a |
| Cenário 04   | Fluxo principal                      | Fluxo alternativo 6.b |


#### Tabela de Decisão

| **Cenários** | **Cenário 01** | **Cenário 02** | **Cenário 03** | **Cenário 04** |      
|:----------|:---------|:----------|:----------|:----------|
| Dados do Aluno | Localizado e válido | Não localizado | Inválido | Faltando |
| Pós-condição | Acesso Atualizado | Procura o aluno com os dados conhecidos| Erro: dados inválidos <br> Sistema solicita a correção | Erro: faltando dados <br> Sistema solicita o preenchimento dos campos obrigatórios |

#### Casos de Teste

| **Identificador do Caso de Teste:** |        |
|:---------|:---------|
| Pré-condições: |  |
| Ações do usuário: |  |
| Pós-condições: |  |


#### Cenário 01

1. Confirmar que o aluno esteja cadastrado
2. Executar o teste: 
   1. Inserir o N° de registro
   2. Clicar no botão "Buscar"
   3. Atualizar com os novos dados do aluno
   4. Clicar no botão "Atualizar Dados"
3. Verificar se o sistema atualizou os dados do aluno

#### Cenário 02

1. Confirmar que o aluno esteja cadastrado
2. Executar o teste: 
   1. Clicar no botão "Procurar Aluno"
   2. Inserir dados já conhecidos acerca do aluno
   3. Clicar no botão "Buscar"
3. Verificar se o sistema exibe uma lista dos possíveis alunos à procura

#### Cenário 03 

1. Confirmar que o aluno esteja cadastrado
2. Executar o teste: 
   1. Inserir dados inválidos
   2. Clicar no botão "Atualizar dados"
3. Verificar se o sistema alerta sobre o erro e solicita a correção dos dados inseridos

#### Cenário 04

1. Confirmar que o aluno esteja cadastrado
2. Executar o teste:
   1. Inserir número de registro do aluno
   2. Não inserir os dados obrigatórios
   3. Clicar no botão "Atualizar Dados"
3. Verificar se o sistema alerta sobre o erro e solicita os dados obrigatórios


### 2.4. CSU | E4 - Adicionar Professor

#### Tabela de Cenários

| **Cenários** | **Sequência de Fluxos**              |                       |            
|:-------------|:------------------------------------:|:---------------------:|
| Cenário 01   | Fluxo principal                      |                       |
| Cenário 02   | Fluxo principal                      | Fluxo alternativo 4.4.a |
| Cenário 03   | Fluxo principal                      | Fluxo alternativo 7.a |
| Cenário 04   | Fluxo principal                      | Fluxo alternativo 7.b |

#### Tabela de Decisão

| **Cenários** | **Cenário 01** | **Cenário 02** | **Cenário 03** | **Cenário 04** |      
|:-------------|:---------------|:---------------|:---------------|:---------------|
| Dados do Professor | Encontrados e válidos | Não Encontrados | Inválido | Faltando |
| Pós-condição | Professor adicionado | Erro: professor não encontrado | Erro: dados inválidos <br> Sistema solicita a correção | Erro: faltando dados <br> Sistema solicita o preenchimento dos campos obrigatórios |

#### Casos de Teste

| **Identificador do Caso de Teste:** |        |
|:---------|:---------|
| Pré-condições: |  |
| Ações do usuário: |  |
| Pós-condições: |  |


#### Cenário 1

1. Confirmar que o professor esteja cadastrado
2. Executar o teste:
   1. Inserir o N° de registro do professor
   2. Clicar no botão "Atualizar Dados"
3. Verificar se o sistema atualizou os dados do professor

#### Cenário 2

1. Cadastrar professor
2. Executar o teste:
   1. Inserir os dados de um professor não cadastrado
   2. Clicar no botão "Buscar"
3. Verificar se o sistema informou que não foi encontrado nenhum resultado para a busca

#### Cenário 3

1. Confirmar que o professor esteja cadastrado
2. Executar o teste:
   1. Inserir o N° de registro do professor
   2. Inserir os dados inválidos
   3. Clicar no botão "Atualizar Dados"
3. Verificar se o sistema informou que foram inseridos dados inválidos e solicitou a correção dos mesmos

#### Cenário 4

1. Confirmar que o professor esteja cadastrado
2. Executar o teste:
   1. Inserir N° de registro do professor
   2. Não inserir os dados obrigatórios
   3. Clicar no botão "Atualizar Dados"
3. Verificar se o sistema informou que os dados obrigatórios não foram fornecidos e solicitou a correção dos mesmos

### 2.5. CSU | E5 - Buscar Professor

#### Tabela de Cenários

| **Cenários** | **Sequência de Fluxos**              |                       |            
|:-------------|:------------------------------------:|:---------------------:|
| Cenário 01   | Fluxo principal                      |                       |
| Cenário 02   | Fluxo principal                      | Fluxo alternativo 4.a |

#### Tabela de Decisão

| **Cenários** | **Cenário 01** | **Cenário 02** |            
|:----------|:---------|:----------|
| Dados do Professor | Encontrados | Não encontrados |
| Pós-condição | Exibe dados do professor |Erro: Não foi encontrado nenhum professor <br> O sistema solicita uma nova busca |

#### Casos de Teste

| **Identificador do Caso de Teste:** |        |
|:---------|:---------|
| Pré-condições: |  |
| Ações do usuário: |  |
| Pós-condições: |  |

#### Cenário 01 

1. Confirmar que o professor esteja cadastrado
2. Executar o teste:
   1. Inserir os dados de um professor
   2. Clicar no botão "Buscar"
3. Verificar se o sistema exibiu a lista dos possíveis professores

#### Cenário 02

1. Buscar por um professor inexistente
2. Executar o teste:
   1. Inserir os dados de um professor não cadastrado
   2. Clicar no botão "Buscar"
3. Verificar se o sistema informou que nenhum professor foi encontrado com os dados fornecidos

