---
title: Çözümler
source: content/P1-probability/13-simulation/solutions.md
source_hash: "659abd36"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sim-generators
1. 0'dan başlayınca durumlar $0, 1, 6, 7, 4, 5, 2, 3$ olur ve sonra yine 0 gelir. Yani periyot 8'dir, bu da 8 modülü için tam periyottur.
2. Üretecin en çok $2^{32} \approx 4.3 \cdot 10^9$ durumu vardır, bu yüzden @prop:sim-period gereğince periyodu en çok bu sayı kadardır. Bu kadar sayıdan sonra dizi kendini tekrarlar ve çalıştırmanın geri kalanı başlangıcını kopyalar. Örnekler bağımsız değildir ve hata çubukları yanlıştır.
3. Sabit bir tohum, bir çalıştırmayı yeniden üretilebilir yapar: bir başarısızlık yeniden çalıştırılıp bulunabilir. Sabit bir tohum, kodun başka tohumlar için de çalıştığını göstermez ve bir tohum için geçen bir test şans eseri geçmiş olabilir.
:::

::: answer chk:sim-inverse
1. $[0, 1]$ üzerinde $F(x) = x^3$ olduğundan $F^{-1}(u) = u^{1/3}$ ve $0.125^{1/3} = 0.5$.
2. $F^{-1}(u) = u^{1/n}$ olduğundan $X = U^{1/n}$, maksimumun dağılımına sahiptir.
3. Zarın dağılım fonksiyonu $0 \le x \le 6$ için $F(x) = \lfloor x \rfloor / 6$'dır. Böylece $F^{-1}(u) = \min\{k : k/6 \ge u\} = \lceil 6u \rceil$. $\frac16$'nın katı olmayan $u$ için $\lceil 6u \rceil = \lfloor 6u \rfloor + 1$ olur. Bu katların olasılığı 0'dır, bu yüzden 1 olasılıkla $X = F^{-1}(U)$ olur. `Float64`'ün verebildiği $U = 0$ için program 1 verir, bu da zarın bir değeridir.
:::

::: answer chk:sim-discrete
1. Kısmi toplamlar $0.1$, $0.3$ ve $1$'dir. Yani $U = 0.05$ için 0, $U = 0.25$ için 1, $U = 0.95$ için 2 çıkar. $k$ değeri $k + 1$ karşılaştırma ister ve ortalama $1 \cdot 0.1 + 2 \cdot 0.2 + 3 \cdot 0.7 = 2.6$'dır.
2. Sütun 0, 0 verir. Sütun 1, $0.6$ olasılıkla 1, $0.4$ olasılıkla 0 verir. Sütun 2, $0.3$ ile 2, $0.7$ ile 1 verir. Her sütunun olasılığı $\frac13$'tür, bu yüzden dağılım $\left(\frac{1.4}{3}, \frac{1.3}{3}, \frac{0.3}{3}\right) = \left(\frac{7}{15}, \frac{13}{30}, \frac{1}{10}\right) \approx (0.4667, 0.4333, 0.1)$'dur.
3. Yapının her adımı kısa bir sütunu tamamlar ve o sütunun üst kısmını uzun bir sütundan doldurur. Bundan sonra o sütuna bir daha dokunulmaz. Böylece her sütun kendi değerini ve en çok bir takma adı taşır.
:::

::: answer chk:sim-rejection
1. Kabul oranı $\frac1M = 0.4$'tür, yani $M = 2.5$. Tur sayısı $N$ geometriktir ve $\mathbb{P}(N > 3) = 0.6^3 = 0.216$.
2. $f(x) = 6x(1 - x)$ en büyük değeri $\frac32$'yi $x = \frac12$'de alır, bu yüzden en iyi $M$ değeri $1.5$'tir.
3. $f(Y) \ge 1$ olan yerlerde $V \le f(Y)$ testi her zaman kabul eder, bu yüzden çıktının yoğunluğu $f$ ile değil $\min(f, 1)$ ile orantılı olur. Zarf, @eq:sim-envelope içindeki gibi $f \le M g$ koşulunu sağlamalıdır.
:::

::: answer chk:sim-normal
1. $R = \sqrt{-2 \ln e^{-2}} = 2$ ve açı $2\pi \cdot \frac14 = \frac\pi2$'dir. Böylece $(Z_1, Z_2) = (2 \cos \frac\pi2, 2 \sin \frac\pi2) = (0, 2)$.
2. 4 varyansı, 2 standart sapmasının karesi olduğundan $X = 5 + 2Z$ olur (@thm:normal-affine).
3. Kabul oranı, diskin alanının karenin alanına oranıdır: $\frac\pi4 \approx 0.785$. Yani $1 - \frac\pi4 \approx 0.215$ oranında bir kısım reddedilir.
:::

