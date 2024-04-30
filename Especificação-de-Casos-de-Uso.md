# Especificação de Casos de Uso

## UC-01 - Cadastrar conta do cliente

Identificação | UC01 - Cadastrar conta do cliente
-- | --
Função | Possibilitar que o cliente se cadastre no aplicativo
Pré-condição | Não possuir um cadastro e ser maior de idade
Pós-condição | Disponibilizar a funcionalidade de compra de ingressos e aquisição de planos
Fluxo principal | 1. O Cliente solicita o cadastro no aplicativo<br> 2. O Sistema requisita os dados do cliente<br> 3. O Cliente fornece os dados solicitados no formulário (nome, CPF, senha e email ou telefone)<br> 4. O sistema valida os dados do usuário<br> 5. O sistema envia um código de confirmação para o usuário<br> 6. O Cliente insere o código recebido<br> 7. O sistema verifica a autorizaçãoO sistema armazena os dados da conta e o cliente é redirecionado para a tela inicial
Fluxo alternativo | 1a1.1 Cliente escolhe a opção de se cadastrar utilizando conta do Google, Facebook ou Apple<br>1a1.2 O sistema apresenta uma tela do serviço escolhido, para que o cliente escolha a sua conta<br>1a1.3 O sistema cadastra os dados do usuário e o cliente é redirecionado para a tela inicial
Fluxo de exceção | 3e1.1 O cliente não preenche todos os dados obrigatórios.<br>3e1.2 O sistema informa que os dados estão incorretamente preenchidos<br>3e1.3 Retorna ao passo 2 do Fluxo Principal<br>4e1.1. O cliente preenche os dados incorretamente<br>4e1.2  O sistema informa que os dados são inválidos<br>4e1.3. O Cliente corrige os dados<br>4e1.4. Retorna ao passo 4 do Fluxo Principal<br>4e2.1 O cliente insere dados já cadastrados<br>4e1.2 - O aplicativo exibe uma mensagem informando que o CPF informado já está cadastrado em outra conta e caso o cadastro não tenha sido realizado pelo cliente, entrar em contato para fazer uma reclamação<br>4e1.3 Retorna ao passo 2 do Fluxo Principal

## UC-02 - Logar no aplicativo como cliente
Identificação | UC02 - Logar no aplicativo como cliente
-- | --
Função | Conceder acesso a conta do cliente
Pré-condição | Possuir uma conta cadastrada no sistema
Pós-condição | Disponibilizar a funcionalidade de compra de ingressos e aquisição de planos
Fluxo principal | 1. O cliente acessa a página de login<br> 2. O Sistema requisita os dados do cliente<br> 3. O cliente informa o nome de usuário e senha<br> 4. O sistema verifica as informações fornecidas, concede acesso a conta e redireciona para a página principal
Fluxo alternativo | 1a1.1 Cliente escolhe a opção de logar utilizando conta do Google, Facebook ou Apple<br>1a1.2 O sistema apresenta uma tela do serviço escolhido, para que o cliente escolha a sua conta<br>1a1.3 O sistema concedo acesso a conta e redireciona para a página principal
Fluxo de exceção | 4e1.1 O sistema informa que o email ou senha está incorreto<br>4e1.2 O cliente corrige os dados4e1.3 Retorna ao passo 4 do Fluxo Principal

## UC-03 - Comprar ingresso
Identificação | UC03 - Comprar ingresso
-- | --
Função | Comprar ingresso para uma festa
Pré-condição | Estar logado
Pós-condição | Disponibilizar o ingresso para o cliente na aba Perfil > Meus ingressos
Fluxo principal | 1. O cliente seleciona a página de uma festa<br> 2. O sistema exibe os ingressos disponíveis<br> 3. O cliente seleciona o tipo e quantidade de ingressos<br> 4. O cliente prossegue para a página de combos<br> 5. O sistema exibe os combos disponíveis<br> 6. O cliente opcionalmente seleciona os combos assim como a quantidade<br> 7. O sistema mostra o preço final do pedido<br> 8. O cliente confirma a compra<br> 9. O sistema solicita informações para o pagamento (Número do cartão, Validade, CVV, Titular)<br> 10. O cliente insere os dados solicitados<br> 11. O sistema valida o pagamento<br> 12. exibe uma mensagem que a compra foi bem sucedida e disponibiliza o ingresso para o cliente
Fluxo alternativo | Não há
Fluxo de exceção | 11e1.1 O sistema avisa ao usuário que não foi possível concluir a compra11e1.1 O sistema retorna para a etapa 9 do Fluxo Principal11e.1.2 O cliente corrige os dados do cartão

</div></b><!--EndFragment-->
</body>
</html>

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

