---
title: Petersen teoremine yeniden bakış
source: content/D3-graph-theory/03-factors/02-fctr-petersen.md
source_hash: "73e31698"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1'de Petersen teoremi ispatlandı: köprüsü olmayan kübik bir çizgenin bir mükemmel eşlemesi vardır (@thm:match-petersen). İspat, bir $S$ kümesi ile $G - S$ çizgesinin tek sayıda köşesi olan bileşenleri arasındaki ayrıtları sayar. Aynı sayım bütün düzenli çizgeler için işe yarar ve verilen bazı ayrıtlardan kaçınan bir mükemmel eşleme verir.

## Ayrıt bağlantılılığı yüksek düzenli çizgeler

Bölüm 1'deki gibi, bir $X$ köşe kümesi için $[X, \overline{X}]$, tek bir ucu $X$ içinde olan ayrıtların kümesidir.

::: theorem thm:fctr-regular-edge-connected (Plesník) {lean="none: needs Tutte's theorem with a count of the edges from odd components; the proof is long"}
$r \ge 2$ olsun ve $G$, köşe sayısı çift olan, $r$-düzenli ve $(r - 1)$-ayrıt-bağlantılı bir çizge olsun. O zaman en çok $r - 1$ ayrıttan oluşan her $F$ kümesi için $G - F$ çizgesinin bir mükemmel eşlemesi vardır.
:::

::: proof
$G - F$ için Tutte teoreminin (@thm:gmat-tutte) koşulunu kontrol ederiz. $S$ bir köşe kümesi olsun ve $q$, $G - F - S$ çizgesinin tek sayıda köşesi olan bileşenlerinin sayısı olsun. $K$, bunlardan birinin köşe kümesi olsun. $K$'nin köşelerinin $G$ içindeki derecelerinin toplamı $r \lvert K \rvert = 2 e(K) + \lvert [K, \overline{K}] \rvert$ olur; burada $e(K)$, $G$'nin $K$ içindeki ayrıtlarının sayısıdır. $\lvert K \rvert$ tek sayı olduğu için $\lvert [K, \overline{K}] \rvert \equiv r \pmod 2$ olur.

$n$ çift ve $\lvert K \rvert$ tek sayı olduğundan $K \ne V(G)$ olur. Bu yüzden $[K, \overline{K}]$, $K$'yi öbür köşelerden ayırır ve ayrıt bağlantılılığı gereğince $\lvert [K, \overline{K}] \rvert \ge r - 1$ olur. Pariteyle birlikte $\lvert [K, \overline{K}] \rvert \ge r$ bulunur.

$[K, \overline{K}]$ içindeki bir ayrıtın ya bir ucu $S$ içindedir ya da ayrıt $F$ içindedir, çünkü aksi hâlde öbür ucu $K$ içinde olurdu. $F$ içindeki bir ayrıt, $[K, \overline{K}]$ kümelerinin en çok ikisinde bulunur. Böylece en az $rq - 2 \lvert F \rvert$ ayrıt $S$'yi tek bileşenlere bağlar. $S$'nin köşeleri tam olarak $r \lvert S \rvert$ ayrıtın uçlarıdır, dolayısıyla şu eşitsizlik elde edilir:
$$ rq - 2(r - 1) \le rq - 2 \lvert F \rvert \le r \lvert S \rvert . $$
Bu, $q \le \lvert S \rvert + 2 - 2/r < \lvert S \rvert + 2$ verir. $G - F$ çizgesinin köşe sayısı çifttir, bu yüzden @prop:gmat-deficiency-parity içindeki gibi $q \equiv \lvert S \rvert \pmod 2$ olur. Bu yüzden $q \le \lvert S \rvert$ olur ve Tutte teoremi $G - F$ için bir mükemmel eşleme verir.
:::

İki koşul da gereklidir. Bir köşedeki $r$ ayrıttan oluşan $F$ kümesi o köşeyi yalıtılmış bırakır. D1'deki @fig:tutte-odd içindeki çizge kübiktir ve bağlantılıdır, ama bir köprüsü vardır ve mükemmel eşlemesi yoktur. @exr:fctr-plesnik-sharp alıştırması bu örneği tek sayı olan bütün $r$ değerlerine genişletir.

## Kübik çizgeler

$r = 3$ için teorem şunu söyler: köprüsü olmayan kübik bir çizgeden herhangi iki ayrıt çıkarıldıktan sonra da bir mükemmel eşleme kalır. Bu sonuç Schönberger'e aittir.

::: theorem thm:fctr-schonberger (Schönberger) {lean="none: a long proof on cubic graphs without bridges"}
$G$ köprüsü olmayan kübik bir çizge olsun ve $e$ ile $f$, $G$'nin iki ayrıtı olsun. O zaman $G$'nin ne $e$'yi ne de $f$'yi içeren bir mükemmel eşlemesi vardır.
:::

