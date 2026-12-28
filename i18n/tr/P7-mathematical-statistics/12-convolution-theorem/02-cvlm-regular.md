---
title: Düzenli kestiriciler
source: content/P7-mathematical-statistics/12-convolution-theorem/02-cvlm-regular.md
source_hash: "b1d56357"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Parametre küçük bir adım attığında iyi bir kestiricinin limit dağılımı değişmemelidir.

## Çerçeve

Kısım 12.2-12.8'de $X_1, X_2, \ldots$ verileri bağımsızdır, dağılımları $P_\theta$, $\theta \in \Theta \subseteq \mathbb{R}^k$'dir ve $\theta_0$, $\Theta$'nın bir iç noktasıdır. Model $\theta_0$'da, skoru $s = s_{\theta_0}$ ve bilgisi $I = E_{\theta_0} [s \, s^{\mathsf T}]$ olmak üzere, karesel ortalamada türevlenebilirdir (@def:cgla-dqm). @thm:cgla-lan gereğince $\theta_0$'da yerel asimptotik normallik özelliği vardır ve şu geçerlidir:
$$ \Delta_n = \frac{1}{\sqrt n} \sum_{i=1}^n s(X_i) \Rightarrow N(0, I) \quad \text{şunun altında: } \theta_0 . $$

“$\theta_0 + h/\sqrt n$ altında”, $n$ verinin $P^n_{\theta_0 + h/\sqrt n}$ dağılımı altında demektir. Bu dağılım büyük $n$ için vardır. Onun altındaki ortalamayı $E_{n,h}$ ile gösteririz.

