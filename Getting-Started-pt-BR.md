[English](Getting-Started) · **Português (Brasil)**

# Primeiros passos

## Instalar no OoT: overlay e mods independentes

Use os arquivos **`sdk-v1.0.0`** e suas notas de release no [release do Link-Span](https://github.com/BaiterYamato/link-span/releases/tag/sdk-v1.0.0) *(os links diretos de download e o `SHA256SUMS.txt` ficam ativos assim que a release `sdk-v1.0.0` for publicada)*. Escolha o overlay somente para **Shipwright 9.3.0**, não o ZIP do SDK de autor. Confira os arquivos baixados com o `SHA256SUMS.txt` da release.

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

Feche o jogo antes. Mova o pacote antigo para fora de `mods/` e instale o novo; não deixe versões duplicadas. Vindo do RC10 ou anterior, troque **todos** os mods: a `sdk-v1.0.0` sobe a API para **1.0.0** (`>=1.0.0 <2.0.0`), ABI **1.4** e layout portátil **`25059b7c`**, então pacotes do RC10/RC9 não carregam nele. O NEI usa `host_layout_id` + `internal_access` + `patch-pins.json` (`20338ae7…`) em vez de pinar apenas os bytes do executável.

Para voltar atrás, restaure o backup: os três arquivos do host juntos, os mods anteriores, saves e configuração. Um save mais novo ou um `shipofharkinian.json` migrado pode não funcionar num host anterior ou oficial.

Nenhuma ROM ou `oot.o2r`, `oot.otr` ou `mm.o2r` gerado pelo jogador é distribuído. [Solução de problemas](Troubleshooting-pt-BR) cobre a recuperação após crash.
