---
title: Edmonds'ın çiçek algoritması
source: content/D3-graph-theory/02-general-matchings/06-gmat-blossom.md
source_hash: "8563f8aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Edmonds, D1'in aramasını 1965'te onardı [@edmonds1965]. Arama, uzunluğu tek sayı olan bir döngüyle karşılaştığında, döngüyü tek bir köşeye daraltır ve devam eder. Bu kısım algoritmayı kurar ve onun doğru olduğunu bir engelle ispatlar.

## Alterne ormanlar

Arama, ağaçları bütün serbest köşelerden aynı anda büyütür. Ağacın her köşesi, köke uzaklığının çift sayı ya da tek sayı olmasına göre çift köşe ya da tek köşe olur.

::: definition def:gmat-alternating-tree (Alterne orman)
$M$, $G$'nin bir eşlemesi olsun. $M$ için bir **alterne orman** (alternating forest), $G$ içinde şu özelliklere sahip bir $F$ ormanıdır. $F$'nin her ağacı tek bir serbest köşe içerir ve bu köşe ağacın köküdür. Köke uzaklığı çift sayı olan köşeye çift köşe, köke uzaklığı tek sayı olan köşeye tek köşe denir. Her tek köşenin $F$ içinde tam iki komşusu vardır: ebeveyni ve tek çocuğu olan, $M$ içindeki eşi. $F$'nin bir ağacına **alterne ağaç** (alternating tree) denir.
:::

::: lean def:gmat-alternating-tree
:::

Bir alterne ağaçta kökten herhangi bir köşeye giden yol alternedir. Yol, $M$ dışındaki bir ayrıtla başlar ve kök dışındaki her çift köşeye $M$'nin bir ayrıtıyla ulaşır. @fig:gmat-alternating-tree iki ağaçlı bir orman gösteriyor.

::: figure fig:gmat-alternating-tree {fig=d3-gmat-alternating-tree width=0.55}
$r$ ve $r'$ köklü bir alterne orman. Çift köşelerin içi dolu, tek köşelerin içi boştur ve kalın ayrıtlar $M$ içindedir. Kesikli $b_3 b_4$ ayrıtı iki ağacın çift köşelerini birleştirir. Kesikli $b_1 b_3$ ayrıtı aynı ağacın çift köşelerini birleştirir.
:::

Arama, bir $u$ çift köşesini ve $M$ dışındaki bir $uv$ ayrıtını alır. Dört durum vardır.

- $v$ ormanda değildir. O zaman $v$ örtülüdür; $v$, ebeveyni $u$ olan yeni bir tek köşe olur ve $v$'nin eşi yeni bir çift köşe olur.
- $v$ tek köşelerden biridir. O zaman ayrıt yeni bir şey vermez.
- $v$, başka bir ağaçta çifttir. $u$'nun kökünden $u$'ya giden ağaç yolu, $uv$ ayrıtı ve $v$'den kendi köküne giden ağaç yolu bir artırıcı yol oluşturur. @fig:gmat-alternating-tree içinde $b_3 b_4$ ayrıtı $r\,a_2\,b_2\,a_3\,b_3\,b_4\,a_4\,r'$ yolunu verir.
- $v$, aynı ağaçta çifttir. $u$ ve $v$'den gelen ağaç yolları bir $b$ çift köşesinde buluşur ve $uv$ ayrıtıyla birlikte uzunluğu tek sayı olan bir döngüyü kapatır. @fig:gmat-alternating-tree içinde $b_1 b_3$ ayrıtı $r\,a_1\,b_1\,b_3\,a_3\,b_2\,a_2\,r$ döngüsünü kapatır.

Son durum, iki parçalı aramanın hiç karşılaşmadığı durumdur. İki parçalı bir çizgede iki çift köşe aynı parçada bulunur ve komşu değildir.

## Çiçekler ve daraltma

::: definition def:gmat-blossom (Çiçek)
$M$, $G$'nin bir eşlemesi olsun. $M$ için bir **çiçek** (blossom), $M$ içinde $(\lvert B \rvert - 1)/2$ ayrıtı bulunan, $G$'nin uzunluğu tek sayı olan bir $B$ döngüsüdür. Çiçeğin tabanı, $B$'nin bu ayrıtların örtmediği tek köşesidir. $G/B$ çizgesi, $G$'den $B$'nin tek bir $v_B$ köşesine daraltılmasıyla elde edilir; ilmekler ve paralel ayrıtlar silinir. $M/B$ ise $M$'nin $B$'nin ayrıtları olmadan kalan hâlidir.
:::

