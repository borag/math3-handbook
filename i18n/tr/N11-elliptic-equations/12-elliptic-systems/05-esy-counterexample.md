---
title: "De Giorgi'nin karşı örneği"
source: content/N11-elliptic-equations/12-elliptic-systems/05-esy-counterexample.md
source_hash: "16de8d06"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sınırsız bir çözüm

Bölüm 9'da katsayılar yalnızca sınırlı ve ölçülebilirdi ve çözümler sürekliydi. De Giorgi'nin kendi ispatı 1957'dendir. On bir yıl sonra bunun $n \ge 3$ boyutundaki sistemler için yanlış olduğunu gösterdi.

Fikir, bileşenleri olabildiğince güçlü biçimde bağlamaktır. Bir $u \colon B_1 \to \mathbb{R}^n$ alanı için $|\nabla u|^2$ enerjisine *bir tek* sayının, $\nabla u$'nun elemanlarının $x$'in yönüne bağlı ağırlıklarla toplamının, karesini ekleriz.

::: theorem thm:esy-de-giorgi (De Giorgi'nin karşı örneği)
$n = N \ge 3$ olsun ve $x \ne 0$ için $\omega = \frac{x}{|x|}$ alıp şunları tanımlayalım:
$$ B(x) = (n - 2) I + n \, \omega \otimes \omega , \qquad A(x) \xi = \xi + (B(x) : \xi) \, B(x) , \qquad A_{ij}^{\alpha\beta} = \delta_{ij} \delta_{\alpha\beta} + B_{i\alpha} B_{j\beta} . $$ {#eq:esy-dg-system}
O zaman $A$ simetriktir, $0$'ın dışında pürüzsüzdür ve sınırlıdır ve Legendre koşulunu şununla sağlar:
$$ |\xi|^2 \le A(x) \xi : \xi \le \big( 1 + n^2 (n - 1) \big) |\xi|^2 . $$ {#eq:esy-dg-bounds}
Şöyle tanımlayın:
$$ u(x) = \frac{x}{|x|^\gamma} , \qquad \gamma = \frac n2 \Big( 1 - \frac{1}{\sqrt{(2n - 2)^2 + 1}} \Big) . $$ {#eq:esy-dg-exponent}
O zaman $1 < \gamma < \frac n2$'dir ve $u \in H^1(B_1; \mathbb{R}^n)$, $B_1$'de $\operatorname{div}(A \nabla u) = 0$'ın bir zayıf çözümüdür. Sınırlı değildir.
:::

*Plan.* $0$'dan uzakta her şey pürüzsüzdür. Akının diverjansı $|x|^{-\gamma-1} \omega$'nın bir katıdır ve çarpan $\gamma$'nın ikinci dereceden bir polinomudur. @eq:esy-dg-exponent içindeki sayı onun köküdür. $0$ noktası o kadar küçüktür ki onun üzerinden geçmek için sonlu enerji yeterlidir.

::: proof
*Katsayılar.* $A \xi : \eta = \xi : \eta + (B : \xi)(B : \eta)$'dır. Bu, $\xi$ ve $\eta$'ya göre simetriktir ve $|\xi|^2 \le A\xi : \xi \le (1 + |B|^2) |\xi|^2$'dir. $I : I = n$ ve $I : (\omega \otimes \omega) = |\omega \otimes \omega|^2 = 1$ olduğundan
$$ |B|^2 = (n-2)^2 n + 2 (n - 2) n + n^2 = n^3 - n^2 = n^2 (n - 1) . $$
*Akı.* $r = |x| > 0$ olsun. $\partial_i r = \omega_i$'den şunu elde ederiz:
$$ \nabla u = r^{-\gamma} \big( I - \gamma \, \omega \otimes \omega \big) , \qquad B : \nabla u = r^{-\gamma} \big( (n - 2)(n - \gamma) + n (1 - \gamma) \big) = (n - 1)(n - 2\gamma) \, r^{-\gamma} . $$ {#eq:esy-dg-gradient}
$c = (n - 1)(n - 2\gamma)$ yazın. O zaman
$$ A \nabla u = r^{-\gamma} \big( a I + b \, \omega \otimes \omega \big) , \qquad a = 1 + (n - 2) c , \quad b = nc - \gamma . $$
*Diverjans.* $\sum_i \partial_i (r^{-\gamma} \delta_{i\alpha}) = -\gamma r^{-\gamma - 1} \omega_\alpha$ ve $\operatorname{div} \omega = \frac{n-1}{r}$'dir. $\omega_\alpha$'nın ve $r$'nin $\omega$ yönündeki türevleri $0$ ve $1$'dir. Demek ki
$$ \operatorname{div} \big( r^{-\gamma} ( a I + b \, \omega \otimes \omega ) \big) = r^{-\gamma - 1} \big( -\gamma a + (n - 1 - \gamma) b \big) \, \omega . $$ {#eq:esy-dg-divergence}
$a$ ve $b$'yi yerine koyun. $c$'siz terimler $-\gamma - \gamma (n - 1 - \gamma) = -\gamma (n - \gamma)$'dır. $c$'nin çarpanı $n (n - 1 - \gamma) - \gamma (n - 2) = (n - 1)(n - 2\gamma)$'dır ve bu yine $c$'dir. Demek ki parantez şudur:
$$ c^2 - \gamma (n - \gamma) = (n - 1)^2 (n - 2\gamma)^2 - \gamma (n - \gamma) . $$ {#eq:esy-dg-polynomial}
*Üs.* $s = \gamma (n - \gamma)$ olsun. O zaman $(n - 2\gamma)^2 = n^2 - 4s$'dir ve @eq:esy-dg-polynomial ancak ve ancak şu geçerliyse $0$'dır:
$$ \gamma (n - \gamma) \, \big( (2n - 2)^2 + 1 \big) = n^2 (n - 1)^2 . $$ {#eq:esy-dg-identity}
Bu denklemin küçük kökü @eq:esy-dg-exponent içindeki sayıdır. $\frac n2$'nin altındadır. $\gamma \mapsto \gamma (n - \gamma)$ fonksiyonu $[0, \frac n2]$ üzerinde arttığından, $s$ sayısı $1 \cdot (n - 1)$'den büyükse kök $1$'in üstündedir. Bu, $n^2 (n - 1) > (2n - 2)^2 + 1$ ya da $(n - 1)(n - 2)^2 > 1$ demektir ve $n \ge 3$ için doğrudur.

*$0$ noktası.* @eq:esy-dg-gradient gereğince $|\nabla u|^2 = r^{-2\gamma} \big( n - 1 + (1 - \gamma)^2 \big)$ ve $2\gamma < n$'dir. Demek ki $\nabla u$'nun karesi integrallenebilirdir ve @prop:esb-powers önermesinin ispatındaki gibi $u \in H^1(B_1; \mathbb{R}^n)$'dir: $\partial B_\varepsilon$ üzerindeki integral en çok $C \varepsilon^{n - \gamma}$'dır. $\varphi \in C_c^\infty(B_1; \mathbb{R}^n)$, $0$ noktasının yakınında $0$ ise kısmi integrasyon yapar ve $\int A \nabla u : \nabla \varphi \, dx = 0$ elde ederiz. Bu $\varphi$'ler $H_0^1(B_1; \mathbb{R}^n)$'de yoğundur (@exr:esb-point-capacity) ve integral $\varphi$'ye göre süreklidir.

Son olarak $x \to 0$ iken $|u(x)| = |x|^{1 - \gamma} \to \infty$'dur.
:::

::: example ex:esy-dg-numbers (Düşük boyutlarda üs)
Tablo $\gamma$'yı, enerjide kalan $n - 2\gamma$ payını ve formun birim normlu matrisler üzerindeki en büyük değeri olan $a_1$'i içerir.

| $n$ | $\gamma$ | $n - 2\gamma$ | $a_1$ |
| --- | --- | --- | --- |
| $3$ | $1.1362$ | $0.7276$ | $19$ |
| $4$ | $1.6712$ | $0.6576$ | $49$ |
| $5$ | $2.1899$ | $0.6202$ | $101$ |

$n = 3$ için $|u| = |x|^{-0.1362}$ uzunluğu yavaş büyür (@fig:esy-de-giorgi). $|x| = 10^{-3}$ için $2.56$, $|x| = 10^{-6}$ için $6.56$'dır. Büyük $n$ için, bir $r^{1/4}$ kuvveti farkıyla, sonlu enerjinin izin verdiği hızla büyür: $n - 2\gamma = n / \sqrt{(2n-2)^2 + 1}$ sayısı $\frac12$'ye yakınsar (@fig:esy-exponent).
:::

::: figure fig:esy-de-giorgi {fig=n11-esy-de-giorgi width=0.95}
De Giorgi'nin $n = 3$ için $u = x \, |x|^{-\gamma}$ çözümü. (a) $0$'dan geçen bir düzlem üzerinde alan. Oklar $0$'dan uzağa doğrudur ve $0$'ın yakınında uzar. (b) $\gamma = 1.1362$ ile $|u| = r^{1 - \gamma}$ uzunluğu, $r = |x|$'e karşı. Kesikli doğru $|x|$'tir; $r = 1$ için değerleri aynı olan pürüzsüz bir alan.
:::

::: figure fig:esy-exponent {fig=n11-esy-exponent width=0.75}
$n = 2, \dots, 8$ için @eq:esy-dg-exponent içindeki $\gamma$ üssü. Üstteki doğru, sonlu enerjinin sınırı olan $\frac n2$'dir. Alttaki doğru, sınırlı çözümlerin sınırı olan $1$'dir.
:::

## Örnek ne söyler?

$\partial B_1$ küresi üzerinde $u(x) = x$'tir. $A$'nın formu simetrik ve pozitiftir ve @prop:ewk-minimum önermesinin ispatı böyle sistemler için de işler. Demek ki $u$, şunu en küçük yapan biricik fonksiyondur:
$$ \int_{B_1} \Big( |\nabla v|^2 + (B(x) : \nabla v)^2 \Big) dx \qquad \text{şunların hepsi arasında: } v \in H^1(B_1; \mathbb{R}^n) \text{ öyle ki } v - x \in H_0^1(B_1; \mathbb{R}^n) . $$ {#eq:esy-dg-energy}
İntegrant $\nabla v$'nin dışbükey bir kuadratik formudur ve sınır değerleri olabildiğince pürüzsüzdür. En küçük yapan fonksiyon tek bir noktada sonsuzdur.

::: remark rem:esy-where (Bölüm 9'un ispatları nerede bozulur?)
İki ispat da denklemi $\zeta^2 (u - k)_+$ gibi fonksiyonlarla test eder. Bir sistem için, yalnızca birinci bileşeni olan $\varphi = \zeta^2 (u^1 - k)_+ e_1$ ile test edebiliriz. O zaman $A \nabla u : \nabla \varphi$ şudur:
$$ \sum_i (A \nabla u)_i^1 \, \partial_i \varphi^1 = \sum_i \Big( \sum_j A_{ij}^{11} \, \partial_j u^1 + \sum_{\beta \ge 2} \sum_j A_{ij}^{1\beta} \, \partial_j u^\beta \Big) \, \partial_i \varphi^1 . $$
Birinci toplam, bir tek denklem için elimizde olandır. İkincisi, öteki bileşenlerin $\{ u^1 > k \}$ kümesi üzerindeki gradyanlarını içerir ve orada hiçbir şey onların küçük olduğunu söylemez. $\zeta^2 (u - m)$ ile test, bütün bileşenleri birlikte kullanır. Caccioppoli eşitsizliğini yuvarlar için verir, ama düzey kümeleri için vermez.
:::

::: remark rem:esy-close (Bir sabite yakın katsayılar)
Zayıf bağlaşımın zararı yoktur. $a > 0$, $0 < \gamma_0 < 1$ olsun ve bütün $\xi$'ler ve hemen hemen her $x$ için $|A(x) \xi - a \xi| \le \varepsilon a |\xi|$ olsun. $\varepsilon$, yalnızca $n$, $N$ ve $\gamma_0$'a bağlı olarak, küçükse $\operatorname{div}(A \nabla u) = 0$'ın her zayıf çözümü kompakt kümeler üzerinde $\gamma_0$ üssüyle Hölder süreklidir. İspat için $u$'yu, @thm:esy-linear teoreminin ispatının 1. adımındaki gibi, $\operatorname{div}(a \nabla v) = 0$'ın $v$ çözümleriyle, $R_0^{2\gamma}$ yerine $\varepsilon^2$ ve $b = n - 2 + 2\gamma_0$ alarak karşılaştırın. Sonra Poincaré eşitsizliğini ve @thm:esc-campanato teoremini kullanın. Demek ki De Giorgi'ninki gibi her örnekte $\frac{a_1}{a_0}$ oranı $1$'den uzaktır.
:::

$n = 2$ için formül $\gamma < 1$ verir ve çözüm Hölder süreklidir. @sec:esy-plane kısmında göreceğimiz gibi bu bir rastlantı değildir.

::: check chk:esy-counterexample
1. @eq:esy-dg-identity eşitliğini $n = 3$ ve $\gamma = 1.1362$ için doğrulayın.
2. @eq:esy-dg-identity denkleminin büyük kökü $n - \gamma$'dır. $x \, |x|^{-(n - \gamma)}$ neden en küçük yapan fonksiyonun tekliğiyle çelişmez?
3. @eq:esy-dg-system içindeki $A$, $0$'da sürekli midir?
4. $n = 3$ ise hangi $p$ üsleri için $\nabla u \in L^p(B_1)$'dir? @thm:ecz-meyers ile karşılaştırın.
:::
