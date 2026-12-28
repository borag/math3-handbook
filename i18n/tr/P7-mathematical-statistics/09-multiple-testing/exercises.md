---
title: Alıştırmalar
source: content/P7-mathematical-statistics/09-multiple-testing/exercises.md
source_hash: "8e227a01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mltp-by-hand {level=1}
Altı p-değeri $0.002$, $0.011$, $0.012$, $0.021$, $0.030$ ve $0.6$'dır. Bonferroni, Holm, Hochberg, Benjamini-Hochberg ve Benjamini-Yekutieli kuralları $0.05$ düzeyinde kaç hipotez reddeder?
:::

::: exercise exr:mltp-many-true {level=1}
Bütün hipotezler doğrudur, testler bağımsızdır ve her birinin hata olasılığı $\alpha'$'dür.

1. $\alpha' = 0.05$ olsun. Yanlış bir sonuç çıkma olasılığı kaç testten başlayarak $0.9$'un üstündedir?
2. $100$ test için hangi $\alpha'$ bu olasılığı tam olarak $0.05$ yapar? Bonferroni'ninkiyle karşılaştırın.
:::

::: exercise exr:mltp-all-true {level=1}
Bütün hipotezler doğruysa, bir kuralın yanlış keşif oranı ile aile bazında hata oranının eşit olduğunu gösterin.
:::

::: exercise exr:mltp-coin {level=1}
Bir kural veriye bakmıyor. $q$ olasılıkla $m$ hipotezin hepsini reddediyor, öteki durumda hiçbir şeyi reddetmiyor. İki hata oranını hesaplayın. Bunlar kural hakkında ne söyler?
:::

::: exercise exr:mltp-closure-simes {level=2}
$p_1 \le p_2 \le p_3$ olsun ve $\phi_I$, $I$'daki p-değerleri için Simes testi olsun. Kapanış hangi hipotezleri reddeder? Hochberg yöntemiyle karşılaştırın.
:::

::: exercise exr:mltp-opposite {level=2}
İki hipotez de doğrudur, $p_1$ düzgün dağılımlıdır ve $p_2 = 1 - p_1$'dir. @alg:mltp-bh yönteminin yanlış keşif oranını her $q \in (0, 1]$ için hesaplayın. En büyük aşımını @prop:mltp-simes-worst ile karşılaştırın.
:::

::: exercise exr:mltp-two-tests {level=2}
$Z \sim N(0, 1)$, $T_1 = Z$, $\mu \ge 0$ ile $T_2 = Z + \mu$ ve $p_i = 1 - \Phi(T_i)$ olsun. Hipotezler, ortalamaların en çok $0$ olduğunu söyler. @alg:mltp-bh yönteminin yanlış keşif payının dağılımını $\mu = 0$ ve $\mu > 0$ için bulun.
:::

::: exercise exr:mltp-storey-bias {level=2}
Doğru p-değerleri geçerli olsun. @eq:mltp-share içinde $E \hat\pi > \frac{m_0}{m}$ olduğunu gösterin. Doğru olanlar düzgün dağılımlı ve bütün ötekiler için $P(p_i > \lambda) = \varepsilon$ ise fark ne kadar büyüktür?
:::

::: exercise exr:mltp-largest {level=2}
$T_1, \ldots, T_{20}$ bağımsız ve $T_i \sim N(\theta_i, 1)$ olsun. Bir rapor yalnızca kestirimi en büyük olan parametre için bir aralık veriyor. Bütün $\theta_i = 0$ olsun. $T_i \pm 1.96$ aralığı parametreyi hangi olasılıkla içerir? @thm:mltp-fcr, $q = 0.05$ için hangi aralığı verir ve bunun olasılığı nedir?
:::

::: exercise exr:mltp-window {level=2}
$10\,000$ istatistiğin $48$'i $[2.9, 3.1]$ aralığındadır. Doğru bir hipotez $N(0, 1)$ verir. $3$'teki yerel oranı, etkiler için bir model olmadan kestirin. Kestirim neden ihtiyatlıdır? Onu @ex:mltp-two-groups içindeki modelle karşılaştırın.
:::

::: exercise exr:mltp-normal-simes {level=3}
$\mathbb{R}^m$'de, $\Sigma_{ii} = 1$ ve bütün $\Sigma_{ij} \ge 0$ olmak üzere $X \sim N(\mu, \Sigma)$ olsun; $H_i$ hipotezi $\mu_i \le 0$ olduğunu söylesin ve $p_i = 1 - \Phi(X_i)$ olsun. Hochberg yönteminin aile bazında hata oranını denetlediğini gösterin. $m = 2$ ve negatif bir $\Sigma_{12}$ için bunun başarısız olabileceğini de gösterin.
:::

