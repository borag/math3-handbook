---
title: Alıştırmalar
source: content/P7-mathematical-statistics/02-decision-theory/exercises.md
source_hash: "676ecd71"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dcsn-half {level=1}
Bir $p$ oranının sabit $\frac12$ kestiriminin kare kayıp için riskini hesaplayın. Bu risk hangi $p$ için $X/n$'nin riskinden küçüktür?
:::

::: exercise exr:dcsn-weighted {level=1}
$X$, deneme sayısı $n$ ve olasılığı $p \in (0, 1)$ olan binom dağılımlı olsun; $A = [0, 1]$ ve kayıp $\frac{(p - a)^2}{p(1 - p)}$ olsun. $X/n$'nin düzgün önsel için Bayes kuralı olduğunu gösterin. $X = 0$ ve $X = n$ durumlarını ayrı ayrı ele alın.
:::

::: exercise exr:dcsn-plus-one {level=1}
$X$'in dağılımı $N(\theta, 1)$ olsun. Kare kayıp için $X + 1$'den daha iyi bir kural bulun ve riskleri karşılaştırın.
:::

::: exercise exr:dcsn-risk-set {level=1}
Üç nokta üzerindeki $(\frac12, \frac12, 0)$ ve $(0, \frac12, \frac12)$ dağılımları ve $0$ ya da $1$ kaybı için risk kümesini çizin. Değeri, bir minimaks kuralı ve en elverişsiz bir önseli bulun.
:::

::: exercise exr:dcsn-weighted-minimax {level=2}
@exr:dcsn-weighted içinde $X/n$'nin minimaks olduğunu gösterin.
:::

::: exercise exr:dcsn-constant-risk {level=2}
Riski sabit ve sonlu olan kabul edilebilir bir kuralın minimaks olduğunu gösterin.
:::

::: exercise exr:dcsn-uniform-prior {level=2}
$X/n$'nin ve $\delta_n$ minimaks kuralının Bayes risklerini kare kayıp ve $p$'nin düzgün önseli için hesaplayın. $X/n$'nin Bayes riskinin ancak ve ancak $n \ge 20$ ise daha küçük olduğunu gösterin. Bu önsel için hangi kural en iyidir?
:::

::: exercise exr:dcsn-linex {level=2}
$X$'in dağılımı $N(\theta, 1)$ ve kayıp $e^{a - \theta} - (a - \theta) - 1$ olsun. $X - \frac12$'nin Lebesgue ölçüsü için genelleştirilmiş Bayes kuralı ve riskinin $0.5$ olduğunu gösterin. $X$'in riskini hesaplayın. $X$ kabul edilebilir midir?
:::

::: exercise exr:dcsn-affine {level=2}
$X$'in dağılımı $N(\theta, 1)$ olsun. $a > 1$ ya da $a < 0$ ise $aX + b$'nin kare kayıp için kabul edilebilir olmadığını gösterin. $a < 0$ için bir sabitle karşılaştırın.
:::

::: exercise exr:dcsn-quantile {level=2}
$0 < \alpha < 1$ olsun ve gerçek bir parametre için kayıp, $\theta \ge a$ iken $\alpha (\theta - a)$, $\theta < a$ iken $(1 - \alpha)(a - \theta)$ olsun. Sonsal dağılımın ortalaması varsa bu dağılımın her $\alpha$-kantilinin sonsal kaybı en küçük yaptığını gösterin.
:::

::: exercise exr:dcsn-common-mean {level=3}
$X$'in dağılımı $d \ge 4$ olmak üzere $N(\theta, \mathbf{1}_d)$ olsun, $\bar X$ koordinatların ortalaması olsun ve $Y = X - \bar X \mathbf{1}$ olsun. $\bar X \mathbf{1} + \big( 1 - \frac{d - 3}{\lvert Y \rvert^2} \big) Y$ kuralının riskinin $d - (d - 3)^2 E_\theta \lvert Y \rvert^{-2} < d$ olduğunu gösterin. İpucu: $\mathbf{1}$'i bir eksenin üzerine döndürün.
:::

