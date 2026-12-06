[English](Getting-Started) · **Português (Brasil)**

# Primeiros passos

## Instalar no OoT: overlay e mods independentes

Use os arquivos **`sdk-v1.0.0`** e as notas oficiais na [release `sdk-v1.0.0` do Link-Span](https://github.com/BaiterYamato/link-span/releases/tag/sdk-v1.0.0). Escolha o overlay somente para **Shipwright 9.3.0**, não o ZIP do SDK de autor. Confira os arquivos baixados com o [`SHA256SUMS.txt`](https://github.com/BaiterYamato/link-span/releases/download/sdk-v1.0.0/SHA256SUMS.txt) (`7b888143fe844059c7b82b62c21f54dc011fdd4c1a8067b54c0f2fa31cc38a05`):

| Download | Arquivo | SHA-256 |
|---|---|---|
| OoT Overlay — Windows | [`LinkSpan-Shipwright-9.3.0-Upstream-ecd889c20-layout-25059b7c-Win64-overlay.zip`](https://github.com/BaiterYamato/link-span/releases/download/sdk-v1.0.0/LinkSpan-Shipwright-9.3.0-Upstream-ecd889c20-layout-25059b7c-Win64-overlay.zip) | `dc31a0eb6fc5d00118ba1e3b09cb9017d3c4942aa78972726cdb7ee5473e2a18` |
| OoT SDK | [`LinkSpan-OoT-SDK-sdk-v1.0.0-layout-25059b7c-Win64.zip`](https://github.com/BaiterYamato/link-span/releases/download/sdk-v1.0.0/LinkSpan-OoT-SDK-sdk-v1.0.0-layout-25059b7c-Win64.zip) | `2913cf0f03fe3c3862611e2883095d74eb4b9533d5939d8f86068c3d778739d7` |
| Mod Examples — ZIP | [`LinkSpan-Mod-Examples-sdk-v1.0.0-Win64.zip`](https://github.com/BaiterYamato/link-span/releases/download/sdk-v1.0.0/LinkSpan-Mod-Examples-sdk-v1.0.0-Win64.zip) | `675e1534a513bfcf840585e8b3484b2387cd46f342f9c7acd24b0269b9ae077e` |
| Source | [`LinkSpan-Source-sdk-v1.0.0.zip`](https://github.com/BaiterYamato/link-span/releases/download/sdk-v1.0.0/LinkSpan-Source-sdk-v1.0.0.zip) | `46bad234e7ece1434793fc7c1512fd57488a35f804dd6f1f535651ef79d1869e` |

Commits pinados da `sdk-v1.0.0`: `core` [`7c011df84756`](https://github.com/BaiterYamato/link-span/commit/7c011df847564dc594f984c69ad6e2e2657a686f), `host` [`4b01102e0173`](https://github.com/BaiterYamato/Shipwright/commit/4b01102e017397a95396fa1060d94ad929b579f1), `examples` [`4a89e857cb42`](https://github.com/BaiterYamato/link-span-examples/commit/4a89e857cb429a4ca458112a59d4cc7c15403672).

1. Extraia o Shipwright 9.3.0 oficial (`SoH-Dewey-Alpha-Win64.zip`) numa pasta nova com caminho curto, como `C:\Jogos\SoH`. Use o fluxo normal de extração do Shipwright para gerar `oot.o2r` da sua própria ROM do jogo. Abra o jogo uma vez e feche.
2. Faça backup da pasta inteira. Guarde ao menos `Save/`, `shipofharkinian.json`, `mods/`, `soh.exe`, `soh.o2r` e `soh.symbols`.
3. Extraia `LinkSpan-Shipwright-9.3.0-Upstream-ecd889c20-layout-25059b7c-Win64-overlay.zip` na raiz do jogo. Troque **`soh.exe`, `soh.o2r` e `soh.symbols` juntos**.
4. Extraia o download **Mod Examples — ZIP** numa pasta separada e escolha os pacotes em `release-mods/`, `lua-oot/` ou `native-oot/`. Coloque apenas os ZIPs/.shipmod escolhidos em `mods/`, sem extrair esses pacotes. Os arquivos em `diagnostics/` provocam falhas de propósito e são somente para testes; `lua-mm/` contém exemplos exclusivos de MM. Abra `soh.exe` e confira os mods carregados ou recusados em `logs/Ship of Harkinian.log`.

```text
SoH/
├── soh.exe
├── soh.o2r
├── soh.symbols
├── oot.o2r              # gerado localmente pelo jogador
├── Save/
├── logs/
└── mods/               # pacotes escolhidos ou pastas de desenvolvimento
```

O Mod Examples ZIP da `sdk-v1.0.0` traz, em `release-mods/`, os **14 mods provados** para o SDK 1.0.0 (`api = ">=1.0.0 <2.0.0"`, layout portátil `25059b7c`): 13 mods `engine = "upstream"` (Detached Leaves, Fairy Light Color, Fly Camera, FogreMaster, Hat Physics, Hyrule Field Dynamic Vegetation, Impact Decals, LabPBR Kokiri Pilot, Persistent Debris, Policroma, Shaderpack Examples, Water Ripple e World Weather) mais `LinkSpan-NEI 0.3.26` (`engine = "extended"`). `README.txt` e `CATALOG.json` descrevem o resto do ZIP; o SDK de autor é um download à parte. Instale o que quiser; com `mods/` vazia ou só mods `upstream`, o host permanece no motor original do Shipwright 9.3.0.

Mods antigos do RC10 (como Unbound Framework, Dynamic Movement Remake, Mic Ocarina, Wind Waker Style e Shovel Demo) ficaram fora do corte `sdk-v1.0.0` e serão portados em uma rodada posterior.

A partir do NEI 0.3.24, os assets do NEI (modelos, ícones, texturas e nomes dos itens) vão dentro do pacote `LinkSpan-NEI-*.shipmod`, na pasta `assets/`. Não há nada a gerar nem a copiar: coloque o pacote em `mods/` e o coremod NEI monta os assets de dentro dele. Algumas texturas que são cópias exatas das do próprio jogo não estão no pacote; os modelos as leem do seu `oot.o2r` / `mm.o2r`. A pasta `nei-assets/` ao lado do jogo é só uma alternativa, usada quando o pacote não traz o núcleo. Pacotes NEI antigos (anteriores à 0.3.24, como o 0.3.23 do RC8) ainda dependem de um `nei-assets/nei-assets-core.o2r` gerado localmente; sem ele, só Roc's Feather e Roc's Cape ficam disponíveis. Sem o núcleo, a 0.3.24 se comporta do mesmo jeito.

## MM e launcher

MM precisa de um **host 2Ship2Harkinian com Link-Span integrado**. Um executável upstream comum não ganha o loader ao receber um ZIP de mod. Use a [integração do host](https://github.com/BaiterYamato/link-span/blob/main/docs/host-integration.pt-BR.md) documentada ou o [fork MM](https://github.com/BaiterYamato/2ship2harkinian). Gere `mm.o2r` pelo fluxo normal de extração do 2Ship, coloque os mods em `mods/` ao lado de `2ship.exe` e confira `logs/2 Ship 2 Harkinian.log`.

O overlay OoT `sdk-v1.0.0` não é um overlay MM (o MM fica fora do corte `sdk-v1.0.0`). Para instalar os dois hosts, siga o [guia do launcher](https://github.com/BaiterYamato/link-span/blob/main/docs/launcher.pt-BR.md). Um launcher empacotado usa `link-span.exe` e as pastas `hosts/oot/` e `hosts/mm/`; escolhe o jogo disponível ou oferece um seletor quando ambos estão presentes. Um mod com `requires_both_games = true` exige os dois jogos. Veja [Assets entre mundos](Cross-World-Assets-pt-BR) para os archives vizinhos.

## Atualizar ou voltar atrás

Feche o jogo antes. Mova o pacote antigo para fora de `mods/` e instale o novo; não deixe versões duplicadas. Vindo do RC10 ou anterior, troque **todos** os mods: a `sdk-v1.0.0` sobe a API para **1.0.0** (`>=1.0.0 <2.0.0`), ABI **1.4** e layout portátil **`25059b7c`** (`25059b7ca99130c28e83f99f08db451a752ecee3d5a5bf0e2341b9ca18dc2ae1`), então pacotes do RC10/RC9 não carregam nele. O NEI usa `host_layout_id` + `internal_access` + `patch-pins.json` (`20338ae784fc82e9e37828676e54c2cac5728c821f754f38afd12290cdfbec9d`) em vez de pinar apenas os bytes do executável.

Para voltar atrás, restaure o backup: os três arquivos do host juntos, os mods anteriores, saves e configuração. Um save mais novo ou um `shipofharkinian.json` migrado pode não funcionar num host anterior ou oficial.

Nenhuma ROM ou `oot.o2r`, `oot.otr` ou `mm.o2r` gerado pelo jogador é distribuído. [Solução de problemas](Troubleshooting-pt-BR) cobre a recuperação após crash.
