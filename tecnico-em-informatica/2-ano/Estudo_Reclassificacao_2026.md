# Estudo para a Prova de Reclassificação — 2º EMTI Informática (2026)

Material de estudo dos componentes técnicos. As questões da prova de reclassificação saem desta lista.

**Como estudar**

1. Leia o bloco **Para entender** de cada matéria antes das questões. Ele traz tudo o que você precisa para responder.
2. Responda cada questão. Se travar, leia o **Pense assim** logo abaixo dela.
3. Toda questão tem 5 alternativas e apenas uma correta. Algumas misturam duas matérias; o tópico **Também cai em** avisa quando isso acontece.
4. Não há gabarito. Confira suas respostas relendo a explicação da matéria.

**Como a prova é corrigida:** cada matéria vale 100 pontos e a média é 60. Cada questão vale 20 pontos em cada matéria que ela avalia.

| Matéria | Questões desta lista |
|---|---|
| Lógica de Programação | 1 a 5 |
| Sistemas Operacionais | 6 a 10 |
| Arquitetura e Manutenção de Computadores | 11 a 15 |
| Noções de Robótica | 16 a 20 |
| HTML/CSS | 21 a 25 |
| Programação Web | 26 a 30 |
| POO/Java | 31 a 35 |

---

## 1. Lógica de Programação

### Para entender

- **Algoritmo** é uma sequência de passos, em ordem, para resolver um problema. A ordem importa: se um passo depende de outro, ele vem depois. Não dá para comer o sanduíche antes de pegar o pão.
- **Entrada → Processamento → Saída (E-P-S):**
  - **Entrada** é o dado que chega (o usuário digita, um sensor lê).
  - **Processamento** é o cálculo ou a decisão feita com esse dado.
  - **Saída** é o resultado mostrado (na tela, na impressora, na caixa de som).
- **Fluxograma** é o desenho do algoritmo. Cada forma tem um significado:
  - oval (terminal): início e fim;
  - paralelogramo: entrada ou saída de dados;
  - retângulo: processamento (um cálculo);
  - **losango: decisão** (uma pergunta de sim ou não, como "nota >= 7?").
- **Precedência dos operadores:** como na matemática, multiplicação (`*`) e divisão (`/`) são feitas **antes** da soma (`+`) e da subtração (`-`). Os parênteses mudam a ordem: o que está dentro deles é feito primeiro.
  - `5 + 2 * 3` → primeiro `2 * 3 = 6`, depois `5 + 6`.
  - `(5 + 2) * 3` → primeiro `5 + 2 = 7`, depois `7 * 3`.
- **Divisão entre inteiros:** quando os dois números são inteiros (tipo `int` em Java), a divisão **descarta a parte decimal**. Não arredonda: só corta. Exemplo: `9 / 4` com inteiros dá `2`, e não 2,25.
- **Operador `%` (MOD)** devolve o **resto** da divisão inteira. Exemplo: `9 % 4` → 9 dividido por 4 dá 2 e sobra 1, então o resultado é `1`. Um número é par quando `numero % 2` dá 0.

### Questão 1

Quanto vale `10 % 3`?

- (A) 3
- (B) 0
- (C) 1
- (D) 3,33
- (E) 30

> **Pense assim:** quantas vezes o 3 cabe inteiro dentro do 10? Depois disso, quanto sobra?

### Questão 2

Em Java, com dois valores do tipo int, quanto vale 7 / 2? E, pela precedência dos operadores, quanto vale 5 + 2 * 3?

- (A) 3,5; 21
- (B) 3,5; 11
- (C) 4; 21
- (D) 3; 11
- (E) 3; 21

**Também cai em:** POO/Java.

> **Pense assim:** com `int`, a parte decimal é cortada (sem arredondar). Na segunda conta, qual operação vem primeiro: a soma ou a multiplicação?

### Questão 3

No modelo Entrada → Processamento → Saída, como ficam o teclado, o processador e o monitor?

- (A) Teclado: entrada; processador: processamento; monitor: saída
- (B) Teclado: saída; processador: entrada; monitor: processamento
- (C) Teclado: processamento; processador: saída; monitor: entrada
- (D) Teclado: entrada; processador: saída; monitor: processamento
- (E) Os três são dispositivos de saída

