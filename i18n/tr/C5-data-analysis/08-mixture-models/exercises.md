---
title: "Alıştırmalar"
source: content/C5-data-analysis/08-mixture-models/exercises.md
source_hash: "50d33313"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gmm-resp-hand {level=1}
Doğru üzerindeki $\frac12 \mathcal{N}(0, 1) + \frac12 \mathcal{N}(2, 1)$ karışımının $x = 1.5$'te bir noktası vardır. Onun iki sorumluluğunu bulun. Bu karışım için $\gamma_1(x) = 1 / (1 + e^{2x - 2})$ olduğunu gösterin.
:::

::: exercise exr:gmm-density-hand {level=1}
$0.3 \, \mathcal{N}(0, 1) + 0.7 \, \mathcal{N}(3, 4)$'ün yoğunluğunun $x = 1$'deki değerini bulun; burada 4 varyanstır. Bu nokta için hangi bileşenin sorumluluğu daha büyüktür?
:::

::: exercise exr:gmm-params-hand {level=1}
$p$ boyutta $k$ bileşenli bir Gauss karışımının serbest parametrelerini, kovaryanslar (a) tam, (b) köşegen, (c) $\sigma_j^2 I$ biçiminde ve (d) tam ve bütün bileşenler için eşit olduğunda sayın. Her sayımı, penguenlerin durumu olan $k = 3$ ve $p = 4$ için hesaplayın.
:::

::: exercise exr:gmm-one-normal-bounded {level=2}
@thm:gmm-unbounded teoremindeki kusur iki bileşen gerektirir. $x_1, \dots, x_n \in \mathbb{R}^p$'nin ortalaması $\bar x$ ve $n$ böleniyle kovaryansı $S$ olsun.

1. $S$ pozitif tanımlı olduğunda, tek bir normal dağılımın log-olabilirliğinin en çok $-\frac{n}{2} \big( \log\det(2\pi S) + p \big)$ olduğunu göstermek için @thm:gmm-m-step teoremini $k = 1$ ile kullanın.
2. Noktalar bir hiperdüzlemde olduğunda bu log-olabilirliğin bir üst sınırı olmadığını gösterin.
:::

::: exercise exr:gmm-elbo-kl {level=2}
$Z$'nin dağılımı $q$ olsun ve $Y = f(x, Z; \theta) / q(Z)$ koyun. @prop:gmm-elbo önermesindeki $F(q, \theta) \le \ell(\theta)$ eşitsizliğini, $\log Y$'ye uygulanan Jensen eşitsizliğiyle (@thm:jensen) ispatlayın. Bu yol, eşitlik durumu için daha ne gerektirir?
:::

::: exercise exr:gmm-label-switching {level=2}
1. Doğru üzerinde $(\pi, \mu, \sigma^2)$ ve $(1 - \pi, \mu, \sigma^2)$ parametrelerinin her $\pi$ için aynı yoğunluğu verdiğini gösterin. $k = 2$ olan model böyle parametrelerde tanımlanabilir midir?
2. $\theta$, $k = 2$ olan bir uyum ve $\sigma$, etiketlerin yer değiştirmesi olsun. $\theta$ ile $\theta^\sigma$'nın eleman eleman alınan ortalamasının, iki eşit bileşenin bir karışımını verdiğini gösterin. @sec:gmm-opening kısmındaki bekleme sürelerinin uyumu için bu bileşenin beklenen değerini ve varyansını bulun ve çalıştırmalar arasında uyumların ortalamasını almanın neden dikkat gerektirdiğini söyleyin.
:::

::: exercise exr:gmm-weights-lagrange {level=2}
@eq:gmm-m-step içindeki ağırlıkları bir [[lagrange-multiplier|Lagrange çarpanı]]yla türetin. $\sum_j N_j \log \pi_j$'yi $\sum_j \pi_j = 1$ altında maksimize edin, $\pi_j \ge 0$ kısıtlarını göz ardı edin ve sonra bunların sağlandığını kontrol edin. $\log u \le u - 1$'i kullanan @thm:gmm-m-step ispatı neden ikinci mertebeden bir kontrol gerektirmez?
:::

::: exercise exr:gmm-fisher {level=3}
$\theta$, $\mathbb{R}^d$'nin açık bir alt kümesinde değişsin ve $f(x, z; \theta)$, $\theta$'ya göre türevlenebilir olsun.

