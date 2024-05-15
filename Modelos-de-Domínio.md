![ModelosDeDominio drawio](https://github.com/guifornagiero/letsParty/assets/89363771/26d576a9-05e1-458b-96f5-a6d50a3189b8)


Classe | Descrição
-- | --
Usuário| A classe Usuário é responsável por armazenar o nome, CPF, data de nascimento, senha, email, meios de pagamento, Party Wallet, foto de perfil e plano. O Usuário avalia a Balada; O Usuário frequenta a Festa; O Usuário possuí Plano; O Usuário possuí Party Wallet
Plano | A classe Plano é responsável por armazenar o nome, a descrição, os benefícios e o valor; O Plano é possuído por um cliente
Party Wallet | A classe Party Wallet é responsável por armazenar créditos, usuário relacionado e transações realizadas. A Party Wallet contém Transações; A Party Wallet é possuída pelo Usuário
Balada| A classe Balada é responsável por armazenar nome, CNPJ, endereço, nota, festas, senha, email, telefone e foto de perfil. A Balada é avalidad pelo Usuário; A Balada promove Festas;
Festa | A classe Festa é responsável por armazenar nome, data, horário, ingressos, estilo e combos. A Festa é frequentada pelo Usuário; A Festa é promovida pela Balada; A Festa possuí Combos; A Festa possuí Ingressos
Combo| A classe Combo é responsável por armazenar nome, itens e valor. O Combo é possuído pela Festa
Ingresso| A classe Ingresso é responsável por armazenar nome, descrição, benefícios e valor. O Ingresso é possuído pela Festa
Transação| A classe Transação é responsável por armazenar data, valor, evento, usuário e meio de pagamento; A Transação é contida pela Party Wallet