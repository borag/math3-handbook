---
title: Birkaç aralık birden
source: content/P2-statistics/05-interval-estimation/08-cint-simultaneous.md
source_hash: "44e68de3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çalışma nadiren tek bir aralık bildirir. Ayşe üç pil markasını ikişer ikişer karşılaştırabilir, bir anket yirmi bölgenin her biri için bir oran verebilir, bir modelin de birkaç parametresi olabilir. @ex:cint-hundred, birçok $\%95$'lik aralık arasında bazılarının ıskaladığını gösterdi. Bu kısım birlikte doğru olan aralıklar verir.

$\theta_1, \ldots, \theta_k$ parametreler olsun ve $C_1, \ldots, C_k$ aynı veriden hesaplanan kümeler olsun. Bütün kümelerin aynı anda kendi parametrelerini kapsama olasılığına ailenin **eşzamanlı kapsama** (simultaneous coverage) olasılığı denir:
$$ P_\theta(\theta_1 \in C_1, \ldots, \theta_k \in C_k) , $$
Bu olasılık her $\theta$ için en az $1 - \alpha$ ise ailenin eşzamanlı düzeyi $1 - \alpha$'dır. Her kümenin düzeyi 0.95 ise ve kümeler bağımsızsa eşzamanlı kapsama $0.95^k$ olur: $k = 3$ için 0.86, $k = 20$ için 0.36.

::: proposition prop:cint-bonferroni (Bonferroni aralıkları)
Her $C_j$, $\theta_j$ için $1 - \frac{\alpha}{k}$ düzeyinde bir güven kümesi ise, kümeler arasındaki bağımlılık ne olursa olsun, ailenin eşzamanlı düzeyi $1 - \alpha$'dır.
:::

::: proof
Kümelerden en az biri ıskaladığında aile başarısız olur. Birleşim sınırı (@thm:union-bound) gereğince şu geçerlidir:
$$ P_\theta\Bigl(\bigcup_{j=1}^k \{\theta_j \notin C_j\}\Bigr) \le \sum_{j=1}^k P_\theta(\theta_j \notin C_j) \le k \cdot \frac\alpha k = \alpha . $$
:::

::: lean prop:cint-bonferroni
:::

S22 bu kuralı çok sayıda test için bir düzeltme olarak tanıttı. Bedeli genişliktir. $k = 3$ normal aralık için $z_{\alpha/2}$ noktası 1.96'dan $z_{0.0083} = 2.39$'a, $k = 20$ için $z_{0.00125} = 3.02$'ye çıkar. Iskalamalar nadiren birlikte olduğunda sınır kesine yakındır. Aşağıdaki bantta olduğu gibi kümeler güçlü biçimde bağımlıysa daha iyi aileler vardır.

## Bir dağılım fonksiyonu için bant

$F$ için bir bant, her $x$ için bir aralıktan oluşan bir ailedir ve bu aralıkların sayısı sonsuzdur. Bonferroni kuralı burada işe yaramaz. Dvoretzky, Kiefer ve Wolfowitz eşitsizliği (@thm:desc-dkw) bandı hemen verir: $\varepsilon = \sqrt{\frac{\ln(2/\alpha)}{2n}}$ ile
$$ P\bigl( F_n(x) - \varepsilon \le F(x) \le F_n(x) + \varepsilon \text{ şu değerlerin her biri için: } x \bigr) \ge 1 - \alpha . $$
Yani $F_n \pm \varepsilon$ bandı, bütün $F$ fonksiyonu için $1 - \alpha$ eşzamanlı düzeyine sahiptir. $n = 100$ ve $\alpha = 0.05$ için $\varepsilon = 0.136$ olur. $\frac12$ yakınındaki tek bir $F(x)$ değeri için noktasal Wald aralığının yarı genişliği yaklaşık $1.96 \cdot 0.05 = 0.098$'dir. Bant yalnızca $\%40$ daha geniştir ve bütün $x$ değerlerini aynı anda kapsar.

## İki parametre için bir bölge

