---
title: Sayılabilir kümeler
source: content/F1-proofs/10-cardinality/03-countable-sets.md
source_hash: "a315059f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki otelin her doğal sayı için bir odası var. Hangi misafir kümeleri, oda başına bir misafir olacak biçimde bu otele sığar? Sonlu bir küme sığar, $\mathbb{N}$ de sığar. @ex:card-integers, $\mathbb{Z}$'yi otele yerleştirir. Bu kısım, $\mathbb{N} \times \mathbb{N}$ ve $\mathbb{Q}$ kümelerinin de sığdığını gösterir. Sığan kümeler en küçük sonsuz kümelerdir ve elemanları bir dizi hâlinde sıralanabilen kümelerdir.

## Sayılabilir ve sayılabilir sonsuz

::: definition def:countable (Sayılabilir küme)
$A \approx \mathbb{N}$ ise $A$ kümesine **sayılabilir sonsuz** (countably infinite) denir. Sonlu veya sayılabilir sonsuz olan bir kümeye **sayılabilir küme** (countable set) denir.
:::

::: lean def:countable
:::

Bir $f \colon \mathbb{N} \to A$ birebir örten fonksiyonu, $A$'nın elemanlarının her birinin bir ve yalnızca bir kez göründüğü bir $f(0), f(1), f(2), \dots$ listesidir. Yani sayılabilir sonsuz küme, elemanları bir dizi olarak listelenebilen kümedir. @ex:card-even-numbers ve @ex:card-integers örneklerinde görüldüğü gibi çift sayılar ve tam sayılar sayılabilir sonsuzdur. Bazı kitaplar “sayılabilir” sözcüğünü yalnızca sayılabilir sonsuz kümeler için kullanır, bazıları da “denumerable” der. Bu kitapta sayılabilir kümeler sonlu kümeleri de içerir.

İlk olgu, $\mathbb{N}$'nin kendisinden daha küçük büyüklükte sonsuz alt kümesi olmadığıdır.

::: lemma lem:card-subset-nat (Doğal sayıların sonsuz alt kümeleri)
$\mathbb{N}$'nin her sonsuz $S$ alt kümesi sayılabilir sonsuzdur. Dolayısıyla $\mathbb{N}$'nin her alt kümesi sayılabilirdir.
:::

::: proof
$S$'nin elemanlarını artan sırayla listeleriz. İyi sıralama ilkesine (@thm:well-ordering) göre $\mathbb{N}$'nin boş olmayan her alt kümesinin bir en küçük elemanı vardır. $s \colon \mathbb{N} \to S$ fonksiyonunu özyinelemeyle tanımlayalım:
$$ s(0) = \min S, \qquad s(k + 1) = \min \{x \in S \mid x > s(k)\} . $$
İkinci formüldeki küme boş değildir: aksi hâlde $S \subseteq \{0, 1, \dots, s(k)\}$ olurdu ve @prop:card-subset-finite gereğince $S$ sonlu olurdu. Demek ki $s$ tanımlıdır ve her $k$ için $s(k) < s(k + 1)$ olur. Dolayısıyla $s$ kesin artandır, bu yüzden birebirdir. Tümevarımla her $k$ için $s(k) \geq k$ olur.

$s$'nin örten olduğunu ispatlamak için $x \in S$ alalım. $s(x) \geq x$ olduğundan $s(k) \geq x$ olan bir en küçük $k$ vardır. $k = 0$ ise $s(0) = \min S \leq x$ olur, yani $s(0) = x$. $k > 0$ ise $k$'nin seçiminden $s(k - 1) < x$ olur, bu yüzden $x$, en küçük elemanı $s(k)$ olan $\{y \in S \mid y > s(k - 1)\}$ kümesindedir. Dolayısıyla $s(k) \leq x$ ve böylece $s(k) = x$ olur. Demek ki $s$ birebir örtendir ve $S \approx \mathbb{N}$ olur.
:::

::: lean lem:card-subset-nat
:::

## Sayılabilir kümeler için üç test

