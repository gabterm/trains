# Trilhos do Horizonte

Jogo de trem em 3D, em primeira pessoa, que roda no navegador. A ambientação é a Grã-Bretanha ferroviária dos anos 40 e 50, numa ilha desenhada de 23 × 19 km em forma de losango, com serra no centro-norte. A estrutura segue a de uma ilha ferroviária clássica do Mar da Irlanda, com nomes e desenho originais:

- **Linha Principal** de oeste a leste: de Holmouth (porto, estação central com cobertura em arco e galpão em leque) até Abbotsby, e de lá, por uma ponte levadiça sobre o canal, até Lowfield, no continente. No caminho há uma ladeira forte entre Hartwell e Carrow, um viaduto depois de Ballakeel e um túnel antes de Abbotsby.
- **Seis ramais**: Fellbeck (ao norte, a partir de Kelbrook), Clayhaven (porto, ao sul, a partir de Hartwell), a Linha da Costa Oeste (Holmouth–Marlsby), Kirkfell (pela serra, com a ponte pênsil sobre o desfiladeiro), Rosscarra e Normouth.
- **Duas ferrovias de bitola estreita**, cada uma com estação de intercâmbio na rede principal (as bitolas não compartilham trilho): a Ferrovia do Lago, que sobe o vale a partir de Knockrea até a pedreira, e a Ferrovia de Marlsdale, das minas, a partir de Marlsby.

As locomotivas galesas rodam na rede estreita. Um minimapa redondo no canto acompanha o trem, e o mapa da ilha (tecla M ou clique no minimapa) mostra onde ele está e marca um destino; o progresso é salvo no navegador ("Continuar viagem").

A diesel e o trem-bala ainda rodam na linha sem fim antiga.

O jogo inteiro está em um único arquivo, `index.html`, com as texturas embutidas. Não precisa instalar nada.

## Como jogar

Abra o `index.html` em um navegador de computador (Chrome, Edge ou Firefox) ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

| Comando | O que faz |
|---|---|
| ↑ / botão Acelerar | Abre o regulador |
| ↓ / botão Frear | Freia |
| L / R (ou ← / →) | Escolhe o ramal da esquerda ou da direita na próxima bifurcação, a qualquer momento antes dela; andando de ré, escolhe o ramal do desvio que vem atrás (antes de a traseira chegar a ele) |
| Arrastar | Olha em volta |
| Roda do mouse / pinça | Aproxima ou afasta |
| C | Troca a câmera: cabine, externa, beira da linha |
| V | Esconde o painel |
| F | Inverte o reversor (só com o trem parado): frente ou ré |
| Shift+D | Liga o modo de desenvolvimento (ou `?dev` no endereço): no mapa, cada estação ganha o botão Teletransportar |
| G | Piloto automático: acelera, respeita as pontes, para em cada estação, abastece água e carvão quando estão acabando e segue a rota marcada no mapa. Regulador ou freio devolvem o comando |
| U | Desengata os vagões (só com o trem parado). Encostar em vagões a 5 km/h ou menos, de ré, engata; mais rápido é choque, e os vagões saem rolando |
| M | Abre e fecha o mapa da ilha |
| H | Apito |
| P | Pausa |

Pare na marca da estação para embarcar passageiros e ganhar pontos. Respeite o limite de velocidade nas pontes.

As locomotivas a vapor gastam água e carvão. Pare com a mangueira da torre d'água sobre o tanque, ou encostado na plataforma de carvão, e espere encher. Se a água ou o carvão acabar, a viagem termina. A linha **Agora** do painel avisa qual é a próxima parada que importa, quando frear e se a água ou o carvão chegam até lá. Se passar do ponto, pare, tecle R e recue.

Atrás do galpão há dois carros de passageiros e um furgão parados na linha. Para engatar, recue e encoste a 5 km/h ou menos; mais rápido é choque e perde pontos. Com vagões o trem acelera e freia pior e gasta mais água e carvão.

## Locomotivas

