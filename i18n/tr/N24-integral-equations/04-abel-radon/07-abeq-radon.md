---
title: "Radon formülü"
source: content/N24-integral-equations/04-abel-radon/07-abeq-radon.md
source_hash: "a2ee30b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $f$, düzlemde herhangi bir pürüzsüz fonksiyon ve $x$ bir nokta olsun. $f$'nin doğru integrallerinden $f(x)$'i bulabilir miyiz? Johann Radon bunu 1917'de bir fikir daha ekleyerek cevapladı: $f$'yi $x$ etrafında döndürün ve ortalamasını alın. Ortalama, merkezi $x$ olan radyal bir fonksiyondur ve merkezdeki değeri hâlâ $f(x)$'tir.

Kompakt destekli sürekli bir $f$ fonksiyonu için şöyle olsun:
$$ F_x(q) = \frac{1}{2\pi} \int_0^{2\pi} Rf(\varphi, x \cdot \theta + q) \, d\varphi , \qquad q \ge 0 . $$ {#eq:abeq-tangent-mean}
Parametreleri $\varphi$ ve $x \cdot \theta + q$ olan doğru $\theta$'ya diktir ve $x + q\theta$'dan geçer. Demek ki $x$ merkezli ve $q$ yarıçaplı çembere teğettir ve $F_x(q)$, $x$'e $q$ uzaklığındaki bütün doğrular üzerinden integrallerin ortalamasıdır (@fig:abeq-tangents).

::: figure fig:abeq-tangents {fig=n24-abeq-tangents width=0.62}
$x$ noktasından aynı $q$ uzaklığındaki doğrular. $F_x(q)$ sayısı, $f$'nin bunların hepsi üzerinden integrallerinin ortalamasıdır. Boyalı bölge, $f$'nin 0 olmadığı kümedir.
:::

::: theorem thm:abeq-radon (Radon ters çevirme formülü) {lean="none: Mathlib has no Radon transform"}
$f \in C^2(\mathbb{R}^2)$'nin kompakt desteği olsun. Her $x \in \mathbb{R}^2$ için $F_x$ fonksiyonu $C^1[0, \infty)$'dadır ve şu geçerlidir:
$$ f(x) = - \frac1\pi \int_0^\infty \frac{F_x'(q)}{q} \, dq . $$ {#eq:abeq-radon}
İntegral mutlak yakınsaktır.
:::

Buna **Radon ters çevirme formülü** (Radon's inversion formula) denir. İspat yalnızca $f$'nin $C^1$'de olduğunu kullanır.

::: proof
$M(r) = \frac{1}{2\pi} \int_0^{2\pi} f \big( x + r (\cos \psi, \sin \psi) \big) \, d\psi$, $f$'nin $x$ merkezli ve $r$ yarıçaplı çember üzerindeki ortalaması olsun. $f$'nin türevleri kompakt destekli ve sürekli olduğundan integralin altında türev alabiliriz. Demek ki $M \in C^1[0, \infty)$, $M(0) = f(x)$ ve büyük $r$ için $M(r) = 0$'dır.

$F_x$'in, $M$'nin doğru integrali dönüşümü olduğunu iddia ediyoruz. @eq:abeq-tangent-mean ifadesindeki doğrunun noktaları, $t \in \mathbb{R}$ ile, $x + q\theta + t\theta^\perp$'dir. $r = \sqrt{q^2 + t^2}$ ve $q$ ile $t$'ye bağlı olan ama $\varphi$'ye bağlı olmayan bir $\psi$ açısıyla $q\theta + t\theta^\perp = r \big( \cos(\varphi + \psi), \sin(\varphi + \psi) \big)$'dir. $f$ fonksiyonu sınırlıdır ve desteği kompakttır, dolayısıyla Fubini teoremi şunu verir:
$$ F_x(q) = \int_{-\infty}^\infty \frac{1}{2\pi} \int_0^{2\pi} f \big( x + r (\cos(\varphi + \psi), \sin(\varphi + \psi)) \big) \, d\varphi \, dt = \int_{-\infty}^\infty M \big( \sqrt{q^2 + t^2} \big) \, dt . $$
İçteki integralde $\varphi + \psi$'nin yerine $\varphi$ koyduk; $2\pi$ periyotlu bir fonksiyon için buna izin vardır. Demek ki $F_x$, $M$'nin doğru integrali dönüşümüdür. @thm:abeq-radial-inversion teoreminin 1. maddesi gereğince $C^1[0, \infty)$'dadır ve $\frac{F_x'(q)}{q}$ integrallenebilirdir. @eq:abeq-center gereğince $M(0) = -\frac1\pi \int_0^\infty \frac{F_x'(q)}{q} \, dq$'dur.
:::

Formül nasıl hesaplanacağını söyler. $x$'ten her $q$ uzaklığındaki bütün doğrular üzerinden ortalamayı alın ve bunun $q$'dan $q + dq$'ya azalışını $\frac{1}{\pi q}$ ağırlığıyla toplayın. Sayılarla bu, kısa bir toplamdır.

::: algorithm alg:abeq-radon (Bir noktadaki değer)
Girdi: bir $d$ adımıyla $j = 0, 1, \dots$ için $F_x(jd)$ ortalaması olan `mean[j]`. Son eleman 0 olmalıdır. Çıktı: $f(x)$'in bir yaklaşık değeri. Her adımda $\frac1q$ çarpanının yerine ortadaki değeri konur. Bu, `examples/N24/abel` paketinin `Radon` fonksiyonudur ve ortalamaları `Tangents` hesaplar.

```go file=examples/N24/abel/abel.go region=radon
sum := 0.0
for j := 0; j+1 < len(mean); j++ {
    q := (float64(j) + 0.5) * d
    sum -= (mean[j+1] - mean[j]) / q
}
return sum / math.Pi
```
:::

::: example ex:abeq-radon-point (Merkez olmayan bir nokta)
$|x| \le 1$ için $f(x) = (1 - |x|^2)^3$ ve dışarıda 0 olsun. Bu fonksiyon $C^2$'dedir ve @eq:abeq-radial-powers gereğince $|p| \le 1$ için $Rf(\varphi, p) = \frac{32}{35} (1 - p^2)^{7/2}$'dir. $f$'yi, kesin değerin $(\frac34)^3 = 0.421875$ olduğu $x = (\frac12, 0)$'da hesaplarız. $x$'ten $q$ uzaklığında, $\varphi$ açılı doğru için $p = \frac12 \cos \varphi + q$'dur. Ortalamalar şunlardır:

| $q$ | 0 | 0.25 | 0.5 | 0.75 | 1 | 1.25 | 1.5 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $F_x(q)$ | 0.5985 | 0.5468 | 0.4120 | 0.2300 | 0.0754 | 0.0074 | 0 |

$d = 0.1$, $0.05$ ve $0.025$ adımlarıyla program $0.420940$, $0.421641$ ve $0.421816$ verir. Son toplamda, $q < \frac12$ olan doğrular $0.4218$ değerinin yalnızca $0.2494$'ünü verir. Gerisi $x$'ten daha uzak doğrulardan gelir.
:::

::: example ex:abeq-interior (Bir noktanın yakınındaki doğrular yetmez)
$0 < \varepsilon < b$ olsun. $C^1(\mathbb{R}^2)$'de, $|x| \ge b$ için $f(x) = 0$ olan radyal bir $f$ fonksiyonu vardır ki 0'a uzaklığı $\varepsilon$'dan küçük olan her doğru üzerinden integrali 0'dır, ama yine de $f(0) \ne 0$'dır.

Onu bulmak için önce doğru integrali dönüşümünü seçeriz. $F \ge 0$, $C^2[0, \infty)$'da, $\varepsilon < p < b$ için pozitif ve başka yerde 0 olan bir fonksiyon olsun, örneğin orada $F(p) = (p - \varepsilon)^3 (b - p)^3$. @eq:abeq-outside ifadesindeki $t$ değişkeniyle $G$, $C^2[0, b^2]$'dedir ve 0'da $G'$ ile birlikte 0'dır. @cor:abeq-smooth-data gereğince $u = \frac{1}{\sqrt\pi} J^{1/2} G'$ fonksiyonu, sağ yanı $G$ olan Abel denklemini çözer. $G'(0) = 0$ olduğundan $G' = J^1 G''$ ve $u = \frac{1}{\sqrt\pi} J^1 J^{1/2} G''$'dür, dolayısıyla $u \in C^1[0, b^2]$ ve $u(0) = u'(0) = 0$'dır. $|x| \le b$ için $f(x) = u(b^2 - |x|^2)$ ve dışarıda $f(x) = 0$ olsun. Bu, $C^1(\mathbb{R}^2)$'de bir fonksiyondur ve doğru integrali dönüşümü $F$'dir. @eq:abeq-center ve kısmi integrasyon gereğince şu geçerlidir:
$$ f(0) = - \frac1\pi \int_\varepsilon^b \frac{F'(p)}{p} \, dp = - \frac1\pi \int_\varepsilon^b \frac{F(p)}{p^2} \, dp < 0 . $$

Tıpta buna iç problem denir: vücudun küçük bir bölgesinden geçen ışınlar bu bölgedeki yoğunluğu belirlemez. Bölgeden geçmeyen ışınlar da gerekir.
:::

::: check chk:abeq-radon
1. $f(x) = e^{-\pi |x|^2}$ için @eq:abeq-center formülünü kullanın ve doğru integrali dönüşümünden $f(0)$'ı hesaplayın. Bu fonksiyonun kompakt desteği yoktur, ama formül onun için de geçerlidir.
2. $|x| \ge b$ için $f(x) = 0$ olsun. Hangi $q$'lar için kesinlikle $F_x(q) = 0$'dır?
3. $f$, $|x| < 1$ diski üzerinde 1 ve dışarıda 0 olan fonksiyon ve $|x| > 1$ olsun. O zaman $f(x) = 0$'dır. $F_x'(q)$'nun işareti hep aynı mıdır? @eq:abeq-radon ifadesindeki integral neden 0 olabilir?
:::
