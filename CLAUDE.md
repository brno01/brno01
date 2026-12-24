# brno01 (perfil do GitHub)

## Visão geral
Gera o `README.md` do perfil público e a arte em SVG que ele mostra. Detalhes em `tools/README.md`.

## Comandos
| Ação | Comando |
|---|---|
| Testes | `uv run --no-project --with-requirements tools/requirements.txt python -m pytest -q` |
| Gerar o README | `uv run tools/build.py readme` |
| Conferir se o README está em dia | `uv run tools/build.py readme --check` |
| Gerar a arte com dados fixos | `uv run tools/build.py assets --snapshot tests/fixtures/snapshot.json --out dist` |

## Convenções
- **Não edite o `README.md` à mão.** Mude `tools/content.json` e gere de novo; o CI falha se os dois divergirem.
- Os SVG não são versionados: a Action `profile` os publica todo dia na branch `output`.
- Dependência nova: `tools/requirements.in` e `tools/requirements.txt`, este com hashes.
- Ícone novo: registre origem e licença em `tools/icons/SOURCES.md`.
- Branch padrão: `master`. Trabalhe em branch e abra PR.

## Cuidados
- Tudo aqui é público. Projeto privado entra só com título e descrição genérica, sem link.
