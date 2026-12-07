# Forest Survival

[English](README.md)

Forest Survival é um jogo 2D original do gênero survivor-like, desenvolvido com Godot e GDScript. O jogador controla um guardião da floresta, sobrevive a ondas crescentes, escolhe melhorias e enfrenta um chefe em um vertical slice offline-first.

## Status

**Vertical slice jogável; conteúdo e publicação ainda estão em desenvolvimento.** O repositório contém loop principal, combate, waves, upgrades, save local, controles móveis e configuração de exportação Android. Mais conteúdo, cobertura de dispositivos e publicação continuam no roadmap.

O projeto não é apresentado como um jogo comercial finalizado.

## Sistemas implementados

- Movimento, esquiva, combate, vida e morte do jogador.
- Armas automáticas de famílias diferentes: golpe, projétil, área e orbital.
- Tipos de inimigos, waves, elite e chefe.
- Experiência, escolhas de level up e melhorias permanentes.
- HUD, pausa, derrota, vitória e reinício.
- Save local offline em `user://`.
- Joystick virtual, áreas seguras e configuração de exportação Android.
- Assets originais e capturas reais em [`publicacao/screenshots/`](publicacao/screenshots/).

## Tecnologia e execução

- Godot 4.7.2 stable
- GDScript
- Renderer 2D mobile, tela landscape
- Arquivos `Resource` para armas, upgrades, waves e inimigos
- Componentes reutilizáveis para vida, hitbox, hurtbox e progressão
- Sem backend e sem multiplayer no MVP

Abra o repositório no Godot 4.7.2 ou execute:

```bash
godot --path .
godot --headless --path . -s res://tests/test_foundation.gd
```

A lista completa e os testes que exigem dispositivo estão em [docs/TEST_PLAN.md](docs/TEST_PLAN.md). Os testes headless cobrem lógica, mas não substituem capturas visuais ou validação em Android.

## Evidências e limitações

O repositório registra 21 suítes Godot e medições históricas de desempenho/mobile em `docs/HANDOFF.md`. Essas evidências são do desenvolvimento anterior e não foram reproduzidas nesta auditoria porque o Godot não está instalado no ambiente atual.

Ainda existem testes de resolução, testes internos/fechados da loja, expansão de conteúdo e assets marcados como `CANDIDATE` aguardando aprovação.

## Desenvolvimento assistido por IA

`AGENTS.md`, `CLAUDE.md`, `CHATGPT.md`, handoff, decisões, roadmap e fluxo de assets permitem continuidade entre agentes. O proprietário informa uso de Codex, Claude Code e ChatGPT; nenhum prompt ou revisão histórica é inventado. Consulte [docs/AI_DEVELOPMENT.md](docs/AI_DEVELOPMENT.md) e [docs/CASE_STUDIES.md](docs/CASE_STUDIES.md).

## Propriedade intelectual

A política do projeto proíbe sprites, tilesets, áudio, modelos e assets reconhecíveis de terceiros ou de outros jogos. A origem dos assets é registrada em [ASSET_REGISTRY.md](ASSET_REGISTRY.md).

## Autor e licença

Leonardo Alves Delfino.

Nenhum arquivo de licença foi encontrado na auditoria; nenhuma licença foi escolhida em nome do autor.
