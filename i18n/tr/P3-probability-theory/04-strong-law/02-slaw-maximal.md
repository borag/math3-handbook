---
title: Kolmogorov maksimal eşitsizliği
source: content/P3-probability-theory/04-strong-law/02-slaw-maximal.md
source_hash: "a964778f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Chebyshev eşitsizliği tek bir kısmi toplamı sınırlar: $S_n$'nin ortalaması $0$ ise $\mathbb{P}(|S_n| \ge \lambda) \le \operatorname{Var}(S_n) / \lambda^2$. Bağımsız terimler için aynı sınır $|S_1|, \ldots, |S_n|$ içindeki en büyük değer için de geçerlidir. Bu bölümün bütün teoremleri ona dayanır. Önce üç hilesiz işaretin yollarını sayalım.

::: example ex:slaw-maximal-three (Üç işaret)
Üç hilesiz işaret için $S_k = \varepsilon_1 + \cdots + \varepsilon_k$ olsun. Sekiz yolun her birinin olasılığı $\frac18$'dir ve $\operatorname{Var}(S_3) = 3$.

- $\max_{k \le 3} |S_k| \ge 2$ olayı $\varepsilon_1 = \varepsilon_2$ iken gerçekleşir, çünkü o zaman $|S_2| = 2$ olur. $\varepsilon_1 \ne \varepsilon_2$ ise $S_2 = 0$ ve $|S_3| = 1$ olur. Böylece olasılık $\frac12$'dir ve $3 / 2^2 = \frac34$ sınırı sağlanır.
- $\max_{k \le 3} |S_k| \ge 3$ olayı yalnızca üç işareti de aynı olan iki yol için gerçekleşir. Böylece olasılık $\frac14$'dir, sınır ise $\frac13$'dir.

$\lambda = 2$ için maksimum düzeye $\frac12$ olasılıkla ulaşır, oysa $\mathbb{P}(|S_3| \ge 2) = \frac14$'dir. İkisi de $\frac34$ sınırının altındadır. On işaret ve $\lambda = 5$ için program $2^{10}$ yolu sayar ve $\mathbb{P}(\max_{k \le 10} |S_k| \ge 5) = 0.2188$ bulur, sınır ise $10/25 = 0.4$'tür.
:::

## Eşitsizlik

::: theorem thm:slaw-maximal (Kolmogorov maksimal eşitsizliği)
$X_1, \ldots, X_n$ ortalaması $0$ ve sonlu varyansları olan bağımsız rastgele değişkenler olsun ve $S_k = X_1 + \cdots + X_k$ olsun. O zaman her $\lambda > 0$ için
$$ \mathbb{P}\Big( \max_{k \le n} |S_k| \ge \lambda \Big) \le \frac{\operatorname{Var}(S_n)}{\lambda^2} = \frac{1}{\lambda^2} \sum_{k \le n} \operatorname{Var}(X_k) . $$
:::

::: lean thm:slaw-maximal
:::

İspatın fikri, yolu $(-\lambda, \lambda)$ bandından ilk çıktığı $\tau$ anında durdurmaktır. @fig:slaw-maximal içindeki resim bunu gösterir. Bu anda $|S_\tau| \ge \lambda$ olur ve ondan sonra yol, geçmişten bağımsız artışlarla devam eder. Böylece ortalamada $S_n^2$, en az $S_\tau^2$ kadardır.

::: figure fig:slaw-maximal {fig=p3-slaw-maximal width=0.8}
$40$ hilesiz işaret için bir $S_k$ yolu ve $\lambda = 6$ için $[-\lambda, \lambda]$ bandı. $|S_k| \ge \lambda$ olduğu ilk $\tau$ anı işaretlenmiştir. $\{\tau = k\}$ olayı yalnızca ilk $k$ adıma bağlıdır ve $\tau$'dan sonraki adımlar ondan bağımsızdır.
:::