::: answer chk:sim-monte-carlo
1. Standart hata $2 / \sqrt{10^4} = 0.02$'dir ve aralık $3.2 \pm 1.96 \cdot 0.02 = [3.161, 3.239]$'dur. $0.01$'lik bir yarı genişlik için $n = (1.96 \cdot 2 / 0.01)^2 = 392^2 = 153664$ örnek gerekir.
2. Çift ortalaması $A = \frac12 (\sqrt U + \sqrt{1 - U})$'dur. $\sqrt u$ fonksiyonu artandır, bu yüzden @prop:sim-antithetic gereğince $\rho \le 0$ ve $\operatorname{Var}(A) \le \frac{\sigma^2}{2}$ olur. Bu üst sınır, iki bağımsız örnekteki varyanstır. Sayılarla, $\sigma^2 = \frac12 - \frac49 = \frac1{18}$ ve $\operatorname{Cov}(\sqrt U, \sqrt{1 - U}) = \frac\pi8 - \frac49 \approx -0.0517$, yani $\rho \approx -0.93$. Antitetik çiftin varyansı, iki bağımsız örneğinkinin yaklaşık 14'te biridir.
3. Yine $\%98$. $1 - u$ kontrolü $u$'nun afin bir fonksiyonudur, bu yüzden $e^U$ ile korelasyonu aynı büyüklükte ve ters işaretlidir. @eq:sim-control içindeki $v(b^*) = \sigma^2 (1 - \rho^2)$ yalnızca $\rho^2$'ye bağlıdır. En iyi $b^*$ işaret değiştirir.
:::

::: answer chk:sim-metropolis
1. $i$'den $j$'ye: $\min(1, 0.04 / 0.1) = 0.4$. $j$'den $i$'ye: $\min(1, 0.1 / 0.04) = 1$.
2. Algoritma $\pi$'yi yalnızca $\pi(j) / \pi(i)$ oranında kullanır ve sabit bu oranda sadeleşir.
3. Her zaman değil. Yüksek bir kabul oranı genellikle küçük adımlar demektir ve küçük adımlı bir zincir uzayda yavaş dolaşır. @ex:sim-two-humps örneğindeki $w = 0.5$ zinciri önerilerinin $\%91.5$'ini kabul eder ve en kötü ortalamaya sahiptir.
:::

::: answer chk:sim-testing
1. $E_i = 100$ ve $X^2 = (100 + 100 + 0 + 25 + 25 + 0) / 100 = 2.5$. $k - 1 = 5$ serbestlik derecesinde $\%95$ noktası $11.07$'dir, bu yüzden test hilesiz zarı reddetmez.
2. $D_{400} > 1.36 / \sqrt{400} = 0.068$.
3. Noktalar $x_{(k)} \approx 3 + 2 z_k$ koşulunu sağlar, burada $z_k$ normal kantillerdir. Böylece örnek, ortalaması 3 ve standart sapması 2 olan $3 + 2Z$ değişkeninden, yani $\mathcal N(3, 4)$ dağılımından alınmış bir örneğe benzer.
:::

## Alıştırmalar

::: solution exr:sim-inverse-practice
1. $F(x) = x^2$ olduğundan $F^{-1}(u) = \sqrt u$ ve $u = 0.25$ için $0.5$ bulunur.
2. $u = \frac12 + \frac1\pi \arctan x$ denklemini çözün: $F^{-1}(u) = \tan\big(\pi (u - \frac12)\big)$ ve $u = 0.25$ için $\tan(-\frac\pi4) = -1$ bulunur.
3. $u = 1 / (1 + e^{-x})$ denklemini çözün: $e^{-x} = (1 - u)/u$, yani $F^{-1}(u) = \ln \frac{u}{1 - u}$ ve $u = 0.25$ için $\ln \frac13 \approx -1.0986$ bulunur.
:::

::: solution exr:sim-lcg-hand
$a = 3$ ile durumlar $1, 3, 2, 6, 4, 5, 1$'dir, yani periyot 6'dır. $a = 2$ ile $1, 2, 4, 1$ olur ve periyot 3'tür. 0 tohumundan başlayınca üreteç 0'da kalır ve periyot 1'dir. $x_k = a^k x_0 \bmod 7$ olduğundan, $x_0 \ne 0$ tohumunun periyodu $a^k \equiv 1 \pmod 7$ koşulunu sağlayan en küçük $k \ge 1$'dir. Kuvvetler, $a = 1, \dots, 6$ için 1, 3, 6, 3, 6, 2 periyotlarını verir. Yani $a = 3$ ve $a = 5$ periyot 6 verir. Bunlar 7 modülünde ilkel köklerdir.
:::