## UC-05 - Avaliar balada/evento
|Identificação | UC-05 - Avaliar balada/evento
-- | --
Função | Avaliar balada/evento
Atores | Cliente
Pré-condição | 1. O cliente ter um ingresso comprado para um evento<br>2.O cliente ter utilizado o QR Code do ingresso<br>3.A balada/evento ter acabado
Pós-condição | A balada terá sua nota alterada após cálculo de média de notas
Fluxo Principal | 4.O sistema verifica se a balada acabou<br>5.O sistema verifica se o cliente utilizou o QR Code de seu ingresso<br>6.O sistema envia uma notificação solicitando a avaliação do evento<br>7.O cliente avalia a nota da balada<br>8.O sistema calcula a nova nota da balada baseado na média de notas<br>9.O sistema informa ao cliente que a nota foi processada
Fluxo Alternativo | 6a1.1. O cliente opta por não avaliar a balada<br>6a1.2 O sistema agradece a participação
Fluxo de Exceção | 8e1.1 O sistema informa que a nota dada não foi processada<br>8e1.2 O sistema agradece a participação

## UC-06 - Adquirir plano
|Identificação | UC-06 - Adquirir plano
-- | --
Função | Adquirir plano
Atores | Cliente
Pré-condição | 1. O cliente deve possuir um cadastro no aplicativo<br>2. O cliente deve estar logado no aplicativo
Pós-condição | O cliente possui acesso aos benefícios do plano
Fluxo Principal | 3. O cliente acessa a aba de planos<br>4. O sistema verifica se o cliente possui algum plano ativo em sua conta<br>5. O cliente seleciona o plano escolhido<br>6. O cliente cadastra as informações de pagamento (cartão de crédito, CPF, data de nascimento)<br>7. O sistema processa o pagamento<br>8. O sistema ativa os benefícios na conta do usuário
Fluxo Alternativo | 4a1.1 O sistema informa que o cliente já possui um plano ativo<br>4a1.2 O sistema exibe os planos para upgrade 
Fluxo de Exceção | 7e1.1 O sistema verifica que os dados do cartão de crédito estão incorretos<br>7e1.2 O sistema informa que o processamento do pagamento falhou

## UC-07 - Cadastrar Conta da Balada
|Identificação | UC-07 - Cadastrar conta da balada
-- | --
Função | Permite que uma balada possa realizar o cadastro de uma conta no aplicativo para poder ter acesso ao aplicativo
Atores | Balada
Pré-condição | Balada não estar cadastrada
Pós-condição | Armazenar os dados da balada, concedendo acesso ao aplicativo para o usuário cadastrado
Fluxo Principal | 1. Balada seleciona a opção cadastrar no menu de opções<br>2. O aplicativo solicita os dados da balada (Nome, endereço, CNPJ, e-mail, telefone e senha)<br>3. A balada insere os dados solicitados<br>4. O aplicativo válida se as informações são válidas e as armazena no banco de dados<br>5. O aplicativo envia uma verificação para o endereço de e-mail cadastrado<br>6. A balada acessa o e-mail cadastrado e verifica o cadastro de sua conta no aplicativo<br>7. O aplicativo recebe a resposta da verificação e libera o acesso da balada ao aplicativo
Fluxo Alternativo | Não há
Fluxo de Exceção |3e1.1 - A balada não insere todos os dados<br>3e1.2 - O aplicativo exibe uma mensagem informando que os dados estão incompletos<br>3e1.3 - Retorna ao passo 2 do Fluxo Principal<br><br>4e1.1 - A balada insere dados já cadastrados<br>4e1.2 - O aplicativo exibe uma mensagem informando que os dados já foram cadastrados em nome de outra balada e que, caso o cadastro não tenha sido realizado pela balada oficial, que a balada entre em contato com o sistema para maiores informações <br>4e1.3 - Retorna ao passo 2 do Fluxo Principal<br><br>4e2.1 - A balada insere dados incorretos (Senha muito fraca, endereço de email incorreto, etc)<br>4e2.2 - O aplicativo informa quais campos estão inválidos e solicita a correção dos dados ao usuário<br>4e2.3 - O usuário corrige os dados apontados pelo aplicativo<br>4e4.4 - Retorna para o passo 4 do Fluxo Principal

