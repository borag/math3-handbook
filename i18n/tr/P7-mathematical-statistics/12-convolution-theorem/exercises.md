---
title: Alıştırmalar
source: content/P7-mathematical-statistics/12-convolution-theorem/exercises.md
source_hash: "d325b7f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cvlm-median {level=1}
$P_\theta = N(\theta, 1)$ olsun. Örneklem ortancasının her $\theta_0$'da $\theta$ için düzenli olduğunu @prop:sdist-quantile-asymptotic ile gösterin.
:::

::: exercise exr:cvlm-constant {level=1}
Her $n$ için $T_n = \psi(\theta_0)$ olsun. Ölçeklenmiş hatanın $\theta_0 + h/\sqrt n$ altındaki limit dağılımını bulun. $T_n$ ne zaman $\theta_0$'da düzenlidir?
:::

::: exercise exr:cvlm-square {level=1}
$P_\theta = N(\theta, 1)$ ve $\psi(\theta) = \theta^2$ olsun. $\theta_0 = 0$'daki $\Sigma$'yı bulun. $h/\sqrt n$ altında $\sqrt n \, (\bar X^2 - \theta^2)$'nin ve $n (\bar X^2 - \theta^2)$'nin limit dağılımlarını bulun.
:::

::: exercise exr:cvlm-poisson {level=1}
Bir Poisson dağılımının $\theta$ ortalaması ve $\lvert x \rvert$ kaybı için @thm:cvlm-minimax teoreminin sınırını hesaplayın. $\theta_0 = 2$ için bu sınır nedir?
:::

::: exercise exr:cvlm-weights {level=2}
$\bar X$, $\theta$ için $\theta_0$'da asimptotik etkin olsun. Bütün verilerin $\frac1n + \frac{1}{n^2}$ ağırlıklarıyla $T_n$ toplamının da asimptotik etkin olduğunu gösterin. $\frac1n + n^{-3/2}$ ağırlıklarıyla ne olur?
:::

::: exercise exr:cvlm-half {level=2}
$P_\theta = N(\theta, 1)$ olsun, $n$ çift sayı olsun ve $T_n$ ilk $\frac n2$ verinin ortalaması olsun. @eq:cvlm-convolution içindeki $L$ ve $M$'yi bulun. $R$ gürültüsünü iki yarının ortalamalarıyla yazın ve $\Delta_n$'den bağımsız olduğunu kontrol edin.
:::

::: exercise exr:cvlm-log-concave {level=2}
$Z$'nin $\mathbb{R}^m$ üzerinde, $p(-x) = p(x)$ ve $p(\frac{x + y}{2}) \ge \sqrt{p(x) p(y)}$ koşullarını sağlayan bir $p$ yoğunluğu olsun.

1. @eq:cvlm-anderson eşitsizliğinin $Z$ için geçerli olduğunu gösterin.
2. $\frac12 e^{-\lvert x \rvert}$ yoğunluğu ve $\theta = 0, 1, 2$ için $P(\lvert Z + \theta \rvert \le 1)$'i hesaplayın.
3. $\mathbb{R}$ üzerinde, @eq:cvlm-anderson eşitsizliğinin yanlış olduğu simetrik bir yoğunluk bulun.
:::

::: exercise exr:cvlm-losses {level=2}
Hangi fonksiyonlar çanak biçimlidir ve bunların hangileri dışbükeydir?

1. $\mathbb{R}$ üzerinde $\min \{x^2, 1\}$;
2. $\mathbb{R}$ üzerinde $\sqrt{\lvert x \rvert}$;
3. $\mathbb{R}^2$ üzerinde $\sqrt{\lvert x_1 \rvert} + \sqrt{\lvert x_2 \rvert}$;
4. $\mathbb{R}$ üzerinde $\lvert x - 1 \rvert$.
:::

::: exercise exr:cvlm-cut-zero {level=2}
$P_\theta = N(\theta, 1)$ ve $T_n = \max \{\bar X, 0\}$ olsun.

