---
title: Düzgün integrallenebilirlik ve kapalı martingaller
source: content/P3-probability-theory/11-martingale-convergence/04-mconv-ui.md
source_hash: "3c075ed5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yine bir kırmızı ve bir mavi toptan oluşan torbayla başlayalım. İlk çekiliş kırmızı olduktan sonra $M_1 = \frac23$ olur ve $r = 2$, $b = 1$ ile @prop:mconv-polya gereğince limit, ortalaması $\frac23$ olan $\beta_{2,1}(\theta) = 2\theta$ yoğunluğuna sahiptir. Yani $\mathbb{E}[M_\infty \mid M_1] = M_1$: şimdiki değer, limit için en iyi kestirimdir. Aynısı her zaman için geçerlidir, çünkü ilk $n$ çekiliş verildiğinde limit, ortalaması $M_n$ olan $\beta_{R_n, B_n}$ dağılımına sahiptir. @prop:mconv-not-l1 içindeki durdurulmuş yürüyüş bu sınavda başarısız olur, çünkü $X_0 = 0$ iken limiti $1$'dir.

::: definition def:mconv-closed (Kapalı martingal)
$(\mathcal{F}_n)$ filtrasyonuna göre bir $(X_n)$ martingali için şu koşulu sağlayan integrallenebilir bir $X$ varsa $(X_n)$ martingaline **kapalı martingal** (closed martingale) denir:
$$ X_n = \mathbb{E}[X \mid \mathcal{F}_n] \qquad \text{şu değerlerin her biri için: } n . $$
Bu durumda $X$'in $(X_n)$'yi kapattığını söyleriz. Düzgün integrallenebilir bir aile olan martingale **düzgün integrallenebilir martingal** (uniformly integrable martingale) denir.
:::

Kule özelliği (@prop:radn-tower) gereğince, her integrallenebilir $X$ ve her filtrasyon $\mathbb{E}[X \mid \mathcal{F}_n]$ kapalı martingalini verir. Bölüm 9'un açılışındaki dyadik ortalamalar bunlardan biridir. Bir sonraki sonuç, kapalı bir martingalin düzgün integrallenebilir olduğunu söyler.

::: proposition prop:mconv-cexp-ui (Koşullu beklenen değerler düzgün integrallenebilirdir)
$X$ integrallenebilir olsun. O zaman $\mathcal{G}$, $\mathcal{F}$'nin bütün alt σ-cebirleri üzerinde gezinirken, bütün $\mathbb{E}[X \mid \mathcal{G}]$'lerin ailesi düzgün integrallenebilirdir.
:::

::: proof
$Y = \mathbb{E}[X \mid \mathcal{G}]$ olsun. @thm:cexp-properties gereğince $\lvert Y \rvert \le \mathbb{E}[\lvert X \rvert \mid \mathcal{G}]$, dolayısıyla $\mathbb{E}\lvert Y \rvert \le \mathbb{E}\lvert X \rvert$ ve Markov eşitsizliğiyle $\mathbb{P}(\lvert Y \rvert > K) \le \mathbb{E}\lvert X \rvert / K$ olur. $A = \{\lvert Y \rvert > K\}$ olayı $\mathcal{G}$ içindedir, bu yüzden
$$ \mathbb{E}\big[\lvert Y \rvert ; A\big] \le \mathbb{E}\big[\mathbb{E}[\lvert X \rvert \mid \mathcal{G}] ; A\big] = \mathbb{E}\big[\lvert X \rvert ; A\big] . $$
$\varepsilon > 0$ olsun. Tek başına $X$ değişkeni düzgün integrallenebilirdir (@prop:pexp-bounded-lp-ui), dolayısıyla @prop:pexp-ui-forms gereğince $\mathbb{P}(A) < \delta$ olduğunda her zaman $\mathbb{E}[\lvert X \rvert ; A] < \varepsilon$ olacak biçimde bir $\delta > 0$ vardır. $K > \mathbb{E}\lvert X \rvert / \delta$ alın. O zaman her $\mathcal{G}$ için $\mathbb{E}[\lvert Y \rvert ; \lvert Y \rvert > K] < \varepsilon$ olur.
:::

::: theorem thm:mconv-ui (Düzgün integrallenebilir martingaller)
Bir $(X_n)$ martingali için şu ifadeler denktir:

