## 1. Especificação de Testes de Sistema

## 2. Teste de Casos de Uso

### 2.1. CSUE1 - Adicionar Aluno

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
| Pós-condição | Cadastrado | Erro: dados inválidos <br> Sistema solicita a correção | Erro: faltando dados <br> Sistema solicita o preenchimento dos dados obrigatórios |

#### Casos de Teste

| **Identificador do Caso de Teste:** | CSUE1 - Adicionar Aluno - Cenário 01  |
|:------------------------------------|:-------|
| **Pré-condições:**                  |        |
| **Ações do usuário:**               | 1. Certificar que o aluno não esteja previamente cadastrado<br>2. Executar o teste:<br> &nbsp;&nbsp;&nbsp;- Inserir os dados válidos<br> &nbsp;&nbsp;&nbsp;- Clicar no botão "Confirmar cadastro"<br>3. Verificar se a filiação do aluno foi confirmada e o número de filiado foi gerado |
| **Pós-condições:**                  |        |

| **Identificador do Caso de Teste:** | CSUE1 - Adicionar Aluno - Cenário 02  |
|:------------------------------------|:-------|
| **Pré-condições:**                  |        |
| **Ações do usuário:**               | 1. Certificar que o aluno não esteja previamente cadastrado<br>2. Executar o teste fornecendo dados inválidos do aluno:<br> &nbsp;&nbsp;&nbsp;- Inserir dados inválidos.<br> &nbsp;&nbsp;&nbsp;- Clicar no botão "Confirmar cadastro"<br>3. Verificar se o sistema alerta sobre o erro e solicitou os dados válidos |
| **Pós-condições:**                  |        |

| **Identificador do Caso de Teste:** | CSUE1 - Adicionar Aluno - Cenário 03 |
|:------------------------------------|:-------|
| **Pré-condições:**                  |        |
| **Ações do usuário:**               | 1. Certificar que o aluno não esteja previamente cadastrado<br>2. Executar o teste com dados obrigatórios do aluno incompletos:<br> &nbsp;&nbsp;&nbsp;- Inserir dados incompletos<br> &nbsp;&nbsp;&nbsp;- Clicar no botão "Confirmar cadastro"<br>3. Verificar se o sistema informou que os dados obrigatórios não foram fornecidos e solicitou o preenchimento dos mesmos |
| **Pós-condições:**                  |        |

### 2.2. CSUE2 - Buscar Alunos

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

| **Identificador do Caso de Teste:** | CSUE2 - Buscar Aluno - Cenário 01 |
|:------------------------------------|:-------|
| **Pré-condições:**                  |        |  
| **Ações do usuário:**               | 1. Certificar que o aluno esteja cadastrado<br>2. Executar o teste com dados válidos:<br> &nbsp;&nbsp;&nbsp;- Inserir os dados do aluno<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Buscar"<br>3. Verificar se o sistema exibiu a lista dos possíveis alunos |
| **Pós-condições:**                  |        |  

| **Identificador do Caso de Teste:** | CSUE2 - Buscar Aluno - Cenário 02 |
|:------------------------------------|:-------|
| **Pré-condições:**                  |        |
| **Ações do usuário:**               | 1. Buscar por um aluno inexistente<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir dados de um aluno não cadastrado<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Buscar"<br>3. Verificar se o sistema informa que o aluno não foi encontrado |
| **Pós-condições:**                  |        |


### 2.3. CSUE3 - Atualizar Aluno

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
| Pós-condição | Acesso Atualizado | Procura o aluno com os dados conhecidos | Erro: dados inválidos <br> Sistema solicita a correção | Erro: faltando dados <br> Sistema solicita o preenchimento dos dados obrigatórios |

#### Casos de Teste

