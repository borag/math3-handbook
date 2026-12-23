---
title: "Birbirini götüren dalgalar"
source: content/N13-harmonic-analysis/10-oscillatory-integrals/01-hos-opening.md
source_hash: "592fff43"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki integral

$[-1, 1]$ üzerinde iki fazı karşılaştırın. Birincisi $x$'tir:
$$ \int_{-1}^1 e^{i\lambda x} \, dx = \frac{2 \sin\lambda}{\lambda} . $$ {#eq:hos-linear}
Dalganın uzunluğu her yerde $\frac{2\pi}{\lambda}$'dır ve her tam dalganın integrali $0$'dır. Yalnızca aralığın uçları kalır ve bunlar $\frac1\lambda$ büyüklüğünü verir.

$x^2$ fazı için $F(u) = \int_0^u e^{it^2} \, dt$ olsun. $t = \sqrt\lambda \, x$ değişken değiştirmesi şunu verir:
$$ I(\lambda) = \int_{-1}^1 e^{i\lambda x^2} \, dx = \frac{2}{\sqrt\lambda} \, F(\sqrt\lambda) . $$ {#eq:hos-fresnel}
Demek ki $F(u)$'yu büyük $u$ için bilmeliyiz. Bütün bölümde olduğu gibi kısmi integrasyon yaparız. $0 < u < v$ için
$$ \int_u^v e^{it^2} \, dt = \int_u^v \frac{1}{2it} \, \frac{d}{dt} \big( e^{it^2} \big) \, dt = \Big[ \frac{e^{it^2}}{2it} \Big]_u^v + \int_u^v \frac{e^{it^2}}{2it^2} \, dt . $$
Sağ tarafın modülü en çok $\frac{1}{2u} + \frac{1}{2v} + \frac12 \big( \frac1u - \frac1v \big) = \frac1u$'dur. Demek ki $v \to \infty$ için $F(v)$'nin bir $F(\infty)$ limiti vardır ve $|F(\infty) - F(u)| \le \frac1u$'dur. @prop:res-fresnel gereğince limit $\sqrt{\frac\pi8} \, (1 + i) = \frac{\sqrt\pi}{2} \, e^{i\pi/4}$'tür. Şunu ispatladık:
$$ \big| I(\lambda) - \sqrt{\pi/\lambda} \, e^{i\pi/4} \big| \le \frac2\lambda \qquad (\lambda > 0) . $$ {#eq:hos-fresnel-size}

$\lambda^{-1/2}$ büyüklüğü $\frac1\lambda$'dan çok daha büyüktür. @fig:hos-cancel nedenini gösteriyor. $x = 0$'da $x^2$ fazının türevi $0$'dır, dolayısıyla dalga orada uzundur. $|x| \le \lambda^{-1/2}$ için $\lambda x^2$ fazı en çok $1$ değişir. Daha uzakta dalgalar kısalır ve birbirini götürür.

::: figure fig:hos-cancel {fig=n13-hos-cancel width=0.9}
$\lambda = 50$ için $e^{i\lambda x^2}$'nin $[-1, 1]$ üzerindeki gerçek kısmı. $|x| \le \lambda^{-1/2} = 0.141$ bölgesinde (gölgeli) faz en çok $1$ değişir. Bu bölgenin dışında pozitif ve negatif dalgalar birbirini götürür.
:::

::: example ex:hos-size (Büyüklükler)
$\lambda = 100$ için @eq:hos-fresnel-size içindeki ana terimin modülü $\sqrt{\frac{\pi}{100}} = 0.1772$'dir. @eq:hos-linear içindeki integralin modülü $0.0101$'dir. $k \ge 2$ olmak üzere $x^k$ fazı için $\lambda |x|^k \le 1$ olan bölgenin uzunluğu $2 \lambda^{-1/k}$'dir ve integral bu mertebededir ($k = 4$ için @exr:hos-quartic).
:::

## Yalnızca limit olarak yakınsayan integraller

$e^{it^2}$'nin modülü $1$'dir, dolayısıyla bu fonksiyon $\mathbb{R}$ üzerinde integrallenebilir değildir. $F(\infty)$ sayısı bir *has olmayan integral*dir, yani sonlu aralıklar üzerindeki integrallerin limitidir. Aynı biçimde
$$ \int_{-\infty}^\infty e^{i\lambda x^2} \, dx = \lim_{u, v \to \infty} \int_{-u}^v e^{i\lambda x^2} \, dx = \sqrt{\pi/\lambda} \, e^{i\pi/4} . $$ {#eq:hos-improper}
Baskın yakınsaklık gibi teoremler has olmayan integraller için geçerli değildir. Bu yüzden sınırları, sonlu aralıklar üzerinde, aralığa bağlı olmayacak biçimde ispatlar ve limiti sonda alırız. Ayrıca $\lambda \to \infty$ ise önce, sabit tutulan $\lambda$ için, aralıktaki limit gelir.

::: check chk:hos-opening
1. Büyük $\lambda$ için $\lambda x^2$ fazı hangi $x$'lerde $x = 1$'deki değerinden en çok $1$ farklıdır?
2. $\int_{-\infty}^\infty e^{i\lambda (x^2 + 2x)} \, dx$'i has olmayan integral olarak bulmak için @eq:hos-improper eşitliğini kullanın.
3. @eq:hos-fresnel-size küçük $\lambda$ için neden hiçbir şey söylemez?
:::