1. $(X_n)$ düzgün integrallenebilirdir;
2. $X_n$ hemen hemen kesin olarak ve $L^1$ içinde yakınsar;
3. $(X_n)$ bir kapalı martingaldir.

Bunlar sağlanıyorsa $X_\infty$ limiti $(X_n)$'yi kapatır.
:::

::: proof
1'den 2'ye. Düzgün integrallenebilir bir aile $L^1$ içinde sınırlıdır (@prop:pexp-ui-forms), dolayısıyla @thm:mconv-doob gereğince hemen hemen kesin olarak $X_n \to X_\infty$ olur. Hemen hemen kesin yakınsama olasılıkta yakınsamayı verir (@thm:pexp-modes) ve Vitali teoremi (@thm:pexp-vitali) $L^1$ içinde yakınsamayı verir.

2'den 3'e. $n$'yi ve $A \in \mathcal{F}_n$'yi sabitleyin. $m > n$ için martingal özelliği $\mathbb{E}[X_m ; A] = \mathbb{E}[X_n ; A]$ verir. Ayrıca $\lvert \mathbb{E}[X_m ; A] - \mathbb{E}[X_\infty ; A] \rvert \le \mathbb{E}\lvert X_m - X_\infty \rvert \to 0$ olur. Böylece her $A \in \mathcal{F}_n$ için $\mathbb{E}[X_\infty ; A] = \mathbb{E}[X_n ; A]$ olur. $X_n$, $\mathcal{F}_n$-ölçülebilir olduğundan $X_n = \mathbb{E}[X_\infty \mid \mathcal{F}_n]$ elde edilir.

3'ten 1'e. Bu, @prop:mconv-cexp-ui önermesidir.
:::

Demek ki torba $L^1$ içinde yakınsar, durdurulmuş yürüyüş ise düzgün integrallenebilir değildir. @sec:mconv-levy-upward kapalı bir martingalin limitini bulur: $X$, $(X_n)$'yi kapatıyorsa $X_\infty = \mathbb{E}[X \mid \mathcal{F}_\infty]$ olur.

## $L^p$ içinde sınırlı martingaller

$p > 1$ için koşulu denetlemek daha kolaydır ve yakınsama daha güçlüdür.

::: proposition prop:mconv-lp ($L^p$ içinde yakınsama)
$p > 1$ olsun ve $(X_n)$, $\sup_n \mathbb{E}\lvert X_n \rvert^p < \infty$ olan bir martingal olsun. O zaman hemen hemen kesin olarak ve $L^p$ içinde $X_n \to X_\infty$ olur ve
$$ \mathbb{E}\Big[\sup_n \lvert X_n \rvert^p\Big] \le \Big(\frac{p}{p - 1}\Big)^p \sup_n \mathbb{E}\lvert X_n \rvert^p . $$
:::

::: proof
Hölder eşitsizliği gereğince martingal $L^1$ içinde sınırlıdır, dolayısıyla @thm:mconv-doob gereğince hemen hemen kesin olarak $X_n \to X_\infty$ olur. $X^* = \sup_n \lvert X_n \rvert$ olsun. @thm:mart-doob-lp gereğince $\mathbb{E}[\max_{k \le n} \lvert X_k \rvert^p] \le (p/(p-1))^p \, \mathbb{E}\lvert X_n \rvert^p$ olur ve monoton yakınsaklık (N6, @thm:mct-monotone) eşitsizliği verir. Şimdi $\lvert X_n - X_\infty \rvert^p \le (2 X^*)^p$ ve sağ taraf integrallenebilirdir, bu yüzden baskın yakınsaklıkla (N6, @thm:mct-dominated) $\mathbb{E}\lvert X_n - X_\infty \rvert^p \to 0$ olur.
:::