| **Identificador do Caso de Teste:** | CSUE3 - Atualizar Aluno - Cenário 01 |
|:------------------------------------|:-------------------------------------|
| **Pré-condições:**                  | Nada                                |
| **Ações do usuário:**               | 1. Certificar que o aluno esteja cadastrado<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp; -Inserir o N° de registro do aluno<br>&nbsp;&nbsp;&nbsp;- Atualizar com os novos dados do aluno<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Atualizar Dados"<br>3. Verificar se o sistema atualizou os dados do aluno |
| **Pós-condições:**                  | Nada                                |

| **Identificador do Caso de Teste:** | CSUE3 - Buscar Aluno - Cenário 02 |
|:------------------------------------|:---------------------------------|
| **Pré-condições:**                  | Nada                            |
| **Ações do usuário:**               | 1. Certificar que o aluno esteja cadastrado<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Procurar Aluno"<br>&nbsp;&nbsp;&nbsp;- Inserir dados já conhecidos acerca do aluno<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Buscar"<br>3. Verificar se o sistema exibe uma lista dos possíveis alunos à procura |
| **Pós-condições:**                  | Nada                            |

| **Identificador do Caso de Teste:** | CSUE3 - Atualizar Aluno - Cenário 03 |
|:------------------------------------|:-------------------------------------|
| **Pré-condições:**                  | Nada                                |
| **Ações do usuário:**               | 1. Certificar que o aluno esteja cadastrado<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir o N° de registro do aluno<br>&nbsp;&nbsp;&nbsp;- Inserir dados inválidos<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Atualizar Dados"<br>3. Verificar se o sistema alerta sobre o erro e solicitou a correção dos dados inseridos |
| **Pós-condições:**                  | Nada                                |

| **Identificador do Caso de Teste:** | CSUE3 - Atualizar Aluno - Cenário 04 |
|:------------------------------------|:-------------------------------------|
| **Pré-condições:**                  | Nada                                |
| **Ações do usuário:**               | 1. Certificar que o aluno esteja cadastrado<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir o N° de registro do aluno<br>&nbsp;&nbsp;&nbsp;- Não inserir os dados obrigatórios<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Atualizar Dados"<br>3. Verificar se o sistema informou que os dados obrigatórios não foram fornecidos e solicitou o preenchimento dos mesmos |
| **Pós-condições:**                  | Nada                                |


### 2.4. CSUE4 - Adicionar Professor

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
| Pós-condição | Professor adicionado | Erro: professor não encontrado | Erro: dados inválidos <br> Sistema solicita a correção | Erro: faltando dados <br> Sistema solicita o preenchimento dos dados obrigatórios |

#### Casos de Teste

| **Identificador do Caso de Teste:** | CSUE4 - Atualizar Professor - Cenário 01 |
|:------------------------------------|:-----------------------------------------|
| **Pré-condições:**                  | Nada                                    |
| **Ações do usuário:**               | 1. Certificar que o professor esteja cadastrado<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir o N° de registro do professor<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Atualizar Dados"<br>3. Verificar se o sistema atualizou os dados do professor |
| **Pós-condições:**                  | Nada                                    |

| **Identificador do Caso de Teste:** | CSUE4 - Buscar Professor - Cenário 02 |
|:------------------------------------|:--------------------------------------|
| **Pré-condições:**                  | Nada                                 |
| **Ações do usuário:**               | 1. Cadastrar professor<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir os dados de um professor não cadastrado<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Buscar"<br>3. Verificar se o sistema informou que não foi encontrado nenhum resultado para a busca |
| **Pós-condições:**                  | Nada                                 |

| **Identificador do Caso de Teste:** | CSUE4 - Atualizar Professor - Cenário 03 |
|:------------------------------------|:-----------------------------------------|
| **Pré-condições:**                  | Nada                                    |
| **Ações do usuário:**               | 1. Certificar que o professor esteja cadastrado<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir o N° de registro do professor<br>&nbsp;&nbsp;&nbsp;- Inserir os dados inválidos<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Atualizar Dados"<br>3. Verificar se o sistema informou que foram inseridos dados inválidos e solicitou a correção dos mesmos |
| **Pós-condições:**                  | Nada                                    |