Bir kümenin sayılabilir olduğunu ispatlamak için birebir örten bir fonksiyona gerek yoktur. $\mathbb{N}$'ye giden birebir bir fonksiyon yeter, elemanların tekrar edebildiği bir liste de yeter.

::: proposition prop:countable-iff-injection (Sayılabilirin üç biçimi)
Bir $A$ kümesi için aşağıdakiler denktir.

1. $A$ sayılabilirdir.
2. Birebir bir $f \colon A \to \mathbb{N}$ fonksiyonu vardır.
3. $A$ boştur veya örten bir $g \colon \mathbb{N} \to A$ fonksiyonu vardır.
:::

::: proof
(1)'den (2) çıkar. $A$ sayılabilir sonsuz ise bir $A \to \mathbb{N}$ birebir örten fonksiyonu birebirdir. $A$ sonlu ise bir $u \colon A \to \{1, \dots, n\}$ birebir örten fonksiyonu alalım. $\mathbb{N}$'ye giden bir fonksiyon olarak bu fonksiyon birebirdir.

(2)'den (1) çıkar. $f$, $A$'dan görüntüsü $f(A)$'ya, yani $\mathbb{N}$'nin bir alt kümesine giden birebir örten bir fonksiyondur. @lem:card-subset-nat gereğince $f(A)$ sonludur veya $f(A) \approx \mathbb{N}$ olur. İlk durumda $A$ sonludur, ikinci durumda @prop:card-equinumerous-equivalence gereğince $A \approx \mathbb{N}$ olur.

(1)'den (3) çıkar. $A$ sayılabilir sonsuz ise bir $\mathbb{N} \to A$ birebir örten fonksiyonu örtendir. $A$ sonlu ve boş olmayan bir küme olsun ve $n \geq 1$ olmak üzere bir $h \colon \{1, \dots, n\} \to A$ birebir örten fonksiyonu olsun. $1 \leq k \leq n$ için $g(k) = h(k)$, $k = 0$ ve $k > n$ için $g(k) = h(1)$ tanımlayalım. O zaman $g$, $h$'nin her değerini alır, yani örtendir.

(3)'ten (2) çıkar. $A$ boş ise boş fonksiyon birebirdir. Değilse $g \colon \mathbb{N} \to A$ örten olsun. $a \in A$ için $g^{-1}(\{a\})$, $\mathbb{N}$'nin boş olmayan bir alt kümesidir, dolayısıyla @thm:well-ordering gereğince bir en küçük elemanı vardır. $f(a)$ bu en küçük eleman olsun. O zaman her $a \in A$ için $g(f(a)) = a$ olur. Yani $g$, $f$'nin bir sol tersidir ve @prop:left-inverse-injective gereğince $f$ birebirdir.
:::

::: lean prop:countable-iff-injection
:::

\(3) biçimi liste biçimidir: $g(0), g(1), g(2), \dots$, $A$'nın elemanlarının her birinin en az bir kez göründüğü bir listedir. İspatın son adımı tekrarları kaldırır: her elemanı listedeki ilk yerinde tutar. “İlk yer” seçimi bir kuraldır, bu yüzden ispat seçim aksiyomuna ihtiyaç duymaz.

::: corollary cor:card-subset-countable (Sayılabilir kümelerin alt kümeleri)
Sayılabilir bir kümenin her alt kümesi sayılabilirdir.
:::

::: proof
$S \subseteq A$ olsun ve $f \colon A \to \mathbb{N}$ birebir olsun. O zaman $f$'nin $S$ ile kısıtlaması birebirdir, dolayısıyla @prop:countable-iff-injection gereğince $S$ sayılabilirdir.
:::

::: lean cor:card-subset-countable
:::

::: corollary cor:card-image-countable (Sayılabilir kümelerin görüntüleri)
$A$ sayılabilir ve $f \colon A \to B$ örten olsun. O zaman $B$ sayılabilirdir.
:::