::: solution exr:sim-discrete-order
1. Kısmi toplamlar $0.1, 0.3, 0.6, 1$'dir. Yani $U = 0.35$ için 3, $U = 0.72$ için 4 çıkar.
2. 1, 2, 3, 4 sırasında $k$ değeri $k$ karşılaştırma ister ve ortalama $\sum_k k \cdot \frac{k}{10} = \frac{1 + 4 + 9 + 16}{10} = 3$'tür. 4, 3, 2, 1 sırasında 4 değeri bir karşılaştırma, 3 iki karşılaştırma ister ve böyle devam eder. Ortalama $1 \cdot 0.4 + 2 \cdot 0.3 + 3 \cdot 0.2 + 4 \cdot 0.1 = 2$'dir. İkinci sıra bazı $U$ değerleri için başka değerler verir ama dağılım aynıdır. Azalan olasılık sırasıyla yapılan arama en hızlısıdır.
:::

::: solution exr:sim-sample-size
Yarı genişlik $1.96 \sqrt{p(1 - p)/n}$'dir. $p = 0.3$ ve $0.005$ yarı genişliği için $n = 1.96^2 \cdot 0.21 / 0.005^2 \approx 32270$. $p(1 - p) \le \frac14$ olduğundan $n = 1.96^2 \cdot 0.25 / 0.005^2 = 38416$ her $p$ için yeter. Genişliği yarıya indirmek örnek sayısının dört katına çıkmasını gerektirir.
:::

::: solution exr:sim-chi-squared-hand
Beklenen sayılar $(500, 300, 200)$'dür ve
$$ X^2 = \frac{40^2}{500} + \frac{20^2}{300} + \frac{20^2}{200} = 3.2 + 1.33 + 2 = 6.53 . $$
$k - 1 = 2$ serbestlik derecesinde $\%95$ noktası $5.99$'dur. Yani test, dağılımı $0.05$ düzeyinde reddeder.
:::

::: solution exr:sim-alias-hand
Yükseklikler $h = \left(2, \frac43, \frac13, \frac13\right)$'tür ve Small $= [2, 3]$, Large $= [0, 1]$'dir.

1. $s = 3$, $l = 1$: $\mathrm{Prob}(3) = \frac13$, $\mathrm{Alias}(3) = 1$ ve $h(1) = \frac43 - \frac23 = \frac23$. Sütun 1, Small $= [2, 1]$ listesine geçer.
2. $s = 1$, $l = 0$: $\mathrm{Prob}(1) = \frac23$, $\mathrm{Alias}(1) = 0$ ve $h(0) = 2 - \frac13 = \frac53$.
3. $s = 2$, $l = 0$: $\mathrm{Prob}(2) = \frac13$, $\mathrm{Alias}(2) = 0$ ve $h(0) = \frac53 - \frac23 = 1$. Sütun 0, Large içinde kalır.
4. Small boştur, bu yüzden $\mathrm{Prob}(0) = 1$ ve $\mathrm{Alias}(0) = 0$.

Tablo $\mathrm{Prob} = \left(1, \frac23, \frac13, \frac13\right)$ ve $\mathrm{Alias} = (0, 0, 0, 1)$'dir. @eq:sim-alias-law gereğince 0 değeri, 0, 1 ve 2 numaralı sütunlardan $\frac14 \left(1 + \frac13 + \frac23\right) = \frac12$ alır. 1 değeri, 1 ve 3 numaralı sütunlardan $\frac14 \left(\frac23 + \frac23\right) = \frac13$ alır. 2 ve 3 değerlerinin her biri $\frac14 \cdot \frac13 = \frac1{12}$ alır.
:::

::: solution exr:sim-integral-transform
Önce $0 < u < 1$ ve $y = F^{-1}(u)$ olsun. $F(y) = u$ olduğunu gösteririz. $x = y$ ile değiştirme kuralına göre $u \le F(y)$. Her $x < y$ için, yine değiştirme kuralına göre $F(x) < u$. $F$ sürekli olduğundan $F(y) = \lim_{x \uparrow y} F(x) \le u$. Yani $F(y) = u$.