| **Identificador do Caso de Teste:** | CSUE4 - Atualizar Professor - Cenário 04 |
|:------------------------------------|:-----------------------------------------|
| **Pré-condições:**                  | Nada                                    |
| **Ações do usuário:**               | 1. Certificar que o professor esteja cadastrado<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir o N° de registro do professor<br>&nbsp;&nbsp;&nbsp;- Não inserir os dados obrigatórios<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Atualizar Dados"<br>3. Verificar se o sistema informou que os dados obrigatórios não foram fornecidos e solicitou o preenchimento dos mesmos |
| **Pós-condições:**                  | Nada                                    |


### 2.5. CSUE5 - Buscar Professor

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

| **Identificador do Caso de Teste:** | CSUE5 - Buscar Professor - Cenário 01 |
|:------------------------------------|:--------------------------------------|
| **Pré-condições:**                  | Nada                                 |
| **Ações do usuário:**               | 1. Certificar que o professor esteja cadastrado<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir os dados de um professor<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Buscar"<br>3. Verificar se o sistema exibiu a lista dos possíveis professores |
| **Pós-condições:**                  | Nada                                 |

| **Identificador do Caso de Teste:** | CSUE5 - Buscar Professor - Cenário 02 |
|:------------------------------------|:--------------------------------------|
| **Pré-condições:**                  | Nada                                 |
| **Ações do usuário:**               | 1. Buscar por um professor inexistente<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir os dados de um professor não cadastrado<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Buscar"<br>3. Verificar se o sistema informou que nenhum professor foi encontrado com os dados fornecidos |
| **Pós-condições:**                  | Nada                                 |


### 2.6. CSUE6 - Atualizar Professor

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
| Dados do Professor | Localizado e válido | Não localizado | Inválido | Faltando |
| Pós-condição | Acesso Atualizado | Erro: professor não encontrado | Erro: dados inválidos <br> Sistema solicita a correção | Erro: faltando dados <br> Sistema solicita o preenchimento dos dados obrigatórios |

#### Casos de Teste

| **Identificador do Caso de Teste:** | CSUE6 - Atualizar Professor - Cenário 01 |
|:------------------------------------|:----------------------------------------|
| **Pré-condições:**                  | Nada                                   |
| **Ações do usuário:**               | 1. Certificar que o professor esteja cadastrado<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir o N° de registro do professor<br>&nbsp;&nbsp;&nbsp;- Atualizar com os novos dados do professor<br>   &nbsp;&nbsp;&nbsp;- Clicar no botão "Atualizar Dados"<br>3. Verificar se o sistema atualizou os dados do professor |
| **Pós-condições:**                  | Nada                                   |

| **Identificador do Caso de Teste:** | CSUE6 - Atualizar Professor - Cenário 02 |
|:------------------------------------|:----------------------------------------|
| **Pré-condições:**                  | Nada                                   |
| **Ações do usuário:**               | 1. Certificar que o professor esteja cadastrado<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Procurar Professor"<br>&nbsp;&nbsp;&nbsp;- Inserir dados já conhecidos acerca do professor<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Buscar"<br>3. Verificar se o sistema exibe uma lista dos possíveis professores à procura |
| **Pós-condições:**                  | Nada                                   |

| **Identificador do Caso de Teste:** | CSUE6 - Atualizar Professor - Cenário 03 |
|:------------------------------------|:----------------------------------------|
| **Pré-condições:**                  | Nada                                   |
| **Ações do usuário:**               | 1. Certificar que o professor esteja cadastrado<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir o N° de registro do professor<br>&nbsp;&nbsp;&nbsp;- Inserir dados inválidos<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Atualizar dados"<br>3. Verificar se o sistema alerta sobre o erro e solicitou a correção dos dados inseridos |
| **Pós-condições:**                  | Nada                                   |

