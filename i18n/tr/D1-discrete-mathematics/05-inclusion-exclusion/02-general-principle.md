---
title: Genel ilke
source: content/D1-discrete-mathematics/05-inclusion-exclusion/02-general-principle.md
source_hash: "4090a416"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dört ya da daha fazla kümede Kısım 1'deki resimler artık yardımcı olmaz, ama işaretlerin örüntüsü devam eder. Bu kısım örüntüyü herhangi sayıda küme için ifade eder ve tek bir fikirle ispatlar: bir elemanı sabitleyin ve formülün onu kaç kez saydığını sayın.

## İfade

$U$ sonlu bir küme, yani evren, $A_1, \dots, A_n$ de $U$'nun alt kümeleri olsun. $A_i$'yi, kaçınmak istediğimiz bir $i$ özelliğine sahip elemanların kümesi olarak düşünürüz. Bir $J \subseteq [n]$ indis kümesi için şunu tanımlayalım:
$$ A_J = \bigcap_{i \in J} A_i , \qquad A_\varnothing = U , $$
yani $J$ içindeki bütün özelliklere sahip elemanların kümesi. Böylece $A_{\{2, 5\}} = A_2 \cap A_5$ olur; boş özellik kümesi hiçbir koşul koymaz, bu yüzden $A_\varnothing$, $U$'nun tamamıdır.