::: lean def:gmat-blossom
:::

Yukarıdaki son durumda uzunluğu tek sayı olan döngü, tabanı $b$ olan bir çiçektir ve kökten $b$'ye giden ağaç yolu onun sapıdır. $G/B$ içinde $v_B$ köşesi $b$'nin yerini alır, bu yüzden orman bir alterne orman olarak kalır ve $v_B$ çifttir. @fig:gmat-blossom, bir çiçekle karşılaşan bir aramayı gösteriyor.

::: figure fig:gmat-blossom {fig=d3-gmat-blossom width=0.7}
$M = \{ub, c_1 c_2, c_3 c_4, hg\}$ ile $r$ ve $f$ serbest köşelerinden başlayan arama. $r$'nin ağacında $u$, $c_1$ ve $c_4$ tek köşeler, $b$, $c_2$ ve $c_3$ çift köşelerdir. $c_2 c_3$ ayrıtı, tabanı $b$ ve sapı $r\,u\,b$ olan gölgeli çiçeği kapatır.
:::

::: theorem thm:gmat-shrinking (Daraltma lemması) {lean="none: needs the contraction of a blossom and alternating paths; the proof is long"}
$B$, tabanı $b$ serbest olan ya da $b$ köşesi $B$ ile yalnızca $b$'de kesişen çift uzunlukta alterne bir yolla bir serbest köşeye bağlanan, $M$ için bir çiçek olsun. O zaman $M$ ancak ve ancak $M/B$, $G/B$'nin bir en büyük eşlemesiyse $G$'nin bir en büyük eşlemesidir.
:::

::: proof
$b$ serbest değilse $M$ ve $M/B$'yi sap boyunca değiştirin. Büyüklükler değişmez, $B$ çiçek olarak kalır ve $b$ serbest olur. Öyleyse $b$ serbest olsun. O zaman $v_B$, $M/B$ için serbesttir ve $B$'nin bir köşesindeki $M$'nin her ayrıtı $B$ içindedir.

$M/B$'nin $G/B$ içinde bir $P'$ artırıcı yolu olsun. $P'$, $v_B$'den geçmiyorsa $M$ için bir artırıcı yoldur. Aksi hâlde $v_B$, $P'$'nin bir ucudur ve $P'$'nin ilk ayrıtı, $c \in B$ olan $G$'nin bir $cy$ ayrıtından gelir. $B$ boyunca $b$'den $c$'ye giden iki yoldan birinin ayrıt sayısı çifttir ve $c = b$ olmadıkça $c$'de $M$'nin bir ayrıtıyla biter. Bunun ardından $cy$ ve $P'$'nin geri kalanı gelirse $M$ için bir artırıcı yol elde edilir.

Tersine, $M$'nin $G$ içinde bir $P$ artırıcı yolu olsun. $P$, $B$ ile kesişmiyorsa $M/B$ için bir artırıcı yoldur. Aksi hâlde $B$'nin tek serbest köşesi $b$'dir, bu yüzden $P$'nin bir $x$ ucu $B$'nin dışındadır. $c$, $P$ üzerinde $x$'ten başlayarak $B$'nin ilk köşesi olsun. $P$'nin $c$'ye giren ayrıtı $B$'nin dışından gelir, bu yüzden $M$ içinde değildir. $G/B$ içinde $P$'nin $x$'ten $c$'ye kadar olan kısmı, $x$'ten serbest $v_B$ köşesine giden ve $M/B$ dışındaki bir ayrıtla biten bir yol olur. Bu, $M/B$ için bir artırıcı yoldur. Şimdi Berge teoremi (@thm:berge) iki yönü de verir.
:::

@fig:gmat-shrink, @fig:gmat-blossom içindeki çiçek için daraltmayı ve yükseltmeyi gösteriyor.

