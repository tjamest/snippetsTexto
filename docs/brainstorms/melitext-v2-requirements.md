---
date: 2026-04-20
topic: melitext-v2-system-wide-snippet-expander
---

# MeliText v2 — Expansor de Snippets System-wide

## Problem Frame

O MeliText v1 é um editor de texto HTML que expande snippets apenas dentro do próprio editor. O usuário precisa de expansão de snippets em **qualquer aplicativo Windows** (browsers, VS Code, Bloco de Notas, etc.) com uma interface gráfica amigável para gerenciar os atalhos — sem precisar editar arquivos manualmente.

## Requirements

**Expansão system-wide**
- R1. Um script AutoHotkey v2 roda em background no Windows e expande snippets em qualquer aplicativo.
- R2. O trigger de expansão é digitar `/atalho` seguido de `Tab`. O trigger (`/atalho`) digitado antes do cursor é removido e substituído pelo conteúdo do snippet; o texto anterior ao trigger é preservado. O AHK deve configurar o hotstring para suprimir (consumir) o Tab, evitando que o app ativo também o processe como indentação ou troca de foco. A supressão do Tab deve ser validada no VS Code antes de R3 ser considerado concluído.
- R3. A expansão funciona em pelo menos: Chrome/Edge, VS Code e Bloco de Notas.
- R4. O script deve rodar como ícone na system tray (bandeja do sistema), sem janela aberta por padrão. O menu de contexto da tray contém: "Abrir MeliText" (abre GUI), "Recarregar snippets" (reload manual), "Iniciar com Windows" (toggle), "Sair". Clique duplo no ícone abre a GUI.

**Persistência de snippets**
- R5. Os snippets são salvos em `snippets.json` na mesma pasta do script. A GUI grava em arquivo temp e renomeia atomicamente para `snippets.json` (garante escrita sem corrupção por acesso concorrente). O caminho do JSON é resolvido relativo ao diretório do script (`A_ScriptDir`), não ao diretório de trabalho.
- R6. O script lê `snippets.json` na inicialização. Se o arquivo não existir, cria um vazio e continua. Se o JSON estiver inválido (corrompido), mantém o último estado de snippets em memória e exibe notificação na tray. Recarrega os snippets quando o arquivo é atualizado pela GUI.

**Interface gráfica de gerenciamento**
- R7. A GUI abre a partir do ícone na system tray (clique duplo ou menu de contexto) ou do atalho global `Win+Shift+M`. Um formulário persistente no topo da janela (campo atalho + área de texto expandido + botão Salvar) está sempre visível para adicionar ou editar snippets.
- R8. A GUI permite adicionar snippets com campos: atalho e texto expandido. O campo atalho aceita texto sem `/` (a UI auto-prefixa `/`); apenas letras, números, hífen e underscore são permitidos; máximo 30 caracteres; atalho duplicado exige confirmação antes de sobrescrever. O campo texto expandido é uma área de texto multilinha (mínimo 5 linhas visíveis).
- R9. A GUI lista os snippets existentes, permite removê-los (com confirmação "Remover /atalho?") e permite editá-los: clicar em um snippet popula os campos de atalho e texto para edição; salvar atualiza o snippet no lugar. Quando a lista está vazia, exibe: "Nenhum snippet ainda. Use o formulário acima para adicionar o primeiro."
- R10. Ao salvar alterações na GUI, o arquivo `snippets.json` é atualizado e a expansão é recarregada. O botão Salvar fica desabilitado durante a operação. Após salvar com sucesso, exibe brevemente "Snippets recarregados". Em caso de erro de escrita, exibe mensagem de erro visível na GUI.

**Inicialização**
- R11. Na primeira execução, o script cria automaticamente um atalho na pasta Startup do Windows para iniciar com o sistema. O menu da tray oferece opção para desativar o auto-start. O `snippets.json` é criado com 2 snippets de exemplo pré-carregados. A GUI exibe um hint permanente: "Digite /atalho + Tab em qualquer app para expandir."

## Success Criteria

- Digitar `/oi` + Tab em Chrome/Edge, VS Code e Bloco de Notas expande para o texto cadastrado.
- Adicionar ou remover um snippet pela GUI reflete na expansão em até 2 segundos após salvar (mecanismo a definir — `Reload` do script ou re-registro via `Hotstring()`).
- Os snippets persistem após reiniciar o computador.
- A interface gráfica não requer conhecimento técnico para usar.

## Scope Boundaries

- **Fora do escopo**: suporte a macOS ou Linux.
- **Fora do escopo**: formatação rica (negrito, itálico) nos snippets expandidos — somente texto plano.
- **Fora do escopo**: variáveis dinâmicas (`{data}`, `{cursor}`) na v2 — podem ser adicionadas em versão futura.
- **Fora do escopo**: sincronização em nuvem dos snippets.
- **Fora do escopo**: o editor HTML do MeliText v1 não será mantido como parte deste produto.
- **Fora do escopo**: expansão em janelas UAC-elevadas (ex: Task Manager, apps rodando como Administrador) — limitação do AHK sem privilégio elevado.
- **Fora do escopo**: migração de snippets do MeliText v1 — usuários começam com biblioteca vazia.

## Key Decisions

- **AutoHotkey v2 (não v1)**: suporte nativo a JSON, GUI mais moderna e melhor manutenibilidade.
- **Arquivo JSON como store**: permite que a GUI e o script AHK compartilhem o mesmo estado sem depender de localStorage do browser ou banco de dados.
- **Trigger `/atalho` + Tab**: mantém consistência com o comportamento do v1 e evita expansões acidentais.
- **`SendText` para expansão** (não `Send`): trata todos os caracteres do snippet como texto literal, evitando que chaves `{}` e outros caracteres sejam interpretados como teclas especiais pelo AHK.
- **GUI nativa AHK**: elimina dependências externas de runtime — nenhuma biblioteca ou framework externo além do próprio AHK. A estrutura de arquivos (um ou dois `.ahk`) é decisão do planning.

## Dependencies / Assumptions

- AutoHotkey v2 deve estar instalado na máquina (download gratuito em autohotkey.com).
- O arquivo `snippets.json` e o script `.ahk` residem na mesma pasta.

## Outstanding Questions

### Resolve Before Planning
- [Afeta R6, R10][Técnico] Qual mecanismo usar para recarregar snippets após salvar na GUI? Opções: (a) `Reload` — reinicia o script transparentemente (~1-2s, perde ícone brevemente, simples); (b) teardown + re-registro via `Hotstring()` API — reload in-process, sem perda de ícone, mais complexo. A escolha impacta o critério de sucesso e a implementação de R6/R10.
- [Afeta Dependências][Produto] Distribuir como `.exe` compilado (via Ahk2Exe) ou como `.ahk` que exige AHK v2 instalado? `.exe` elimina a dependência de instalação e alinha com o critério "não requer conhecimento técnico". Trade-off: `.exe` requer re-compilação a cada atualização; `.ahk` é editável diretamente. Decidir antes de planejar o setup/distribuição.

### Deferred to Planning
- [Afeta R7][Técnico] Como abrir a GUI via ícone da system tray no AHK v2? (Menu de contexto do tray ou clique duplo)
- [Afeta R9][Técnico] A listagem de snippets na GUI usará `ListView` nativa do AHK ou controles customizados?

## Next Steps

-> `/ce-plan` para planejamento estruturado da implementação
