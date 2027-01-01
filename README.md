![Fire Emblem: A Espada do Selo · Tradução PT-BR · Setor 16](docs/img/capa.png)

# Fire Emblem: A Espada do Selo (PT-BR)

Tradução de **Fire Emblem: Fuuin no Tsurugi** (Game Boy Advance, Nintendo e
Intelligent Systems, 2002) para o português do Brasil, feita pelo **Setor 16**.
Em português, **Fire Emblem: A Espada do Selo**, o nome que o pergaminho da
tela-título mostra.

**[Baixar a versão mais recente (Releases)](../../releases/latest)**

O pacote traz o patch em BPS, o `LEIAME.txt` com todas as instruções e
alguns prints. Nenhum arquivo do jogo é distribuído: você aplica o patch na
sua própria ROM japonesa.

## O que foi traduzido

- Todo o texto do jogo, a partir do japonês: diálogos, conversas de apoio,
  epílogos, menus, itens, armas, classes, descrições, janelas de ajuda e
  mensagens de batalha.
- A lenda da abertura, que tem fonte própria, e a narração do jogo novo, que
  é imagem, com acentos desenhados no mesmo traço da letra original.
- Gráficos com texto, na letra de cada um: tela-título, menu principal,
  Extras, títulos dos 44 capítulos, faixas de turno, status, lista de
  unidades, preparação, mapa-múndi, Mapa Desafio, Arena de Conexão,
  batalha (PRE, DAN, SEM DANO!, ERROU, Novo nível!), fim de jogo, as
  narrações do final e a demonstração de classes da tela inicial.
- A fonte ganhou á à â ã é ê í ó ô õ ú ç, também em maiúsculas.
- Os créditos finais ganharam o bloco da tradução.

O texto foi traduzido do original japonês, que decide o sentido quando o
inglês diverge. Os nomes de lugar seguem o patch em inglês. As decisões de
tradução estão na seção 5 do [LEIAME.txt](LEIAME.txt).

## Como aplicar

Você precisa da ROM japonesa **Fire Emblem - Fuuin no Tsurugi (Japan)**, sem
nenhum patch:

| | CRC32 | SHA-1 |
|---|---|---|
| Original (`.gba`, 8.388.608 bytes) | `D38763E1` | `a57095da867de4d585c33d4394712986245fe6ca` |
| Traduzida v1.3.5 (9.709.204 bytes) | `BF353E86` | `0c356978c057a700e248d2f29cae10d167bb047f` |
| Traduzida v1.3.4 (9.694.224 bytes) | `694E63E5` | `cda07ebdc96187726f71659a4483118ed94462a6` |
| Traduzida v1.3.3 (9.674.320 bytes) | `57753E13` | `92fb098099dc19bf8b47e94e7752d0c3cf7a229f` |
| Traduzida v1.3.2 (9.672.488 bytes) | `8618EBED` | `3652d8b75e87c3492672ce86dc0992b4a03d58af` |
| Traduzida v1.3.1 (9.658.508 bytes) | `D41E95A0` | `8aec86719538e02d0e00db6261b304d2076c8424` |
| Traduzida v1.3 (9.658.508 bytes) | `B2FBB966` | `32cc036a145c7f3a5edc1f5061309ba84561a67c` |
| Traduzida v1.2.2 (9.551.704 bytes) | `2A3EB340` | `5ce957f33531a8b036d8da7094b594f88ebda5ef` |
| Traduzida v1.2.1 (9.551.704 bytes) | `30F73CF7` | `34cdaa9e8b6e42a08aeb673c7534464cb615d5b8` |
| Traduzida v1.2 (9.443.973 bytes) | `62C27969` | `a21d34f51e793f71eed9e314be461d46cd9c8e1b` |
| Traduzida v1.1 (9.401.740 bytes) | `2BE05426` | `2505fe0a2a300a4d91aa4354b993dc030d78c1ad` |

Aplique o `.bps` com o [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
(no navegador) ou o Flips. A ROM com o patch em inglês **não** serve. O passo a
passo está no LEIAME.

## Uso de inteligência artificial

A tradução foi feita com ajuda de IA, sob direção e revisão humana:

- **Claude (Anthropic), modelos Opus e Sonnet:** engenharia reversa e
  ferramentas; primeira versão da tradução, em lotes, a partir do japonês;
  harmonização dos termos; conferência de cada apontamento dos revisores
  contra o japonês; gráficos redesenhados com as letras originais.
- **Gemini e DeepSeek:** segunda opinião sobre cada lote da tradução e parte
  das rodadas de revisão.
- **Kimi (pelo OpenCode):** revisão de fidelidade ao japonês e de gramática.
- **Revisão humana (Epion, Setor 16):** todas as decisões de nomes, termos,
  tratamentos e adaptações, a revisão e os testes.

A revisão em jogo **não é total**: o jogo ainda não foi zerado com a
tradução. Achou um erro? [Abra uma issue](../../issues) dizendo onde foi e,
se puder, com um print.

## Créditos

- **Epion (Setor 16):** tradução, direção do projeto, revisão e testes.
- **Gringe, tabachanker, bookofholsety, bartre, Barth e DrPikachu:** patch em
  inglês v1.2.1. O motor de texto, a fonte latina e as janelas alargadas dele
  são a base técnica desta tradução.
- **FireLizard:** tradução literal do roteiro, consultada como referência.
- **Pique:** tradução anterior para o português, consultada como comparação.
  O texto dela não foi usado.

O conteúdo próprio deste repositório está sob a [licença MIT](LICENSE).
Fire Emblem e todo o conteúdo do jogo pertencem aos seus donos (Nintendo e
Intelligent Systems). Esta é uma tradução de fã, sem fins lucrativos e sem
relação com eles.

---

### English

Brazilian Portuguese translation of *Fire Emblem: Fuuin no Tsurugi* (Game Boy
Advance) by Setor 16, translated from the original Japanese script; place
names follow the English fan translation. Built on top of the English patch
v1.2.1 (Gringe and team), whose text engine, font and widened windows it
reuses. Download the BPS patch from [Releases](../../releases/latest) and
apply it to the clean Japanese ROM *Fire Emblem - Fuuin no Tsurugi (Japan)*
(CRC32 `D38763E1`). Made with AI assistance (Claude for reverse engineering,
tools, first-pass translation, graphics and review; Gemini, DeepSeek and Kimi
for second opinions and review rounds) under human direction and review; the
game has not been beaten with the patch yet. No game data is included.