::: proof
$A$ boş ise $B$ de boştur. Değilse örten bir $g \colon \mathbb{N} \to A$ fonksiyonu vardır. O zaman @prop:comp-surjective gereğince $f \circ g \colon \mathbb{N} \to B$ örtendir, dolayısıyla @prop:countable-iff-injection gereğince $B$ sayılabilirdir.
:::

::: lean cor:card-image-countable
:::

## Doğal sayı ikilileri

$\mathbb{N} \times \mathbb{N}$ kümesi $\mathbb{N}$'den büyük görünür: her satırında bir $\mathbb{N}$ kopyası olan koca bir ızgaradır. Önce $m = 0$ satırını listelerseniz ikinci satıra hiç ulaşamazsınız. Püf nokta, ızgarayı @fig:pairing-zigzag içindeki gibi köşegenleri boyunca listelemektir. $m + n = d$ köşegeni $(d, 0), (d - 1, 1), \dots, (0, d)$ biçimindeki $d + 1$ ikiliyi içerir. Ondan önceki köşegenlerde $1 + 2 + \dots + d$ ikili vardır. Şöyle tanımlayalım:
$$ T(d) = 0 + 1 + 2 + \dots + d = \frac{d(d + 1)}{2} , $$
@prop:gauss-sum gereğince bunlar $0, 1, 3, 6, 10, 15, \dots$ üçgen sayılarıdır. O zaman $d$ köşegeni listenin $T(d)$ yerinden başlar ve $(m, n)$ ikilisi $T(m + n) + n$ yerindedir.

::: figure fig:pairing-zigzag {fig=f1-pairing-zigzag width=0.62}
Cantor eşlemesi. $(m, n)$ ikilisi koordinatları $m$ ve $n$ olan noktada durur ve numarası listedeki yeridir. Liste $m + n = 0, 1, 2, \dots$ köşegenleri boyunca ilerler, her biri $m$ ekseninden $n$ eksenine doğru. $(3, 4)$ ikilisinin numarası $T(7) + 4 = 32$'dir.
:::

::: proposition prop:card-pairing (Cantor eşlemesi)
$\pi(m, n) = T(m + n) + n$ ile verilen $\pi \colon \mathbb{N} \times \mathbb{N} \to \mathbb{N}$ fonksiyonu birebir örtendir. Dolayısıyla $\mathbb{N} \times \mathbb{N}$ sayılabilir sonsuzdur.
:::

::: proof
$d \in \mathbb{N}$ için $B_d$, $T(d) \leq p < T(d + 1)$ koşulunu sağlayan $p$ doğal sayılarının bloğu olsun. $T(d + 1) = T(d) + d + 1$ olduğundan $B_d$ bloğu $T(d), T(d) + 1, \dots, T(d) + d$ biçimindeki $d + 1$ sayıyı içerir. $T(0) = 0$ ve $T$ kesin artan olduğundan bloklar ayrıktır ve her $p$ doğal sayısı tek bir blokta bulunur: $T(d) \leq p$ olan en büyük $d$ için $B_d$ bloğunda.

$m + n = d$ ise $0 \leq n \leq d$ olur, dolayısıyla $\pi(m, n) = T(d) + n$ sayısı $B_d$ içindedir.

Birebir: $\pi(m, n) = \pi(m', n') = p$ olsun. O zaman $p$ hem $B_{m + n}$ hem de $B_{m' + n'}$ içindedir, yani $m + n = m' + n' = d$. O zaman $n = p - T(d) = n'$ ve $m = d - n = m'$ olur.

Örten: $p \in \mathbb{N}$ olsun ve $B_d$ onun bloğu olsun. $n = p - T(d)$ diyelim, bu sayı $\{0, \dots, d\}$ içindedir. $m = d - n \geq 0$ olsun. O zaman $\pi(m, n) = T(d) + n = p$ olur.
:::

::: lean prop:card-pairing
:::

