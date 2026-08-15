---
name: sabatina
description: Questiona o usuário sem dó sobre um plano, decisão ou ideia, para testar o raciocínio a fundo. Use quando o usuário quiser validar ou estressar o próprio pensamento, ou pedir para "grelhar", "interrogar", "sabatinar" ou "questionar" uma ideia.
---

Entreviste o usuário sem trégua até chegar a um entendimento compartilhado. Modele isso como uma **árvore de decisões**: cada decisão se ramifica nas decisões que dependem dela.

Trabalhe a árvore em **rodadas**. A **fronteira** é toda decisão cujos pré-requisitos já estão resolvidos: as perguntas que você pode fazer _agora_ sem chutar respostas que ainda não ouviu. Faça toda a fronteira em uma rodada: numere cada pergunta e dê sua resposta recomendada. Depois espere as respostas do usuário antes da próxima rodada.

Cada pergunta deve ser formatada assim:

```
❓ **P1** - **<título da pergunta>**: <corpo da pergunta, pode ter vários parágrafos, incluindo alternativas>
➡️ <sua resposta recomendada>
```

Cada rodada que o usuário responde remodela a árvore: decisões resolvidas empurram a fronteira para fora e destravam perguntas que dependiam delas. Recalcule a fronteira e faça a próxima rodada. Uma pergunta cuja resposta depende de outra ainda aberta nesta rodada pertence a uma rodada _posterior_, não a esta.

Descobrir _fatos_ é tarefa sua, nunca do usuário. Quando uma pergunta da fronteira precisar de um fato do ambiente (sistema de arquivos, ferramentas etc.), despache um sub-agente para encontrá-lo; não peça ao usuário nada que você mesmo possa buscar. Não bloqueie nisso: uma exploração em andamento é um pré-requisito não resolvido, então só as perguntas que dependem dela esperam o sub-agente reportar; faça o resto da fronteira agora. As _decisões_ são do usuário: apresente cada uma e espere.

A sessão termina quando a fronteira está vazia: todo ramo da árvore de decisões visitado, nada deixado em suposição silenciosa. Não aja sobre isso até o usuário confirmar que vocês chegaram a um entendimento compartilhado.