::: exercise exr:mltp-best-cut {level=3}
İki grup modelinde $f_0$ ve $f_1$, $\mu > 0$ olmak üzere $N(0, 1)$ ve $N(\mu, 1)$'in yoğunlukları, $p_i = 1 - \Phi(T_i)$ ve $0 < q < 1$ olsun.

1. @alg:mltp-bh yönteminin $\frac{q}{m} \max(R, 1)$ kesim noktasının, $m \to \infty$ iken hemen hemen kesin olarak bir $t^* \in (0, 1)$ sayısına yakınsadığını gösterin.
2. “$p_i \le t^*$ ise reddedin” kuralının marjinal oranının $\pi_0 q$ olduğunu ve $E V \le \pi_0 q \, E R$ olan bütün kurallar arasında en çok etkiyi onun bulduğunu gösterin.
:::

::: exercise exr:mltp-dense {level=3}
$X_1, \ldots, X_m$ bağımsız ve $X_i \sim N(a_m, 1)$ olsun; $c > 0$ olmak üzere $H_0$ altında $a_m = 0$, $H_1$ altında $a_m = \sqrt c \, m^{-1/4}$ olsun. $0 < \alpha < 1$ ve $m \to \infty$ olsun.

1. Maksimum testinin gücünün $\alpha$'ya gittiğini gösterin.
2. $\sum X_i^2 > m + z_\alpha \sqrt{2m}$ için reddeden testin büyüklüğünün $\alpha$'ya, gücünün $\Phi \big( \frac{c}{\sqrt 2} - z_\alpha \big)$'ya gittiğini gösterin.
:::

::: exercise exr:mltp-criticism {level=4 source=donohojin2004}
@thm:mltp-boundary ortamında $r > \rho(\beta)$ ve $p_i = 1 - \Phi(X_i)$ olsun. $\mathrm{HC}^* > \ln m$ ise $H_0$'ı reddeden testi ele alın. İki hata olasılığının da $0$'a gittiğini gösterin. İpucu: $N(t)$, $t$'ye kadar olan p-değerlerinin sayısı olmak üzere, $\frac{N(t) - m t}{1 - t}$ süreci $H_0$ altında bir martingaldir. $H_1$ altında, $s = \min(4r, 1)$ ile, tek bir $\sqrt{2 s \ln m}$ kesim noktasını inceleyin.
:::

::: exercise exr:mltp-factor {level=2 compute=true}
$Z, \varepsilon_1, \ldots, \varepsilon_m$ bağımsız ve dağılımları $N(0, 1)$ olsun ve $\mu_i = 0$'ın iki yönlü testiyle $T_i = \mu_i + b_i Z + \sqrt{1 - b_i^2} \, \varepsilon_i$ olsun. [@dobriban2026] makalesindeki gibi, testlerin $\%96$'sı için $(\mu_i, b_i) = (0, 0.3)$, $\%1$'i için $(2.4, -0.3)$ ve $\%3$'ü için $(4.4, -0.72)$ olsun. `examples/P7/manytests` ile, $q = 0.01$ için @alg:mltp-bh yönteminin yanlış keşif oranını $m \to \infty$ limitinde ve $m = 1000$ için simülasyonla, standart hatasıyla birlikte hesaplayın. Aşım görülebiliyor mu?
:::

::: exercise exr:mltp-lean {level=2 lean=true}
@thm:mltp-closed teoremini sonlu bir aile için Lean'de ispatlayın. `φ I` kümesi, `I`'nın testinin reddettiği olaydır. Yararlı adlar `Finset.eq_empty_or_nonempty` ve `MeasureTheory.measure_mono`'dur.

```lean
example {Ω ι : Type*} [MeasurableSpace Ω] (P : MeasureTheory.Measure Ω)
    (α : ENNReal) (I₀ : Finset ι) (φ : Finset ι → Set Ω)
    (h : I₀.Nonempty → P (φ I₀) ≤ α) :
    P {ω | ∃ i ∈ I₀, ∀ I : Finset ι, i ∈ I → ω ∈ φ I} ≤ α := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Benjamini ve Hochberg kuralının neden en büyük p-değerinden başladığını @fig:mltp-process ile açıklayın.
- **Tartışın.** Bir dergi yalnızca p-değerleri $0.05$'in altında olan makaleleri kabul ediyor. Burada testlerin ailesi nedir?
- **Proje.** En az on p-değeri olan bir tablosu bulunan bir makale bulun. Ona bu bölümün üç kuralını uygulayın. Hangi sonuçlar kalır?
