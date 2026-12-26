# Como se localizar neste repo

Este repo guarda o **estado** dos estudos. Há **um papel só: a tutora** (skill `tutora-de-estudos`). Desde 2026-11-09 o estudo é **aprofundado e consolidado**: um roadmap único montado dos sumários de todos os livros baixados, em que cada unidade junta os capítulos de vários livros sobre o mesmo assunto, e o ciclo ler → planejar → ensinar → testar. Nada do que importa vive na conversa.

## 1. Primeiro, sempre
1. `git pull --rebase`; leia o `PROGRESSO.md` (raiz, arquivo único do acompanhamento): § Frentes e § Próximo passo.
2. Linha `ativo desde <data-hora>` pode ter outra sessão: mostre ao usuário e pergunte; confirmado que não há, registre `assumido de sessão anterior sem parada em <data-hora>` no § Próximo passo do `PROGRESSO.md`.
3. Carregue a skill `tutora-de-estudos` e siga-a. **Ler não é acreditar:** confira no disco o que os arquivos afirmam.
4. Marque `ativo desde <data-hora agora>` na linha da frente (`PROGRESSO.md` § Frentes), commit e push.

## 2. Onde está o quê
- `PROGRESSO.md` — todo o acompanhamento (frentes, calibragem, pendentes, construção do roadmap, faltam baixar).
- `roadmap/ASSUNTOS.md`, `roadmap/mapa/`, `roadmap/<topico>/ROADMAP.md`, `roadmap/ORDEM.md` — o roadmap.
- `roadmap/unidades/U<nnn>.md` (planos), `roadmap/MUDANCAS.md` (correções do roadmap).

## 3. Contexto
A compactação automática está ligada neste repo (`.claude/settings.local.json`). Antes de compactar: `PROGRESSO.md` e o arquivo em edição em dia, e commit. Depois: releia o `PROGRESSO.md` (§ Frentes, § Próximo passo, calibragem em curso).

## 4. Protocolo de parada (antes de qualquer `/clear` ou ao encerrar)
1. `PROGRESSO.md`: Próximo passo (com a pergunta pendente, se parou no meio de uma fase), calibragem e placar em dia (seção vazia diz "nenhum"). Construção do roadmap em curso: § Construção do roadmap do mesmo arquivo.
2. Linha da frente no § Frentes → `parado`.
3. `git add` arquivo a arquivo (nunca `-A`), commit, `git pull --rebase`, `git push`. Só diga que parou depois de ver o push concluir.

## 5. Nunca
- Versionar PDF, transcrição, áudio, segredo ou dado pessoal de terceiros.
- Escrever no estado de uma sessão `ativa` de outra sem a confirmação do usuário (§1).

## 6. Modo tutor aqui
O `MODO-TUTOR.md` deste repo prevalece sobre a skill da casa `padrao-modo-tutor` (aqui a tutora ensina o tempo todo pelo **modelo conceitual**; a da casa é para operador decidir). Sempre ativo, sem anúncio.