## UC-08 - Logar no Aplicativo como balada
|Identificação | UC-08 - Logar no Aplicativo como balada
-- | --
Função | Permite que uma balada possa realizar o login da sua conta no aplicativo e ter acesso ao app
Atores | Balada
Pré-condição | Balada não estar logada
Pós-condição | Armazenar os dados da balada, concedendo acesso ao aplicativo para o usuário logado
Fluxo Principal |1. Balada seleciona a opção login no menu de opções<br>2. O aplicativo solicita os dados da balada (CNPJ e senha)<br>3. A balada insere os dados solicitados<br>4. O aplicativo válida se as informações são válidas e as verifica<br>5. O aplicativo libera o acesso da balada ao aplicativo
Fluxo Alternativo | Não há
Fluxo de Exceção |3e1.1 - A balada não insere todos os dados<br>3e1.2 - O aplicativo exibe uma mensagem informando que os dados estão incompletos<br><br>3e1.3 - Retorna ao passo 2 do Fluxo Principal<br>4e1.1 - A balada insere dados incorretos (Senha errada, endereço de email incorreto, etc)<br>4e1.2 - O aplicativo informa quais campos estão inválidos e solicita a correção dos dados ao usuário<br>4e1.3 - O usuário corrige os dados apontados pelo aplicativo<br>4e4.4 - Retorna para o passo 4 do Fluxo Principal

## UC-09 - Cadastrar balada
Identificação | UC-09 Cadastrar balada
-- | --
Função | Cadastrar uma festa
Atores | Balada
Pré-condição | Festa ainda não cadastrada<br>Balada logada
Pós-condição | Armazena os dados da festa no banco de dados e disponibiliza a festa na homepage para que os clientes visualizem e comprem os ingressos
Fluxo Principal | 1. A balada seleciona botão “Minhas Festas” na tela principal e, na tela de listagem de festas, seleciona o botão “+”<br>2. O aplicativo solicita as informações necessárias para o cadastro da festa (nome da festa, data, horário, tipos de ingresso, etc)<br>3. O aplicativo valida as informações inseridas pela balada<br>4. O aplicativo insere os dados da festa no banco de dados<br>5. O aplicativo disponibiliza a festa para os clientes na aba “Início”
Fluxo alternativo | Não existe
Fluxo de exceção | 3e1.1 - A balada insere dados de uma festa já cadastrada<br>3e1.2 - O aplicativo informa que a festa já está cadastrada<br>3 1.3 - Retorna para o passo 2 do Fluxo Principal<br><br>3e2.1 - A balada insere dados repetidos (tipos de ingressos iguais, etc)<br>3e2.2 - O aplicativo informa que os dados estão repetidos<br>3e2.3 - Retorna para o passo 2 do Fluxo Principal

## UC-10 Cadastrar combo
Identificação | UC-10 Cadastrar combo
-- | --
Função | Cadastrar um combo específico de uma festa
Atores | Balada
Pré-condição | Festa em processo de cadastro ou festa já cadastrada
Pós-condição | Armazena os dados do combo no banco de dados, linkando com a festa na qual foi cadastrado e disponibiliza o combo na página da festa
Fluxo Principal | 1. No momento do cadastro de uma festa, o aplicativo solicita os dados para cadastro dos combos específicos para esta festa<br>2. A balada insere os dados solicitados (nome do combo, itens, valor)<br>3. O aplicativo valida as informações inseridas pela balada<br>4. O aplicativo insere os dados do combo no banco de dados, linkando com a festa na qual foi cadastrado e, após a finalização do cadastro da festa, disponibiliza o combo na página da festa
Fluxo alternativo | 1a1.1 - Após o cadastro de uma festa, a balada pode inserir combos específicos para a festa clicando na seção “Pacotes” na tela da festa<br>1a1.2 - Retorna para o passo 2 do Fluxo Principal
Fluxo de exceção | 3e1.1 - A balada insere dados de um combo já cadastrado<br>3e1.2 - O aplicativo informa que a festa já está cadastrada<br>3e1.3 - Retorna para o passo 2 do Fluxo Principal<br><br>4e1.1 - A balada insere um combo, porém a festa não é efetivamente cadastrada (cadastro cancelado)<br>4e1.2 - O aplicativo informa que todas as informações dos combos cadastrados serão canceladas<br>4e1.3 - Retorna para o passo 1 do Fluxo Principal

## UC-11 - Cancelar balada

|Identificação | UC-11 Cancelar balada
-- | --
Função | Cancelar uma festa cadastrada
Atores | Balada
Pré-condição | Festa cadastrada
Pós-condição | Deleta a festa escolhida do banco de dados e remove a visualização da festa no aplicativo dos clientes
Fluxo Principal | 1. A balada entra na página da festa e seleciona o botão “Cancelar” <br> 2. O aplicativo exibe uma mensagem pedindo a confirmação da exclusão <br> 3. A balada seleciona o botão “Confirmar” <br> 4. O aplicativo processa a solicitação, excluíndo a festa do banco de dados e removendo a festa da visualização dos clientes <br> 5. O aplicativo informa que a exclusão foi efetuada com sucesso <br> 6. A balada seleciona o botão “Voltar” e retorna para a tela de listagem das festas cadastradas
Fluxo alternativo | 2e1.1 - A balada seleciona o botão “Cancelar solicitação” <br> 2e1.2 - O sistema cancela a solicitação e retorna para a tela de detalhes da festa
Fluxo de exceção | Não existe|
