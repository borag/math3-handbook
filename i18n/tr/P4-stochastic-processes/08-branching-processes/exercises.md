---
title: "Alıştırmalar"
source: content/P4-stochastic-processes/08-branching-processes/exercises.md
source_hash: "bc25402e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:brp-one-quarter {level=1}
$p_0 = \frac14$ ve $p_2 = \frac34$ olsun. $q$ tükenme olasılığını ve $n = 1, 2, 3$ için $\mathbb{P}(Z_n = 0)$'ı bulun.
:::

::: exercise exr:brp-moments {level=1}
$\sigma^2 < \infty$ olsun. $\operatorname{Var}(Z_{n+1}) = \sigma^2 m^n + m^2 \operatorname{Var}(Z_n)$ olduğunu göstermek için $Z_n$'ye göre koşullayın ve bu indirgeme bağıntısını çözün. Lotka dağılımı ($m = 1.1451$, $\sigma^2 = 2.5445$) için $Z_{10}$'un ortalamasını ve standart sapmasını hesaplayın. Bunları $\mathbb{P}(Z_{10} = 0) = 0.8465$ ile karşılaştırın.
:::

::: exercise exr:brp-lotka-mean {level=1}
Lotka dağılımının ortalamasını @sec:brp-opening içindeki tablodan hesaplayın. Bir erkek çocuk, birçok ailenin bir kuşağındaki bütün oğullar arasından rastgele seçilirse, ortalama kaç erkek kardeşi vardır?
:::

::: exercise exr:brp-gf-criticality {level=2}
$p_1 < 1$ ve $K \ge 1$ olsun.

1. Her $s \in [0, 1)$ için $f_n(s) \to q$ olduğunu gösterin.
2. Üreten fonksiyonlardan $\mathbb{P}(1 \le Z_n \le K) \to 0$ olduğunu çıkarın.
3. Bu, @thm:brp-criticality teoreminin hangi parçasını ispatlar ve hangi parçası eksiktir?
:::

::: exercise exr:brp-lotka-digits {level=2}
Lotka dağılımının tükenme olasılığını üç basamağa kadar bulun ve basamakların doğru olduğunu ispatlayın. Bir hesap makinesi kullanabilirsiniz, ama yalnızca $f$'nin sonlu sayıda değeri için.
:::

::: exercise exr:brp-dwass-founders {level=2}
Bir süreç $k$ kurucuyla başlar. Döngü lemmasını, toplamı $-k$ olan $x_i \ge -1$ tam sayılarına genişletin ve $N$ toplam soyunun $n \ge k$ için $\mathbb{P}(N = n) = \frac kn \, \mathbb{P}(S_n = n - k)$'yi sağladığını gösterin.
:::

::: exercise exr:brp-borel-dual {level=2}
Yavrular, ortalaması $m > 1$ olan Poisson dağılımlı olsun ve $m' = mq$ olsun. $m' < 1$ olduğunu ve $N < \infty$ verildiğinde $N$'nin dağılımının, parametresi $m'$ olan Borel dağılımı olduğunu gösterin. $m = 2$ için, bir soy tükenirse ortalama kaç üyesi vardır?
:::

::: exercise exr:brp-vaccination {level=2}
Bir hastalık için Reed-Frost modelinde $R_0 = 2$'dir ve kasaba büyüktür.

1. Tek bir vakadan ve üç vakadan başlayan büyük bir salgının olasılığını bulun.
2. Kasabanın rastgele seçilen bir $v$ oranı ilk vakadan önce bağışıktır. Hangi $v$ için büyük bir salgın olanaksızdır? Bu $v$'yi genel bir $R_0 > 1$ için bulun.
3. $v = 0.3$ için tek bir vakadan başlayan büyük bir salgın ne kadar olasıdır?
:::

::: exercise exr:brp-two-schools {level=2}
@ex:brp-two-types örneğinde bütün temaslar bir $c \in (0, 1)$ çarpanıyla azaltılır; böylece ortalama matrisi $cM$ olur. Hangi $c$ için soy kesin olarak tükenir? Yalnızca 1 grubunun içindeki temasları, yani $0.9$ elemanını, azaltabildiğinizi varsayın. Hangi değere inmelidir?
:::

::: exercise exr:brp-infinite-variance {level=3}
$m = 1$, $p_1 < 1$ ve $\sigma^2 = \infty$ olsun. $n \, \mathbb{P}(Z_n > 0) \to 0$ ve $\mathbb{E}[Z_n \mid Z_n > 0] / n \to \infty$ olduğunu gösterin.
:::

::: exercise exr:brp-kolmogorov-rate {level=3}
$m = 1$, $\sigma^2 > 0$ ve $\mathbb{E}[\xi^3] < \infty$ olsun. @thm:brp-kolmogorov-critical teoremini şuna keskinleştirin:
$$ \frac{1}{\mathbb{P}(Z_n > 0)} = \frac{\sigma^2}{2} \, n + O(\log n) . $$
:::

