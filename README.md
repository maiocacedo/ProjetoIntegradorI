<div align="center">

<img src="CavaleirosDoCircuitos/IconeJogo/icone.png" alt="Ícone do jogo: o cavaleiro encapuzado em pixel art, de capa azul e xadrez cinza" width="120">

# Cavaleiro dos Circuitos

**Um jogo de plataforma 2D em que a porta lógica não é explicada antes: ela é vivida. Pegar a chave liga a entrada A, puxar a alavanca liga a entrada B.**

[![Godot 4.4](https://img.shields.io/badge/Godot-4.4-478CBF?logo=godotengine&logoColor=white)](https://godotengine.org/)
[![Plataformas](https://img.shields.io/badge/plataformas-Windows%20%7C%20Android%20%7C%20Web-informational)](https://gusta-mazur.itch.io/cavaleiro-dos-circuitos)
[![Latin.Science 2026](https://img.shields.io/badge/artigo-Latin.Science%202026-8A2BE2)](#artigo)

[**Jogar no navegador**](https://gusta-mazur.itch.io/cavaleiro-dos-circuitos) · [Baixar (Windows, Android)](https://gusta-mazur.itch.io/cavaleiro-dos-circuitos) · [Artigo](#artigo) · [Equipe](#equipe-e-créditos)

</div>

---

## A ideia

Ensinar portas lógicas costuma começar pela tabela-verdade no quadro. Aqui a ordem é invertida: o aluno **age primeiro**, e a explicação em linguagem simples vem na tela de conclusão da fase.

Em cada fase há uma porta trancada. As entradas da porta lógica são **ações do jogador**:

| Ação no jogo | Entrada |
| --- | --- |
| Pegar a chave | `A = 1` |
| Acionar a alavanca | `B = 1` |

A porta da fase abre ou não conforme a combinação. Ao terminar, a **tela de conclusão** diz qual porta lógica o jogador acabou de resolver e explica o conceito. Algumas fases também têm placas com o nome da porta (por exemplo "Porta Lógica XOR" na fase 7). O jogo é pensado para apoiar aulas de Eletrônica Digital, Sistemas Digitais e Arquitetura de Computadores (técnico e graduação) e roda **offline**, sem instalar nada além do próprio jogo.

```mermaid
flowchart LR
    A["Ação: pegar a chave<br/>A = 1 ou 0"] --> P{{"Porta lógica da fase<br/>(AND, OR, XOR...)"}}
    B["Ação: acionar a alavanca<br/>B = 1 ou 0"] --> P
    P -->|saída = 1| S["Porta da fase abre"]
    P -->|saída = 0| N["Porta continua fechada"]
    S --> C["Tela de conclusão:<br/>revela o nome da porta<br/>e explica o conceito"]
    C --> E["1 a 3 estrelas por tempo"]
    E --> L["Loja: upgrades e skins"]
```

### Exemplo: fase 4, porta AND

Na cena da fase 4, a porta exibe a condição `SE (chaves == 1 E alavancas == 1)`. Pegar só a chave, ou só puxar a alavanca, não basta.

| Chave (A) | Alavanca (B) | Porta da fase |
| :-: | :-: | --- |
| 0 | 0 | fechada |
| 0 | 1 | fechada |
| 1 | 0 | fechada |
| 1 | 1 | **abre** |

## As 10 fases

São **7 portas lógicas** (PUSH, NOT, AND, OR, NAND, XOR e XNOR), mais um tutorial, uma fase de composição e a fase final. Condições conforme as cenas e scripts em `CavaleirosDoCircuitos/Cenas/fases/` e `CavaleirosDoCircuitos/Scripts/fases/`.

| Fase | Conteúdo | Condição para abrir a porta |
| :-: | --- | --- |
| 1 | Tutorial: apresenta os sinais 0 e 1 | pegar a chave |
| 2 | PUSH (buffer) | o sinal passa sem alteração |
| 3 | NOT (inversora) | lógica invertida |
| 4 | AND | chave **E** alavanca |
| 5 | OR | chave **OU** alavanca |
| 6 | NAND | abre, exceto com as duas entradas ativas ao mesmo tempo |
| 7 | XOR | `chaves != alavancas` |
| 8 | XNOR | `chaves == alavancas` |
| 9 | Composição `(alavanca E alavanca) OU chave` | uma plataforma só aparece quando a condição é satisfeita |
| 10 | Desafio final | reunir as 3 chaves |

## Como jogar

### No navegador, sem instalar

Abra a [página do jogo no itch.io](https://gusta-mazur.itch.io/cavaleiro-dos-circuitos) e use **Run game** (versão HTML5). O progresso fica salvo no navegador.

### Windows e Android

Os instaladores estão na mesma [página do itch.io](https://gusta-mazur.itch.io/cavaleiro-dos-circuitos) (Windows `.exe` e Android `.apk`). Prefira o itch.io para a versão mais recente.

O repositório também traz um APK na raiz, [`CavaleiroDoCircuito.apk`](CavaleiroDoCircuito.apk) (cerca de 36 MB), versionado em julho de 2025, antes das últimas atualizações de cenas e scripts do projeto. Ele pode não ser a versão mais recente.

Para instalar o APK no Android, permita a instalação de apps de fontes desconhecidas para o app de arquivos ou navegador que você usou para abri-lo.

### Controles

| Ação | Teclado (PC) | Celular |
| --- | --- | --- |
| Andar | `A` / `D` | botões na tela |
| Pular | `Espaço` (pulo duplo) | botão na tela |
| Pausar | `Esc` | |

O personagem tem *coyote time* de 0,15 s e *jump buffer* de 0,1 s, para o pulo ficar mais perdoador.

### Rodar o projeto no editor

Pré-requisito: [Godot 4.4](https://godotengine.org/download).

```bash
git clone https://github.com/maiocacedo/ProjetoIntegradorI.git
```

1. Abra o Godot 4.4 e clique em **Import**.
2. Selecione `CavaleirosDoCircuitos/project.godot`.
3. Pressione `F5`.

### Gerar os builds

O arquivo `CavaleirosDoCircuitos/export_presets.cfg` já tem os presets **Android** e **Windows Desktop**. Em *Project > Export*, escolha o preset e exporte. Para Android é preciso ter o Android SDK e um keystore configurados no Godot.

## O que o jogo tem além das portas

- **Armadilhas e inimigos:** armadilha de fogo, espinhos, plataforma que cai e fantasma.
- **Inventário:** 3 slots para upgrades e 1 slot exclusivo para a chave.
- **Estrelas:** concluir a fase em até 60 s dá 3 estrelas, em até 120 s dá 2, e acima disso 1. Os limites estão em `SaveManager.recompensaLevels`.
- **Loja:** as estrelas compram upgrades (tênis veloz, 6; refri pulante, 12; pergaminho, 18; faquinha, 22) e skins (15 e 30).
- **Progresso salvo localmente** em `user://progress.json`: tempos, estrelas, itens e skin.

## Arquitetura

```mermaid
flowchart TB
    subgraph Autoloads["Singletons (autoload)"]
        GM[GameManager<br/>transições de cena]
        MM[MusicManager<br/>música por cena]
        SM[SaveManager<br/>progress.json]
        PD[PlayerData<br/>estado do jogador]
        DB[ItemDB<br/>catálogo de itens]
    end
    Fase["Cena da fase<br/>Cenas/fases/fase_N.tscn"] --> Script["Script da fase<br/>Scripts/fases/fase_N.gd<br/>avalia a porta lógica"]
    Script -->|"lê chaves"| Inv["Inventário"]
    Script -->|"lê alavancas"| Alv["Alavancas (grupo)"]
    Script -->|"tempo e estrelas"| SM
    Script --> HUD["HUD / Tela de conclusão"]
    HUD --> Loja["Loja e skins"]
    Loja --> PD
    PD --> SM
```

Cada fase é uma cena Godot com um script que lê o inventário (chaves) e o grupo `alavanca` (alavancas ativadas) e aplica a lógica da porta quando o jogador entra na área da porta. Parte das fases reaproveita o script genérico `fase.gd`; as demais têm script próprio.

### Estrutura do repositório

```text
.
├── CavaleiroDoCircuito.apk        # build Android
├── CavaleirosDoCircuitos/         # projeto Godot 4.4
│   ├── project.godot
│   ├── export_presets.cfg         # presets Android e Windows Desktop
│   ├── IconeJogo/                 # ícone
│   ├── Assets/                    # sprites, música, sons, fontes e créditos
│   ├── Cenas/                     # .tscn: fases, HUD e menus, player, armadilhas, itens
│   └── Scripts/                   # .gd: fases, managers, player, inventário, upgrades
└── README.md
```

## Decisões de design

| Decisão | Escolha | Consequência |
| --- | --- | --- |
| Como o aluno encontra a porta lógica | Entradas são ações (chave, alavanca), não símbolos | O conceito é experimentado na fase e formalizado depois; em troca, o jogo não mostra tabelas-verdade explícitas |
| Onde o conceito é formalizado | Tela de conclusão de cada fase, em linguagem acessível | O professor pode usá-la como ponto de partida de discussão |
| Plataforma | Godot 4.4, exportação para Windows, Android e Web | Mesma base de código nas três plataformas; roda offline |
| Persistência | JSON local em `user://progress.json` | Sem servidor nem conta; o progresso não acompanha o aluno entre aparelhos |

## Limitações e problemas conhecidos

- Portas com mais de duas entradas e circuitos combinacionais maiores não são cobertos.
- Não há narração em áudio; depende da leitura dos textos.
- Não há testes automatizados nem CI no repositório.
- O repositório não traz dados de avaliação com alunos.
- **Textos da tela de conclusão deslocados nas fases 7, 8 e 9.** Em `CavaleirosDoCircuitos/Scripts/hud e menus/tela_sucesso.gd`, a fase 7 exibe "NOR", a fase 8 exibe "XOR" e a fase 9 exibe "XNOR", mas as cenas implementam XOR (fase 7), XNOR (fase 8) e a composição (fase 9). Nenhuma fase do jogo implementa NOR. Ainda não foi corrigido.

## Artigo

> **Cavaleiro dos Circuitos: Avaliação Encarnada de Portas Lógicas em um Jogo de Plataforma Livre**
> Apresentado no **Latin.Science 2026**, durante o **23º Latinoware**.
> Gustavo Romagnoli Mazur, Gloria Patricia Lopez Sepúlveda e Agnaldo da Costa.

## Contexto acadêmico

Projeto desenvolvido na disciplina **Projeto Integrador I**, na linha **Computação e Educação**, do curso de Ciência da Computação da [UTFPR Santa Helena](https://www.utfpr.edu.br/campus/santahelena).

## Equipe e créditos

Os papéis abaixo seguem a tela de créditos do jogo (`Cenas/hud e menus/creditos.tscn`) e o histórico do repositório. Parte do trabalho foi integrada por Caio Macedo, por isso a lista de contribuidores do GitHub não mostra todo mundo.

| Pessoa | Contribuição |
| --- | --- |
| [Gustavo Romagnoli Mazur](https://github.com/gustavo-mazur) | Idealizou o projeto, montou o time, coordenou as sprints e fez a revisão. Game design, todas as 10 fases e toda a documentação. Escreveu o artigo. |
| [Caio Macedo](https://github.com/maiocacedo) | Líder de projeto, áudio, integração do código e dono deste repositório |
| [Igor Carvalho Marchi](https://github.com/IgorcMarchi) | Inimigos e armadilhas |
| Bruno Alcantara | Inventário e itens |
| Ian Batista | Upgrades |
| Jefferson Korte | Movimentação do personagem |
| Gabriel Dupim | Sprites e arte |
| Agnaldo da Costa | Orientador; coautor do artigo |

**Uso de IA:** a página do jogo no itch.io declara que partes do código foram escritas com ajuda de IA.

### Assets de terceiros

Detalhes em [`CavaleirosDoCircuitos/Assets/LICENSE & CREDITS.txt`](<CavaleirosDoCircuitos/Assets/LICENSE & CREDITS.txt>). O pacote base, repaginado por Brackeys, é CC0, com sprites de analogStudios_ e RottingPixels, sons e música de Brackeys e a fonte Pixel Operator. Nem todos os assets do repositório constam nesse arquivo: o pacote "Fantasy Minimal Pixel Art GUI" (eta) tem um arquivo de licença vazio, então sua licença não está documentada aqui.

## Publicação

- Jogo: [itch.io](https://gusta-mazur.itch.io/cavaleiro-dos-circuitos) (HTML5, Windows e Android).
- Artigo: Latin.Science 2026, 23º Latinoware.

## Licença

O repositório não tem arquivo `LICENSE`. Enquanto não houver licença, o código não está liberado para reuso por terceiros; a decisão cabe a todos os autores. Os assets seguem as licenças listadas acima.
