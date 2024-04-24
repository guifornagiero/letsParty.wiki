# Especificação de Casos de Uso

## UC-04 - Cancelar compra de ingresso
|Identificação | UC-04 - Cancelar compra de ingresso
-- | --
Função | Cancelar compra de ingresso
Atores | Cliente
Pré-condição | Ter um ingresso de evento comprado
Pós-condição | Adicionar os créditos (no valor do ingresso) na carteira de festas do cliente
Fluxo Principal | 1. O cliente solicita o cancelamento do seu ingresso<br>2. O cliente informa o motivo do cancelamento<br>3. O sistema valida se o cliente está nas dentro das diretrizes para cancelamento<br>4. O sistema solicita a confirmação do cancelamento para o cliente<br>5. O sistema informa que o ingresso foi cancelado<br>6. O sistema adiciona o valor do ingresso na carteira de créditos do cliente (Party Wallet)
Fluxo Alternativo | Não existe fluxo alternativo para cancelamento de ingresso
Fluxo de Exceção |3e1.1. O sistema verifica que o cliente não está dentro das diretrizes para cancelamento<br>3e1.2 O sistema informa ao cliente que ele não pode realizar o cancelamento do ingresso


## UC-07 - Cadastrar Conta da Balada
| Identificação     | UC-07 - Cadastrar Conta da Balada                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Função            | Permite que uma balada possa realizar o cadastro de uma conta no aplicativo para poder ter acesso ao aplicativo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Atores            | Balada                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Pré-condição      | Balada não estar cadastrada                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Pós-condição      | Armazenar os dados da balada, concedendo acesso ao aplicativo para o usuário cadastrado                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Fluxo Principal   | 1\. Balada seleciona a opção cadastrar no menu de opções<br>

2\. O aplicativo solicita os dados da balada (Nome, endereço, CNPJ, e-mail, telefone e senha)<br>

3\. A balada insere os dados solicitados<br>

4\. O aplicativo válida se as informações são válidas e as armazena no banco de dados<br>

4\. O aplicativo envia uma verificação para o endereço de e-mail cadastrado<br>

5\. A balada acessa o e-mail cadastrado e verifica o cadastro de sua conta no aplicativo<br>

6\. O aplicativo recebe a resposta da verificação e libera o acesso da balada ao aplicativo<br>                                                                                                                                                                                                                                                                                                          |
| Fluxo alternativo | Não há                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Fluxo de exceção  | 3e1.1 - A balada não insere todos os dados

3e1.2 - O aplicativo exibe uma mensagem informando que os dados estão incompletos

3e1.3 - Retorna ao passo 2 do Fluxo Principal

<br>

4e1.1 - A balada insere dados já cadastrados

4e1.2 - O aplicativo exibe uma mensagem informando que os dados já foram cadastrados em nome de outra balada e que, caso o cadastro não tenha sido realizado pela balada oficial, que a balada entre em contato com o sistema para maiores informações 

4e1.3 - Retorna ao passo 2 do Fluxo Principal

<br>

4e2.1 - A balada insere dados incorretos (Senha muito fraca, endereço de email incorreto, etc)

4e2.2 - O aplicativo informa quais campos estão inválidos e solicita a correção dos dados ao usuário

4e2.3 - O usuário corrige os dados apontados pelo aplicativo

4e4.4 - Retorna para o passo 4 do Fluxo Principal |