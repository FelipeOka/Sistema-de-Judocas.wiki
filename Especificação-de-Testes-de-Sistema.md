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
| Pós-condição | Cadastrado | Erro: dados inválidos <br> Solicitar correção | Erro: faltando dados <br> Solicitar preenchimento dos campos obrigatórios |

#### Casos de Teste

| **Identificador do Caso de Teste:** |        |
|:---------|:---------|
| Pré-condições: |  |
| Ações do usuário: |  |
| Pós-condições: |  |


##### Cenário 1
1. Certificar que o aluno não esteja previamente cadastrado.
2. Realizar o teste fornecendo dados válidos do aluno:
   - Verificar se os campos estão vazios.
   - Inserir os dados.
   - Clicar no botão "Confirmar cadastro".
3. Validar se a filiação do aluno foi confirmada e o número de filiado foi gerado.

##### Cenário 2
1. Certificar que o aluno não esteja previamente cadastrado.
2. Realizar o teste fornecendo dados inválidos do aluno:
   - Verificar se os campos estão vazios.
   - Inserir dados inválidos.
   - Clicar no botão "Confirmar cadastro".
3. Validar se foi exibida uma mensagem de erro solicitando dados válidos.

##### Cenário 3
1. Certificar que o aluno não esteja previamente cadastrado.
2. Realizar o teste com dados obrigatórios do aluno incompletos:
   - Verificar se os campos estão vazios.
   - Inserir dados incompletos.
   - Clicar no botão "Confirmar cadastro".
3. Validar se foi exibida uma mensagem de erro solicitando o preenchimento completo dos dados obrigatórios.