Şimdi değiştirme kuralı $\{F(X) \ge u\} = \{X \ge y\}$ verir. Böylece şu eşitlik vardır:
$$ \mathbb{P}(F(X) \ge u) = 1 - \mathbb{P}(X < y) = 1 - F(y) = 1 - u , $$
burada $F$'nin $y$'de sıçraması olmadığından $\mathbb{P}(X < y) = \mathbb{P}(X \le y) = F(y)$'dir. Yani her $u \in (0, 1)$ için $\mathbb{P}(F(X) < u) = u$. $\{F(X) < u + \frac1n\}$ olayları $\{F(X) \le u\}$'ya azalarak yaklaşır, bu yüzden olasılığın sürekliliğine (@thm:continuity-of-probability) göre $\mathbb{P}(F(X) \le u) = \lim_n (u + \frac1n) = u$. 1'e yakın $u$ için 1'in altındaki sayılardan limit alın; $F(X) \in [0, 1]$ ve aynı formülle $\mathbb{P}(F(X) = 0) = \mathbb{P}(F(X) = 1) = 0$. Bu, $(0, 1)$ üzerindeki düzgün dağılımın dağılım fonksiyonudur.
:::

::: solution exr:sim-antithetic-square
1. $\operatorname{Var}(U^2) = \frac15 - \frac19 = \frac4{45}$, bu yüzden $2n$ örneğin sade ortalamasının varyansı $\frac{4}{45 \cdot 2n} = \frac{2}{45 n}$'dir.
2. Çift ortalaması $A = \frac12 \big(U^2 + (1 - U)^2\big) = U^2 - U + \frac12$'dir. Böylece $\operatorname{Var}(A) = \mathbb{E}[(U^2 - U)^2] - \left(\frac13 - \frac12\right)^2 = \frac1{30} - \frac1{36} = \frac1{180}$. $n$ çiftle varyans $\frac1{180 n}$'dir, yani $\frac{2}{45 n} = \frac{8}{180 n}$'nin sekizde biridir.
3. $h(u) = (u - \frac12)^2$ için $h(1 - U) = h(U)$'dur, bu yüzden $\rho = 1$ ve $\operatorname{Var}(A) = \sigma^2 = \frac1{80} - \frac1{144} = \frac1{180}$. İki bağımsız örnek $\frac{\sigma^2}{2} = \frac1{360}$ verir, yani antitetik çiftlerin varyansı bunun iki katıdır. Fonksiyon monoton değildir ve @prop:sim-antithetic uygulanmaz.
:::

::: solution exr:sim-metropolis-hand
Oranlar $\pi(j)/\pi(i) = j/i$'dir. 1'den 2'ye gidiş kabul edilir, 0'a gidiş reddedilir. Matris şudur:
$$ P = \begin{pmatrix} \frac12 & \frac12 & 0 & 0 \\ \frac14 & \frac14 & \frac12 & 0 \\ 0 & \frac13 & \frac16 & \frac12 \\ 0 & 0 & \frac38 & \frac58 \end{pmatrix} . $$
Örneğin $P(3, 2) = \frac12 \cdot \frac23$ ve $P(4, 3) = \frac12 \cdot \frac34$. $\pi = \frac1{10}(1, 2, 3, 4)$ ile: $\pi(1) P(1, 2) = \frac1{20} = \pi(2) P(2, 1)$, $\pi(2) P(2, 3) = \frac1{10} = \pi(3) P(3, 2)$ ve $\pi(3) P(3, 4) = \frac3{20} = \pi(4) P(4, 3)$. Yani @prop:detailed-balance-stationary gereğince $\pi$ durağandır. Zincir indirgenemezdir ve $P(1, 1) > 0$ olduğundan aperiyodiktir, bu yüzden @thm:markov-convergence gereğince $\pi$'ye yakınsar.
:::

::: solution exr:sim-ks-free
$D_n$'nin dağılımı yalnızca $X_1, \dots, X_n$'nin ortak dağılımına bağlıdır. @thm:inverse-transform gereğince, $U_1, \dots, U_n$ bağımsız ve düzgün olmak üzere $X_k = F^{-1}(U_k)$ alabiliriz. Değiştirme kuralına göre $X_k \le x$ olması ile $U_k \le F(x)$ olması aynı şeydir. Böylece her $x$ için $F_n(x) = G_n(F(x))$ ve
$$ D_n = \sup_{x} \big| G_n(F(x)) - F(x) \big| = \sup_{t \in F(\mathbb{R})} |G_n(t) - t| . $$
$F$ sürekli olup limitleri 0 ve 1 olduğundan, ara değer teoremine göre $F(\mathbb{R})$ değer kümesi $(0, 1)$ aralığını içerir ve $[0, 1]$ içinde kalır. 1 olasılıkla hiçbir $U_k$ 0 ya da 1 değildir, bu yüzden $G_n(t) - t$, $t = 0$ ve $t = 1$'de 0'dır ve oralarda içeriden süreklidir. Böylece $F(\mathbb{R})$ üzerindeki supremum, $[0, 1]$ üzerindeki supremumdur.
:::

