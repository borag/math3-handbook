---
title: "Alıştırmalar"
source: content/P4-stochastic-processes/04-mixing-first-look/exercises.md
source_hash: "0c540cff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mixt-three-values {level=1}
$\mu = (\frac12, \frac13, \frac16)$, $\{1, 2, 3\}$ üzerinde bir dağılım, $\nu$ de düzgün dağılım olsun. $d_{TV}(\mu, \nu)$'yü, @eq:mixt-tv içindeki maksimuma ulaşılan bir olayı ve $\mu$ ile $\nu$'nün $\mathbb{P}(X \ne Y) = d_{TV}(\mu, \nu)$ olan bir $(X, Y)$ bağlaşımını bulun.
:::

::: exercise exr:mixt-lazy-weight {level=1}
$P$ indirgenemez, $0 < \delta < 1$ ve $P_\delta = \delta I + (1 - \delta) P$ olsun.

1. $P_\delta$'nın indirgenemez ve aperiyodik olduğunu, durağan dağılımının $P$'ninki olduğunu gösterin.
2. $P$, $\{0, 1\}$ üzerinde her adımda durumunu değiştiren zincir olsun. $P_\delta$ için $d(t)$'yi bulun. Hangi $\delta$ en iyisidir?
:::

::: exercise exr:mixt-two-states {level=1}
$S = \{0, 1\}$ ve, $a, b \in (0, 1]$ olmak üzere, $P(0, 1) = a$ ve $P(1, 0) = b$ olsun. $d(t)$ ve $\bar d(t)$'yi bulun. $d$ hangi $a, b$ için kesin azalandır, hangileri için sabittir?
:::

::: exercise exr:mixt-not-submultiplicative {level=2}

1. Her zincir için $d(2t) \le 2 d(t)^2$ olduğunu gösterin.
2. @exr:mixt-two-states alıştırmasını kullanarak, bunun her $t$ için bir eşitlik olduğu zincirler bulun. Demek ki $d(s + t) \le d(s) \, d(t)$ genel olarak yanlıştır.
:::

::: exercise exr:mixt-biased-cube {level=2}
$0 < p < 1$ olsun. Her adımda $\{0, 1\}^n$'nin bir durumunun $n$ koordinatından birini düzgün olarak seçin ve değerinin yerine $p$ olasılıkla $1$, $1 - p$ olasılıkla $0$ koyun. Durağan dağılımı bulun ve $d(t) \le s(t) \le n (1 - \frac1n)^t$ olduğunu gösterin. Zincir tembel midir?
:::

::: exercise exr:mixt-odd-cycle {level=2}
Tek sayı olan $n \ge 3$ için $\mathbb{Z}_n$ üzerinde her zaman hareket eden yürüyüşü düşünün. Özdeğerlerini, $\gamma$'yı ve $\gamma_*$'ı bulun. $n = 21$ için gevşeme zamanını tembel yürüyüşünkiyle karşılaştırın. Hangisi daha küçüktür ve neden?
:::

::: exercise exr:mixt-tree {level=2}
Kökün iki çocuğunun olduğu, son düzeyin üstündeki her köşenin iki çocuğunun olduğu ve toplam $n \ge 7$ köşesi olan bir ikili ağaç alın. Üzerindeki tembel yürüyüş için $t_{\mathrm{mix}}(\frac14) \ge \frac{n - 2}{2}$ olduğunu gösterin. Bunu iki köşe arasındaki en büyük uzaklıkla karşılaştırın.
:::

::: exercise exr:mixt-cliques {level=2}
Her biri $n \ge 2$ köşeli iki tam çizgeyi tek bir ayrıtla birleştirin. Tembel yürüyüş için $\Phi_* = \frac{1}{2(n^2 - n + 1)}$ olduğunu gösterin. Bir kliği bölen kümeleri ayrıca ele alın.
:::

::: exercise exr:mixt-depth {level=2}
@ex:mixt-two-modes örneğindeki hedefte $6$ sabitinin yerine $\beta > 0$ koyun. $t_{\mathrm{mix}}(\frac14) \ge \frac12 e^\beta$ olduğunu gösterin.
:::

