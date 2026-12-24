---
title: Birebir eşleme olmayan dönüşümler
source: content/D11-olympiad-combinatorics/07-bijections/05-bij-many-to-one.md
source_hash: "bf2c7835"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birebir olan bir $f \colon A \to B$ dönüşümü, yani bir birebir fonksiyon, $\lvert A \rvert \le \lvert B \rvert$ olduğunu ispatlar. $B$'nin en az bir elemanı $f$'nin değeri değilse $\lvert A \rvert < \lvert B \rvert$ olur. $k$'ye 1 olan bir dönüşüm, Kısım 1'deki gibi $\lvert A \rvert = k \lvert B \rvert$ olduğunu ispatlar. Birçok olimpiyat problemi iki sayımı karşılaştırmayı ya da daha büyük bir kümenin sabit bir kesrini oluşturan bir kümeyi saymayı ister. Bu iki tür dönüşüm bu problemlere iyi uyar. Dönüşümün birebir eşleme olması nadiren gerekir. Yalnızca, denetleyebileceğimiz bir biçimde bilgi kaybetmesi yeterlidir.

## Bir birebir fonksiyon

IMO 1989 problemi, iki permütasyon kümesini karşılaştırır. $\{1, 2, \dots, 2n\}$ kümesinin iki sayısı, farkları $n$ ise eş olsun. Her sayının tek bir eşi vardır: $i = 1, \dots, n$ için $i$ ve $i + n$ eştir. Bir $(x_1, \dots, x_{2n})$ permütasyonunda eş olan iki komşu $x_i$, $x_{i+1}$ varsa bu permütasyon P özelliğine sahiptir.

::: proposition prop:bij-imo1989 (IMO 1989, Problem 6)
Her $n \ge 1$ için, $\{1, 2, \dots, 2n\}$ kümesinin P özelliğine sahip permütasyonları, sahip olmayanlardan daha çoktur [@imo1989].
:::

::: proof
$A$, P özelliği olmayan permütasyonların kümesi olsun. $B$ de tek bir komşu ikilisinin eş olduğu permütasyonların kümesi olsun. O zaman $B$, P özelliğine sahip permütasyonlar kümesinin bir parçasıdır. Bu yüzden $\lvert A \rvert \le \lvert B \rvert$ olduğunu göstermek ve $B$'de olmayan, P özelliğine sahip bir permütasyon bulmak yeterlidir.

$x = (x_1, \dots, x_{2n})$, $A$'da olsun ve $x_j$, $x_1$'in eşi olsun. $x_2$, $x_1$'in eşi olmadığı için $j \ge 3$ olur. $f(x)$, $x_1$'i baştan alıp hemen $x_j$'nin önüne koyunca elde ettiğimiz permütasyon olsun:
$$ f(x) = (x_2, \dots, x_{j-1}, x_1, x_j, \dots, x_{2n}) . $$
$f(x)$'teki yeni komşular $x_{j-1}, x_1$ ve $x_1, x_j$ ikilileridir ve $x_1, x_2$ ikilisi artık yoktur. $x_1$'in tek eşi $x_j$'dir, bu yüzden $x_{j-1}$ ve $x_1$ eş değildir. Diğer bütün komşu ikililer $x$'te de komşuydu ve eş değildi. Böylece $f(x)$'te yan yana duran tek bir eş ikilisi vardır ve bu ikili $j - 2$ ve $j - 1$ yerlerindedir. Yani $f(x) \in B$.

$f$ birebirdir, çünkü onu geri alabiliriz. $f(x)$'te eş olan tek komşu ikiliyi bulun, ikilinin soldaki sayısını alın ve başa taşıyın. Bu, $x$'i geri verir.

Böylece $\lvert A \rvert \le \lvert B \rvert$ olur. $n = 1$ için $A$ boştur ve $\{1, 2\}$'nin iki permütasyonu da P özelliğine sahiptir. $n \ge 2$ için $(1, n + 1, 2, n + 2, \dots, n, 2n)$ permütasyonunda yan yana duran $n \ge 2$ eş ikilisi vardır, yani P özelliğine sahiptir ama $B$'de değildir. Her iki durumda da P özelliğine sahip olmayan permütasyonlar, sahip olanlardan daha azdır.
:::

$n = 2$ için $\{1, 2, 3, 4\}$ kümesinin $24$ permütasyonu vardır ve eşler $1, 3$ ile $2, 4$'tür. Bunların tam 8'inde yan yana eş yoktur, örneğin $(1, 2, 3, 4)$, 16'sı ise P özelliğine sahiptir. Bu 16'nın tam 8'inde iki eş ikilisi de yan yana durur, yani $B$'nin 8 elemanı vardır ve bu durumda $f$, $A$'dan $B$'ye bir birebir eşlemedir. Farkı, iki eş ikilisi yan yana duran permütasyonlar yaratır. @exr:bij-imo1989-bonferroni, içerme ve dışlama ilkesinin ilk iki terimiyle ikinci bir ispat verir.

## Bir kaydırmanın yörüngeleri