Seis locomotivas a vapor de bitola estreita, inspiradas nas máquinas reais das ferrovias Talyllyn e Festiniog, no País de Gales:

| Locomotiva | Arranjo | Origem |
|---|---|---|
| Talyllyn | 0-4-2ST | Fletcher Jennings, 1864 |
| Dolgoch | 0-4-0WT | Fletcher Jennings, 1866 |
| Sir Haydn | 0-4-2ST | Hughes, 1878 |
| Edward Thomas | 0-4-2ST | Kerr Stuart, 1921 |
| Douglas | 0-4-0WT | Andrew Barclay, 1918 |
| Prince | 0-4-0STT | George England, 1863 |

Na bitola padrão (Linha Principal), dez locomotivas a vapor britânicas. Elas partem do galpão de tijolo de três vias de Holmouth, que tem giratória grande e estação de carvão (a bitola estreita parte do galpão de pedra na serra):

| Locomotiva | Arranjo | Origem | Pintura |
|---|---|---|---|
| GWR 5700 | 0-6-0PT | Great Western Railway, 1929 | preta |
| GWR 14xx | 0-4-2T | Great Western Railway, 1932 | verde GWR |
| LMS Ivatt 2 | 2-6-0 com tênder | London Midland & Scottish, 1946 | vermelho "crimson lake" |
| Black Five | 4-6-0 com tênder | LMS Stanier classe 5, 1934 | preta com frisos vermelhos |
| BR Standard 4 | 4-6-0 com tênder | British Railways, 1951 | verde BR, chaminé dupla |
| LNER A1 | 4-6-2 com tênder de 8 rodas | Gresley, 1922 | verde-maçã LNER |
| LNER A3 | 4-6-2 com tênder de 8 rodas | Gresley, 1928 | verde BR, domo "banjo" e defletores |
| LNER A4 | 4-6-2 aerodinâmica | Gresley, 1935 | azul "garter", rodas vermelhas |
| BR 9F | 2-10-0 com tênder | British Railways, 1954 | preta, defletores |
| Stirling Single | 4-2-2 com tênder | Great Northern Railway, 1870 | verde GNR, longarinas marrons |

Também há uma diesel de carga e um trem-bala, ainda na linha sem fim antiga.

Os modelos (das duas bitolas) são aproximações feitas a partir do arranjo de rodas, do tipo de tanque e das proporções conhecidas de cada máquina, sem plantas oficiais. Medidas e pinturas podem diferir das originais.

O que já está modelado:
- **Mecânica:** bielas e mecanismo de válvulas animados, freios, injetores, areeiros e rebites.
- **Cabine:** detalhada, com fornalha acesa, manômetros e regulador que se move.
- **Engates:** para-choques e corrente de três elos entre os veículos.
- **Carvoeira:** com carvão em pedaços.
- **Vapor e som:** baforadas sincronizadas com as rodas, apito próprio de cada locomotiva, drenos e válvula de segurança.

## Cenário

- **Paisagens:** cinco, que se alternam nas bifurcações:
  - campos com sebes;
  - bosque;
  - Terras Altas escocesas;
  - vale industrial;
  - Peninos no inverno.
- **Linha:** três vias.
- **Estações:** de tijolo, com cabine de sinalização, sinais de braço, passarela e desvio de carga.
- **Arredores:** viadutos de arcos, túneis, passagens de nível, casas em 3D, ovelhas, lagos e ciclo de dia e noite.

## Tecnologia

- [three.js](https://threejs.org) r128, carregado de CDN (licença MIT).
- Texturas fotográficas e céu HDR do [Poly Haven](https://polyhaven.com), licença CC0: `red_brick_03`, `stone_brick_wall_001`, `roof_slates_02`, `sparse_grass`, `rocky_gravel`, `bark_brown_02`, `mossy_rock` e `farmland_overcast`.
- Todo o resto (relevo, casas, locomotivas, sons) é gerado por código.

## Situação

Protótipo em desenvolvimento. Testado só em navegador de computador; celular ainda não é prioridade.