::: example ex:card-pairing-compute (Elle eşleme)
$(3, 4)$ için: $d = 7$ ve $T(7) = 28$, dolayısıyla $\pi(3, 4) = 28 + 4 = 32$. Ters yönde $p = 100$ alalım. 100'e yakın üçgen sayılar $T(13) = 91$ ve $T(14) = 105$'tir, bu yüzden $p$, $B_{13}$ bloğundadır. O zaman $n = 100 - 91 = 9$ ve $m = 13 - 9 = 4$ olur, yani $\pi(4, 9) = 100$.
:::

Örtenlik ispatı, $\pi$'nin tersini hesaplamak için bir yöntemdir. $p$'nin bloğunu $d = 0, 1, 2, \dots$ değerlerini sırayla deneyerek bulur.

::: algorithm alg:pairing (Cantor eşlemesi ve tersi)
1. $\pi(m, n)$'yi hesaplamak için: $d = m + n$ olsun ve $d(d + 1)/2 + n$ değerini döndürün
2. $p$ noktasında tersi hesaplamak için: $d = 0$ olsun
3. $(d + 1)(d + 2)/2 \leq p$ iken:
4. | $d = d + 1$
5. $n = p - d(d + 1)/2$ ve $m = d - n$ olsun ve $(m, n)$ değerini döndürün
:::

Bu cildin Go programları algoritmayı satır satır izler:

```go file=examples/F1/pairing/pairing.go region=pair
d := m + n           // the diagonal of (m, n)
return d*(d+1)/2 + n // the places of the earlier diagonals, then n
```

```go file=examples/F1/pairing/pairing.go region=unpair
d := uint64(0)
for (d+1)*(d+2)/2 <= p { // the diagonal d+1 starts at or before p
    d++
}
n = p - d*(d+1)/2 // the place of p on its diagonal
m = d - n
return m, n
```

$T(d)$ sayısı $d^2/2$'ye yakın olduğundan döngü yaklaşık $\sqrt{2p}$ kez çalışır. Büyük sayılar için yazılan bir program $d$'yi bunun yerine bir karekökten hesaplar (@exr:card-pairing-compute).

## Rasyonel sayılar

::: theorem thm:rationals-countable (Rasyonel sayılar sayılabilirdir)
$\mathbb{Q}$ kümesi sayılabilir sonsuzdur.
:::

::: proof
$P = \{1, 2, 3, \dots\}$ olsun. $q(a, b) = a / b$ ile verilen $q \colon \mathbb{Z} \times P \to \mathbb{Q}$ fonksiyonu örtendir, çünkü her rasyonel sayı bir tam sayının bir pozitif tam sayıya oranıdır. $\mathbb{Z} \times P$ kümesi sayılabilir sonsuzdur: @ex:card-integers içindeki $z \colon \mathbb{N} \to \mathbb{Z}$ birebir örten fonksiyonu ile $(m, n) \mapsto (z(m), n + 1)$ fonksiyonu $\mathbb{N} \times \mathbb{N}$'den $\mathbb{Z} \times P$'ye birebir örten bir fonksiyondur ve @prop:card-pairing gereğince $\mathbb{N} \times \mathbb{N} \approx \mathbb{N}$ olur. Dolayısıyla @cor:card-image-countable gereğince $\mathbb{Q}$ sayılabilirdir. $\mathbb{N} \subseteq \mathbb{Q}$ olduğundan @prop:card-nat-infinite gereğince sonsuzdur. Sayılabilir ve sonsuz olan bir küme sayılabilir sonsuzdur.
:::

::: lean thm:rationals-countable
:::

İspat her rasyonel sayıyı birçok kez listeler, çünkü $\frac12 = \frac24 = \frac36$ ve tekrarları @prop:countable-iff-injection kaldırır. @fig:rationals-grid aynı işi pozitif rasyonel sayılar için elle yapar. $a/b$ kesrini $a$ sütununa ve $b$ satırına yazar, köşegenler boyunca yürür ve en sade biçimde olmayan her kesri atlar. Liste şöyle başlar:
$$ 1, \ \tfrac12, \ 2, \ 3, \ \tfrac13, \ \tfrac14, \ \tfrac23, \ \tfrac32, \ 4, \ 5, \ \tfrac15, \ \dots $$
$r_1, r_2, r_3, \dots$ bu liste ise $0, r_1, -r_1, r_2, -r_2, \dots$ listesi $\mathbb{Q}$'nun tamamını, her sayıyı bir kez olmak üzere listeler.