$p = 2$ için koşul bir seridir. Karesi integrallenebilir bir martingalin $D_k = X_k - X_{k-1}$ artımları ortogonaldir: $j < k$ için $\mathbb{E}[D_j D_k] = \mathbb{E}\big[D_j \, \mathbb{E}[D_k \mid \mathcal{F}_{k-1}]\big] = 0$. Böylece
$$ \mathbb{E}[X_n^2] = \mathbb{E}[X_0^2] + \sum_{k=1}^n \mathbb{E}[D_k^2] , $$ {#eq:mconv-orthogonal}
ve $(X_n)$, ancak ve ancak $\sum_k \mathbb{E}[D_k^2] < \infty$ ise $L^2$ içinde sınırlıdır. Ortalaması $0$ olan bağımsız $D_k$'ler için bu, Bölüm 4'teki @thm:slaw-variance-series teoremidir, ama şimdi bağımsızlık gerekmez. $X \in L^2$ için dyadik ortalamalar $X_k$, koşullu Jensen eşitsizliğiyle (@thm:cexp-conditional-jensen) $\mathbb{E}[X_k^2] \le \mathbb{E}[X^2]$ sağlar, dolayısıyla $L^2$ içinde yakınsarlar.

## İsteğe bağlı durdurma bir kez daha

Bölüm 10, iki koşul altında $\mathbb{E}[X_\tau] = \mathbb{E}[X_0]$ olduğunu ispatladı ve ikisi de durdurulmuş martingali düzgün integrallenebilir yapar. Bu koşul yeterlidir.

::: proposition prop:mconv-ui-stopping (Düzgün integrallenebilir martingaller için isteğe bağlı durdurma)
$(X_n)$ bir martingal ve $\tau$ bir durma zamanı olsun.

1. Hemen hemen kesin olarak $\tau < \infty$ ise ve $(X_{\tau \wedge n})$ düzgün integrallenebilir ise $X_\tau$ integrallenebilirdir ve $\mathbb{E}[X_\tau] = \mathbb{E}[X_0]$ olur.
2. $(X_n)$ düzgün integrallenebilir ve limiti $X_\infty$ ise ve $\{\tau = \infty\}$ üzerinde $X_\tau = X_\infty$ ise $X_\tau = \mathbb{E}[X_\infty \mid \mathcal{F}_\tau]$ olur.
:::

::: proof
1. Durdurulmuş süreç bir martingaldir (@prop:mart-stopped). @thm:mconv-ui gereğince $L^1$ içinde yakınsar ve $\tau < \infty$ olduğundan limiti $X_\tau$'dur. Böylece $\mathbb{E}[X_\tau] = \lim_n \mathbb{E}[X_{\tau \wedge n}] = \mathbb{E}[X_0]$ olur.
2. $A \in \mathcal{F}_\tau$ ve $n < \infty$ olsun. O zaman $A \cap \{\tau = n\} \in \mathcal{F}_n$ ve @thm:mconv-ui gereğince $X_n = \mathbb{E}[X_\infty \mid \mathcal{F}_n]$ olduğundan
$$ \mathbb{E}\big[X_\tau ; A \cap \{\tau = n\}\big] = \mathbb{E}\big[X_\infty ; A \cap \{\tau = n\}\big] . $$
$A = \{X_\tau > 0\}$ ve sonra $A = \{X_\tau \le 0\}$ alınırsa $n$ üzerinden toplam $\mathbb{E}\lvert X_\tau \rvert \le \mathbb{E}\lvert X_\infty \rvert$ verir. Yani $X_\tau$ integrallenebilirdir ve $n \le \infty$ üzerinden toplam $\mathbb{E}[X_\tau ; A] = \mathbb{E}[X_\infty ; A]$ verir. $X_\tau$, $\mathcal{F}_\tau$-ölçülebilir olduğundan bu, iddianın ta kendisidir.
:::

Torba için $\tau$, $M_n \ge \frac34$ olan ilk zaman olsun; böyle bir zaman yoksa $\tau = \infty$ olsun. 2. madde $\mathbb{E}[M_{\tau}] = \mathbb{E}[M_\infty] = \frac12$ verir ve $\{\tau = \infty\}$ üzerinde $M_\tau = M_\infty$ olur. $\{\tau < \infty\}$ üzerinde $M_\tau \ge \frac34$ olduğundan bu, $\mathbb{P}(\tau < \infty)$ için bir sınır verir (@exr:mconv-urn-hit).

::: check chk:mconv-ui
1. Her biri $\frac12$ olasılıkla $0$ ya da $2$ değerini alan bağımsız aynı dağılımlı $\xi_k$'ler için $X_n = \prod_{k \le n} \xi_k$ martingali düzgün integrallenebilir midir? Kapalı mıdır?
2. Sınırlı her martingal neden $L^1$ içinde yakınsar?
3. $1$'de durdurulmuş yürüyüş için @thm:mconv-ui içindeki üç ifadeden hangileri geçerlidir?
:::
