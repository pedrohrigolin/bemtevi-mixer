# Bemtevi Mixer

> **Language / Idioma:** [English](README.en.md) | **[🟢 Português]**

Eu estava precisando de um mixer de som para o XFCE, porque não gostava das opções nativas e não encontrei nada satisfatório. Como é uma aplicação simples de fazer — que qualquer IA consegue construir —, pedi para fazer e estou disponibilizando para quem passar pela mesma situação.

> **Nota sobre o desenvolvimento:** este projeto foi inteiramente desenvolvido com o auxílio de IA (**Claude** da Anthropic e **Gemini** do Google) — inclusive todos os ícones SVG foram criados pelo Gemini. Eu **não revisei o código** e não tenho experiência nesse tipo de aplicação. No entanto, o programa foi **amplamente testado** em vários cenários, hardwares, arquiteturas e combinações de sistema operacional e ambiente gráfico (veja [Ambientes Testados](#ambientes-testados)).

<p align="center">
  <img src="docs/preview_pt.png" alt="Interface do Bemtevi Mixer" width="480">
</p>

## Índice

- [O que ele faz](#o-que-ele-faz)
- [Ambientes Testados](#ambientes-testados)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Como Usar](#como-usar)
  - [Janela principal](#janela-principal)
  - [Teclado e mouse](#teclado-e-mouse)
  - [Linha de comando e instância única](#linha-de-comando-e-instância-única)
  - [Bandeja do sistema e popup de volume (XFCE)](#bandeja-do-sistema-e-popup-de-volume-xfce)
- [Autostart (XFCE)](#autostart-xfce)
- [Idioma](#idioma)
- [Como Funciona Internamente](#como-funciona-internamente)
  - [Arquivos instalados](#arquivos-instalados)
  - [Ícones próprios (SVG)](#ícones-próprios-svg)
  - [Detecção de dispositivos e nomes](#detecção-de-dispositivos-e-nomes)
  - [Compatibilidade GTK 3.18 e 3.20+](#compatibilidade-gtk-318-e-320)
- [Desinstalação](#desinstalação)
- [Licença](#licença)

---

## O que ele faz

O **Bemtevi Mixer** é um mixer de áudio leve escrito em Python e GTK3 para sistemas Linux com **PulseAudio** ou **PipeWire** (via camada de compatibilidade `pipewire-pulse`).

- **Interface escura própria** — barra de título integrada (`Gtk.HeaderBar`) e CSS com cores fixas, imune a temas claros ou escuros do sistema (evitando botões ou barra de título com fundo branco).
- **Controle de saídas de áudio** — lista todas as saídas disponíveis em cards individuais com slider de volume, botão de mute e troca de saída padrão com um clique (movendo automaticamente todos os aplicativos em reprodução para o novo dispositivo).
- **Controle por aplicativo** — volume e mute independentes para cada aplicativo que estiver reproduzindo som no momento.
- **Ícones SVG próprios** — 14 ícones vetoriais embutidos no pacote (sem depender do tema de ícones do sistema), cobrindo 5 estados de volume (`mutado`, `0% sem mute`, `baixo`, `médio` e `alto`) e tipos de dispositivo (HDMI, S/PDIF, Bluetooth, USB, P2/AV, fone/headset e caixa de som genérica).
- **Navegação fluida por teclado e mouse** — setas `↑`/`↓` navegam linearmente pelos controles (como `Shift+Tab` / `Tab`), setas `←`/`→` ajustam o volume de 1% em 1%, e o scroll do mouse/touchpad também atua em passos de 1%.
- **Bandeja do sistema e popup OSD no XFCE** — em sessões XFCE (X11), fixa um ícone dinâmico na bandeja do sistema com scroll de volume, menu de contexto e popup flutuante no canto superior direito quando o volume muda. Em outros ambientes (como KDE e GNOME), o ícone de bandeja é ignorado e o aplicativo se comporta como uma janela comum.
- **Atualização em tempo real** — escuta eventos do servidor de áudio em uma thread dedicada e reflete instantaneamente alterações feitas por teclas de mídia ou outros aplicativos.
- **Instância única e `--minimized`** — utiliza um socket Unix por usuário para garantir que apenas uma instância rode por vez, trazendo a janela para frente quando aberto novamente sem `--minimized`.
- **Suporte a Português e Inglês** — idioma detectado automaticamente a partir da variável `LANG`.
- **Compatível com sistemas antigos e atuais** — suporta desde Python 3.5 + GTK 3.18 (como Ubuntu Xenial 16.04) até distribuições modernas, com `pulsectl 24.12.0` já embutido no pacote `.deb`.

---

## Ambientes Testados

O Bemtevi Mixer foi testado na prática nas seguintes combinações (além de outras não listadas abaixo):

| Distribuição | Kernel | Ambiente Gráfico | Arquitetura |
|---|---|---|---|
| Ubuntu Xenial (16.04) | 3.4 | XFCE | ARM 32-bit |
| Debian Trixie (13) | 6.18 | KDE | x86 |
| Ubuntu Noble (24.04) | 6.17 | GNOME | x86 |
| Zorin OS | 6.18 | GNOME | x86 |
| Debian Trixie (13) | 6.18 | GNOME | ARM64 |
| Ubuntu Noble (24.04) | 6.18 | XFCE | ARM64 |

### Compatibilidade Geral

Embora os testes tenham sido feitos nos ambientes acima, por ser um pacote `Architecture: all` escrito em Python 3 + GTK3, o aplicativo **provavelmente funcionará** em qualquer combinação dentro dos requisitos abaixo:

| Componente | Compatibilidade Esperada |
|---|---|
| **Distribuições** | Ubuntu Xenial (16.04)+, Debian Stretch (9)+ e derivados (Zorin OS, Linux Mint, Armbian, etc.) |
| **Ambientes Gráficos** | XFCE, GNOME, KDE e derivados *(ícone de bandeja e popup OSD são exclusivos do XFCE em X11)* |
| **Kernel** | Linux 3.4+ |
| **Arquiteturas** | Qualquer arquitetura suportada pelo Python 3 / GTK3 (`x86`, `x86_64`, `ARM 32-bit`, `ARM64`, etc.) |
| **Servidor de Áudio** | PulseAudio ou PipeWire (com `pipewire-pulse`) |

---

## Requisitos

- **Servidor de áudio:** PulseAudio ou PipeWire com `pipewire-pulse`
- **Pacotes do sistema:**
  - `python3` (>= 3.5)
  - `python3-gi` (>= 3.18) ou `python3-gobject`
  - `gir1.2-gtk-3.0`
  - `python3-gi-cairo` (ou `python3-gi`)
  - `librsvg2-common` *(necessário para o `GdkPixbuf` decodificar os ícones `.svg`)*
- **`pulsectl`:** já vem embutido no pacote `.deb` (versão `24.12.0`, instalado em `/usr/lib/bemtevi-mixer`).

---

## Instalação

Baixe o arquivo [`bemtevi-mixer_1.0.0_all.deb`](https://github.com/pedrohrigolin/bemtevi-mixer/releases/download/v1.0.0/bemtevi-mixer_1.0.0_all.deb) e instale com `apt` (que resolve as dependências automaticamente, incluindo o `librsvg2-common`):

```bash
sudo apt install ./bemtevi-mixer_1.0.0_all.deb
```

Se preferir usar `dpkg` diretamente (ou para reinstalar a mesma versão por cima):

```bash
sudo dpkg -i bemtevi-mixer_1.0.0_all.deb
sudo apt -f install
```

> **Verificação de integridade:** o checksum **SHA256** de cada versão está disponível na [página de Releases](https://github.com/pedrohrigolin/bemtevi-mixer/releases) e pode ser conferido com `sha256sum bemtevi-mixer_1.0.0_all.deb`.

---

## Como Usar

### Janela principal

Abra o **Bemtevi Mixer** pelo menu de aplicativos ou pelo terminal:

```bash
bemtevi-mixer
```

A janela é dividida em duas seções:

- **SAÍDAS DE ÁUDIO:** exibe cada dispositivo de saída disponível. O dispositivo ativo aparece destacado com borda azul e a etiqueta `● ATIVO`. Nos demais dispositivos, o botão **Usar** troca a saída padrão do sistema e transfere automaticamente todos os aplicativos em reprodução para ela.
- **APLICATIVOS:** aparece automaticamente sempre que houver algum programa reproduzindo áudio, permitindo controlar volume e mute individualmente por aplicativo.

### Teclado e mouse

- **Setas `↑` / `↓`:** navegam de forma linear entre todos os elementos interativos (botão de mute → slider → botão Usar → próximo dispositivo), funcionando exatamente como `Shift+Tab` e `Tab`.
- **Setas `←` / `→` (com o slider em foco):** diminuem ou aumentam o volume de **1% em 1%**.
- **Scroll do mouse ou touchpad sobre o slider:** diminui ou aumenta o volume de **1% em 1%**.
- **Botão de mute (ícone de alto-falante):** alterna o estado mudo da saída ou do aplicativo.

### Linha de comando e instância única

O Bemtevi Mixer permite **apenas uma instância por usuário** (controlada via socket Unix em `/tmp/bemtevi-mixer-<UID>.sock`):

- `bemtevi-mixer` — abre a janela principal. Se já existir uma instância rodando (inclusive minimizada), traz a janela existente para o primeiro plano.
- `bemtevi-mixer --minimized` — inicia sem abrir a janela (pensado para o autostart no XFCE). Se já existir uma instância rodando, encerra silenciosamente sem abrir a janela.

### Bandeja do sistema e popup de volume (XFCE)

O ícone de bandeja e o popup de volume são ativados **apenas em sessões XFCE rodando sobre X11**. Em ambientes como KDE e GNOME, eles não são criados porque esses desktops já possuem controles integrados no painel — nesses ambientes, fechar a janela no `X` encerra o aplicativo normalmente.

No **XFCE**:

- **Clique esquerdo no ícone da bandeja:** abre ou traz a janela do mixer para frente.
- **Clique direito no ícone da bandeja:** abre o menu de contexto exibindo o dispositivo ativo e o volume atual, além das opções **Abrir mixer** e **Sair**.
- **Scroll sobre o ícone da bandeja:** ajusta o volume da saída padrão de **1% em 1%**.
- **Fechar a janela (`X`):** apenas oculta a janela para a bandeja, mantendo o mixer rodando em segundo plano. Para encerrar de vez, use **Sair** no menu da bandeja.
- **Popup de volume:** quando o volume ou estado de mute da saída padrão muda, um pequeno popup escuro aparece no canto superior direito por 5 segundos (ou até clicar no `✕`), atualizando seu ícone dinamicamente conforme o nível de volume.

---

## Autostart (XFCE)

O pacote já inclui um arquivo `.desktop` pronto para inicialização automática em `/usr/share/bemtevi-mixer/bemtevi-mixer-autostart.desktop`, configurado com `--minimized` e `OnlyShowIn=XFCE;` (evitando iniciar um processo oculto caso a máquina também tenha outros ambientes gráficos).

**Para habilitar para todos os usuários do sistema:**

```bash
sudo cp /usr/share/bemtevi-mixer/bemtevi-mixer-autostart.desktop /etc/xdg/autostart/bemtevi-mixer.desktop
```

**Para habilitar apenas para o seu usuário:**

```bash
mkdir -p ~/.config/autostart
cp /usr/share/bemtevi-mixer/bemtevi-mixer-autostart.desktop ~/.config/autostart/bemtevi-mixer.desktop
```

**Para desabilitar:**

```bash
sudo rm -f /etc/xdg/autostart/bemtevi-mixer.desktop
# ou, se instalado apenas para o usuário:
rm -f ~/.config/autostart/bemtevi-mixer.desktop
```

---

## Idioma

O idioma da interface é detectado automaticamente a partir da variável de ambiente `LANG`:

- Sistemas com `LANG` começando em `pt` (ex.: `pt_BR.UTF-8`) exibem a interface em **Português**.
- Qualquer outro valor usa **Inglês** como padrão.

Para testar ou forçar um idioma específico ao abrir pelo terminal:

```bash
LANG=en_US.UTF-8 bemtevi-mixer
LANG=pt_BR.UTF-8 bemtevi-mixer
```

---

## Como Funciona Internamente

### Arquivos instalados

O pacote `.deb` instala os seguintes arquivos:

| Caminho | Finalidade |
|---|---|
| `/usr/local/bin/bemtevi-mixer` | Executável principal em Python 3 |
| `/usr/lib/bemtevi-mixer/pulsectl/` | Biblioteca `pulsectl 24.12.0` embutida |
| `/usr/share/bemtevi-mixer/icons/*.svg` | 14 ícones SVG próprios carregados via `GdkPixbuf` com cache |
| `/usr/share/bemtevi-mixer/bemtevi-mixer-autostart.desktop` | Modelo `.desktop` para autostart minimizado no XFCE |
| `/usr/share/applications/bemtevi-mixer.desktop` | Atalho do menu de aplicativos |

### Ícones próprios (SVG)

Os ícones são carregados diretamente de `/usr/share/bemtevi-mixer/icons/` com `GdkPixbuf.Pixbuf.new_from_file_at_scale` e mantidos em cache em memória por `(arquivo, tamanho)` para evitar releituras do disco. Caso algum arquivo não esteja disponível, o código faz fallback automático para ícones do tema do sistema.

- **Aplicativo:** `bemtevi_mixer.svg` (ícone da janela, `HeaderBar` e `.desktop`)
- **Estados de volume (sliders, bandeja e popup):**
  - `volume_mute.svg` — áudio mutado
  - `volume_none.svg` — volume em `0%` (sem estar mutado)
  - `volume_low.svg` — `1%` a `32%`
  - `volume_medium.svg` — `33%` a `65%`
  - `volume_high.svg` — `66%` a `100%`
- **Dispositivos e aplicativos:** `device_hdmi.svg`, `device_spdif.svg`, `device_bluetooth.svg`, `device_usb.svg`, `device_p2.svg`, `device_headphone.svg`, `device_soundbox.svg` e `device_generic.svg`

### Detecção de dispositivos e nomes

- **Ícone da saída (`_sink_icon`):** inspeciona nome, descrição, `device.bus`, `device.form_factor` e porta ativa na seguinte ordem de prioridade: HDMI → S/PDIF → Bluetooth (`bluez`) → USB → Conector AV/P2 (`audiocodec` / `conectorav`) → Fone/Headset → `device_soundbox.svg` (fallback).
- **Nome amigável (`_friendly_name`):** simplifica nomes técnicos comuns (HDMI, S/PDIF, Conector AV) e, para dispositivos Bluetooth, busca o nome comercial em `device.alias` / `device.description` (rejeitando endereços MAC e nomes genéricos com `bluez`, com fallback sequencial `Bluetooth 1`, `Bluetooth 2`, etc.).
- **Ícone de aplicativos:** usa `application.icon_name` ou o nome do binário (Brave, Chrome, Firefox, Spotify) quando presente no tema de ícones do sistema; caso contrário, usa `device_generic.svg`.

### Compatibilidade GTK 3.18 e 3.20+

O método `_get_css()` detecta a versão do GTK em tempo de execução e aplica seletores compatíveis tanto com o **GTK 3.18** (`GtkButton`, `GtkHeaderBar`, `GtkMenuItem`, propriedades `-GtkWidget-*`) quanto com o **GTK 3.20+** (`button`, `headerbar`, `scrollbar`, `menuitem`), com prioridade `STYLE_PROVIDER_PRIORITY_USER` e `gtk-application-prefer-dark-theme = True`.

Para evitar engasgos ao ajustar o volume rapidamente, as alterações feitas pelo usuário na UI são enviadas imediatamente ao PulseAudio usando os descritores de sink/stream em cache (com fallback automático caso fiquem obsoletos), enquanto os eventos de retorno do servidor passam por um debounce de `35 ms` antes de atualizar a interface.

---

## Desinstalação

Para remover o pacote instalado via `.deb`:

```bash
sudo apt remove bemtevi-mixer
```

Se você habilitou o autostart, remova também o atalho correspondente:

```bash
sudo rm -f /etc/xdg/autostart/bemtevi-mixer.desktop
rm -f ~/.config/autostart/bemtevi-mixer.desktop
```

---

## Licença

Este projeto está licenciado sob a **Licença MIT** — veja o arquivo [LICENSE](LICENSE) para mais detalhes. A biblioteca `pulsectl` embutida no pacote `.deb` também é distribuída sob a licença MIT (detalhes em `/usr/share/doc/bemtevi-mixer/copyright`).