Normal bir örneklemde $\mu$ ve $\sigma$ için aralıklar aynı veriyi kullanır, bu yüzden iki önerme bağımsız değildir. $(\mu, \sigma)$ için ortak bir güven bölgesi, $\bar X_n$ ile $S_n^2$'nin bağımsızlığından (@thm:sdist-normal-sample) yararlanabilir.

::: example ex:cint-region (Uyku verisi için bir bölge)
$c = \sqrt{0.95} = 0.9747$ ve $a = 1 - c = 0.0253$ olsun. Şu koşulları sağlayan $(\mu, \sigma)$ çiftlerinin $R$ kümesini ele alın:
$$ \frac{(n-1) S_n^2}{\chi^2_{n-1, a/2}} \le \sigma^2 \le \frac{(n-1) S_n^2}{\chi^2_{n-1, 1-a/2}} \quad \text{ve} \quad \lvert \bar X_n - \mu \rvert \le z_{a/2} \frac{\sigma}{\sqrt n} . $$
İlk koşul, $S_n^2$ ile ilgili ve olasılığı $c$ olan bir olaydır. İkinci koşul, $\bar X_n$ ile ilgili ve olasılığı $c$ olan bir olaydır, çünkü orada $\sigma$ gerçek değerdir. İkisi bağımsızdır, bu yüzden kesin olarak $P(R \ni (\mu, \sigma)) = c^2 = 0.95$'tir.

Uyku farkları için $z_{a/2} = 2.236$ olur ve ilk koşul $0.805 \le \sigma \le 2.472$ verir. Her $\sigma$ için ikinci koşul $\mu \in 1.58 \pm 0.707\sigma$ verir. Böylece $R$ bir yamuktur: $\sigma = 0.805$ iken $\mu$, 1.01 ile 2.15 arasında; $\sigma = 2.472$ iken $-0.17$ ile 3.33 arasında değişir (@fig:cint-region).

Bonferroni kuralı başka bir bölge verir: $\mu$ için $\%97.5$'lik $t$ aralığı $[0.54, 2.62]$ ve $\sigma$ için $\%97.5$'lik aralık $[0.805, 2.477]$. Bu, eşzamanlı düzeyi en az 0.95 olan bir dikdörtgendir.
:::

::: figure fig:cint-region {fig=p2-cint-region width=1}
Uyku farklarından elde edilen $(\mu, \sigma)$ için iki $\%95$'lik güven bölgesi. Yamuk (vurgu rengi), @ex:cint-region içindeki kesin bölgedir: küçük $\sigma$ değerleri dar bir $\mu$ aralığıyla birlikte gider. Dikdörtgen (kesikli), iki $\%97.5$'lik aralığın çarpımıdır ve Bonferroni kuralına göre düzeyi en az 0.95'tir. Nokta, $(1.58, 1.23)$ kestirimini gösterir.
:::

Yamuk, dikdörtgenin gizlediğini gösterir: veri, 1.58'den uzak bir ortalamaya ancak büyük bir $\sigma$ ile birlikte izin verir. Bölüm 6 bu tür bölgeleri testlerden kurar ve testlerle güven kümelerinin ikiliği, birinden diğerine geçişi olağan bir adım hâline getirir.

::: pitfall pit:cint-selected (Baktıktan sonra seçilen aralıklar)
Bir çalışma yirmi aralık hesaplayıp yalnızca sıfırdan en uzak olanı bildirirse, belirttiği düzey yanlıştır. Bildirilen aralık uç değerde olduğu için seçilmiştir ve kapsaması $\%95$'ten çok daha azdır. Bonferroni kuralı bu duruma karşı ancak $k$, yalnızca rapordakileri değil hesaplanan her aralığı saydığında koruma sağlar.
:::

::: check chk:cint-simultaneous
1. Bir rapor 12 bağımsız parametre için $\%95$'lik aralıklar veriyor. Hepsinin kendi parametresini kapsama olasılığı kaçtır?
2. Bonferroni kuralıyla 0.95 eşzamanlı düzey için 12 aralığın her birinin düzeyi kaç olmalıdır ve her biri hangi normal noktayı kullanır?
3. $n = 400$ için $\%90$'lık DKW bandının $2\varepsilon$ genişliğini verin.
:::
