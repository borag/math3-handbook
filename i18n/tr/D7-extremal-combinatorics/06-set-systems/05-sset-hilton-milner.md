---
title: Ortak elemanı olmayan aileler
source: content/D7-extremal-combinatorics/06-set-systems/05-sset-hilton-milner.md
source_hash: "d50aee1c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yıldız, kesişen olmasının nedeni aşikâr olan bir ailedir: bütün üyelerin ortak bir elemanı vardır. Böyle bir neden yoksa kesişen bir aile ne kadar büyük olabilir? $k = 2$ için cevabı @sec:sset-opening kısmında gördük: kesişen ve ortak elemanı olmayan üç ikili bir üçgendir, bu yüzden büyüklük her $n$ için 3'tür. Daha büyük $k$ için cevap $n$ ile birlikte büyür, ama $n$ büyük olduğunda yıldızın çok altında kalır.

İşte bu özelliği taşıyan bir aile. $K = \{2, \dots, k + 1\}$ olsun ve şu aileyi alalım:
$$ \mathcal{M} = \{ F \in \tbinom{[n]}{k} : 1 \in F, \; F \cap K \ne \emptyset \} \cup \{ K \} . $$ {#eq:sset-hm-family}
1'i içeren üyeler birbirleriyle 1'de kesişir ve tanımları gereği $K$ ile kesişir. Hiçbir eleman hepsinde ortak değildir: 1 elemanı $K$'de değildir ve $k \ge 2$ ise her $z \in K$ için 1'i içeren ve $z$'yi içermeyen bir üye vardır. 1'i içeren $\binom{n-1}{k-1}$ küme vardır ve bunların $\binom{n-k-1}{k-1}$ tanesi $K$ ile kesişmez.

::: theorem thm:sset-hilton-milner (Hilton ve Milner)
$k \ge 2$ ve $n > 2k$ olsun. $\mathcal{F}$, $[n]$ içindeki $k$-kümelerden oluşan, boş olmayan ve kesişen bir aile olsun; öyle ki hiçbir eleman bütün üyelerde bulunmasın. O zaman
$$ \lvert \mathcal{F} \rvert \le \binom{n-1}{k-1} - \binom{n-k-1}{k-1} + 1 . $$ {#eq:sset-hilton-milner}
$\mathcal{M}$ ailesi, bu sınırın olabilecek en iyi sınır olduğunu gösterir.
:::

$k \ge 2$ ve $n > 2k$ için $\binom{n-k-1}{k-1} \ge \binom{k}{k-1} = k \ge 2$ olur. Demek ki sınır $\binom{n-1}{k-1}$ sayısından küçüktür. Bu, @thm:sset-ekr içindeki eşitliğe yalnızca yıldızların ulaştığının ikinci bir ispatını verir.

::: example ex:sset-hm-numbers (Yıldızın ne kadar altında?)
$n = 7$ ve $k = 3$ için yıldızın $\binom{6}{2} = 15$ üyesi vardır, Hilton ve Milner'in sınırı ise $15 - \binom{3}{2} + 1 = 13$ olur. $n = 8$ ve $k = 3$ için sayılar 21 ve $21 - \binom{4}{2} + 1 = 16$ olur. $n = 9$ ve $k = 4$ için 56 ve $56 - \binom{4}{3} + 1 = 53$ olur. Sabit $k = 3$ için yıldızın yaklaşık $n^2/2$ üyesi vardır ve sınır $\binom{n-1}{2} - \binom{n-4}{2} + 1 = 3n - 8$ olur. @fig:sset-hilton-milner her iki aileyi $n = 7$ ve $k = 3$ için gösteriyor.

$k = 3$ için büyüklüğü $3n - 8$ olan ikinci bir aile vardır: $\{1, 2, 3\}$ içinde en az iki elemanı olan bütün üçlüler. Bunlar $123$ üçlüsü ve $3(n-3)$ başka üçlüdür.
:::

::: figure fig:sset-hilton-milner {fig=d7-sset-hilton-milner width=1}
$[7]$ içindeki üçlülerden oluşan iki kesişen aile. Her satır bir üçlüdür ve elemanları dolu noktalarla gösterilir. (a) 1'in yıldızının 15 üyesi vardır ve bütün satırlarda 1 noktası bulunur. (b) $\mathcal{M}$ ailesinin 13 üyesi vardır. Bu aile, yıldızdan $156, 157, 167$ üçlülerini çıkarıp $K = 234$ üçlüsünü eklediğimizde ortaya çıkar.
:::

## İspat

P. Frankl ve Z. Füredi'yi izliyoruz. Plan şöyledir: aile, hiçbir elemanın ortak olmaması özelliğini koruduğu sürece kaydırmalar uygularız. Sonunda herhangi iki üye, yalnızca $2k$ elemanı olan bir $Y$ kümesinin içinde kesişir. Sonra üyeleri $Y$ üzerindeki izlerine göre sayarız. Büyüklüğü $i < k$ olan izler, daha küçük kümelerden oluşan kesişen ailelerdir, bu yüzden $k$ üzerinde tümevarım kullanabiliriz.

Bir şey ters gidebilir. Bir kaydırma ortak bir eleman yaratabilir. Bu yalnızca özel bir durumda olur ve orada daha az kaydırma kullanırız.

::: pitfall pit:sset-shift-trivial (Bir kaydırma ortak bir eleman yaratabilir)
$123, 145, 246$ ailesi kesişendir ve hiçbir eleman üç üçlünün hepsinde ortak değildir. Ama $S_{12}$, $246$ yerine $146$ koyar ve yeni $123, 145, 146$ ailesinin ortak elemanı 1'dir. Demek ki bütün kaydırmaların sonundaki aile bir yıldızın parçası olabilir ve o zaman @eq:sset-hilton-milner hakkında hiçbir bilgi vermez.
:::

::: proof {of=thm:sset-hilton-milner}
$k$ üzerinde tümevarım kullanırız. $k \ge 2$ olsun ve teoremin $2 \le i < k$ koşulunu sağlayan bütün $i$ için doğru olduğunu varsayalım. $k = 2$ için hiçbir şey varsayılmaz. $\mathcal{F}$, $[n]$ içindeki $k$-kümelerden oluşan ve ortak elemanı olmayan bütün kesişen aileler arasında en büyük büyüklüğe sahip olsun.

*Adım 1: kaydırmalar.* Sonucun ortak elemanı olmadığı sürece, $i < j$ olan ve aileyi değiştiren $S_{ij}$ kaydırmalarını uygularız. @prop:sset-shift gereğince aile kesişen kalır, büyüklüğü aynı kalır ve süreç durur. İki durum vardır.

*Durum 1.* Sondaki aile bütün kaydırmalar altında kararlıdır. $Y = [2k]$ alırız.

*Durum 2.* Yine $\mathcal{F}$ dediğimiz sondaki ailenin ortak elemanı yoktur, ama bir $S_{ij}(\mathcal{F})$ ailesinin ortak bir $z$ elemanı vardır. $z = i$ olduğunu gösterelim. $z$, $i$ ya da $j$ değilse $z$, $\mathcal{F}$'nin bütün üyelerinde bulunur, çünkü bir kaydırma yalnızca $i$ ve $j$'yi değiştirir. $z = j$ ise hiçbir üye $j$'yi kaybetmemiştir, bu yüzden $S_{ij}(\mathcal{F}) = \mathcal{F}$ olur. Her ikisi de olanaksızdır. Demek ki $S_{ij}(\mathcal{F})$ ailesinin bütün üyeleri $i$'yi içerir ve $\mathcal{F}$'nin her üyesi $i$'yi ya da $j$'yi içerir.

$\mathcal{F}$'yi olduğu gibi tutarız ve $x = i$ ve $y = j$ yazarız. Her üye $\{x, y\}$ ile kesişir. Bu yüzden hem $x$'i hem $y$'yi içeren her $k$-küme bütün üyelerle kesişir. Bu kümelerin hepsini ekleyebiliriz ve aile, ortak elemanı olmadan kesişen kalır. $\mathcal{F}$ en büyük büyüklüğe sahip olduğundan bunların hepsi zaten $\mathcal{F}$'dedir.

Şimdi yalnızca $a, b \notin \{x, y\}$ olan $S_{ab}$ kaydırmalarını uygularız. Bunlar bir üyenin $\{x, y\}$ üzerindeki izini değiştirmez. $x$ ve $y$'yi içeren $k$-kümelerin hepsi ailededir, bu yüzden hiçbiri yerinden oynamaz. $n > k$ olduğundan bunların ortak elemanları yalnızca $x$ ve $y$'dir. Bir üye $x$'i içermez, bir üye de $y$'yi içermez ve bu doğru kalır. Demek ki ortak bir eleman ortaya çıkmaz. Sonunda aile bu kaydırmaların hepsi altında kararlıdır. $Y$; $x$, $y$ ve $[n] \setminus \{x, y\}$ kümesinin en küçük $2k - 2$ elemanından oluşsun.

*Adım 2: bütün üyeler $Y$'nin içinde kesişir.* İddiamız şudur:
$$ F \cap F' \cap Y \ne \emptyset \quad \text{bütün üyeler için: } F, F' \in \mathcal{F} . $$ {#eq:sset-meet-in-y}
Bunun yanlış olduğunu varsayalım ve $F \cap F' \cap Y = \emptyset$ olan $F, F'$ üyelerini, $\lvert F \cap F' \rvert$ olabildiğince küçük olacak şekilde alalım. Burada $F = F'$ olabilir. Aile kesişendir, bu yüzden bir $j \in F \cap F'$ elemanı vardır ve $j \notin Y$ olur. Demek ki $F$ ve $F'$ kümelerinin her birinin $Y$'de en çok $k - 1$ elemanı vardır.

$i \notin F \cup F'$ olan bir $i \in Y$ elemanı arıyoruz. Durum 1'de böyle bir eleman vardır, çünkü $2(k-1) < 2k$ olur. Durum 2'de $i$'nin, $2k - 2$ elemanı olan $Y \setminus \{x, y\}$ kümesinde olmasını istiyoruz. $F$ ve $F'$ kümelerinin her biri, $Y$'deki yerlerinden en az birini $x$ ya da $y$ için kullanır. Bu yüzden $Y \setminus \{x, y\}$ kümesinin en çok $2(k-2)$ elemanı $F \cup F'$ içindedir ve $i$ vardır.

Her iki durumda $i < j$ olur, çünkü $Y$ en küçük elemanlardan oluşturulmuştur ve aile $S_{ij}$ altında kararlıdır. Demek ki $F'' = (F \setminus \{j\}) \cup \{i\}$ kümesi $\mathcal{F}$'dedir. $i \notin F'$ olduğundan $F'' \cap F' = (F \cap F') \setminus \{j\}$ olur. Bu küme daha küçüktür ve $Y$'de hiç elemanı yoktur. Bu, $F$ ve $F'$ kümelerinin seçimiyle çelişir.

*Adım 3: izler.* $0 \le i \le k$ için $\mathcal{A}_i$, $F \in \mathcal{F}$ ve $\lvert F \cap Y \rvert = i$ koşullarını sağlayan $F \cap Y$ kümelerinin ailesi olsun. @eq:sset-meet-in-y gereğince $\mathcal{A}_0 \cup \dots \cup \mathcal{A}_k$ içindeki herhangi iki küme kesişir. Üç sınıra ihtiyacımız var.

- $\mathcal{A}_0 = \emptyset$ ve $\mathcal{A}_1 = \emptyset$ olur. Çünkü $\{z\} \in \mathcal{A}_1$ ise $z$ her izde, dolayısıyla $\mathcal{F}$'nin her üyesinde bulunur.
- $\lvert \mathcal{A}_k \rvert \le \binom{2k-1}{k-1}$ olur. Bu, $2k$ elemanlı $Y$ kümesindeki $k$-kümeler için @thm:sset-ekr ile verilen sonuçtur.
- $2 \le i \le k - 1$ için $\lvert \mathcal{A}_i \rvert \le \binom{2k-1}{i-1} - \binom{k-1}{i-1}$ olur.

Üçüncü sınırın iki durumu vardır ve $\mathcal{A}_i$ boşsa sınır aşikârdır. Önce, hiçbir eleman $\mathcal{A}_i$ içindeki bütün kümelerde ortak olmasın. $2k > 2i$ elemanı olan $Y$ içindeki $i$-kümeler için tümevarım hipotezi gereğince $\lvert \mathcal{A}_i \rvert \le \binom{2k-1}{i-1} - \binom{2k-i-1}{i-1} + 1$ olur. Burada $2k - i - 1 \ge k$ olur ve şu elde edilir:
$$ \binom{2k-i-1}{i-1} \ge \binom{k}{i-1} = \binom{k-1}{i-1} + \binom{k-1}{i-2} \ge \binom{k-1}{i-1} + 1 . $$
İkinci olarak, $z$, $\mathcal{A}_i$ içindeki bütün kümelerde ortak olsun. $\mathcal{F}$'nin bir $F$ üyesi $z$'yi içermez. $T = F \cap Y$ olsun, o zaman $\lvert T \rvert \le k$ olur. $\mathcal{A}_i$ içindeki her küme $z$'yi içerir ve $T$ ile kesişir. $Y$ içindeki, $z$'yi içeren $i$-kümelerin en az $\binom{2k - 1 - k}{i-1} = \binom{k-1}{i-1}$ tanesi $T$ ile kesişmez. Bu, sınırı verir.

*Adım 4: toplam.* $\lvert F \cap Y \rvert = i$ olan bir $F$ üyesi, iziyle ve $Y$ dışındaki $k - i$ elemanla belirlenir. Üçüncü sınır $i = 1$ için de $0$ verir ve $i = k$ için $\binom{2k-1}{k-1} = \binom{2k-1}{k-1} - \binom{k-1}{k-1} + 1$ olur. Demek ki
$$ \lvert \mathcal{F} \rvert \le \sum_{i=1}^{k} \lvert \mathcal{A}_i \rvert \binom{n-2k}{k-i} \le 1 + \sum_{i=1}^{k} \left( \binom{2k-1}{i-1} - \binom{k-1}{i-1} \right) \binom{n-2k}{k-i} . $$
Vandermonde özdeşliğini iki kez kullanırız. Bu özdeşlik $\sum_i \binom{2k-1}{i-1} \binom{n-2k}{k-i} = \binom{n-1}{k-1}$ ve $\sum_i \binom{k-1}{i-1} \binom{n-2k}{k-i} = \binom{n-k-1}{k-1}$ eşitliklerini verir. Bu, @eq:sset-hilton-milner eşitsizliğidir.
:::

## Birden fazla ortak eleman

Herhangi iki üyenin en az $t$ ortak elemanı olması gerekiyorsa ne olur? Doğal bir aday, $[t]$ kümesini içeren bütün $k$-kümelerin ailesidir. Bu aile her zaman en iyisi değildir. $t + 2r \le n$ koşulunu sağlayan $0 \le r \le k - t$ için şu aileyi tanımlayalım:
$$ \mathcal{F}_r = \{ F \in \tbinom{[n]}{k} : \lvert F \cap [t + 2r] \rvert \ge t + r \} . $$ {#eq:sset-ak-family}
$\mathcal{F}_r$ ailesinin iki üyesinin en az $2(t + r) - (t + 2r) = t$ ortak elemanı $[t + 2r]$ içindedir. İlk aday $\mathcal{F}_0$ ailesidir.

::: theorem thm:sset-ahlswede-khachatrian (Ahlswede ve Khachatrian, ispatsız verilmiştir)
$1 \le t \le k \le n$ olsun ve $\mathcal{F}$, $[n]$ içindeki $k$-kümelerden oluşan ve herhangi iki üyesinin en az $t$ ortak elemanı olan bir aile olsun. O zaman $\lvert \mathcal{F} \rvert$, $\lvert \mathcal{F}_r \rvert$ sayılarının $0 \le r \le k - t$ ve $t + 2r \le n$ koşullarını sağlayanlarının en büyüğünden büyük değildir.
:::

[@ahlswedekhachatrian1997] içindeki ispat, kaydırmaları ve yeni türden bir değiştirme argümanını kullanır. $t < k < n$ için $\mathcal{F}_0$ ailesi ancak ve ancak $n \ge (t+1)(k-t+1)$ ise en iyidir ve bu aralıktaki sınır R. M. Wilson'a aittir [@wilson1984]. $t = 1$ için bu koşul $n \ge 2k$ olur.

::: example ex:sset-ak (İki ortak eleman)
$n = 8$, $k = 4$ ve $t = 2$ olsun. $\mathcal{F}_0$ ailesinin $\binom{6}{2} = 15$ üyesi vardır. $\mathcal{F}_1$ ailesi, en az 3 elemanı $[4]$ içinde olan 4-kümelerden oluşur ve $1 + 4 \cdot 4 = 17$ üyesi vardır. $\mathcal{F}_2$ ailesi $[6]$ içindeki 4-kümelerden oluşur ve 15 üyesi vardır. Demek ki en büyük büyüklük 17'dir. Burada $(t+1)(k-t+1) = 9$ olur, bu yüzden $n = 8$, $\mathcal{F}_0$ ailesinin en iyi olduğu aralığın altındadır.
:::

::: check chk:sset-hilton-milner
1. @eq:sset-hilton-milner, $k = 2$ için ne söyler?
2. Adım 1, $\mathcal{F}$'nin en büyük büyüklüğe sahip olduğunu nerede kullanır?
3. $n = 9$, $k = 4$ ve $t = 2$ için $\lvert \mathcal{F}_0 \rvert$ ve $\lvert \mathcal{F}_1 \rvert$ değerlerini hesaplayın.
:::
