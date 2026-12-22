---
title: Alıştırmalar
source: content/P1-probability/03-random-variables/exercises.md
source_hash: "600de234"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rv-cdf-die {level=1}
$X$, hilesiz bir zarın gösterdiği sayı olsun.

1. Bütün gerçek $x$ için $F_X(x)$ değerini bulun ve grafiğini çizin.
2. $F_X$ ile $\mathbb{P}(2 < X \le 4)$, $\mathbb{P}(X < 3.5)$ ve $\mathbb{P}(X \ge 5)$ değerlerini bulun.
3. $Y = \lvert X - 3 \rvert$ için olasılık kütle fonksiyonunu ve dağılım fonksiyonunu bulun.
:::

::: exercise exr:rv-density-constant {level=1}
$0 \le x \le 2$ için $f(x) = c x^2$ ve başka her yerde $f(x) = 0$ olsun.

1. $f$ bir yoğunluk olacak şekilde $c$ sabitini bulun.
2. Bu yoğunluğa sahip bir $X$ rastgele değişkeninin dağılım fonksiyonu $F$'yi bulun.
3. $\mathbb{P}(X > 1)$, $\mathbb{P}(X = 1)$ değerlerini ve $X$'in ortancasını bulun.
:::

::: exercise exr:rv-events-preimage {level=1}
Hilesiz bir zar atın. Yani $\Omega = \{1, 2, \ldots, 6\}$ olsun ve düzgün olasılık alın. $X(\omega) = (\omega - 3)^2$ olsun.

1. $X$'in değerlerini listeleyin ve olasılık kütle fonksiyonunu bulun.
2. $\{X \le 1\}$, $\{X = 4\}$ ve $\{X \in (0.5, 5)\}$ olaylarını $\Omega$'nın alt kümeleri olarak yazın ve olasılıklarını bulun.
3. $\{X \in B\} = \{1, 5\}$ olacak şekilde bir Borel kümesi $B$ bulun. $\{X \in B\} = \{1\}$ olacak şekilde bir Borel kümesi $B$ var mıdır?
:::

::: exercise exr:rv-cdf-check {level=1}
Aşağıdaki fonksiyonlardan hangileri dağılım fonksiyonudur? Dağılım fonksiyonu olan her biri için sıçramaları bulun ve yoğunluğu olup olmadığını söyleyin.

1. $F(x) = \frac{1}{1 + e^{-x}}$.
2. $x \le 0$ için $F(x) = 0$ ve $x > 0$ için $F(x) = 1$.
3. $F(x) = \frac12 + \frac{1}{\pi} \arctan x$.
4. $x < 0$ için $F(x) = 0$, $0 \le x < 1$ için $F(x) = \frac{1 + x}{4}$ ve $x \ge 1$ için $F(x) = 1$.
5. $F(x) = e^{-e^{-x}}$.
:::

::: exercise exr:rv-pmf-constant {level=1}
$k = 1, 2, 3, \ldots$ için $p(k) = \frac{c}{k(k + 1)}$ olsun.

1. $p$ bir olasılık kütle fonksiyonu olacak şekilde $c$'yi bulun. $\frac{1}{k(k+1)} = \frac1k - \frac{1}{k+1}$ eşitliğini kullanın.
2. $p$ olasılık kütle fonksiyonuna sahip bir $X$ rastgele değişkeni için her $n \ge 1$ olmak üzere $\mathbb{P}(X \ge n)$ değerini bulun.
3. $\mathbb{P}(X \le n) \ge 0.99$ koşulunu sağlayan en küçük $n$'yi bulun.
:::

::: exercise exr:rv-linear-density {level=2}
$X$'in dağılım fonksiyonu $F_X$ olsun ve $a < 0$ olmak üzere $Y = aX + b$ olsun.

1. $F_Y(y) = 1 - \mathbb{P}\big(X < \frac{y - b}{a}\big)$ olduğunu gösterin ve bunu $F_X$ ve soldan bir limitle yazın.
2. $X$'in sürekli bir yoğunluğu $f_X$ olsun. Her $a \ne 0$ için $f_Y(y) = \frac{1}{\lvert a \rvert} f_X\big(\frac{y - b}{a}\big)$ ifadesinin $Y$'nin bir yoğunluğu olduğunu gösterin.
3. Bütün $x$ için $f(-x) = f(x)$ ise $f$ yoğunluğu simetriktir. Bu durumda $X$ ile $-X$'in aynı dağılıma sahip olduğunu gösterin.
:::

