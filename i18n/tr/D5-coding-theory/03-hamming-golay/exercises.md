---
title: "Alıştırmalar"
source: content/D5-coding-theory/03-hamming-golay/exercises.md
source_hash: "e975ba4e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hgol-decode-seven {level=1}
$1011001$, $0101010$ ve $1111110$ kelimelerini @eq:hamming-matrix ile verilen $[7, 4]$ koduyla çözün.
:::

::: exercise exr:hgol-ham-three-three {level=1}
$\operatorname{Ham}(3, 3)$ kodunun denetim matrisinin 13 sütununu @alg:hgol-hamming algoritmasının sırasıyla yazın. Kodun mükemmel olduğunu sayılarla kontrol edin. 1. konumunda 2 harfi, 13. konumunda 1 harfi, öteki yerlerinde 0 olan kelimeyi çözün.
:::

::: exercise exr:hgol-simplex-distribution {level=1}
$[7, 3]$ simpleks kodunun ağırlık dağılımını bulun. Sonra genişletilmiş kodunun ve 1. konumdaki delinmiş ve kısaltılmış kodlarının ağırlık dağılımlarını bulun.
:::

::: exercise exr:hgol-football {level=1}
Bir futbol bahsi $n$ maçın sonucunu sorar: her biri için galibiyet, beraberlik ya da yenilgi. Bir bahis, $\{0, 1, 2\}^n$ içinde bir kelimedir. 4 maç için, birinde her zaman en az 3 doğru sonuç bulunacak biçimde 9 bahsin nasıl seçileceğini gösterin. Mükemmel üçlü kodlar, en az 12 doğru ile 13 maç için ve en az 9 doğru ile 11 maç için kaç bahis verir?
:::

::: exercise exr:hgol-hamming-order {level=2}
@thm:hgol-hamming-perfect teoremini başka bir sırayla ispatlayın. Önce sütunların seçiminden, $\mathbb{F}_q^n$'nin her kelimesi için, ona uzaklığı en çok 1 olan tek bir kod kelimesi bulunduğunu gösterin. Buradan kod kelimelerinin sayısını ve en küçük uzaklığı çıkarın.
:::

::: exercise exr:hgol-modify-many {level=2}
@prop:hgol-modify önermesini birden çok konum için ispatlayın. $C$ bir $[n, k, d]_q$ kodu olsun. $s < d$ konumu silmenin, en küçük uzaklığı en az $d - s$ olan bir $[n - s, k]_q$ kodu verdiğini gösterin. $s < k$ konumda kısaltmanın, boyutu en az $k - s$ ve en küçük uzaklığı en az $d$ olan bir kod verdiğini gösterin.
:::

::: exercise exr:hgol-simplex-induction {level=2}
@thm:hgol-simplex-weights teoremini $r$ üzerinden tümevarımla ispatlayın. $r + 1$ satırlı matrisin sütunları olarak, $h$ $r$ satırlı matrisin bir sütunu olmak üzere $(h, 0)$ vektörlerini ve $v \in \mathbb{F}_q^r$ olmak üzere $(v, 1)$ vektörlerini alın.
:::

::: exercise exr:hgol-extend-converse {level=2}
@prop:hgol-extend-odd önermesini ispatlayın. Buradan, $d$ tek sayı ve $k \ge 1$ için, bir ikili $[n, k, d]$ kodunun ancak ve ancak bir ikili $[n + 1, k, d + 1]$ kodu varsa var olduğu sonucunu çıkarın.
:::

::: exercise exr:hgol-shorten-dual {level=2}
$C$, uzunluğu $n \ge 2$ olan doğrusal bir kod olsun. $C$'nin $i$ konumundaki delinmiş kodunun dualinin, $C^{\perp}$'in $i$ konumundaki kısaltılmış kodu olduğunu ispatlayın. Buradan, $C$'nin kısaltılmış kodunun dualinin, $C^{\perp}$'in delinmiş kodu olduğu sonucunu çıkarın. Bunu $[7, 3, 4]$ simpleks kodu için kontrol edin.
:::

