# Mapeamento LGPD — Loja fictícia

Tabela de mapeamento de dados pessoais de uma loja fictícia, feita como projeto de portfólio de Proteção de Dados / LGPD.

| Dado pessoal | Onde é coletado | Onde fica guardado | Quem tem acesso | Finalidade | Base legal (LGPD) | Tempo de guarda | Como atender pedido de exclusão/correção | Risco se vazar |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Nome completo | Cadastro no site e na loja | Banco de dados da loja | Atendimento e entregas | Identificar o cliente e atender pedidos | Execução de contrato | Enquanto for cliente + 5 anos após o fim do cadastro | Confirmar identidade, corrigir ou excluir em até 15 dias | Médio — usado para golpes e engenharia social |
| CPF | Cadastro no site | Banco de dados da loja | Financeiro e atendimento | Emitir nota fiscal e identificar o cliente | Obrigação legal | Enquanto for cliente + 5 anos após o fim do cadastro | Corrigir com documento |  excluir após o prazo legal | Alto — usado para fraudes e abertura de contas |
| E-mail | Cadastro no site | Banco de dados da loja e ferramenta de e-mail | Atendimento e marketing (só com consentimento) | Enviar pedido, nota e avisos | Execução de contrato / Consentimento (marketing) | Enquanto for cliente |  até revogação do consentimento | Excluir da lista e do cadastro em até 15 dias | Médio — spam e phishing |
| Telefone / WhatsApp | Cadastro no site | Banco de dados da loja | Atendimento e entregas | Confirmar entrega e falar com o cliente | Execução de contrato | Enquanto for cliente | Excluir em até 15 dias após o pedido | Médio — golpes por WhatsApp |
| Endereço de entrega | Cadastro e checkout | Banco de dados da loja | Entregas e atendimento | Entregar o pedido | Execução de contrato | Enquanto for cliente + 5 anos após o fim do cadastro | Corrigir no cadastro |  excluir após o prazo legal | Alto — expõe onde a pessoa mora |
| Data de nascimento | Cadastro no site | Banco de dados da loja | Atendimento | Confirmar maioridade e aniversário | Execução de contrato | Enquanto for cliente | Corrigir com documento | Médio — usado para confirmar identidade em golpes |
| Histórico de compras | Site da loja | Banco de dados da loja | Atendimento e financeiro | Troca, garantia e suporte | Execução de contrato | 5 anos após a compra | Informar ao cliente o que está guardado | Baixo — revela hábitos de consumo |
| Dados de pagamento (só últimos 4 dígitos) | Checkout | Gateway de pagamento (não guardar na loja) | Financeiro | Confirmar pagamento | Execução de contrato | Conforme prazo do gateway e da nota fiscal | Não guardar cartão completo, senha ou CVV — nunca | Alto — fraude financeira se o cartão completo vazar |