::: exercise exr:rv-square-density {level=2}
$X$'in $\mathbb{R}$ üzerinde sürekli bir yoğunluğu $f_X$ olsun ve $Y = X^2$ olsun.

1. $y \ge 0$ için $F_Y(y) = F_X(\sqrt y) - F_X(-\sqrt y)$ olduğunu gösterin.
2. $Y$'nin şu yoğunluğa sahip olduğunu gösterin:
$$ f_Y(y) = \frac{f_X(\sqrt y) + f_X(-\sqrt y)}{2 \sqrt y} \quad \text{şu değerler için: } y > 0 , $$
ve $y \le 0$ için $f_Y(y) = 0$ olduğunu da gösterin. Bunun @ex:rv-square örneğindeki sonucu verdiğini kontrol edin.
3. $T$ hızı 1 olan üstel dağılımlı ise $T^2$'nin yoğunluğunu bulun. Burada $f_T$'nin 0'da bir sıçraması vardır. 2. maddedeki formülün $y > 0$ için neden yine de geçerli olduğunu açıklayın.
:::

::: exercise exr:rv-max-uniforms {level=2}
$U_1, \ldots, U_n$ bağımsız rastgele değişkenler olsun ve her biri $[0, 1]$ üzerinde düzgün olsun. $M = \max(U_1, \ldots, U_n)$ ve $L = \min(U_1, \ldots, U_n)$ olsun.

1. $\{M \le x\} = \{U_1 \le x\} \cap \cdots \cap \{U_n \le x\}$ olduğunu gösterin ve $F_M$'yi ve $M$'nin bir yoğunluğunu bulun.
2. $F_L$'yi ve $L$'nin bir yoğunluğunu bulun. $\{L > x\}$ olayını kullanın.
3. $n = 10$ için $\mathbb{P}(M > 0.9)$ ve $\mathbb{P}(L > 0.1)$ değerlerini bulun.
4. $n = 1, 2, 5$ için $M$'nin yoğunluklarını çizin. $n$ büyürken olasılık nereye kayar?
:::

::: exercise exr:rv-products {level=2}
$X$ ve $Y$, aynı olasılık uzayında tanımlı rastgele değişkenler olsun.

1. $\{X^2 \le y\}$ olayını $\{X \le x\}$ ve $\{X < x\}$ biçimindeki olaylarla yazarak $X^2$'nin bir rastgele değişken olduğunu gösterin.
2. $XY$'nin bir rastgele değişken olduğunu gösterin. $XY = \frac14 \big( (X + Y)^2 - (X - Y)^2 \big)$ eşitliğini ve @prop:rv-sums önermesini kullanın.
3. Her $\omega$ için $Y(\omega) \ne 0$ olsun. $X / Y$'nin bir rastgele değişken olduğunu gösterin.
:::

::: exercise exr:rv-broken-stick {level=2}
Uzunluğu 1 olan bir çubuk, $[0, 1]$ üzerinde düzgün olan bir $U$ noktasında kırılıyor. $S$ kısa parçanın uzunluğu, $L = 1 - S$ ise uzun parçanın uzunluğu olsun.

1. $S$'nin $[0, \frac12]$ üzerinde ve $L$'nin $[\frac12, 1]$ üzerinde düzgün olduğunu gösterin.
2. $R = S / L$ oranının dağılım fonksiyonunu ve bir yoğunluğunu bulun.
3. $R$'nin ortancasını bulun. Bu, $S$ ve $L$'nin ortancalarının oranı mıdır?
:::

::: exercise exr:rv-lean-cdf-limits {level=2 lean=true}
Mathlib'de $\mathbb{R}$ üzerindeki bir olasılık, `IsProbabilityMeasure μ` örneğine sahip bir `μ : Measure ℝ` ölçüsüdür ve `ProbabilityTheory.cdf μ` onun dağılım fonksiyonudur. Aşağıdaki iki ifadeyi ispatlayın. Birincisi @thm:cdf-properties teoreminin 3. maddesidir. `ProbabilityTheory.tendsto_cdf_atTop` ve `ProbabilityTheory.tendsto_cdf_atBot` ifadelerine bakın. İkincisi için birinci limiti 1'in bir komşuluğuyla kullanın.

