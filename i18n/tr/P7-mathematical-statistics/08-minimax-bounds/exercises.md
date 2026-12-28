---
title: Alıştırmalar
source: content/P7-mathematical-statistics/08-minimax-bounds/exercises.md
source_hash: "ad8cf1ff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mnlb-histogram {level=1}
$\mathbb{R}$'yi uzunluğu $h$ olan hücrelere bölün. Histogram $f(x)$'i, $x$'in hücresindeki veri sayısının $nh$'ye bölümüyle kestirir. $f \in \mathcal{P}(1, L)$ için yanlılığına ve varyansına sınırlar bulun ve hızı bulun. $f$, bir hücrenin sol ucunda türevlenebilir ve orada $f'(x) \ne 0$ ise yanlılığın orada $h$ mertebesinde olduğunu gösterin. Bu, daha pürüzsüz yoğunluklar hakkında ne söyler?
:::

::: exercise exr:mnlb-two-normals {level=1}
$\varphi_v$, $N(0, v)$'nin yoğunluğu olsun ve $c > 1$ olsun. $a \varphi_1 + b \varphi_{c^2}$, $4$. mertebeden bir çekirdek olacak biçimde $a$ ve $b$ sayılarını bulun. $c^2 = 2$ için hangi çekirdeği elde edersiniz?
:::

::: exercise exr:mnlb-uniform-kernel {level=1}
Düzgün çekirdek, yani $[-1, 1]$ üzerinde $\frac12$, ve $N(\mu, \sigma^2)$ dağılımı için en iyi @eq:mnlb-best-bandwidth bant genişliğini bulun.
:::

::: exercise exr:mnlb-die {level=1}
Bir kişi gizlice bir zar atar. $1$'den $5$'e kadar olan sonuçlarda bir soruya doğru cevabı, $6$'da tersini verir. Bu hangi $\varepsilon$ mahremiyet düzeyidir? Bir ankette cevapların $\%40$'ı “evet”tir. Gerçek oranı kestirin. $\frac12$ oranı için böyle kaç cevap $1000$ açık cevaba değer?
:::

::: exercise exr:mnlb-uniform-end {level=2}
Örneklemde $[0, \theta]$ üzerindeki düzgün dağılımdan $n$ bağımsız değer vardır. $\theta = 1$ ve $\theta = 1 + \delta$ için örneklemlerin $d_{TV}$'sini kesin olarak hesaplayın. Bundan, $\theta \in [1, 3]$ üzerindeki en kötü riskin en az $\frac{0.067}{n^2}$ olduğunu çıkarın. Hangi kestiricinin hızı budur?
:::

::: exercise exr:mnlb-derivative {level=2}
$\beta > 1$ olsun. $\mathcal{P}(\beta, L)$ üzerinde $f'(x_0)$ için minimaks riskin en az $c \, n^{-2(\beta - 1)/(2\beta + 1)}$ olduğunu gösterin. Sonra, desteği sınırlı ve mertebesi en az $\beta$ olan, türevi sürekli bir çekirdek için $\hat f_h'(x_0)$'ın yanlılığını ve varyansını ve bu hızı veren bir $h$ bulun.
:::

::: exercise exr:mnlb-many-dimensions {level=2}
$0 < \beta \le 1$ olsun ve $\mathbb{R}^d$ üzerinde $\lvert f(x) - f(y) \rvert \le L \lvert x - y \rvert^\beta$ olan yoğunlukları alın. Bir noktadaki minimaks hızın $n^{-2\beta/(2\beta + d)}$ olduğunu gösterin. $\beta = 1$ ve $d = 10$ için hatanın yarısı, limitte, ne kadar veriye mal olur?
:::

::: exercise exr:mnlb-fano-normal {level=2}
Örneklemde, $\theta \in \mathbb{R}^d$ ve $d \ge 32$ olmak üzere, $N(\theta, \mathbf{1}_d)$'den $n$ bağımsız değer vardır. @lem:mnlb-fano ve @lem:mnlb-varshamov-gilbert ile, Öklid uzaklığının karesi için minimaks riskin, bir $c$ sayısıyla, en az $c \, \frac dn$ olduğunu gösterin.
:::

::: exercise exr:mnlb-assouad-normal {level=2}
Önceki alıştırmayı bütün $d \ge 1$ için @thm:mnlb-assouad ile yapın. Sabiti gerçek minimaks riskle karşılaştırın (@prop:dcsn-mean-minimax).
:::

::: exercise exr:mnlb-finite-variance {level=2}
$0 < \delta < \frac14$ olsun. Ortalamanın $n$ bağımsız veriden elde edilen bir $T$ kestiricisi, ortalaması $\mu$ ve varyansı $\sigma^2$ olan bütün dağılımlar için $P(\lvert T - \mu \rvert \ge t) \le \delta$ koşulunu sağlasın. İki normal dağılımla $t \ge \sigma \sqrt{\ln(\frac{1}{4\delta})/(2n)}$ olduğunu gösterin. Kısım 5.10'daki ortalamaların ortancasıyla karşılaştırın.
:::