::: exercise exr:mixt-eulerian {level=2}
@eq:mixt-eulerian indirgeme bağıntısını ispatlayın. $n - 1$ kartlık bir destenin en altına $c \in \{1, \ldots, n\}$ sayısını taşıyan yeni bir kart koyun; $c$'den başlayan eski sayılar bir artsın. Kaç $c$ için yükselen dizilerin sayısı aynı kalır?
:::

::: exercise exr:mixt-torus {level=3}
$n \ge 3$ ve $m \ge 1$ olsun. $\mathbb{Z}_n^m$ üzerindeki bir yürüyüşün her adımında $m$ koordinattan birini düzgün olarak seçin ve ona $\mathbb{Z}_n$ üzerindeki tembel yürüyüşün bir adımını yaptırın. Şunu gösterin:
$$ t_{\mathrm{mix}}(\tfrac14) \le \Big\lceil \frac{m n^2}{2} \Big\rceil \lceil \log_2 (4m) \rceil . $$
$\lceil m n^2/2 \rceil$ adımlık bloklara bakın.
:::

::: exercise exr:mixt-separation {level=3}

1. $0 < c < 1$ olmak üzere, bütün $x, y$ için $P(x, y) \ge c \, \pi(y)$ olsun. Her başlangıç için $\mathbb{P}_x(\tau > t) = (1 - c)^t$ olan bir güçlü durağanlık zamanı kurun.
2. Zincir tersinir olsun. $s(2t) \le 1 - (1 - \bar d(t))^2$ olduğunu gösterin. $P^{2t}(x, y)/\pi(y)$'yi $t$ anındaki durum üzerinden bir toplam olarak yazın.
:::

::: exercise exr:mixt-random-to-top {level=3}
Üstten rastgele yere karmanın tersi, düzgün seçilen bir kartı alıp en üste koyar. $1, \ldots, n$ sırasıyla başlayın ve $M$, $t$ adımda seçilen farklı kartların sayısı olsun.

1. Bir $\sigma$ sırası için $\ell(\sigma)$, $\sigma$'nın son $\ell$ kartının sayıları artan olacak biçimdeki en büyük $\ell$ olsun. $q_\ell = \sum_{m \ge n - \ell} \mathbb{P}(M = m) \, (n - m)!$ olmak üzere, $t$ adımdan sonra $\sigma$'nın olasılığının $\frac{1}{n!} q_{\ell(\sigma)}$ olduğunu gösterin.
2. Üstten rastgele yere karma için şunu çıkarın:
$$ d(t) = \frac12 \sum_{\ell = 1}^{n - 1} \Big( \frac{1}{\ell!} - \frac{1}{(\ell + 1)!} \Big) |q_\ell - 1| + \frac{1}{2 \, n!} |q_n - 1| . $$
$n = 52$ için bir program $d(178) \approx 0.251$ ve $d(179) \approx 0.246$ bulur.
:::

::: exercise exr:mixt-l2 {level=3}
$P$ indirgenemez ve tersinir olsun.

1. $4 \, d_{TV}(P^t(x, \cdot), \pi)^2 \le \sum_{j = 2}^N \lambda_j^{2t} f_j(x)^2$ olduğunu gösterin.
2. $\{0, 1\}^n$ üzerindeki tembel yürüyüş için $d(t) \le \frac12 \sqrt{\exp(n e^{-2t/n}) - 1}$ olduğunu çıkarın. Bunu $t = \frac12 n \log n + \frac34 n$'de hesaplayın ve bağlaşım sınırıyla ve kesin değerlerle, yani $n = 20$ için $39$ ve $n = 100$ için $275$ ile karşılaştırın.
:::

::: exercise exr:mixt-test-function {level=3}
$P$ indirgenemez ve tersinir olsun.

