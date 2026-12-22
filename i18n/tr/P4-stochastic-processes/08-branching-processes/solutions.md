---
title: "Çözümler"
source: content/P4-stochastic-processes/08-branching-processes/solutions.md
source_hash: "7d99f3ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:brp-opening
1. Üç soyun üçü de $(1 - s)^3$ olasılıkla tükenir, dolayısıyla cevap $1 - (1 - s)^3$'tür.
2. Ortalama, bu adamları ve $0$ oğlu olan ötekileri sayar. Dolayısıyla $1.1451/(1 - 0.4981) = 2.28$'dir.
3. Sayısı 1000'den çok olan bağımsız soyların hepsi tükenmelidir. Bunun olasılığı $0.88^{1000} < 10^{-55}$'ten küçüktür.
:::

::: answer chk:brp-criticality
1. $f(0) = 0$'dır, dolayısıyla $q = 0$'dır. Büyüklükler hiç azalmaz ve hemen hemen kesin olarak $Z_n \to \infty$'dur.
2. $q^{10} = 0.8797^{10} = 0.278$'dir.
3. $p_0 = 0$ için zincir $k$'den ayrılabilmelidir ve bu $p_1 < 1$ gerektirir. $p_0 > 0$ için zaten geçerlidir.
:::

::: answer chk:brp-critical
1. Olasılık yaklaşık $\frac{2}{0.5 \cdot 200} = 0.02$'dir ve o zaman ortalama büyüklük yaklaşık 50'dir.
2. $f_n$'yi açın: $k \ge 1$ için $\mathbb{P}(Z_n = k \mid Z_n > 0) = \frac{1}{n+1} \big( \frac{n}{n+1} \big)^{k-1}$, yani geometrik bir dağılım.
3. $1 - (1 - \mathbb{P}(Z_n > 0))^n \to 1 - e^{-2/\sigma^2}$'dir.
:::

::: answer chk:brp-martingale
1. $\hat p_2 = 1$. Omurgadaki her bireyin tam iki çocuğu vardır ve sonrakinin kardeşi sıradan bir soy başlatır.
2. $B < \infty$ için: $X_j$ sayıları en çok, $c < \log m$ olmak üzere, $e^{cj}$ gibi büyür ve bu yalnızca $\log m > 0$ için olanaklıdır. Son adım $m > 1$'i yeniden kullanır.
3. $\mathbb{P}$ altında hemen hemen kesin olarak $W_n = Z_n \to 0$'dır, dolayısıyla $\mathbb{E}[W] = 0$'dır ve $\mathbb{Q}$ altında hemen hemen kesin olarak $\liminf_n Z_n = \infty$'dur. Omurgalı ağaç sonsuza büyür.
:::

::: answer chk:brp-progeny
1. 27 sonucun 6'sında $S_3 = 2$'dir, dolayısıyla $\mathbb{P}(N = 3) = \frac13 \cdot \frac{6}{27} = \frac{2}{27}$'dir. İki ağaç, $p_1^2 p_0 = \frac{1}{27}$ olasılıklı yol ve $p_2 p_0^2 = \frac{1}{27}$ olasılıklı iki çocuklu kurucudur.
2. $h_0, \ldots, h_4$ toplamları $0, -1, 1, 0, -1$'dir. İlk minimum $r = 1$'dedir ve kaydırma $(2, -1, -1, 0, -1)$'dir.
3. $N = n$ olayı yalnızca $\xi_1, \ldots, \xi_n$'ye bağlıdır. $m > 1$ için olasılıkların toplamı $q < 1$'dir.
:::

::: answer chk:brp-multitype
1. Hayır: $M$'nin satırları $(0, 1)$ ve $(1, 0)$'dır ve kuvvetleri sırayla değişir. İki kuşakta bir alınan kuşaklar, 0 ya da 2 çocuklu kritik bir süreçtir, dolayısıyla soy tükenir.
2. $q_1 < q_2$'dir. Sayılar Poisson dağılımlıdır ve 1 tipinin her çocuk tipi için ortalaması daha büyüktür. Dolayısıyla $s \ne (1, 1)$ için $f_1(s) < f_2(s)$'dir ve $s = q$'da bu $q_1 < q_2$'dir.
3. Her $i$ için gereken $q_i \le 1 - \varepsilon u_i < 1$ sonucunda.
:::

