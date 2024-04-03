## Requisitos Funcionais

### Cadastro de Usuário:
**RF01:** O sistema deve exibir a tela de cadastro para o usuário, solicitando os campos de nome, sobrenome, data de nascimento, CPF, e-mail e senha. <br>
**RF02:** O sistema deve validar os dados de cadastro do usuário. Caso o usuário já esteja cadastrado, o sistema deve exibir uma mensagem informativa ao usuário.
**RF03:** O sistema deve solicitar a permissão para utilizar a localização do celular do usuário.
**RF04:** O sistema deve redirecionar o usuário para a tela de perfil, recomendando baladas próximas de sua localização atual.
**RF05:** O sistema deve permitir ao usuário alterar seus dados básicos de perfil, como avatar e senha.

### Login de Usuário:
**RF06:** O sistema deve exibir a tela de login para o usuário.
**RF07:** O sistema deve validar os dados de login (Email e senha) fornecidos pelo usuário.
**RF08:** O sistema deve redirecionar o usuário para a tela inicial caso os dados do login estejam válidos e corretos. Caso contrário, o sistema deve informar ao usuário que os dados de login não estão consistentes.
**RF09:** O sistema deve permitir que o usuário consiga redefinir a senha.
**RF10:** O sistema deve enviar um código de confirmação para o usuário ao ser solicitado uma redefinição de senha.
**RF11:** O sistema deve validar se o código inserido é válido e, caso seja válido, permitir que o usuário digite a nova senha e a confirme.

### Avaliação: 
**RF12:** O sistema deve solicitar a avaliação da balada após o término do evento.
**RF13:** O sistema deve permitir que o usuário avalie a balada.
**RF14:** O sistema deve exibir ao usuário, após a realização da avaliação, se a avaliação foi bem-sucedida.
**RF15:** O sistema deve exibir a nova nota da balada no seu perfil, calculada pela soma de todas as notas dividido pela quantidade de avaliações feitas.

### Cadastro de Evento:
**RF16:** O sistema deve listar os eventos já criados anteriormente pela balada.
**RF17:** O sistema deve permitir a criação de um novo evento, solicitando os dados de nome do evento, data, horário, tipo de ingresso, pacotes e valores.
**RF18:** O sistema deve validar os dados fornecidos pelo usuário empresarial.
**RF19:** O sistema deve confirmar a criação do novo evento, redirecionando o usuário empresarial para a tela de perfil deste evento cadastrado.
**RF20:** O sistema deve exibir o novo evento para os usuários na tela inicial.

### Cancelamento na visão do usuário:
**RF21:** O sistema deve permitir ao usuário cancelar sua participação no evento comprado através da tela de detalhes da compra.
**RF22:** O sistema deve solicitar o motivo do cancelamento do ingresso dentre as seguintes opções: arrependimento, compra errada, itens errados, outro.
**RF23:** O sistema deve processar o motivo do cancelamento e verificar se o usuário está de acordo com as diretrizes de cancelamento.
**RF24:** O sistema deve retornar para uma tela de erro no processamento caso o usuário não esteja de acordo com as diretrizes.
**RF25:** O sistema deve solicitar uma segunda confirmação para o usuário caso o processamento do motivo de cancelamento tenha ocorrido conforme as diretrizes.
**RF26:** O sistema deve processar o cancelamento do ingresso do usuário, adicionando saldo em sua carteira de créditos letsParty.
**RF27:** O sistema deve confirmar o cancelamento do ingresso do usuário e encaminhá-lo para a tela de carteira.

### Cancelamento na visão da empresa:
**RF28:** O sistema deve permitir que a balada cancele uma de suas festas através do painel de detalhes do evento.
**RF29:** O sistema deve solicitar o motivo do cancelamento, entre as opções: Problemas Estruturais, Falta de Produtos, Mal Tempo, Outros.
**RF30:** O sistema deve exibir uma tela de confirmação do cancelamento, podendo confirmar ou cancelar a solicitação.
**RF31:** O sistema deve exibir uma tela informando que a solicitação está sendo processada até que a mesma seja aceita.
**RF32:** O sistema deve exibir uma tela informando do sucesso no cancelamento e de que os clientes foram notificados.

### Fluxo de compra:
**RF33:** O sistema deve apresentar uma listagem de baladas, onde cada item deve conter o nome da festa, a localização, preço mínimo do ingresso e logo da festa.
**RF34:** O sistema deve permitir a filtragem das baladas, sendo os filtros possíveis por raio de distância, tipo de música, tema da balada, avaliação
**RF35:** O sistema deve permitir que o usuário logado selecione a festa desejada
**RF36:** O sistema deve, após o usuário selecionar a festa desejada, informar as informações da festa e exibir uma listagem de tipos de ingressos pra festa
**RF37:** O sistema deve permitir que o usuário selecione as quantidades e os tipos de ingressos desejados, mostrando para o usuário o subtotal da compra
**RF38:** O sistema deve permitir que, após a confirmação dos ingressos, o usuário possa visualizar a listagem de combos de bebidas disponíveis
**RF39:** O sistema deve permitir que o usuário escolha ou não adquirir os combos de bebidas disponíveis, bem como suas quantidades, exibindo o subtotal dos ingressos mais o valor dos combos
**RF40:** O sistema deve, após a confirmação dos combos, mostrar ao usuário o total de sua compra e os tipos de pagamentos disponíveis
**RF41:** O sistema deve processar o pagamento e, caso haja erro, deve informar o usuário desse erro.
**RF42:** O sistema deve, após a confirmação do pagamento bem sucedido, disponibilizar os QR Codes dos ingressos e dos combos na aba de Meus Ingressos

# Requisitos Não Funcionais:

### Qualidade de Software:
**RNF01:** O sistema deve ser capaz de processar pedidos de compra de ingressos em tempo real, com um tempo de resposta máximo de 3 segundos.
**RNF02:** O sistema deve proteger todas as transações financeiras com criptografia para garantir a segurança dos dados dos usuários
**RNF03:** O sistema deve ter uma interface de usuário intuitiva e fácil de usar, garantindo que os usuários possam comprar ingressos com poucos cliques e sem confusão.
**RNF04:** O sistema deve estar disponível 99.9% do tempo, garantindo que os usuários possam comprar ingressos sempre que desejarem, sem interrupções significativas.
**RNF05:** O sistema deve permitir o cadastro de usuários que possuem no mínimo 18 anos de idade.

### Restrições Técnicas:
**RNF06:** O sistema deve ser desenvolvido seguindo uma arquitetura que permita fácil manutenção, atualização e expansão de funcionalidades sem afetar outras partes do sistema.
**RNF07:** O sistema deve ser capaz de integrar-se facilmente com uma variedade de possibilidades de pagamento, como cartões de crédito, cartões de débito e outros métodos populares de pagamento eletrônico.
**RNF08:** O sistema deve ser projetado para lidar com picos de tráfego durante vendas de ingressos para eventos populares, garantindo que o desempenho não seja degradado mesmo em momentos de alta demanda.