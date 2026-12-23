---
title: "Aralarında en kısa yol olmayan iki nokta"
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/01-hori-opening.md
source_hash: "297af4dd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M = \mathbb{R}^2 \setminus \{0\}$ düzlemin metriğiyle verilsin ve $p = (-1, 0)$ ve $q = (1, 0)$ olsun. $h > 0$ için, $p$'den $(0, h)$'ye ve oradan $q$'ya giden iki doğru parçasının toplam uzunluğu $2\sqrt{1 + h^2}$'dir. Dolayısıyla $d(p, q) \le 2$'dir. $\mathbb{R}^2$'de $p$'den $q$'ya giden bir eğrinin uzunluğu en az $2$'dir ve eşitlik yalnızca eğri, doğru parçası boyunca ilerliyorsa sağlanır. Doğru parçası $0$'ı içerir. Demek ki $d(p, q) = 2$'dir ve $M$'deki hiçbir eğrinin uzunluğu bu değildir.

Kusuru üç yoldan görebilirsiniz.

1. *Jeodezikler.* $\gamma(t) = (-1 + t, 0)$ jeodeziği $p$'den $q$'ya doğru ilerler. $1$ anında durur.
2. *Uzaklık.* $(-\frac1k, 0)$ noktaları $d$ için bir Cauchy dizisi oluşturur. Bu dizinin $M$'de limiti yoktur.
3. *Kompakt kümeler.* $\{x \in M : |x| \le 1\}$ kümesi $M$'de kapalıdır ve sınırlıdır. Kompakt değildir.

Her durumda zararı eksik nokta verir. Ama genel bir manifoldun çevresinde daha büyük bir uzay yoktur, dolayısıyla $M$'nin kendisi üzerinde koşullara ihtiyacımız vardır. Kısım 6.3 bu üç koşulun denk olduğunu gösterir.

Koşullar en kısa yollar için yeterlidir, ama gerekli değildir. Düzlemin bir açık diskinde herhangi iki nokta arasındaki doğru parçası bir en kısa eğridir. Oysa disk aynı üç kusuru taşır.

::: check chk:hori-opening
1. $M = \mathbb{R}^2 \setminus \{0\}$'ın hangi nokta ikilileri arasında hiçbir en kısa eğri yoktur?
2. $\mathbb{R}^3$'ten orijini çıkarın ve $p = -q \ne 0$ olsun. Bir en kısa eğri var mıdır? $d(p, q)$ nedir?
3. Düzlemden $|x| \le 1$ kapalı diskini çıkarın. Her nokta ikilisi için bir en kısa eğri var mıdır?
:::