1. Fisher özdeşliğini ispatlayın: $\ell$'nin $\theta'$'deki gradyanı, $Q(\cdot \mid \theta')$'nün $\theta'$'deki gradyanına eşittir.
2. $\theta'$, $Q(\cdot \mid \theta')$'yü maksimize ediyorsa $\theta'$'nün $\ell$'nin bir kritik noktası olduğu sonucunu çıkarın.
3. Genelleştirilmiş bir EM adımı, tek bir $\theta_{t+1} = \theta_t + s \nabla_\theta Q(\theta_t \mid \theta_t)$ gradyan adımı atar. Bu adım $\ell$ cinsinden nedir?
:::

::: exercise exr:gmm-m-step-calculus {level=3}
1. @eq:gmm-m-step formüllerini, @eq:gmm-q-mixture fonksiyonunun gradyanını 0'a eşitleyerek türetin. $\partial \log\det\Sigma / \partial \Sigma = \Sigma^{-1}$ eşitliğini kullanın ve iz terimini $P = \Sigma^{-1}$'in bir fonksiyonu olarak yazın.
2. $S$ pozitif yarı tanımlı, özvektörleri $U$ ve özdeğerleri $\lambda_l$ olsun ve $\varepsilon > 0$ olsun. $\Sigma_\varepsilon = U \operatorname{diag}(\max(\lambda_l, \varepsilon)) U^{\mathsf T}$'nin, $g(\Sigma) = \log\det\Sigma + \operatorname{tr}(\Sigma^{-1} S)$'yi, bütün özdeğerleri en az $\varepsilon$ olan $\Sigma$'lar üzerinde minimize ettiğini gösterin. İpucu: $P = \Sigma^{-1}$ cinsinden $g$ dışbükey bir fonksiyondur ve kısıt $P \preceq \varepsilon^{-1} I$'dır.
:::

::: exercise exr:gmm-hard-unequal {level=3}
$\Sigma_j = \sigma^2 I$ olan ve ağırlıkları $\pi_1, \dots, \pi_k > 0$ sabit olup hepsi eşit olmayan karışımı alın.

1. @thm:gmm-hard-limit teoreminin 1. maddesinin hâlâ geçerli olduğunu gösterin: $\sigma \to 0$ limitinde ağırlıklar önemli değildir.
2. $k = 2$ ve sabit bir $\sigma$ için, $\mu_2 - \mu_1$'e dik bir hiperdüzlem üzerinde $\gamma_1(x) = \frac12$ olduğunu gösterin. Bunun ortalamaların orta noktasından ne kadar uzakta olduğunu ve hangi ortalamaya doğru kaydığını bulun.
:::

::: exercise exr:gmm-missing-factor {level=3}
@thm:gmm-missing-normal koşullarında gözlenen verinin yoğunluğunu $\prod_{i} f(x_i) \prod_{i \in O} f(y_i \mid x_i)$ olarak yazın; burada $f(x_i)$, $x_i$'nin normal yoğunluğu ve $f(y_i \mid x_i)$ koşullu yoğunluktur. $\mu_x$, $\sigma_{xx}$, $\alpha = \mu_y - \beta\mu_x$, $\beta$ ve $\tau^2$ parametrelerini kullanın.

1. İki çarpımın parametrelerinin ayrı olduğunu gösterin ve her birini maksimize edin.
2. @thm:gmm-missing-normal teoremindeki EM limitinin en çok olabilirlik kestirimi olduğu sonucunu çıkarın.
3. Auto MPG için bu kestirimdeki $\hat\mu_y$'yi ve beygir gücü ile ağırlığın korelasyonunu verin.
:::

::: exercise exr:gmm-dlr-rate {level=4 source=dempster1977}
$M$, EM dönüşümü, yani $\theta_{t+1} = M(\theta_t)$ olsun; $\theta^*$ sabit noktası, bütün fonksiyonların iki kez türevlenebilir olduğu iç bölgede olsun. $I_c = -\nabla^2_\theta Q(\theta^* \mid \theta^*)$ ve $I_o = -\nabla^2 \ell(\theta^*)$, ikisi de pozitif tanımlı, olsun. $M$'nin $\theta^*$'daki türevinin $J = I - I_c^{-1} I_o$ olduğunu ve özdeğerlerinin $[0, 1)$ içinde olduğunu gösterin. $I_c - I_o$'yu örtük değişkenlerin gizlediği bilgi olarak yorumlayın.
:::