```lean
open MeasureTheory ProbabilityTheory Filter Topology

example (μ : Measure ℝ) [IsProbabilityMeasure μ] :
    Tendsto (cdf μ) atTop (𝓝 1) ∧ Tendsto (cdf μ) atBot (𝓝 0) := by
  sorry

example (μ : Measure ℝ) [IsProbabilityMeasure μ] :
    ∃ x : ℝ, 1 / 2 < cdf μ x := by
  sorry
```

Bu bölümün hangi teoremi, ikinci ifadedeki $x$ noktasının $F^{-1}(\frac12)$ ortancası için bir üst sınır verdiğini söyler?
:::

::: lean exr:rv-lean-cdf-limits
:::

::: exercise exr:rv-ecdf-compute {level=2 compute=true}
Kantil dönüşümüyle $F(x) = 1 - e^{-x}$ dağılım fonksiyonuna sahip $n$ bekleme süresi üreten ve bunların ampirik dağılım fonksiyonunun $F$'ye uzaklığını, yani $D_n = \sup_x \lvert F_n(x) - F(x) \rvert$ değerini hesaplayan bir program yazın.

1. $n = 10, 100, \ldots, 10^5$ için $D_n$ ve $\sqrt{n} \, D_n$ değerlerini hesaplayın. @sec:rv-quantiles kısmındaki tabloyla karşılaştırın.
2. Bilerek bir hata yapın: $-\ln(1 - u)$ yerine $-\frac12 \ln(1 - u)$ kullanın. $n$ büyürken $D_n$'e ne olur? Limitini elle bulun.
3. $F_n - F$ farkını yalnızca örnek noktalarında ve onların hemen solunda hesaplamanın neden yeterli olduğunu açıklayın.
:::

::: exercise exr:rv-cdf-determines {level=3}
$X$ ve $Y$ aynı $F$ dağılım fonksiyonuna sahip olsun.

1. Sınırlı ya da sınırsız, açık, kapalı ya da yarı açık her $I$ aralığı için $\mu_X(I) = \mu_Y(I)$ olduğunu gösterin. @sec:rv-distribution-functions kısmındaki aralık formüllerini kullanın.
2. Aralıkların her sonlu birleşimi $A$ için $\mu_X(A) = \mu_Y(A)$ olduğunu gösterin.
3. Olasılığın sürekliliğini kullanarak her açık $O \subseteq \mathbb{R}$ kümesi için $\mu_X(O) = \mu_Y(O)$ olduğunu gösterin.
:::

::: exercise exr:rv-probability-integral {level=3}
$X$'in sürekli bir dağılım fonksiyonu $F$ olsun.

1. Her $u \in (0, 1)$ için $\mathbb{P}(F(X) \le u) = u$ olduğunu gösterin. İpucu: $F(x) = u$ olan en büyük nokta $x$ olsun.
2. $F(X)$'in $[0, 1]$ üzerinde düzgün olduğu sonucunu çıkarın.
3. $X$, hilesiz bir madenî paranın bir atışındaki tura sayısı olsun. Yani tura için $X = 1$, yazı için $X = 0$ olsun. $F(X)$'in dağılımını bulun ve düzgün olmadığını gösterin.
:::

::: exercise exr:rv-jumps-countable {level=3}
$F$ bir dağılım fonksiyonu olsun.

1. Her $n \ge 1$ için $F$'nin büyüklüğü $\frac1n$'den fazla olan en çok $n$ sıçramaya sahip olduğunu gösterin.
2. $F$'nin sürekli olmadığı noktalar kümesinin sonlu ya da sayılabilir olduğu sonucunu çıkarın.
3. Sıçramaları bütün rasyonel sayılarda olan bir dağılım fonksiyonu verin.
:::

::: exercise exr:rv-halflines-other {level=3}
$(\Omega, \mathcal{F})$ bir ölçülebilir uzay ve $X : \Omega \to \mathbb{R}$ bir fonksiyon olsun.

