---
title: Alıştırmalar
source: content/P5-information-theory/04-equipartition/exercises.md
source_hash: "0268fc34"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:aepr-four-tosses {level=1}
Bir madenî para $\frac14$ olasılıkla $1$ gösteriyor ve $n = 4$. $T_{0.1}^4$ ve $T_{0.4}^4$ tipik kümelerini listeleyin. Kaç kelimeleri vardır ve olasılıkları nedir? En olası kelime onlara ait midir?
:::

::: exercise exr:aepr-count-types {level=1}
1. İki harf ve $n$ uzunluğu için kaç tip vardır?
2. $n = 10$ ile $(\frac12, \frac12)$ ve $(\frac15, \frac45)$ tipleri için $\lvert T(P) \rvert$ ve $2^{nH(P)}$ değerlerini hesaplayın.
:::

::: exercise exr:aepr-triangle {level=1}
Bir üçgenin köşelerinde yürüyen biri, $0 \le a \le 1$ olmak üzere, $a$ olasılıkla saat yönündeki, $1 - a$ olasılıkla saat yönünün tersindeki sonraki köşeye gidiyor. Durağan yürüyüşün entropi oranını bulun. Hangi $a$ için en büyüktür ve hangi $a$ için $0$'dır?
:::

::: exercise exr:aepr-uniform-variance {level=1}
$k$ harf üzerindeki düzgün dağılımın ve $(\frac12, \frac14, \frac14)$ dağılımının varentropisini hesaplayın. İkinci dağılımın $n = 400$ için $\sqrt{nV} \, Q^{-1}(0.01)$ düzeltmesi nedir?
:::

::: exercise exr:aepr-graph-walk {level=2}
$G$, $m \ge 1$ ayrıtlı sonlu bağlantılı bir çizge olsun. Yürüyüş her köşeden, düzgün dağılımla seçilen bir komşuya gider ve durağan dağılımıyla başlar (@ex:markov-graph-walk).

1. Entropi oranının $\frac1{2m} \sum_v \deg(v) \log \deg(v)$ olduğunu gösterin.
2. $m$ yapraklı bir yıldız ve $m \ge 2$ ayrıtlı bir yol için oranı bulun.
:::

::: exercise exr:aepr-mean-falls {level=2}
$X_1, X_2, \ldots$ durağan bir kaynak olsun. Bütün $n \ge 1$ için $\frac1{n+1} H(X^{n+1}) \le \frac1n H(X^n)$ olduğunu gösterin. Eşitlik ne zaman geçerlidir?
:::

::: exercise exr:aepr-hoeffding {level=2}
$p$, $\mathcal{X}$ üzerinde en büyük değeri $p_{\max}$ ve en küçük pozitif değeri $p_{\min} < p_{\max}$ olan bir dağılım olsun.

1. $\Delta = \log \frac{p_{\max}}{p_{\min}}$ olmak üzere, $T_\varepsilon^n$'nin dışındaki olasılığın en çok $2 \exp(-2 n \varepsilon^2/\Delta^2)$ olduğunu @thm:hoeffding ile gösterin.
2. Olasılığı $0.1$ olan para ve $\varepsilon = 0.05$ için bunu $n = 1000$, $5000$ ve $10\,000$ ile @eq:aepr-chebyshev sınırıyla karşılaştırın.
:::

::: exercise exr:aepr-random-box {level=2}
$n$ boyutlu bir kutunun, $(0, 1)$ üzerinde düzgün dağılımlı, bağımsız $X_1, \ldots, X_n$ kenar uzunlukları vardır. $W_n = X_1 \cdots X_n$ hacmi olsun. Aynı hacimli bir küpün kenarı $W_n^{1/n}$'dir. Bu kenarın $1$ olasılıkla $\frac1e$'ye yakınsadığını gösterin. Onu, hacmi $\mathbb{E} W_n$ olan bir küpün kenarıyla karşılaştırın ve farkı açıklayın.
:::

