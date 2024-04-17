# Requisitos Funcionais

### Cadastro de Usuário:
**RF01:** O sistema deve exibir a tela de cadastro para o usuário, solicitando os campos de nome, sobrenome, data de nascimento, CPF, e-mail e senha.
<br>**RF02:** O sistema deve validar os dados de cadastro do usuário. Caso o usuário já esteja cadastrado ou seja menor de 18 anos, o sistema deve exibir uma mensagem informativa ao usuário.
<br>**RF03:** O sistema deve solicitar a permissão para utilizar a localização do celular do usuário.
<br>**RF04:** O sistema deve redirecionar o usuário para a tela de perfil, recomendando baladas próximas de sua localização atual.
<br>**RF05:** O sistema deve permitir ao usuário alterar seus dados básicos de perfil, como avatar e senha.

### Login de Usuário:
**RF06:** O sistema deve exibir a tela de login para o usuário.
<br>**RF07:** O sistema deve validar os dados de login (Email e senha) fornecidos pelo usuário.
<br>**RF08:** O sistema deve redirecionar o usuário para a tela inicial caso os dados do login estejam válidos e corretos. Caso contrário, o sistema deve informar ao usuário que os dados de login não estão consistentes.
<br>**RF09:** O sistema deve permitir que o usuário consiga redefinir a senha.
<br>**RF10:** O sistema deve enviar um código de confirmação para o usuário ao ser solicitado uma redefinição de senha.
<br>**RF11:** O sistema deve validar se o código inserido é válido e, caso seja válido, permitir que o usuário digite a nova senha e a confirme.

### Avaliação: 
**RF12:** O sistema deve solicitar a avaliação da balada após o término do evento.
<br>**RF13:** O sistema deve permitir que o usuário avalie a balada.
<br>**RF14:** O sistema deve exibir ao usuário, após a realização da avaliação, se a avaliação foi bem-sucedida.
<br>**RF15:** O sistema deve exibir a nova nota da balada no seu perfil, calculada pela soma de todas as notas dividido pela quantidade de avaliações feitas.

### Cadastro de Evento:
**RF16:** O sistema deve listar os eventos já criados anteriormente pela balada.
<br>**RF17:** O sistema deve permitir a criação de um novo evento, solicitando os dados de nome do evento, data, horário, tipo de ingresso, pacotes e valores.
<br>**RF18:** O sistema deve validar os dados fornecidos pelo usuário empresarial.
<br>**RF19:** O sistema deve confirmar a criação do novo evento, redirecionando o usuário empresarial para a tela de perfil deste evento cadastrado.
<br>**RF20:** O sistema deve exibir o novo evento para os usuários na tela inicial.

### Cancelamento na visão do usuário:
**RF21:** O sistema deve permitir ao usuário cancelar sua participação no evento comprado através da tela de detalhes da compra.
<br>**RF22:** O sistema deve solicitar o motivo do cancelamento do ingresso dentre as seguintes opções: arrependimento, compra errada, itens errados, outro.
<br>**RF23:** O sistema deve processar o motivo do cancelamento e verificar se o usuário está de acordo com as diretrizes de cancelamento.
<br>**RF24:** O sistema deve retornar para uma tela de erro no processamento caso o usuário não esteja de acordo com as diretrizes.
<br>**RF25:** O sistema deve solicitar uma segunda confirmação para o usuário caso o processamento do motivo de cancelamento tenha ocorrido conforme as diretrizes.
<br>**RF26:** O sistema deve processar o cancelamento do ingresso do usuário, adicionando saldo em sua carteira de créditos letsParty.
<br>**RF27:** O sistema deve confirmar o cancelamento do ingresso do usuário e encaminhá-lo para a tela de carteira.

### Cancelamento na visão da empresa:
**RF28:** O sistema deve permitir que a balada cancele uma de suas festas através do painel de detalhes do evento.
<br>**RF29:** O sistema deve solicitar o motivo do cancelamento, entre as opções: Problemas Estruturais, Falta de Produtos, Mal Tempo, Outros.
<br>**RF30:** O sistema deve exibir uma tela de confirmação do cancelamento, podendo confirmar ou cancelar a solicitação.
<br>**RF31:** O sistema deve exibir uma tela informando que a solicitação está sendo processada até que a mesma seja aceita.
<br>**RF32:** O sistema deve exibir uma tela informando do sucesso no cancelamento e de que os clientes foram notificados.

