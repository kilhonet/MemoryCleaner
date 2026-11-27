# MemoryCleaner

**Limpador de memória leve e gratuito para Windows: libera memória com um clique e limpa sozinho nas condições que você definir.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · Português (Brasil) · [Français](README.fr.md)

> Este documento é uma tradução. Em caso de divergência, a [versão em coreano](README.ko.md) prevalece.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(64--bit)-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/memorycleaner?lang=pt)

![Tela do MemoryCleaner](images/memorycleaner-en.webp)

## Visão geral

O MemoryCleaner mostra quanta memória está em uso agora e, com um só clique em **Limpar memória**, recupera o cache que o Windows mantém guardado e a memória que os programas abertos não estão usando no momento.

Você pode configurá-lo para limpar sozinho quando o uso de memória fica alto, em intervalos fixos, ou quando o cache se acumula e falta memória livre. Enquanto um jogo ou vídeo roda em tela cheia, ele pula a limpeza para não atrapalhar.

Ao fechar a janela, ele vai para a área de notificação (bandeja do sistema) e continua trabalhando em silêncio. Depois que a janela fecha, o MemoryCleaner libera também toda a memória que ela usava, então, esperando na bandeja, ocupa só cerca de 1 MB.

## Principais recursos

- **Limpeza com um clique** — Limpe a memória com o botão **Limpar memória** ou com um só clique no ícone da bandeja.
- **Escolha o que limpar** — Escolha você mesmo as áreas: cache de arquivos, conjunto de trabalho, lista de espera, cache do registro, combinação de memória e mais.
- **Limpeza automática** — Limpa quando o uso da memória física · virtual · do conjunto de trabalho passa de um limite, ou em intervalos fixos.
- **Anti-travadas em jogos** — Quando o cache (a lista de espera) se acumula e falta memória livre, esvazia só o cache.
- **Detecção de tela cheia** — Pula a limpeza automática enquanto um jogo, vídeo ou apresentação está em tela cheia.
- **Estado da memória** — Veja memória física, memória virtual, conjunto de trabalho e cache na tela inicial e no ícone da bandeja.
- **Leve** — Um único executável de cerca de 100 KB que usa só cerca de 1 MB enquanto espera na bandeja.
- **22 idiomas** — Coreano · inglês · japonês · chinês (simplificado · tradicional) · alemão · francês · espanhol · italiano · português (Brasil · Portugal) · russo · holandês · sueco · dinamarquês · norueguês · árabe · polonês · turco · indonésio · vietnamita · hindi.

## Download / Instalação