::: solution exr:sim-lean
Küme $(0, F(x)]$ aralığıdır. Değiştirme kuralı $G(u) \le x$ koşulunu $u \le F(x)$'e çevirir ve $F(x) \le 1$ olduğundan $u \le 1$ koşulu kendiliğinden sağlanır. Sonra `Real.volume_Ioc` uzunluğunu verir.

```lean
open MeasureTheory Set

example (F G : ℝ → ℝ) (hF : ∀ x, F x ≤ 1)
    (hG : ∀ u ∈ Ioc (0 : ℝ) 1, ∀ x, G u ≤ x ↔ u ≤ F x) (x : ℝ) :
    volume {u : ℝ | u ∈ Ioc 0 1 ∧ G u ≤ x} = ENNReal.ofReal (F x) := by
  have h : {u : ℝ | u ∈ Ioc 0 1 ∧ G u ≤ x} = Ioc 0 (F x) := by
    ext u
    simp only [mem_setOf_eq, mem_Ioc]
    constructor
    · rintro ⟨⟨h0, h1⟩, hu⟩
      exact ⟨h0, (hG u ⟨h0, h1⟩ x).1 hu⟩
    · rintro ⟨h0, hu⟩
      exact ⟨⟨h0, hu.trans (hF x)⟩, (hG u ⟨h0, hu.trans (hF x)⟩ x).2 hu⟩
  rw [h, Real.volume_Ioc, sub_zero]
```

$F(x) \le 0$ ise aralık boştur ve `ENNReal.ofReal (F x)` 0'dır, bu yüzden ispatta bunun için ayrı bir duruma gerek yoktur.
:::

::: solution exr:sim-envelope-compute
Paketin `TestWrongEnvelope` testi her sabitle $10^5$ örnek çeker. Sınır $1.36 / \sqrt{10^5} = 0.00430$'dur.

| $M$ | ortalama | $D_n$ |
|---:|---:|---:|
| $2.109375$ | $0.3332$ | $0.00211$ |
| $1.5$ | $0.3440$ | $0.04600$ |

Doğru örnekleyici testi geçer, yanlış olan on kat farkla kalır. $M = 1.5$ ile örnekleyici $Y$'yi $\min(1, f(Y)/1.5)$ olasılıkla kabul eder, bu yüzden $[0, 1]$ üzerinde $\min(f(x), 1.5)$ ile orantılı yoğunluğu çeker. Bu dağılımın tepe noktası $\frac14$ civarında daha az kütlesi vardır ve ortalaması $\frac13$'ten büyüktür.
:::

::: solution exr:sim-metropolis-compute
`TestMetropolisErrorBars` testi $n = 199000$ durumu tutar. Saf standart hata iki adım büyüklüğü için de $0.0050$'dir, çünkü yalnızca dağılımın yayılımına ve $n$'ye bağlıdır. Grup standart hataları $w = 0.5$ için $0.0957$, $w = 2.5$ için $0.0250$'dir. Böylece şu değerler bulunur:
$$ n_{\text{eff}} \approx 199000 \cdot \Big(\frac{0.0050}{0.0957}\Big)^2 \approx 540 , \qquad n_{\text{eff}} \approx 199000 \cdot \Big(\frac{0.0050}{0.0250}\Big)^2 \approx 7960 . $$
Yavaş zincir yaklaşık 540 bağımsız örneğe, daha iyi zincir yaklaşık 8000'e değerdir. İkisi de 199 000 durumdan çok daha azdır.
:::

::: solution exr:sim-rejection-general
1. $q(x) > 0$ olan her $x$ için $\mathbb{P}(Y = x, \text{kabul}) = q(x) \cdot \frac{p(x)}{M q(x)} = \frac{p(x)}{M}$. $q(x) = 0$ olan yerlerde $p(x) = 0$'dır. $x$ üzerinden toplam $\frac1M$'dir, yani kabul oranıdır. Kabul verildiğinde değer $p(x)$ olasılıkla $x$'tir. Turlar bağımsızdır, bu yüzden çıktı, @thm:rejection-correct ispatındaki gibi $p$ dağılımına sahiptir.
2. $c$'ye bölün: $f \le (\tilde M / c) g$ ve $V \tilde M g(Y) \le \tilde f(Y)$ testi, $V (\tilde M / c) g(Y) \le f(Y)$ testidir. Yani bu, $M = \tilde M / c$ ile @thm:rejection-correct teoremindeki örnekleyicidir. Çıktının yoğunluğu $f$'dir ve kabul oranı $c / \tilde M = \int \tilde f / \tilde M$'dir.
:::

