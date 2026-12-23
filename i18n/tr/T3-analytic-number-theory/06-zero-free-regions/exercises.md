---
title: "Alıştırmalar"
source: content/T3-analytic-number-theory/06-zero-free-regions/exercises.md
source_hash: "1ff8bfd6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:anzr-borel-shift {level=1}
@lem:anzr-borel-caratheodory lemmasının 2. maddesini 1. maddeden ispatlayın. İspat, $A + |f(a)| \ge 0$ olmasını nerede gerektirir?
:::

::: exercise exr:anzr-borel-equality {level=1}
$f$, $|z| < R$ için holomorf olsun; $f(0) = 0$ ve $\operatorname{Re} f \le A$, $A > 0$ olsun.

1. $F = \frac{f}{2A - f}$'nin $|F| \le 1$ sağladığını gösterin. @eq:anzr-borel-caratheodory içindeki $|f|$ sınırını yeniden elde etmek için @thm:conf-schwarz-lemma lemmasını kullanın.
2. $f(z) = \frac{2Az}{R + z}$'nin $z = -r$'de her iki sınırda da eşitlik verdiğini gösterin.
:::

::: exercise exr:anzr-polynomials {level=1}
1. $x = \cos\theta$ ile $5 + 8 \cos\theta + 4 \cos 2\theta + \cos 3\theta = (1 + x)(1 + 2x)^2$ olduğunu gösterin. Demek ki bu toplam hiçbir zaman negatif değildir.
2. Bunu @eq:anzr-angle yerine kullanın. @ex:anzr-constant örneğindeki $975$ sabiti hangi çarpanla iyileşir?
:::

::: exercise exr:anzr-low-heights {level=1}
1. $c < \log 2$ olduğu sürece $|t| \le 14$ yükseklikleri @thm:anzr-zeta içindeki $c$'ye neden hiçbir koşul koymaz?
2. $\gamma$'sı küçük olan bir sıfır için ispatın hangi iki adımı bozulur?
3. Hesaplanmış hiçbir sıfır kullanmadan, bir $c > 0$'ın bütün $|t| \le 14$ için işlediğini gösterin. Ne kaybedersiniz?
:::

::: exercise exr:anzr-product {level=2}
@thm:anzr-zeta teoremini, bu bölümün iki lemmasını kullanmadan, @cor:anzf-log-derivative sonucundan ispatlayın. Her $c < \frac{(2 - \sqrt3)^2}{5/2} = \frac{1}{34.82\ldots}$'nin, $|\gamma|$'sı büyük olan bütün sıfırlar için işlediğini gösterin.
:::

::: exercise exr:anzr-log-zeta {level=2}
@prop:anzr-bounds önermesinin bölgesinde, $|t| \ge 2$ ile, $\log \zeta(s)$, $\sigma > 1$ için gerçek değerlerden başlayıp önce yukarı, sonra sola giderek elde edilen dal olsun. $\log \zeta(s) = O(\log\log(|t| + 2))$ olduğunu gösterin.
:::

::: exercise exr:anzr-complex {level=2}
1. $\chi \neq \chi_0$, ilkel olan veya olmayan, $q$ modülünde bir karakter ve $1 < \sigma \le 1.2$ olsun. @eq:anch-log-derivative-real eşitliğinden, toplam $0 < \sigma < 1$'deki sıfırlar üzerinden olmak üzere, $-\operatorname{Re} \frac{L'}{L}(\sigma, \chi) \le \frac12 \log q - \sum_\rho \operatorname{Re} \frac{1}{\sigma - \rho}$ olduğunu gösterin.
2. $\chi^2 \neq \chi_0$ olsun. $L(s, \chi)$'nin her gerçek sıfırının $\beta < 1 - \frac{1}{35 \log q}$ sağladığını gösterin.
:::

::: exercise exr:anzr-entire {level=2}
$f$, mertebesi $1$ olan, sıfırsız bir tam fonksiyon olsun. $a$ ve $b$ sabitleriyle $f(z) = e^{a + bz}$ olduğunu göstermek için @lem:anzr-borel-caratheodory lemmasını kullanın.
:::

::: exercise exr:anzr-powers {level=2}
@def:anzr-exceptional tanımındaki $c$ sabitiyle, $A \ge 1$ ve $c' = \frac{c}{A + 1}$ olsun. $\chi_1$ ve $\chi_2$, $q_1 < q_2$ modüllerinde, L-fonksiyonlarının $\beta_i > 1 - \frac{c'}{\log q_i}$ olan gerçek sıfırları bulunan farklı gerçek ilkel karakterler olsun. $q_2 > q_1^A$ olduğunu gösterin.
:::

::: exercise exr:anzr-coefficients {level=2}
Bütün $\theta$'lar için $T(\theta) = a_0 + a_1 \cos\theta + \dots + a_n \cos n\theta \ge 0$ ve $a_0 > 0$ olsun.

1. $a_1 \le a_0$ ise @thm:anzr-zeta teoreminin yönteminin hiçbir şey vermediğini gösterin.
2. $a_1 < 2a_0$ olduğunu gösterin.
3. $\frac{a_1}{a_0}$'ın $2$'ye istediğimiz kadar yaklaşabildiğini gösterin.
:::

::: exercise exr:anzr-partial-sums {level=2}
$D \neq 1$ bir temel diskriminant ve $S(n) = \sum_{m \le n} \chi_D(m)$ olsun.

