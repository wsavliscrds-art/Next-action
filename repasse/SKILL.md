---
name: repasse
description: Compacta a conversa atual num documento de repasse para outro agente continuar o trabalho.
argument-hint: "Para que a próxima sessão será usada?"
disable-model-invocation: true
---

Escreva um documento de repasse resumindo a conversa atual para que um agente novo consiga continuar o trabalho. Salve no diretório temporário do sistema operacional do usuário — não no workspace atual.

Inclua uma seção "skills sugeridas" no documento, nomeando quais skills o próximo agente deve chamar pela ferramenta Skill.

Não duplique conteúdo já capturado em outros artefatos (specs, planos, ADRs, issues, commits, diffs). Referencie-os por caminho ou URL.

Redija removendo qualquer informação sensível, como chaves de API, senhas ou dados pessoais identificáveis.

Se o usuário passou argumentos, trate-os como uma descrição do foco da próxima sessão e adapte o documento a isso.
