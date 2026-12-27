---
title: En çok alanı hangi şekil çevreler?
source: content/N20-geometric-measure-theory/07-sharp-isoperimetry/01-isop-opening.md
source_hash: "444a84f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzunluğu $L$ olan kapalı bir ipi yere koyun. Hangi şekil en büyük $A$ alanını çevreler? $\frac{4 \pi A}{L^2}$ sayısı, şekli ölçeklediğimizde değişmez ve bir çember için $1$'dir: $4\pi \cdot \pi r^2 = (2\pi r)^2$. Demek ki soru, başka bir şeklin daha büyük bir sayısının olup olmadığıdır.

::: example ex:isop-quotients (Dört çokgen)
$k$ kenarlı olan ve iç teğet çemberinin yarıçapı $\rho$ olan bir düzgün çokgen, merkezdeki açısı $\frac\pi k$ olan $2k$ dik üçgenden oluşur. Bu yüzden $L = 2k \rho \tan \frac\pi k$ ve $A = \frac12 \rho L$ olur. Oran şudur:
$$ \frac{4\pi A}{L^2} = \frac{2 \pi \rho}{L} = \frac{\pi}{k \tan(\pi / k)} . $$ {#eq:isop-quotient}

| $k$ | $3$ | $4$ | $6$ | $12$ | çember |
| --- | --- | --- | --- | --- | --- |
| $4\pi A / L^2$ | $0.605$ | $0.785$ | $0.907$ | $0.977$ | $1$ |
| $L = 2\pi$ için alan | $1.899$ | $2.467$ | $2.849$ | $3.069$ | $3.142$ |

$\tan x > x$ eşitsizliği $0 < x < \frac\pi2$ için geçerli olduğundan bütün bu oranlar $1$'den küçüktür. $k \to \infty$ için $1$'e yakınsarlar.
:::

## Steiner'in akıl yürütmesi

Jakob Steiner 1838 civarında geometrik ispatlar verdi [@steiner1838]. Bu ispatlar şu biçimdedir. Bir şekil disk değilse, onu aynı alana sahip ve sınırı daha kısa olan bir şekle dönüştürebiliriz. Bu değişiklik bir simetrizasyondur ve Kısım 7.2 onu inceler. Demek ki diskten başka hiçbir şekil en iyi şekil olamaz.

Bu bir ispat mıdır? Onu şu akıl yürütmeyle karşılaştırın. Bir $k \ge 1$ doğal sayısı $1$ değilse $k^2 > k$ olur, bu yüzden $k$ en büyük doğal sayı değildir. O hâlde $1$ en büyük doğal sayıdır. İlk cümle doğrudur, vargı ise yanlıştır. Eksik olan, en büyük bir sayının var olduğunun ispatıdır. Aynı şekilde Steiner'in akıl yürütmesi, en iyi bir şekil varsa bu şeklin bir disk olması gerektiğini gösterir.

Düzlemdeki dışbükey şekiller için Bölüm 6'nın sonuçları bu boşluğu kapatır. Sınırının uzunluğu $L$ olan dışbükey bir şeklin çapı en çok $\frac L2$'dir, çünkü sınırı iki noktanın birinden öbürüne gider ve geri döner. Bu yüzden ötelemelerden sonra bütün bu şekiller aynı diskin içinde kalır. Bunlardan, alanları bütün alanların $A_0$ supremumuna yakınsayan bir dizi alın. @thm:fper-compactness, madde 3 gereğince bir alt dizi, $|E| = A_0$ ve $P(E) \le L$ olan bir $E$ kümesine yakınsar.

$\mathbb{R}^n$ içinde ve dışbükey olmayan kümeler için yeni bir sorun vardır: kümelerin parçaları sonsuza gidebilir ve o zaman limit hacim kaybeder. Biz başka bir yol tutarız. Kısım 7.3 her kümeyi doğrudan yuvarla karşılaştırır, bu yüzden bir varlık teoremine ihtiyaç duymaz. Hangi kümelerin eşitlik verdiğini sorduğumuzda simetrizasyon geri gelir.

## İstediğimiz eşitsizlik

$E \subset \mathbb{R}^n$ kümesinin hacmi $r$ yarıçaplı bir yuvarın hacmi olsun, yani $|E| = \omega_n r^n$ olsun. İddia $P(E) \ge n \omega_n r^{n-1}$ eşitsizliğidir. Yarıçap olmadan bu iddia şunu söyler:
$$ P(E) \ge n \omega_n^{1/n} \, |E|^{(n-1)/n} . $$ {#eq:isop-goal}
$n = 2$ için bu, $P(E)^2 \ge 4\pi |E|$ demektir. @cor:fper-isoperimetric gereğince eşitsizliği, daha küçük olan $2 \sqrt n$ sabiti $n \omega_n^{1/n}$ yerine konmuş olarak biliyoruz. $n = 2$ için iki sabit $2.828$ ve $3.545$, $n = 3$ için ise $3.464$ ve $4.836$'dır.

::: check chk:isop-opening
1. İki şeklin biçimleri aynı, büyüklükleri farklıdır. $4 \pi A / L^2$ oranları birbirine göre nasıldır?
2. Steiner'in akıl yürütmesi hangi önermeyi ispatlar ve ek olarak hangisine ihtiyaç duyar?
3. $\mathbb{R}^3$ içindeki bir kümenin çapı, dışbükey kümeler için bile, neden çevresiyle sınırlı değildir?
:::