::: proof
$\tau$, $|S_k| \ge \lambda$ olan ilk $k \le n$ olsun. Böyle bir $k$ yoksa $\tau = \infty$ olsun. $A_k = \{\tau = k\} = \{|S_1| < \lambda, \ldots, |S_{k-1}| < \lambda, |S_k| \ge \lambda\}$ olsun. $A_1, \ldots, A_n$ olayları ayrıktır ve birleşimleri $A = \{\max_{k \le n} |S_k| \ge \lambda\}$ olayıdır. Her $A_k$, $\sigma(X_1, \ldots, X_k)$ içindedir.

$k \le n$ için $S_n = S_k + (S_n - S_k)$ yazın. O zaman şu geçerlidir:
$$ S_n^2 \ge S_k^2 + 2 S_k (S_n - S_k) . $$
Bunu $\mathbf{1}_{A_k}$ ile çarpın ve ortalamasını alın. $S_k \mathbf{1}_{A_k}$ değişkeni $X_1, \ldots, X_k$'nın bir fonksiyonudur ve $S_n - S_k$, $X_{k+1}, \ldots, X_n$'nin bir fonksiyonudur. @thm:indep-grouping gereğince bunlar bağımsızdır, dolayısıyla @prop:indep-mean-product gereğince şu geçerlidir:
$$ \mathbb{E}[S_k \mathbf{1}_{A_k} (S_n - S_k)] = \mathbb{E}[S_k \mathbf{1}_{A_k}] \, \mathbb{E}[S_n - S_k] = 0 . $$
Böylece $\mathbb{E}[S_n^2 \mathbf{1}_{A_k}] \ge \mathbb{E}[S_k^2 \mathbf{1}_{A_k}] \ge \lambda^2 \mathbb{P}(A_k)$ olur, çünkü $A_k$ üzerinde $|S_k| \ge \lambda$'dır. $k$ üzerinden toplayın:
$$ \operatorname{Var}(S_n) = \mathbb{E}[S_n^2] \ge \sum_{k \le n} \mathbb{E}[S_n^2 \mathbf{1}_{A_k}] \ge \lambda^2 \sum_{k \le n} \mathbb{P}(A_k) = \lambda^2 \, \mathbb{P}(A) . $$
:::

