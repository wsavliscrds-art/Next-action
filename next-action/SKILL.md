---
name: next-action
description: Encontra a menor ação concreta que você pode fazer agora quando um objetivo está grande, vago ou travado. Use quando o usuário estiver empacado, procrastinando, ou sem saber por onde começar.
argument-hint: "Qual objetivo está travado?"
disable-model-invocation: true
---

1. **Capturar o objetivo.** Peça uma frase testável de "feito". Completion: existe um critério checável, não uma aspiração vaga.
2. **Mapear a frontier.** Call the Skill tool with "grilling". Fatos verificáveis do ambiente → sub-agente, sem bloquear o resto. Decisões que só o usuário pode tomar → pergunta objetiva, uma por vez, com sua recomendação.
3. **Extrair a ação física.** Da frontier já resolvida, identifique a única ação sem pré-requisito pendente: verbo + objeto, executável agora, sem ambiguidade.
4. **Bloqueio externo?** Se algo depender de conhecimento que só existe fora desta conversa (outra pessoa, outro time), call the Skill tool with "to-questionnaire".
5. **Sessão longa ou incompleta?** Antes de encerrar sem tudo resolvido, ofereça call the Skill tool with "handoff" para não perder o estado.