$\psi(\theta)$'yı kestiriyoruz; burada $\psi \colon \Theta \to \mathbb{R}^m$, $\theta_0$'da türevlenebilirdir. Türevi $m \times k$ boyutlu $\dot\psi$ matrisidir. Demek ki her $h \in \mathbb{R}^k$ için şu sağlanır:
$$ \sqrt n \, \big( \psi(\theta_0 + h/\sqrt n) - \psi(\theta_0) \big) \to \dot\psi h . $$ {#eq:cvlm-target}
Bir $T_n$ kestiricisi, $X_1, \ldots, X_n$'nin, değerleri $\mathbb{R}^m$'de olan ölçülebilir bir fonksiyonudur. Veriden bağımsız olan ve dağılımı her $\theta$ için aynı olan bir rastgele sayı da kullanabilir. Bu, olabilirlik oranlarını değiştirmez, bu yüzden ispatlar aynıdır.

## Tanım

::: definition def:cvlm-regular (Düzenli kestirici)
$\mathbb{R}^m$ üzerinde, bütün $h \in \mathbb{R}^k$ için şunu sağlayan ortak bir $L$ dağılımı varsa $T_n$'ye $\psi$ için $\theta_0$'da **düzenli kestirici** (regular estimator) denir:
$$ \sqrt n \, \big( T_n - \psi(\theta_0 + h/\sqrt n) \big) \Rightarrow L \quad \text{şunun altında: } \theta_0 + h/\sqrt n . $$ {#eq:cvlm-regular}
:::

$L$ dağılımı $\theta_0$'a bağlı olabilir, ama $h$'ye bağlı olamaz. $S_n = \sqrt n \, (T_n - \psi(\theta_0))$, eski hedefe göre hata olsun. @eq:cvlm-target gereğince iki hatanın farkı $\dot\psi h + o(1)$'dir. Demek ki $T_n$, ancak ve ancak her $h$ için şu sağlanıyorsa $L$ limit dağılımıyla düzenlidir:
$$ S_n \Rightarrow S + \dot\psi h \quad \text{şunun altında: } \theta_0 + h/\sqrt n , \qquad S \sim L . $$ {#eq:cvlm-shift}

::: example ex:cvlm-regular (Ortalama, ortanca ve Hodges kestiricisi)
$P_\theta = N(\theta, 1)$ ve $\psi(\theta) = \theta$ alın. $\sqrt n \, (\bar X - \theta)$ hatasının dağılımı her $\theta$ ve $n$ için $N(0, 1)$'dir. Demek ki ortalama her $\theta_0$'da $L = N(0, 1)$ ile düzenlidir. Ortancanın hatasının dağılımı da $\theta$'ya bağlı değildir. Limiti $N(0, \frac\pi2)$'dir, dolayısıyla ortanca düzenlidir (@exr:cvlm-median).

$T_n$ Hodges kestiricisi ve $\theta_0 = 0$ olsun. $h/\sqrt n$ altında $\sqrt n \bar X$ değişkeninin dağılımı $N(h, 1)$'dir. Demek ki $\lvert \sqrt n \bar X \rvert \ge n^{1/4}$ olasılığı $0$'a gider ve $1$'e giden bir olasılıkla $T_n = 0$'dır. Buradan şu çıkar:
$$ \sqrt n \, ( T_n - h/\sqrt n ) \to - h \quad \text{olasılıkta, şunun altında: } h/\sqrt n . $$ {#eq:cvlm-hodges-limit}
Limit $h$'ye bağlıdır, dolayısıyla $T_n$, $0$'da düzenli değildir (@fig:cvlm-regular). Her $\theta_0 \ne 0$'da düzenlidir: $\theta_0 + h/\sqrt n$ altında $T_n \ne \bar X$ olasılığı $0$'a gider.
:::

::: figure fig:cvlm-regular {fig=p7-cvlm-regular width=0.98 panels=2}
$N(h/\sqrt n, 1)$'den $n = 100$ değer için $\sqrt n \, (T_n - h/\sqrt n)$ ölçeklenmiş hatasının $h/\sqrt n$ altındaki dağılım fonksiyonları. (a) Ortalama: bütün $h$'ler için aynı eğri. (b) $h = 0$ (düz), $h = 1$ (kesikli) ve $h = 2$ (noktalı) için Hodges kestiricisi. Kütlenin çoğu $-h$ noktasındadır.
:::

## Neredeyse toplam olan kestiriciler

Birçok kestirici küçük bir hata farkıyla bir toplamdır (@def:dlth-asymptotically-linear). Onlar için Le Cam'ın üçüncü lemması karar verir.

::: proposition prop:cvlm-linear-regular (Asimptotik doğrusal kestiriciler) {lean="none: Mathlib has no statistical models"}
$a \colon \mathcal{X} \to \mathbb{R}^m$ için $E_{\theta_0} a = 0$ ve $E_{\theta_0} \lvert a \rvert^2 < \infty$ olsun ve şu geçerli olsun:
$$ \sqrt n \, (T_n - \psi(\theta_0)) = \frac{1}{\sqrt n} \sum_{i=1}^n a(X_i) + o_P(1) \quad \text{şunun altında: } \theta_0 . $$ {#eq:cvlm-linear}
O zaman $T_n$, $\psi$ için $\theta_0$'da ancak ve ancak şu sağlanıyorsa düzenlidir:
$$ E_{\theta_0} [ a \, s^{\mathsf T} ] = \dot\psi . $$ {#eq:cvlm-condition}
Bu durumda $L = N(0, E_{\theta_0} [a \, a^{\mathsf T}])$'dir.
:::

::: proof
$C = E_{\theta_0} [a \, s^{\mathsf T}]$ olsun. @cor:cgla-linear sonucunun 2. maddesi gereğince @eq:cvlm-linear eşitliğinin sol tarafı $\theta_0 + h/\sqrt n$ altında $N(C h, E_{\theta_0} [a \, a^{\mathsf T}])$'ye yakınsar. @eq:cvlm-target ile, yeni hedefe göre hatanın yakınsadığı dağılım şudur:
$$ N \big( (C - \dot\psi) h , \; E_{\theta_0} [a \, a^{\mathsf T}] \big) . $$
Ortalamaları farklı olan normal dağılımlar farklıdır. Demek ki limit, ancak ve ancak her $h$ için $(C - \dot\psi) h = 0$ ise bütün $h \in \mathbb{R}^k$ için aynıdır.
:::

$a$ fonksiyonu kestiricinin [[influence-function|etki fonksiyonudur]]. Yansız kestiriciler için @eq:cvlm-condition koşulu, bilgi sınırına giden ilk adımdı (@lem:unbi-interchange).

::: example ex:cvlm-mean-sum (Normal modelde iki toplam)
$P_\theta = N(\theta, 1)$ ve $\theta_0 = 0$ olsun, dolayısıyla $s(x) = x$'tir. Ortalama için $a(x) = x$ ve $E_0 [a s] = 1 = \dot\psi$'dir. $\frac12 \bar X$ kestiricisi için $a(x) = \frac12 x$ ve $E_0 [a s] = \frac12$'dir. $0$'da düzenli değildir. Ölçeklenmiş hatasının $h/\sqrt n$ altındaki dağılımı $N(-\frac12 h, \frac14)$'tür.
:::

::: check chk:cvlm-regular
1. $T_n$, $\psi$ için $\theta_0$'da $L$ limit dağılımıyla düzenli olsun. $T_n + 1/\sqrt n$ düzenli midir? Limit dağılımı nedir? $T_n + 1/n$ düzenli midir?
2. $P_\theta = N(\theta, 1)$, $\theta_0 = 0$ ve $\psi(\theta) = \theta$ için $a(x) = b x^3$ olsun. @eq:cvlm-condition hangi $b$ için geçerlidir? $L$'nin varyansı nedir?
3. $\dot\psi = 0$ olsun. $T_n = \psi(\theta_0)$'ın düzenli olduğunu gösterin.
:::