::: exercise exr:aepr-function-rate {level=2}
$X_1, X_2, \ldots$ durağan bir kaynak ve bir $f$ fonksiyonu için $Y_i = f(X_i)$ olsun.

1. $Y$'nin entropi oranının en çok $X$'in entropi oranı olduğunu gösterin.
2. $H(Y_1) < H(X_1)$ olan, ama iki oranın eşit ve pozitif olduğu bir örnek verin.
:::

::: exercise exr:aepr-golden {level=2}
$\{0, 1\}$ üzerindeki bir zincir, $0 < a \le 1$ olmak üzere, $0$'dan $1$'e $a$ olasılıkla, $1$'den ise her zaman $0$'a gider. Demek ki $11$ kelimesi hiçbir zaman gelmez. Entropi oranını bulun ve en büyük değerinin $\log \frac{1 + \sqrt5}2 = 0.694$ olduğunu gösterin. Bunu hangi $a$ verir?
:::

::: exercise exr:aepr-exact-type {level=2}
$0 < a < 1$ rasyonel olsun ve $n$, $an$'yi tam sayı yapan sayılar üzerinde değişsin.

1. $r_n \to 0$ olmak üzere $\log \binom n{an} = n h(a) - \frac12 \log(2 \pi n a (1 - a)) + r_n$ olduğunu @thm:stirling ile gösterin. Bunu $n = 1000$ ve $a = 0.1$ için test edin.
2. $n$ bitlik bir kelime iki parça hâlinde saklanıyor: önce birlerinin sayısı, sonra bu sayıda bir içeren kelimelerin bir listesindeki numarası. $k$ birlerin sayısı olmak üzere uzunluğu $n h(\frac kn)$ ile karşılaştırın.
:::

::: exercise exr:aepr-rate-zero {level=2}
$\mathbb{P}(M = m) = 2^{-m}$ olan rastgele bir $M \ge 1$ sayısı ve sonra $\{0, 1, \ldots, M - 1\}$ üzerinde düzgün dağılımlı bir $U$ seçin. $i - U$, $M$'nin bir katıysa $X_i = 1$, değilse $X_i = 0$ olsun. Bu kaynağın durağan ve entropi oranının $0$ olduğunu, ama bütün $n$'ler için $H(X_n \mid X^{n-1}) > 0$ olduğunu gösterin.
:::

::: exercise exr:aepr-graph-rate {level=3}
$S$, her köşeden her köşeye bir yolu olan sonlu bir yönlü çizgenin köşe kümesi olsun. $x$'ten $y$'ye bir ayrıt varsa $A(x, y) = 1$, yoksa $A(x, y) = 0$ olsun. Kullanabileceğiniz bir Perron-Frobenius teoremi gereğince, çizgenin bir ayrıtı varsa, bütün $x$'ler için $\sum_y A(x, y) v(y) = \lambda v(x)$ olan $\lambda > 0$ ve $v : S \to (0, \infty)$ vardır.

1. $Q(x, y) = \frac{A(x, y) v(y)}{\lambda v(x)}$'in indirgenemez bir zincirin geçiş matrisi olduğunu ve bu zincirin oranının $\log \lambda$ olduğunu gösterin.
2. Çizgenin ayrıtları boyunca hareket eden her durağan zincirin oranının en çok $\log \lambda$ olduğunu gösterin.
3. $A$'nın her $\mu$ özdeğeri için $\lvert \mu \rvert \le \lambda$ olduğunu gösterin. Madde 2'yi @exr:aepr-golden ile kontrol edin.
:::

::: exercise exr:aepr-universal-exponent {level=3}
Bütün $a \in \mathcal{X}$ için $p(a) > 0$ ve $H(p) < R < \log \lvert \mathcal{X} \rvert$ olsun. @thm:aepr-universal içindeki $E$ üssünün kesin olduğunu gösterin: $-\frac1n \log p^n(A_n^c) \to E$.
:::

