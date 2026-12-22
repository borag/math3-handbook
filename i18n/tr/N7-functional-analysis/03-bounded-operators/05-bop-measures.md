---
title: "$C(K)$ uzayının duali"
source: content/N7-functional-analysis/03-bounded-operators/05-bop-measures.md
source_hash: "3f693a6e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N3, Bölüm 14, N7'nin $C(K)$'nin dualini ölçülerle betimleyeceğine söz verdi. İşi N6 yaptı. Kompakt bir Hausdorff uzayı $K$ için her sürekli fonksiyon sonsuzda sıfıra gider, dolayısıyla $C(K) = C_0(K)$ olur ve @thm:rmk-dual duali verir.

Her $f \in C(K)^*$, $K$ üzerindeki tek bir $\nu$ işaretli Radon ölçüsü için $f = \Lambda_\nu$'dür; burada şunlar geçerlidir:
$$ \Lambda_\nu(u) = \int_K u \, d\nu , \qquad \lVert \Lambda_\nu \rVert = |\nu|(K) . $$
Burada $|\nu|$, $\nu$'nün toplam değişimidir (@def:radn-total-variation). $K$ üzerindeki işaretli Radon ölçüleri bir vektör uzayı oluşturur ve $|\nu|(K)$ bu uzayda bir normdur. Demek ki teorem, $\nu \mapsto \Lambda_\nu$'nün $C(K)^*$ üzerine normu koruyan doğrusal birebir örten bir dönüşüm olduğunu söyler. $c_0$ için olduğu gibi, $C(K)$'nin duali, toplam değişim normuyla $K$ üzerindeki işaretli Radon ölçülerinin uzayıdır, deriz.

Bu kısımda $K$ harfi, telin operatörü değil, kompakt bir uzaydır.

## Nokta kütleleri ve yoğunluklar

Örneklerin çoğunu iki tür ölçü verir. Bir $\delta_c$ nokta kütlesi, normu $1$ olan $u \mapsto u(c)$ değerlendirmesini verir. Pozitif bir $\mu$ ölçüsüne göre bir $w \in L^1(K, \mu)$ yoğunluğu, normu $\int |w| \, d\mu$ olan $u \mapsto \int u \, w \, d\mu$ fonksiyonelini verir (@prop:radn-density-parts). Nokta kütleleri $\mu$-ölçüsü $0$ olan noktalarda bulunuyorsa iki türün toplamında normlar toplanır, çünkü o zaman ölçüler karşılıklı tekildir.

::: example ex:bop-two-points (İki değerin farkı)
$C[0, 1]$ üzerinde $f(u) = u(0) - u(1)$ olsun. O zaman $\nu = \delta_0 - \delta_1$ ile $f = \Lambda_\nu$ ve $|\nu| = \delta_0 + \delta_1$ olur. Demek ki $\lVert f \rVert = 2$'dir. Norma ulaşılır: $u(x) = 1 - 2x$ için $\lVert u \rVert_\infty = 1$ ve $f(u) = 2$'dir.
:::

Pozitif fonksiyoneller daha da basittir. Her $u \ge 0$ için $f(u) \ge 0$ ise ölçüsü pozitiftir ve $\lVert f \rVert = \nu(K) = f(1)$ olur. $1$ sabitinde norma ulaşılır.

## Sınırlı değişimli fonksiyonlar

$[a, b]$ üzerinde aynı teoremin daha eski bir biçimi vardır. Riesz 1909'da her $f \in C[a, b]^*$'ın, sınırlı değişimli bir $\alpha$ için $V_a^b(\alpha) = \lVert f \rVert$ olan bir $f(u) = \int_a^b u \, d\alpha$ Riemann-Stieltjes integrali olduğunu ispatladı (@thm:bv-riesz, [@riesz1909]). Ölçü ile fonksiyon, $x > a$ için $\alpha(x) = \nu([a, x])$ ve $\alpha(a) = 0$ ile birbirine bağlıdır. Demek ki $\alpha$, $(a, b)$ içinde sağdan süreklidir. $\alpha$'nın bir sıçraması $\nu$'nün bir nokta kütlesidir, $\alpha$'nın pürüzsüz olduğu bir parça ise bir $\alpha'$ yoğunluğudur.