Bir kümeden kendisine giden bir dönüşüm, kümeyi sınıflara ayırabilir. $g$, sonlu bir $X$ kümesinden kendisine bir birebir eşleme olsun. $x$'in yörüngesi, $\{x, g(x), g(g(x)), \dots\}$ kümesidir. İki yörünge ya eşittir ya ayrıktır, bu yüzden yörüngeler $X$'i parçalara ayırır ve $g$ dönüşümü her yörüngeyi bir devir içinde dolaştırır. Yörüngelerin büyüklüğü biliniyorsa ve her yörünge istediğimiz nesnelerden bilinen sayıda içeriyorsa, sayım bir bölmedir.

IMO 1995 problemi, toplamları üzerine bir koşul olan alt kümelerin sayısını sorar. Her kümenin bir kısmının kaydırılması işi görür.

::: proposition prop:bij-imo1995 (IMO 1995, Problem 6)
$p$, tek sayı olan bir asal olsun. $\{1, 2, \dots, 2p\}$ kümesinin, elemanlarının toplamı $p$ ile bölünen $p$ elemanlı alt kümelerinin sayısı şudur:
$$ \frac{1}{p} \left( \binom{2p}{p} - 2 \right) + 2 $$
[@imo1995].
:::

::: proof
$\{1, \dots, 2p\}$ kümesini $L = \{1, \dots, p\}$ ve $R = \{p + 1, \dots, 2p\}$ olarak ayırın. $p$ elemanlı bir $A$ kümesi için $g(A)$, $A \cap L$'nin her elemanına 1 eklediğimizde ($p + 1$ yerine 1 okunur) ve $A \cap R$'yi olduğu gibi tuttuğumuzda elde ettiğimiz küme olsun. O zaman $g$, $p$ elemanlı kümeler üzerinde bir birebir eşlemedir ve onu $p$ kez uygulamak her kümeyi geri verir.

$A = L$ ve $A = R$ kümeleri $g$ ile sabit kalır. Toplamları $1 + \dots + p = p(p + 1)/2$ ve $p^2 + p(p + 1)/2$'dir. $p + 1$ çift olduğu için ikisi de $p$ ile bölünür.

Şimdi $A$, bunlardan başka herhangi bir $p$ elemanlı küme olsun. Böylece $B = A \cap L$'nin $0 < t < p$ olacak biçimde $t$ elemanı vardır. $g$'nin her uygulaması $A$'nın toplamını $p$ modülünde $t$ kadar değiştirir: $B$'nin $t$ elemanının her biri 1 artar, yalnız $p$ elemanı 1 olur ve bu $1 - p \equiv 1$ değişimidir. Bu yüzden $A, g(A), \dots, g^{p-1}(A)$ kümelerinin toplamları, $\sigma$, $A$'nın toplamı olmak üzere $p$ modülünde $\sigma, \sigma + t, \dots, \sigma + (p - 1) t$ olur. $p$ asal ve $0 < t < p$ olduğu için bu $p$ sayının $p$ modülündeki kalanları farklıdır. Böylece $p$ kümenin hepsi farklıdır, $A$'nın yörüngesinin tam $p$ elemanı vardır ve bunlardan tek biri $p$ ile bölünen bir toplama sahiptir.

Böylece $L$ ve $R$ dışındaki $\binom{2p}{p} - 2$ küme $p$ kümelik yörüngelere ayrılır, her yörüngede tek bir iyi küme vardır ve iki sabit küme de iyidir. Bu, formülü verir.
:::

@fig:bij-rotation, $p = 3$ durumunu gösteriyor. $\binom{6}{3} = 20$ küme, 3'er kümelik 6 yörünge ve iki sabit küme oluşturur ve $8$ kümenin toplamı 3 ile bölünür.

::: figure fig:bij-rotation {fig=d11-bij-rotation}
$\{1, \dots, 6\}$ kümesinin 3 elemanlı alt kümeleri, $\{1, 2, 3\}$ içindeki elemanlara 1 ekleyen ($4$ yerine 1 okunur) $g$ kaydırması altında. İlk altı satırın her biri bir yörüngedir: $A$, $g(A)$, $g(g(A))$ ve her kümenin 3 modülündeki toplamı. Her yörüngede, toplamı 3 ile bölünen tek bir gölgeli küme vardır. Son satır, ikisi de gölgeli olan iki sabit kümeyi içerir.
:::

İspat, $p$'nin asal olmasına yalnızca bir kez ihtiyaç duyar: $\sigma, \sigma + t, \dots, \sigma + (p - 1) t$ sayılarını $p$ modülünde farklı yapmak için. $p = 4$ ve $t = 2$ olan bir küme için kaydırma toplamı 2 kadar değiştirir ve toplamlar yalnızca iki kalanı dolaşır. @exr:bij-subset-sums-p ve @exr:bij-k-subsets-shift aynı kaydırmayı başka ortamlarda kullanır.

::: check chk:bij-many-to-one
1. $n = 2$ için, @prop:bij-imo1989 ispatında $x = (1, 2, 3, 4)$ için $f(x)$'i bulun ve yan yana duran tek bir eş ikilisi olduğunu kontrol edin.
2. $p = 5$ için @prop:bij-imo1995 ispatında $A = \{1, 2, 6, 7, 8\}$ kümesinin yörüngesini ve 5 modülündeki toplamlarını bulun.
3. $p = 5$ için IMO 1995 cevabını hesaplayın.
:::
