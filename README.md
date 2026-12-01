# Wagner-Padroes-Desenvolvimento


# Padrões de Projeto por storytelling: Chain of Responsibility e Mediator

Trabalho de **Engenharia de Software II** (Faculdades Senac): Padrões de Desenvolvimento (GoF), apresentado por storytelling. Cada padrão é explicado com uma história original, sem código.

- **Padrões escolhidos:**
  - **Chain of Responsibility** (padrão comportamental), na história *A portaria da festa da Bia*
  - **Mediator** (padrão comportamental), na história *O casamento da Bia*
- **Integrantes:** Lucas Acosta Lange e Igor Henrique
- **Slides (PDF):** [`slides.pdf`](slides.pdf), neste repositório

## Índice

1. [Chain of Responsibility: a portaria da festa da Bia](#parte-1-chain-of-responsibility-a-portaria-da-festa-da-bia)
2. [Mediator: o casamento da Bia](#parte-2-mediator-o-casamento-da-bia)
3. [Referências](#referências)

## Como os slides estão organizados

O PDF tem 25 páginas, em duas histórias independentes separadas por um slide liso, sem texto.

| Páginas do PDF | Conteúdo |
|---|---|
| 1 a 11 | História 1: Chain of Responsibility |
| 12 | Separador (sem texto) |
| 13 a 24 | História 2: Mediator |
| 25 | Créditos do grupo (integrantes e link do repositório) |

---

# Parte 1: Chain of Responsibility, a portaria da festa da Bia

- **Padrão escolhido:** Chain of Responsibility (padrão comportamental)
- **Slides:** páginas 1 a 11 do PDF

## A história: a festa sem ninguém na porta

### 1. Personagem e cenário
A Bia faz aniversário em casa e chama uns 15 amigos. A festa é pequena e o portão fica aberto: quem chega, entra. Ninguém precisa conferir nada.

### 2. O problema
A festa vira assunto e aparecem **200 pessoas**. Entre elas há penetras, menores de idade e gente carregando garrafa de vidro. Cada problema novo pede uma regra nova na porta, e o número de regras cresce junto com o número de convidados.

### 3. A tentativa ingênua
A Bia coloca o Seu Zé, um segurança, sozinho no portão, com uma única regra enorme: *"se tem convite, e se tem 18 anos, e se está na lista, e se não tem vidro..."*.

Isso não se sustenta. Chega a pulseira de open bar e ele precisa reabrir a regra inteira. Mudar a ordem de uma verificação quebra outra. Ele fica soterrado em papéis, a fila não anda e a festa esvazia.

### 4. A virada
A Bia para de ter um segurança que sabe tudo e monta uma **fila de portões**, cada um com uma única tarefa (ingresso, documento, pulseira, mochila).

Cada portão decide entre duas coisas: barra a pessoa ou diz *"não é comigo, vai para o próximo"*. Quem chega só conhece o primeiro portão.

Quando surge uma regra nova (o carimbo na mão), entra uma mesa nova no meio da fila e os outros portões nem ficam sabendo. Também dá para tirar uma mesa ou trocar a ordem sem mexer nas demais.

### 5. A revelação
Isso é o padrão **Chain of Responsibility**: em vez de um único objeto que decide tudo, o pedido percorre uma cadeia de objetos, e cada um decide se trata o pedido ou o passa ao próximo.

### 6. A moral
- **Onde aparece em software de verdade:** em um site, toda requisição passa por uma sequência de verificações, como autenticação, limite de acessos, validação e registro em log. Cada etapa trata a requisição ou a passa adiante. É o que fazem os *filters* do Servlet e os *middlewares* de frameworks como Express e Spring.
- **Quando vale usar:** quando não se sabe de antemão quem vai tratar o pedido, quando há vários tratadores possíveis e as regras mudam com o tempo.
- **Quando atrapalha:** quando nenhum portão trata o pedido e ele se perde (o convidado passou por todas as mesas e ficou parado diante da parede). A solução é um portão final que sempre responde (um *fallback*), mesmo que seja "esse pedido não é aceito". Também atrapalha quando a cadeia fica longa e difícil de depurar, quando a ordem dos portões importa e quando há uma ou duas regras fixas, caso em que um `if` simples resolve.

---

## Tabela de ligação: história e padrão

| Na história | No padrão |
|---|---|
| Qualquer portão da fila, que sabe barrar ou passar adiante | **Handler** (a interface comum) |
| Portão do ingresso, do documento, do carimbo, da pulseira e da mochila | **Handlers concretos** |
| "Não é comigo, vai para o próximo" | Referência ao próximo handler |
| A pessoa tentando entrar | **Requisição** |
| Quem chega só conhece o primeiro portão | O cliente só dispara o primeiro handler |
| Um portão que barra a pessoa | Handler que trata a requisição e interrompe a cadeia |
| Chegar ao fim da fila e entrar na festa | Fim da cadeia, com a requisição aceita |
| O Seu Zé sozinho com a regra gigante | Condicional gigante, que é a solução sem o padrão |
| Entrar uma mesa nova (o carimbo) no meio da fila | Adicionar um handler sem alterar os outros |
| Convidado que passa por todas as mesas e fica diante da parede | Requisição que chega ao fim da cadeia sem ser tratada |

---

## Sem o padrão e com o padrão (mesmo cenário)

**Sem o padrão:** um único objeto (o Seu Zé) concentra todas as regras em um condicional gigante. Cada regra nova obriga a reabrir o mesmo bloco, a ordem das verificações fica entrelaçada, e qualquer mudança pode quebrar outra regra.

**Com o padrão:** cada regra vive em um handler próprio (um portão), e os handlers são encadeados. Uma regra nova vira um handler novo no meio da fila, sem alterar os outros. Quem faz o pedido só conhece o primeiro handler e não precisa saber qual vai tratá-lo.

---

## Pontos fortes e fracos do Chain of Responsibility

### Pontos fortes
- **Uma responsabilidade por handler:** cada portão cuida de uma única verificação, o que deixa cada parte simples de entender e de testar.
- **Fácil de mudar:** é possível adicionar, remover ou reordenar handlers sem mexer nos outros.
- **Desacoplamento:** quem faz o pedido não precisa saber quem vai tratá-lo.
- **Evita o condicional gigante:** a regra única e enorme do Seu Zé é substituída por várias peças pequenas.

### Pontos fracos
- **O pedido pode não ser tratado por ninguém**, se a cadeia terminar sem um handler que responda. Um handler final de *fallback* reduz esse risco.
- **Depuração mais difícil:** em uma cadeia longa, nem sempre é óbvio em qual handler o pedido parou.
- **A ordem importa:** colocar os handlers na ordem errada muda o resultado.
- **Pequeno custo de desempenho:** o pedido passa por vários objetos antes de ser resolvido.
- **Desnecessário para poucas regras:** com uma ou duas regras fixas, um `if` simples é mais claro.

---

## Roteiro dos slides

Cada slide tem no máximo uma palavra, conforme as regras do trabalho.

| # | Cena | Palavra |
|---|---|---|
| 1 | Bia no portão aberto, com dois convidados | — |
| 2 | Rua lotada em frente ao portão | 200 |
| 3 | Seu Zé sozinho, com a fila atrás | — |
| 4 | Seu Zé soterrado em papéis, com a multidão brava | — |
| 5 | Quatro mesas em fila, cada uma com um objeto | Fila |
| 6 | Seu Zé barrando com uma mão e apontando com a outra | Próximo |
| 7 | Mesa do carimbo entrando no meio da fila | Novo |
| 8 | Fila completa vista de cima | Chain of Responsibility |
| 9 | Globo, envelope e cadeados em fila | — |
| 10 | Mesas até uma parede, com um convidado parado | Ninguém? |
| 11 | Balança: um guarda de um lado e vários do outro | Quando? |

---

## Fontes das imagens (Chain of Responsibility)

Todas as imagens foram **geradas por inteligência artificial** em estilo de cartoon (traço grosso e cores chapadas), a partir de prompts escritos pelo grupo, e depois recortadas e organizadas nos slides. As palavras dos slides foram escritas no editor de slides, não nas imagens. Todos os prompts pediam explicitamente *"no text, no letters, no numbers"*.

- **Ferramenta de IA utilizada:** ChatGPT
- **Slides 1 e 2:** imagens geradas separadamente (a do slide 2 usou a do slide 1 como referência de estilo).
- **Slides 3 a 6:** gerados juntos em uma imagem de 4 quadros (2x2) e recortados.
- **Slides 7 a 10:** gerados juntos em uma segunda imagem de 4 quadros e recortados.
- **Slide 11:** imagem gerada separadamente, com um recorte do slide 7 como referência de estilo.

**Prompt-base de estilo (usado em todas as imagens):**

```
Simple webcomic illustration, hand-drawn cartoon style with thick black
outlines, flat solid colors, no shading, no gradients, minimalist round faces
with big white circle eyes and tiny dot pupils. Wide 16:9 composition.
Absolutely no text, no letters, no numbers, no speech bubbles, no captions,
no signs with writing, no logos.
```

---

# Parte 2: Mediator, o casamento da Bia

- **Padrão escolhido:** Mediator (padrão comportamental)
- **Slides:** páginas 13 a 24 do PDF

## A história: a festa de casamento sem cerimonialista

### 1. Personagem e cenário
Bia está organizando o casamento da irmã, num jardim cheio de flores. Ela quer uma festa perfeita e contratou quatro fornecedores: o **buffet**, o **DJ**, o **fotógrafo** e a **floricultura**.

### 2. O problema
Todos esses fornecedores precisam combinar coisas entre si. O DJ pergunta ao buffet a hora da valsa. O fotógrafo pede à floricultura para liberar o arco. O buffet avisa o DJ que vai atrasar. Com 4 fornecedores já são **6 conversas possíveis**, e com 10 fornecedores seriam **45**. A cada fornecedor novo, o número de conversas cresce muito mais rápido que o número de pessoas. Quando alguém muda um horário, avisa só alguns e os outros ficam desatualizados.

### 3. A tentativa ingênua
Bia passa o contato de todo mundo para todo mundo e cria um grupo de WhatsApp em que todos falam com todos. Cada fornecedor precisa saber quem são os outros e com quem falar para cada assunto. Funciona enquanto é pouca gente, mas depois vira bagunça: mensagens cruzadas, ordens contraditórias e notificações sem parar. Quando Bia troca o DJ no meio da festa, os outros ficam perdidos, porque cada um tinha combinados com o DJ antigo e todos precisam ser reavisados.

### 4. A virada
Bia contrata uma **cerimonialista**. Agora ninguém fala mais com ninguém: cada fornecedor fala **só com ela**, e ela decide quem precisa saber do quê. Se o buffet atrasa, ele avisa a cerimonialista, que diz ao DJ: "segura a valsa 15 minutos". O buffet nem precisa saber quem é o DJ. Se o DJ for trocado, só a cerimonialista precisa ser avisada.

### 5. A revelação
Isso é o padrão **Mediator**: em vez de vários objetos se comunicarem diretamente entre si, todos se comunicam com um objeto intermediário que coordena as interações.

### 6. A moral
- **Onde aparece em software de verdade:** formulários em que um campo altera outros (ao escolher o país, o campo de estado é liberado e o formato do CEP muda), salas de chat (as mensagens passam pela sala e não direto entre usuários) e telas com vários componentes que se influenciam.
- **Quando vale usar:** quando muitos objetos se comunicam de forma bagunçada, cada um conhecendo vários outros, e queremos poder trocar ou adicionar componentes sem mexer em todos.
- **Quando atrapalha:** quando o mediator concentra regras demais e vira um "objeto deus" difícil de entender e testar, ou quando há poucos objetos e o intermediário só acrescenta complexidade.

---

## Tabela de ligação: história e padrão

| Na história | No padrão |
|---|---|
| Alguém que sabe coordenar a festa (o que a cerimonialista promete fazer) | **Mediator** (interface com a operação de notificar/coordenar) |
| A cerimonialista da Bia | **Mediator concreto** (conhece os colegas e decide quem deve reagir a cada evento) |
| Buffet, DJ, fotógrafo e floricultura | **Colegas** (Colleagues): os objetos que antes se falavam entre si |
| Cada fornecedor só tem o contato da cerimonialista | Cada colega guarda uma referência **apenas ao mediator** |
| "Buffet atrasou" é avisado à cerimonialista | O colega **notifica o mediator** quando algo acontece com ele |
| A cerimonialista diz ao DJ: "segura a valsa 15 minutos" | O mediator **chama o método dos outros colegas** que precisam reagir |
| Trocar o DJ só exige avisar a cerimonialista | Trocar um colega só afeta o mediator, e os demais colegas não mudam |
| Grupo de WhatsApp em que todos falam com todos | Objetos acoplados em malha (**a solução sem o padrão**) |
| Cerimonialista sobrecarregada e soterrada em regras | **Mediator "deus"** (principal ponto fraco do padrão) |

---

## Sem o padrão e com o padrão (mesmo cenário)

**Sem o padrão:** cada fornecedor conhece e fala diretamente com todos os outros. Com _n_ fornecedores, são até _n × (n − 1) / 2_ conexões (4 → 6, 10 → 45). Para adicionar ou trocar um fornecedor, é preciso avisar e ajustar todos os outros, e as informações ficam facilmente desencontradas.

**Com o padrão:** cada fornecedor conhece apenas a cerimonialista, ou seja, _n_ conexões (4 → 4, 10 → 10). Adicionar ou trocar um fornecedor só exige que a cerimonialista saiba dele. A regra de "quem precisa saber o quê" fica concentrada em um único lugar.

---

## Pontos fortes e fracos do Mediator

### Pontos fortes
- **Reduz o acoplamento** entre os objetos, porque os colegas não se conhecem diretamente.
- **Centraliza a lógica de interação** em um só lugar, o que facilita entender o fluxo de comunicação.
- **Facilita reutilizar e substituir** os colegas, já que cada um depende só do mediator.
- **Simplifica a comunicação** entre objetos, trocando relações muitos-para-muitos por relações um-para-muitos.

### Pontos fracos
- O mediator pode **crescer demais** e virar um "objeto deus", difícil de manter, entender e testar.
- É um **ponto único de falha**: se o mediator quebra ou tem erro, toda a comunicação é afetada.
- **Troca a complexidade de lugar**: o caos sai dos colegas e vai para o mediator, então não elimina a complexidade, apenas a concentra.
- Para **poucos objetos** com comunicação simples, adiciona uma camada desnecessária.

---

## Roteiro dos slides

Cada slide tem no máximo uma palavra, conforme as regras do trabalho.

| # | Cena | Palavra |
|---|---|---|
| 1 | Bia no jardim com a prancheta | — |
| 2 | Os quatro fornecedores acenando | — |
| 3 | Fornecedores ligados por linhas amarelas | 6 |
| 4 | Caos: celulares voando, Bia de olhos em espiral | — |
| 5 | Celular gigante com balões e notificações | 45 |
| 6 | Novo DJ no palco, todos com pontos de interrogação | Trocou |
| 7 | Cerimonialista entrando pela porta, Bia aliviada | — |
| 8 | Cerimonialista no centro, cada fornecedor ligado só a ela | Centro |
| 9 | Cerimonialista no headset avisando o DJ | — |
| 10 | Cerimonialista em pose heroica | Mediator |
| 11 | Robô central ligado a janelas de aplicativo | — |
| 12 | Balança com robô organizado e robô soterrado em cabos | Quando? |

---

## Fontes das imagens (Mediator)

Todas as imagens dos slides foram **geradas por inteligência artificial** pelo grupo, a partir de prompts escritos por nós, usando como referência o **estilo de arte** da série _Rick and Morty_ (traço, cores e expressões), mas com **personagens originais** criados para esta história (Bia, Cerimonialista, Buffet, DJ, Fotógrafo e Florista).

- **Ferramenta de IA utilizada:** ChatGPT
- **Slides 1 a 4:** imagens geradas por IA (cenas do casamento e do caos)
- **Slides 5 a 8:** imagens geradas por IA (grupo de mensagens, troca do DJ, chegada da cerimonialista e esquema em estrela)
- **Slides 9 a 12:** imagens geradas por IA (a coordenação em ação, a revelação, o exemplo em software e a balança)

Nenhum personagem original da série foi reproduzido, e as palavras dos slides foram adicionadas por nós na edição, fora das imagens.

---

## Referências

- Refactoring Guru. _Chain of Responsibility_. Disponível em: https://refactoring.guru/pt-br/design-patterns/chain-of-responsibility
- Refactoring Guru. _Mediator_. Disponível em: https://refactoring.guru/pt-br/design-patterns/mediator
- GAMMA, Erich; HELM, Richard; JOHNSON, Ralph; VLISSIDES, John. _Design Patterns: Elements of Reusable Object-Oriented Software_. Addison-Wesley, 1994.
- GUERRA, Eduardo. _Design Patterns com Java: projeto orientado a objetos guiado por padrões_. Casa do Código.