1. $X$'in ancak ve ancak her $x \in \mathbb{R}$ için $\{X < x\} \in \mathcal{F}$ ise ölçülebilir olduğunu gösterin.
2. Aynısını $\{X < x\}$ yerine $\{X > x\}$ ile gösterin.
3. Her rasyonel sayı $q$ için $\{X \le q\} \in \mathcal{F}$ olduğunu bilmenin yeterli olduğunu gösterin.
:::

::: exercise exr:rv-quantile-properties {level=3}
$F$ bir dağılım fonksiyonu ve $F^{-1}$ onun kantil fonksiyonu olsun.

1. $F^{-1}$'in azalmayan ve soldan sürekli olduğunu gösterin.
2. $0 < F(x) < 1$ olan her $x$ için $F^{-1}(F(x)) \le x$ olduğunu gösterin ve eşitsizliğin kesin olduğu bir örnek bulun.
3. Bütün $u \in (0, 1)$ için $F(F^{-1}(u)) = u$ eşitliğinin ancak ve ancak $F$ sürekli ise sağlandığını gösterin.
4. $X$'in dağılım fonksiyonu $F$ olsun. $\mathbb{P}(F^{-1}(F(X)) = X) = 1$ olduğunu gösterin.
:::

::: exercise exr:rv-cantor {level=4 source=cantor1884}
@thm:cp-coin-tossing teoremindeki gibi hilesiz bir madenî parayı sonsuza kadar atın. $k$'inci atış tura ise $B_k = 1$, değilse $B_k = 0$ olsun ve $X$ şöyle tanımlansın:
$$ X = \sum_{k=1}^{\infty} \frac{2 B_k}{3^k} . $$
$X$ noktasının 3 tabanındaki basamakları 0 ve 2'dir ve madenî para tarafından seçilir.

1. $X$'in $[0, 1]$ içinde değerler alan bir rastgele değişken olduğunu gösterin.
2. $C_n$, $[0, 1]$ aralığından $n$ adım boyunca orta üçte birleri çıkardıktan sonra kalan, uzunluğu $3^{-n}$ olan $2^n$ kapalı aralığın birleşimi olsun. Her $n$ için $\mathbb{P}(X \in C_n) = 1$ olduğunu gösterin.
3. Her $x$ için $\mathbb{P}(X = x) = 0$ olduğunu, dolayısıyla $F_X$'in sürekli olduğunu gösterin.
4. $X$'in yoğunluğu olmadığını gösterin. İpucu: $f$ bir yoğunluk olsaydı $\int_{C_n} f$ ile $C_n$'nin toplam uzunluğu $(\frac23)^n$'i karşılaştırın.
5. $F_X$'in @fig:rv-cantor içindeki fonksiyon olduğunu gösterin: $b_k \in \{0, 1\}$ olmak üzere $x = \sum_k 2 b_k 3^{-k}$ için $F_X(x) = \sum_k b_k 2^{-k}$.
:::

## Konuşalım

- Rastgele değişken ne rastgeledir ne de değişkendir. Adı, fonksiyonları bilen bir arkadaşınıza açıklayın ve onda neyin rastgele olduğunu söyleyin.
- İki öğrenci “iki zarın toplamının dağılımı nedir?” sorusunu yanıtlıyor. Biri 11 olasılıktan oluşan bir tablo çiziyor, öbürü bir basamak fonksiyonu. İki yanıt da eksiksiz mi? $\mathbb{P}(S \le 7)$ değerini bulmak için hangisini, $\mathbb{P}(S = 7)$ değerini bulmak için hangisini kullanırdınız?
- Cantor dağılımı süreklidir ama yoğunluğu yoktur. Böyle dağılımların var olması uygulamalar için önemli mi? Bir bilgisayarın sonlu sayıda basamakla sakladığı bir ölçümü düşünün.
- Kantil dönüşümü, tek bir düzgün sayıyı istenen dağılımdan bir sayıya çevirir. Programlar bazı dağılımlar için neden yine de başka yöntemler kullanır? Kantil fonksiyonunun formülü olmayan dağılımları düşünün.
