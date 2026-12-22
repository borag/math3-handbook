---
title: "Alıştırmalar"
source: content/D5-coding-theory/02-linear-codes/exercises.md
source_hash: "10bb9c9c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lcod-min-distance {level=1}
Bir ikili kodu $1110100$, $0111010$ ve $0011101$ üretir. Kelimelerini listeleyin ve $[n, k, d]$'yi bulun. Kod kaç hatayı saptar ve kaç hatayı düzeltir? Üç konumlu hangi kümeler bilgi kümesi değildir?
:::

::: exercise exr:lcod-repetition-dual {level=1}
$n \ge 2$ olsun. Uzunluğu $n$ olan ikili tekrar kodunun dualinin çift ağırlık kodu olduğunu ispatlayın. İki kodun da üreteç ve denetim matrislerini verin. $\{aa \dots a : a \in \mathbb{F}_q\}$ kodunun duali nedir?
:::

::: exercise exr:lcod-count-four-two {level=1}
35 ikili $[4, 2]$ kodu olduğunu @eq:lcod-count ile gösterin. Bunların kaçı $1111$'i içerir? Kaçı ağırlığı 1 olan bir kelime içerir? 13'ü için $d = 2$ olduğunu ve hiçbiri için $d = 3$ olmadığını gösterin.
:::

::: exercise exr:lcod-tetracode-syndrome {level=1}
Ağırlığı 1 olan 8 kelimenin, tetrakodun $C$ dışındaki 8 yan kümesinin liderleri olduğunu gösterin. $(2, 0, 1, 2)$ ve $(1, 2, 1, 0)$'ı @eq:lcod-tetracode-check denetim matrisiyle çözün.
:::

::: exercise exr:lcod-min-weight {level=2}
$c$, bir $C$ doğrusal kodunun bir kod kelimesi olsun. Her $w$ için, $c$'ye uzaklığı $w$ olan kod kelimelerinin sayısının, ağırlığı $w$ olan kod kelimelerinin sayısı olduğunu ispatlayın. Buradan @thm:lcod-min-weight teoremini çıkarın. $0 \in C$ olan, doğrusal olmayan ve en küçük uzaklığı, sıfırdan farklı en küçük ağırlığına eşit olmayan bir kod bulun.
:::

::: exercise exr:lcod-columns {level=2}
$H$, bir $C \ne \{0\}$ doğrusal kodunun $r$ satırlı bir denetim matrisi olsun. Ancak ve ancak hiçbir sütun bir başkasının katı değilse ve hiçbiri sıfır değilse $d \ge 3$ olduğu sonucunu @thm:lcod-columns teoreminden çıkarın. O zaman $n \le (q^r - 1)/(q - 1)$ olduğunu gösterin.
:::

::: exercise exr:lcod-double-dual {level=2}
$C$ ve $D$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan doğrusal kodlar olsun. $(C + D)^{\perp} = C^{\perp} \cap D^{\perp}$ ve $(C \cap D)^{\perp} = C^{\perp} + D^{\perp}$ olduğunu ispatlayın.
:::

::: exercise exr:lcod-even-weights {level=2}
$\mathbb{F}_3$ üzerindeki öz-ortogonal bir kodun bütün ağırlıklarının 3'e bölündüğünü ispatlayın. Bunu tetrakod için kontrol edin. Aynı ispat $\mathbb{F}_5$ üzerinde geçerli midir?
:::

::: exercise exr:lcod-half-weights {level=2}
$C$, $k \ge 1$ olan bir ikili $[n, k, d]$ kodu olsun. Ya bütün kod kelimelerinin ya da onların tam yarısının ağırlığının çift sayı olduğunu ispatlayın. Her konumda, ya bütün kod kelimelerinde 0 bulunduğunu ya da onların tam yarısında 1 bulunduğunu ispatlayın. Buradan $d \le n 2^{k-1}/(2^k - 1)$ sonucunu çıkarın ve $k = 3$ için eşitliğin sağlandığı bir kod bulun.
:::

::: exercise exr:lcod-information-sets {level=2}
$C$ bir $[n, k, d]_q$ kodu olsun. $n - d + 1$ konumlu her kümenin bir bilgi kümesi içerdiğini ve $n - d$ konumlu kümelerin en az birinin hiçbir bilgi kümesi içermediğini ispatlayın.
:::

::: exercise exr:lcod-standard-array {level=2 compute=true}
$C$, $100011$, $010101$ ve $001110$'ın ürettiği kod olsun. Standart dizilimini `examples/D5/linear` içindeki `StandardArray` ile kurun. 64 kelimenin hepsini tabloyla çözün ve sonucu kod kelimeleri üzerinde bir aramayla karşılaştırın. Kaç kelimenin yalnızca bir en yakın kod kelimesi vardır?
:::

::: exercise exr:lcod-lean-difference {level=2 lean=true}
Mathlib ile Lean 4'te $C$ bir `Submodule F (Fin n → F)` olsun. İki kelimenin uzaklığının, farklarının ağırlığı olduğunu ispatlayın (`hammingDist_eq_hammingNorm`). Farklı iki kod kelimesinin uzaklığının, sıfırdan farklı bir kod kelimesinin ağırlığı olduğunu ispatlayın.
:::

::: exercise exr:lcod-syndrome-decoding {level=3}
Bir $C$ ikili kodunun bir kelimesi, $0 < p < 1/2$ olan ikili simetrik kanaldan gönderiliyor. $D$'nin onu $\sum_e p^{\operatorname{wt}(e)} (1 - p)^{n - \operatorname{wt}(e)}$ olasılıkla döndürdüğünü ispatlayın; toplam, seçilmiş liderler üzerindendir. Hiçbir çözücü için bu olasılığın bütün kod kelimeleri üzerinden ortalamasının daha büyük olmadığını ispatlayın.
:::

::: exercise exr:lcod-random-contains {level=3}
@prop:lcod-random-contains önermesini, $v$'yi içeren $[n, k]_q$ kodları ile $\mathbb{F}_q^n / \langle v \rangle$'nin $k - 1$ boyutlu alt uzayları arasında birebir örten bir eşlemeyle yeniden ispatlayın. $u$ ve $v$ doğrusal bağımsız ve $2 \le k < n$ olsun. $\mathbb{P}(u, v \in C)$'yi bulun ve onun $\mathbb{P}(u \in C) \, \mathbb{P}(v \in C)$'den küçük olduğunu gösterin.
:::

::: exercise exr:lcod-self-dual-ones {level=3}
İkili bir öz-dual kodun uzunluğunun çift sayı olduğunu ve kodun $11 \dots 1$'i içerdiğini ispatlayın. Bütün ağırlıkları 4'e bölünüyorsa uzunluğunun da 4'e bölündüğünü ispatlayın.
:::

::: exercise exr:lcod-hardness {level=4 source=berlekamp1978}
Üç boyutlu eşleme probleminde, $m$ elemanlı üç ayrık $X$, $Y$, $Z$ kümesi ve $X \times Y \times Z$'deki üçlülerden oluşan bir $T$ kümesi vardır. Soru, üçlülerden $m$ tanesinin, $3m$ elemanın her birini tam olarak bir kez içerip içermediğidir. Bu problem NP-tamdır [@karp1972; @garey1979]. @prop:lcod-hard önermesini ispatlamak için bunu kullanın.
:::
