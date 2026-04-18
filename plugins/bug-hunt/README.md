# bug-hunt

Plugin minimalista para o [Claude Code](https://claude.ai/code) que adiciona o comando `/bug-hunt` — caça exaustiva de bugs com metodologia multi-agente.

> **Quer o hook automático também?**
> Use o repositório completo: [bug-hunter](https://github.com/fercarvalho/bug-hunter)
> Ele inclui esta skill + um hook que intercepta frases como "mais algum bug?" e força re-verificação automática.

---

## Uso

```
/bug-hunt src/components/MeuComponente.tsx
```

Inicia o workflow de 6 fases: leitura completa → 3 agentes paralelos → lista consolidada → aprovação → correção total → verificação de regressões.

Veja `skills/bug-hunt/README.md` para detalhes de cada fase.

---

## Diferença entre os dois repos

| | [bug-hunt-skill](https://github.com/fercarvalho/bug-hunt-skill) | [bug-hunter](https://github.com/fercarvalho/bug-hunter) |
|---|---|---|
| Comando `/bug-hunt` | ✅ | ✅ |
| Hook "mais algum bug?" | ❌ | ✅ |
| Tamanho | Mínimo | Completo |
| Indicado para | Quem quer só o comando | Quem quer proteção total |
