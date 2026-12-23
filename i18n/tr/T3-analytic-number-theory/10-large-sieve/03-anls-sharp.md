---
title: "Keskin biçim"
source: content/T3-analytic-number-theory/10-large-sieve/03-anls-sharp.md
source_hash: "19072386"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@lem:anls-duality gereğince $\big|\sum_r b_r e(n\alpha_r)\big|^2$'nin $M < n \le M + N$ üzerinden toplamı için bir sınıra ihtiyacımız vardır. Çarpımı açar ve önce $n$ üzerinden toplarız. $r = s$ olan terimler $N \sum |b_r|^2$ verir. Öbür terimler şunlardır:
$$ \sum_{r \ne s} b_r \overline{b_s} \sum_{n = M + 1}^{M + N} e(n(\alpha_r - \alpha_s)) , \qquad \sum_{n = M + 1}^{M + N} e(n\theta) = \frac{e((M + N + \frac12)\theta) - e((M + \frac12)\theta)}{2i \sin \pi\theta} . $$ {#eq:anls-geometric}
Sağdaki formül $\theta \notin \mathbb Z$ için geçerlidir: $e(\frac\theta2) - e(-\frac\theta2) = 2i \sin \pi\theta$ ile çarpın. Küçük $\theta$ için payda yaklaşık $2\pi i \theta$'dır; demek ki $b_r \overline{b_s}$'nin bir farka bölünmüşlerinin toplamlarıyla karşılaşırız.

## Paydasında bir fark olan formlar

Hilbert $\sum_{r \ne s} \frac{u_r \overline{u_s}}{r - s}$ formunu inceledi. $u_r = 1$ için terimlerin mutlak değerlerinin toplamı yaklaşık $2R \log R$'dir. Ama işaretler değişir ve bütün toplam mutlak değerce en çok $\pi \sum |u_r|^2$'dir (@exr:anls-hilbert-classical). @fig:anls-hilbert başka noktalar için matrisi gösterir. Montgomery ve Vaughan sınırı bütün iyi aralıklı noktalara genişletti [@montgomeryvaughan1974].

::: figure fig:anls-hilbert {fig=t3-anls-hilbert width=0.72}
Uzaklıkları en az 1 olan on iki $\lambda_1 < \dots < \lambda_{12}$ noktası için $\frac1{\lambda_r - \lambda_s}$ matrisi. Bir karenin alanı elemanın büyüklüğüdür. Dolu kareler pozitif, içi boş kareler negatiftir.
:::

::: theorem thm:anls-hilbert (Genelleştirilmiş Hilbert eşitsizliği)
$\lambda_1, \dots, \lambda_R$ gerçek sayılar ve $u_1, \dots, u_R$ karmaşık sayılar olsun.

1. $\delta > 0$ ise ve $r \ne s$ için $|\lambda_r - \lambda_s| \ge \delta$ ise
$$ \Big| \sum_{r \ne s} \frac{u_r \overline{u_s}}{\lambda_r - \lambda_s} \Big| \le \frac\pi\delta \sum_r |u_r|^2 . $$ {#eq:anls-hilbert}
2. $\delta_r > 0$ ise ve $r \ne s$ için $|\lambda_r - \lambda_s| \ge \max(\delta_r, \delta_s)$ ise
$$ \Big| \sum_{r \ne s} \frac{u_r \overline{u_s}}{\lambda_r - \lambda_s} \Big| \le 2\pi \sum_r \frac{|u_r|^2}{\delta_r} . $$ {#eq:anls-hilbert-weighted}
:::

Her iki maddeye birden **genelleştirilmiş Hilbert eşitsizliği** (generalized Hilbert inequality) denir. 2. maddede $2\pi$ sabitini ispatlarız. Montgomery ve Vaughan orada $\frac{3\pi}2$'yi ispatlar [@montgomeryvaughan1974]; buna ihtiyacımız yoktur.

::: proof
1\. maddede bütün $r$'ler için $\delta_r = \delta$ koyun. İki maddeyi birlikte ele alır ve $u_r = \sqrt{\delta_r} \, v_r$ yazarız. İddiamız şu form içindir:
$$ F(v) = \sum_{r \ne s} h_{rs} v_r \overline{v_s} , \qquad h_{rs} = \frac{i \sqrt{\delta_r \delta_s}}{\lambda_r - \lambda_s} , $$
Bu form 1. maddede $|F(v)| \le \pi \sum |v_r|^2$'yi, 2. maddede ise aynısını $2\pi$ ile sağlar.

*Bir özvektör.* $h_{sr} = \overline{h_{rs}}$'dir. Demek ki $F(v)$ gerçektir ve $v_r$'lerin $2R$ gerçek ve sanal kısmına göre bir kuadratik formdur. $\nu$, $F$'nin $\sum |v_r|^2 = 1$ küresi üzerindeki, mutlak değeri en büyük olan değeri olsun. @prop:rayleigh-quotient-extremum gereğince bu değer bir $v$ özvektöründe alınır ve bu, her $s$ için $\sum_{r \ne s} h_{rs} v_r = \nu v_s$ demektir. $u$ cinsinden bu şudur:
$$ \sum_{r \ne s} \frac{u_r}{\lambda_r - \lambda_s} = -i\nu \, \frac{u_s}{\delta_s} \quad\text{her indis için: } s . $$ {#eq:anls-eigenvector}

*$\nu$'nün karesi.* $\nu^2 = \sum_s |\nu v_s|^2$'den ve @eq:anls-eigenvector eşitliğinden şunu elde ederiz:
$$ \nu^2 = \sum_s \delta_s \Big| \sum_{r \ne s} \frac{u_r}{\lambda_r - \lambda_s} \Big|^2 = \sum_s \delta_s \sum_{r, t \ne s} \frac{u_r \overline{u_t}}{(\lambda_r - \lambda_s)(\lambda_t - \lambda_s)} . $$
$r \ne t$ için son kesir $\frac1{\lambda_r - \lambda_t} \big( \frac1{\lambda_t - \lambda_s} - \frac1{\lambda_r - \lambda_s} \big)$'dir. $B_r = \sum_{s \ne r} \frac{\delta_s}{\lambda_r - \lambda_s}$ olsun. $r$ ve $t$ dışındaki bütün $s$'ler üzerinden toplam şudur:
$$ \sum_{s \ne r, t} \delta_s \Big( \frac1{\lambda_t - \lambda_s} - \frac1{\lambda_r - \lambda_s} \Big) = B_t - B_r + \frac{\delta_r + \delta_t}{\lambda_r - \lambda_t} . $$
$B_t$'li kısımda önce $r$ üzerinden toplarız. @eq:anls-eigenvector gereğince bu kısım $-i\nu \sum_t B_t |u_t|^2/\delta_t$'dir. $B_r$'li kısımda önce $t$ üzerinden toplarız ve @eq:anls-eigenvector eşitliğinin eşleniği aynı sayıyı öbür işaretle verir. Demek ki iki kısım birbirini götürür. Geriye şu kalır:
$$ \nu^2 = \sum_r |u_r|^2 \sum_{s \ne r} \frac{\delta_s}{(\lambda_r - \lambda_s)^2} + \sum_{r \ne t} u_r \overline{u_t} \, \frac{\delta_r + \delta_t}{(\lambda_r - \lambda_t)^2} . $$ {#eq:anls-nu}

*Madde 1.* Burada bütün $\delta_r$'ler $\delta$'dır. $|u_r u_t| \le \frac12(|u_r|^2 + |u_t|^2)$ ile, @eq:anls-nu içindeki ikinci toplam en çok birincinin iki katıdır. $\lambda_r$'nin her iki yanında $k$. komşunun uzaklığı en az $k\delta$'dır, dolayısıyla
$$ \nu^2 \le 3\delta \sum_r |u_r|^2 \sum_{s \ne r} \frac1{(\lambda_r - \lambda_s)^2} \le 3\delta \sum_r |u_r|^2 \cdot 2 \sum_{k \ge 1} \frac1{k^2 \delta^2} = \frac{\pi^2}\delta \sum_r |u_r|^2 = \pi^2 \sum_r |v_r|^2 = \pi^2 . $$

*Madde 2, iki toplam.* $\lambda_s$ çevresindeki $\delta_s$ uzunluğundaki $J_s$ açık aralıkları ayrıktır, çünkü $|\lambda_r - \lambda_s| \ge \frac12(\delta_r + \delta_s)$'dir. $x \mapsto (x - \lambda_r)^{-2}$ fonksiyonu $s \ne r$ için $J_s$ üzerinde dışbükeydir, dolayısıyla $\delta_s (\lambda_s - \lambda_r)^{-2}$ en çok bu fonksiyonun $J_s$ üzerindeki integralidir. Aynısı $-4$ üssü için de doğrudur. $J_s$ aralıkları $J_r$'nin dışında kalır ve bu nedenle
$$ \sum_{s \ne r} \frac{\delta_s}{(\lambda_s - \lambda_r)^2} \le 2 \int_{\delta_r/2}^\infty \frac{dx}{x^2} = \frac4{\delta_r} , \qquad \sum_{s \ne r} \frac{\delta_s}{(\lambda_s - \lambda_r)^4} \le 2 \int_{\delta_r/2}^\infty \frac{dx}{x^4} = \frac{16}{3\delta_r^3} . $$ {#eq:anls-two-sums}
Demek ki @eq:anls-nu içindeki ilk toplam en çok $4 \sum_r |u_r|^2/\delta_r = 4$'tür.

*Madde 2, ikinci toplam.* Simetriden dolayı bu toplam mutlak değerce en çok $2W$'dir; burada
$$ W = \sum_{r \ne t} |v_r v_t| \, \frac{\delta_r^{3/2} \delta_t^{1/2}}{(\lambda_r - \lambda_t)^2} . $$
Dışta $t$ üzerinden toplar ve Cauchy-Schwarz eşitsizliğini $\sum_t |v_t|^2 = 1$ ile kullanırız:
$$ W^2 \le \sum_t \delta_t \Big( \sum_{r \ne t} \frac{|v_r| \, \delta_r^{3/2}}{(\lambda_r - \lambda_t)^2} \Big)^2 = \sum_{r, s} |v_r v_s| (\delta_r \delta_s)^{3/2} \sum_{t \ne r, s} \frac{\delta_t}{(\lambda_r - \lambda_t)^2 (\lambda_s - \lambda_t)^2} . $$
$r = s$ olan terimler @eq:anls-two-sums gereğince en çok $\frac{16}3$ verir. $r \ne s$ için $D = |\lambda_r - \lambda_s|$, $x = |\lambda_r - \lambda_t|$ ve $y = |\lambda_s - \lambda_t|$ koyun. O zaman $x + y \ge D$, dolayısıyla $\frac1{xy} \le \frac1D (\frac1x + \frac1y)$ ve $\frac1{x^2 y^2} \le \frac2{D^2} (\frac1{x^2} + \frac1{y^2})$ olur. @eq:anls-two-sums ile, $t$ üzerinden toplam en çok $\frac8{D^2} (\frac1{\delta_r} + \frac1{\delta_s})$'dir. Demek ki $r \ne s$ olan terimler en çok şunu verir:
$$ 8 \sum_{r \ne s} |v_r v_s| (\delta_r \delta_s)^{1/2} \, \frac{\delta_r + \delta_s}{(\lambda_r - \lambda_s)^2} = 16 W . $$
$W^2 \le \frac{16}3 + 16W$'den $W \le 8 + \sqrt{64 + \frac{16}3} < 17$ elde ederiz. Buradan $\nu^2 < 4 + 34 = 38 < (2\pi)^2$ olur.
:::

## $N + \frac1\delta$ sabiti

::: theorem thm:anls-additive (Büyük elek eşitsizliği)
$\alpha_1, \dots, \alpha_R$, uzaklığı $\delta$ olan iyi aralıklı noktalar olsun; $R = 1$ ise $0 < \delta \le 1$ olsun. O zaman bütün $a_n$ karmaşık sayıları için
$$ \sum_{r = 1}^R |S(\alpha_r)|^2 \le \Big(N + \frac1\delta\Big) \sum_{n = M + 1}^{M + N} |a_n|^2 . $$ {#eq:anls-additive}
:::

::: proof
$R = 1$ için bu, @eq:anls-trivial eşitsizliğinden çıkar. $R \ge 2$ olsun; demek ki $\delta \le \frac12$'dir.

*Farkın yerine sinüs.* Bütün $b_r$ karmaşık sayıları için şunu ileri sürüyoruz:
$$ \Big| \sum_{r \ne s} \frac{b_r \overline{b_s}}{\sin \pi(\alpha_r - \alpha_s)} \Big| \le \frac1\delta \sum_r |b_r|^2 . $$ {#eq:anls-sine}
$K \ge 1$ olsun. @thm:anls-hilbert teoreminin 1. maddesini, $1 \le m \le K$ olan ve aralarındaki uzaklıklar en az $\delta$ olan $RK$ tane $\alpha_r + m$ sayısına ve $(-1)^m b_r$ katsayılarına uygulayın. $r$'si aynı olan ve $m \ne k$ olan iki sayı, $m$ ile $k$'nin yerlerini değiştirdiğimizde işaret değiştiren bir terim verir, dolayısıyla bu terimler birbirini götürür. $K$'ye böler ve şunu elde ederiz:
$$ \Big| \sum_{r \ne s} b_r \overline{b_s} \sum_{|j| < K} \Big(1 - \frac{|j|}K\Big) \frac{(-1)^j}{\alpha_r - \alpha_s + j} \Big| \le \frac\pi\delta \sum_r |b_r|^2 . $$
İç toplam, $0 \le J < K$ için $|j| \le J$ üzerinden toplamların ortalamasıdır. $x \notin \mathbb Z$ için bu toplamların limiti $\frac\pi{\sin \pi x}$'tir: $\pi \cot \pi x = \lim_J \sum_{|j| \le J} \frac1{x + j}$ (@prop:ent-cotangent) ve $\frac1{\sin \pi x} = \cot \frac{\pi x}2 - \cot \pi x$'i kullanın. Ortalamaların limiti aynıdır. $K \to \infty$ alın ve $\pi$'ye bölün.

*Dual biçim.* @eq:anls-geometric gereğince $r \ne s$ olan terimler, @eq:anls-sine içindeki gibi iki toplamın $2i$'ye bölünmüş farkıdır. Birinde $b_r$'nin yerinde $b_r e((M + N + \frac12)\alpha_r)$, öbüründe $b_r e((M + \frac12)\alpha_r)$ vardır. Her biri en çok $\frac1\delta \sum |b_r|^2$'dir. Demek ki
$$ \sum_{n = M + 1}^{M + N} \Big| \sum_r b_r e(n\alpha_r) \Big|^2 \le N \sum_r |b_r|^2 + \frac12 \cdot \frac2\delta \sum_r |b_r|^2 . $$
Şimdi @lem:anls-duality iddiayı verir.
:::

$N + \frac1\delta - 1$ sabiti de doğrudur. Teoremden kısa bir hileyle elde edilir (@exr:anls-minus-one). $\frac rR$ noktaları ve $N = kR + 1$ için en iyi sabit budur (@exr:anls-random-points). $N$ tane $\frac rN$ noktası için en iyi sabit yalnızca $N$'dir (@chk:anls-opening) ve bu sabit hiçbir zaman daha küçük değildir (@exr:anls-lower).

## Paydaları sınırlı kesirler

::: corollary cor:anls-farey (Kesirler için büyük elek eşitsizliği)
Her $Q \ge 1$ tam sayısı için
$$ \sum_{q \le Q} {\sum_{a \bmod q}}^{\!\!*} \, \Big| S\Big(\frac aq\Big) \Big|^2 \le (N + Q^2) \sum_{n = M + 1}^{M + N} |a_n|^2 . $$ {#eq:anls-farey}
:::

::: proof
$Q = 1$ için yalnız bir nokta vardır ve @eq:anls-trivial yeter. $Q \ge 2$ olsun; $\frac aq$ ve $\frac{a'}{q'}$ iki farklı nokta olsun. Bir $k$ tam sayısı için $\frac aq - \frac{a'}{q'} - k$ sayısı 0 değildir ve $\frac1{qq'}$'nün bir katıdır. $q \ne q'$ ise $qq' \le Q(Q - 1)$'dir. $q = q'$ ise bu sayı $\frac1q$'nun bir katıdır ve $q \le Q(Q - 1)$'dir. Demek ki noktaların uzaklığı $\delta = \frac1{Q(Q - 1)}$'dir ve @thm:anls-additive, $N + Q(Q - 1)$ sabitini verir.
:::

$Q = 10$ için 32 nokta vardır ve en küçük uzaklık $\frac1{90}$'dır. Demek ki $N = 100$ için yukarıdaki sonuç 200 verir; 1'lik iyileştirmeyle @thm:anls-additive ise $100 + 90 - 1 = 189$ verir.

::: check chk:anls-sharp
1. $R = 2$ için @thm:anls-hilbert teoreminin 1. maddesini yazın. Sol taraf hangi $u_1, u_2$ için en büyüktür ve o zaman en iyi sabit nedir?
2. @cor:anls-farey, $N = 200$ ve $Q = 20$ için ne verir?
:::