::: figure fig:rationals-grid {fig=f1-rationals-grid width=0.62}
Üstte $a$, yanda $b$ olacak biçimde pozitif $a/b$ kesirleri. Yol $a + b = 2, 3, 4, \dots$ köşegenleri boyunca yürür ve en sade biçimdeki her kesri alır. $\frac22$ ve $\frac42$ gibi gri kesirler daha önceki kesirlerin tekrarlarıdır ve yol onları atlar.
:::

Bu, Cantor'un 1874'te bulduğu şaşırtıcı sonuçtur [@cantor1874]. Herhangi iki rasyonel sayının arasında sonsuz sayıda başka rasyonel sayı vardır, bu yüzden $\mathbb{Q}$, elemanları birbirinden uzak olan $\mathbb{N}$'den çok daha büyük görünür. Ama doğrudaki sıralamanın bir kümenin büyüklüğünde hiçbir rolü yoktur. Rasyonel sayıların bir listesi doğru üzerinde ileri geri sıçrar.

## Tekrarsız bir liste: Calkin-Wilf ağacı

Izgara, her adımda en sade biçim için bir test gerektirir. 2000 yılında Neil Calkin ve Herbert Wilf, pozitif rasyonel sayıların hiç tekrarsız bir listesini buldu [@calkin2000]. Bir ağaç kurun: kök $\frac11$'dir ve her $\frac ab$ kesrinin iki çocuğu vardır: solda $\frac{a}{a + b}$, sağda $\frac{a + b}{b}$. @fig:calkin-wilf-tree ilk dört düzeyi gösteriyor.

::: figure fig:calkin-wilf-tree {fig=f1-calkin-wilf-tree width=1.0}
Calkin-Wilf ağacının ilk dört düzeyi. $\frac ab$ kesrinin sol çocuğu 1'den küçük olan $\frac{a}{a + b}$, sağ çocuğu 1'den büyük olan $\frac{a + b}{b}$'dir. Düzey düzey, soldan sağa okunduğunda ağaç her pozitif rasyonel sayıyı bir ve yalnızca bir kez listeler.
:::

::: proposition prop:card-calkin-wilf (Calkin-Wilf ağacı)
Calkin-Wilf ağacındaki her kesir en sade biçimdedir ve her pozitif rasyonel sayı ağaçta tam bir kez görünür.
:::

::: proof
En sade biçim. Kök $\frac11$ en sade biçimdedir. $\frac ab$ en sade biçimde olsun. $a$ ve $a + b$'nin bir ortak böleni $(a + b) - a = b$'yi de böler, yani hem $a$'yı hem $b$'yi böler ve 1'dir. Demek ki $\frac{a}{a + b}$ en sade biçimdedir, $\frac{a + b}{b}$ de aynı biçimde en sade biçimdedir. Düzey üzerinden tümevarımla ağacın her kesri en sade biçimdedir.

Her rasyonel görünür. $\frac ab$, $a, b \geq 1$ olmak üzere en sade biçimde olsun. $a + b$ üzerinden güçlü tümevarım kullanırız (@thm:strong-induction). $a = b$ ise $a = b = 1$ olur ve $\frac11$ köktür. $a < b$ ise $\frac{a}{b - a}$ en sade biçimdedir ($a$ ve $b - a$'nın bir ortak böleni $b$'yi de böler) ve toplamı daha küçük olan $b$'dir. Hipoteze göre ağaçta görünür ve sol çocuğu $\frac{a}{a + (b - a)} = \frac ab$ olur. $a > b$ ise $\frac{a - b}{b}$ aynı biçimde görünür ve sağ çocuğu $\frac ab$ olur.