**Também cai em:** Arquitetura e Manutenção de Computadores.

> **Pense assim:** por onde o dado entra no computador? Quem faz as contas? Onde você vê o resultado?

### Questão 4

Em um fluxograma, qual símbolo representa uma **decisão** (uma pergunta de sim ou não)?

- (A) Retângulo
- (B) Oval
- (C) Seta
- (D) Paralelogramo
- (E) Losango

> **Pense assim:** volte à lista de formas do fluxograma no **Para entender**.

### Questão 5

Um algoritmo é uma sequência de passos em ordem. Qual é a ordem correta para instalar um sistema operacional a partir de um pen drive?

- (A) Baixar a ISO → gravar a ISO no pen drive → iniciar o computador pelo pen drive → instalar
- (B) Instalar → baixar a ISO → gravar no pen drive → iniciar pelo pen drive
- (C) Iniciar pelo pen drive → instalar → baixar a ISO → gravar no pen drive
- (D) Gravar no pen drive → instalar → baixar a ISO → iniciar pelo pen drive
- (E) Baixar a ISO → instalar → gravar no pen drive → iniciar pelo pen drive

**Também cai em:** Sistemas Operacionais (veja a explicação sobre ISO no bloco de SO).

> **Pense assim:** cada passo precisa do anterior. Dá para gravar um arquivo que você ainda não baixou? Dá para instalar antes de ligar o computador pelo pen drive?

---

## 2. Sistemas Operacionais

### Para entender

- **Sistema operacional (SO)** é o programa principal do computador. Ele **gerencia o hardware** (processador, memória, discos) e **os programas**, e faz a ponte entre o usuário e a máquina. Exemplos: Windows, Linux, macOS, Android.
- **Kernel (núcleo)** é a parte central do SO, que conversa direto com o hardware. O **Android usa o kernel do Linux**.
- **Software livre × proprietário:**
  - **livre**: o código é aberto, pode ser estudado, modificado e distribuído (ex.: Linux);
  - **proprietário**: o código é fechado e pertence a uma empresa (ex.: Windows).
- **Cliente × servidor:** o **cliente** é quem pede (o navegador do usuário pede a página); o **servidor** é quem responde (o computador onde o site está guardado).
- **ISO** é um arquivo que contém a imagem completa do instalador do sistema. Para instalar pelo pen drive:
  1. baixar a ISO;
  2. gravar a ISO no pen drive;
  3. ligar o computador pelo pen drive (mudar a ordem de boot na BIOS/UEFI);
  4. instalar.
- **HD × SSD:**
  - o **HD** tem um disco que gira e uma agulha que lê, por isso é mais lento;
  - o **SSD** não tem peças que se mexem: guarda os dados em chips de memória, por isso é **muito mais rápido**;
  - a **desfragmentação** reorganiza os pedaços dos arquivos no disco. Ajuda o HD, mas no SSD **não deve ser feita**: não melhora a velocidade e gasta a vida útil dele;
  - os dois **guardam os dados mesmo desligados**.
- **Virtualização:** uma **máquina virtual** é um computador simulado dentro do seu.
  - **host (hospedeiro)** é o sistema do seu computador de verdade;
  - **guest (convidado)** é o sistema instalado **dentro** da máquina virtual;
  - **hypervisor** é o programa que cria e controla as máquinas virtuais (ex.: VirtualBox).
- **Backup 3-2-1:** ter **3** cópias dos dados, em **2** tipos de mídia diferentes, com **1** cópia guardada fora do local (outro lugar ou na nuvem).

### Questão 6

Na virtualização, como se chama o sistema operacional instalado **dentro** da máquina virtual?

- (A) Host
- (B) Guest
- (C) Hypervisor
- (D) BIOS
- (E) Kernel

> **Pense assim:** um é o dono da casa (o computador real) e o outro é o convidado que fica dentro dela.

### Questão 7

Complete: o Linux é um software ______, e o navegador que usamos para acessar um site funciona como ______.

- (A) proprietário; servidor
- (B) livre; servidor
- (C) proprietário; cliente
- (D) pago; banco de dados
- (E) livre; cliente

**Também cai em:** Programação Web.

