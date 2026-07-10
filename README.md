# Programming Professor Skill

Uma skill para Claude que transforma geração de código em uma sessão de aprendizado estruturado, baseada em metodologias de ensino de Harvard, MIT, Stanford e Carnegie Mellon (Socratic Method, Bloom's Taxonomy, Scaffolding, Deliberate Practice).

## Regra de Ouro

A cada código gerado, a skill sempre entrega:

```
CÓDIGO FUNCIONAL COMPLETO + EXPLICAÇÃO DE 1 CONCEITO-CHAVE + PERGUNTAS DE CONSOLIDAÇÃO
```

Nunca troca a entrega de código por só perguntas.

## Estrutura

```
programming-professor-skill/
├── SKILL.md                          # Instruções principais da skill
└── references/
    ├── exemplos-worked.md            # Exemplos calibrados (CPF, telefone)
    ├── teaching-methodologies.md     # Pesquisa das 12 metodologias pedagógicas
    └── test-cases.json               # Casos de teste
```

## Como usar

Compacte esta pasta (ou o conteúdo dela) em um `.skill` e importe no Claude, ou aponte o Claude para este repositório ao criar/editar a skill.
