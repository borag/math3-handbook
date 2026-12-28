---
title: Normal öteleme için minimaks teoremi
source: content/P7-mathematical-statistics/12-convolution-theorem/05-cvlm-gaussian-minimax.md
source_hash: "cfec6d3c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi bütün kestiricileri kabul ediyoruz. Dağılımı $N(h, I^{-1})$ olan tek bir $X$ gözlemiyle başlıyoruz; burada $h \in \mathbb{R}^k$ bilinmez.

## Problem

$I$ simetrik ve özdeğerleri pozitif, $\dot\psi$ bir $m \times k$ matris ve $\ell$, $\mathbb{R}^m$ üzerinde çanak biçimli bir kayıp olsun. $\dot\psi h$'yi bir $a \in \mathbb{R}^m$ eylemiyle kestiririz ve $\ell(a - \dot\psi h)$ öderiz. [[randomized-decision-rule|Rastgeleleştirilmiş]] bir $\delta$ kuralı, $a$'yı bir $\delta(X, \cdot)$ dağılımından çeker (@def:dcsn-risk). $h$'deki riski şudur:
$$ R(h, \delta) = E_h \int \ell(a - \dot\psi h) \, \delta(X, da) . $$ {#eq:cvlm-shift-risk}

$\dot\psi X$ kuralının hatası her $h$ için $\dot\psi (X - h) \sim N(0, \Sigma)$'dır; burada $\Sigma$, @eq:cvlm-sigma içindeki gibidir. Demek ki riski, $Z \sim N(0, \Sigma)$ ile $E \, \ell(Z)$ sabitidir. Hiçbir kuralın en büyük riskinin bundan küçük olmadığını göstermek için normal önseller kullanırız.

## Normal önseller

$\tau > 0$ olsun, $h$'nin önsel dağılımı $N(0, \tau^2 \mathbf{1}_k)$ olsun ve şunu alalım:
$$ V_\tau = \Big( I + \frac{1}{\tau^2} \mathbf{1}_k \Big)^{-1} . $$ {#eq:cvlm-posterior-cov}
$N(h, I^{-1})$'in yoğunluğunun $N(0, I^{-1})$'inkine bölümü $x$ noktasında şudur:
$$ e^{h^{\mathsf T} I x - \frac12 h^{\mathsf T} I h} . $$ {#eq:cvlm-shift-ratio}
Sabit bir $x$ için önsel yoğunluk ile bu oranın çarpımı bir sabit çarpı $e^{h^{\mathsf T} I x - \frac12 h^{\mathsf T} V_\tau^{-1} h}$'dir. Bu, $N(V_\tau I x, V_\tau)$'nun $h$'deki yoğunluğunun bir sabitle çarpımıdır. Demek ki $X = x$ verildiğinde $h$'nin sonsal dağılımı budur. $\zeta \sim N(0, V_\tau)$ olsun. Her $x$ ve her $a$ eylemi için kaybın sonsal ortalaması şunu sağlar:
$$ E \, \ell \big( a - \dot\psi V_\tau I x - \dot\psi \zeta \big) \ge E \, \ell(\dot\psi \zeta) , $$ {#eq:cvlm-posterior-loss}
Bunun nedeni, $- \dot\psi \zeta$ normal vektörü ve sabit bir $W$ için @lem:cvlm-anderson lemmasıdır. $a = \dot\psi V_\tau I x$ için iki taraf eşittir. Demek ki $\dot\psi$ çarpı sonsal ortalama, her çanak biçimli kayıp için bir [[bayes-rule|Bayes kuralıdır]] ve en küçük Bayes riski şudur:
$$ r_\tau = E \, \ell(Z_\tau) , \qquad Z_\tau \sim N \big( 0, \, \dot\psi V_\tau \dot\psi^{\mathsf T} \big) . $$ {#eq:cvlm-bayes-risk}

::: theorem thm:cvlm-gaussian-minimax (Normal öteleme için minimaks) {lean="none: rests on lem:cvlm-anderson"}
$\ell$ çanak biçimli ve $Z \sim N(0, \Sigma)$ olsun. O zaman $\tau \to \infty$ iken $r_\tau \to E \, \ell(Z)$ olur ve şu sağlanır:
$$ \inf_\delta \sup_{h \in \mathbb{R}^k} R(h, \delta) = E \, \ell(Z) , $$ {#eq:cvlm-shift-minimax}
Burada $\delta$ bütün rastgeleleştirilmiş kuralları dolaşır. $\dot\psi X$ kuralı bu değere ulaşır.
:::

::: proof
*$r_\tau$'nun limiti.* $I$ ve $V_\tau^{-1} = I + \tau^{-2} \mathbf{1}_k$ matrislerinin özvektörleri aynıdır. Demek ki $V_\tau \le I^{-1}$ ve $V_\tau \to I^{-1}$'dir. O zaman $Z$'nin dağılımı $Z_\tau + W$'ninkidir; burada $W$, kovaryansı $\dot\psi (I^{-1} - V_\tau) \dot\psi^{\mathsf T}$ olan normal bir vektördür ve $Z_\tau$'dan bağımsızdır. Demek ki @eq:cvlm-noise gereğince $r_\tau \le E \, \ell(Z)$'dir. Öte yandan karakteristik fonksiyonlar yakınsadığından $Z_\tau \Rightarrow Z$ olur. @eq:cvlm-lsc gereğince $\liminf r_\tau \ge E \, \ell(Z)$'dir.

*Minimaks risk.* Bir $\delta$ kuralının en büyük riski, en az önsel üzerinden ortalaması kadardır. Bu ortalama, @eq:cvlm-posterior-loss eşitsizliğinin sol tarafının $x$ ve $a$ üzerinden bir integralidir, dolayısıyla en az $r_\tau$'dur. $\tau \to \infty$ olsun. Demek ki hiçbir kuralın en büyük riski $E \, \ell(Z)$'nin altında değildir ve $\dot\psi X$'in riski kesin olarak budur.
:::

Teorem $E \, \ell(Z) = \infty$ durumunu da kapsar: o zaman her kuralın riskleri sınırsızdır.

::: example ex:cvlm-three-losses (Normal bir ortalama)
$k = m = 1$, $I = 1$ ve $\dot\psi = 1$ olsun, dolayısıyla $X \sim N(h, 1)$'dir. @ex:cvlm-interval örneğindeki üç kayıp için minimaks riskler $1$, $0.798$ ve $0.317$'dir. Üç durumda da kural $X$'tir. $\tau = 3$ olan önsel için $V_\tau = 0.9$'dur ve kare kayıp için en küçük Bayes riski $0.9$'dur.
:::

$\dot\psi X$ kuralı minimakstır, ama tek minimaks kural olmayabilir. $d \ge 3$ ile $X \sim N(h, \mathbf{1}_d)$ ve $\lvert a - h \rvert^2$ kaybı için James-Stein kestiricisinin riski her $h$'de $X$'inkinden küçüktür (@thm:dcsn-james-stein). En büyük riski aynıdır (Kısım 12.8).

::: check chk:cvlm-gaussian-minimax
1. $k = m = 1$ ve $I = 4$ olsun. Mutlak kayıp için minimaks risk nedir?
2. Kayıp $\mathbf{1}\{\lvert x \rvert > 1\}$, sonsal dağılım $N(3, 0.9)$'dur. En iyi eylem nedir?
3. İspat, $\ell$'nin simetrik olduğunu nerede kullanır?
:::
