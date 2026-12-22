---
title: Genel biçim
source: content/D1-discrete-mathematics/04-pigeonhole/02-general-form.md
source_hash: "9d8e8b4e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

13 nesne 4 kutuya girerse bir kutuya en az iki nesne düşer ama daha fazlasını söyleyebiliriz. Her kutuda en çok 3 nesne olsaydı, kutularda en çok 12 nesne olurdu. Demek ki bir kutuda en az 4 nesne vardır. İlkenin genel biçimi bu sayımı kesinleştirir. Bunun için bir kesri yukarı yuvarlamanın bir yolu gerekir.

::: definition def:pig-ceiling (Tavan)
$x$ gerçek sayısının **tavan** (ceiling) değeri $\lceil x \rceil$, $c \ge x$ olan en küçük $c$ tam sayısıdır.
:::

::: lean def:pig-ceiling
:::

Yani $\lceil 13/4 \rceil = 4$, $\lceil 3 \rceil = 3$ ve $\lceil -1.5 \rceil = -1$. Tavanın eşi, F1 Bölüm 5'te kullanılan $\lfloor x \rfloor$ tam değeridir, yani $x$'ten büyük olmayan en büyük tam sayıdır. Tanımdan hemen iki olgu çıkar: $\lceil x \rceil - 1 < x \le \lceil x \rceil$ ve bir $c$ tam sayısı için $c \ge x$ eşitsizliği ancak ve ancak $c \ge \lceil x \rceil$ ise geçerlidir.

::: theorem thm:pigeonhole-general (Genelleştirilmiş güvercin yuvası ilkesi)
$f \colon A \to B$, sonlu kümeler arasında bir fonksiyon olsun ve $\lvert A \rvert = m$, $\lvert B \rvert = n \ge 1$ olsun. O zaman bir $b \in B$ için $f(a) = b$ olan en az $\lceil m/n \rceil$ tane $a$ elemanı vardır. Sözle: $m$ nesne $n$ kutuya girerse bir kutu en az $\lceil m/n \rceil$ nesne alır.
:::

::: proof
@thm:pigeonhole ispatındaki gibi, $A_b$ lifleri $m = \sum_{b \in B} \lvert A_b \rvert$ eşitliğini sağlar. Her lif için $\lvert A_b \rvert \le \lceil m/n \rceil - 1$ olsaydı, $\lceil m/n \rceil - 1 < m/n$ olduğundan her $\lvert A_b \rvert < m/n$ olurdu ve $n$ lifin toplamı $n \cdot m/n = m$ değerinden küçük çıkardı. Bu, $m = \sum_b \lvert A_b \rvert$ eşitliğiyle çelişir. Demek ki bir lif için $\lvert A_b \rvert \ge \lceil m/n \rceil$ olur.
:::

::: lean thm:pigeonhole-general
:::

Bu ispatın verdiği ifadeye **genelleştirilmiş güvercin yuvası ilkesi** (general pigeonhole principle) denir. $m = n + 1$ için $\lceil (n+1)/n \rceil = 2$ verir; bu, @thm:pigeonhole ifadesidir. Sınır keskindir: $m = qn + r$ yazın, $0 \le r < n$ olsun. $r$ kutuya $q + 1$ nesne, kalan $n - r$ kutuya $q$ nesne koyun. O zaman hiçbir kutuda $\lceil m/n \rceil$ nesneden fazlası olmaz, çünkü $\lceil m/n \rceil$, $r > 0$ iken $q + 1$, $r = 0$ iken $q$ olur.

İspatta tek bir fikir kullanıldı: ortalama. $\lvert A_b \rvert$ biçimindeki $n$ sayının ortalaması $m/n$'dir ve sayılardan biri en az ortalama kadardır. Bu, gerçek sayılar için de geçerlidir.

::: proposition prop:pig-average (Sayılardan biri en az ortalama kadardır)
$x_1, \dots, x_n$, ortalaması $\mu = (x_1 + \dots + x_n)/n$ olan gerçek sayılar olsun. O zaman bir $i$ için $x_i \ge \mu$ ve bir $j$ için $x_j \le \mu$ olur.
:::

::: proof
Her $i$ için $x_i < \mu$ olsaydı, $x_1 + \dots + x_n < n\mu = x_1 + \dots + x_n$ olurdu ve bu yanlıştır. İkinci iddia aynı biçimde çıkar.
:::

::: lean prop:pig-average
:::

Genel ilke, tam sayılar için @prop:pig-average önermesidir: bir lifin en az $m/n$ elemanı vardır ve eleman sayısı bir tam sayı olduğundan en az $\lceil m/n \rceil$ elemanı vardır.

::: example ex:pig-months (Aylara göre doğum günleri)
100 kişi arasında bir ay, onlardan en az $\lceil 100/12 \rceil = 9$ kişinin doğum günlerini içerir. $100 = 8 \cdot 12 + 4$ olduğundan sınır keskindir: 4 aya 9'ar, diğer 8 aya 8'er doğum günü koyun.
:::

::: example ex:pig-circle (Bir çember üzerindeki sayılar)
$1, 2, \dots, 10$ sayılarını bir çember üzerine istediğiniz sırayla yazın. O zaman çember üzerinde komşu olan bir üçlünün toplamı en az 17'dir. Her yerden başlayan bir tane olmak üzere 10 komşu üçlü vardır ve her sayı bunların tam 3'ünde yer alır. Böylece 10 üçlünün toplamlarının toplamı $3(1 + 2 + \dots + 10) = 165$ eder ve ortalamaları $16.5$'tir. @prop:pig-average gereğince bir üçlünün toplamı en az $16.5$'tir ve toplam tam sayı olduğundan en az 17'dir.
:::

@ex:pig-circle örneğinde nesneler hiç kutulara konmaz. İspat, Bölüm 1'deki iki yoldan saymada olduğu gibi bir toplamı iki yoldan sayar ve sonra ortalamayı alır. İlkenin birçok kullanımı bu biçimdedir.

::: check chk:pig-general
1. $\lceil 7/3 \rceil$, $\lceil 12/4 \rceil$, $\lceil 0.01 \rceil$ ve $\lceil -2.7 \rceil$ değerlerini hesaplayın.
2. Bir okulda 400 öğrenci var. Bunlardan en az 2'sinin doğum gününün aynı gün olduğunu ve bu yıl en az 58 öğrencinin doğum gününün haftanın aynı gününe denk geldiğini gösterin.
3. Her biri 13 kartlık 4 takımdan oluşan 52 kartlık bir desteden, aynı takımdan 5 kart çektiğinizden emin olmak için kaç kart çekmelisiniz?
:::
