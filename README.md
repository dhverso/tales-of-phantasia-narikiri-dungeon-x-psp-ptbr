![Tales of Phantasia: Narikiri Dungeon X — Tradução PT-BR](imagens/banner.png)

# ⚔️ Tales of Phantasia: Narikiri Dungeon X (PSP) — Tradução PT-BR

![Idioma](https://img.shields.io/badge/idioma-Portugu%C3%AAs%20(BR)-009c3b)
![Plataforma](https://img.shields.io/badge/plataforma-PSP-2f7fb5)
![Versão do jogo](https://img.shields.io/badge/vers%C3%A3o%20do%20jogo-Jap%C3%A3o-555)
![Release](https://img.shields.io/github/v/release/dhverso/tales-of-phantasia-narikiri-dungeon-x-psp-ptbr?include_prereleases&label=patch)
![Uso](https://img.shields.io/badge/uso-n%C3%A3o--comercial-c0392b)

Tradução de fã do **Tales of Phantasia: Narikiri Dungeon X** (PSP, versão japonesa).
**Os dois jogos do disco em português do Brasil:** o **Narikiri Dungeon X** e o **Tales of Phantasia X** (*Cross Edition*), com
história, diálogos, conversas opcionais, menus, artes, itens, legendas das lutas e imagens com texto.

*Feita por fãs, para fãs. Sem fins lucrativos e sem nenhuma ligação com a Bandai Namco (veja o aviso legal no fim desta página).*

> ✅ O jogo inteiro está traduzido. Se achar algum problema, abra uma [issue](../../issues).

## 🖼️ Imagens

### Tales of Phantasia X

| | |
|---|---|
| ![Tela de título](imagens/fotos/01.jpg) | ![Abertura com a letra da música](imagens/fotos/02.jpg) |
| Tela de título | Abertura com a letra da música |
| ![Luta com legenda](imagens/fotos/03.jpg) | ![Cena da história](imagens/fotos/04.jpg) |
| Luta com legenda | Cena da história |
| ![Menu](imagens/fotos/05.jpg) | ![Conversa no mapa-múndi](imagens/fotos/06.jpg) |
| Menu | Conversa no mapa-múndi |

### Narikiri Dungeon X

| | |
|---|---|
| ![Tela de título](imagens/fotos/07.jpg) | ![Abertura com a letra da música](imagens/fotos/08.jpg) |
| Tela de título | Abertura com a letra da música |
| ![Cena da história](imagens/fotos/09.jpg) | ![Conversa opcional](imagens/fotos/10.jpg) |
| Cena da história | Conversa opcional |
| ![Fim da luta](imagens/fotos/12.jpg) | |
| Fim da luta | |

## 📥 Download

**[⬇️ Baixar a tradução](../../releases/latest)** (página da versão mais recente). Dentro do zip vêm um patch (`.xdelta`), que traduz
os dois jogos de uma vez, e um guia `LEIA-ME.txt`. Como aplicar: veja **💾 Instalação** abaixo.

## 🎮 O que foi traduzido

- **História e diálogos** dos dois jogos, com os moradores, as missões e as cenas opcionais.
- **Conversas opcionais:** as do Narikiri e as 258 do mapa do Phantasia X. Estas só têm voz no original e ganharam legenda.
- **Lutas:** legenda para as falas dos personagens, que no original só se ouvem.
- **Menus, artes, magias, itens, trajes, receitas, títulos, monstros e tutoriais**, com as descrições.
- **Imagens com texto:** tela de título, palavras da luta, placas dos lugares e mapa-múndi.
- **Vídeos:** as duas aberturas mostram a letra da música em português.
- **Acentos:** as letras dos dois jogos ganharam os acentos do português, inclusive na tela de dar nome ao herói.

### Alguns exemplos

- **Artes:** *魔神剣 → Presa Demoníaca · 虎牙破斬 → Presa do Tigre · 鳳凰天駆 → Fênix Ascendente*
- **Magias:** *ファイアボール → Bola de Fogo · サンダーブレード → Lâmina de Trovão · インデグニション → Indignação*
- **Itens:** *アップルグミ → Goma de Maçã · ミラクルグミ → Goma Milagrosa*
- **O texto foi traduzido do japonês**, e os nomes são os mesmos nos dois jogos.

## 🚫 O que não foi traduzido (de propósito)

| O quê | Por quê |
|---|---|
| Nomes próprios (Cless, Mint, Dio, Mel, Dhaos…) e "GRADE" | São nomes, e GRADE é o termo usado na série. |
| Vozes | Continuam em japonês, com as falas em português na tela. |
| Nomes das artes gritados na luta | Ficam sem legenda, porque o letreiro do jogo já mostra o nome em português. |
| Logotipos e títulos dos jogos | São marcas. O que estava em japonês aparece em letras latinas. |
| Créditos da equipe e títulos das músicas do Modo de som | São nomes de pessoas e de faixas. |

**Pode aparecer em japonês:** o nome de alguns moradores do Narikiri Dungeon X, acima da fala. A fala deles está em português. Se
encontrar um, mande um print numa [issue](../../issues).

## 💿 O que você precisa

- A sua **própria cópia** do jogo, versão **japonesa** (ULJS-00293) de PSP, em formato `.iso`. **Este projeto não distribui o jogo.**
  É a única versão que existe, porque o jogo nunca saiu no Ocidente.
- O emulador **[PPSSPP](https://www.ppsspp.org)**. A tradução foi feita e testada nele e **não foi testada num PSP de verdade**.

Confira se a sua ISO é a original. Uma ISO já traduzida para outro idioma não serve.

| | Japonesa (ULJS-00293) |
|---|---|
| CRC32 | `4841790E` |
| MD5 | `aa49c716783766aa5913e6a5ca8bb822` |
| SHA-1 | `a8ba8878c6d626806518b8a538d19094e1062ca9` |
| Tamanho | 1.171.161.088 bytes |

## 💾 Instalação

Aplique o `.xdelta` na sua ISO. O resultado é uma ISO nova, um pouco maior; guarde a original.

- **🖥️ No PC:** use o [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher): em *Original file* escolha a sua ISO, em
  *XDelta patch* escolha o `.xdelta` e clique em *Apply patch*. Ele grava por cima do arquivo escolhido, então **trabalhe numa
  cópia** da ISO.
- **⌨️ Pela linha de comando:** `xdelta3 -d -s "original.iso" ARQUIVO.xdelta "Tales of Phantasia X PT-BR.iso"` (troque
  `ARQUIVO.xdelta` pelo nome do arquivo que veio no zip)
- **🎮 Onde jogar:** abra a ISO nova no PPSSPP e escolha um dos dois jogos no menu. No PPSSPP do celular, aplique o patch no
  computador e copie a ISO nova para o celular (a tradução não foi testada no celular).
- **Para atualizar** a partir de uma versão anterior, aplique o patch novo na **ISO original**, não na já traduzida.

## 🔒 Segurança

- Baixe a tradução **só pela página de [Releases](../../releases) deste repositório**.
- Faça backup do seu save antes de jogar.
- A tradução muda os programas do jogo (`EBOOT.BIN` e `top.prx`), porque é neles que ficam os menus, as letras e as legendas das lutas.
- **RetroAchievements:** como o `EBOOT.BIN` muda, as conquistas **não são reconhecidas** com a tradução.

## ❓ Não funcionou?

| Sintoma | Causa provável |
|---|---|
| O programa diz que o arquivo não confere | A ISO foi modificada ou já está traduzida. Confira o CRC32 ou o MD5 acima. Se deu erro, apague o arquivo incompleto que sobrou. |
| O seu jogo está em `.cso` ou `.chd` | O patch não aplica direto nesses formatos. Converta para `.iso`, confira o CRC32 e só então aplique. |
| Tela preta no fim da abertura do Tales of Phantasia X | Aperte START. O jogo original também faz isso no PPSSPP. |
| O Tales of Phantasia X trava ao entrar | Desligue os *cheats* do emulador, principalmente o de 60 FPS nas lutas. Ele trava também o jogo original. |
| Menus serrilhados ou com cortes nas letras | É a ampliação de texturas do PPSSPP. Desligue em *Gráficos*. |
| Textos em japonês ou letras trocadas | Você carregou um *save state* do emulador. Feche o jogo, abra de novo e continue pelo save feito no próprio jogo. |
| Travamento em outro lugar | Abra uma issue dizendo onde aconteceu e em qual aparelho ou emulador. |

## 🐞 Achou um erro?

Abra uma [issue](../../issues/new/choose) usando o formulário "Erro na tradução". Informe a versão do patch, o lugar do
jogo e, se puder, mande um print. Toda correção de português também é bem-vinda.

## 🙏 Créditos

- **Tradução, revisão e ferramentas:** [DHverso](https://github.com/dhverso).
- **Acompanhe o DHverso:** [site](https://dhverso.com.br), [YouTube](https://www.youtube.com/@dhversobr) e [X](https://x.com/dhverso).
- **Fontes livres** usadas no banner e nas imagens do jogo: Cinzel, Arimo e Comic Neue (licença OFL).

**Como foi feita:** a tradução usou ferramentas de IA, com revisão, a partir do texto em japonês, com o contexto da história e o
jeito de falar de cada personagem. Se achar uma frase estranha, abra uma [issue](../../issues), porque toda sugestão ajuda.

## ⚖️ Aviso legal e uso

- Esta é uma **tradução feita por fãs, para fãs**, **sem fins lucrativos**.
- **Não temos nenhuma ligação** com a Bandai Namco, a Sony ou qualquer outra empresa envolvida no jogo. O projeto não é
  oficial, nem aprovado ou apoiado por elas.
- *Tales of Phantasia: Narikiri Dungeon X* e todos os nomes, marcas e personagens pertencem aos seus donos (© Kosuke Fujishima,
  © Bandai Namco).
- O pacote contém **só o patch (`.xdelta`)** com as diferenças da tradução e **não funciona sem uma cópia do jogo
  original**. O jogo não é distribuído aqui: não peça nem compartilhe ISOs neste repositório.
- Pode usar e compartilhar o patch à vontade. Ele **não pode ser vendido** nem monetizado. Se alguém cobrou por ele, você foi
  enganado. Veja [LICENSE.txt](LICENSE.txt).
- Se você é detentor de algum direito e quer que algo seja retirado, abra uma issue ou entre em contato pelo GitHub.

Apoie a franquia comprando os jogos oficiais.