::: answer chk:brp-epidemics
1. Evet. Fark $0.0008$'dir, yani sınırın çok altındadır.
2. Olasılık $1 - q^3 = 1 - 0.2032^3 = 0.992$'dir.
3. O zaman sınır $R_0 + R_0^2$ sabitidir ve bu $0$'a yakınsamaz.
:::

## Alıştırmalar

::: solution exr:brp-one-quarter
$f(s) = \frac14 + \frac34 s^2 = s$'nin kökleri $\frac13$ ve $1$'dir, dolayısıyla $q = \frac13$'tür. Yinelemeler $f_1(0) = \frac14$, $f_2(0) = \frac14 + \frac{3}{64} = \frac{19}{64} = 0.2969$ ve $f_3(0) = \frac14 + \frac34 \big( \frac{19}{64} \big)^2 = 0.3161$'dir.
:::

::: solution exr:brp-moments
$Z_n$ verildiğinde $Z_{n+1}$ değişkeninin ortalaması $m Z_n$, varyansı $\sigma^2 Z_n$'dir. Dolayısıyla $\operatorname{Var}(Z_{n+1}) = \mathbb{E}[\sigma^2 Z_n] + \operatorname{Var}(m Z_n)$'dir. $Z_0 = 1$ ile çözüm $\operatorname{Var}(Z_n) = \sigma^2 m^{n-1} (1 + m + \cdots + m^{n-1})$'dir. Lotka dağılımı ve $n = 10$ için ortalama $3.88$, varyans $170.8$ ve standart sapma $13.1$'dir. Soyların çoğu tükenmiştir ve ortalama az sayıdaki büyük soydan gelir: $Z_{10} > 0$ verildiğinde $3.88/0.1535 = 25.3$'tür.
:::

::: solution exr:brp-lotka-mean
9999 erkek çocuğun $\sum_k k \cdot (\text{oğul sayısı } k \text{ olan çocuklar}) = 11450$ oğlu vardır, dolayısıyla ortalama $11450/9999 = 1.1451$'dir. Rastgele bir oğul $\hat p_k$ olasılıkla $k$ oğullu bir aileye aittir. Dolayısıyla ortalama $\sum_k (k - 1) \hat p_k = \mathbb{E}[\xi^2]/m - 1 = 2.37$ erkek kardeşi vardır.
:::

::: solution exr:brp-gf-criticality
1. $s \le q$ için $f_n(0) \le f_n(s) \le f_n(q) = q$ ve $f_n(0) \to q$'dur. $q < s < 1$ için $f$ fonksiyonu kesin konvekstir, çünkü $q < 1$ ve $p_1 < 1$, $f$'ye $k \ge 2$ olan bir terim verir. Dolayısıyla $(q, 1)$ üzerinde $f(s) < s$'dir. Demek ki $f_n(s)$ azalarak $f(x) = x$'in $[q, s]$'deki bir köküne yakınsar; bu kök $q$'dur.
2. $0 < s < 1$ için $s^K \, \mathbb{P}(1 \le Z_n \le K) \le \sum_{k \ge 1} \mathbb{P}(Z_n = k) s^k = f_n(s) - f_n(0) \to 0$'dır.
3. Sabit tutulan geç bir anda orta bir büyüklüğün olası olmadığını, dolayısıyla hayatta kalma hâlinde olasılıkta $Z_n \to \infty$ olduğunu gösterir. Bir yolun, seyrek zamanlarda, orta büyüklüklere tekrar tekrar dönmesini dışlamaz. Teorem bunu, geçicilikle, hemen hemen kesin olarak dışlar.
:::

