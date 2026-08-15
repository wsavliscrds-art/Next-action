# proxima-acao

Uma skill para o Claude que extrai a **próxima ação atômica** de um objetivo travado ou vago — em vez de deixar o usuário paralisado olhando para um objetivo grande demais para agir agora.

## O que ela faz

Quando você está empacado num objetivo tipo "lançar meu produto" ou "resolver esse problema", a skill:

1. Força um critério testável de "feito" (nada de aspiração vaga)
2. Mapeia o que ainda falta decidir, separando **fatos que dá para verificar sozinho** (delegados a um sub-agente) de **decisões que só você pode tomar** (pergunta objetiva, uma de cada vez, com recomendação)
3. Extrai a **única ação física executável agora**, sem pré-requisito pendente — verbo + objeto, zero ambiguidade
4. Detecta bloqueios que dependem de outra pessoa e oferece gerar um questionário para delegar
5. Evita perda de contexto entre sessões longas, oferecendo compactar o progresso num repasse

## Estrutura do repositório

```
.
├── proxima-acao/       # a skill principal
│   └── SKILL.md
├── sabatina/           # dependência: questiona decisões via "fronteira"
│   └── SKILL.md
├── questionario/       # dependência: delega o que só terceiros sabem responder
│   └── SKILL.md
├── repasse/            # dependência: compacta a sessão para retomada
│   └── SKILL.md
├── README.md
└── LICENSE
```

A `proxima-acao` **não duplica lógica** — ela chama as outras três skills por composição (`Chame a ferramenta Skill com "sabatina"` etc.), mantendo cada comportamento numa única fonte de verdade. As quatro pastas juntas formam o pacote completo; sem as dependências, a `proxima-acao` não funciona sozinha.

## Instalação

1. Clone este repositório dentro da pasta de skills do seu ambiente (ex: `.claude/skills/` ou o diretório configurado para skills do usuário).
2. Certifique-se de que as quatro pastas (`proxima-acao`, `sabatina`, `questionario`, `repasse`) estão presentes — a skill principal depende das outras três.
3. Como três delas têm `disable-model-invocation: true` (todas menos `sabatina`), você as chama explicitamente, ex: `/proxima-acao lançar meu produto`.

## Uso

```
/proxima-acao <objetivo travado>
```

A skill responde com perguntas numeradas (formato herdado de `sabatina`), pede suas decisões, e termina cada rodada com uma ação física clara para executar imediatamente.

## Licença

MIT — veja [LICENSE](./LICENSE). O texto da licença é mantido no original em inglês, que é a versão padrão e juridicamente reconhecida da MIT.