| Tipo | Link |
|---|---|
| Instalador | [Download](https://down.kilho.net/memorycleaner?lang=pt) |
| Portátil (ZIP) | [Download](https://down.kilho.net/memorycleaner?lang=pt&nosetup) |

O instalador abre o MemoryCleaner assim que a instalação termina e ativa **Iniciar com o sistema**, para que ele inicie na bandeja toda vez que você entrar no Windows. Na versão portátil, descompacte o ZIP e execute `MemoryCleaner.exe`. As duas versões têm os mesmos recursos.

Limpar a memória exige direitos de administrador, então o Windows mostra um pedido de permissão ao executar. Clique em **Sim**.

## Como usar

### Primeiros passos

1. Execute o MemoryCleaner e clique em **Sim** no pedido de permissão de administrador.
2. **Início** mostra o uso da memória física em barra e números, com memória virtual · conjunto de trabalho · cache logo abaixo. Os valores são atualizados a cada segundo.
3. Clique em **Limpar memória**; o botão muda para **Limpando** e, quando termina, você já vê o uso menor.
4. Para que ele limpe sozinho, clique em **Config.** e ative as condições que quiser em **Limpeza automática**.
5. Fechar a janela mantém o MemoryCleaner rodando na bandeja. Clique no ícone para abrir a janela de novo.

### Organização da tela

**Botões de cima**

| Elemento | Função |
|---|---|
| **Início** | A tela principal, com o estado da memória e o botão **Limpar memória** |
| **Config.** | Limpeza automática · Itens a limpar · Geral |
| **Doar** | Abre a página de doação |
| Logotipo KILHO.net | Abre a página de apresentação do MemoryCleaner |

**Início**

| Elemento | Conteúdo |
|---|---|
| Barra | Uso da memória física |
| **Física** | Usada / total (MB) e porcentagem de uso |
| **Virtual** | Uso da memória virtual, incluindo o arquivo de paginação |
| **Working set** | Memória ocupada pelos programas abertos, e sua proporção |
| **Em cache** | Memória que o Windows guarda como cache (o mesmo valor de "Em cache" no Gerenciador de Tarefas) e sua proporção da memória física |
| **Limpar memória** | Limpa na hora. Muda para **Limpando** enquanto trabalha |

**Config.**

| Grupo | Itens |
|---|---|
| **Limpeza automática** | **Limpar se o uso da memória física passar de (%)** · **Limpar se o uso do arquivo de paginação passar de (%)** · **Limpar se o uso total do working set passar de (%)** · **Limpar automaticamente a cada intervalo (minutos)** · **Limpar memória em cache (lista de espera) (anti-travamento)** · **Não limpar em tela inteira** |
| **Itens a limpar** | **Cache de arquivos** · **Working set** · **Lista de espera (baixa prioridade)** · **Cache do registro** · **Combinar memória** · **Lista de espera \*** · **Lista de páginas modificadas \*** |
| **Geral** | **Iniciar com o sistema** · **Limpar ao clicar no ícone da bandeja** |
| Embaixo | Versão atual e botão **Padrão** |

**Ícone da bandeja**

| Ação | Resultado |
|---|---|
| Passar o mouse | Uso da memória física · virtual · do conjunto de trabalho |
| Clique esquerdo | Abre a janela (limpa na hora se **Limpar ao clicar no ícone da bandeja** estiver ativado) |
| Clique direito | **MemoryCleaner** (abrir a janela) · **Criado por Kilho** (página de apresentação) · **Sair** |

Durante a limpeza, o ícone da bandeja muda de aparência, então você sabe que ele está trabalhando sem abrir a janela.

**Itens a limpar** — o que cada um libera

| Item | O que libera | Padrão |
|---|---|---|
| **Cache de arquivos** | O cache que o Windows acumula ao ler e gravar arquivos | Ativado |
| **Working set** | A memória que os programas abertos não estão usando no momento | Ativado |
| **Lista de espera (baixa prioridade)** | A parte do cache com menos chance de ser usada de novo | Ativado |
| **Cache do registro** | O cache acumulado ao ler o registro | Ativado |
| **Combinar memória** | Junta conteúdos de memória idênticos em um só para liberar espaço | Ativado |
| **Lista de espera \*** | Todo o cache | Desativado |
| **Lista de páginas modificadas \*** | A memória esperando para ser gravada no disco | Desativado |

Os itens marcados com `*` podem causar travadinhas breves em jogos ou ao reproduzir vídeo, por isso vêm desativados.

### O que fazer quando…

**Quer limpar a memória agora**
Clique em **Limpar memória** no **Início**. O botão muda para **Limpando** enquanto trabalha e volta para **Limpar memória** ao terminar. Clique quando o PC estiver pesado depois de muitos programas abertos por muito tempo, ou logo antes de abrir um jogo grande ou um programa de edição.

**Quer limpar pelo ícone da bandeja sem abrir a janela**
Ative **Config. → Limpar ao clicar no ícone da bandeja** e um só clique no ícone da bandeja limpa a memória. Ao terminar, aparece a notificação "Memória otimizada.". Enquanto essa opção estiver ativada, abra a janela clicando com o botão direito no ícone → **MemoryCleaner**.

**Quer ver o estado da memória sem a janela**
Passe o mouse sobre o ícone da bandeja para ver o uso da memória física · virtual · do conjunto de trabalho — o bastante para saber se precisa limpar sem abrir a janela.

**Quer que ele limpe sozinho quando faltar memória**
Em **Config. → Limpeza automática**, ative **Limpar se o uso da memória física passar de (%)** e escolha um limite (30 – 90%) na caixa ao lado. Quando o uso passar do limite, o MemoryCleaner limpa sozinho. Se você usa muito o arquivo de paginação, ative também **Limpar se o uso do arquivo de paginação passar de (%)**; se o problema são programas que ocupam muita memória, ative **Limpar se o uso total do working set passar de (%)**.

**Quer limpar em intervalos regulares**
Ative **Limpar automaticamente a cada intervalo (minutos)** e escolha 5 · 10 · 20 · 30 · 40 · 50 · 60 minutos: ele limpa nesse intervalo, qualquer que seja o uso. Bom para manter leve um PC que fica ligado por muito tempo.

**Um jogo fica cada vez mais travado quanto mais você joga (esvaziar o cache)**
Às vezes um jogo trava cada vez mais com o tempo, até que só reiniciar o jogo resolve. Isso acontece porque o Windows guarda como cache (a lista de espera) os arquivos que já leu; quando esse cache se acumula e a memória livre acaba, o Windows precisa recuperá-lo às pressas, e o jogo congela por um instante. Ative **Limpar memória em cache (lista de espera) (anti-travamento)**: quando o cache passar do limite **Limpar se o cache (MB) for maior que** (512 · 1024 · 2048 · 4096 MB) e, ao mesmo tempo, a memória livre ficar abaixo do limite **Limpar se a memória livre (MB) for menor que** (1024 · 2048 · 4096 · 8192 · 16384 MB), ele esvazia só o cache antes. Só age quando as duas condições são atendidas, e depois de esvaziar elas se desfazem sozinhas, então ele só entra em ação quando é preciso.

O ideal é definir o limite de memória livre como metade da memória instalada no seu PC.

| Memória instalada | Limpar se a memória livre (MB) for menor que |
|---|---|
| 8 GB | 4096 (padrão) |
| 16 GB | 8192 |
| 32 GB | 16384 |

Não precisa ativar só na hora de jogar. Ele usa cerca de 1 MB na bandeja e só age quando as condições são atendidas, então pode deixar ativado.

**Quer que ele não mexa em nada durante um jogo ou filme**
**Não limpar em tela inteira** já vem ativado. Enquanto um jogo, vídeo ou apresentação estiver em tela cheia, a limpeza automática é pulada para evitar travadas. Ao sair da tela cheia, volta a funcionar normalmente.

**Quer escolher você mesmo as áreas a limpar**
Marque as áreas em **Config. → Itens a limpar**. Tanto o botão **Limpar memória** quanto a limpeza automática seguem essa escolha. Se nada estiver marcado, não há o que fazer e o botão **Limpar memória** fica acinzentado.

**Quer uma limpeza mais forte**
Ativar **Lista de espera \*** e **Lista de páginas modificadas \*** libera também todo o cache e a memória esperando gravação, o que mais libera memória. Mas isso pode causar travadinhas breves em jogos ou vídeos, então ative só quando precisar e deixe desativado no dia a dia.

**Quer saber o que é "Em cache"**
**Em cache** no **Início** é a memória que o Windows guarda para o caso de precisar de novo — o mesmo valor de "Em cache" no Gerenciador de Tarefas. Um valor alto não é ruim por si só, mas se os jogos travarem, experimente ativar o esvaziamento do cache acima.

**Quer que ele inicie com o Windows**
Ative **Config. → Iniciar com o sistema** e, pouco depois de você entrar no Windows, o MemoryCleaner inicia em silêncio na bandeja — sem pedido de permissão de administrador. Na versão instalada já vem ativado.

**Quer que ele continue rodando depois de fechar a janela**
O X da janela não fecha o MemoryCleaner: ele vai para a bandeja e continua a limpeza automática. Ele também libera toda a memória que a janela usava, então deixá-lo rodando quase não custa nada. Para sair de vez, clique com o botão direito no ícone da bandeja → **Sair** e confirme.

**Sai enquanto ele está limpando**
Se você sair durante uma limpeza, o botão muda para **Sair após limpar** e o programa fecha quando a limpeza termina. A limpeza nunca é cortada no meio.

**Quer voltar tudo ao padrão**
Clique em **Padrão** na parte de baixo de **Config.** e confirme: todas as opções de limpeza automática e de áreas a limpar voltam ao padrão. **Iniciar com o sistema** não é alterado.

**Executa de novo quando ele já está rodando**
Só um MemoryCleaner roda por vez. Se você executar de novo enquanto ele está na bandeja, não abre outro: abre a janela do que já está rodando.

## Configuração

Cada configuração é salva assim que você a muda e usada de novo na próxima execução.

| Item | Padrão |
|---|---|
| Limpeza pelo uso da memória física · arquivo de paginação · conjunto de trabalho | Desativado (limite de 90% ao ativar) |
| Limpar automaticamente a cada intervalo (minutos) | Desativado (30 minutos ao ativar) |
| Limpar memória em cache (lista de espera) | Desativado (cache ≥ 1024 MB · memória livre < 4096 MB ao ativar) |
| Não limpar em tela inteira | Ativado |
| Itens a limpar | Cache de arquivos · Working set · Lista de espera (baixa prioridade) · Cache do registro · Combinar memória |
| Iniciar com o sistema | Ativado na versão instalada |
| Limpar ao clicar no ícone da bandeja | Desativado |
| Idioma | Segue a configuração de região do Windows (inglês quando o idioma não é suportado) |

## Requisitos

- Windows 10 · Windows 11 (64 bits)
- Direitos de administrador — necessários para limpar a memória. Aparece um pedido de permissão ao executar (mas não quando ele inicia por **Iniciar com o sistema**).
- Nenhum outro componente para instalar.

## Atualizações

O MemoryCleaner **não** se atualiza sozinho. Ao iniciar, ele verifica se há uma nova versão e mostra um aviso; clicar em **[Sim]** abre a página de download e fecha o programa. As novas versões são publicadas manualmente após testes internos e anunciadas na [página do MemoryCleaner](https://kilho.net/memorycleaner). Veja o [aviso sobre a política de atualização](https://en.kilho.net/archives/notice/2940).

## Licença

O MemoryCleaner é **freeware**. Pode ser usado de graça e sem restrições em qualquer lugar — no trabalho, em casa, em órgãos públicos ou na escola — e redistribuído livremente.

## Links

- Site: <https://kilho.net/memorycleaner>
- Fórum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
