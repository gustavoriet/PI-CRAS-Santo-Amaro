Sistema de Controle de Cestas Básicas - CRAS Santo Amaro da Imperatriz/SC
Autor: Luis Gustavo da Silva Riet

Por que criei esse sistema:
No dia a dia do CRAS Orlando Becker (seguindo a Lei Municipal nº 2.889/2022), os servidores já utilizam um sistema chamado Suas.info, mas ele não tem nenhum controle sobre os benefícios eventuais entregues, como é o caso da cesta básica. Na prática, o psicólogo ou o assistente social entrega a cesta, pega a assinatura da pessoa num formulário padrão de entrega, escaneia esse papel e anexa no prontuário do beneficiário. O problema é que, desse jeito, não dá para fazer nenhum tipo de busca, filtro ou ranking. Se o coordenador do CRAS quiser saber quantas cestas foram entregues no total, ou quantas cada família já recebeu, o sistema atual não mostra. Fiz esse programa em Python justamente para resolver essa falta de controle, evitar duplicidade de cadastro e permitir consultar rápido quantas vezes cada CPF já pegou o benefício e em quais datas.

O que você precisa para rodar:
- Python 3.8 ou mais recente instalado na máquina.
- Não precisa instalar nenhuma biblioteca por fora (só usei o módulo csv nativo do Python).

Arquivos na pasta (mantenha todos juntos no mesmo diretório):
- sistema.py -> É o arquivo principal, onde está o menu e o controle dos cadastros.
- busca_ordenacao.py -> Onde deixei separadas as funções de busca sequencial, busca binária e o Insertion Sort.
- concessoes_cras.csv -> Já deixei esse arquivo preenchido com 20 registros fictícios para facilitar seus testes.

Dicas para testar no menu (na ordem das opções):
- Opção 1 (Cadastrar): 
  * Se quiser criar um cadastro do zero, pode inventar qualquer CPF novo (ex: 999.888.777-66) e preencher os dados. Ele já salva direto no arquivo.
  * Se quiser testar a reincidência, digite o CPF 030.625.070-55. O programa vai avisar que o CPF já existe, vai somar mais uma cesta no total dele e guardar a nova data.

- Opção 2 (Listar): Mostra na tela todos os cadastros que já estão salvos no CSV (incluindo os 20 registros fictícios iniciais e o que você acabou de cadastrar na opção 1).

- Opção 3 (Buscar por CPF): Pode testar com o CPF 889.321.654-00. Ele ordena a lista e faz a busca binária, mostrando no final quantas comparações foram feitas.

- Opção 4 (Ranking por Cestas): Usa o Insertion Sort para ordenar do maior para o menor, mostrando quem pegou mais cestas no topo.

- Opção 5 (Relatório): Traz o resumo geral (quantas famílias estão cadastradas, total de cestas entregues, média e quem pegou mais/menos).

- Opção 0 (Sair): Fecha o programa.
