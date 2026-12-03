# Power Bank Solar com Monitoramento por ESP32

Protótipo experimental de carregamento de uma célula de íons de lítio por energia solar, com conversão de tensão para saída USB e interface local de monitoramento.

**Projeto acadêmico — Engenharia da Computação, Universidade Presbiteriana Mackenzie, 2º semestre de 2026.**

**Status:** prova de conceito funcional em condições específicas de teste; não é um produto final nem um projeto elétrico validado para reprodução direta.

## Sumário

- [Objetivo](#objetivo)
- [Avisos importantes](#avisos-importantes)
- [Arquitetura](#arquitetura)
- [Componentes e ferramentas](#componentes-e-ferramentas)
- [Configuração elétrica utilizada](#configuração-elétrica-utilizada)
- [Monitoramento e firmware](#monitoramento-e-firmware)
- [Metodologia](#metodologia)
- [Ensaios e resultados](#ensaios-e-resultados)
- [Problemas e limitações](#problemas-e-limitações)
- [Recomendações para uma nova versão](#recomendações-para-uma-nova-versão)
- [Conclusão](#conclusão)
- [Referências técnicas](#referências-técnicas)

## Objetivo

O projeto surgiu de uma atividade acadêmica em que os grupos deveriam desenvolver uma solução relacionada aos Objetivos de Desenvolvimento Sustentável (ODS) da ONU. A proposta se relaciona principalmente à **ODS 7 — Energia limpa e acessível**, pela aplicação de energia solar e armazenamento elétrico.

O objetivo foi desenvolver um protótipo capaz de captar energia de um pequeno painel fotovoltaico, armazená-la em uma célula recarregável de lítio e disponibilizar uma saída próxima de 5 V para dispositivos USB de baixa potência. Em paralelo, foi desenvolvido um sistema embarcado para acompanhar o comportamento térmico e elétrico do conjunto.

A montagem foi utilizada para estudar conversão DC-DC, carregamento de baterias, instrumentação, programação embarcada e resolução de problemas de integração entre hardware e software. Não foi realizado um estudo formal de rendimento energético ou viabilidade comercial.

## Avisos importantes

> [!WARNING]
> **Esta montagem foi experimental.** O fato de o protótipo ter funcionado em determinados testes não comprova sua segurança, confiabilidade ou estabilidade em todas as condições. Este README registra inclusive decisões que não devem ser repetidas em um projeto definitivo.
>
> O painel de 7 W chegou a apresentar aproximadamente 8,5 V, ultrapassando o limite absoluto de 8 V indicado na documentação do TP4056 consultada. O módulo continuou funcionando, mas isso não significa que tenha permanecido íntegro ou que essa condição seja aceitável.
>
> Para uma nova montagem didática de baixa potência, recomenda-se um painel menor, com potência inferior a 7 W e tensão de circuito aberto compatível com o circuito regulador, além de monitoramento contínuo da tensão e proteção física contra sobretensão. Potência menor, isoladamente, não garante segurança.
>
> **O painel solar destinava-se ao carregamento da célula de lítio, e não à alimentação do ESP32.** O ESP32, seu display e o sensor de temperatura eram alimentados externamente por USB. Não foi demonstrada autonomia energética do sistema completo.

> [!CAUTION]
> **Reprodução não recomendada — risco de lesões e danos materiais.**
>
> Os autores não recomendam a reprodução desta montagem, nem sua utilização conforme a configuração experimental descrita neste repositório. O conteúdo tem finalidade exclusivamente acadêmica, educacional e documental; não constitui manual de montagem, projeto validado ou garantia de segurança.
>
> Tanto uma reprodução incorreta quanto uma reprodução fiel à montagem original podem causar curto-circuito, sobretensão, superaquecimento, danos à bateria e aos equipamentos conectados, incêndio, queimaduras e outras lesões pessoais. O funcionamento observado durante os ensaios não elimina esses riscos.
>
> Qualquer pessoa que, apesar deste aviso, decida reproduzir, modificar, testar ou utilizar o circuito o fará por sua própria conta e risco. Os autores não assumem responsabilidade por danos materiais, danos a equipamentos, lesões pessoais ou outros prejuízos decorrentes dessas iniciativas de terceiros, na medida permitida pela legislação aplicável.
>
> Qualquer desenvolvimento futuro baseado nesta experiência exige avaliação técnica independente por profissional qualificado, revisão do projeto elétrico, dimensionamento dos componentes, proteções adequadas e ensaios de segurança antes de sua utilização. Não se deve interpretar a publicação como aprovação ou incentivo à reprodução.

Não deixe a célula carregando sem supervisão; utilize uma célula de procedência conhecida, proteção adequada, limites de corrente e temperatura do fabricante e uma superfície não inflamável. Interrompa os testes diante de aquecimento anormal, deformação, cheiro, ruído elétrico persistente ou tensão fora dos limites. Não conecte um celular antes de verificar a saída com carga de teste. O monitoramento por software não substitui proteções elétricas independentes.

## Arquitetura

A montagem foi dividida em dois subsistemas, um para energia e outro para monitoramento.

```mermaid
flowchart TD
    A[Painel solar 7 W] --> B[Condicionamento da entrada]
    B --> C[TP4056 - carregamento Li-ion]
    C --> D[Célula 18650 - 1S]
    D --> E[Conversor Boost MT3608]
    E --> F[Filtragem capacitiva]
    F --> G[Saída USB-C ~5 V]
    H[Fonte externa USB / computador] --> I[ESP32 com display]
    I --> J[DS18B20 - temperatura]
    J -. Temperatura superficial .-> D
    C -. Sinais de estado dos LEDs .-> K[Interface resistiva experimental]
    K -. Sinais de monitoramento .-> I
```

O diagrama é funcional e não representa um esquema elétrico completo, pinagem de conexão ou isolamento galvânico. A etapa de condicionamento utilizou o LM2596 em parte dos testes; houve também uma configuração histórica com ligação direta, descrita abaixo por transparência, não como recomendação.

A bateria era o elemento de armazenamento e a fonte da etapa elevadora de tensão. O ESP32 permanecia fora desse caminho de potência, evitando que seu display e seu consumo interferissem diretamente no orçamento energético do carregador durante os ensaios. Os sinais entre os subsistemas exigem referência de terra e compatibilidade de níveis elétricos, ou isolamento apropriado. Alimentações separadas não significam isolamento galvânico.

## Componentes e ferramentas

| Componente | Especificação registrada | Função |
| --- | --- | --- |
| Painel fotovoltaico | 7 W; aproximadamente 25 × 12,5 cm; referência nominal de ~7 V e ~1 A; tensão observada até 8,5 V | Fonte de energia solar |
| LM2596 | Módulo conversor buck, ajustado para aproximadamente 5 V | Redução da tensão antes do carregador |
| TP4056 | Carregador linear para uma célula Li-ion de 4,2 V, com LEDs de estado | Controle de carregamento CC/CV |
| Célula recarregável | 18650 Li-ion, 1S, 4,2 V ao final da carga; capacidade declarada de 4.800 mAh | Armazenamento de energia |
| Suporte de célula | Para uma célula | Conexão e fixação |
| MT3608 | Módulo conversor boost ajustável | Elevação da tensão da bateria para ~5 V |
| Saída USB-C | Conector/módulo utilizado na montagem | Conexão de dispositivos externos |
| ESP32 inicial | Placa de desenvolvimento usada nos primeiros ensaios | Aquisição de sinais e monitoramento inicial |
| ESP32-4848S040C_I | ESP32-S3, display ST7701S 480 × 480, touch GT911; Flash 16 MB e PSRAM 8 MB conforme identificação registrada | Interface gráfica local final |
| DS18B20 | Sensor digital de temperatura 1-Wire | Monitoramento térmico |
| Resistores | Valores variados; entre eles 10 kΩ, 1 kΩ, 1 kΩ e 47 kΩ | Divisão de tensão e experimentos de aquisição |
| Capacitores | Cerâmicos e eletrolíticos; valores finais não registrados | Filtragem, redução de ruído na saída USB |
| Multímetro | Instrumento utilizado nos ensaios | Medições de tensão e conferência do circuito |
| Placa de testes, fios e jumpers | Montagem experimental | Interligação e alterações durante os testes |
| Ferro de solda / estação de retrabalho | Ferramentas de bancada | Modificação dos pontos dos LEDs e reparos |
| Computador e cabo USB | Alimentação externa e comunicação serial | Programação, depuração e alimentação do ESP32 |

A corrente de ~1 A do painel e a capacidade de 4.800 mAh da célula são informações nominais/declaradas, não resultados de ensaios independentes. O resistor PROG efetivamente instalado no TP4056, o tipo exato de proteção da célula/módulo e os valores finais dos capacitores não foram confirmados. Não se deve assumir que o carregador entregava 1 A constantemente, nem que a bateria realmente armazenava 4.800 mAh.

## Configuração elétrica utilizada

### 1. Painel solar e LM2596

O painel utilizado tinha potência nominal de 7 W. Durante os testes, sua tensão variou com a iluminação e a carga conectada. Foram registradas tensões na ordem de 6–8,5 V em condições de iluminação mais favoráveis e situações em que a alimentação disponível não chegou sequer a 3,8 V.

Inicialmente, o painel foi ligado ao TP4056. Após a observação de aproximadamente 8,5 V em iluminação intensa, foi acrescentado um módulo LM2596, ajustado com auxílio do multímetro para cerca de 5 V. O módulo TP4056 não apresentou falha imediata perceptível após o episódio, mas não foi submetido a testes capazes de descartar danos latentes.

A seleção entre a ligação direta e o caminho pelo LM2596 foi realizada manualmente, conforme as condições observadas durante a montagem experimental. Essa abordagem dependia do operador e não protegia contra mudanças rápidas de luminosidade. **Não é uma topologia recomendada para reprodução.**

O LM2596 é um conversor redutor, não um elevador nem um regulador solar MPPT. Quando a tensão de entrada se aproxima da saída desejada, pode deixar de regular adequadamente, sobretudo sob carga. A leitura de tensão em vazio do painel não comprova que ele conseguirá fornecer a corrente necessária.

### 2. TP4056 e célula de lítio

O TP4056 realiza o carregamento de uma única célula Li-ion mediante controle de corrente e tensão (CC/CV). O valor nominal de tensão final é 4,2 V; a corrente de carga depende do resistor de programação, das condições térmicas e da fonte disponível.

Por ser linear, o carregador dissipa parte da energia como calor. Uma aproximação da dissipação durante a carga é:

```text
P_dissipada ≈ (V_entrada - V_bateria) × I_carga
```

A corrente real não foi medida de modo contínuo e validado; portanto, não é possível calcular a dissipação ou o rendimento real da montagem a partir desse modelo.

A célula foi instalada em suporte e teve sua tensão acompanhada em diferentes momentos com multímetro. Sua capacidade nominal declarada não foi aferida por um ciclo de carga e descarga controlado.

O TP4056 não é, sozinho, um sistema completo de gerenciamento de potência nem garante proteção contra descarga excessiva da célula. Não foi validado um circuito de power path para separar carregamento e consumo simultâneos. Uma carga conectada durante a recarga pode interferir no critério de término do carregamento.

### 3. Modificação dos LEDs do TP4056

Uma das dificuldades do projeto foi obter informações do carregador sem realizar novas soldas diretamente nos terminais do circuito integrado.

Os LEDs vermelho e azul foram removidos e fios foram soldados nos respectivos pontos da placa para aproveitar os sinais de indicação de estado. A proposta passou a utilizar esses sinais na interface de monitoramento, sem novas intervenções nos pinos PROG e BAT.

| Estado dos indicadores originais | Interpretação pretendida |
| --- | --- |
| Vermelho ativo | Carregamento em andamento |
| Azul ativo | Término de carga indicado pelo carregador |
| Ambos inativos | Sem indicação ativa: entrada insuficiente, carregador desabilitado ou outro estado a investigar |
| Ambos ativos, leitura flutuante ou incoerente | Estado indeterminado; não atualizar a estimativa como se fosse uma medição válida |

As saídas CHRG e STDBY do TP4056 são do tipo open-drain: quando ativas, são puxadas para nível baixo; quando inativas, ficam em alta impedância. Os pads dos LEDs de um módulo podem incluir resistores ligados à alimentação e não devem ser tratados automaticamente como saídas lógicas de 3,3 V.

Nos testes houve uma leitura da ordem de 0,47 V em um jumper do LED e valores próximos de 3 V em condições de alimentação solar insuficiente. Esses valores não representam necessariamente tensão da bateria ou corrente de carregamento.

Uma interface definitiva deve identificar cada pad com multímetro e esquema da placa, implementar adaptação de nível e impedir que tensões acima do limite do GPIO ou alimentação reversa atinjam o ESP32, inclusive quando qualquer uma das fontes estiver desligada.

### 4. Divisor resistivo e estimativas

O sistema passou por diferentes arranjos de resistores e pontos de aquisição. Na etapa com a placa ESP32 inicial, uma das associações registradas foi:

```text
Sinal monitorado ── 10 kΩ ── 1 kΩ ── 1 kΩ ──●── 47 kΩ ── GND
                                           │
                                      ADC GPIO34
```

Para um divisor ideal, com essa ordem específica:

```text
R_superior = 10 kΩ + 1 kΩ + 1 kΩ = 12 kΩ
R_inferior = 47 kΩ
R_total    = 59 kΩ
V_ADC      = V_sinal × 47/59
V_sinal    = V_ADC × 59/47
I_divisor  = V_sinal / 59 kΩ
```

Com 3,70 V na entrada, a previsão ideal seria aproximadamente 2,95 V no ADC. Com 4,20 V, aproximadamente 3,35 V, valor já inadequado como margem de segurança para um GPIO de 3,3 V. Se o sinal fosse de 5 V, o nó chegaria a aproximadamente 3,98 V. **Essa associação não é segura para ser reproduzida diretamente e não deve ser reaproveitada na placa ESP32-S3 sem redimensionamento e proteção.**

A alta impedância da associação também pode prejudicar a leitura do ADC. O modelo ideal pressupõe fonte de baixa impedância, referência comum e ausência de outras cargas relevantes no nó.

Em um ensaio, 3,70 V na bateria corresponderam a uma leitura reportada de 2,87 V no ADC; em outro, 3,89 V corresponderam a 2,89 V. Também houve leituras de 0,01 V junto ao resistor de 47 kΩ e 0,92 V em um ponto anterior, durante uma investigação de montagem. Os registros não comprovam que todas as medições foram feitas com o mesmo ponto de origem e a mesma configuração.

O método de estimativa explorado utilizou a Lei de Ohm e os valores dos resistores em série para calcular grandezas aproximadas do ramo monitorado. Entretanto, a corrente calculada em um divisor ligado em paralelo é a corrente **do próprio divisor**, não a corrente que carrega a bateria. Da mesma forma, o sinal do LED apenas informa o estado do carregador; ele não é uma saída proporcional à corrente de carga.

Consequentemente, as estimativas exibidas no protótipo são experimentais e não constituem medições validadas de corrente, potência ou energia entregue à célula. Para obter esses parâmetros, uma nova versão precisaria medir diretamente a corrente no caminho de potência, com sensor apropriado e calibrado, além da tensão correspondente.

### 5. Conversão Boost e saída USB

A tensão da célula varia ao longo de seu ciclo de uso e é inferior aos 5 V desejados na saída USB. Para elevar essa tensão, utilizou-se um conversor MT3608, ajustado para aproximadamente 5 V.

Um conversor boost não cria energia; a corrente disponível na saída depende da corrente da bateria e do rendimento do conversor. A relação aproximada é:

```text
V_saida × I_saida ≈ eficiência × V_bateria × I_bateria
```

Nos primeiros testes com celular, foram observados avisos de verificação do carregador e ruído audível. Foram acrescentados capacitores cerâmicos e eletrolíticos próximos à saída USB para reduzir oscilações. O ruído relatado diminuiu/desapareceu após a intervenção, mas não foram realizadas medições de ripple com osciloscópio que permitissem comprovar a estabilidade.

A utilização de um conector USB-C não implica automaticamente conformidade com USB-C, USB Power Delivery ou protocolos de carregamento rápido. Não houve validação dos sinais CC, da corrente anunciada ou da compatibilidade com todos os celulares. Esses fatores, além da queda de tensão sob carga, podem explicar falhas de reconhecimento, mas a causa exata não foi comprovada.

## Monitoramento e firmware

### Evolução das placas

O monitoramento inicial foi desenvolvido em uma placa ESP32 convencional, com MicroPython, ADC no GPIO34 e testes do DS18B20 no GPIO26. Nessa etapa houve experimentos de telemetria por Wi-Fi e comparação entre dashboard e multímetro.

Posteriormente, o sistema migrou para uma placa ESP32-4848S040C_I, baseada no ESP32-S3, com tela integrada ST7701S de 480 × 480 pixels e touch GT911. A interface final foi concebida para funcionar localmente, sem depender de Wi-Fi e sem alarme sonoro.

**A pinagem das duas placas não é intercambiável.** GPIO34/GPIO26 são registros da etapa inicial e não devem ser tratados como pinagem final da placa com display.

### Software e ambiente

- MicroPython com suporte a LVGL 9 na placa com display.
- Thonny para testes, envio de scripts, acesso ao REPL e depuração serial.
- Drivers do display RGB/ST7701S, `lcd_bus`, `spi3wire` e `task_handler`.
- Driver de touch compatível com GT911, utilizado nas versões interativas.
- `machine`, `onewire` e `ds18x20` para aquisição de sinais e temperatura, conforme a versão.
- `main.py` como arquivo de inicialização automática, após validação em execução manual.

O firmware comum de MicroPython não necessariamente contém os módulos necessários para essa tela. Durante o desenvolvimento, foi necessário reinstalar/compilar o firmware com suporte ao LVGL e aos drivers adequados.

### Configuração de display registrada

Os valores abaixo foram recuperados do script de teste `hud_5_paineis_corrigida.py`, derivado da inicialização de display que funcionou na placa. São um registro de software, não uma pinagem geral de sensores.

| Interface | GPIO / parâmetro |
| --- | --- |
| RGB HSYNC / VSYNC / DE / PCLK | 16 / 17 / 18 / 21 |
| RGB D0–D15 | 4, 5, 6, 7, 15, 8, 20, 3, 46, 9, 10, 11, 12, 13, 14, 0 |
| SPI de configuração SCL / SDA / CS | 48 / 47 / 39 |
| Backlight | 38 |
| Frequência RGB / SPI | 12 MHz / 500 kHz |
| Formato de cor | RGB565 |
| Inicialização ST7701 | `type=9` |
| Buffer gráfico | Alocado em PSRAM, parcial |

Durante a evolução do sistema foram avaliados GPIO1 para ADC, GPIO40 para DS18B20 e GPIO2 para sinal de carregamento; também foram considerados os terminais RX, TX e IO2 disponíveis. A correspondência física e a pinagem efetivamente usada por todos os sensores na última revisão não ficaram confirmadas nos registros recuperados. A configuração do firmware final deve ser confrontada com o esquema da revisão exata da placa antes de ligar sensores.

### Interface gráfica (HUD)

A interface foi organizada em cinco painéis, com fundo escuro e indicadores em verde, azul, amarelo e vermelho:

| Região | Informação |
| --- | --- |
| Central | Indicador circular de carga estimada, estado do sistema e dados principais |
| Superior esquerda | Gráfico de comportamento elétrico/tensão |
| Superior direita | Gráfico de temperatura |
| Inferior esquerda | Alertas relacionados às condições elétricas |
| Inferior direita | Alertas de temperatura |

Também foi desenvolvida uma segunda tela de visualização geométrica dos componentes, acessível por uma barra lateral, representando o painel, os módulos conversores, o carregador, o ESP32, o conjunto resistivo e a célula. Essa tela era uma representação visual do protótipo, e não uma simulação elétrica ou térmica validada.

O sensor DS18B20 foi utilizado para acompanhamento térmico. A leitura corresponde à temperatura na região do sensor e não necessariamente à temperatura interna da célula. O contato físico, o posicionamento e o tempo de resposta influenciam o resultado. Os avisos da HUD são informativos: não substituem um circuito de corte térmico independente.

### Estimativa do estado de carga (SoC)

O estado de carga foi tratado como uma estimativa visual. Foram explorados inicialmente modelos baseados na tensão da bateria e, depois, aproximações baseadas no estado indicado pelo TP4056 e no tempo de carregamento.

A tensão de uma célula Li-ion não se relaciona linearmente com sua porcentagem de carga, especialmente durante carga ou descarga. O indicador de término do TP4056 também não determina a capacidade efetiva da célula.

Uma revisão da HUD reduziu a velocidade de crescimento do percentual, que anteriormente subia mais rápido que o comportamento esperado da bateria. A intenção foi tornar a estimativa mais conservadora. Não houve calibração completa por contagem de coulombs ou ensaio de capacidade.

O firmware de teste recuperado (`hud_5_paineis_corrigida.py`) utiliza dados simulados, sem sensores ativos, para validar a interface gráfica. Ele não deve ser confundido com uma versão de instrumentação real. Em uma futura publicação do código, versões demonstrativas devem permanecer explicitamente identificadas e leituras inválidas devem aparecer como indisponíveis, em vez de números fictícios.

## Metodologia

O desenvolvimento seguiu uma abordagem experimental e iterativa, com alterações realizadas a partir do comportamento observado em bancada.

1. **Definição da arquitetura:** separar captação, carregamento, armazenamento, conversão de saída e monitoramento.
2. **Caracterização inicial do painel:** observar a tensão sob diferentes condições de iluminação com o multímetro, identificando a necessidade de condicionamento da entrada.
3. **Testes de carregamento:** acompanhar o comportamento do TP4056, os indicadores de estado e a tensão da célula em diferentes momentos.
4. **Adequação da entrada:** ajustar o LM2596 para cerca de 5 V após constatar tensão excessiva do painel; seleção manual durante o desenvolvimento, sem proteção automática validada.
5. **Testes da saída:** ajustar o conversor boost, observar o reconhecimento do carregador pelo celular e investigar ruídos e instabilidades.
6. **Filtragem:** acrescentar capacitores na saída e observar qualitativamente a mudança de comportamento.
7. **Instrumentação:** testar o DS18B20, redes resistivas, ADC e sinais dos LEDs, confrontando leituras disponíveis com o multímetro.
8. **Integração de software:** migrar para o ESP32 com display integrado, testar a interface em etapas, adicionar gráficos, indicadores e navegação.
9. **Ajustes finais:** revisar estimativas de carga, comportamento do sensor, apresentação dos dados e problemas de inicialização e touch.
10. **Apresentação acadêmica:** demonstrar a prova de conceito e discutir o funcionamento e os desafios enfrentados.

A metodologia foi exploratória, não um protocolo metrológico controlado. Não foram mantidas séries completas e simultâneas de irradiância, tensão, corrente, temperatura e tempo. Por isso, os resultados devem ser interpretados como observações de bancada e não como caracterização quantitativa de desempenho.

## Ensaios e resultados

| Ensaio ou observação | Resultado registrado | Interpretação / limitação |
| --- | --- | --- |
| Painel em condição favorável | Aproximadamente 6–8,5 V | Variação significativa; pico excessivo para o TP4056 |
| Entrada após ajuste do LM2596 | Cerca de 5 V | Ajuste de bancada; regulação não garantida para toda condição de luz |
| Iluminação insuficiente | Painel não atingiu 3,8 V em testes finais | Não demonstra carregamento solar efetivo nesse momento |
| Tensão da célula em diferentes ensaios | 3,89 V; 3,80 V; 3,77 V; 3,70 V; 3,67 V | Valores de momentos e configurações diferentes; não formam uma curva de carga controlada |
| Comparação inicial com o multímetro | 3,670 V no multímetro e 3,786 V no dashboard | Diferença de +0,116 V, aproximadamente 3,16%; necessidade de calibração |
| Carregamento experimental de celular | Aproximadamente 6 pontos percentuais em 10 minutos | Resultado pontual; houve aviso de verificação do carregador |
| Filtragem na saída | Redução/desaparecimento do ruído audível relatado | Melhora qualitativa; sem medição de ripple ou certificação USB |
| Interface gráfica | Display e HUD demonstrados; touch funcional em versões interativas | Não comprova precisão dos dados ou estabilidade prolongada |
| Apresentação do projeto | Protótipo apresentado e retornos positivos ao grupo | Resultado acadêmico, não homologação técnica |

O aumento de aproximadamente 6 pontos percentuais na bateria do celular indica que houve transferência de energia suficiente para que ele sinalizasse carregamento naquele ensaio. Não permite extrapolar uma taxa de carga constante nem comprovar que a energia utilizada havia sido armazenada exclusivamente a partir do painel solar.

## Problemas e limitações

| Problema | Tratamento durante o desenvolvimento | Limitação restante |
| --- | --- | --- |
| Sobretensão do painel | Inclusão do LM2596 após observar 8,5 V | Sem proteção automática validada; ligação direta não recomendada |
| Baixa luminosidade | Observação com multímetro e ajustes manuais | Ausência de controle de ponto de máxima potência ou limitação adaptativa da corrente |
| Divisão e distribuição de energia | Separação funcional da potência e do monitoramento | Sem validação de isolamento galvânico ou contenção de falhas |
| Queda de tensão / ruído na saída | Ajuste do boost e adição de capacitores | Estabilidade sob carga e transientes não caracterizados |
| Reconhecimento irregular por celulares | Testes e alterações da saída | Interface USB-C e causa exata do problema não validadas |
| Leituras analógicas divergentes | Reconfiguração de resistores e comparação com multímetro | Calibração, impedância e níveis de segurança ainda pendentes |
| Estimativa de corrente a partir do ramo resistivo | Aplicação da Lei de Ohm e observação dos indicadores | Não mede a corrente real da célula |
| Porcentagem de carga subindo rapidamente | Revisão do algoritmo de estimativa | SoC sem validação por ensaio de capacidade |
| Temperatura com leituras inconsistentes | Revisão de sensor, conexões e software | Sem comparação térmica de referência documentada |
| Curto acidental e problemas de montagem | Diagnóstico, desmontagem, reconexão e reinstalação de firmware em etapas | Sem certificação de integridade elétrica após os incidentes |
| Queda física do protótipo | Remontagem e substituição/ajuste de resistores | Necessidade de fixação mecânica, gabinete e alívio de tração |
| Touch travando após animação, cortes e desalinhamentos | Revisões da HUD e da tela geométrica | Estabilidade final em testes prolongados não documentada |
| Inicialização automática inconsistente | Testes com `main.py` e revisão da inicialização | Autostart final não confirmado de forma independente |

Além disso, não foram medidos de maneira validada a eficiência energética total, a capacidade efetiva da célula, a energia solar captada em Wh, a corrente contínua de carga ou descarga, a autonomia, a corrente máxima USB, a estabilidade térmica prolongada e o desempenho em ciclos repetidos.

## Recomendações para uma nova versão

### Prioridade 1 — Segurança da alimentação solar

Para uma montagem didática semelhante e de menor potência, a primeira mudança proposta é utilizar um painel fisicamente menor e com potência nominal inferior a 7 W, desde que seja capaz de fornecer energia suficiente à corrente de carregamento selecionada.

A seleção deve considerar a tensão de circuito aberto (Voc), inclusive em condições de frio e iluminação intensa, a tensão no ponto de máxima potência (Vmp), a corrente disponível e as especificações do regulador. **Não basta escolher um painel de menor potência.** A potência não determina a tensão máxima.

Caso se mantenha o TP4056, utilize uma alimentação regulada próxima de 5 V dentro da especificação do módulo, com margem de segurança, dimensionamento térmico e limitação de corrente. Não use 8 V como alvo de operação e não faça bypass manual do regulador para compensar baixa luminosidade.

Recomenda-se implementar monitoramento contínuo da tensão do painel e da tensão efetivamente entregue ao carregador, com registro de mínimos, máximos e ocorrências fora da faixa. A supervisão por ADC deve possuir adaptação de nível, calibração e proteção. Além disso, deve existir um mecanismo de hardware independente para limitar ou interromper a entrada em caso de sobretensão, subtensão relevante ou falha. A tela e o multímetro, por si só, não impedem a ocorrência de danos.

Uma alternativa preferível é substituir o conjunto de carregamento improvisado por um controlador específico para fontes solares, com regulação de tensão de entrada, limitação de corrente, proteção e, quando aplicável, MPPT ou controle equivalente.

### Prioridade 2 — Proteção da célula e gerenciamento de potência

Utilizar uma célula de procedência conhecida, com especificações verificáveis, proteção contra sobrecarga, descarga excessiva, curto-circuito e sobrecorrente, além de supervisão térmica com corte independente. Ajustar a corrente de carregamento ao limite da célula, à potência disponível e à capacidade térmica do carregador. Verificar se o módulo possui proteção própria em vez de presumir sua presença.

Separar adequadamente os caminhos de carga e consumo. Caso se deseje alimentar um dispositivo enquanto a célula carrega, adotar uma arquitetura com power path projetada para essa condição. Prever fusível ou proteção de corrente adequada, conectores com polaridade definida e montagem mecânica segura.

### Prioridade 3 — Instrumentação real

Medir tensão da bateria com divisor recalculado para a pior tensão possível, com margem, proteção e calibração para o ADC empregado. Medir corrente de carga e descarga em pontos definidos do circuito, utilizando sensor de corrente ou shunt com amplificador apropriado. Registrar as duas grandezas para calcular potência e integrar energia no tempo.

Para estimativa de SoC, utilizar uma solução de fuel gauge ou contagem de coulombs acompanhada de calibração, em vez de depender exclusivamente dos LEDs e do tempo de carga. Manter os sinais do TP4056 para indicar estado, não corrente. Investigar leituras térmicas fora do esperado e posicionar o sensor adequadamente na célula.

### Prioridade 4 — Saída USB e testes

Validar a saída de 5 V sem carga e com carga eletrônica, observando quedas de tensão, ripple, transientes, aquecimento, limitação de corrente e funcionamento ao longo da descarga. Utilizar um circuito USB-C fonte compatível com os requisitos de sinalização CC, sem anunciar corrente superior à capacidade real do sistema.

Antes de voltar a conectar celulares, realizar ensaios controlados com cargas de teste. Investigar por que determinados celulares não reconheceram o carregador, que já era um dos próximos ensaios previstos pelo grupo.

### Prioridade 5 — Firmware, montagem e documentação

- Validar cada sensor separadamente com referências conhecidas e publicar a pinagem efetiva da placa final.
- Separar firmware demonstrativo de firmware com aquisição real; apresentar falhas de sensor e dados indisponíveis explicitamente.
- Testar a inicialização automática, o touch e a navegação por períodos prolongados.
- Elaborar esquema elétrico completo, lista de materiais com valores e revisões, e projeto de placa ou montagem mais robusta.
- Registrar condições dos ensaios, instrumentos, calibrações e dados brutos para permitir reprodução e comparação de resultados.
- Avaliar eventual autonomia do ESP32 apenas como uma etapa futura, com orçamento energético próprio. O protótipo apresentado não alimentava o ESP32 com energia solar.

## Conclusão

O trabalho permitiu desenvolver e apresentar uma prova de conceito de power bank solar associada a um sistema embarcado de monitoramento. Em determinadas condições, o protótipo conseguiu disponibilizar energia para um celular e apresentar informações na interface gráfica.

O desenvolvimento, no entanto, apresentou problemas de sobretensão, baixa disponibilidade de energia, conversão, filtragem, aquisição analógica, montagem física e software. Alguns foram mitigados durante o semestre; outros permaneceram como limitações conhecidas.

O resultado mais importante foi demonstrar a viabilidade básica da proposta nas condições de teste e compreender as dificuldades envolvidas na integração desses subsistemas. Não se afirma que o produto seja eficiente, autônomo, seguro para uso cotidiano ou pronto para fabricação. Uma nova versão exigiria revisão do condicionamento solar, das proteções, da instrumentação e da saída USB.

## Referências técnicas

- [NanJing Top Power ASIC — TP4056, datasheet](https://cdn.sparkfun.com/datasheets/Prototyping/TP4056.pdf). Verificar o fabricante e a revisão do componente efetivamente utilizado; variantes podem ter limites diferentes.
- [Texas Instruments — LM2596](https://www.ti.com/product/LM2596).
- [Analog Devices — DS18B20](https://www.analog.com/en/products/DS18B20.html).
- [Espressif — Diretrizes de hardware do ESP32-S3](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/schematic-checklist.html).
- [Espressif — Calibração do ADC do ESP32-S3](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/adc/adc_calibration.html).
- [Texas Instruments — BQ25185, exemplo de carregador com power path e regulação de entrada](https://www.ti.com/product/BQ25185). Referência para estudo de uma versão futura, não componente utilizado no protótipo.
- [ONU Brasil — ODS 7](https://brasil.un.org/pt-br/sdgs/7).
- Registros de bancada, desenvolvimento de firmware e ensaios do grupo (novembro–dezembro de 2026), incluindo o script experimental `hud_5_paineis_corrigida.py`.

---

*Documentação histórica de um protótipo acadêmico. Os dados não confirmados estão explicitamente identificados; os circuitos e algoritmos experimentais não devem ser utilizados como referência de segurança ou especificação de produto. Os autores não recomendam a reprodução da montagem. Consulte os [avisos importantes](#avisos-importantes) sobre riscos e responsabilidade.*
