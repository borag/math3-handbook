---
title: Düzgün integrallenebilirlik
source: content/N6-measure/06-convergence-theorems/06-mct-uniform-integrability.md
source_hash: "7279a041"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Baskın yakınsaklık, bütün dizinin üstünde duran tek bir integrallenebilir fonksiyon ister. Bu çoğu zaman fazladır. $(0, 1]$ üzerinde $u_n$ şöyle olsun:
$$ u_n = (n + 1) \, \mathbf{1}_{(1/(n + 1), 1/n]} \qquad (n \ge 1). $$
O zaman her noktada $u_n \to 0$ olur ve $\int u_n = (n + 1) \big(\frac1n - \frac{1}{n + 1}\big) = \frac1n \to 0$ bulunur. Yani integraller, limitin integraline gerçekten yakınsar. Ama en küçük zarf, $(\frac{1}{k + 1}, \frac1k]$ üzerinde $k + 1$ değerini alan fonksiyondur. Bu fonksiyon en az $\frac1x$ kadardır ve integrali $\sum_k \frac1k = \infty$ olur. Baskın yakınsaklık bunu göremez. Bu kısmın koşulu görebilir.

## Tanım

$|f|$'nin $M$ düzeyinin üstünde kalan kütlesi $\int_{\{|f| > M\}} |f| \, d\mu$ ifadesidir. İntegrallenebilir tek bir $f$ için bu kütle, $|f|$ zarfıyla uygulanan @thm:mct-dominated gereğince $M \to \infty$ iken $0$'a yakınsar. Düzgün integrallenebilirlik, bir ailenin bütün üyeleri için bunun aynı hızla gerçekleşmesini ister.