::: solution exr:sim-box-muller-full
$T(u_1, u_2) = (z_1, z_2)$ dönüşümü, $(0, 1)^2$'den, olasılığı 0 olan $\{z_2 = 0, z_1 \ge 0\}$ yarı doğrusu çıkarılmış düzleme birebir örtendir. $r^2 = z_1^2 + z_2^2$ olsun. Tersinde $u_1 = e^{-r^2/2}$ ve $u_2 = \theta / (2\pi)$'dir; $\partial \theta / \partial z_1 = -z_2 / r^2$ ve $\partial \theta / \partial z_2 = z_1 / r^2$. Böylece şu eşitlik vardır:
$$ \det \frac{\partial(u_1, u_2)}{\partial(z_1, z_2)} = \frac{1}{2\pi} \det \begin{pmatrix} -z_1 e^{-r^2/2} & -z_2 e^{-r^2/2} \\ -z_2 / r^2 & z_1 / r^2 \end{pmatrix} = -\frac{1}{2\pi} e^{-r^2/2} . $$
$(U_1, U_2)$'nin yoğunluğu kare üzerinde 1'dir. @thm:jd-change-of-variables gereğince $(Z_1, Z_2)$'nin yoğunluğu $\frac{1}{2\pi} e^{-(z_1^2 + z_2^2)/2} = \varphi(z_1) \varphi(z_2)$'dir. Yani @thm:independence-product-density gereğince $Z_1$ ve $Z_2$ bağımsızdır ve standart normaldir.
:::

::: solution exr:sim-polar-method
1. Nokta, alanı $\pi$ olan diskte düzgündür. $0 < s \le 1$ ve $0 \le t \le 2\pi$ için $\{S \le s, \Theta \le t\}$ kümesi, yarıçapı $\sqrt s$ ve açısı $t$ olan, alanı $\frac12 s t$ olan bir daire dilimidir. Yani $\mathbb{P}(S \le s, \Theta \le t) = s \cdot \frac{t}{2\pi}$. Bu, $(0, 1)$ ve $[0, 2\pi)$ üzerindeki düzgün dağılımların dağılım fonksiyonlarının çarpımıdır, bu yüzden $S$ ve $\Theta$ bu dağılımlarla bağımsızdır.
2. $V_1 / \sqrt S = \cos \Theta$ ve $V_2 / \sqrt S = \sin \Theta$'dır. Böylece çıktı $\big(\sqrt{-2 \ln S} \cos \Theta, \sqrt{-2 \ln S} \sin \Theta\big)$'dır. Bu, $U_1 = S$ ve $U_2 = \Theta / (2\pi)$ ile @thm:box-muller teoremindeki çıktıdır. Bunlar bağımsız ve düzgündür, bu yüzden iki sayı bağımsız ve standart normaldir.
3. Bir çift, diskin alanının $(-1, 1)^2$ karesinin alanına oranı olan $\frac{\pi}{4}$ olasılıkla kabul edilir. Merkezin olasılığı 0'dır. Çift sayısı geometriktir ve ortalaması $\frac4\pi \approx 1.27$'dir.
:::

::: solution exr:sim-control-optimal
Kestirici, ortalaması $\theta$ olan $h(X) - b(c(X) - \mathbb{E}[c(X)])$ ifadesini kullanır. @prop:jd-covariance-rules gereğince varyansı $v(b) = \sigma^2 - 2b \operatorname{Cov}(h, c) + b^2 \operatorname{Var}(c)$'dir. Bu, baş katsayısı pozitif olan $b$ cinsinden ikinci dereceden bir ifadedir ve $v'(b) = 0$ koşulu $b^* = \operatorname{Cov}(h, c) / \operatorname{Var}(c)$'de sağlanır. O zaman şu eşitlik vardır:
$$ v(b^*) = \sigma^2 - \frac{\operatorname{Cov}(h, c)^2}{\operatorname{Var}(c)} = \sigma^2 \Big( 1 - \frac{\operatorname{Cov}(h, c)^2}{\sigma^2 \operatorname{Var}(c)} \Big) = \sigma^2 (1 - \rho_{hc}^2) . $$
$h(u) = e^u$ ve $c(u) = u$ için: kısmi integralle $\mathbb{E}[U e^U] = 1$, yani $\operatorname{Cov}(e^U, U) = 1 - \frac{e - 1}{2} = \frac{3 - e}{2} \approx 0.14086$. $\operatorname{Var}(U) = \frac1{12}$ ile $b^* = 6(3 - e) \approx 1.690$. Ayrıca $\sigma^2 = \frac{e^2 - 1}{2} - (e - 1)^2 \approx 0.24204$. Böylece $\rho_{hc}^2 = 0.14086^2 / (0.24204 / 12) \approx 0.984$ ve kontrol varyansın $\%98.4$'ünü ortadan kaldırır.
:::

