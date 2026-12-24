---
title: Slepian eşitsizliği
source: content/P8-high-dimensional-probability/08-gaussian-comparison/03-gcp-slepian.md
source_hash: "e67cdf5a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki rastgele maksimumun en güçlü karşılaştırması, dağılımlarının karşılaştırılmasıdır. $\infty$ değerini de alabilen $U$ ve $V$ rastgele değişkenleri için, şu koşul sağlanıyorsa $U$ *dağılımca $V$'nin altındadır* deriz:
$$ \mathbb{P}(U > \tau) \le \mathbb{P}(V > \tau) \qquad \text{her sayı için: } \tau \in \mathbb{R} . $$ {#eq:gcp-below}
Her iki beklenen değer de varsa $\mathbb{E} U \le \mathbb{E} V$ olur. Gerçekten $\mathbb{E} U^+ = \int_0^\infty \mathbb{P}(U > \tau) \, d\tau$ olur (@prop:fub-layer-cake) ve $\mathbb{E} U^- = \int_0^\infty \mathbb{P}(U < -\tau) \, d\tau$ en az $\mathbb{E} V^-$ kadardır.

::: theorem thm:gcp-slepian (Slepian eşitsizliği) {lean="none: not in Mathlib"}
$X$ ve $Y$, $\mathbb{R}^n$ içinde merkezlenmiş Gauss vektörleri olsun; bütün $i$ için $\mathbb{E} X_i^2 = \mathbb{E} Y_i^2$ olsun ve şu sağlansın:
$$ \lVert X_i - X_j \rVert_{L^2} \le \lVert Y_i - Y_j \rVert_{L^2} \qquad \text{her ikili için: } i, j . $$ {#eq:gcp-increments}
O zaman bütün $\tau_1, \ldots, \tau_n$ gerçek sayıları için şu geçerlidir:
$$ \mathbb{P}( X_i \le \tau_i \text{, her indis için: } i ) \ge \mathbb{P}( Y_i \le \tau_i \text{, her indis için: } i ) . $$ {#eq:gcp-slepian}
Özel olarak $\max_i X_i$ dağılımca $\max_i Y_i$'nin altındadır ve $\mathbb{E} \max_i X_i \le \mathbb{E} \max_i Y_i$ olur.
:::

Bu sonuca **Slepian eşitsizliği** (Slepian's inequality) denir. Varsayımın ikinci bir biçimi vardır. $\lVert X_i - X_j \rVert_{L^2}^2 = \mathbb{E} X_i^2 + \mathbb{E} X_j^2 - 2 \, \mathbb{E} X_i X_j$ olduğundan, eşit varyanslar için @eq:gcp-increments eşitsizliği, bütün $i$ ve $j$ için $\mathbb{E} X_i X_j \ge \mathbb{E} Y_i Y_j$ olduğunu söyler. $X_i$ değişkenleri $Y_i$ değişkenlerine göre daha çok bir arada durur, bu yüzden maksimumları daha küçüktür.

::: proof
İddia yalnızca $X$ ve $Y$'nin dağılımlarına bağlıdır, bu yüzden $X$ ve $Y$'yi bağımsız alabiliriz. $\chi : \mathbb{R} \to [0, 1]$ iki kez sürekli türevlenebilir ve artmayan bir fonksiyon olsun; $(-\infty, 0]$ üzerinde $\chi = 1$ ve $[1, \infty)$ üzerinde $\chi = 0$ olsun. Bir örnek, $[0, 1]$ üzerinde $\chi(s) = 1 - 10 s^3 + 15 s^4 - 6 s^5$ fonksiyonudur. $k \ge 1$ için $\chi_i(s) = \chi(k(s - \tau_i))$ koyalım ve $f$'yi şöyle tanımlayalım:
$$ f(x) = \prod_{i=1}^n \chi_i(x_i) . $$
Bu fonksiyon ile $1$ ve $2$ mertebeli türevleri sınırlıdır. $i \ne j$ için şu geçerlidir:
$$ \partial_i \partial_j f(x) = \chi_i'(x_i) \, \chi_j'(x_j) \prod_{l \ne i, j} \chi_l(x_l) \ge 0 , $$
çünkü bu, en çok $0$ olan iki sayı ile en az $0$ olan sayıların çarpımıdır. @eq:gcp-interpolation formülünde $i = j$ olan terimler, varyanslar eşit olduğundan $0$'dır ve öbür terimler en az $0$'dır. Böylece $\phi' \ge 0$ ve $\mathbb{E} f(X) \ge \mathbb{E} f(Y)$ olur.

$k \to \infty$ olsun. O zaman $\chi(k(s - \tau_i))$, $s \le \tau_i$ için $1$'e, $s > \tau_i$ için $0$'a yakınsar. Böylece $f$, $\{ x : x_i \le \tau_i \text{ bütün } i \text{ için} \}$ kümesinin gösterge fonksiyonuna yakınsar ve baskın yakınsaklık @eq:gcp-slepian eşitsizliğini verir. Bütün $i$ için $\tau_i = \tau$ alınırsa bu, iki maksimum için @eq:gcp-below eşitsizliğidir. Beklenen değerleri vardır, çünkü $\lvert \max_i X_i \rvert \le \sum_i \lvert X_i \rvert$ olur.
:::

::: corollary cor:gcp-slepian-process (Süreçler) {lean="none: it rests on Slepian's inequality"}
$(X_t)_{t \in T}$ ve $(Y_t)_{t \in T}$, $\mathbb{E} X_t^2 = \mathbb{E} Y_t^2$ ve $d_X \le d_Y$ koşullarını sağlayan merkezlenmiş Gauss süreçleri olsun ve $T$'nin $d_Y$ için yoğun olan sayılabilir bir alt kümesi bulunsun. O zaman $\sup_T X_t$ dağılımca $\sup_T Y_t$'nin altındadır.
:::

::: proof
$T_0$ sayılabilir ve $d_Y$ için yoğun olsun. O zaman $d_X$ için de yoğundur ve her iki supremum da $T_0$ üzerinden alınan supremumdur (@prop:gcp-suprema). $F_1 \subseteq F_2 \subseteq \cdots$, birleşimi $T_0$ olan sonlu kümeler olsun. $\{ \max_{F_k} X > \tau \}$ olayları artarak $\{ \sup_{T_0} X > \tau \}$ olayına gider ve aynısı $Y$ için de geçerlidir. @thm:gcp-slepian teoremini $F_k$'ye uygulayalım ve $k \to \infty$ alalım.
:::

::: example ex:gcp-correlation (Ortak bir korelasyon)
$(X_1, \ldots, X_n)$, koordinatlarının varyansı $1$ ve her ikilinin korelasyonu $\rho$ olan merkezlenmiş bir Gauss vektörü olsun, $0 \le \rho \le 1$. Bu vektörün dağılımı şunun dağılımıdır:
$$ \sqrt\rho \, g_0 + \sqrt{1 - \rho} \; g_i , \qquad i = 1, \ldots, n , $$ {#eq:gcp-common}
burada $g_0, \ldots, g_n$ bağımsız standart Gauss değişkenleridir. Ortak terimin beklenen değeri $0$'dır, bu yüzden $\mathbb{E} \max_i X_i = \sqrt{1 - \rho} \; \mathbb{E} \max_i g_i$ olur. $n = 10$ ve $\rho = 0$, $\frac12$, $\frac9{10}$ için bu değer sırasıyla $1.539$, $1.088$ ve $0.487$'dir. Slepian eşitsizliği gereğince dağılımlar da @fig:gcp-slepian içindeki gibi sıralıdır.
:::

::: figure fig:gcp-slepian {fig=p8-gcp-slepian width=0.85}
Ortak korelasyonu $\rho$ olan on standart Gauss değişkeni için $\tau \mapsto \mathbb{P}(\max_i X_i \le \tau)$ fonksiyonları. Düz eğri $\rho = 0$, kesikli eğri $\rho = \frac12$ ve noktalı eğri $\rho = \frac9{10}$ içindir. Bir başkasının üstünde olan eğri, dağılımca daha küçük bir maksimuma aittir.
:::

İspatta $i = j$ olan terimler yalnızca varyanslar eşit olduğu için yok olur. $\partial_i^2 f$ fonksiyonunun belirli bir işareti yoktur ve teorem bu varsayım olmadan yanlıştır (@exr:gcp-variances).

::: pitfall pit:gcp-absolute (Mutlak değerler)
Slepian eşitsizliği $\max_i \lvert X_i \rvert$ ile $\max_i \lvert Y_i \rvert$ değerlerini karşılaştırmaz. $X_1 = g_1 = - X_2$ olsun, $Y_1 = g_1$ ve $Y_2 = g_2$ olsun. $X$'in korelasyonu $-1$'dir, bu yüzden $\max(Y_1, Y_2)$ dağılımca $\max(X_1, X_2) = \lvert g_1 \rvert$'in altındadır. Ama $\max(\lvert X_1 \rvert, \lvert X_2 \rvert) = \lvert g_1 \rvert$, $\max(\lvert Y_1 \rvert, \lvert Y_2 \rvert)$'den küçüktür.
:::

::: check chk:gcp-slepian
1. $Y_1, \ldots, Y_n$ bağımsız standart Gauss değişkenleri olsun; $X$ de bütün $i$ ve $j$ için $\mathbb{E} X_i^2 = 1$ ve $\mathbb{E} X_i X_j \ge 0$ koşullarını sağlayan merkezlenmiş bir Gauss vektörü olsun. $\mathbb{P}(\max_i X_i \le \tau)$ için $\Phi(\tau) = \mathbb{P}(Y_1 \le \tau)$ cinsinden bir alt sınır bulun.
2. $X$ ve $Y$'nin bütün uzaklıkları aynıysa @thm:gcp-slepian ne söyler?
:::
