# Notas do projeto

Resumo das decisões tomadas até a v2.20. O histórico de mudanças de cada versão, desde a v1.0, fica no painel "Histórico de versões" dentro do próprio jogo.

## Como fazer uma versão nova

- Cada mudança sobe um número depois do ponto: 2.20, 2.21, 2.22. A 3.0 só vem quando o Roger pedir.
- Quando ele pedir para manter a versão atual, as correções entram no mesmo número.
- O arquivo se chama `gato_da_cidade.vX.Y.html` e vai para `versoes/`. O `index.html` da raiz é uma cópia dele. Não é preciso gerar zip.
- O número aparece em três lugares do arquivo: o selo no topo, a constante `VERSION` e o histórico. Acrescente uma linha curta no histórico.
- O recorde zera quando `VERSION` muda. Como as skins dependem do recorde, elas também voltam a ficar bloqueadas. A skin escolhida continua salva.
- O HTML precisa continuar sem depender da internet. A fonte está embutida.

## Regras do jogo

| Obstáculo | Como passar |
| --- | --- |
| Lata de lixo | Pular |
| Poça (de água na chuva, de gelo na neve) | Pular |
| Pombo sozinho | Pulo duplo ou triplo |
| Bando de pombos | Agachar |
| Banco de praça, tempo seco | Pular por cima ou agachar por baixo |
| Banco de praça, chuva ou neve | Só agachar, porque há uma poça no assento |

- As poças só aparecem quando chove ou neva. Cada chuva ou neve dura de 5 a 10 segundos.
- O cenário muda a cada 500 pontos: noite, amanhecer, manhã, tarde, entardecer, anoitecer, e volta para a noite. À noite, corujas substituem os pombos.
- A música muda com a hora do dia.

## Skins

Cada skin é liberada pelo recorde, de 1000 em 1000 pontos.

| Skin | Pontos |
| --- | --- |
| Cinza | livre |
| Branco | 1000 |
| Preto | 2000 |
| Siamês | 3000 |
| Calico | 4000 |
| Garfield | 5000 |
| CatNap | 6000 |
| Gnarp | 7000 |
| Banana Cat | 8000 |
| Godzilla | 9000 |
| NyanCat | 10000 |

- O seletor usa o próprio sprite do jogo, não uma miniatura desenhada à parte.
- O id interno da NyanCat continua `nyan`, porque ele controla o rastro de arco-íris.
- A skin Hacker existiu só na v2.16, de propósito.

## Celular

- Em tela cheia, o jogo tenta travar a tela em paisagem. Isso funciona no Chrome do Android. O Safari do iPhone não permite.
- Abrir o HTML direto pelo WhatsApp usa um visualizador limitado, e o jogo pode não rodar. Abrir pelo Chrome ou enviar um link evita o problema.
- O CSS de tela cheia deve atingir só o canvas do jogo (`.box:fullscreen>canvas`). Na v2.19, a regra pegava também os gatos do seletor e [um deles cobria a tela](imagens/seletor-tela-cheia-android-v2.19.jpg).

## Pendências

- Na v2.19, o Roger avisou que o resultado no celular "ainda não está bom" e deixou para depois. O pedido anterior era sobre a trava de paisagem, o alinhamento dos botões e o tamanho do seletor.
- Escolher entre chuva, neve ou automático antes de começar foi pedido e ainda não foi feito.
- O som nunca foi conferido nos testes automáticos.
