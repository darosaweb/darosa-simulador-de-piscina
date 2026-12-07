# Prompt inicial: daRosa - Simulador de Piscina

Este documento guarda dois prompts:

- o **prompt original**, a mensagem que deu origem ao projeto, registrada como foi escrita;
- o **prompt completo**, para entregar a uma IA que vá desenvolver o projeto do zero. Ele descreve o que o simulador faz hoje, com os valores usados no `index.html` deste repositório.

## Prompt original

Transcrito sem correções.

> Aqui no prédio temos uma piscina com 20m de comprimento, 4m de largura de 1m de Profundidade.
> Ela é conectada atro segumento com 6m de comprimento.
> Somente a parte maior, de 20m é coberta a noite com lona
> Entretatoa a parte menor, ainda que interconectada por uma passagem de 1m de largura e 30cm de profundidade, fica mais quente.
>
> Então eu lembrei que vi recentemente várias simulações de convecção criadas por você, Claude, para mostrar o efeito em
> Geladeiras e até Automóveis e salas.
>
> Então pensei: Você consegue criar uma simulação de fluxo de água e calor na piscina?
> Seria em algumas situações distintas:
> - Com Lona cobrindo, aquecedor Ligado e circulação Ligada
> - Sem Lona, aquecedor e circulação ligados
> - Sem Lona, sem aquecedor e sem circulação
> - Com Lona, sem aquecedor e sem circulação
>
> Simulando o período noturno (22h até as 08h da manhã seguite), no qual a piscina já está fechada para uso

O simulador atual foi além desse pedido: em vez de só a noite, das 22h às 08h, ele cobre 24 horas, com a lona recolhida e aquecedor e circulação ligados às 07h, e inclui sol, consumo de energia e custo.

## Prompt completo

Copie tudo a partir da linha abaixo.

---

## O que eu quero

Construa o **daRosa - Simulador de Piscina**: uma página web em português do Brasil que simula, de forma interativa, o fluxo de água, o calor e o consumo de energia de uma piscina aquecida ao longo de 24 horas, das 22h às 22h do dia seguinte.

A página roda quatro situações noturnas ao mesmo tempo, lado a lado, para responder a uma pergunta prática de condomínio: **vale mais a pena cobrir a piscina com lona, desligar o aquecedor e a circulação à noite, as duas coisas ou nenhuma?** O leitor é um morador ou síndico, não um engenheiro. Ele precisa ver a água se movendo, comparar as temperaturas e ler o custo em reais.

É um modelo simplificado para comparar cenários. Não precisa prever décimos de grau nem a conta de luz exata, e a página deve dizer isso.

## Restrições de entrega

- Um único arquivo `index.html`, com CSS e JavaScript embutidos. Sem build, sem framework, sem bibliotecas.
- Os únicos recursos externos são as fontes do Google Fonts (Bricolage Grotesque para títulos, IBM Plex Sans para o texto) e um `logo.png` local, usado como ícone e no cabeçalho.
- Deve funcionar aberto direto do disco e publicado no GitHub Pages a partir da raiz da branch `main`. Inclua um arquivo `.nojekyll` vazio e um `README.md` curto.
- Todo o texto da interface em português do Brasil, com vírgula decimal.
- Tema claro e escuro seguindo `prefers-color-scheme`. Layout responsivo com largura máxima de 1180 px.
- Com `prefers-reduced-motion`, a simulação começa pausada e não há animações de CSS.

## A piscina

Corte longitudinal 2D, com 27 m de comprimento e 1 m de profundidade máxima:

| Trecho | Posição | Largura | Profundidade |
|---|---|---|---|
| Parte maior | 0 a 20 m | 4 m | 1 m |
| Passagem | 20 a 21 m | 1 m | 0,3 m |
| Parte menor | 21 a 27 m | 4 m | ajustável, de 0,4 a 1 m (padrão 1 m) |

A passagem rasa funciona como uma soleira entre as duas partes. A largura entra no modelo só como média por coluna, `b(x)`.

## O modelo físico

Escoamento incompressível com aproximação de Boussinesq, resolvido no corte 2D com largura variável.

**Malha e passo de tempo**

- Células de 0,1 m × 0,05 m (270 × 20), malha deslocada (velocidades nas faces, temperatura e pressão no centro).
- Passo de tempo adaptativo: o menor entre 1,5 s e o limite CFL de 0,35.
- A cada passo: quantidade de movimento, projeção de pressão, temperatura, partículas.

**Quantidade de movimento**

- Advecção upwind de primeira ordem e difusão com viscosidade turbulenta fixa: 5×10⁻⁵ m²/s com a bomba parada e 1,2×10⁻⁴ m²/s com a bomba ligada. A difusividade térmica é igual à viscosidade.
- Empuxo na velocidade vertical: g·β·(T − T média da piscina), com β = 2,8×10⁻⁴ por °C.
- Paredes e fundo sem escorregamento; superfície livre sem atrito.