::: definition def:mct-uniformly-integrable
$X$ üzerinde integrallenebilir fonksiyonlardan oluşan bir $\mathcal{F}$ ailesi şu koşulu sağlıyorsa, $\mathcal{F}$ ailesine **düzgün integrallenebilir** (uniformly integrable) denir:
$$ \tau(M) = \sup_{f \in \mathcal{F}} \int_{\{|f| > M\}} |f| \, d\mu \to 0 \quad \text{şu durumda: } M \to \infty. $$ {#eq:mct-tail}
$\tau$ fonksiyonuna $\mathcal{F}$ ailesinin kuyruk fonksiyonu deriz.
:::

@fig:mct-tails, yukarıdaki $(u_n)$ dizisinin ve @sec:mct-escape kısmındaki $t_n = n \mathbf{1}_{(0, 1/n)}$ iğnelerinin kuyruk fonksiyonlarını çiziyor.

::: figure fig:mct-tails {fig=n6-mct-tails width=0.9}
$(0, 1]$ üzerindeki iki dizi için @eq:mct-tail içindeki $\tau(M)$ kuyruk fonksiyonu. $t_n$ iğnelerinde, $n > M$ olan her $t_n$ için $M$'nin üstündeki kütle, onun bütün kütlesi olan $1$'dir. Bu yüzden $\tau(M) = 1$ olur. $u_n$ dizisinde yalnızca $n + 1 > M$ olan $u_n$ fonksiyonlarının $M$'nin üstünde kütlesi vardır ve bu kütleler $\frac1n$ kadar küçüktür. Bu yüzden $M \ge 1$ için $\tau(M) = \frac{1}{\lfloor M \rfloor}$ olur.
:::

Demek ki $(u_n)$ düzgün integrallenebilirdir, iğneler ise değildir. Üç olgu daha fazla örnek verir.

- İntegrallenebilir bir $g$ zarfı olan bir aile düzgün integrallenebilirdir, çünkü $\int_{\{|f| > M\}} |f| \le \int_{\{g > M\}} g \to 0$ olur.
- $\mu(X) < \infty$ ve $\sup_f \int |f|^2 = C < \infty$ ise aile düzgün integrallenebilirdir. $\{|f| > M\}$ üzerinde $|f| \le \frac{|f|^2}{M}$ olduğundan $\tau(M) \le \frac{C}{M}$ bulunur.
- $\mu(X) < \infty$ ise düzgün integrallenebilir bir aile integral bakımından sınırlıdır. $\tau(M) \le 1$ olacak şekilde $M$ seçin. O zaman ailedeki her $f$ için $\int |f| \le M \mu(X) + 1$ olur.

İğneler, $\int |f|$ üzerindeki bir sınırın düzgün integrallenebilirlik vermediğini gösterir.

## Vitali teoremi

::: theorem thm:mct-vitali (Vitali yakınsaklık teoremi)
$\mu(X) < \infty$ olsun. $(f_n)$ düzgün integrallenebilir bir ölçülebilir fonksiyon dizisi olsun ve $f$, hemen her yerde $f_n \to f$ olacak şekilde ölçülebilir olsun. O zaman $f$ integrallenebilirdir ve
$$ \int |f_n - f| \, d\mu \to 0, \qquad \text{dolayısıyla} \qquad \int f_n \, d\mu \to \int f \, d\mu . $$
:::

::: proof
Yukarıdaki üçüncü olgu gereğince her $n$ için $\int |f_n| \le C$ olur. Fatou lemması (@thm:mct-fatou) $|f_n|$ için uygulanırsa $\int |f| \le \liminf_n \int |f_n| \le C$ bulunur. Yani $f$ integrallenebilirdir.

$M > 0$ için $\varphi_M(y) = \max(-M, \min(y, M))$ olsun. Bu fonksiyon bir sayıyı $\pm M$ düzeylerinde keser. O zaman $|y - \varphi_M(y)| \le |y| \mathbf{1}_{\{|y| > M\}}$ olur ve üçgen eşitsizliği şunu verir:
$$ |f_n - f| \le |f_n| \mathbf{1}_{\{|f_n| > M\}} + |\varphi_M(f_n) - \varphi_M(f)| + |f| \mathbf{1}_{\{|f| > M\}} . $$
$\varepsilon > 0$ olsun. $M$'yi, $\tau(M) < \varepsilon$ ve $\int_{\{|f| > M\}} |f| < \varepsilon$ olacak kadar büyük seçin. İkinci seçim mümkündür, çünkü $f$ integrallenebilirdir. Ortadaki terim hemen her yerde $0$'a yakınsar, çünkü $\varphi_M$ süreklidir ve terim en çok $2M$'dir. $\mu(X) < \infty$ olduğundan @cor:mct-bounded, $\int |\varphi_M(f_n) - \varphi_M(f)| \to 0$ sonucunu verir. Böylece şu olur:
$$ \limsup_n \int |f_n - f| \le \varepsilon + 0 + \varepsilon . $$
$\varepsilon$ keyfî olduğundan $\int |f_n - f| \to 0$ bulunur. Son olarak $|\int f_n - \int f| \le \int |f_n - f|$ olur.
:::

Teorem $\mu(X) < \infty$ koşulunu ister. $[0, \infty)$ üzerinde $w_n = \frac1n \mathbf{1}_{[0, n]}$ platoları için $M \ge 1$ iken $\tau(M) = 0$ olur, ama $\int w_n = 1$ ve $w_n \to 0$ olur. Karşıtı da doğrudur: $\mu(X) < \infty$ ise, hemen her yerde $f_n \to f$ ise ve hepsi integrallenebilir ise, $\int |f_n - f| \to 0$ olması $(f_n)$ dizisinin düzgün integrallenebilir olduğunu gösterir (@exr:mct-vitali-converse). Yani sonlu bir ölçü uzayında düzgün integrallenebilirlik tam da doğru koşuldur.

::: check chk:mct-uniform-integrability
1. Sonlu bir ölçü uzayında $\{\mathbf{1}_A : A \in \mathcal{A}\}$ ailesinin kuyruk fonksiyonunu bulun.
2. $(0, 1]$ üzerindeki $\{n \mathbf{1}_{(0, 1/n^2)} : n \ge 1\}$ ailesi düzgün integrallenebilir midir? Yukarıdaki ikinci olguyu kullanın.
3. @thm:mct-vitali teoreminin ispatı $w_n$ platoları için neden işe yaramaz?
:::