> **Pense assim:** o código do Linux é aberto ou fechado? E o navegador pede a página ou entrega a página?

### Questão 8

Qual alternativa indica corretamente a principal função do sistema operacional e o componente chamado de central, porque todos os outros se ligam a ele?

- (A) Editar textos e planilhas; teclado
- (B) Gerenciar o hardware e os programas do computador; placa-mãe
- (C) Apenas proteger o computador contra vírus; placa-mãe
- (D) Gerenciar o hardware e os programas do computador; caixa de som
- (E) Navegar na internet; mouse

**Também cai em:** Arquitetura e Manutenção de Computadores (veja a placa-mãe no bloco de Arquitetura).

> **Pense assim:** editar texto e navegar são funções de programas, não do SO. Onde se encaixam o processador, a memória e o SSD?

### Questão 9

A regra de backup **3-2-1** recomenda:

- (A) 3 cópias apagadas, 2 discos e 1 senha
- (B) 1 cópia no mesmo computador, apenas
- (C) Fazer backup 3 vezes por dia, 2 vezes por semana e 1 vez por mês
- (D) 3 cópias dos dados, em 2 tipos de mídia diferentes, com 1 cópia fora do local
- (E) 3 pen drives, 2 HDs e 1 SSD no mesmo lugar

> **Pense assim:** cada número fala de uma coisa: quantas cópias, quantos tipos de mídia e quantas cópias ficam longe.

### Questão 10

Sobre HD e SSD, qual alternativa está correta?

- (A) O HD é mais rápido que o SSD.
- (B) O SSD deve ser desfragmentado toda semana.
- (C) O SSD é mais rápido que o HD e não deve ser desfragmentado.
- (D) HD e SSD perdem os dados quando o computador é desligado.
- (E) O SSD possui discos que giram, como o HD.

**Também cai em:** Arquitetura e Manutenção de Computadores.

> **Pense assim:** qual dos dois tem peças que giram? A desfragmentação ajuda ou prejudica o SSD?

---

## 3. Arquitetura e Manutenção de Computadores

### Para entender

- **Eletricidade (analogia da água encanada):**
  - **tensão (volts)** é como a **pressão** da água no cano;
  - **corrente (ampères)** é a **quantidade de água que passa** pelo cano;
  - **resistência (ohms)** é o que **dificulta** a passagem, como um cano mais fino.
- **Placa-mãe** é o componente **central**: todos os outros se ligam a ela (processador, memória RAM, SSD, placa de vídeo, fonte).
- **Dispositivos de entrada e de saída:**
  - **entrada** manda dados para o computador (teclado, mouse, webcam, scanner);
  - **saída** mostra ou entrega o resultado (monitor, impressora, caixa de som);
  - **entrada e saída** fazem as duas coisas (touchscreen, pen drive).
- **No robô, é a mesma ideia:** o **sensor** recebe informação do ambiente (entrada) e o **atuador** executa a ação (saída), como um motor, um LED ou uma lâmpada.
- **Memória RAM × armazenamento:**
  - a **RAM** guarda o que está sendo usado agora e é muito rápida, mas **perde tudo ao desligar**;
  - o **HD/SSD** guarda os arquivos **mesmo desligado**.
- **Descarga eletrostática (ESD):** o corpo acumula eletricidade estática, e um choque pequeno, que você nem sente, pode queimar um componente. Antes de mexer nas peças, use a **pulseira antiestática** ou toque em uma parte metálica aterrada.
- **BIOS/UEFI** é o programa que liga a placa-mãe antes do sistema. Nele se escolhe a **ordem de boot**, ou seja, por qual dispositivo o computador inicia (SSD, HD ou pen drive).

### Questão 11

Na analogia da água encanada, a corrente elétrica é comparada a quê? Em uma lâmpada que acende sozinha quando escurece, qual é o sensor?

- (A) À pressão da água; a própria lâmpada
- (B) À quantidade de água que passa pelo cano; o sensor de luz (LDR)
- (C) À espessura do cano; o interruptor
- (D) À quantidade de água que passa pelo cano; a própria lâmpada
- (E) À torneira fechada; o motor

**Também cai em:** Noções de Robótica (veja o LDR no bloco de Robótica).

