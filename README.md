# Upstream Contribution Skill for Claude Code

A focused workflow for preparing small, policy-aware open-source contributions. It asks Claude Code to understand a project before editing, preserve local work, make the smallest useful change, run relevant checks, and report evidence without submitting a commit or pull request on your behalf.

The skill also has an optional website mode: it asks for missing project and brand details, reads the existing codebase and documentation, researches relevant public sources, and builds a distinctive, responsive site with a clear handoff and preview guidance.

The goal is not to maximize contribution counts. It is to make each proposed change useful to the project and easy for maintainers to review.

## Install

Copy the skill directory into your personal Claude Code skills folder:

```bash
mkdir -p ~/.claude/skills
cp -R skills/upstream-contribution ~/.claude/skills/
```

For a project-only installation, copy it to `.claude/skills/` in that repository instead. Start a new Claude Code session, then ask it to use `/upstream-contribution` or describe a task that matches the skill.

## What it does

- Reads repository instructions and contribution policies before proposing edits.
- Checks the working tree and avoids disturbing existing user changes.
- Requires evidence for an issue or suspected defect and avoids duplicate or out-of-scope work.
- Prefers small patches with focused tests over broad refactors or cosmetic changes.
- Reports the exact checks run and their outcomes; it never claims an unrun test passed.
- Leaves commits, pushes, and pull-request submission to the user unless separately authorized.
- For website work, clarifies the audience and goals, cites relevant research, and favors a tailored visual direction over generic templates.
- Gives milestone updates and uses available local preview tooling when supported; it does not claim to provide Manus's task-board UI or publish a site without authorization.

## Limits

This skill provides a process, not a guarantee that a contribution will be accepted. It cannot establish project reach, maintainer status, or eligibility for any grant or program. The user remains responsible for checking project-specific rules and reviewing changes.

The website mode can guide Claude Code to run a local preview when the environment supports it, but a skill alone cannot add a Manus-style visual task tracker or guarantee browser-preview tooling. Public deployment still requires explicit authorization.

## Validation

See [`tests/evaluation-cases.md`](tests/evaluation-cases.md) for scenarios used to review the skill's behavior. These are human-run evaluation cases, not an automated benchmark.

## License

MIT. See [`LICENSE`](LICENSE).

---

# Skill de contribuição upstream para Claude Code

Um fluxo focado para preparar contribuições pequenas e alinhadas às regras de projetos open source. A skill orienta o Claude Code a entender o projeto antes de editar, preservar o trabalho local, fazer a menor mudança útil, executar verificações relevantes e relatar evidências — sem enviar commit ou pull request em seu nome.

A skill também oferece um modo opcional para sites: pergunta o que falta sobre projeto e marca, lê o código e a documentação existentes, pesquisa fontes públicas relevantes e cria um site responsivo e distinto, com orientações claras de prévia e entrega.

O objetivo não é maximizar a contagem de contribuições. É tornar cada mudança proposta útil para o projeto e fácil de revisar pelos mantenedores.

## Instalação

Copie a pasta da skill para a pasta pessoal de Skills do Claude Code:

```bash
mkdir -p ~/.claude/skills
cp -R skills/upstream-contribution ~/.claude/skills/
```

Para instalar somente em um projeto, copie para `.claude/skills/` dentro daquele repositório. Inicie uma nova sessão do Claude Code e peça `/upstream-contribution` ou descreva uma tarefa correspondente à skill.

## O que faz

- Lê as instruções e políticas de contribuição do repositório antes de sugerir edições.
- Verifica a árvore de trabalho e evita interferir em alterações existentes do usuário.
- Exige evidências para uma issue ou defeito suspeito e evita trabalho duplicado ou fora do escopo.
- Prefere patches pequenos com testes focados a refatorações amplas ou mudanças cosméticas.
- Informa exatamente quais verificações executou e seus resultados; nunca afirma que um teste não executado passou.
- Deixa commits, pushes e envio de pull request para o usuário, salvo autorização separada.
- Para sites, esclarece público e objetivos, cita pesquisas relevantes e busca uma direção visual própria em vez de modelos genéricos.
- Fornece atualizações por etapas e usa prévia local quando disponível; não afirma oferecer o painel visual de tarefas do Manus nem publica o site sem autorização.

## Limites

Esta skill oferece um processo, não uma garantia de aceitação da contribuição. Ela não comprova alcance do projeto, status de mantenedor ou elegibilidade para programas. O usuário continua responsável por conferir as regras específicas do projeto e revisar as mudanças.

O modo de sites pode orientar uma prévia local quando o ambiente do Claude Code oferecer esse recurso, mas a skill sozinha não cria um rastreador visual de tarefas como o do Manus nem garante ferramenta de prévia no navegador. A publicação pública ainda exige autorização explícita.

## Validação

Consulte [`tests/evaluation-cases.md`](tests/evaluation-cases.md) para cenários de avaliação manual. Eles não constituem um benchmark automatizado.

## Licença

MIT. Consulte [`LICENSE`](LICENSE).