Her rasyonel bir kez görünür. Bir sol çocuk olan $\frac{a}{a + b}$ 1'den küçüktür, bir sağ çocuk olan $\frac{a + b}{b}$ 1'den büyüktür ve kök 1'e eşittir. Dolayısıyla $\frac11$ yalnızca kökte görünür, 1'den küçük bir kesir yalnızca sol çocuk olarak, 1'den büyük bir kesir yalnızca sağ çocuk olarak görünür. Bir kesrin ağaçta iki yerde göründüğünü varsayalım ve bunlardan, $a + b$ en küçük olan $\frac ab$'yi alalım. Bu $\frac11$ değildir. $a < b$ diyelim. O zaman her iki yer de sol çocuktur ve ebeveynlerinin ikisi de $\frac{a}{b - a}$ taşır. İki ebeveyn farklı yerlerdir, çünkü bir yerin tek bir sol çocuğu vardır. Demek ki $\frac{a}{b - a}$ iki kez görünür ve toplamı daha küçük olan $b$'dir. Bu, $\frac ab$'nin seçimiyle çelişir. $a > b$ durumu sağ çocuklarla aynıdır.
:::

::: lean prop:card-calkin-wilf
:::

Ağacı düzey düzey okuyun: $\frac11, \frac12, \frac21, \frac13, \frac32, \frac23, \frac31, \frac14, \frac43, \frac35, \dots$ Bu, $\mathbb{N}$'den pozitif rasyonel sayılara giden birebir örten bir fonksiyondur. Bunu hesaplamak için bir liste tutun. Kökle başlayın ve listedeki her kesir için sırayla iki çocuğunu listenin sonuna ekleyin.

::: algorithm alg:calkin-wilf (Calkin-Wilf listesinin ilk n pozitif rasyonel sayısı)
1. liste $\frac11$ olsun ve $i = 0$ olsun
2. listenin eleman sayısı $n$'den az iken:
3. | $\frac ab$, listenin $i$ numaralı elemanı olsun
4. | önce $\frac{a}{a + b}$, sonra $\frac{a + b}{b}$ kesrini listenin sonuna ekleyin
5. | $i = i + 1$
6. listenin ilk $n$ elemanını döndürün
:::

```go file=examples/F1/calkinwilf/calkinwilf.go region=levels
list := []Frac{{1, 1}} // the root
for i := 0; len(list) < n; i++ {
    a, b := list[i].A, list[i].B
    list = append(list, Frac{a, a + b}, Frac{a + b, b}) // the children of list[i]
}
return list[:n]
```

Programın testleri yukarıdaki ilk on kesri kontrol eder. İlk 4095 elemanda hiçbir kesrin tekrar etmediğini ve $a + b \leq 13$ olan, en sade biçimdeki her $\frac ab$ kesrinin göründüğünü kontrol eder.

::: pitfall pit:card-list-order
Sayılabilir bir kümenin bir listesinin, kümenin herhangi bir sıralamasına uyması gerekmez. Rasyonel sayıların en küçük pozitif elemanı yoktur, bu yüzden hiçbir listesi artan sırada olamaz. Bir kümenin sayılabilir olduğunu gösteren ispat, listenin artan olduğunu varsaymamalıdır.
:::

::: pitfall pit:card-row-by-row
$\mathbb{N} \times \mathbb{N}$ kümesini satır satır, $(0, 0), (0, 1), (0, 2), \dots$ diye listelemek, $(1, 0)$'a hiç ulaşmayan bir dizi verir. Dolayısıyla bu, $\mathbb{N} \times \mathbb{N}$'nin bir listesi değildir. Her eleman sonlu bir yerde görünmelidir.
:::

::: check chk:card-countable
1. $\pi(2, 5)$ değerini hesaplayın ve 20. yerdeki ikiliyi bulun.
2. Calkin-Wilf ağacında $\frac57$'nin ebeveynini, onun da ebeveynini sırayla köke kadar bulun.
3. Pozitif tek sayılar kümesi neden sayılabilirdir?
:::