> **Pense assim:** pressão é tensão. E quem "percebe" que escureceu: a lâmpada ou outro componente?

### Questão 12

Qual memória **perde os dados** quando o computador é desligado?

- (A) SSD
- (B) HD
- (C) Pen drive
- (D) Memória RAM
- (E) Cartão de memória

> **Pense assim:** qual delas guarda só o que está sendo usado naquele momento?

### Questão 13

Antes de montar um computador, qual cuidado evita a **descarga eletrostática (ESD)**?

- (A) Usar pulseira antiestática ou tocar em uma parte metálica aterrada
- (B) Montar o computador em cima de um tapete de lã
- (C) Ligar o computador na tomada durante a montagem
- (D) Segurar as peças pelos contatos dourados
- (E) Usar roupas de lã para se aquecer

> **Pense assim:** a eletricidade estática do corpo precisa ser descarregada antes de você tocar nas peças.

### Questão 14

A webcam é um dispositivo de entrada e a impressora é um dispositivo de saída. Em um robô, qual parte recebe informações do ambiente (entrada) e qual executa a ação (saída)?

- (A) Atuador; sensor
- (B) Chassi; rodas
- (C) Bateria; processador
- (D) Sensor; atuador
- (E) Processador; chassi

**Também cai em:** Noções de Robótica.

> **Pense assim:** quem "sente" o ambiente? Quem "faz" alguma coisa, como girar um motor?

### Questão 15

Para instalar um sistema a partir de um pen drive, o que deve ser alterado na BIOS/UEFI?

- (A) A resolução do monitor
- (B) A senha do Wi-Fi
- (C) A ordem de boot, para o computador iniciar pelo pen drive
- (D) O papel de parede
- (E) O idioma do teclado

> **Pense assim:** o computador precisa "ligar" pelo pen drive, e não pelo disco de sempre.

---

## 4. Noções de Robótica

### Para entender

- **Um robô tem três partes principais:**
  - **sensor** percebe o ambiente;
  - **processador/microcontrolador** decide o que fazer;
  - **atuador** age (motor, LED, buzina).
- **Microcontrolador** é um computador pequeno em um só chip, feito para controlar uma tarefa. Nas aulas usamos a placa **Arduino Uno**.
- **LDR** é o **sensor de luz**. Em uma lâmpada que acende sozinha à noite, o LDR é o sensor e a lâmpada é o atuador.
- **Divisões da robótica:**
  - **industrial**: braços que soldam e montam carros;
  - **médica**: robôs que auxiliam cirurgias;
  - **de serviço/doméstica**: aspirador robô;
  - **móvel/exploração**: drones em áreas de desastre.
- **Velocidade × torque:** nas engrenagens, quando se ganha velocidade perde-se força, e vice-versa. **Torque é força para girar.** Um robô que sobe uma rampa carregando peso precisa de **mais torque**.
- **Programa do Arduino:**
  - `setup()` roda **uma vez**, quando a placa liga (configurações iniciais);
  - `loop()` **repete sem parar** enquanto a placa estiver ligada;
  - `pinMode(13, OUTPUT)` diz que o pino 13 vai **mandar** energia (saída);
  - `digitalWrite(13, HIGH)` **liga** o pino 13 (o LED acende);
  - `digitalWrite(13, LOW)` **desliga** o pino 13 (o LED apaga);
  - `delay(500)` espera **500 milissegundos**, que é **meio segundo** (1000 ms = 1 segundo).
- **Sobre HTML:** o atributo `alt` da imagem é explicado no bloco de HTML/CSS. A questão 18 mistura as duas matérias.

### Questão 16

Um robô precisa subir uma rampa carregando muito peso. Ele precisa de mais:

- (A) Velocidade
- (B) Torque
- (C) Luz
- (D) Memória
- (E) Sensores de som

> **Pense assim:** para subir com peso, o robô precisa de força para girar as rodas, e não de rapidez.

### Questão 17

Em um programa Arduino, qual alternativa está correta?

- (A) A função `loop()` executa uma única vez, quando a placa liga.
- (B) A função `setup()` executa uma vez ao ligar, e a função `loop()` repete sem parar.
- (C) As duas funções executam apenas uma vez.
- (D) A função `setup()` repete sem parar.
- (E) `delay(500)` faz o programa esperar 500 segundos.