::: exercise exr:mnlb-square-integral {level=3}
$f$, $[0, 1]$ üzerinde sınırlı bir yoğunluk olsun ve $X$'in yoğunluğu $f$ olsun. $V = \operatorname{Var} f(X) > 0$ olduğunu varsayın. $\Psi(f) = \int_0^1 f^2 \, dx$'i kestiriyoruz. $f$ ve $f_t = f \cdot (1 + t (f - \Psi(f)))$ yoğunluklarıyla, büyük $n$ için bu yoğunluklar üzerindeki en kötü riskin en az $\frac{V}{8n}$ olduğunu gösterin. $V = 0$ ne zaman olur ve o zaman ispat neden geçerli olmaz?
:::

::: exercise exr:mnlb-hard-threshold {level=3}
Sert eşik, $\lvert y \rvert > \lambda$ ise $y$'yi tutar, öteki durumda $0$ koyar. $\lambda = \sqrt{2 \ln d}$ ve $d \ge 2$ olsun. @thm:mnlb-oracle teoreminin modeli için riskinin en çok $(4 \ln d + 2) \big( 1 + \sum_j \min(\theta_j^2, 1) \big)$ olduğunu gösterin.
:::

::: exercise exr:mnlb-unbiased-risk {level=3}
$\sum_j \theta_j^2 < \infty$ olan @eq:mnlb-sequence modelini alın. $R_N = N \varepsilon^2 + \sum_{j > N} \theta_j^2$, ilk $N$ katsayıya izdüşümün riski olsun. $\hat N$, $C_N = \sum_{j \le N} (2 \varepsilon^2 - y_j^2)$ değeri en küçük olan $N \in \{0, \ldots, m\}$ olsun.

1. $C_N + \sum_j \theta_j^2$'nin $R_N$ için yansız bir kestirim olduğunu gösterin.
2. $0 < a \le 1$ ve $t \ge 0$ için $P \big( \sum_{j \le N} (\xi_j^2 - 1) \ge aN + t \big) \le e^{-a^2 N/8 - at/4}$ olduğunu gösterin.
3. İlk $\hat N$ katsayıya izdüşümün riskinin, hiçbir şeye bağlı olmayan bir $C$ sayısıyla, en çok $2 \min_{N \le m} R_N + C \varepsilon^2$ olduğunu gösterin. Bu, $\Theta(\beta, Q)$ elipsoitleri için ne verir?
:::

::: exercise exr:mnlb-pinsker {level=4}
$a_j = j^\beta$ olsun ve $r$, @thm:mnlb-projection teoremindeki gibi olsun.

1. $\varepsilon \to 0$ için @eq:mnlb-linear-risk riskinin, @eq:mnlb-pinsker-constant içindeki $P_\beta$ ile, $(1 + o(1)) P_\beta \, r$ olduğunu gösterin.
2. $\beta = 1$ olsun. En iyi izdüşümün en kötü riskinin $(1 + o(1)) \, 3 \cdot 2^{-2/3} \, r$ olduğunu gösterin.
3. $\beta = Q = 1$ olsun. $\frac1\mu$ bir $t$ doğal sayısı ise @eq:mnlb-linear-risk için bir formül bulun. Hangi $\varepsilon$ için $t = 40$'tır ve risk limitten ne kadar uzaktır?
:::

::: exercise exr:mnlb-jump {level=2 compute=true}
$[0, 1]$ üzerindeki düzgün dağılımı ve düzgün çekirdeği, yani $[-1, 1]$ üzerinde $\frac12$'yi alın. $h \le \frac12$ için integralli hata kareler ortalaması $\frac h3 + \frac{1}{2nh} - \frac1n \big( 1 - \frac{2h}{3} \big)$'tür. Bunu ispatlayın. $n = 10^2, \ldots, 10^6$ için en küçük hatayı ve logaritmik eksenlerdeki eğimleri hesaplayın. Limit hangi eğimdir ve neden $-\frac45$ değildir?
:::

::: exercise exr:mnlb-lean {level=2 lean=true}
İki riskin toplamı için, @eq:mnlb-direct sınırına götüren eşitsizliği, sonlu bir örneklem uzayı ve gerçek sayılar için Lean'de ispatlayın. Yararlı adlar `Finset.sum_le_sum`, `min_le_left` ve `nlinarith`'tir.

```lean
example {X : Type*} [Fintype X] (p₀ p₁ T : X → ℝ) (a b : ℝ)
    (h₀ : ∀ x, 0 ≤ p₀ x) (h₁ : ∀ x, 0 ≤ p₁ x) :
    (b - a) ^ 2 / 2 * ∑ x, min (p₀ x) (p₁ x) ≤
      ∑ x, p₀ x * (T x - a) ^ 2 + ∑ x, p₁ x * (T x - b) ^ 2 := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** @fig:mnlb-two-points yardımıyla, hiçbir yöntemin bir yoğunluğu bir noktada neden $\frac1n$ mertebesinde bir hatayla bulamayacağını açıklayın.
- **Tartışın.** Bir anket $\varepsilon = 8$ düzeyinde mahremiyet vaat ediyor. Bu vaat bir kişi için ne anlama gelir?
- **Proje.** Bildiğiniz bir veri alın. Çapraz doğrulamadan gelen bant genişliğini $1.06 \, S \, n^{-1/5}$ kuralıyla karşılaştırın ve iki kestirime de bakın.