::: figure fig:gmat-shrink {fig=d3-gmat-shrink width=1.0}
Solda: @fig:gmat-blossom içindeki çiçek için $G/B$ çizgesi. $c_1 h$ ayrıtı $v_B h$ oldu ve arama $r\,u\,v_B\,h\,g\,f$ artırıcı yolunu buluyor. Sağda: $G$'ye yükseltilmiş yol. $B$'ye $c_1$'de girer ve çift uzunluktaki taraftan $b$ tabanına gider.
:::

## Algoritma

Algoritma bir orman büyütür, karşılaştığı her çiçeği daraltır ve bir turu ilk artırıcı yolda durdurur.

::: algorithm alg:gmat-blossom (Edmonds'ın çiçek algoritması)
1. herhangi bir $M$ eşlemesiyle başlayın, örneğin $M = \emptyset$
2. her serbest köşeyi bir ağacın kökü yapın; kökler çifttir ve bir kuyrukta bekler
3. kuyruk boş olmadığı sürece ondan bir $u$ çift köşesi alın; $v$ köşesi $u$'nun çiçeğinin dışında olan ve $v$, $u$'nun eşi olmayan her $uv$ ayrıtı için:
4. $\quad$ $v$ ormanda değilse: $v$'yi tek, eşi $w$'yi çift yapın ve $w$'yi kuyruğa koyun
5. $\quad$ $v$ başka bir ağaçta çiftse: $M$'yi çiçeklerden yükseltilmiş artırıcı yol boyunca değiştirin ve 2. adıma gidin
6. $\quad$ $v$ aynı ağaçta çiftse: $uv$'nin kapattığı çiçeği daraltın; onun tek köşeleri çift olur ve kuyruğa katılır
7. $M$'yi döndürün; tek köşeler bir engel oluşturur
:::

Program $G/B$'yi kurmaz. Her köşeye bir taban verir: onu içeren en büyük çiçeğin tabanı. İki köşe ancak ve ancak tabanları aynıysa aynı daraltılmış köşenin içinde yer alır. `examples/D3/blossom` içindeki arama döngüsü şudur:

```go file=examples/D3/blossom/blossom.go region=search
for len(s.queue) > 0 {
    u := s.queue[0]
    s.queue = s.queue[1:]
    for _, v := range s.g.Neighbors(u) {
        switch {
        case s.base[u] == s.base[v] || s.mate[u] == v:
            continue
        case s.even[v] && s.root[v] != s.root[u]:
            return u, v
        case s.even[v]:
            s.shrink(u, v)
        case s.root[v] == -1: // v is not in the forest yet, so it is matched
            w := s.mate[v]
            s.parent[v], s.root[v], s.root[w], s.even[w] = u, s.root[u], s.root[u], true
            s.queue = append(s.queue, w)
        }
    }
}
```

`shrink` fonksiyonu tabanı, $u$ ve $v$'den köke giden yollardaki ilk ortak taban olarak bulur. Döngü boyunca ebeveyn işaretçilerini kaydeder, böylece `flip` daha sonra bir artırıcı yolu çiçekten yükseltebilir. @fig:gmat-blossom içinde kuyrukta önce $r$ ve $f$ bulunur. $b$ köşesi $c_1$ ve $c_4$'ü tek köşe yapar, sonra $c_2$ kendi ağacındaki $c_3$ çift köşesini bulur. Daraltmadan sonra $c_1$ çifttir ve $f$'nin ağacındaki $h$ çift köşesine giden ayrıtı, @fig:gmat-shrink içindeki yolu verir.

::: theorem thm:gmat-blossom-correct (Çiçek algoritması doğrudur) {lean="none: a statement about the blossom algorithm, and Mathlib has no model of it"}
@alg:gmat-blossom bir en büyük $M$ eşlemesi döndürür. Son ormanının tek köşelerinin $A$ kümesi bir engeldir.
:::

::: proof
Her değiştirme, @thm:gmat-shrinking ispatındaki yükseltmeyle $G$'nin bir artırıcı yolu boyunca yapılır, bu yüzden $M$ bir ayrıt büyür. En çok $n/2$ turdan sonra bir tur boş bir kuyrukla biter.

Son ormana bakın. Her çift köşe, çift olduktan sonra taranmıştır. Bu yüzden bir $u$ çift köşesindeki her ayrıt ya tek köşelerden birine ya da $u$'nun çiçeğinin içine gider. Aksi hâlde sonraki tarama bir köşe ekler, artırır ya da daraltırdı. Bu yüzden her daraltılmış çift köşe ve hiçbir çiçekte yer almayan her çift köşe, $G - A$'nın bir bileşenidir. Bu bileşenin köşe sayısı tek sayıdır, çünkü bir çiçek, her biri tek sayıda köşeli tek sayıda parçayı daraltır.

Daraltılmış ormanda her tek köşenin bir çocuğu vardır ve bu çocuk çifttir. Kök dışındaki her çift köşenin ebeveyni tek köşelerden biridir. Bu yüzden çift köşelerin sayısı $\lvert A \rvert$ ile ağaç sayısının toplamıdır ve her serbest köşe için bir ağaç vardır. Dolayısıyla $\operatorname{odd}(G - A) - \lvert A \rvert \ge n - 2\lvert M \rvert$. @prop:gmat-deficiency-parity ile eşitlik sağlanır ve @cor:gmat-barrier-maximum, $M$'nin en büyük, $A$'nın bir engel olduğunu gösterir.
:::

Bir tur her ayrıtı en çok iki kez tarar. Bir daraltma, $n$ ile orantılı zaman alır ve daraltılmış çizgenin en az iki köşesini kaldırır, bu yüzden bir turda en çok $n/2$ daraltma vardır. Bir tur $n^2 + m$ ile orantılı zaman alır, algoritma ise $n^3$ ile orantılı zaman alır. `examples/D3/blossom` testi, en çok 12 köşeli 3000 rastgele çizge üzerinde `Max` fonksiyonunu tüm eşlemeler üzerinde yapılan bir aramayla, 500 iki parçalı çizge üzerinde ise `examples/D1/matching` ile karşılaştırır.

## Tek bir aramadan Gallai-Edmonds kümeleri

Son arama, @thm:gmat-gallai-edmonds içindeki kümeleri de verir.

::: algorithm alg:gmat-gallai-edmonds (Bir en büyük eşlemeden Gallai-Edmonds kümeleri)
1. @alg:gmat-blossom ormanını bir en büyük $M$ eşlemesinden bir kez büyütün; artırıcı yol bulunmaz
2. $D$ = çift köşeler, $A$ = tek köşeler ve $C$ = ormanın dışındaki köşeler olarak döndürün
:::

Bir çiçeğin içinde her $c$ köşesinin çift taraf boyunca tabana giden çift uzunlukta bir alterne yolu vardır ve iç içe çiçeklerde aynısı tümevarımla geçerlidir. Bu yüzden her $v$ çift köşesinin kökünden çift uzunlukta bir alterne yolu vardır. Bu yol boyunca değiştirmek, $v$'yi örtmeyen bir en büyük eşleme verir, yani $v \in D$.

Tek köşeler bir $A'$ engeli oluşturur. @cor:gmat-barrier-maximum ile her en büyük eşleme $A'$'yı ve ormanın dışındaki köşeleri örter. Bu köşeler kendi aralarında eşlenir ve komşuları arasında çift köşe yoktur, bu yüzden $G - A'$'nın çift bileşenlerini oluştururlar. Dolayısıyla $D$ çift köşelerin kümesidir. Her tek köşenin ebeveyni çifttir, bu yüzden $A'$, $D$ dışında kalan ve $D$'nin komşusu olan köşelerin kümesidir. @fig:gmat-gallai-edmonds içinde, bir en büyük eşlemenin örtmediği $d_1$'den başlayan arama, resimdeki kümeleri verir. `GallaiEdmonds` fonksiyonu bunu yapar ve testi @thm:gmat-gallai-edmonds teoreminin dört maddesini rastgele çizgeler üzerinde kontrol eder.

::: check chk:gmat-blossom
1. @fig:gmat-alternating-tree içinde, $b_1 b_3$ ile kapanan çiçeğin hangi köşeleri daraltmadan önce tek köşelerdendir?
2. Bir çiçek, başka çiçekleri içine aldıktan sonra bile neden her turda tek sayıda köşeye sahiptir?
3. $h$, $c_1$ yerine $c_4$'e komşu olsaydı, @fig:gmat-shrink içindeki $r\,u\,v_B\,h\,g\,f$ yolunu yükseltin.
:::