::: exercise exr:aepr-zero-variance {level=3}
1. $p$, $k \ge 2$ harfli bir destek üzerinde düzgün olsun. $(0, 1)$ içindeki her $\delta$ için $\log N_n(\delta) - nH(p) \to \log(1 - \delta)$ olduğunu gösterin.
2. Şimdi $p$ herhangi bir dağılım olsun ve bir $\delta \ne \frac12$ için $\log N_n(\delta) - nH(p)$'nin sınırlı olduğunu varsayalım. $p$'nin desteği üzerinde düzgün olduğunu gösterin.
3. Madde 2 neden $\delta = \frac12$'yi dışarıda bırakır?
:::

::: exercise exr:aepr-exponential {level=4 source=birch1962}
@prop:aepr-hidden içinde bütün geçiş olasılıkları pozitif olsun; en küçük değerleri $m$, en büyük değerleri $M$ olsun. $\theta = \frac mM$ olsun. İki sınırın üstel bir hızla buluştuğunu gösterin: $H(Y_n \mid Y^{n-1}) - H(Y_n \mid Y^{n-1}, X_1) \le (1 - \theta)^{n-1} H(X_1)$.

1. Olasılığı pozitif olan bir $y^{n-1}$ kelimesini sabitleyin. $Y^{n-1} = y^{n-1}$ verildiğinde $X_1, \ldots, X_n$ değişkenlerinin, geçiş olasılıkları $i$'ye bağlı $K_i(x, x')$ sayıları olan bir Markov zinciri oluşturduğunu gösterin.
2. Bütün $x, x'$ için $K_i(x, x') \ge \theta \nu_i(x')$ olan bir $\nu_i$ dağılımı bulun. Demek ki $\theta$ olasılıkla sonraki durum, ondan önceki duruma bağlı değildir.
3. Buradan, @exr:mutu-erasure ve @thm:mutu-data-processing ile, bu koşul altında $I(X_1; X_{i+1}) \le (1 - \theta) I(X_1; X_i)$ olduğunu çıkarın. Sonra ispatı bitirin.
:::

::: exercise exr:aepr-least-table {level=2 compute=true}
Olasılığı $0.1$ olan para için $\log N_n(\delta)$'yı $n = 100, 200, 500, 1000, 2000, 5000$ ve $\delta = 0.01, 0.1, 0.5$ için kesin olarak hesaplayın. Onu $nH$ ile ve $nH + \sqrt{nV} \, Q^{-1}(\delta)$ ile karşılaştırın. İkinci yaklaşımın hatası $n$ ile nasıl büyür? Üçüncü bir terim tahmin edin.
:::

::: exercise exr:aepr-lean-choose {level=2 lean=true}
$n$ bitlik kelimelerin en çok $2^{n h(k/n)}$ tanesinin $k$ tane bir içerdiğini Lean'de ispatlayın. Mathlib ikili entropiyi nat cinsinden ölçer, bu yüzden orada sınır $e^{n h(k/n)}$'dir. $(p + (1 - p))^n$ binom toplamının bir teriminin en çok $1$ olduğunu kullanın.

```lean
import Mathlib.Analysis.SpecialFunctions.BinaryEntropy
import Mathlib.Data.Nat.Choose.Sum
import Mathlib.Tactic

theorem choose_le_exp_binEntropy {n k : ℕ} (hk : 0 < k) (hkn : k < n) :
    (n.choose k : ℝ) ≤ Real.exp (n * Real.binEntropy (k / n)) := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Hileli bir paranın $1000$ atışının en olası kelimesini neden kimsenin beklemediğini açıklayın. Kelimelerin sayısını ve bir kelimenin olasılığını içeren bir tablo kullanın.
- **Tartışın.** Bir arkadaşınız “Bütün tipik kelimelerin olasılığı aynıdır.” diyor. Bu hangi anlamda doğrudur ve hangi anlamda $2^{95}$ çarpanı kadar yanlıştır?
- **Proje.** Shannon'ın deneyini tekrarlayın. Bir metni gizleyin, birine her işareti tahmin ettirin ve tahminleri sayın. Önündeki $0$, $5$ ya da $50$ işaret bilindiğinde, doğru ilk tahminlerin oranı nasıl değişir?