::: solution exr:brp-lotka-digits
$f(0.879) - 0.879 = 8.6 \cdot 10^{-5} > 0$ ve $f(0.880) - 0.880 = -4.3 \cdot 10^{-5} < 0$ buluruz. $f(s) - s$ fonksiyonu konvekstir ve $q$'da ve $1$'de $0$'dır, dolayısıyla $[0, q)$ üzerinde pozitif, $(q, 1)$ üzerinde negatiftir. Demek ki $0.879 < q < 0.880$'dir. Bir değer daha, $f(0.8795) - 0.8795 = 2.1 \cdot 10^{-5} > 0$, $0.8795 < q < 0.880$ verir, dolayısıyla üç basamağa kadar $q = 0.880$'dir.
:::

::: solution exr:brp-dwass-founders
*Lemma.* $n$ döngüsel kaydırmadan tam $k$ tanesinin kısmi toplamları $-k$'ye ilk kez $n$'de ulaşır. $h_i$ kısmi toplamlar olsun ve yürüyüşü $h_{i+n} = h_i - k$ ile bütün $i$ tam sayılarına sürdürün. $r$ kadar kaydırma ancak ve ancak $1 \le l < n$ için $h_{r+n-l} > h_r - k$, yani $h_{r-l} > h_r$ ise iyidir. Daha önceki değerler $k, 2k, \ldots$ kadar yüksektir, dolayısıyla kaydırma ancak ve ancak $h_r$, yürüyüşün $r$'den önceki bütün değerlerinin altındaysa iyidir. Yürüyüş $+\infty$'dan gelir, $-\infty$'a gider ve her adımda en çok 1 iner. Dolayısıyla her tam sayı düzeyi için böyle yalnız bir $r$ yeri vardır: bu düzeydeki ilk zaman. $r$, $a$ düzeyindeki ilk zamansa, $r + n$, $a - k$'deki ilk zamandır. Dolayısıyla $n$ yerlik her periyotta tam $k$ ilk zaman vardır.

*Formül.* $k$ kurucuyla listenin uzunluğu $j$ adımdan sonra $k + S_j - j$'dir, dolayısıyla $N$, $S_j - j = -k$ olan ilk zamandır. @prop:brp-dwass önermesinin ispatındaki gibi $n$ tane $E_r$ olayının olasılıkları aynıdır ve $S_n - n = -k$ olayı üzerinde bunlardan tam $k$ tanesi gerçekleşir. Dolayısıyla $n \, \mathbb{P}(N = n) = k \, \mathbb{P}(S_n = n - k)$'dir.
:::

::: solution exr:brp-borel-dual
$q = e^{-m(1 - q)}$'dan $m' e^{-m'} = m q e^{-mq} = m e^{-m}$ elde ederiz. $f$'nin konveksliği gereğince $m' = m q = f'(q) < 1$'dir. @cor:brp-borel gereğince
$$ \mathbb{P}(N = n \mid N < \infty) = \frac{(m e^{-m})^n n^{n-1}}{q m \, n!} = \frac{(m' e^{-m'})^n n^{n-1}}{m' \, n!} , $$
ve bu, $m'$ için Borel dağılımıdır. $m = 2$ için $m' = 0.4064$'tür ve ortalama $\frac{1}{1 - m'} = 1.68$'dir.
:::

::: solution exr:brp-vaccination
1. $1 - q = 0.797$ ve $1 - q^3 = 0.992$.
2. Bulaştırıcı bir kişi yalnızca duyarlı kişilere bulaştırır, dolayısıyla başlangıçtaki ortalama $R_0 (1 - v)$'dir. $v \ge \frac12$ için, genel olarak $v \ge 1 - \frac{1}{R_0}$ için en çok 1'dir.
3. Ortalama $1.4$'tür. Poisson dağılımı için yineleme $q = 0.489$ verir, dolayısıyla olasılık $0.511$'dir.
:::