> **Pense assim:** "setup" é preparar (só no começo); "loop" é laço (repetir). E lembre: o `delay` conta em milissegundos.

### Questão 18

Qual atributo descreve uma imagem para quem não pode vê-la? E qual comando acende o LED ligado ao pino 13 do Arduino?

- (A) `title`; `digitalWrite(13, LOW)`
- (B) `src`; `delay(13)`
- (C) `alt`; `digitalWrite(13, HIGH)`
- (D) `alt`; `digitalWrite(13, LOW)`
- (E) `href`; `pinMode(13, INPUT)`

**Também cai em:** HTML/CSS.

> **Pense assim:** qual atributo é o texto alternativo da imagem? E para acender, o pino fica em HIGH ou em LOW?

### Questão 19

Um braço robótico que solda carros em uma fábrica pertence a qual divisão da robótica?

- (A) Médica
- (B) Doméstica
- (C) Industrial
- (D) Exploração espacial
- (E) Educacional

> **Pense assim:** onde esse robô trabalha?

### Questão 20

O Android usa o núcleo (kernel) de qual sistema? E qual placa com microcontrolador foi usada nas aulas de robótica?

- (A) Windows; Arduino Uno
- (B) macOS; placa de vídeo
- (C) Linux; placa-mãe ATX
- (D) Linux; Arduino Uno
- (E) Windows; processador Intel

**Também cai em:** Sistemas Operacionais.

> **Pense assim:** o kernel do Android aparece no bloco de SO. A placa das aulas é a que usamos no Tinkercad e nos projetos.

---

## 5. HTML/CSS

### Para entender

- **Estrutura da página:**
  - `<html>` envolve tudo;
  - `<head>` guarda informações sobre a página (título da aba, meta tags);
  - `<body>` guarda **todo o conteúdo que aparece na tela**.
- **Títulos:** vão de `<h1>` (o mais importante) até `<h6>`. Cada página deve ter **um único `<h1>`**, o título principal. Isso ajuda o Google (SEO) e a acessibilidade.
- **Listas:**
  - `<ul>` é a lista **não ordenada** (com bolinhas);
  - `<ol>` é a lista **ordenada** (com números).
- **Imagens:** `src` diz onde está o arquivo. `alt` é o **texto alternativo**: descreve a imagem para quem não enxerga (o leitor de tela lê esse texto) e aparece se a imagem não carregar.
- **Formulários:** o atributo `required` deixa o campo **obrigatório**. O formulário não é enviado vazio.
- **Seletores CSS:**
  - o **seletor de tag** usa só o nome (`p`, `h1`);
  - o **seletor de classe** começa com **ponto** (`.destaque`);
  - o **seletor de id** começa com **cerquilha** (`#topo`).
- **JavaScript usa os mesmos seletores do CSS:** `document.querySelector("#topo")` busca o elemento cujo **id** é `topo`.
- **Box model (modelo de caixa):**
  - **content** é o conteúdo;
  - **padding** é o espaço **interno**, entre o conteúdo e a borda;
  - **border** é a borda;
  - **margin** é o espaço **externo**, entre a borda e os outros elementos.
- **GET × POST:** veja no bloco de Programação Web.

### Questão 21

Qual tag guarda o conteúdo que **aparece na tela** da página?

- (A) `<head>`
- (B) `<title>`
- (C) `<meta>`
- (D) `<link>`
- (E) `<body>`

> **Pense assim:** uma das tags é a "cabeça" (informações escondidas) e a outra é o "corpo" (o que se vê).

### Questão 22

No CSS, o seletor de classe começa com ______ e o seletor de id começa com ______. Em JavaScript, `document.querySelector("#topo")` seleciona o elemento pelo seu ______.

- (A) # ; . ; classe
- (B) . ; # ; classe
- (C) . ; # ; id
- (D) # ; . ; id
- (E) * ; @ ; nome da tag

**Também cai em:** Programação Web.

> **Pense assim:** lembre do `.destaque` e do `#topo`. O símbolo antes do nome diz se é classe ou id.

### Questão 23

No box model, qual é o espaço **interno** entre o conteúdo e a borda?

- (A) margin
- (B) border
- (C) padding
- (D) width
- (E) display