::: proof
Kübik bir çizgede $3n = 2m$ olur, yani $n$ çifttir ve aynısı her bileşen için de geçerlidir. Köprüsü olmayan bir bileşen 2-ayrıt-bağlantılıdır. @thm:fctr-regular-edge-connected teoremini $r = 3$ ile her $C$ bileşenine uygulayın; $F$ olarak $e$ ve $f$ arasından $C$'nin ayrıtı olanların kümesini alın. Mükemmel eşlemelerin birleşimi $G$'nin bir mükemmel eşlemesidir.
:::

En çok iki ayrıt isteyebiliriz: $K_4$'ün bir mükemmel eşlemesi her üçgenle kesişir (@exr:fctr-small). Teorem ayrıca verilen herhangi bir ayrıttan geçen bir mükemmel eşleme de sağlar. Bu, @exr:gmat-edge-through alıştırmasını yanıtlar.

::: theorem thm:fctr-every-edge (Her ayrıt bir mükemmel eşlemede) {lean="none: rests on thm:fctr-schonberger"}
Köprüsü olmayan kübik bir çizgede her ayrıt bir mükemmel eşlemede bulunur.
:::

::: proof
$xy$ bir ayrıt olsun ve $e$ ile $f$, $x$ köşesindeki öbür iki ayrıt olsun. @thm:fctr-schonberger gereğince $e$ ile $f$ ayrıtlarından kaçınan bir $M$ mükemmel eşlemesi vardır. $M$, $x$'i örter, dolayısıyla $xy \in M$ olur.
:::

@fig:fctr-every-edge içindeki resim ispatı Petersen çizgesi üzerinde gösteriyor.

::: figure fig:fctr-every-edge {fig=d3-fctr-every-edge width=0.38}
Petersen çizgesi. İşaretli $xy$ ayrıtını bir mükemmel eşlemeye koymak için $x$ köşesindeki iki kesikli ayrıttan kaçının. Kalın ayrıtlar bunu yapan bir mükemmel eşleme oluşturur.
:::

$M$, kübik bir $G$ çizgesinin bir mükemmel eşlemesiyse $G - M$ 2-düzenlidir, yani bir 2-faktördür. Böylece köprüsü olmayan kübik bir çizge bir 1-faktör ile bir 2-faktöre ayrılır. 2-faktör yalnızca çift uzunlukta döngülerden oluşuyorsa iki 1-faktöre daha ayrılır ve $G$ 1-faktörize edilebilir olur. Bu, örneğin $G$'nin bir Hamilton döngüsü varsa geçerlidir (@exr:fctr-hamiltonian-cubic).

## Köprüler

Bir köprü ters sonucu verir: kendini her mükemmel eşlemeye zorla sokar.

::: proposition prop:fctr-bridge-no-matching (Kübik çizgelerde köprüler) {lean="none: needs the parity of the two sides of a bridge in a cubic graph; the proof is long"}
$G$, bir $e$ köprüsü olan kübik bir çizge olsun. O zaman $G$'nin her mükemmel eşlemesi $e$'yi içerir. Bu yüzden $G$'nin 1-faktörizasyonu yoktur.
:::

::: proof
$X$, $G - e$ çizgesinin $e$'nin bir ucunu içeren bileşeninin köşe kümesi olsun. O zaman $[X, \overline{X}] = \{e\}$ ve $3 \lvert X \rvert = 2 e(X) + 1$ olur. Yani $\lvert X \rvert$ tek sayıdır. Bir $M$ mükemmel eşlemesi $X$'in köşelerini ikişer ikişer eşler, dolayısıyla $X$'in bir köşesi $X$ dışındaki bir köşeyle eşlenir ve $e \in M$ olur. Bir 1-faktörizasyonun üç faktörü ayrık mükemmel eşlemelerdir ve üçü birden $e$'yi içeremez.
:::

@fig:fctr-bridged-cubic tek köprülü kübik bir çizgeyi gösteriyor. @cor:gmat-petersen-again sonucunun söylediği gibi bir mükemmel eşlemesi vardır ama 1-faktörizasyonu yoktur. @fig:tutte-odd içindeki gibi bir köşede üç köprü olunca çizgenin hiç mükemmel eşlemesi olmaz.

::: figure fig:fctr-bridged-cubic {fig=d3-fctr-bridged-cubic width=0.55}
Tek köprüsü $z z'$ olan kübik bir çizge. Köprünün iki yanında da beş köşe, yani tek sayıda köşe vardır, bu yüzden her mükemmel eşleme köprüyü kullanır. Kalın ayrıtlar bunlardan birini oluşturur.
:::

::: check chk:fctr-petersen
1. @thm:fctr-regular-edge-connected teoreminin ispatı $\lvert F \rvert \le r - 1$ koşulunu nerede kullanıyor? Ayrıt bağlantılılığını nerede kullanıyor?
2. @fig:fctr-bridged-cubic içinde $z$ köşesi hangi köşelerle eşlenebilir?
3. @fig:fctr-every-edge içindeki Petersen çizgesinin $0\,1$ ayrıtını içeren bir mükemmel eşlemesini bulun.
:::
