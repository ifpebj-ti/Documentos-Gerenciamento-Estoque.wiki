# 4 de out. de 2024 | Reunião de Alinhamento de Projeto IFPE-Madelar

**Participantes:**
- Everson Nascimento
- Fábio Braz Ferreira
- Gustavo Henrique
- Marcelo Silva
- Cleidson Santos

## Descrição do Problema:
O problema descrito envolve a utilização do Proteus para gerenciar solicitações de compra, que são então manualmente transferidas para o Trello para um acompanhamento mais detalhado. No Trello, a equipe consegue especificar o estado de cada solicitação, anexar arquivos diversos e acompanhar a produção, algo que o Proteus não faz com a mesma granularidade. No entanto, eles enfrentam limitações no Trello, como a restrição de tamanho de arquivo para anexos (máximo de 10 MB), o que dificulta o envio de arquivos maiores, como vídeos. Além disso, o gerenciamento geral das solicitações no Trello está se tornando complicado devido à quantidade de cards gerados, que representam cada pedido do cliente.

## Propostas de Solução do Cliente:
O cliente deseja que seja desenvolvida uma solução similar à do Trello dentro da plataforma Proteus. No entanto, isso requer o uso da linguagem ADVPL, que é proprietária do Proteus. A equipe não possui domínio dessa linguagem, e o tempo necessário para desenvolvimento dentro da própria plataforma poderia exceder o tempo disponível. Além disso, os requisitos das disciplinas do curso exigidos para aprovação não seriam atendidos.

## Propostas de Solução dos Desenvolvedores:
Nossa proposta de solução envolve desenvolver um sistema externo ao Proteus que automatize o processo manual de transferir informações do Proteus para o Trello. Esse sistema obteria os dados diretamente do banco do Proteus, permitindo a visualização e edição de informações, além de adicionar etapas, como fazem no Trello. Para isso, seria necessária uma API que conectasse o Proteus à nova plataforma. Outra solução seria desenvolver um RPA para extrair automaticamente os dados do Proteus, mas não temos clareza de como realizar essa extração atualmente.

## Impeditivos:
- Desenvolver a aplicação no ambiente da TOTVS
- Custo da Computação em Nuvem
- Disponibilização da API pela TOTVS