### Fluxo de compra:
**RF33:** O sistema deve apresentar uma listagem de baladas, onde cada item deve conter o nome da festa, a localização, preço mínimo do ingresso e logo da festa.
<br>**RF34:** O sistema deve permitir a filtragem das baladas, sendo os filtros possíveis por raio de distância, tipo de música, tema da balada, avaliação
<br>**RF35:** O sistema deve permitir que o usuário logado selecione a festa desejada
<br>**RF36:** O sistema deve, após o usuário selecionar a festa desejada, informar as informações da festa e exibir uma listagem de tipos de ingressos pra festa
<br>**RF37:** O sistema deve permitir que o usuário selecione as quantidades e os tipos de ingressos desejados, mostrando para o usuário o subtotal da compra
<br>**RF38:** O sistema deve permitir que, após a confirmação dos ingressos, o usuário possa visualizar a listagem de combos de bebidas disponíveis
<br>**RF39:** O sistema deve permitir que o usuário escolha ou não adquirir os combos de bebidas disponíveis, bem como suas quantidades, exibindo o subtotal dos ingressos mais o valor dos combos
<br>**RF40:** O sistema deve, após a confirmação dos combos, mostrar ao usuário o total de sua compra e os tipos de pagamentos disponíveis
<br>**RF41:** O sistema deve processar o pagamento e, caso haja erro, deve informar o usuário desse erro.
<br>**RF42:** O sistema deve, após a confirmação do pagamento bem sucedido, disponibilizar os QR Codes dos ingressos e dos combos na aba de Meus Ingressos

### Adquirir/Cancelar/Alterar Plano
**RF43:** O sistema deve apresentar os planos disponíveis para compra, exibindo preço e benefícios.
<br>**RF44:** O sistema deve permitir que o usuário escolha apenas um plano.
<br>**RF45:** O sistema deve permitir que o usuário realize a compra apenas se o usuário tiver um cartão de crédito cadastrado.
<br>**RF46:** O sistema deve exibir o plano do usuário no perfil.
<br>**RF47:** O sistema deve permitir que o usuário altere ou cancele o plano.

### Cadastro de Balada:
**RF48**: O sistema deve exibir a tela de cadastro para a balada, solicitando os campos de nome, CNPJ, e-mail e senha.
<br>**RF49**: O sistema deve validar os dados de cadastro da balada. Caso a balada já esteja cadastrada, o sistema deve exibir uma mensagem informativa a balada.
<br>**RF50**: O sistema deve solicitar a permissão para utilizar a localização do celular da balada.
<br>**RF51**: O sistema deve redirecionar a balada para a tela de perfil.
<br>**RF52**: O sistema deve permitir a balada alterar seus dados básicos de perfil, como avatar e senha.

### Login de Usuário:
**RF53**: O sistema deve exibir a tela de login para a balada.
<br>**RF54**: O sistema deve validar os dados de login (email e senha) fornecidos pela balada.
<br>**RF55**: O sistema deve redirecionar a balada para a tela inicial caso os dados do login estejam válidos e corretos. Caso contrário, o sistema deve informar a balada que os dados de login não estão consistentes.
<br>**RF56**: O sistema deve permitir que a balada consiga redefinir a senha.
<br>**RF57**: O sistema deve enviar um código de confirmação para a balada ao ser solicitado uma redefinição de senha.
<br>**RF58**: O sistema deve validar se o código inserido é válido e, caso seja válido, permitir que a balada digite a nova senha e a confirme.

# Requisitos Não Funcionais:

### Qualidade de Software:
**RNF01:** O sistema deve ser capaz de processar pedidos de compra de ingressos em tempo real, com um tempo de resposta máximo de 3 segundos.
<br>**RNF02:** O sistema deve proteger todas as transações financeiras com criptografia para garantir a segurança dos dados dos usuários
<br>**RNF03:** O sistema deve ter uma interface de usuário intuitiva e fácil de usar, garantindo que os usuários possam comprar ingressos com poucos cliques e sem confusão.
<br>**RNF04:** O sistema deve estar disponível 99.9% do tempo, garantindo que os usuários possam comprar ingressos sempre que desejarem, sem interrupções significativas.
<br>**RNF05:** O sistema deve permitir o cadastro de usuários que possuem no mínimo 18 anos de idade.

### Restrições Técnicas:
**RNF06:** O sistema deve ser desenvolvido seguindo uma arquitetura que permita fácil manutenção, atualização e expansão de funcionalidades sem afetar outras partes do sistema.
<br>**RNF07:** O sistema deve ser capaz de integrar-se facilmente com uma variedade de possibilidades de pagamento, como cartões de crédito, cartões de débito e outros métodos populares de pagamento eletrônico.
<br>**RNF08:** O sistema deve ser projetado para lidar com picos de tráfego durante vendas de ingressos para eventos populares, garantindo que o desempenho não seja degradado mesmo em momentos de alta demanda.

# Stakeholders
1. Clientes (que podem comprar os ingressos e utilizar dos serviços da balada)
2. Host da balada (que cadastra os eventos)