1. Sabit olmayan bütün $f$ fonksiyonları üzerinden $\gamma = \min \frac{\mathcal{E}(f)}{\pi(f^2) - \pi(f)^2}$ olduğunu gösterin.
2. $n$ çift sayı olmak üzere, $\mathbb{Z}_n$ üzerindeki tembel yürüyüş için $f(x)$, $x$'in $0$'a uzaklığı olsun. $\gamma \le \frac{12}{n^2 + 8}$ olduğunu gösterin. $n = 20$ için bunu gerçek aralıkla ve $2 \Phi_*$ sınırıyla karşılaştırın.
:::

::: exercise exr:mixt-bayer-diaconis {level=4 source=bayerdiaconis1992}
@prop:mixt-bayer-diaconis önermesindeki, bir sıranın olasılığını veren formülü ispatlayın. $a = 2^k$ olsun.

1. $k$ ters iki desteli karmanın dağılımının şu tek adımınkiyle aynı olduğunu gösterin: her karta, bağımsız olarak, $\{0, \ldots, a - 1\}$ içinde düzgün dağılımlı bir sayı verin ve kartları sayılarına göre sıralayın. Sayıları eşit olan kartlar sıralarını korur.
2. $\sigma$, $i$. yerdeki kartın $i + 1$. yerdekinden büyük olduğu $e$ tane $i < n$ yeri olan bir sıra olsun. $\sigma$'yı veren sayı listelerini sayın.
3. $e$, ters permütasyonun yükselen dizilerinin sayısında kendini nasıl gösterir? İspatı bitirin.
:::

::: exercise exr:mixt-cheeger-sharp {level=4 source=levin2017}
$P$ indirgenemez ve tersinir olsun.

1. @thm:mixt-cheeger teoreminin ispatını yeniden okuyun ve daha keskin olan $\gamma \ge 1 - \sqrt{1 - \Phi_*^2}$ sınırını elde edin.
2. $c > 0$ ve $\alpha < 2$ olan hiçbir $\gamma \ge c \, \Phi_*^\alpha$ sınırının bütün zincirler için geçerli olmadığını gösterin.
3. $m$ ayrıtı olan, ilmeksiz ve bağlantılı bir çizge üzerindeki tembel yürüyüşü alın. $\Phi_* \ge \frac{1}{2m}$ ve $t_{\mathrm{mix}}(\frac14) \le \lceil 8 m^2 \log(8m) \rceil$ olduğunu gösterin. Demek ki hiçbir çizge, büyüklüğünün bir polinomundan daha yavaş değildir.
:::

::: exercise exr:mixt-compute {level=2 compute=true}
@eq:mixt-bd-distance toplamını kesin kesirlerle hesaplayın.

1. $n = 52$ ve $k = 1, \ldots, 12$ için $d(k)$'yi bulun. Son adımlarda hangi çarpanla düşer?
2. 32 kartlık bir deste için kaç iki desteli karma $d$'yi $\frac14$'e ya da daha aşağısına indirir; $104$ farklı kartı olan iki deste için kaç tane?
:::

::: exercise exr:mixt-lean-tv {level=2 lean=true}
Mathlib'de toplam varyasyon uzaklığı `MeasureTheory.tvDist` olarak vardır. Lean'de onun simetrik olduğunu ve bir üçüncüye uzaklıkları en çok $\varepsilon$ olan iki dağılımın birbirine uzaklığının en çok $2 \varepsilon$ olduğunu ispatlayın. İkinci ifade $\bar d(t) \le 2 d(t)$ eşitsizliğidir.

```lean
import Mathlib.MeasureTheory.Measure.TotalVariation.Defs
open MeasureTheory

example {S : Type*} [MeasurableSpace S] (μ ν : Measure S) :
    tvDist μ ν = tvDist ν μ := by
  sorry

example {S : Type*} [MeasurableSpace S] (μ ν π : Measure S) [IsProbabilityMeasure π]
    (ε : ℝ) (hμ : tvDist μ π ≤ ε) (hν : tvDist ν π ≤ ε) : tvDist μ ν ≤ 2 * ε := by
  sorry
```
:::