1. $T_n$'nin $\theta_0 = 0$'da düzenli olmadığını gösterin ve bir $\theta_0 > 0$ noktasındaki limit dağılımını bulun.
2. $\theta_0 = 0$ için $n E_{n,h} (T_n - h/\sqrt n)^2$'yi $h$'nin fonksiyonu olarak hesaplayın. $h \ge 0$ üzerindeki ve $h < 0$ üzerindeki supremumunu $1$ ile karşılaştırın.
3. $\theta \ge 0$ olduğu biliniyor. @thm:cvlm-minimax $\theta_0 = 0$'da uygulanır mı?
:::

::: exercise exr:cvlm-correlation {level=2}
$P$, dördüncü momentleri sonlu, ortalamaları $0$, varyansları $1$ ve korelasyonu $\rho$ olan bir $(X, Y)$ çiftinin dağılımı olsun. $dP_{t,g} = (1 + t g) \, dP$ eğrileri boyunca korelasyonun $t = 0$'daki türevini bulun ve onu $E_P [a g]$ biçiminde yazın. Bir model olmadan sınırı ve $P$ normal bir dağılımsa sınırı bulun. Hangi kestirici düzenlidir ve sınıra ulaşır?
:::

::: exercise exr:cvlm-not-symmetric {level=3}
$Z \sim N(0, \Sigma)$ olsun ve $C \subseteq \mathbb{R}^m$ kapalı ve dışbükey olsun, ama simetrik olmasın. $F(\theta) = P(Z + \theta \in C)$ olsun.

1. $0 < \lambda < 1$ için $F((1 - \lambda) \theta + \lambda \theta') \ge F(\theta)^{1 - \lambda} F(\theta')^\lambda$ olduğunu gösterin.
2. $m = 1$, $\Sigma = 1$ ve $C = [0, 2]$ olsun. $F$ nerede en büyüktür? $F(0)$ ile karşılaştırın. Demek ki $C$'nin $0$'ı içermesi koşulu @eq:cvlm-anderson için yeterli değildir.
3. Şimdi $C$ simetrik olsun. $t \mapsto F(t \theta)$'nın $t \ge 0$ için artmadığını gösterin.
:::

::: exercise exr:cvlm-uniform {level=3}
$P_\theta$, $(0, \theta)$ üzerindeki düzgün dağılım ve $\theta_0 > 0$ olsun. Bütün $h \ge 0$ için $\theta_0 - \frac hn$ altında $n (T_n - \theta_0 + \frac hn) \Rightarrow L$ olan ortak bir $L$ dağılımı varsa $T_n$'ye $n$ hızıyla düzenli deyin.

1. $Y$, ortalaması $\theta_0$ olan üstel bir değişken olsun. Bir alt dizi boyunca, $S \sim L$ olan bir $(S, Y)$ çifti ve bütün $h \ge 0$ için $E \big[ e^{iuS} \mathbf{1}\{Y > h\} \big] = e^{-iuh - h/\theta_0} \varphi_L(u)$ olduğunu @prop:cgla-uniform ve üçüncü lemma ile gösterin.
2. $S + Y$ ve $Y$'nin bağımsız olduğunu gösterin. Demek ki $L$, $- Y$'nin dağılımının bir $M$ dağılımıyla evrişimidir.
3. En büyük değer $\max X_i$ için ve $\frac{n + 1}{n} \max X_i$ için $M$'yi bulun. Hangisi için $L$'nin kare ortalaması daha küçüktür?
:::

::: exercise exr:cvlm-ball {level=3}
Bilinen bir $c$ için $\lvert h \rvert \le c$ ile $X \sim N(h, 1)$ olsun.