> **Pense assim:** um espaço fica dentro da caixa e o outro fica fora dela.

### Questão 24

Em Java, qual é o índice da primeira posição de um array? E qual título deve aparecer apenas uma vez em cada página HTML?

- (A) 0; `<h1>`
- (B) 1; `<h1>`
- (C) 0; `<p>`
- (D) 1; `<h6>`
- (E) -1; `<strong>`

**Também cai em:** POO/Java (veja arrays no bloco de POO/Java).

> **Pense assim:** em Java, a contagem das posições começa em zero. Qual título é o principal da página?

### Questão 25

Em um formulário de login, qual atributo HTML obriga o usuário a preencher o campo? E qual método deve ser usado para enviar a senha?

- (A) `alt`; GET
- (B) `href`; POST
- (C) `required`; GET
- (D) `src`; GET
- (E) `required`; POST

**Também cai em:** Programação Web.

> **Pense assim:** "required" quer dizer "obrigatório". E qual método esconde os dados da barra de endereço?

---

## 6. Programação Web

### Para entender

- **Cliente × servidor:** o navegador (**cliente**) pede a página; o **servidor** processa e responde.
- **DNS** é a "agenda de contatos" da internet: **traduz o nome do site** (`www.google.com`) **para o endereço IP** do servidor.
- **GET × POST:**
  - **GET** envia os dados **na URL** (aparecem na barra de endereço). Serve para buscas;
  - **POST** envia os dados **no corpo da requisição**, sem aparecer na URL. **Senhas devem usar POST.**
- **Padrão MVC:**
  - **Model** cuida dos dados e do banco;
  - **View** é a tela que o usuário vê;
  - **Controller** recebe o pedido e liga os dois.
- **Tipos em JavaScript:**
  - `string` é texto (`"Ana"`);
  - `number` é número (`7`, `6.5`);
  - `boolean` é verdadeiro ou falso (`true`, `false`).
- **`typeof`** mostra o tipo de um valor: `typeof 10` retorna `"number"`. Na lógica de programação, o tipo verdadeiro/falso se chama **lógico**.
- **if / else if / else:** o programa testa as condições **de cima para baixo** e executa **só o primeiro bloco** cuja condição for verdadeira. Os outros são pulados. Java usa exatamente a mesma estrutura.
- **CRUD** são as 4 operações com dados, cada uma com seu comando SQL:
  - **C**reate (criar) → `INSERT`;
  - **R**ead (ler) → `SELECT`;
  - **U**pdate (atualizar) → `UPDATE`;
  - **D**elete (apagar) → `DELETE`.

### Questão 26

Para que serve o **DNS**?

- (A) Deixar a internet mais rápida apagando arquivos
- (B) Traduzir o nome do site para o endereço IP do servidor
- (C) Proteger o computador contra vírus
- (D) Criar páginas em HTML
- (E) Guardar as senhas do navegador

> **Pense assim:** você digita um nome, mas o computador precisa de um número para achar o servidor.

### Questão 27

Observe o código JavaScript abaixo (a mesma estrutura if / else if / else também existe em Java). O que será exibido?

```javascript
let media = 6;
if (media >= 7) {
  console.log("Aprovado");
} else if (media >= 5) {
  console.log("Recuperação");
} else {
  console.log("Reprovado");
}
```

- (A) Aprovado
- (B) Reprovado
- (C) Recuperação
- (D) Aprovado e Recuperação
- (E) Nada é exibido

**Também cai em:** POO/Java.

> **Pense assim:** teste uma condição por vez, de cima para baixo. 6 é maior ou igual a 7? E maior ou igual a 5? Lembre que só um bloco é executado.

### Questão 28

No CRUD, a letra **R** (Read, ler) corresponde a qual comando SQL?

- (A) INSERT
- (B) UPDATE
- (C) DELETE
- (D) CREATE
- (E) SELECT

> **Pense assim:** qual comando busca e mostra os dados, sem mudar nada?

### Questão 29

Em um cadastro de produto, o campo "disponível (sim/não)" deve ser de qual tipo na lógica de programação? E o que typeof true retorna em JavaScript?

- (A) Lógico; "boolean"
- (B) Inteiro; "number"
- (C) Texto; "string"
- (D) Real; "number"
- (E) Lógico; "string"

