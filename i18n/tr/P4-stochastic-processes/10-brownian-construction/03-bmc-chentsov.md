---
title: "Kolmogorov-Chentsov teoremi"
source: content/P4-stochastic-processes/10-brownian-construction/03-bmc-chentsov.md
source_hash: "8f546ec1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir süreci dyadik anlarda bildiğimizi varsayın. Oradaki yolu düzgün sürekliyse bütün anlar üzerinde sürekli bir yola genişler. Dolayısıyla soru, dyadik ızgaralardaki adımların, bütün ızgaralar için birden, yeterince hızlı küçülüp küçülmediğidir. Buna artımların momentleri üzerindeki bir sınır karar verir.

N3'ten anımsayın: bir $A \subseteq \mathbb{R}$ kümesi üzerindeki bir $f$ fonksiyonu, $\lvert f(t) - f(s) \rvert \le L \lvert t - s \rvert^\gamma$ eşitsizliğini bütün $s, t \in A$ için sağlayan bir $L$ varsa $\gamma > 0$ mertebesinden Hölder süreklidir. Sınırlı bir küme üzerinde daha büyük bir $\gamma$ daha güçlü bir istektir. N3, $\gamma \le 1$ alır. Biz $\gamma > 1$'e de izin veririz, ama o zaman bir aralık üzerinde bu özellik yalnızca sabit fonksiyonlarda vardır.