::: exercise exr:gmm-wu {level=4 source=wu1983}
@thm:gmm-wu teoremini ispatlayın. Önce M adımı dönüşümünün kapalı olduğunu gösterin: bir alt dizi boyunca $\theta_t \to \bar\theta$ ve $\theta_{t+1} \to \tilde\theta$ ise $\tilde\theta$, $Q(\cdot \mid \bar\theta)$'yı maksimize eder. Sonra @thm:gmm-em-ascent ve @exr:gmm-fisher sonuçlarını kullanın.
:::

::: exercise exr:gmm-bic-faithful {level=2 compute=true}
Old Faithful'un süresi ölçülmüş 221 püskürmesine $k = 1, \dots, 5$ bileşenli Gauss karışımları uydurun; her biri, `cluster` paketinin `NewRng(1)` üreteciyle 20 çalıştırmanın en iyisi olsun ve alt eşik $10^{-6}$ olsun. $\ell_k$'yi ve BIC'i, $k = 3$ ve $k = 4$ için de ağırlıkları ve ortalamaları yazdırın. $k$ 3'e çıktığında $k = 2$ olan uyumun hangi bileşeni bölünür?
:::

::: exercise exr:gmm-waits-bic {level=2 compute=true}
@exr:gmm-bic-faithful alıştırmasını doğru üzerindeki 299 bekleme süresi için, $k = 1, \dots, 4$ ve @alg:gmm-bic kuralıyla yineleyin. BIC'i en küçük olan $k$ hangisidir? $k = 4$'te kuralın attığı çalıştırmaların ağırlıklarını, ortalamalarını ve varyanslarını yazdırın ve bunları @thm:gmm-unbounded ile açıklayın. Sonra EM'yi böyle bir çalıştırmadan başlayarak $10^{-7}$ alt eşiğiyle yeniden çalıştırın ve BIC'ini en küçük olanla karşılaştırın.
:::

::: exercise exr:gmm-penguins-doubt {level=2 compute=true}
$k = 3$ olan karışımı standartlaştırılmış penguenlere, @sec:gmm-hard kısmındaki gibi, `NewRng(1)` ile 20 çalıştırmanın en iyisi olarak uydurun. En büyük sorumluluğu 0.9'un altında olan 8 kuşu türleriyle ve sorumluluklarıyla yazdırın. Sonra k-ortalamaları Bölüm 7'deki gibi $k = 3$ ile çalıştırın ve iki kümelemenin düzeltilmiş Rand indeksini yazdırın.
:::

::: exercise exr:gmm-auto-rate {level=3 compute=true}
$x$'in ağırlık, $y$'nin beygir gücü olduğu Auto MPG için @thm:gmm-missing-normal ispatındaki $A$ ve $C$ matrislerini kurun. $J = A^{-1} C$'yi ve özdeğerlerini yazdırın ve bunları $m / n$ ile karşılaştırın. @alg:gmm-em-missing algoritmasını ortalama atamadan çalıştırın ve her adımdan sonra $\beta$'nın hatasını ve art arda gelen hataların oranlarını yazdırın.
:::

::: exercise exr:gmm-lean-log {level=2 lean=true}
Gibbs eşitsizliğinin ve M adımının arkasındaki eşitsizliği, $x > 0$ için $\log x \le x - 1$ olduğunu, Lean'de, Mathlib ile ispatlayın. Mathlib'de bu `Real.log_le_sub_one_of_pos` adıyla vardır. Ayrıca, `Real.add_one_le_exp` olan $y + 1 \le e^y$'den, $y = \log x$'te bir ispat verin.

```lean
import Mathlib.Analysis.SpecialFunctions.Log.Basic
import Mathlib.Tactic.Linarith

theorem gmm_log_le_sub_one (x : ℝ) (hx : 0 < x) : Real.log x ≤ x - 1 := by
  sorry
```
:::

::: lean exr:gmm-lean-log
:::

## Konuşalım

- BIC, Old Faithful için dört bileşen seçer. Bir jeoloğa dört çeşit püskürme olduğunu bildirir miydiniz?
- Bir Gauss karışımının olabilirliği sınırsızdır, ama EM makul uyumlar verir. Kusur en çok olabilirlik ilkesinde midir, yoksa yuvarlanmış veri için kurulan modelde mi?
- Bir ankette bir yanıtın $\%30$'u eksiktir. EM kestirimine ne zaman güvenirdiniz?