1. $L(s, \chi_D)$'nin bir $\beta \ge \frac12$ gerçek sıfırı olduğunu varsayın. Negatif olan bir $S(n)$ bulunduğunu gösterin.
2. $D > 0$ olsun. Negatif olan bir $S(n)$ bulunduğunu gösterin. Demek ki @alg:anzr-real-zeros algoritmasının 1. adımı yalnızca $D < 0$ için yardım edebilir.
3. $\sigma > 0$ için $L(\sigma, \chi_5) > 0$ olduğunu gösterin. Demek ki 1. maddenin karşıtı yanlıştır.
:::

::: exercise exr:anzr-small-l-one {level=3}
$\chi \neq \chi_0$, $q$ modülünde gerçek bir karakter olsun. $A \ge 1$ ve $y \ge A^2 \sqrt q \log q$ olsun ve bütün $p \le y$ asalları için $\chi(p) = -1$ olduğunu varsayın. $L(1, \chi) \le \frac5A$ olduğunu gösterin. ($r = 1 * \chi$ için $\sum_{n \le y} r(n)$'yi iki yolla sayın ve @thm:anch-polya-vinogradov teoremini kullanın.)
:::

::: exercise exr:anzr-littlewood {level=3}
$t \ge 3$ ve $\sigma \ge 1 - \frac{(\log\log t)^2}{\log t}$ için $|\zeta(\sigma + it)| \le C \log^5 t$ olduğunu varsayın. Öyle bir $c > 0$ sabiti olduğunu gösterin ki $\zeta(s)$'nin $\sigma \ge 1 - \frac{c \log\log t}{\log t}$, $t \ge 3$ olan sıfırı bulunmasın. @thm:anzr-general-region teoreminin her varsayımını kontrol edin.
:::

::: exercise exr:anzr-l-one-lower {level=3}
$\chi \neq \chi_0$, $q$ modülünde gerçek bir karakter olsun. $c'$ harfi pozitif bir mutlak sabittir, ama her geçtiği yerde aynı sabit olması gerekmez.

1. $L(s, \chi)$'nin istisnai sıfırı olmadığını varsayın. $L(1, \chi) \ge \frac{c'}{\log q}$ olduğunu gösterin.
2. $\beta_1$'in $L(s, \chi)$'nin istisnai sıfırı ve $q \ge 8$ olduğunu varsayın. $c' (1 - \beta_1) \le L(1, \chi) \le 3 (1 - \beta_1) \log^2 q$ olduğunu gösterin.
3. $1 < q \le Q$ olan bütün gerçek ilkel karakterler için, en çok bir istisnayla, $L(1, \chi) \ge \frac{c'}{\log Q}$ olduğunu gösterin.
:::

::: exercise exr:anzr-vallee-poussin {level=4 source=vallee1899}
De la Vallée Poussin'in bölgesini 1899'da nasıl bulduğunu, incelemeden veya Davenport'un kitabının Bölüm 13'ünden okuyun. Onun akıl yürütmesini @exr:anzr-product ile karşılaştırın. $\zeta(s)$ hakkında, bizim ispatımızın kullanmadığı hangi olgulara ihtiyaç duyar? İki yoldan hangisi, hakkında yalnızca bir sınır bildiğimiz bir fonksiyona daha kolay taşınır?
:::

::: exercise exr:anzr-page-paper {level=4 source=page1935}
$x$ büyük ve $Q = e^{\sqrt{\log x}}$ olsun. $q_1 \le Q$ modülündeki bir karakterin @thm:anzr-page içindeki istisna olduğunu varsayın.

1. Etkin bir $c' > 0$ sabitiyle $q_1 \ge \frac{c' \log x}{(\log\log x)^6}$ olduğunu gösterin.
2. Page'in makalesini veya Davenport'un kitabının Bölüm 14 ve 20'sini okuyun. Teoremi, bütün $q \le Q$ modüllerine göre dizilerdeki asallar hakkında ne söyler? $q_1$'in katlarıyla ne yapmak gerekir?
:::

::: exercise exr:anzr-compute {level=2 compute=true}
@alg:anzr-real-zeros ile, $|D| \le 10^4$ olan hiçbir $L(s, \chi_D)$'nin $[\frac12, 1]$'de gerçek sıfırı olmadığını gösterin. Hangi $D$'ler en çok adımı gerektirir? Sınır büyüyünce $L$'nin en küçük değerine ne olur?
:::

::: exercise exr:anzr-lean {level=2 lean=true}
Mathlib'de Borel ve Carathéodory eşitsizliği, açık disk üzerinde $f(0) = 0$ olan bir fonksiyon için ve $z$ noktasındaki sınırla, `Complex.borelCaratheodory_zero` adıyla vardır. Lean'de bundan, bütün $|z| \le r$ için @eq:anzr-borel-caratheodory içindeki birinci sınırı çıkarın.
:::

## Konuşalım

- İncelen bir sıfırsız bölgenin bir hata terimi için neden yine de yeterli olduğunu bir arkadaşınıza açıklayın.
- $\zeta(s)$'nin kutbunun ve bir sıfırın neden birbirini ittiğini öğretin.
- Proje: bilgisayarla, hiçbir zaman negatif olmayan başka kosinüs toplamları bulun. @thm:anzr-zeta içinde ne kadar iyi bir sabit elde edersiniz?