**Pressão**

- Equação de Poisson ponderada pela largura, com as vazões da bomba como fontes e sumidouros.
- SOR com 14 iterações por passo e fator 1,6, reaproveitando a solução do passo anterior.
- Antes e depois da projeção, corrija a velocidade horizontal de cada coluna para que a vazão integrada na vertical bata exatamente com as fontes acumuladas. Sem isso a massa não fecha na passagem.

**Temperatura**

- Advecção upwind conservativa e difusão, com ρ·cp = 4,17×10⁶ J/(m³·°C).
- A água que entra pelos retornos chega na temperatura de saída do aquecedor.

**Perda de calor na superfície** (W/m², com vento `v` em m/s, água `Tw`, ar `Ta`)

- Evaporação: `(0,089 + 0,0782·v) · (psat(Tw) − pa)`, nunca negativa. `psat` é a fórmula de Magnus, e `pa` é a umidade relativa da madrugada vezes `psat` da mínima do ar, mantida fixa o dia todo.
- Convecção: `(3,1 + 4,1·v) · (Tw − Ta)`.
- Radiação: emissividade 0,95 para um céu 8 °C mais frio que o ar.
- Multiplique a perda de cada célula por um fator aleatório entre 0,85 e 1,15 (gerador com semente fixa) para disparar as plumas de convecção natural.

**Lona**

- Cobre só a parte maior.
- Corta 95% da evaporação e 30% da convecção e da radiação.
- Deixa passar 30% do sol.

**Clima**

- Ar: cossenoide entre a mínima e a máxima, com pico às 15h.
- Sol: nasce às 05h18 e se põe às 18h48, céu limpo. Intensidade `0,9 · pico · sen(π·x)^1,2`, com `x` indo de 0 a 1 ao longo do dia claro.
- Do sol que entra, 45% são absorvidos na primeira camada; o resto decai com a profundidade (coeficiente 0,6 por metro) e o que sobra aquece o fundo.

**Bomba, retornos e ralos**

- A vazão da motobomba se divide igualmente entre os retornos e entre os ralos. Os jatos entram sem impulso.
- Retorno da água aquecida, quatro opções: nas duas pontas (padrão), ao longo das laterais (distribuído por todas as colunas das duas partes), só na parte menor, só na parte maior. Os retornos ficam a cerca de 22 cm da superfície.
- Sucção, duas opções: dois ralos de fundo no centro da parte maior mais um no centro da menor (padrão), ou um só no centro da maior.

**Aquecedor (bomba de calor)**

- Só funciona com a motobomba ligada.
- Termostato com histerese, lendo a temperatura da água de sucção: liga abaixo do ajuste menos 0,2 °C e desliga ao atingir o ajuste.
- Potência térmica constante: a água de retorno sai a `T sucção + potência / (ρ·cp·vazão)`.
- Consumo elétrico: calor entregue dividido pelo COP. O COP cai 2,5% por grau de ar abaixo de 25 °C, com piso de 2,5.
- Some o consumo da motobomba enquanto ela estiver ligada.

## Os quatro cenários

Todos partem da mesma água às 22h e diferem só na noite:

1. Com lona, aquecedor e circulação ligados
2. Sem lona, aquecedor e circulação ligados
3. Sem lona, tudo desligado
4. Com lona, tudo desligado

**Às 07h, em todos:** a lona é recolhida e aquecedor e circulação são ligados. Dali em diante a configuração é igual; o que muda é de onde cada cenário parte e quanto o aquecedor precisa repor.

## Parâmetros ajustáveis

Controles deslizantes, cada um mostrando o valor atual com a unidade:

| Parâmetro | Mín. | Máx. | Passo | Padrão |
|---|---|---|---|---|
| Ar: mínima da madrugada | 8 | 26 | 0,5 | 19 °C |
| Ar: máxima da tarde | 16 | 38 | 0,5 | 27 °C |
| Sol no pico (0 = sombra) | 0 | 1000 | 50 | 700 W/m² |
| Vento | 0 | 3 | 0,1 | 0,5 m/s |
| Umidade do ar na madrugada | 40 | 95 | 5 | 75 % |
| Água às 22h | 24 | 32 | 0,5 | 28 °C |
| Termostato do aquecedor | 26 | 32 | 0,5 | 28 °C |
| Potência do aquecedor | 5 | 40 | 1 | 20 kW |
| COP da bomba de calor (ar a 25 °C) | 3 | 7 | 0,1 | 5,5 |
| Vazão da motobomba | 5 | 30 | 1 | 15 m³/h |
| Potência da motobomba | 0,2 | 2,2 | 0,05 | 0,75 kW |
| Tarifa de energia | 0,5 | 1,5 | 0,01 | 0,95 R$/kWh |
| Profundidade da parte menor | 0,4 | 1 | 0,1 | 1 m |