1. Uygun bir $b$ sayısıyla bir $b X$ kuralının kare kayıp için en büyük riskinin $\frac{c^2}{1 + c^2}$ olduğunu gösterin. Demek ki bu yuvar üzerindeki minimaks risk en çok bu sayıdır.
2. Normal bir $\theta$ ortalamasının hangi kestiricisi için, bütün $\lvert h \rvert \le c$ ve bütün $n$ için $n E_{n,h} (T_n - \frac{h}{\sqrt n})^2 \le \frac{c^2}{1 + c^2}$'dir? Bu neden @thm:cvlm-minimax ile çelişmez?
:::

::: exercise exr:cvlm-van-trees {level=3}
$\psi \colon \Theta \to \mathbb{R}$, açık bir $\Theta \subseteq \mathbb{R}^k$ kümesi üzerinde sürekli türevlenebilir olsun, model bilgi koşullarını sağlasın ve $I = I(\theta_0)$ tersinir olsun.

1. Bir $v$ vektörü için tek parametreli $t \mapsto P_{\theta_0 + t v}$ modeline bakın. @cor:unbi-local, oradaki $c$ yarıçapı $\infty$'a giderken kare kayıp için hangi alt sınırı verir?
2. En iyi $v$'nin $\dot\psi I^{-1} \dot\psi^{\mathsf T}$ verdiğini gösterin.
3. Sonucu @thm:cvlm-minimax ile karşılaştırın: koşulları, kayıpları ve parametrelerin kümesini.
:::

::: exercise exr:cvlm-almost-all {level=4 source=vandervaart1997}
@thm:cvlm-almost-all teoremini $k = m = 1$ ve $\psi(\theta) = \theta$ için ispatlayın. Kompakt bir $K \subset \Theta$ aralığını sabitleyin ve $g_n(\theta) = E_\theta \, e^{iu \sqrt n (T_n - \theta)}$ ve $g(\theta) = \varphi_{L_\theta}(u)$ olsun.

1. Bütün gerçek $u$ ve $h$ için $\int_K \lvert g_n(\theta + \frac{h}{\sqrt n}) - g(\theta) \rvert \, d\theta \to 0$ olduğunu gösterin.
2. Hemen her $\theta \in K$ ve bütün rasyonel $u$ ve $h$ için integralin içinin $0$'a gittiği ortak bir alt dizi bulun.
3. @thm:cvlm-convolution teoreminin ispatıyla bitirin.
:::

::: exercise exr:cvlm-cut-third {level=2 compute=true}
Hodges kestiricisinin kesim noktasını $n^{-1/3}$ yapın. $n = 100$, $10^4$ ve $10^6$ için $\theta = 0$'daki $n E T_n^2$'yi ve $n E_\theta (T_n - \theta)^2$'nin en büyük değerini hesaplayın. $n = 10^6$ için en büyük değeri, $n^{-1/4}$ kesim noktası ve $n = 10^4$ için en büyük değerle karşılaştırın ve gördüğünüzü açıklayın.
:::

::: exercise exr:cvlm-interval-lean {level=3 lean=true}
@eq:cvlm-anderson eşitsizliğini doğru üzerindeki aralıklar için ispatlayın: $c \ge 0$ için $[t - c, t + c]$ aralığının $N(0, 1)$ altındaki kütlesi en çok $[-c, c]$'nin kütlesi kadardır.

```lean
import Mathlib

open ProbabilityTheory MeasureTheory Set

example (c t : ℝ) (hc : 0 ≤ c) :
    gaussianReal 0 1 (Icc (t - c) (t + c)) ≤ gaussianReal 0 1 (Icc (-c) c) := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Her sabit $\theta$ için bir limitin, verilen bir $n$ için en kötü $\theta$ hakkında neden az şey söylediğini @fig:cvlm-hodges ile açıklayın.
- **Tartışın.** Bir meslektaşınız, bir kesim noktasının altındaki her kestirimi $0$ yapıyor. Rapor, kesim noktasının yakınındaki hatalar hakkında ne söylemelidir?
- **Proje.** İki parametreli bir model, örneğin Weibull dağılımlarını seçin. Parametrelerden birinin etkin skorunu hesaplayın ve iki kestiriciyi @alg:cvlm-efficiency ile kontrol edin.