::: theorem thm:inclusion-exclusion (İçerme ve dışlama)
$A_1, \dots, A_n$ sonlu bir $U$ kümesinin alt kümeleri olsun. $U$'nun $A_i$ kümelerinin hiçbirinde bulunmayan elemanlarının sayısı şudur:
$$ \Bigl\lvert U \setminus \bigcup_{i=1}^{n} A_i \Bigr\rvert = \sum_{J \subseteq [n]} (-1)^{\lvert J \rvert} \, \lvert A_J \rvert . $$ {#eq:ie-general}
Buna denk olarak, $\lvert A_1 \cup \dots \cup A_n \rvert = \sum_{\varnothing \ne J \subseteq [n]} (-1)^{\lvert J \rvert - 1} \lvert A_J \rvert$ olur.
:::

::: lean thm:inclusion-exclusion
:::

İki biçim aynı şeyi söyler: @eq:ie-general içindeki $J = \varnothing$ terimi $\lvert U \rvert$ sayısıdır, geri kalanı da birleşimin eleman sayısının eksilisidir. Bu teoreme **içerme ve dışlama ilkesi** (principle of inclusion and exclusion) denir. $n = 2$ ve $n = 3$ için @eq:ie-two-none ve @eq:ie-three eşitliklerini verir. Toplamın, $[n]$'nin her alt kümesi için bir tane olmak üzere $2^n$ terimi vardır.

## İspat: her elemanı sayın

::: proof
$x \in U$ için $M(x) = \{ i \in [n] : x \in A_i \}$, $x$'in özelliklerinin kümesi olsun. O zaman ancak ve ancak $J \subseteq M(x)$ ise $x \in A_J$ olur. $x \in A_J$ olan $(J, x)$ ikililerini, her birini $(-1)^{\lvert J \rvert}$ ağırlığıyla, @thm:double-counting teoremindeki gibi iki yoldan sayın. Önce $J$ üzerinden toplamak @eq:ie-general eşitliğinin sağ tarafını verir. Önce $x$ üzerinden toplamak şunu verir:
$$ \sum_{J \subseteq [n]} (-1)^{\lvert J \rvert} \lvert A_J \rvert = \sum_{x \in U} \; \sum_{J \subseteq M(x)} (-1)^{\lvert J \rvert} . $$
$x$'i sabitleyin ve $m = \lvert M(x) \rvert$ olsun. $M(x)$ kümesinin $j$ elemanlı $\binom{m}{j}$ alt kümesi vardır, bu yüzden binom teoremi gereğince iç toplam şudur:
$$ \sum_{j=0}^{m} (-1)^j \binom{m}{j} = (1 - 1)^m $$
Bu, $m = 0$ iken 1, $m \ge 1$ iken 0'dır. Böylece hiçbir özelliği olmayan her $x$ toplama 1, diğer her $x$ 0 ekler ve toplam, hiçbir özelliği olmayan elemanların sayısıdır.
:::

Üç özelliği olan bir eleman için sayımı @fig:ie-count içindeki resim gösterir. Katkıları $+1, -3, +3, -1$ birbirini götürür.

::: figure fig:ie-count {fig=d1-inclusion-exclusion-count width=0.8}
Özellikleri tam olarak 1, 2 ve 3 olan bir $x$ elemanı. $x$, $\{1, 2, 3\}$ kümesinin sekiz alt kümesi $J$ için $A_J$ içindedir; bunlar büyüklüklerine göre sıralanmıştır. $(-1)^{\lvert J \rvert}$ işaretleriyle sütunlar $1 - 3 + 3 - 1 = 0$ verir, bu yüzden $x$, hiçbir özelliği olmayan elemanların sayısına hiçbir şey eklemez.
:::

Terimlerin birbirini götürmesi için binom teoremine gerek yoktur. $m \ge 1$ ise bir $i_0 \in M(x)$ indisini sabitleyin ve her $J \subseteq M(x)$ kümesini $J \triangle \{i_0\}$ ile, yani $i_0$ eksikse eklenmiş, varsa çıkarılmış $J$ kümesiyle eşleştirin. Bir çiftin iki kümesinin eleman sayıları bir farklıdır, bu yüzden işaretleri zıttır ve bütün toplam çift çift sıfırlanır.

## Simetrik durum

Birçok problemde $A_J$'nin eleman sayısı yalnızca $J$ içindeki özelliklerin sayısına bağlıdır. O zaman $2^n$ terim $n + 1$ terime iner.

::: corollary cor:ie-symmetric (Simetrik durum)
$\lvert A_J \rvert = a_{\lvert J \rvert}$ eşitliğini her $J \subseteq [n]$ için sağlayan $a_0, a_1, \dots, a_n$ sayıları varsa, özelliklerin hiçbirine sahip olmayan elemanların sayısı şudur:
$$ \sum_{j=0}^{n} (-1)^j \binom{n}{j} a_j . $$
:::

::: proof
@eq:ie-general içindeki terimleri $j = \lvert J \rvert$ değerine göre gruplayın. $j$ elemanlı $\binom{n}{j}$ tane $J$ kümesi vardır ve her birinin terimi $(-1)^j a_j$'dir.
:::

::: lean cor:ie-symmetric
:::

::: example ex:ie-digits (1, 2 ve 3 basamaklarını içeren dizgiler)
5 ondalık basamaktan oluşan kaç dizgi 1, 2 ve 3 basamaklarının her birini en az bir kez içerir? $U$, $10^5$ dizginin hepsinin kümesi, $i = 1, 2, 3$ için $A_i$ de $i$ basamağını içermeyen dizgilerin kümesi olsun. $A_J$ içindeki bir dizgi yalnızca geri kalan $10 - \lvert J \rvert$ basamağı kullanır, bu yüzden $\lvert A_J \rvert = (10 - \lvert J \rvert)^5$ olur ve bu yalnızca $\lvert J \rvert$ sayısına bağlıdır. @cor:ie-symmetric gereğince cevap şudur:
$$ 10^5 - 3 \cdot 9^5 + 3 \cdot 8^5 - 7^5 = 100\,000 - 177\,147 + 98\,304 - 16\,807 = 4350 . $$
:::

İlkeyi kullanmak için üç soru sorun. Evren $U$ nedir? Cevap, hiçbirine sahip olmayan elemanların kümesi olacak biçimde hangi özelliklerden kaçınmak istiyoruz? Ve her $J$ için $A_J$'yi, yani $J$'nin bütün özelliklerine sahip elemanları sayabilir miyiz? İlkenin işe yarayıp yaramadığını son soru belirler. Yöntem, zor bir sayımı (hiçbir özelliği olmayan elemanlar) birçok kolay sayımla (bazı özellikleri zorunlu kılınmış elemanlar) değiştirir.

::: pitfall pit:ie-none-or-some (Hiçbiri, en az biri, tek biri)
@eq:ie-general hiçbir özelliği olmayan elemanları sayar. En az bir özelliği olan elemanlar bunların tümleyenidir; sayıları $\lvert U \rvert$ eksi bu sayıdır. Tek bir özelliği olan elemanlar için başka bir toplam gerekir; bu toplam @exr:ie-exactly-k alıştırmasında bulunur. Hesaplamadan önce sorunun bu üçünden hangisini istediğine karar verin.
:::

## Bir program

Aşağıdaki fonksiyon @eq:ie-general eşitliğini, $[N]$ içinde $d_1, \dots, d_r$ sayılarının hiçbirine bölünmeyen sayılar için hesaplar. Bir sayı, $i \in J$ olan her $d_i$ onu böldüğünde, yani bu $d_i$'lerin en küçük ortak katı onu böldüğünde $A_J$ içindedir. Döngü, bir `mask` tam sayısının bitleri olarak kodlanan $2^r$ alt küme $J$ üzerinde çalışır ve $(-1)^{\lvert J \rvert} \lfloor N / \operatorname{lcm} \rfloor$ ekler.

```go file=examples/D1/sieve/sieve.go region=none
count := 0
for mask := 0; mask < 1<<len(d); mask++ {
    l, sign := 1, 1
    for i, x := range d {
        if mask>>i&1 == 1 {
            l = l / gcd(l, x) * x // the least common multiple of the chosen numbers
            sign = -sign
        }
    }
    count += sign * (n / l) // n / l multiples of l in 1..n
}
return count
```

`examples/D1/sieve` testleri, fonksiyonu birkaç liste ve birkaç $N$ için doğrudan bir sayımla karşılaştırır. Fonksiyon, $N = 100$ ve 2, 3, 5 listesi için @ex:ie-none-of-three örneğindeki gibi 26, $N = 1000$ için 266 döndürür.

::: check chk:ie-general
1. @eq:ie-general eşitliğini $n = 4$ küme için açık yazın. Kaç terimi vardır?
2. $\{a, b, c\}$ alfabesi üzerinde 4 uzunluğundaki kaç kelime üç harfin üçünü de kullanır?
3. Bir eleman $A_1, \dots, A_8$ kümelerinin tam 5'inde bulunuyor. @eq:ie-general içindeki kaç terimde sayılır ve katkılarının toplamı nedir?
:::