Mais duas listas de seleção: retorno da água aquecida e sucção, com as opções descritas acima.

Mudar qualquer valor reinicia os quatro cenários. A exceção é a tarifa, que só recalcula o custo. Avise na tela que os valores iniciais são suposições e devem ser ajustados para o prédio de quem usa.

## A página, de cima para baixo

1. **Cabeçalho:** logo, título "daRosa - Simulador de Piscina", subtítulo "24 horas de fluxo de água, calor e energia" e um parágrafo explicando o que se vê.
2. **Condições:** o painel de parâmetros.
3. **Barra de controle:**
   - relógio grande (começa em 22:00) com a temperatura do ar embaixo;
   - barra de progresso das 24 horas;
   - botão Pausar / Continuar, que vira "Rodar de novo" ao final;
   - botão Reiniciar;
   - Velocidade: Normal (10 s simulados por quadro) ou **Rápida** (30 s por quadro), com Rápida como padrão;
   - Escala de cor: Por cenário (cada faixa usa a própria mínima e máxima) ou **Comum** (as quatro usam a mesma), com Comum como padrão.
4. **Os quatro cortes da piscina, empilhados.** Cada faixa tem:
   - número colorido do cenário, relógio, nome e uma etiqueta de fase ("Noite: bomba ligada", "Noite: bomba parada, só convecção natural" ou "Dia, desde 07h: sem lona, bomba e aquecedor ligados");
   - leitura da temperatura média da parte maior, da menor e a diferença;
   - o corte desenhado em canvas, com a altura ampliada 4× em relação ao comprimento. A cor é a temperatura, numa escala azul, bege e laranja-avermelhado. Cerca de 260 partículas seguem a água e deixam riscos curtos, renascendo nos retornos quando chegam a um ralo;
   - marcações: ▶ e ◀ para os retornos (em vermelho quando o aquecedor está ligado), ▼ para os ralos e um traço grosso no topo para a lona;
   - legenda com a mínima e a máxima da escala e o estado do aquecedor (ligado agora, em espera pelo termostato, ou desligado).
   - Acima das faixas, uma régua indicando a parte maior e a parte menor.
5. **Temperatura média ao longo das 24 horas:**
   - dois gráficos de linha lado a lado (parte maior e parte menor), uma linha por cenário, pontos a cada 2 minutos simulados, linha tracejada marcando 07h e dica ao passar o mouse com os quatro valores;
   - tabela com uma linha por cenário: temperatura da maior, da menor, diferença, calor entregue (kWh térmicos), bomba de calor, motobomba e total (kWh elétricos) e custo em reais.
6. **Dois quadros de texto:** "O que observar", com as conclusões principais, e "Limites do modelo", com as simplificações listadas neste prompt. Escreva as conclusões só depois de rodar a simulação e use os números que ela der.

## Desempenho

- Cada cenário roda em um Web Worker próprio, criado a partir do código do modelo embutido na página (Blob). Se workers não estiverem disponíveis, rode na própria página.
- A cada quadro, a página pede aos quatro cenários que avancem o mesmo intervalo e só redesenha quando os quatro responderem, para que os relógios fiquem sincronizados.
- Ao reiniciar, descarte respostas de execuções anteriores.
- Os canvases devem respeitar o `devicePixelRatio` e se redesenhar ao redimensionar a janela.

## Como saber que ficou certo

Com os valores padrão, a versão atual informa na própria página estes resultados para as 24 horas. Use como referência de ordem de grandeza, não como meta exata:

- Tudo desligado à noite, com lona: cerca de 35 kWh.
- Tudo ligado, com lona: cerca de 55 kWh.
- Tudo desligado, sem lona: cerca de 52 kWh.
- Tudo ligado, sem lona: cerca de 79 kWh.
- Os cenários desligados amanhecem de 1 a 2,5 °C mais frios e levam a manhã para recuperar.
- Com retorno nas duas pontas e sem lona, a parte menor chega às 07h cerca de 0,8 °C mais quente que a maior.
- Com lona, a perda de calor da parte maior cai para cerca de um terço.

Confira também que:

- a simulação permanece estável durante as 24 horas em todas as combinações de parâmetros;
- sem lona aparecem plumas de água fria descendo da superfície, e com lona elas quase somem;
- na passagem, só os 30 cm de cima trocam água entre as duas partes;
- o relógio, a barra de progresso e os quatro cortes avançam juntos.
