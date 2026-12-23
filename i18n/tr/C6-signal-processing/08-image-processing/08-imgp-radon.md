---
title: "Gölgelerinden bir resim"
source: content/C6-signal-processing/08-image-processing/08-imgp-radon.md
source_hash: "e4b5206a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir X ışını bir cismin içinde zayıflar. Cisimden önceki ve sonraki şiddetlerinin oranının logaritması, yoğunluğun ışın boyunca integralidir. Bir tarayıcı bunu bir düzlemdeki bütün doğrular için ölçer. Her noktadaki yoğunluğu hesaplayabilir miyiz?

::: definition def:imgp-radon (Radon dönüşümü)
Bir $\varphi$ açısı için $\theta = (\cos\varphi, \sin\varphi)$ ve $\theta^\perp = (-\sin\varphi, \cos\varphi)$ olsun. $f \in L^1(\mathbb{R}^2)$ fonksiyonunun **Radon dönüşümü** (Radon transform) şudur:
$$ Rf(\varphi, s) = \int_{-\infty}^{\infty} f(s\theta + t\theta^\perp) \, dt . $$ {#eq:imgp-radon}
Sabit tutulan $\varphi$ için $Rf(\varphi, \cdot)$ fonksiyonu $f$'nin $\varphi$ açısındaki *izdüşümüdür*.
:::

::: lean def:imgp-radon
:::

Doğru, $\langle x, \theta \rangle = s$ olan $x$ noktalarından oluşur. $(s, t)$ koordinatlarında @thm:fub-fubini gereğince integral her $\varphi$ ve hemen her $s$ için vardır ve izdüşüm $L^1(\mathbb{R})$'dedir. $\varphi$ ve $\varphi + \pi$ açıları aynı doğruları verir, dolayısıyla $0 \le \varphi < \pi$ yeter.

::: example ex:imgp-discs (Bir disk ve iki disk)
$f$, yarıçapı $1$ olan $0$ merkezli diskte $1$, dışında $0$ olsun. $|s| < 1$ uzaklığındaki doğru diski $2\sqrt{1 - s^2}$ uzunluğunda bir kirişte keser. Demek ki her izdüşüm $|s| \le 1$ üzerinde $2\sqrt{1 - s^2}$, dışında $0$'dır.

Merkez $a$'ya taşınırsa izdüşüm $\langle a, \theta \rangle$ kadar kayar. Yarıçapı $1$, merkezleri $(2, 0)$ ve $(-2, 0)$ olan iki disk için $0$ açısındaki izdüşüm, $s = 2$ ve $s = -2$ çevresinde iki yarım elipsten oluşur. $90^\circ$ açısında ikisi üst üste gelir ve izdüşüm $4\sqrt{1 - s^2}$'dir. $4 |\cos\varphi| \ge 2$ olduğu sürece, yani merkezlerin ekseninden $60^\circ$'ye kadar, gölgeler örtüşmez.
:::

## İzdüşümler ve Fourier dönüşümü

::: theorem thm:imgp-fourier-slice (Fourier dilim teoremi) {lean="none: the Fourier slice theorem needs a rotation of the plane as a change of variables and Fubini for the Fourier transform of the projection, which has no short proof from Mathlib"}
$f \in L^1(\mathbb{R}^2)$ olsun. Her $\varphi$ açısı ve her $\sigma \in \mathbb{R}$ için izdüşümün Fourier dönüşümü şudur:
$$ \int_{-\infty}^{\infty} Rf(\varphi, s) \, e^{-2\pi i s \sigma} \, ds = \hat f(\sigma \theta) . $$ {#eq:imgp-fourier-slice}
:::

::: proof
$(s, t) \mapsto x = s\theta + t\theta^\perp$ dönüşümü bir dönmedir, dolayısıyla alanı korur ve $\langle x, \theta \rangle = s$'dir. @thm:fub-fubini gereğince şu geçerlidir:
$$ \hat f(\sigma\theta) = \int_{\mathbb{R}^2} f(x) \, e^{-2\pi i \sigma \langle x, \theta \rangle} \, dx = \int_{-\infty}^{\infty} \Big( \int_{-\infty}^{\infty} f(s\theta + t\theta^\perp) \, dt \Big) e^{-2\pi i s \sigma} \, ds . $$
:::

Demek ki izdüşümler $\hat f$'yi ve onunla birlikte, hemen her yerde, $f$'yi belirler (@cor:ftr-injective). $\mathbb{R}$ üzerindeki bir $w$ fonksiyonu için şunu yazarız:
$$ (B_w f)(x) = \int_0^\pi \int_{-\infty}^{\infty} |\sigma| \, w(\sigma) \, \hat f(\sigma\theta) \, e^{2\pi i \sigma \langle x, \theta \rangle} \, d\sigma \, d\varphi . $$ {#eq:imgp-back-projection}
Dilim teoremi gereğince $B_w f$ yalnızca $Rf$'ye bağlıdır. İçteki integral $\varphi$ açısındaki izdüşümü $|\sigma| \, w(\sigma)$ yanıtıyla filtreler ve sonucu $s = \langle x, \theta \rangle$ noktasında alır. Dıştaki integral, değerleri $x$'ten geçen bütün doğrular üzerinden toplar. Hepsine birlikte **filtrelenmiş geri izdüşüm** (filtered back-projection) denir.

::: theorem thm:imgp-filtered-back-projection (Filtrelenmiş geri izdüşüm) {lean="none: the filtered back-projection formula needs the Fourier slice theorem and Fourier inversion in polar coordinates, which Mathlib does not give in this form"}
$f \in L^1(\mathbb{R}^2)$ olsun.

1. $w \colon \mathbb{R} \to \mathbb{C}$ ölçülebilir bir çift fonksiyon olsun ve $\int |\sigma| \, |w(\sigma)| \, d\sigma < \infty$ olsun. O zaman @eq:imgp-back-projection çift katlı integrali her $x$ için mutlak yakınsar ve $B_w f = W * f$'dir; burada $W$ şu sınırlı sürekli fonksiyondur:
$$ W(x) = \int_{\mathbb{R}^2} w(|\xi|) \, e^{2\pi i x \cdot \xi} \, d\xi . $$ {#eq:imgp-point-spread}
2. $f$ sürekli ve $\hat f \in L^1(\mathbb{R}^2)$ ise $w = 1$ için çift katlı integral her $x$ için mutlak yakınsar ve $B_1 f(x) = f(x)$'tir.
:::

::: proof
$\mathbb{R}^2$ üzerinde negatif olmayan ya da integrallenebilir bir $G$ Borel fonksiyonu için @thm:cvar-polar ve çemberin iki yarıya bölünmesi şunu verir:
$$ \int_{\mathbb{R}^2} G(\xi) \, d\xi = \int_0^\pi \int_{-\infty}^{\infty} G(\sigma\theta) \, |\sigma| \, d\sigma \, d\varphi . $$ {#eq:imgp-polar}

Madde 1. $w$'yi ölçüsü $0$ olan bir kümede değiştirebilir ve bir Borel fonksiyonu olarak alabiliriz. $G = |w(|\xi|)|$ ile @eq:imgp-polar gereğince $w(|\xi|)$ fonksiyonu $\mathbb{R}^2$ üzerinde integrallenebilirdir. Demek ki $W$ vardır ve sınırlıdır; @thm:mct-dominated gereğince de süreklidir. $|\hat f| \le \lVert f \rVert_1$ olduğundan $G(\xi) = w(|\xi|) \, \hat f(\xi) \, e^{2\pi i x \cdot \xi}$ fonksiyonu da integrallenebilirdir. Şimdi @eq:imgp-polar ve $\hat f$'nin tanımı şunu verir:
$$ (B_w f)(x) = \int_{\mathbb{R}^2} w(|\xi|) \Big( \int_{\mathbb{R}^2} f(y) \, e^{-2\pi i y \cdot \xi} \, dy \Big) e^{2\pi i x \cdot \xi} \, d\xi = \int_{\mathbb{R}^2} f(y) \, W(x - y) \, dy . $$
$|w(|\xi|)| \, |f(y)|$ fonksiyonu $\mathbb{R}^2 \times \mathbb{R}^2$ üzerinde integrallenebilir olduğundan integrallerin sırasını değiştirebiliriz.

Madde 2. $G(\xi) = \hat f(\xi) e^{2\pi i x \cdot \xi}$ ile @eq:imgp-polar gereğince çift katlı integral mutlak yakınsar ve $\int \hat f(\xi) e^{2\pi i x \cdot \xi} d\xi$'ye eşittir. Bu, @thm:ftr-inversion teoreminin 2. maddesi gereğince $f(x)$'tir.
:::

2\. maddede içteki integral hemen her $\varphi$ için vardır. 1\. madde $f$ hakkında $L^1$'den fazla hiçbir şey istemez, dolayısıyla diskleri ve kenarları olan başka resimleri kapsar. Bedeli küçük bir bulanıklıktır.

## Program

$M$ tane $\varphi_k = \frac{\pi k}{M}$ açımızın ve $s = l d$'deki değerlerin olduğunu varsayalım. Aralarındaki uzaklık $d$ olan örnekler $\frac{1}{2d}$'ye kadar frekansları taşır, dolayısıyla $|\sigma| \le \frac{1}{2d}$ için $w = 1$, ötesinde $w = 0$ alırız. Bu banttaki $|\sigma|$ filtresinin $K$ çekirdeği şöyledir:
$$ K(0) = \frac{1}{4d^2} , \qquad K(ld) = 0 \text{, çift sayılar için: } l \ne 0 , \qquad K(ld) = -\frac{1}{\pi^2 l^2 d^2} \text{, tek sayılar için: } l $$ {#eq:imgp-ramp-kernel}
(@exr:imgp-ramp-kernel).

::: algorithm alg:imgp-back-projection (Filtrelenmiş geri izdüşüm)
Girdi: $|l| \le r$ için, $\varphi_k$ açısındaki ve $ld$ yerindeki izdüşüm olan `p[k][l+r]`. `Kernel(l, d)`, $d \, K(ld)$'dir, dolayısıyla `j` üzerinden toplam evrişimin integraline yaklaşır. İzdüşümler $|s| > rd$ için $0$ olmalıdır. Program, $|x| \le rd$ için $f$'ye yaklaşan bir fonksiyon döndürür. Daha uzakta $x$'ten geçen doğruların bazılarını atlar ve değerleri yanlıştır.

```go file=examples/C6/imaging/radon.go region=backprojection
q := New(angles, 2*r+1, func(k, l int) float64 { // filter each projection
    s := 0.0
    for j := range p[k] {
        s += Kernel(l-j, d) * p[k][j]
    }
    return s
})
return func(x, y float64) float64 {
    s := 0.0
    for k := range q { // add the value on the line through (x, y) with the angle phi
        phi := math.Pi * float64(k) / float64(angles)
        at := (x*math.Cos(phi)+y*math.Sin(phi))/d + float64(r)
        l := int(math.Floor(at))
        if l >= 0 && l < 2*r {
            s += q[k][l] + (at-float64(l))*(q[k][l+1]-q[k][l])
        }
    }
    return s * math.Pi / float64(angles)
}
```
:::

@ex:imgp-discs örneğindeki disk için $180$ açı ve $d = \frac1{64}$ ile program merkezde $0.9997$ verir. @fig:imgp-back-projection onu yedi elipslik bir resim üzerinde gösterir.

::: figure fig:imgp-back-projection {fig=c6-imgp-back-projection width=0.95}
Soldan sağa: resim; $\varphi$ yukarıdan aşağıya, $s$ soldan sağa artmak üzere izdüşümleri; ve $8$, $32$ ve $180$ açıdan elde edilen sonuçlar.
:::

Az sayıda açı, çizgiler hâlinde izler bırakır. $64 \times 64$ piksel üzerinde ortalama karesel hatanın karekökü $8$ açı için $0.393$, $32$ açı için $0.112$ ve $180$ açı için $0.063$'tür. Karenin köşeleri $|x| \le 1$ diskinin dışındadır ve son karesel hatanın $\%30$'unu taşır.

$|\sigma|$ çarpanı yüksek frekansları, dolayısıyla gürültüyü büyütür. İzdüşümlerin örneklerinde standart sapması $\sigma_0$ olan bağımsız gürültü olsun. Merkezde interpolasyon gerekmez. Bütün $l$ tam sayıları üzerinden $\sum_l d^2 K(ld)^2 = \frac{1}{12 d^2}$ olduğundan oradaki sonuçta gürültü yaklaşık şudur:
$$ \frac{\pi}{M} \sqrt{ \frac{M \sigma_0^2}{12 d^2} } = \frac{\pi \sigma_0}{d \sqrt{12 M}} . $$ {#eq:imgp-scan-noise}
$\sigma_0 = 0.01$, $M = 180$ ve $d = \frac1{64}$ için bu $0.043$'tür. $d$ uzaklığının yarısı gürültünün iki katını verir.

::: check chk:imgp-radon
1. $\int Rf(\varphi, s) \, ds$ nedir ve $\varphi$'ye nasıl bağlıdır?
2. Küçük, yoğun bir top $(1, 1)$ noktasındadır. $0^\circ$, $45^\circ$ ve $135^\circ$ açılarında gölgesi nerededir?
3. $|\sigma|$ filtresi atılsaydı @fig:imgp-back-projection içindeki hangi parça değişirdi?
:::