| **Identificador do Caso de Teste:** | CSUE6 - Atualizar Professor - Cenário 04 |
|:------------------------------------|:----------------------------------------|
| **Pré-condições:**                  | Nada                                   |
| **Ações do usuário:**               | 1. Certificar que o professor esteja cadastrado<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir o N° de registro do professor<br>&nbsp;&nbsp;&nbsp;- Não inserir os dados obrigatórios<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Atualizar Dados"<br>3. Verificar se o sistema informou que os dados obrigatórios não foram fornecidos e solicitou o preenchimento dos mesmos |
| **Pós-condições:**                  | Nada                                   |


### 2.7. CSUE7 - Adicionar Entidade

#### Tabela de Cenários

| **Cenários** | **Sequência de Fluxos**              |                       |            
|:-------------|:------------------------------------:|:---------------------:|
| Cenário 01   | Fluxo principal                      |                       |
| Cenário 02   | Fluxo principal                      | Fluxo alternativo 7.a |
| Cenário 03   | Fluxo principal                      | Fluxo alternativo 7.b |

#### Tabela de Decisão

| **Cenários** | **Cenário 01** | **Cenário 02** | **Cenário 03** |           
|:----------|:---------|:----------|:----------|
| Dados da Entidade | Válido | Inválido | Faltando |
| Pós-condição | Cadastrado | Erro: dados inválidos <br> Sistema solicita a correção | Erro: faltando dados <br> Sistema solicita o preenchimento dos dados obrigatórios |

#### Casos de Teste

| **Identificador do Caso de Teste:** | CSUE7 - Cadastro de Entidade - Cenário 1 |
|:------------------------------------|:----------------------------------------|
| **Pré-condições:**                  | Nada                                   |
| **Ações do usuário:**               | 1. Certificar que a entidade não esteja previamente cadastrada<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir os dados válidos<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Confirmar cadastro"<br>3. Verificar se o sistema confirmou o cadastro da entidade |
| **Pós-condições:**                  | Nada                                   |

| **Identificador do Caso de Teste:** | CSUE7 - Cadastro de Entidade - Cenário 2 |
|:------------------------------------|:----------------------------------------|
| **Pré-condições:**                  | Nada                                   |
| **Ações do usuário:**               | 1. Certificar que a entidade não esteja previamente cadastrada<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir dados inválidos.<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Confirmar cadastro"<br>3. Verificar se o sistema alerta sobre o erro e solicitou os dados válidos |
| **Pós-condições:**                  | Nada                                   |

| **Identificador do Caso de Teste:** | CSUE7 - Cadastro de Entidade - Cenário 3 |
|:------------------------------------|:----------------------------------------|
| **Pré-condições:**                  | Nada                                   |
| **Ações do usuário:**               | 1. Certificar que a entidade não esteja previamente cadastrada<br>2. Executar o teste com dados obrigatórios da entidade incompletos:<br>&nbsp;&nbsp;&nbsp;- Inserir dados incompletos<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Confirmar cadastro"<br>3. Verificar se o sistema informou que os dados obrigatórios não foram fornecidos e solicitou o preenchimento dos mesmos |
| **Pós-condições:**                  | Nada                                   |


### 2.8. CSUE8 - Buscar Entidade

#### Tabela de Cenários

| **Cenários** | **Sequência de Fluxos**              |                       |            
|:-------------|:------------------------------------:|:---------------------:|
| Cenário 01   | Fluxo principal                      |                       |
| Cenário 02   | Fluxo principal                      | Fluxo alternativo 4.a |

#### Tabela de Decisão

| **Cenários** | **Cenário 01** | **Cenário 02** |            
|:----------|:---------|:----------|
| Dados da Entidade | Encontrados | Não encontrados |
| Pós-condição | Exibe dados da entidade |Erro: Não foi encontrado nenhuma entidade <br> O sistema solicita uma nova busca |

#### Casos de Teste

