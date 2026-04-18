# bug-hunt-skill

Skill standalone para o [Claude Code](https://claude.ai/code) que adiciona o comando `/bug-hunt` — caça exaustiva de bugs com metodologia multi-agente.

> **Quer o hook automático também?**
> Use o repositório completo: [bug-hunter](https://github.com/fercarvalho/bug-hunter)
> Além desta skill, ele inclui um hook que intercepta frases como "mais algum bug?", "certeza?", "double check" e força re-verificação automática — sem você precisar lembrar de digitar o comando.

---

## O que faz

```
/bug-hunt src/components/MeuComponente.tsx
```

Executa um workflow de 6 fases:

1. Lê o arquivo inteiro (sem análise parcial)
2. Lança 3 agentes especializados em paralelo — Lógica/Dados, Estado/Tipos, UX/Acessibilidade
3. Consolida todos os bugs no TodoWrite antes de corrigir qualquer um
4. Entra em plan mode para aprovação da lista completa
5. Corrige todos os bugs de uma vez
6. Relê o arquivo para verificar regressões introduzidas pelas correções

---

## Instalação

```bash
# 1. Clone o repositório
git clone https://github.com/fercarvalho/bug-hunt-skill.git ~/bug-hunt-skill

# 2. Registre como marketplace local
claude plugins marketplace add ~/bug-hunt-skill

# 3. Instale
claude plugins install bug-hunt@bug-hunt-skill

# 4. Reinicie o Claude Code
```

---

## Diferença entre os dois repos

| | bug-hunt-skill (este) | [bug-hunter](https://github.com/fercarvalho/bug-hunter) |
|---|---|---|
| Comando `/bug-hunt` | ✅ | ✅ |
| Hook automático "mais algum bug?" | ❌ | ✅ |
| Tamanho | Mínimo | Completo |
| Indicado para | Quem quer só o comando | Quem quer proteção total |

---

## Estrutura

```
bug-hunt-skill/
├── marketplace.json
└── plugins/
    └── bug-hunt/
        ├── .claude-plugin/
        │   └── plugin.json
        ├── README.md
        └── skills/
            └── bug-hunt/
                ├── SKILL.md
                ├── README.md
                └── references/
                    └── categories.md
```

---

## Autor

Fernando Carvalho — [contato@fercarvalho.com](mailto:contato@fercarvalho.com)