::: solution exr:sim-antithetic-monotone
$h$ artan olsun; azalan durum $-h$ ile aynıdır. $(0, 1)$ içindeki her $u$ ve $v$ için $h(u) - h(v)$ ve $h(1 - u) - h(1 - v)$ sayıları ters işaretlidir ya da 0'dır, çünkü $u \ge v$ ise $1 - u \le 1 - v$'dir. Böylece şu eşitsizlik vardır:
$$ \big( h(u) - h(v) \big) \big( h(1 - u) - h(1 - v) \big) \le 0 . $$
$u = U$ ve $v = V$ alın; $V$, $U$'nun bağımsız bir kopyasıdır. Beklenen değer alın. Çarpımı açın. $(U, 1 - U)$ ve $(V, 1 - V)$ çiftleri aynı dağılıma sahip ve bağımsızdır, bu yüzden dört terimden şu çıkar:
$$ 2 \, \mathbb{E}[h(U) h(1 - U)] - 2 \, \mathbb{E}[h(U)] \, \mathbb{E}[h(1 - V)] = 2 \operatorname{Cov}\big(h(U), h(1 - U)\big) \le 0 . $$
Yani $\rho \le 0$.
:::

::: solution exr:sim-hastings
$j \ne i$ için zincir $i$'den $j$'ye $P(i, j) = Q(i, j) \, a(i, j)$ olasılıkla gider. $Q(i, j) = 0$ ise $Q(j, i) = 0$ olur ve ayrıntılı dengenin iki tarafı da 0'dır. Aksi hâlde şu eşitlik vardır:
$$ \pi(i) P(i, j) = \min\big( \pi(i) Q(i, j), \ \pi(j) Q(j, i) \big) , $$
çünkü $r = \pi(j) Q(j, i) / (\pi(i) Q(i, j))$ ile $\pi(i) Q(i, j) \min(1, r) = \min(\pi(i) Q(i, j), \pi(i) Q(i, j) r)$'dir. Sağ taraf $i$ ile $j$ yer değiştirince değişmez, bu yüzden $\pi(i) P(i, j) = \pi(j) P(j, i)$. $j = i$ için kontrol edilecek bir şey yoktur. Yani @prop:detailed-balance-stationary gereğince $\pi$ durağandır. Algoritma $\pi$'yi yalnızca $\pi(j) / \pi(i)$ oranında kullanır ve sabit bir çarpan bu oranda sadeleşir. Simetrik bir $Q$ için kural, @alg:metropolis algoritmasındaki kuraldır.
:::

::: solution exr:sim-importance
1. $\mathbb{E}\big[h(Y) f(Y) / g(Y)\big] = \int h(y) \frac{f(y)}{g(y)} g(y) \, dy = \int h f = \theta$. @thm:variance-of-sum gereğince şu eşitlik vardır:
$$ \operatorname{Var}(\hat\theta) = \frac1n \Big( \int \frac{h^2 f^2}{g} - \theta^2 \Big) . $$
2. $g = h f / \theta$ ile her terim $h f / g = \theta$ sabitidir ve varyans 0'dır. Bir program bu $g$'yi kullanamaz, çünkü $g$ bilinmeyen $\theta$ sayısını içerir.
3. $f(y) / g(y) = \exp\big(-\frac{y^2}{2} + \frac{(y - 4)^2}{2}\big) = e^{8 - 4y}$. Bir terimin ikinci momenti $\mathbb{E}[\mathbf{1}_{Y > 4} e^{16 - 8Y}]$'dir. $W \sim \mathcal N(0, 1)$ olmak üzere $Y = 4 + W$ yazın. Bu, $e^{-16} \mathbb{E}[e^{-8W} \mathbf{1}_{W > 0}] = e^{-16} e^{32} (1 - \Phi(8))$'dir, çünkü $e^{-8w} \varphi(w) = e^{32} \varphi(w + 8)$. Yani bir terimin varyansı $e^{16}(1 - \Phi(8)) - p^2 \approx 4.52 \cdot 10^{-9}$ ve standart sapması $2.12 \, p$'dir. $\%10$'luk bir göreli yarı genişlik için $n = (1.96 \cdot 2.12 / 0.1)^2 \approx 1730$ örnek gerekir. Sade kestirici $n \approx 3.84 / (p \cdot 0.01) \approx 1.2 \cdot 10^7$ ister, yani yedi bin katını. `TestImportanceTail` testi bununla uyuşur. $10^4$ örnekle önem örneklemesi, göreli standart hatası $0.022$ olan $3.206 \cdot 10^{-5}$ verir. $10^6$ örnekle sade Monte Carlo, göreli standart hatası $0.18$ olan $3.4 \cdot 10^{-5}$ verir.
:::