::: exercise exr:hgol-hats {level=2}
$n = 2^r - 1$ oyuncunun her birine, bağımsız hilesiz paralarla, üzerinde 0 ya da 1 olan bir şapka verilir. Her oyuncu kendi şapkası dışındaki bütün şapkaları görür. Her oyuncu aynı anda 0 der, 1 der ya da pas geçer. En az bir oyuncu kendi şapkasını doğru söylerse ve hiçbir oyuncu yanılmazsa grup kazanır. Hamming kodunu kullanarak $n/(n + 1)$ olasılıkla kazanın. Hiçbir sabit stratejinin daha iyisini yapmadığını gösterin.
:::

::: exercise exr:hgol-golay-from-eight {level=3}
@thm:hgol-golay24 teoremini, 8 uzunluğundan kurulan bir kod için, başka bir yolla ispatlayın. $A$, $1101000$ kelimesinin her biri parite bitiyle genişletilmiş yedi devirli kaydırmasının ürettiği ikili kod olsun. $A'$, $1011000$ kelimesinden aynı biçimde kurulan kod olsun. İkisi de öz-dual $[8, 4, 4]$ kodlarıdır ve $A \cap A' = \{0, 11 \dots 1\}$'dir. $a, b \in A$ ve $x \in A'$ olmak üzere $(a + x, \ b + x, \ a + b + x)$ kelimelerinin bir öz-dual $[24, 12, 8]$ kodu oluşturduğunu ispatlayın.
:::

::: exercise exr:hgol-golay-cover {level=3}
@thm:hgol-golay23-perfect teoreminden, $\mathbb{F}_2^{24}$'te ağırlığı tek sayı olan her kelime için, $\mathcal{G}_{24}$'ün ona uzaklığı en çok 3 olan tek bir kod kelimesi bulunduğunu ispatlayın. Ağırlığı çift sayı olan bir kelime için, ya ona uzaklığı en çok 2 olan tek bir kod kelimesi ya da ona uzaklığı 4 olan tam olarak altı kod kelimesi bulunduğunu ispatlayın.
:::

::: exercise exr:hgol-golay-size {level=3}
$C$, uzunluğu 23 ve yarıçapı 3 olan, doğrusal olduğu varsayılmayan bir ikili mükemmel kod olsun. $2^{12}$ kelimesi olduğunu ispatlayın. $0 \in C$ olduğunu varsayın. $C$'nin ağırlığı 7 olan tam olarak 253 kelimesi olduğunu ispatlayın.
:::

::: exercise exr:hgol-golay-note {level=4 source=golay1949}
Golay mükemmel kodları Pascal üçgeninin satırlarında arar.

1. $t = 2$ ve $t = 3$ için, $V_2(n, t)$'nin 2'nin bir kuvveti olduğu $n < 200$ ve $n > 2t + 1$ sayılarını programla arayın.
2. Bir $[90, 78, 5]$ kodunun var olduğunu varsayın ve $\rho$, bir denetim matrisinde ağırlığı tek sayı olan sütunların sayısı olsun. Ağırlığı tek sayı olan sendromları sayın ve $\rho$ için bir denklem bulun. Kodun var olmadığını ispatlayın.
3. Aynı sayım 23 uzunluğunu neden dışlamaz?
:::

::: exercise exr:hgol-golay-words {level=2 compute=true}
$\mathcal{G}_{24}$ ve $\mathcal{G}_{23}$'ün 4096'şar kelimesini @alg:hgol-weights ile listeleyin ve iki ağırlık dağılımını da yazdırın. Sonra @eq:hgol-octads eşitliğini doğrudan kontrol edin: beş konumluk her küme için, o konumlarda 1 olan, ağırlığı 8 olan kelimeleri sayın.
:::

::: exercise exr:hgol-lean-ball {level=2 lean=true}
Mathlib ile Lean 4'te $\sum_{i \le 3} \binom{23}{i} = 2^{11}$ olduğunu değer hesaplayarak ispatlayın. Toplamı `Finset.range 4` üzerinde `Nat.choose` ile yazın. Sonra onu, son terimleri `Finset.sum_range_succ` ile ayırarak yeniden ispatlayın.
:::