Bu eşitsizliğe **Kolmogorov maksimal eşitsizliği** (Kolmogorov's maximal inequality) denir. $\tau$ değişkeni, Bölüm 2'deki gibi bir durma zamanıdır: $\{\tau = k\}$ olayı ilk $k$ terimle belirlenir. Bölüm 10 bu tür zamanları inceler ve oradaki Doob eşitsizliği @thm:slaw-maximal teoremini martingallere genişletir.

::: pitfall pit:slaw-maximal-dependent (Maksimal eşitsizlik bağımsızlık ister)
$\varepsilon$ hilesiz bir işaret olsun ve $X_1 = \varepsilon$, $X_2 = -\varepsilon$ alın. İkisinin de ortalaması $0$'dır. O zaman $S_2 = 0$ olur, yani $\operatorname{Var}(S_2) = 0$'dır, ama her sonuç için $|S_1| = 1$'dir. $\mathbb{P}(\max_{k \le 2} |S_k| \ge 1) \le 0$ sınırı sağlanmaz. İspatta $S_2 - S_1 = -\varepsilon$, $S_1$'den bağımsız değildir.
:::

## Bir serinin kuyruğu

Bir seri için eşitsizlik, $m$ yerinden sonraki bütün kısmi toplamların salınımını sınırlar. @thm:slaw-maximal teoremini $X_{m+1}, \ldots, X_n$ değişkenlerine uygulayın:
$$ \mathbb{P}\Big( \max_{m < k \le n} |S_k - S_m| \ge \lambda \Big) \le \frac{1}{\lambda^2} \sum_{m < k \le n} \operatorname{Var}(X_k) . $$

::: example ex:slaw-tail-harmonic (İşaretli harmonik serinin kuyruğu)
$X_k = \varepsilon_k / k$, $m = 100$ ve $n = 10^4$ alın. Varyansların toplamı $\sum_{100 < k \le 10^4} 1/k^2 = 0.00985$'tir. Program, $5$ tohumuyla $10^4$ yol çalıştırır ve $\max_{100 < k \le 10^4} |S_k - S_{100}| \ge \lambda$ olan yolları sayar.

| $\lambda$ | yolların oranı | sınır $0.00985 / \lambda^2$ |
| --- | --- | --- |
| $0.1$ | $0.6158$ | $0.985$ |
| $0.2$ | $0.0874$ | $0.246$ |
| $0.3$ | $0.0040$ | $0.109$ |

Sınır keskin olmaktan çok uzaktır ama bütün $n$ değerleri için aynı anda geçerlidir. $m \to \infty$ iken sınır $0$'a yakınsar ve bu, @sec:slaw-variance-series kısmındaki yakınsaklığı ispatlar.
:::

## İki maksimal eşitsizlik daha

Simetrik terimlerde kısmi toplamların maksimumu, hiçbir moment kullanmadan son toplamla karşılaştırılır. $X$ ile $-X$'in dağılımı aynı ise $X$ rastgele değişkeni simetriktir.

::: proposition prop:slaw-levy-inequality (Lévy eşitsizliği)
$X_1, \ldots, X_n$ bağımsız ve simetrik olsun. O zaman her gerçek $\lambda$ için
$$ \mathbb{P}\Big( \max_{k \le n} S_k \ge \lambda \Big) \le 2 \, \mathbb{P}(S_n \ge \lambda) , \qquad \mathbb{P}\Big( \max_{k \le n} |S_k| \ge \lambda \Big) \le 2 \, \mathbb{P}(|S_n| \ge \lambda) . $$
:::

::: proof
$\tau$, $S_k \ge \lambda$ olan ilk $k \le n$ olsun. $\{\tau = k\} \cap \{S_n - S_k \ge 0\}$ üzerinde $S_n \ge \lambda$ olur. $\{\tau = k\}$ olayı $X_1, \ldots, X_k$'ya bağlıdır, $T = S_n - S_k$ ise diğer terimlere bağlıdır, dolayısıyla bunlar bağımsızdır. $T$ simetriktir, bu yüzden $\mathbb{P}(T \ge 0) = \mathbb{P}(T \le 0)$ olur ve bu ikisinin toplamı en az $1$'dir. Böylece $\mathbb{P}(T \ge 0) \ge \frac12$ olur ve
$$ \mathbb{P}(S_n \ge \lambda) \ge \sum_{k \le n} \mathbb{P}(\tau = k) \, \mathbb{P}(S_n - S_k \ge 0) \ge \frac12 \, \mathbb{P}\Big(\max_{k \le n} S_k \ge \lambda\Big) . $$
İkinci eşitsizlik için $|S_k| \ge \lambda$ olan ilk $k$ değerini ve $S_n - S_k$ toplamının $S_k$ ile aynı işarette ya da $0$ olması olayını kullanın.
:::

::: lean prop:slaw-levy-inequality
:::

::: example ex:slaw-levy-signs (On altı işaret için Lévy eşitsizliği)
$16$ hilesiz işaret için program $2^{16}$ yolu sayar. $\lambda = 2, 4, 6$ için $\mathbb{P}(\max_{k \le 16} S_k \ge \lambda) = 0.6291, 0.3323, 0.1435$ bulur, $2 \, \mathbb{P}(S_{16} \ge \lambda)$ ise $0.8036, 0.4545, 0.2101$'dir. Hilesiz işaretlerde, ispattaki $\tau$ anından sonra yolun yansıtılması, $\lambda \ge 1$ doğal sayıları için $\mathbb{P}(\max_{k \le n} S_k \ge \lambda) = \mathbb{P}(S_n \ge \lambda) + \mathbb{P}(S_n > \lambda)$ verir. Böylece sınır yalnızca $\mathbb{P}(S_n = \lambda)$ terimini kaybeder.
:::

Sonraki lemma aynı olasılığı alttan sınırlar. Varyansı büyük olan sınırlı terimlerde, bir yolun dar bir bantta uzun süre kalması pek olası değildir.

::: lemma lem:slaw-lower-maximal (Alttan maksimal eşitsizlik)
$X_1, \ldots, X_n$ ortalaması $0$ olan bağımsız değişkenler olsun, her $k$ için $|X_k| \le c$ olsun ve $\operatorname{Var}(S_n) > 0$ olsun. O zaman her $\lambda > 0$ için
$$ \mathbb{P}\Big( \max_{k \le n} |S_k| \le \lambda \Big) \le \frac{(\lambda + c)^2}{\operatorname{Var}(S_n)} . $$
Buna denk olarak $\mathbb{P}(\max_{k \le n} |S_k| > \lambda) \ge 1 - (\lambda + c)^2 / \operatorname{Var}(S_n)$ olur.
:::

::: proof
$\tau$, $|S_k| > \lambda$ olan ilk $k \le n$ olsun. Böyle bir $k$ yoksa $\tau = \infty$ olsun ve $T = \min(\tau, n)$ alın. O zaman $S_T = \sum_{k \le n} X_k \mathbf{1}\{\tau \ge k\}$ olur. $\{\tau \ge k\}$ olayı $X_1, \ldots, X_{k-1}$ ile belirlenir, bu yüzden $X_k$ ondan bağımsızdır.

$S_T$'nin karesini alın ve ortalamasını alın. $j < k$ için $X_j \mathbf{1}\{\tau \ge j\} \mathbf{1}\{\tau \ge k\}$ terimi $X_1, \ldots, X_{k-1}$'in bir fonksiyonudur ve $X_k$'nın ortalaması $0$'dır, bu yüzden çapraz terimler yok olur. Böylece şu geçerlidir:
$$ \mathbb{E}[S_T^2] = \sum_{k \le n} \mathbb{E}[X_k^2] \, \mathbb{P}(\tau \ge k) \ge \operatorname{Var}(S_n) \, \mathbb{P}(\tau > n) . $$
$\tau > n$ ise $|S_T| = |S_n| \le \lambda$ olur. $\tau = k \le n$ ise $|S_{k-1}| \le \lambda$ ve $|X_k| \le c$ olur, dolayısıyla $|S_T| \le \lambda + c$ olur. Böylece $\mathbb{E}[S_T^2] \le (\lambda + c)^2$ olur ve $\{\tau > n\}$, lemmadaki olaydır.
:::

::: lean lem:slaw-lower-maximal
:::

::: example ex:slaw-stay-band (Bir bantta kalmak)
Hilesiz işaretlerde $c = 1$ ve $\operatorname{Var}(S_n) = n$ olur, bu yüzden lemma, her $k \le n$ için $|S_k| \le \lambda$ olması olasılığını $(\lambda + 1)^2 / n$ ile sınırlar. Program kesin olasılığı, bantta kalan yollar üzerinde $S_k$'nın dağılımı için bir özyinelemeyle hesaplar.

| $n$ | $\lambda$ | kesin | sınır $(\lambda + 1)^2 / n$ |
| --- | --- | --- | --- |
| $10$ | $2$ | $0.3164$ | $0.9$ |
| $100$ | $2$ | $7.55 \times 10^{-7}$ | $0.09$ |
| $100$ | $5$ | $0.0388$ | $0.36$ |
| $1000$ | $20$ | $0.0775$ | $0.441$ |

Sınır zayıftır ama varyans sonsuza ıraksarken ve bant sabit kalırken $0$'a yakınsar. Üç seri teoreminin gereklilik kısmı buna ihtiyaç duyar.
:::

::: check chk:slaw-maximal
1. Dört hilesiz işaret için $\mathbb{P}(\max_{k \le 4} |S_k| \ge 2)$ değerini hesaplayın ve Kolmogorov sınırıyla karşılaştırın.
2. @thm:slaw-maximal ispatında bağımsızlık nerede, ortalamanın $0$ olması nerede kullanılıyor?
3. Hilesiz işaretler ve $n = 100$ için @lem:slaw-lower-maximal, her $k \le 100$ için $|S_k| \le 4$ olması olasılığına hangi sınırı verir?
:::