::: solution exr:sim-alias-split
Adım 3 ya da adım 5 bir sütunun elemanlarını belirlediğinde o sütun bitmiş sayılır. İddia şudur: bitmemiş sütunların $h$ yükseklikleri toplamı, onların sayısına eşittir. Başlangıçta toplam $\sum n p(i) = n$'dir. Adım 3, $s$'yi bitirir ve $h(l)$'yi $1 - h(s)$ kadar azaltır, bu yüzden toplam $h(s) + (1 - h(s)) = 1$ azalır ve sayı 1 azalır.

Döngü, Small ya da Large boşaldığında, en çok $n$ turdan sonra biter. Small boşsa bitmemiş yüksekliklerin hepsi en az 1'dir ve toplamları sayılarına eşittir, bu yüzden hepsi 1'e eşittir. Large boşsa hepsi 1'in altındadır ve toplamları sayılarına eşittir; bu yalnızca hiç sütun kalmadığında mümkündür. Yani adım 5, olasılık 1'i yalnızca yüksekliği 1 olan sütunlara verir.

Dağılım için: $j$ değeri $h_0(j) = n p(j)$ kütlesiyle başlar. $j$'nin uzun sütun $l$ olduğu her tur, $1 - h(s)$ kütlesini $s$ sütununun üstüne taşır ve $j$ gerisini kendi sütununda tutar. Yani $j$'nin tablodaki toplam kütlesi $n p(j)$ olarak kalır ve örnekleyici $j$'yi, @eq:sim-alias-law eşitliğinin söylediği gibi $p(j)$ olasılıkla verir.

Her turda $l$ sütunu iki listeden birinde kalır. Bu yüzden son $l$, adım 5'te takma adı kendi değeri olarak bitirilir. Dolayısıyla en az bir sütunun gerçek bir takma adı yoktur ve en çok $n - 1$ sütun bölünür.
:::

::: solution exr:sim-randu-planes
1. Türetme @sec:sim-testing kısmındadır. $0 < u_k < 1$ olduğundan $9 u_k - 6 u_{k+1} + u_{k+2}$ toplamı $-6$'dan büyük ve $10$'dan küçüktür. Yani $c \in \{-5, \dots, 9\}$.
2. Paralel iki düzlem $\mathbf{n} \cdot \mathbf{x} = c$ ve $\mathbf{n} \cdot \mathbf{x} = c + 1$, $\mathbf{n} = (9, -6, 1)$ ve $|\mathbf{n}| = \sqrt{81 + 36 + 1} = \sqrt{118}$ olmak üzere, $1 / |\mathbf{n}|$ uzaklığındadır.
3. RANDU'nun tam döngüsü noktalarını her düzlem üzerinde eşit yoğunlukla yayar. Yani $c$ düzleminin payı, düzlemin küp içindeki alanıyla orantılıdır. Küpte düzgün bir nokta için $f_S(c)$, bu alanın $|\mathbf{n}|$'ye bölümüdür, bu yüzden paylar $f_S(c)$'ye yakındır. $A = 9 U_0 - 6 U_1$ toplamının yoğunluğu $-6$'da 0'dan $0$'da $\frac19$'a doğrusal olarak çıkar, 3'e kadar $\frac19$ kalır ve 9'da 0'a düşer. Sonra $f_S(c) = \int_{c - 1}^{c} f_A$. Yani $f_S(-5) = \int_{-6}^{-5} \frac{s + 6}{54} \, ds = \frac1{108} \approx 0.00926$ ve $f_S(2) = \frac19 \approx 0.1111$. Test, $0.00936$ ve $0.1117$ paylarını buldu.
4. $(6 \cdot 2^{31})^{1/3} \approx 2344$. RANDU 15 düzlem kullanır, bu sınırın izin verdiğinden çok daha az; bu yüzden $0.092$'lik boşlukları geniştir. Bu modül için iyi bir çarpan üçlüleri çok daha fazla ve çok daha yakın düzleme yerleştirir.
:::