::: solution exr:brp-two-schools
$cM$'nin en büyük özdeğeri $1.1 c$'dir, dolayısıyla soy ancak ve ancak $c \le \frac{1}{1.1} = 0.909$ ise tükenir. $0.9$'un yerinde $a$ varken $\lambda^2 - (a + 0.5) \lambda + 0.5 a - 0.12$ polinomunun büyük kökü $1 - a - 0.5 + 0.5a - 0.12 = 0$ için 1'dedir, dolayısıyla $a = 0.76$'dır. $a \le 0.76$ için 1'deki değer negatif değildir ve köklerin toplamı en çok $1.26 < 2$'dir, dolayısıyla iki kök de en çok 1'dir.
:::

::: solution exr:brp-infinite-variance
$0 < s < t < 1$ olsun ve $g$, @lem:brp-iterates lemmasının ispatındaki fonksiyon olsun. $t$ noktasında Taylor teoremi, $f''$ artan olduğundan, $f(s) \ge f(t) + f'(t)(s - t) + \frac12 f''(s) (t - s)^2$ verir. $t \uparrow 1$ alın: $f(s) - s \ge \frac12 f''(s) (1 - s)^2$. $f(s) \ge s$ olduğundan ayrıca $\frac{1 - s}{1 - f(s)} \ge 1$'dir, dolayısıyla $g(s) \ge \frac12 f''(s)$'dir. $\mathbb{E}[\xi(\xi - 1)] = \infty$ olduğundan bu, $s \uparrow 1$ iken $\infty$'a gider. $g \ge 0$ ve $f_j(0) \to 1$ olduğundan $\frac1n \sum_{j < n} g(f_j(0))$ ortalamaları $\infty$'a gider. Bu, $\frac{1}{n \mathbb{P}(Z_n > 0)} - \frac1n \to \infty$ demektir. Hayatta kalma verildiğinde ortalama büyüklük $1/\mathbb{P}(Z_n > 0)$'dır.
:::