::: exercise exr:brp-growth-rate {level=3}
$\mathbb{E}[\xi \log^+ \xi]$ üzerinde hiçbir koşul olmadan $1 < m < \infty$ olsun. Hayatta kalma hâlinde hemen hemen kesin olarak $\frac1n \log Z_n \to \log m$ olduğunu gösterin. Alt sınır için $\xi$'nin yerine $\min(\xi, K)$ koyun ve hayatta kalma hâlinde $Z_j \to \infty$ olduğunu kullanın.
:::

::: exercise exr:brp-general-epidemic {level=3}
Farklı bir salgında her kişi, dağılımı ortalaması 1 olan üstel dağılım olan rastgele bir $L$ süresi boyunca bulaştırıcıdır. $L$ verildiğinde, bu kişinin başlangıçta bulaştırdığı kişi sayısı, ortalaması $R_0 L$ olan bir Poisson değişkenidir. Yavru dağılımını ve dallanma sürecinin hayatta kalma olasılığını bulun. $R_0 = 2$ için Reed-Frost modeliyle karşılaştırın. Aynı $R_0$ neden farklı bir risk verir?
:::

::: exercise exr:brp-progeny-gf {level=3}
$0 \le s \le 1$ için $G(s) = \sum_{n \ge 1} \mathbb{P}(N = n) s^n$ olsun.

1. $G(s) = s f(G(s))$ olduğunu ve $G(s)$'nin $x = s f(x)$'in en küçük $x \in [0, 1]$ kökü olduğunu gösterin.
2. $m < 1$ ve $\sigma^2 < \infty$ olsun. $\operatorname{Var}(N) = \frac{\sigma^2}{(1 - m)^3}$ olduğunu gösterin.
:::

::: exercise exr:brp-watson {level=4 source=watson1875}
Watson, Galton'ın sorusunu $f(s) = s$ denklemine indirgedi ve 1 kökünü aldı [@watson1875]. Bu alıştırma, ortalama 1'in yalnızca biraz üstündeyken bu yolla ne kadar kaybedilebileceğini ölçer.

1. $m > 1$ ve $\sigma^2 < \infty$ olsun. $1 - q \ge \frac{2(m - 1)}{\mathbb{E}[\xi(\xi - 1)]}$ olduğunu gösterin.
2. Yavrular, ortalaması $1 + \varepsilon$ olan Poisson dağılımlı olsun. $\varepsilon \downarrow 0$ iken $\frac{1 - q}{\varepsilon} \to 2$ olduğunu gösterin.
3. Birinci maddenin sınırını Lotka dağılımı için gerçek $1 - q$ ile karşılaştırın.
:::

::: exercise exr:brp-dying-lines {level=4 source=kendall1966}
Kendall, konunun 1873'ten beri bir tarihini yazdı [@kendall1966]. Galton'ın sorusu yok olan adlar hakkındaydı. Öyleyse yalnızca tükenen soylara bakın. $m > 1$, $p_0 > 0$ ve $q$ tükenme olasılığı olsun.

1. Tükendiği verildiğinde bir soyun, yavru üreten fonksiyonu $\hat f(s) = f(qs)/q$ olan bir dallanma süreci olduğunu gösterin.
2. Bu sürecin kritik altı olduğunu gösterin ve Lotka dağılımı için ortalamasını bulun.
3. Biri yalnızca tükenmiş adları incelerse kayıtlardaki aileler nasıl görünür?
:::

::: exercise exr:brp-compute {level=2 compute=true}
Lotka dağılımının tükenme olasılığını @alg:brp-extinction yinelemesiyle hesaplayın. Sonra @alg:brp-simulate ile $10^5$ soy simüle edin ve 50 kuşak sonra tükenmiş olanların oranını bulun. Bu oran hangi sayıya yakın olmalıdır ve ne kadar yakın? Bir kuşağın büyüklüğündeki sınır zararsız mıdır?
:::

::: exercise exr:brp-lean-chord {level=2 lean=true}
$f$ üreten fonksiyonu $[0, 1]$ üzerinde konvekstir, dolayısıyla $f(s) \le p_0 + (1 - p_0) s$'dir. $[0, 1]$ üzerinde konveks bir fonksiyonun kirişinin altında kaldığını Lean'de, `ConvexOn` ile, ispatlayın:

```lean
import Mathlib

theorem below_chord (f : ℝ → ℝ) (hf : ConvexOn ℝ (Set.Icc 0 1) f)
    {s : ℝ} (hs : s ∈ Set.Icc (0 : ℝ) 1) :
    f s ≤ (1 - s) * f 0 + s * f 1 := by
  sorry
```
:::