**Também cai em:** Lógica de Programação.

> **Pense assim:** "sim/não" tem só duas respostas possíveis. Que tipo guarda verdadeiro ou falso? Como esse tipo se chama no JavaScript?

### Questão 30

No padrão **MVC**, qual parte é a **tela** que o usuário vê?

- (A) Model
- (B) Controller
- (C) View
- (D) Banco de dados
- (E) Servidor DNS

> **Pense assim:** "view" em inglês quer dizer "visão".

---

## 7. POO/Java

### Para entender

- **Classe × objeto:** a **classe** é o **molde** (a planta da casa). O **objeto** é a **coisa criada a partir do molde** (a casa construída). Exemplo: `Aluno` é a classe; cada aluno criado com `new Aluno()` é um objeto.
- **Tipos em Java:**
  - `String` é texto (nome);
  - `double` é número com casas decimais (preço);
  - `int` é número inteiro (quantidade em estoque);
  - `boolean` é verdadeiro ou falso.
- **Array** é uma lista de valores do mesmo tipo. As posições **começam no índice 0**: o primeiro elemento é `nomes[0]`, o segundo é `nomes[1]`.
- **Operadores lógicos:**
  - `&&` (**E**): só é verdadeiro se **as duas** condições forem verdadeiras;
  - `||` (**OU**): basta **uma** ser verdadeira;
  - `!` (**NÃO**): inverte o valor.
- **Laços de repetição:**
  - `for` e `while` testam a condição **antes** de rodar, por isso podem não rodar nenhuma vez;
  - `do-while` roda o bloco **primeiro** e testa **depois**, por isso **sempre executa pelo menos uma vez**;
  - no pseudocódigo (Portugol), o equivalente do `do-while` é o **REPITA-ATÉ**.
- **Herança:** uma classe pode herdar atributos e métodos de outra. Em Java, isso se faz com a palavra **`extends`**: `class Carro extends Veiculo`.
- **Lista em HTML:** para mostrar produtos em lista com bolinhas, use `<ul>` (veja o bloco de HTML/CSS).

### Questão 31

Qual laço sempre executa o bloco pelo menos uma vez em Java? E no pseudocódigo (Portugol)?

- (A) for; PARA
- (B) do-while; REPITA-ATÉ
- (C) while; ENQUANTO
- (D) for; ENQUANTO
- (E) while; PARA

**Também cai em:** Lógica de Programação.

> **Pense assim:** qual laço faz primeiro e pergunta depois?

### Questão 32

Um aluno é aprovado se tiver nota maior ou igual a 7 **e** frequência maior ou igual a 75%. Qual operador Java junta as duas condições?

- (A) `||`
- (B) `!`
- (C) `==`
- (D) `&&`
- (E) `%`

> **Pense assim:** as duas condições precisam ser verdadeiras ao mesmo tempo.

### Questão 33

Uma classe Produto em Java tem nome, preço e quantidade em estoque. Quais tipos são adequados, nessa ordem? E qual tag HTML cria uma lista não ordenada para mostrar os produtos?

- (A) int, String, double; `<ol>`
- (B) double, int, String; `<ul>`
- (C) String, String, String; `<table>`
- (D) String, double, int; `<ol>`
- (E) String, double, int; `<ul>`

**Também cai em:** HTML/CSS.

> **Pense assim:** nome é texto; preço tem centavos; estoque é um número inteiro. E a lista "não ordenada" é a que tem bolinhas.

### Questão 34

Qual palavra-chave do Java indica que uma classe **herda** de outra?

- (A) `extends`
- (B) `new`
- (C) `return`
- (D) `import`
- (E) `static`

> **Pense assim:** em inglês, essa palavra quer dizer "estende".

### Questão 35

Sobre classe e objeto, qual alternativa está correta?

- (A) Classe e objeto são a mesma coisa.
- (B) O objeto é o molde e a classe é criada a partir dele.
- (C) Uma classe só pode criar um único objeto.
- (D) A classe é o molde e o objeto é criado a partir da classe, com `new`.
- (E) Objetos não têm atributos.

> **Pense assim:** pense na planta de uma casa e nas casas construídas com ela.