::: example ex:bop-variation (Bir sıçrama ve bir eğim)
$C[0, 1]$ üzerinde $f(u) = \int_0^1 u(x) \, dx - u(\frac12)$ olsun. $m$ Lebesgue ölçüsü olmak üzere ölçüsü $\nu = m - \delta_{1/2}$, fonksiyonu ise şudur:
$$ \alpha(x) = x \ \text{ şu durumda: } 0 \le x < \tfrac12 , \qquad \alpha(x) = x - 1 \ \text{ şu durumda: } \tfrac12 \le x \le 1 . $$
@fig:bop-variation içindeki resim $\alpha$'yı gösteriyor. Değişimi $\frac12 + 1 + \frac12 = 2$'dir, dolayısıyla $\lVert f \rVert = 2$ olur. Bu norma ulaşılmaz. $|u| \le 1$ ve $f(u) = 2$ ise hemen her yerde $u = 1$ ve $u(\frac12) = -1$ olur; bunu hiçbir sürekli $u$ sağlamaz. $\frac12$ çevresinde $-1$'e indiği kısa bir aralık dışında $1$ olan sürekli bir $u$, $2$'ye yakın $f(u)$ değerleri verir.
:::

::: figure fig:bop-variation {fig=n7-bop-variation width=0.7}
$[0, 1]$ üzerinde $u \mapsto \int_0^1 u - u(\frac12)$ fonksiyonelinin $\alpha$ fonksiyonu. Lebesgue ölçüsünün yoğunluğu olan $1$ eğimiyle yükselir ve $x = \frac12$ noktasında $1$ kadar aşağı sıçrar; bu, $-\delta_{1/2}$ nokta kütlesidir. Toplam değişimi $2$'dir, yani fonksiyonelin normudur.
:::

$w \in L^1[0, 1]$ olmak üzere $u \mapsto \int u \, w \, dm$ fonksiyonelinin normuna, ancak ve ancak $|u| \le 1$ olan ve $w \ne 0$ olan kümede hemen her yerde $w$'nin işaretine eşit olan sürekli bir $u$ varsa ulaşılır. $w = \mathbb{1}_{[0, 1/2]} - \mathbb{1}_{(1/2, 1]}$ için norm $1$'dir ve $|u| \le 1$ olan sürekli bir $u$'nun $\frac12$'de $1$'den $-1$'e sıçraması gerekirdi.

$C[0, 1]$'in duali $C[0, 1]$'in kendisinden çok daha büyüktür. Yoğunluğu olan ölçüler olarak $L^1[0, 1]$'i içerir ve her nokta kütlesini içerir. İki farklı nokta kütlesinin uzaklığı $\lVert \delta_s - \delta_t \rVert = 2$'dir. Demek ki dualde, birbirine uzaklığı $2$ olan sayılamaz çoklukta noktadan oluşan bir küme vardır ve $C[0, 1]$ ayrılabilir olduğu hâlde duali ayrılabilir değildir. Bölüm 7 bu dual üzerindeki zayıf-yıldız topolojisini inceler; bu topolojide $t \to s$ iken $\delta_t \to \delta_s$ olur.

::: check chk:bop-measures
1. $C[0, 1]$ üzerinde $u \mapsto u(0) + u(\frac12) + u(1)$ fonksiyonelinin normunu ve bu norma ulaşan bir $u$ bulun.
2. $C[0, 1]$ üzerinde $u \mapsto \int_0^1 x \, u(x) \, dx - u(1)$ fonksiyonelinin normunu bulun. Bu norma ulaşılır mı?
3. $f$, $C[0, 1]$ üzerinde pozitif olsun. Neden $\lVert f \rVert = f(1)$ olur?
:::