::: solution exr:brp-kolmogorov-rate
Şimdi $f'''$, $[0, 1)$ üzerinde $\mathbb{E}[\xi(\xi-1)(\xi-2)]$ ile sınırlıdır. Dolayısıyla $f(s) = s + \frac{\sigma^2}{2}(1 - s)^2 + O((1 - s)^3)$ ve $\frac{1 - s}{1 - f(s)} = 1 + O(1 - s)$'dir; bunlar $g(s) = \frac{\sigma^2}{2} + O(1 - s)$ verir. Teorem gereğince $j \ge 1$ için $1 - f_j(0) = \mathbb{P}(Z_j > 0) = O(1/j)$'dir. Demek ki $\frac{1}{\mathbb{P}(Z_n > 0)} = 1 + \sum_{j < n} g(f_j(0)) = \frac{\sigma^2}{2} n + O\big( 1 + \sum_{1 \le j < n} \frac1j \big)$'dir.
:::

::: solution exr:brp-growth-rate
*Üst sınır.* $\varepsilon > 0$ için Markov eşitsizliği $\mathbb{P}(Z_n > m^n e^{\varepsilon n}) \le e^{-\varepsilon n}$ verir. $n$ üzerinden toplam sonludur, dolayısıyla Borel ile Cantelli'nin birinci lemması gereğince $\limsup_n \frac1n \log Z_n \le \log m + \varepsilon$'dur.

*Alt sınır.* $m_K = \mathbb{E}[\min(\xi, K)]$ olsun; bu, $m$'ye yakınsar. $m_K > 1$ olan bir $K$ alın. Kesilmiş sürecin yavru sayısı sınırlıdır. @thm:brp-kesten-stigum gereğince, $q_K < 1$ tükenme olasılığı dışında, $m_K^n$'nin pozitif bir katı gibi büyür. $j$ kuşağının $k$ üyesi varsa, onların $k$ kesilmiş soyu bağımsızdır ve her biri gerçek soyun bir parçasıdır. Dolayısıyla $Z_j = k$ verildiğinde $A = \{\liminf_n \frac1n \log Z_n < \log m_K\}$ olayının olasılığı en çok $q_K^k$'dir. Demek ki $\mathbb{P}(A \cap \{Z_n \to \infty\}) \le \mathbb{P}(A, Z_j \ge k) + \mathbb{P}(Z_j < k, Z_n \to \infty) \le q_K^k + \mathbb{P}(Z_j < k, Z_n \to \infty)$'dur. Önce $j \to \infty$, sonra $k \to \infty$ alın: olasılık $0$'dır. Şimdi $K \to \infty$ alın.
:::

::: solution exr:brp-general-epidemic
$p_k = \int_0^\infty e^{-x} e^{-R_0 x} \frac{(R_0 x)^k}{k!} \, dx = \frac{1}{1 + R_0} \big( \frac{R_0}{1 + R_0} \big)^k$'dir; bu, ortalaması $R_0$ olan geometrik bir dağılımdır ve $f(s) = \frac{1}{1 + R_0 (1 - s)}$'dir. $f(s) = s$'nin kökleri $1$ ve $\frac{1}{R_0}$'dır. Dolayısıyla süreç $R_0 > 1$ için $1 - \frac{1}{R_0}$ olasılıkla hayatta kalır. $R_0 = 2$ için bu, $0.797$'ye karşı $0.5$'tir. Bu salgında birinci kişi, $e^{-2} = 0.135$'e karşı $\frac13$ olasılıkla kimseye bulaştırmaz. $R_0$ sayısı yalnızca ortalamadır ve risk dağılımın tamamına bağlıdır.
:::

::: solution exr:brp-progeny-gf
1. $\xi = k$ verildiğinde, $N$'nin bağımsız $N_i$ kopyalarıyla $N = 1 + N_1 + \cdots + N_k$'dir ve $N = \infty$ ve $s < 1$ için $s^N = 0$'dır. Dolayısıyla $G(s) = \sum_k p_k \, s \, G(s)^k$'dir ve $s = 1$ hâli süreklilikten çıkar. $G_n$, $Z_{n+1} = 0$ olayı üzerinde, $0, \ldots, n$ kuşaklarındaki üye sayısı için aynı fonksiyon olsun. O zaman $G_0 = s p_0 \ge 0$ ile $G_{n+1} = s f(G_n)$'dir. $x \in [0, 1]$ ile $x = s f(x)$ ise $G_0 = s f(0) \le x$'tir ve tümevarım $G_n \le x$ verir. $G_n \uparrow G$ olduğundan $G(s) \le x$'tir.
2. $\mu = \mathbb{E}[N] = \frac{1}{1 - m}$ ile $\xi$'ye göre koşullayın. $V = \operatorname{Var}(N)$ sonluysa $V = m V + \sigma^2 \mu^2$'dir, dolayısıyla $V = \frac{\sigma^2}{(1 - m)^3}$'tür. Sonluluk için $V_n$, $Z_0 + \cdots + Z_n$'nin varyansı olsun. Aynı şekilde $V_0 = 0$ ile $V_{n+1} \le m V_n + \sigma^2 \mu^2$'dir, dolayısıyla her $n$ için $V_n \le \frac{\sigma^2 \mu^2}{1 - m}$'dir. Monoton yakınsaklık gereğince $\mathbb{E}[N^2] < \infty$'dur.
:::

::: solution exr:brp-watson
1. $x = 1 - q > 0$ ve $c = \mathbb{E}[\xi(\xi - 1)]$ olsun. $f$'yi, @lem:brp-iterates lemmasının ispatındaki gibi, 1'in ötesine $1 + m(s - 1) + \frac12 c (s - 1)^2$ ile sürdürün. $q > 0$ ise Taylor teoremi $q = f(1 - x) = 1 - m x + \frac12 f''(\theta) x^2 \le 1 - mx + \frac12 c x^2$ verir. Dolayısıyla $(m - 1) x \le \frac12 c x^2$'dir ve $x$'e böleriz. $q = 0$ için $q$'nun yerine $s > 0$ noktasını kullanın ve $s \downarrow 0$ alın: $f(0) = 0 \le 1 - m + \frac12 c$.
2. Burada $s \ge q$ için $f''(s) = m^2 e^{-m(1 - s)} \ge m^2 e^{-m(1 - q)} = m^2 q$'dur. Aynı formül $\varepsilon x \ge \frac12 m^2 q x^2$ verir, dolayısıyla
$$ \frac{2}{m^2} \le \frac{1 - q}{\varepsilon} \le \frac{2}{m^2 q} . $$
$s < 1$ için $e^{-m(1 - s)}$ değeri daha büyük bir $m$ için daha küçüktür, dolayısıyla $q$, $m$'ye göre azalır. Demek ki $1 < m \le 2$ için $q$ sayısı en az $m = 2$'deki $0.2032$ değeridir. Şimdi sağdaki eşitsizlik $\varepsilon \downarrow 0$ iken $1 - q \to 0$ verir. Dolayısıyla iki sınır da 2'ye yakınsar.
3. $c = \sigma^2 + m^2 - m = 2.7107$'dir ve sınır $0.107$'dir. Gerçek değer $0.120$'dir. Demek ki ad yaklaşık sekizde bir şansla hayatta kalır ve 1 kökü bunu gizler.
:::

::: solution exr:brp-dying-lines
1. Sonlu bir $t$ ağacının olasılığı $\prod_v p_{c(v)}$'dir. Düğümlerin sayısı $1 + \sum_v c(v)$'dir, dolayısıyla $\prod_v q^{c(v) - 1} = q^{-1}$'dir. Demek ki tükenme verildiğinde $t$'nin olasılığı, $\frac1q \prod_v p_{c(v)}$, $\prod_v p_{c(v)} q^{c(v) - 1}$'dir. $f(q)/q = 1$ olduğundan $p_k q^{k-1}$ sayıları bir dağılımdır ve üreten fonksiyonları $f(qs)/q$'dur. Dolayısıyla bütün sonlu ağaçların olasılıkları bu dallanma sürecininkilerdir ve olasılıkların toplamı 1 olduğundan bu süreç hemen hemen kesin olarak tükenir.
2. Ortalama $f'(q)$'dur. Konveks $f(s) - s$ fonksiyonu $q$'da ve $1$'de $0$, arada negatiftir ve kesin konvekstir, dolayısıyla $f'(q) < 1$'dir. Lotka dağılımı için $f'(q) = 0.871$'dir.
3. Ortalama $0.871$ oğullu aileler gibi görünürler ve daha çok adamın oğlu yoktur: $0.498$ yerine $p_0/q = 0.566$. Böyle kayıtlardan bütün adların tükenmesi gerektiği sonucuna varılırdı.
:::

::: solution exr:brp-compute
Yineleme $q = 0.879662$ verir. 1 tohumuyla ve 1000 sınırıyla simülasyonda 88 061 tükenmiş soy, yani $0.8806$ oranı vardır. Bu oran $\mathbb{P}(Z_{50} = 0) = f_{50}(0) = 0.8796$'ya yakın olmalıdır; bu da $q$'dan yalnızca $0.0001$ küçüktür. Oranın standart sapması $\sqrt{0.8796 \cdot 0.1204/10^5} = 0.0010$'dur ve oran böyle bir sapma kadar uzaktadır. Program 10 247 soyu, sınırın üstünde oldukları için, 50. kuşaktan önce durdurdu. Bunların her biri $q^{1000} < 10^{-55}$'ten küçük bir olasılıkla tükenir, dolayısıyla sınır hiçbir şeyi değiştirmez.
:::

::: solution exr:brp-lean-chord
$s = (1 - s) \cdot 0 + s \cdot 1$ yazın ve `ConvexOn`'un tanımındaki eşitsizliği kullanın.

```lean
import Mathlib

theorem below_chord (f : ℝ → ℝ) (hf : ConvexOn ℝ (Set.Icc 0 1) f)
    {s : ℝ} (hs : s ∈ Set.Icc (0 : ℝ) 1) :
    f s ≤ (1 - s) * f 0 + s * f 1 := by
  have h := hf.2 (x := 0) (y := 1) (by simp) (by simp)
    (sub_nonneg.2 hs.2) hs.1 (by ring)
  simpa [smul_eq_mul] using h
```
:::
