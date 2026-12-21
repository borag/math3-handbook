---
title: Brown yollarının simülasyonu
source: content/P3-probability-theory/13-brownian-motion/07-brown-simulation.md
source_hash: "6bf22cb4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:brown-maximum gereğince $2(1 - \Phi(1)) = 0.3173$ olan $\mathbb{P}(\max_{t \le 1} B_t \ge 1)$ değerini kestiriyoruz. Go fonksiyonu `LevyHit`, $10$ tohumuyla $L$ düzeyinde Lévy inşasıyla $100\,000$ yol üretir ve ızgara değerleri $1$'e ulaşan yolları sayar. $n = 2^L$ ızgara adımı sayısı olsun.

| düzey $L$ | $n$ | kestirim | hata | hata $\times \sqrt{n}$ |
| --- | --- | --- | --- | --- |
| $4$ | $16$ | $0.2563$ | $0.0610$ | $0.244$ |
| $6$ | $64$ | $0.2843$ | $0.0330$ | $0.264$ |
| $8$ | $256$ | $0.3018$ | $0.0155$ | $0.248$ |
| $10$ | $1024$ | $0.3093$ | $0.0080$ | $0.256$ |

Her kestirim gerçek değerden küçüktür. Izgara üzerindeki maksimum, $[0, 1]$ üzerindeki maksimumdan büyük olamaz, bu yüzden bir yol iki ızgara zamanı arasında $1$'e ulaşıp gözden kaçabilir. Bu tabloda hata yaklaşık $0.25 / \sqrt{n}$ gibi azalır, yani adım sayısı dört katına çıkınca hata yarıya iner. $0.25$ sabiti deneysel olarak uydurulmuş bir değerdir ve büyük $n$ için sabit yaklaşık $0.28$'e yaklaşır (@exr:brown-grid-max). $100\,000$ yolla rastgele hatanın standart sapması $\sqrt{0.3 \cdot 0.7 / 100\,000} \approx 0.0015$'tir. Bu yüzden $n$ on binlere ulaşana kadar yanlılık baskındır. Yanlılığın mertebesi $n^{-1/2}$'dir, yani bir ızgara artımının büyüklüğündedir. @exr:brown-grid-max bunu ızgara yolları için inceler.

## Üç kesin yöntem

Aşağıdaki yöntemlerin her biri $B$'nin ızgara zamanlarındaki ortak dağılımını kesin olarak üretir. Hatalar yalnızca ızgara zamanları arasında olanlardan gelir.

1. Kümülatif toplamlar. Bağımsız $N(0, h)$ artımları çekin ve toplayın: $B_{kh} = B_{(k-1)h} + \sqrt{h} \, Z_k$. @prop:brown-increments gereğince değerler doğru dağılıma sahiptir. Go fonksiyonu `GridPath` bunu $n$ çekimle yapar.
2. Lévy inşası (@alg:brown-levy). Önce bitiş değerini, sonra orta noktaları düzey düzey çeker. $n = 2^L$ adım için yine $n$ çekim gerekir ve herhangi bir düzeyde durup sonra devam edebilir.
3. Köprü inceltmesi. Bir ızgara üzerindeki bir yol verildiğinde, bir ızgara aralığının içine aşağıdaki koşullu dağılımla bir nokta ekleyin. Bu, yolu yalnızca önemli olduğu yerde inceltir, örneğin yukarıdaki $1$ düzeyinin yakınında.

Üçüncü yöntem, $B_s$'nin $s$ çevresindeki iki zamandaki değerler verildiğindeki dağılımına dayanır.

$u < s < v$ olsun, $\lambda = (s - u)/(v - u)$ alın ve şunu tanımlayın:
$$ Y = B_s - B_u - \lambda (B_v - B_u) . $$
O zaman $Y$, ayrık zaman aralıklarını içerdikleri için $r \le u$ olan her $B_r$ ile ve $r \ge v$ olan her $B_r - B_v$ artımıyla korelasyonsuzdur. $B_v - B_u$ ile de korelasyonsuzdur:
$$ \operatorname{Cov}(Y, B_v - B_u) = (s - u) - \lambda (v - u) = 0 . $$
Varyansı $(s - u) - 2\lambda (s - u) + \lambda^2 (v - u) = (s - u)(1 - \lambda)$'dır. @prop:lind-uncorrelated-independent gereğince $Y$, $r \notin (u, v)$ olan bütün $B_r$'lerden bağımsızdır ve
$$ B_s = B_u + \frac{s - u}{v - u} (B_v - B_u) + Y , \qquad Y \sim N\Big(0, \frac{(s - u)(v - s)}{v - u}\Big) . $$ {#eq:brown-bridge}
Yani $(u, v)$ dışındaki yol verildiğinde $B_s$ normaldir. Ortalaması iki değer arasındaki doğru parçası üzerindedir ve varyansı $(s - u)(v - s)/(v - u)$'dır. Lévy'nin orta nokta kuralı, varyansı $(v - u)/4$ olan $s = (u + v)/2$ durumudur.

Go fonksiyonu `Refine`, $[0, 1]$ üzerinde $4$ adımlı bir ızgara yolu alır ve @eq:brown-bridge ile $4$ orta nokta ekler. $4$ tohumuyla $200\,000$ yol üzerinde, $B_{1/8}$ ile $B_{3/8}$'in örneklem kovaryansı $0.1257$, $B_{5/8}$'in örneklem varyansı $0.6270$, $B_{3/8}$ ile $B_1$'in kovaryansı $0.3753$'tür. Kesin değerler $\frac18$, $\frac58$ ve $\frac38$'dir.

$[0, 1]$ üzerindeki $B_s - sB_1$ süreci Brown köprüsüdür: $u = 0$ ve $v = 1$ için @eq:brown-bridge gereğince $B_1$'den bağımsızdır ve varyansı $s(1 - s)$'dir. Bir ızgara aralığının iki uç değeri verildiğinde, yolun arada bir düzeyi geçme olasılığının da kapalı bir formülü vardır [@morters2010, Bölüm 2]. Bununla tablodaki yanlılık yol yol giderilebilir.

::: check chk:brown-simulation
1. $B_0 = 0$ ve $B_1 = 1$ verildiğinde $B_{1/4}$'ün dağılımını bulun.
2. Tabloya göre `LevyHit` yanlılığını $0.001$'in altına indirmek için yaklaşık kaç adım gerekir?
3. Izgara değerlerinin $1$'e ulaşması olayı neden $\{\max_{t \le 1} B_t \ge 1\}$ olayının bir parçasıdır? $\mathbb{P}(B_1 \ge 1)$ için ızgara kestiriminin neden yanlılığı yoktur?
:::