::: theorem thm:bmc-kolmogorov-chentsov (Kolmogorov-Chentsov teoremi) {lean="none: Mathlib has the moment condition IsKolmogorovProcess but not the Kolmogorov-Chentsov theorem"}
$(X_t)_{t \ge 0}$ gerçek bir süreç olsun. Öyle $\alpha, \beta > 0$ ve her $T > 0$ için öyle bir $C_T$ sabiti olduğunu varsayın ki
$$ \mathbb{E} \lvert X_t - X_s \rvert^\alpha \le C_T \lvert t - s \rvert^{1 + \beta} \qquad \text{şu değerlerin her biri için: } s, t \in [0, T] . $$ {#eq:bmc-moment}
O zaman $X$'in öyle bir $\tilde X$ modifikasyonu vardır ki $\tilde X$'in her yolu süreklidir ve her $\gamma \in (0, \beta/\alpha)$ ve her $T > 0$ için her yolu $[0, T]$ üzerinde $\gamma$ mertebesinden Hölder süreklidir.
:::

Buna **Kolmogorov-Chentsov teoremi** (Kolmogorov-Chentsov theorem) denir. $L$ Hölder sabiti yola, $\gamma$'ya ve $T$'ye bağlıdır.

Üssün iki parçası vardır. $[0, 1]$'de uzunluğu $2^{-n}$ olan $2^n$ adım vardır ve bunların en büyüğünü hepsinin toplamı denetler. $1 + \beta$'daki $1$, bu adım sayısının bedelini öder; $\beta$ ise pürüzsüzlük için geriye kalandır.

@fig:bmc-dyadic içindeki resim ispatın fikrini gösterir. İki dyadik $s < t$ anını karşılaştırmak için, komşu oldukları ölçekte başlayın ve daha ince ölçeklere inin. Her ölçek, iki yanın her birine en çok bir adım ekler.

::: figure fig:bmc-dyadic {fig=p4-bmc-dyadic width=1.0}
$s = \frac{15}{64}$ ve $t = \frac{21}{64}$ dyadik anları arasındaki zincir. Her satır, inceliği $2^{-n}$ olan bir $D_n$ ızgarasıdır. İki zincir $D_3$'ün $s_3 = \frac18$ ve $t_3 = \frac14$ komşularında başlar ve $6$ düzeyinde $s$ ve $t$'ye ulaşır. İki satır arasında bir zincir ya yerinde kalır ya da daha ince ızgaranın bir adımı kadar ilerler.
:::

::: proof
$D_n = \{k 2^{-n} : k = 0, 1, 2, \ldots\}$ ve $D = \bigcup_n D_n$ olsun. Bir $N \ge 1$ doğal sayısını sabitleyin ve
$$ M_n = \max_{0 \le k < N 2^n} \big\lvert X_{(k+1) 2^{-n}} - X_{k 2^{-n}} \big\rvert $$
$D_n$ ızgarasının $[0, N]$'deki en büyük adımı olsun.

*Adım 1: adımlar küçülür.* Negatif olmayan sayıların maksimumu en çok toplamları kadardır. Dolayısıyla $T = N$ ile @eq:bmc-moment gereğince
$$ \mathbb{E}[M_n^\alpha] \le \sum_{k < N 2^n} \mathbb{E} \big\lvert X_{(k+1) 2^{-n}} - X_{k 2^{-n}} \big\rvert^\alpha \le N 2^n \, C_N \, 2^{-n(1 + \beta)} = N C_N 2^{-n \beta} . $$ {#eq:bmc-max-step}
$0 < \gamma < \beta/\alpha$ olsun. Monoton yakınsaklık gereğince $\mathbb{E} \sum_n (2^{n \gamma} M_n)^\alpha \le N C_N \sum_n 2^{-n(\beta - \alpha \gamma)} < \infty$'dur. Dolayısıyla toplam hemen hemen kesin olarak sonludur ve o zaman
$$ K = \sup_n 2^{n \gamma} M_n < \infty \quad \text{hemen hemen kesin olarak} . $$ {#eq:bmc-steps}

*Adım 2: zincirleme.* $K(\omega) < \infty$ olsun ve $s < t$, $D \cap [0, N]$'nin $t - s < 1$ olan noktaları olsun. $2^{-(m+1)} \le t - s < 2^{-m}$ olan bir $m \ge 0$ seçin. $n \ge m$ için $s_n$, $D_n$'nin $s_n \le s$ olan en büyük noktası olsun ve $t_n$'yi aynı biçimde tanımlayın. O zaman $t - s < 2^{-m}$ olduğundan $s_m$ ve $t_m$ ya eşittir ya da $D_m$'de komşudur. $s_{n+1} - s_n$ farkı $0$ ya da $2^{-(n+1)}$'dir, dolayısıyla $\lvert X_{s_{n+1}} - X_{s_n} \rvert \le M_{n+1}$'dir ve aynısı $t$ için de geçerlidir. $s, t \in D$ olduğundan bütün büyük $n$'ler için $s_n = s$ ve $t_n = t$'dir. $s$'den $s_m$'ye, $t_m$'ye ve $t$'ye giden zincir boyunca üçgen eşitsizliği şunu verir:
$$ \lvert X_t - X_s \rvert \le M_m + 2 \sum_{n > m} M_n \le 2 K \sum_{n \ge m} 2^{-n \gamma} = \frac{2K}{1 - 2^{-\gamma}} \, 2^{-m \gamma} \le \frac{2^{1 + \gamma} K}{1 - 2^{-\gamma}} \, (t - s)^\gamma . $$ {#eq:bmc-chain}
Son adımda $2^{-m} \le 2 (t - s)$'dir. $t - s \ge 1$ ise $[s, t]$'yi $s + \frac12, s + 1, \ldots$ noktalarında en çok $2N$ parçaya bölün ve parçaların sınırlarını toplayın. Dolayısıyla $X$, $D \cap [0, N]$ üzerinde $\gamma$ mertebesinden Hölder süreklidir.

*Adım 3: modifikasyon.* $\Omega_0$, her $N \ge 1$ doğal sayısı ve her rasyonel $\gamma \in (0, \beta/\alpha)$ için $\lvert X_t - X_s \rvert / \lvert t - s \rvert^\gamma$ oranlarının $D \cap [0, N]$'deki $s \ne t$ ikilileri üzerinde sınırlı olduğu bütün $\omega$'ların kümesi olsun. Bunlar, sayılabilir sayıda değişken üzerine sayılabilir sayıda koşuldur. Dolayısıyla $\Omega_0$ bir olaydır ve ilk iki adım gereğince $\mathbb{P}(\Omega_0) = 1$'dir.

$\omega \in \Omega_0$ için $D \cap [0, N]$ üzerindeki yol her $N$ için düzgün süreklidir. Dolayısıyla @thm:cmpl-extension gereğince $[0, \infty)$'a biricik bir sürekli $t \mapsto \tilde X_t(\omega)$ genişlemesi vardır. $\omega \notin \Omega_0$ için bütün $t$'lerde $\tilde X_t(\omega) = 0$ olsun. Oranlar üzerindeki sınırlar limite geçer ve $[0, N]$ üzerinde bir mertebe için bir sınır, daha küçük her mertebe için bir sınır verir. Dolayısıyla $\tilde X$'in her yolu iddia edilen özelliklere sahiptir. $\tau_n(t)$, $D_n$'nin $[0, t]$'deki en büyük noktası olsun. O zaman $\tilde X_t = \lim_n X_{\tau_n(t)} \mathbf{1}_{\Omega_0}$, rastgele değişkenlerin bir limitidir, dolayısıyla $\tilde X_t$ bir rastgele değişkendir.

*Adım 4: bu bir modifikasyondur.* $t$'yi sabitleyin. Markov eşitsizliği ve @eq:bmc-moment gereğince, $\varepsilon > 0$ ve $T \ge t$ için
$$ \mathbb{P}\big(\lvert X_{\tau_n(t)} - X_t \rvert > \varepsilon\big) \le \varepsilon^{-\alpha} \, C_T \, 2^{-n (1 + \beta)} \to 0 . $$
Dolayısıyla olasılıkta $X_{\tau_n(t)} \to X_t$ ve hemen hemen kesin olarak $X_{\tau_n(t)} \to \tilde X_t$'dir. Olasılıkta limitler, sıfır ölçülü küme farkıyla, biriciktir; demek ki hemen hemen kesin olarak $\tilde X_t = X_t$'dir.
:::

İspat, $X_t$'yi $t$'ye bağlı olan sıfır ölçülü bir küme üzerinde değiştirir. Buna izin vardır, çünkü Adım 4 sabit tutulan tek bir anı ele alır. Bu aynı zamanda hangi değerlerin önemli olduğunu gösterir: $\tilde X$, $X$'e yalnızca dyadik anlardaki değerleriyle bağlıdır.

::: example ex:bmc-poisson-fails (1 üssü yetmez)
$N$, hızı $1$ olan bir Poisson süreci olsun. $\lvert t - s \rvert \le 1$ ve her $\alpha > 0$ için, $c_\alpha = \sum_{k \ge 1} k^\alpha / k!$ olmak üzere, $\mathbb{E} \lvert N_t - N_s \rvert^\alpha \le c_\alpha \lvert t - s \rvert$'dir, çünkü $h \le 1$ ve $k \ge 1$ için $\mathbb{P}(N_h = k) \le h^k / k! \le h / k!$'dir. $\lvert t - s \rvert > 1$ için sol taraf $[0, T]$ üzerinde sınırlıdır. Dolayısıyla @eq:bmc-moment her $\alpha$ için $\beta = 0$ ile geçerlidir. Ama $N$'nin hiçbir modifikasyonunun yolları sürekli değildir. Sürekli bir modifikasyon @prop:bmc-indistinguishable gereğince $N$'den ayırt edilemez olurdu, oysa $N$'nin yolları sıçrar. Dolayısıyla $\beta > 0$ koşulu atılamaz.
:::

::: remark rem:bmc-metric (Başka durum uzayları)
İspat yalnızca üçgen eşitsizliğini ve $\mathbb{R}$'nin tamlığını kullanır. Değerleri tam ve ayrılabilir bir $(S, \rho)$ metrik uzayında olan süreçler için, $\lvert X_t - X_s \rvert$'nin yerine $\rho(X_s, X_t)$ konarak, sözcüğü sözcüğüne işler. $\Omega_0$'ın dışında değer olarak $S$'nin sabit tutulan bir noktasını alın.
:::

::: check chk:bmc-chentsov
1. Bir süreç $[0, \infty)$ üzerinde $\mathbb{E} \lvert X_t - X_s \rvert^6 \le 5 \lvert t - s \rvert^2$ koşulunu sağlıyor. Teorem hangi mertebeler için Hölder sürekli yollar verir?
2. İspat $\beta > 0$'ı nerede, $\gamma < \beta/\alpha$'yı nerede kullanır?
3. @fig:bmc-dyadic içindeki zincir, $3$ ve $6$ düzeyleri arasında $s$'nin yanında hangi adımları, $t$'nin yanında hangi adımları kullanır?
:::