| **Identificador do Caso de Teste:** | CSUE8 - Busca de Entidade - Cenário 1 |
|:------------------------------------|:-------------------------------------|
| **Pré-condições:**                  | Nada                                |
| **Ações do usuário:**               | 1. Certificar que a entidade esteja cadastrada<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir os dados de uma entidade<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Buscar"<br>3. Verificar se o sistema exibiu a lista das possíveis entidades |
| **Pós-condições:**                  | Nada                                |

| **Identificador do Caso de Teste:** | CSUE8 - Busca de Entidade - Cenário 2 |
|:------------------------------------|:-------------------------------------|
| **Pré-condições:**                  | Nada                                |
| **Ações do usuário:**               | 1. Buscar por uma entidade inexistente<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir os dados de uma entidade não cadastrada<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Buscar"<br>3. Verificar se o sistema informou que nenhuma entidade foi encontrada com os dados fornecidos |
| **Pós-condições:**                  | Nada                                |


### 2.9. CSUE9 - Atualizar Entidade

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
| Dados da Entidade | Localizado e válido | Não localizado | Inválido | Faltando |
| Pós-condição | Acesso Atualizado | Erro: entidade não encontrada | Erro: dados inválidos <br> Sistema solicita a correção | Erro: faltando dados <br> Sistema solicita o preenchimento dos dados obrigatórios |

#### Casos de Teste

| **Identificador do Caso de Teste:** | CSUE09 - Atualizar Entidade - Cenário 1 |
|:------------------------------------|:----------------------------------------|
| **Pré-condições:**                  | Nada                                   |
| **Ações do usuário:**               | 1. Certificar que a entidade esteja cadastrada<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir o N° de registro da entidade<br>&nbsp;&nbsp;&nbsp;- Atualizar com os novos dados da entidade<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Atualizar Dados"<br>3. Verificar se o sistema atualizou os dados da entidade |
| **Pós-condições:**                  | Nada                                   |

| **Identificador do Caso de Teste:** | CSUE09 - Atualizar Entidade - Cenário 2 |
|:------------------------------------|:----------------------------------------|
| **Pré-condições:**                  | Nada                                   |
| **Ações do usuário:**               | 1. Certificar que a entidade esteja cadastrada<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Procurar Entidade"<br>&nbsp;&nbsp;&nbsp;- Inserir dados já conhecidos acerca da entidade<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Buscar"<br>3. Verificar se o sistema exibe uma lista das possíveis entidades à procura |
| **Pós-condições:**                  | Nada                                   |

| **Identificador do Caso de Teste:** | CSUE09 - Atualizar Entidade - Cenário 3 |
|:------------------------------------|:----------------------------------------|
| **Pré-condições:**                  | Nada                                   |
| **Ações do usuário:**               | 1. Certificar que a entidade esteja cadastrada<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir o N° de registro da entidade<br>&nbsp;&nbsp;&nbsp;- Inserir dados inválidos<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Atualizar Dados"<br>3. Verificar se o sistema alerta sobre o erro e solicitou a correção dos dados inseridos |
| **Pós-condições:**                  | Nada                                   |

| **Identificador do Caso de Teste:** | CSUE09 - Atualizar Entidade - Cenário 4 |
|:------------------------------------|:----------------------------------------|
| **Pré-condições:**                  | Nada                                   |
| **Ações do usuário:**               | 1. Certificar que a entidade esteja cadastrada<br>2. Executar o teste:<br>&nbsp;&nbsp;&nbsp;- Inserir o N° de registro da entidade<br>&nbsp;&nbsp;&nbsp;- Não inserir os dados obrigatórios<br>&nbsp;&nbsp;&nbsp;- Clicar no botão "Atualizar Dados"<br>3. Verificar se o sistema informou que os dados obrigatórios não foram fornecidos e solicitou o preenchimento dos mesmos |
| **Pós-condições:**                  | Nada                                   |
