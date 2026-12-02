# Posto Modelo — Protótipo de usabilidade

Ciência da Computação — UTFPR Medianeira | Modelagem de Software

## Executar
1. Extraia todo o ZIP para uma pasta.
2. Abra `index.html` com Chrome, Edge ou Firefox, mantendo as pastas `css` e `js` juntas.
3. Use uma das contas: `gerente`, `frentista` ou `loja`. Senha: `123456`.
4. Use somente uma aba. Não feche a página durante abastecimentos. O navegador pode reduzir a frequência dos temporizadores em abas inativas.

Não há dependências externas. Caso o navegador restrinja o armazenamento de páginas locais, uma alternativa opcional (se Python estiver instalado) é abrir um terminal nesta pasta, executar `python -m http.server 8000` e abrir `http://localhost:8000`. O armazenamento é separado por origem/endereço; mantenha o mesmo endereço e navegador entre sessões.

## Roteiro de demonstração
- Gerente: painel inicial, três tanques (78%, 12%, 3%) e alertas. Registre uma compra de 1.000 L de diesel para desbloquear as bombas 5 e 6.
- Frentista: acesse Bombas, ative a bomba 2 (especial), selecione limite de 10 L, aguarde 5 s se o motor estiver desligado, retire o revólver e pressione o gatilho. Aguarde 2 s; o abastecimento ocorre a 120 L/min. Ao atingir o limite, recoloque no coldre e aguarde 10 s. O motor desliga após mais 120 s sem reativação. Registre o pagamento em Pagamentos.
- Loja: adicione um salgadinho ao carrinho (estoque inicial 5), registre a venda e pague à vista ou a prazo. O estoque ficará abaixo do mínimo e o alerta ficará visível ao gerente.
- Financeiro: registre pagamento por boleto empresarial usando uma empresa cadastrada; no gerente, gere boleto mensal para a competência da compra e simule a quitação.
- Vale: Ana Ribeiro tem R$ 150,00 de saldo inicial. Pague uma compra identificada de pelo menos R$ 50,00 para demonstrar a emissão automática e o saldo restante.
- Restauração: gerente > Perfis de acesso > Restaurar dados.

## Decisões e limitações
- A regra RN07 foi revisada para o protótipo: ao atingir 4%, a operação é interrompida e ambas as bombas do tanque são bloqueadas; reposição acima de 4% libera automaticamente. O documento anterior permanece como registro da versão original e a seção de interfaces explicita a alteração.
- Os pulsos de 0,01 L são agrupados em atualizações de aproximadamente 100 ms para representar 120 L/min. O limite monetário não é ultrapassado e pode resultar em alguns centavos a menos por causa da resolução de 0,01 L.
- Pagamentos, login, permissões, notas fiscais e boletos são simulados. Não há servidor, equipamento físico, banco de dados real ou comunicação externa. O boleto é gerado mediante comando de fechamento mensal do gerente.
- Clientes não identificados podem pagar à vista e recebem vale por compra de R$ 200,00; acúmulo entre compras requer identificação. A prazo exige cadastro completo. A emissão do vale ocorre no pagamento/na quitação.
- Dados de demonstração são fictícios. O localStorage depende das configurações do navegador. O ambiente não tem segurança de produção nem sincronização multiusuário.
- Testes do JavaScript e das interfaces foram feitos em Chromium com os mesmos arquivos incorporados à página e armazenamento simulado, pois a política do ambiente de teste bloqueou a abertura de URLs locais. A persistência real em arquivo deve ser conferida no navegador da apresentação.
