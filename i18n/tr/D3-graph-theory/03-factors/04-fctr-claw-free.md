---
title: Pençesiz çizgeler
source: content/D3-graph-theory/03-factors/04-fctr-claw-free.md
source_hash: "698cc1c0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Petersen teoremi düzenlilik ister. Sumner başka türden bir koşul buldu: yasaklı bir üretilmiş alt çizge.

## Pençe

$K_{1,3}$ yıldızına *pençe* denir: bir $s$ merkezi ve onun üç komşusu $a$, $b$ ve $c$; başka ayrıt yoktur. Dört köşesi vardır ve mükemmel eşlemesi yoktur; bu özelliği olan en küçük bağlantılı çizgedir.

::: definition def:fctr-claw-free (Pençesiz çizge)
$G$ çizgesinin hiçbir üretilmiş alt çizgesi pençe değilse $G$'ye **pençesiz çizge** (claw-free graph) denir. Denk olarak, $G$'nin hiçbir köşesinin ikişer ikişer komşu olmayan üç komşusu yoktur.
:::

::: lean def:fctr-claw-free
:::

@fig:fctr-claw içindeki resim bir pençeyi ve pençesiz bir çizgeyi gösteriyor. Pençesiz bir çizgenin üretilmiş bir alt çizgesi de pençesizdir, çünkü alt çizgenin üretilmiş bir pençesi aynı zamanda $G$'nin de üretilmiş bir pençesidir.

::: figure fig:fctr-claw {fig=d3-fctr-claw width=0.6}
Solda: $K_{1,3}$ pençesi. Sağda: $02$, $24$, $46$ ve $60$ kirişleriyle 8-döngü. Her köşenin komşuları, birbirine komşu en çok iki çifte ayrılır, bu yüzden çizge pençesizdir. Kalın ayrıtlar bir mükemmel eşleme oluşturur.
:::

## Sumner teoremi

::: theorem thm:fctr-sumner (Sumner, Las Vergnas) {lean="none: Mathlib has no claw-free graphs; the proof is long"}
Köşe sayısı çift olan her bağlantılı pençesiz çizgenin bir mükemmel eşlemesi vardır.
:::

::: proof
$G$'nin mükemmel eşlemesi olmadığını varsayalım. Tutte teoremi (@thm:gmat-tutte) gereğince $\operatorname{odd}(G - S) > \lvert S \rvert$ koşulunu sağlayan bir $S$ kümesi vardır. Böyle bir $S$ kümesini en küçük büyüklükte seçin. $G$ bağlantılı ve köşe sayısı çift olduğundan $\operatorname{odd}(G - \emptyset) = 0$ olur, dolayısıyla $S \ne \emptyset$. $n$ çift olduğu için @prop:gmat-deficiency-parity gereğince $\operatorname{odd}(G - S) \equiv \lvert S \rvert \pmod 2$ olur, bu yüzden $\operatorname{odd}(G - S) \ge \lvert S \rvert + 2$.

$s \in S$ alın ve $S' = S - s$ olsun. $s$'nin, $G - S$ çizgesinin tek sayıda köşesi olan $a$ bileşeninde komşuları olsun. $G - S'$ içinde $s$, bu bileşenleri ve komşusunun bulunduğu, köşe sayısı çift olan bileşenleri tek bir bileşende birleştirir. $G - S$ çizgesinin öbür bileşenleri değişmez. Böylece $G - S'$ çizgesinin tek sayıda köşesi olan en az $\operatorname{odd}(G - S) - a$ bileşeni vardır; $a$ çift sayıysa en az bir tane daha vardır, çünkü o zaman yeni bileşenin köşe sayısı tek sayıdır. $S$'nin seçimi gereğince $\operatorname{odd}(G - S') \le \lvert S' \rvert = \lvert S \rvert - 1$ olur. Böylece şu eşitsizlik elde edilir:
$$ \lvert S \rvert + 2 - a \le \operatorname{odd}(G - S') \le \lvert S \rvert - 1 , $$
ve $a \ge 3$ bulunur. Yani $s$'nin $G - S$'nin üç farklı bileşeninde $x$, $y$ ve $z$ komşuları vardır. Bunlar ikişer ikişer komşu değildir, bu yüzden $s, x, y, z$ bir pençe üretir. Bu bir çelişkidir.
:::

İspat daha fazlasını gösterir: koşulu bozan en küçük bir $S$ kümesinin her köşesi bir pençenin merkezidir. D1'deki @fig:tutte-odd içindeki resimde $s$ merkezinin tek sayıda köşesi olan üç bileşende komşusu vardır ve $s$ bir pençenin merkezidir.

İki koşul da gereklidir. İki ayrık üçgen, altı köşeli, mükemmel eşlemesi olmayan pençesiz bir çizge oluşturur. Pençenin kendisi ise dört köşeli bağlantılı bir çizgedir.

## Ayrıt çizgeleri

Bir $H$ çizgesinin *ayrıt çizgesi*, köşeleri $H$'nin ayrıtları olan çizgedir. Bunlardan ikisi, $H$ içinde bir uç paylaşıyorsa ayrıt çizgesinde komşudur. Ayrıt çizgeleri pençesizdir. $H$'nin $e = uv$ ayrıtının ayrıt çizgesinde üç komşusu olsun. Bunların her biri $u$ ya da $v$'yi içerir, bu yüzden ikisi aynı ucu içerir ve bu ikisi komşudur.

Dolayısıyla Sumner teoremi ayrıt çizgelerine uygulanır. Ayrıt çizgesinin bir mükemmel eşlemesi, $H$'nin ayrıtlarını ortak uçlu çiftlere, yani uzunluğu 2 olan yollara ayırır. @exr:fctr-paths-two alıştırması bunu, ayrıt sayısı çift olan bağlantılı bir çizgenin ayrıtlarını uzunluğu 2 olan yollara ayırmak için kullanır.

::: check chk:fctr-claw-free
1. $K_{2,3}$ pençesiz midir? @fig:fctr-euler-split içindeki sekizyüzlü pençesiz midir?
2. @thm:fctr-sumner ispatında $a$ çift olduğunda yeni bileşenin köşe sayısı neden tek sayıdır?
3. Petersen çizgesinin mükemmel eşlemesi olduğu hâlde pençesiz olmadığını gösterin.
:::
