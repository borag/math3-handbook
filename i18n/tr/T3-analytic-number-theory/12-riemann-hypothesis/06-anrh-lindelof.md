---
title: "Lindelöf hipotezi"
source: content/T3-analytic-number-theory/12-riemann-hypothesis/06-anrh-lindelof.md
source_hash: "9b201699"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sıradaki hipotez büyüklük üzerinedir. Lindelöf 1908'de $\zeta(\frac12 + it)$'nin ne kadar hızlı büyüyebileceğini sordu [@lindelof1908]. Dışbükeylik sınırı $\frac14$ üssünü, @thm:anex-zeta-half ise $\frac16$ üssünü verir.

::: definition def:anrh-lindelof (Lindelöf hipotezi)
**Lindelöf hipotezi** (Lindelöf hypothesis) şunu söyler: her $\varepsilon > 0$ için, $t \ge 1$ olduğunda $\zeta(\tfrac12 + it) = O_\varepsilon(t^\varepsilon)$'dur.
:::

Farklı doğruları karşılaştırmak için büyüme üssünü tanımlarız:
$$ \mu_\zeta(\sigma) = \inf \{ A \in \mathbb{R} : \zeta(\sigma + it) = O(t^A) \text{ şu değerler için: } t \ge 1 \} . $$ {#eq:anrh-growth-exponent}
Lindelöf hipotezi $\mu_\zeta(\frac12) = 0$ olduğunu söyler.

::: proposition prop:anrh-growth-exponent (Büyüme üssü)
$\mu_\zeta$ fonksiyonu dışbükeydir, süreklidir ve hiçbir zaman negatif değildir. $\sigma \ge 1$ için $0$, $\sigma \le 0$ için $\frac12 - \sigma$'dır. Bütün $\sigma$'lar için $\mu_\zeta(\sigma) = \frac12 - \sigma + \mu_\zeta(1 - \sigma)$'dır.
:::

::: proof
@cor:anzf-polynomial-growth gereğince üs sonludur. $\sigma > 1$ için $\zeta$ de $\frac1\zeta$ de sınırlıdır, dolayısıyla $\mu_\zeta(\sigma) = 0$'dır. Son formül, @prop:anzf-factor-size ile birlikte fonksiyonel denklemdir.

Dışbükeylik için $\sigma_1 < \sigma_2$ ve $A_j > \mu_\zeta(\sigma_j)$ olsun. $l$, $l(\sigma_j) = A_j$ olan doğrusal fonksiyon olsun. $\sigma_1 \le \sigma \le \sigma_2$, $t \ge 1$ yarı şeridinde, esas logaritmayla, şunu ele alın:
$$ g(s) = \zeta(s) \, e^{-l(s) \log(-is)} , \qquad -is = t - i\sigma , $$
$l(s)$'nin sanal kısmı $O(t)$, $\log(-is)$'ninki $O(\frac1t)$'dir. Demek ki $\operatorname{Re}\big( l(s) \log(-is) \big) = l(\sigma) \log t + O(1)$'dir ve $|g(s)|$, sınırlı bir çarpan farkıyla, $|\zeta(s)| \, t^{-l(\sigma)}$'dır. Dolayısıyla $g$ sınır üzerinde sınırlıdır ve büyümesi polinom türündendir. @thm:anzf-phragmen-lindelof gereğince yarı şeritte sınırlıdır. Bu, $\sigma_1$ ile $\sigma_2$ arasında $\mu_\zeta(\sigma) \le l(\sigma)$ demektir. $A_j \to \mu_\zeta(\sigma_j)$ alın.

$\mathbb{R}$ üzerinde sonlu değerli bir dışbükey fonksiyon süreklidir, dolayısıyla $\mu_\zeta(1) = 0$'dır. Bir $\sigma_0 < 1$ için $\mu_\zeta(\sigma_0) < 0$ olsaydı, $[\sigma_0, 3]$ üzerindeki dışbükeylik 2'de negatif bir değer verirdi. $\sigma \le 0$ için değerler son formülden çıkar.
:::

$\sigma = \frac12$'deki bir sınır, 0 ile 1 arasındaki bütün $\sigma$'ları iyileştirir (@fig:anrh-growth): $\mu_\zeta(\frac12) \le \frac16$'dan, $\frac12 \le \sigma \le 1$ için $\mu_\zeta(\sigma) \le \frac{1 - \sigma}{3}$ elde ederiz.

::: figure fig:anrh-growth {fig=t3-anrh-growth width=0.85}
$\mu_\zeta(\sigma)$ büyüme üssü için üst sınırlar. Kısa kesikli: dışbükeylik sınırı. Uzun kesikli: $\sigma = \frac12$'deki $\frac16$ üssünden elde edilen. Düz: Lindelöf hipotezi, $\max(0, \frac12 - \sigma)$. $\sigma = \frac12$'deki nokta, Bourgain'in $\frac{13}{84}$ üssüdür.
:::

::: theorem thm:anrh-lindelof (Riemann hipotezi Lindelöf hipotezini gerektirir)
Riemann hipotezi doğruysa bütün $\sigma$'lar için $\mu_\zeta(\sigma) = \max(0, \frac12 - \sigma)$'dır. Özellikle Lindelöf hipotezi doğrudur.
:::

::: proof
@lem:anrh-log-zeta gereğince her $\sigma > \frac12$ için $\zeta(\sigma + it) = O_{\varepsilon,\sigma}(t^\varepsilon)$'dur. Demek ki $\sigma > \frac12$ için $\mu_\zeta(\sigma) = 0$'dır ve süreklilikten $\mu_\zeta(\frac12) = 0$'dır. @prop:anrh-growth-exponent içindeki formül $\sigma < \frac12$ için değerleri verir.
:::

Aralık 2026 itibarıyla karşıtının hakem değerlendirmesinden geçmiş bir ispatı bilinmemektedir. İspatlanmış en iyi üs $\frac{13}{84} = 0.1547\ldots$'dir [@bourgain2017]. Üç olgu, hipotezin nerede durduğunu gösterir.

- *Sıfırlar.* Backlund, Lindelöf hipotezinin şu önermeye denk olduğunu gösterdi: her $\delta > 0$ için, $\beta_\rho \ge \frac12 + \delta$ ve $T < \gamma_\rho \le T + 1$ olan sıfırların sayısı, $T \to \infty$ iken $o(\log T)$'dir [@backlund1919]. Riemann hipotezi bu sayının 0 olduğunu söyler; aşikâr sınır ise $O(\log T)$'dir.
- *Ortalama değerler.* Bu hipotez, bütün $k \ge 1$'ler için $\int_1^T |\zeta(\frac12 + it)|^{2k} \, dt = O_{k,\varepsilon}(T^{1 + \varepsilon})$ olmasına da denktir [@titchmarsh1986, Bölüm 13]. $k = 1$ için bu, @thm:anls-zeta-mean-square teoremidir.
- *Asallar.* Ingham, $\mu_\zeta(\frac12) \le c$'nin @eq:anrh-hoheisel içinde her $\theta > \frac{1 + 4c}{2 + 4c}$'yi verdiğini ispatladı [@ingham1937]. $c = \frac16$ değeri $\frac58$, $c = 0$ ise $\frac12$ verir.

::: check chk:anrh-lindelof
1. $\mu_\zeta(\frac12) \le \frac16$'dan $\mu_\zeta(\frac14)$ için hangi sınır çıkar?
2. @thm:anrh-lindelof ispatı neden @lem:anrh-log-zeta lemmasını doğrudan $\sigma = \frac12$'de uygulamaz?
:::