::: exercise exr:dcsn-exponential {level=3}
Yoğunluğu $t > 0$ için $e^{-t}$ olan bağımsız $\varepsilon_i$'lerle $X_i = \theta + \varepsilon_i$ olsun. Pitman kestiricisini ve riskini bulun. $\bar X - 1$ ile karşılaştırın.
:::

::: exercise exr:dcsn-not-closed {level=3}
İki parametresi olan, minimaks kuralı da kabul edilebilir kuralı da bulunmayan bir karar problemi bulun. İpucu: eylemler kümesi $(0, 1]$ olsun ve veri hiçbir bilgi vermesin.
:::

::: exercise exr:dcsn-plane {level=4 source=brown1971a}
$X$'in dağılımı $\theta \in \mathbb{R}^2$ olmak üzere $N(\theta, \mathbf{1}_2)$ olsun. $X$'in kare kayıp için kabul edilebilir olduğunu @thm:dcsn-blyth ile gösterin.

1. $\pi$'nin yoğunluğu $h^2$ olsun; burada $h \ge 0$ Lipschitz süreklidir ve bir diskin dışında $0$'dır. $\varphi$, $N(0, \mathbf{1}_2)$'nin yoğunluğu olmak üzere $m(x) = \int \varphi(x - \theta) h(\theta)^2 \, d\theta$ olsun. $r(\pi, X) - r(\pi) = \int \lvert \nabla m \rvert^2/m \, dx \le 4 \int \lvert \nabla h \rvert^2 \, d\theta$ olduğunu gösterin.
2. $\lvert \theta \rvert \le 1$ için $h_j(\theta) = 1$, $1 \le \lvert \theta \rvert \le j$ için $1 - \frac{\ln \lvert \theta \rvert}{\ln j}$ ve başka yerlerde $0$ olan fonksiyonları kullanın.
:::

::: exercise exr:dcsn-three-points {level=2 compute=true}
$X$'in dağılımı $\lvert \theta \rvert \le 1.5$ olmak üzere $N(\theta, 1)$ olsun. `examples/P7/risk` paketiyle, $0$'daki kütlesi $w$, $\pm 1.5$'teki kütleleri $\frac{1 - w}{2}$ olan ve Bayes kuralının $0$ ve $1.5$ noktalarındaki riskleri eşit olan bir önsel bulun. Riskin hiçbir yerde daha büyük olmadığını bir ızgara üzerinde kontrol edin. Bundan ne çıkar?
:::

::: exercise exr:dcsn-lean {level=2 lean=true}
Sonlu bir $\Theta$ için, riski sabit olan bir Bayes kuralının minimaks olduğunu Lean'de ispatlayın. Burada `R t d`, `d` kuralının `t` noktasındaki riskidir ve `p` önseldir. Yararlı adlar `le_ciSup` ve `Finset.sum_le_sum`'dır.

```lean
example {Θ D : Type*} [Fintype Θ] [Nonempty Θ] (R : Θ → D → ℝ) (p : Θ → ℝ)
    (hp : ∀ t, 0 ≤ p t) (hsum : ∑ t, p t = 1) (d : D) (c : ℝ) (hc : ∀ t, R t d = c)
    (hd : ∀ e, ∑ t, p t * R t d ≤ ∑ t, p t * R t e) (e : D) :
    ⨆ t, R t d ≤ ⨆ t, R t e := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Minimaks bir kuralın neden rastgele bir çekime ihtiyaç duyabileceğini @fig:dcsn-risk-set ile açıklayın.
- **Tartışın.** Bir hastanenin $20$ bölümü ve her bölüm için bir hata oranı var. Oranlar ortak ortalamaya doğru büzülürse kim kazanır, kim kaybedebilir?
- **Proje.** Bir ligdeki takımların beş maçtan sonraki sonuçlarını alın. Bunları @ex:dcsn-players içindeki gibi büzün ve sezonun sonuyla karşılaştırın.
