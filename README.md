# Open-source Contribution and Website Skills

This repository contains two independent skills with separate triggers and goals:

- `upstream-contribution` prepares a small, evidence-based contribution to an existing open-source repository.
- `website-studio` plans, builds, or redesigns a distinctive website from a user brief.

Use either skill on its own. Separating them keeps their workflows and evaluation criteria focused. Neither skill guarantees acceptance, business results, or deployment.

## Install

Copy either skill, or both, into your personal Claude Code skills folder:

```bash
mkdir -p ~/.claude/skills
cp -R skills/upstream-contribution ~/.claude/skills/
cp -R skills/website-studio ~/.claude/skills/
```

For project-only installation, copy the selected folder or folders into `.claude/skills/` in that repository. Start a new Claude Code session, then invoke `/upstream-contribution` for a third-party contribution or `/website-studio` for website work. You can also describe a task matching the selected skill.

## `upstream-contribution`

This skill is for focused contributions to existing open-source projects. It reads project instructions and license information before edits, preserves local work, checks issues and duplicate fixes where possible, favors narrow patches with relevant tests, and reports actual verification results. It does not submit a commit, push, or pull request without explicit authorization.

## `website-studio`

This skill is for new websites and redesigns. It gathers missing requirements, inspects project and framework documentation, researches relevant facts using available sources, proposes a tailored visual direction, and guides implementation, verification, and local preview. It distinguishes verified claims from assumptions, avoids copying a competitor's work, and does not publish without explicit authorization. A skill alone cannot provide Claude Code with Manus's task-board interface or guarantee preview tooling.

## Evaluation

See [`tests/evaluation-cases.md`](tests/evaluation-cases.md) for human-run scenarios grouped by skill. They are examples for manual review, not an automated benchmark or proof of performance across models and clients.

## License

MIT. See [`LICENSE`](LICENSE).

---

# Skills de contribuição open source e criação de sites

Este repositório contém duas skills independentes, com acionamentos e objetivos separados:

- `upstream-contribution` prepara uma contribuição pequena e baseada em evidências para um repositório open source existente.
- `website-studio` planeja, cria ou reformula um site distinto a partir do briefing do usuário.

Use cada skill separadamente ou instale ambas. A separação mantém os fluxos e critérios de avaliação focados. Nenhuma das skills garante aceitação, resultados comerciais ou publicação do site.

## Instalação

Copie uma ou ambas as skills para a pasta pessoal de skills do Claude Code:

```bash
mkdir -p ~/.claude/skills
cp -R skills/upstream-contribution ~/.claude/skills/
cp -R skills/website-studio ~/.claude/skills/
```

Para instalação somente em um projeto, copie a pasta ou pastas escolhidas para `.claude/skills/` dentro desse repositório. Inicie uma nova sessão do Claude Code e invoque `/upstream-contribution` para contribuição em projeto de terceiros ou `/website-studio` para trabalho em sites. Também é possível descrever uma tarefa correspondente à skill.

## `upstream-contribution`

Esta skill serve para contribuições focadas a projetos open source existentes. Ela lê instruções e informações de licença antes de editar, preserva o trabalho local, verifica issues e correções duplicadas quando possível, prefere patches restritos com testes relevantes e relata os resultados reais das verificações. Não envia commit, push ou pull request sem autorização explícita.

## `website-studio`

Esta skill serve para sites novos e reformulações. Ela coleta requisitos que faltam, consulta documentação do projeto e do framework, pesquisa fatos relevantes em fontes disponíveis, propõe uma direção visual própria e orienta implementação, verificação e prévia local. Distingue fatos verificados de suposições, evita copiar o trabalho de concorrentes e não publica sem autorização explícita. A skill, sozinha, não fornece ao Claude Code a interface de tarefas do Manus nem garante ferramentas de prévia.

## Avaliação

Consulte [`tests/evaluation-cases.md`](tests/evaluation-cases.md) para cenários manuais agrupados por skill. São exemplos para revisão humana, não um benchmark automatizado nem prova de desempenho em diferentes modelos e clientes.

## Licença

MIT. Consulte [`LICENSE`](LICENSE).
