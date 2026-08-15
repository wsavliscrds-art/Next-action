# next-action

Uma skill para Claude que extrai a **próxima ação atômica** de um objetivo travado ou vago — em vez de deixar o usuário paralisado olhando pra um objetivo grande demais para agir agora.

## O que ela faz

Quando você está empacado num objetivo tipo "lançar meu produto" ou "resolver esse problema", a skill:

1. Força um critério testável de "feito" (nada de aspiração vaga)
2. Mapeia o que ainda falta decidir, separando **fatos que dá pra verificar sozinho** (delegado a sub-agente) de **decisões que só você pode tomar** (pergunta objetiva, uma de cada vez, com recomendação)
3. Extrai a **única ação física executável agora**, sem pré-requisito pendente — verbo + objeto, zero ambiguidade
4. Detecta bloqueios que dependem de outra pessoa e oferece gerar um questionário pra delegar
5. Evita perda de contexto entre sessões longas, oferecendo compactar o progresso num handoff

## Estrutura do repositório

```
.
├── next-action/           # a skill principal
│   └── SKILL.md
├── grilling/               # dependência: interroga decisões via "frontier"
│   └── SKILL.md
├── to-questionnaire/       # dependência: delega o que só terceiros sabem responder
│   └── SKILL.md
├── handoff/                # dependência: compacta sessão para retomada
│   └── SKILL.md
├── README.md
└── LICENSE
```

A `next-action` **não duplica lógica** — ela chama as outras três skills por composição (`Call the Skill tool with "grilling"` etc.), mantendo cada comportamento numa única fonte de verdade. As quatro pastas juntas formam o pacote completo; sem as dependências, a `next-action` não funciona sozinha.

## Instalação

1. Clone este repositório dentro da pasta de skills do seu ambiente (ex: `.claude/skills/` ou o diretório configurado para skills do usuário).
2. Certifique-se de que as quatro pastas (`next-action`, `grilling`, `to-questionnaire`, `handoff`) estão presentes — a skill principal depende das outras três.
3. Como três delas têm `disable-model-invocation: true` (todas menos `grilling`), você as chama explicitamente, ex: `/next-action lançar meu produto`.

## Uso

```
/next-action <objetivo travado>
```

A skill responde com perguntas numeradas (formato herdado de `grilling`), pede suas decisões, e termina cada rodada com uma ação física clara para executar imediatamente.

## Licença

MIT — veja [LICENSE](./LICENSE).
