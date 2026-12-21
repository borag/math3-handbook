---
title: Korunumlu sistemler
source: content/N4-ordinary-differential-equations/11-phase-plane/03-phpl-conservative.md
source_hash: "c6a68495"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir doğru üzerindeki bir parçacık, yalnızca konumuna bağlı bir kuvvet hisseder. Newton yasası $x'' = F(x)$ denklemini verir ve böyle bir denklemin bir ilk integrali vardır: enerjisi. Enerjinin düzey eğrileri yörüngelerdir, bu yüzden bütün portre tek değişkenli tek bir fonksiyonun grafiğinden çıkar.

::: definition def:phpl-conservative (Korunumlu sistem)
$I$ açık bir aralık ve $V \colon I \to \mathbb{R}$ fonksiyonu $C^2$ sınıfından olsun. $x'' = -V'(x)$ denklemi ya da
$$ x' = y , \qquad y' = -V'(x) $$ {#eq:phpl-conservative}
sistemine $W = I \times \mathbb{R}$ üzerinde bir **korunumlu sistem** (conservative system) denir, $V$ fonksiyonuna da sistemin **potansiyel enerji**si (potential energy) denir. $E(x, y) = \tfrac12 y^2 + V(x)$ fonksiyonu onun enerjisidir.
:::

::: lean def:phpl-conservative
:::

$I$ üzerindeki her sürekli $F$ kuvvetinin bir potansiyeli vardır: $V(x) = -\int_{x_0}^x F(s) \, ds$. Bu yüzden $F$ fonksiyonu $C^1$ sınıfından olan her $x'' = F(x)$ denklemi korunumlu bir sistemdir. $x'' = -\sin x$ sarkacı için $V = -\cos x$, $x'' = -x - x^3$ yayı için $V = \tfrac12 x^2 + \tfrac14 x^4$ olur.

::: theorem thm:phpl-energy (Enerji korunur)
@eq:phpl-conservative korunumlu sistemi için:

1. $E$ enerjisi bir ilk integraldir, yani her yörünge $E$'nin bir düzey kümesinde yer alır;
2. $(x(t), y(t))$ bir çözümse $(x(-t), -y(-t))$ de bir çözümdür. Bu yüzden portre $x$-eksenine göre simetriktir ve zamanın yönü tersine döner;
3. denge noktaları $V'(c) = 0$ olan $(c, 0)$ noktalarıdır ve $V''(c) < 0$ ise $(c, 0)$, $\pm\sqrt{-V''(c)}$ özdeğerleriyle bir eyerdir.
:::

::: proof
1. Bir çözüm boyunca $\frac{d}{dt} E = y y' + V'(x) x' = -y V'(x) + V'(x) y = 0$. Yani $E$ her çözüm boyunca sabittir (@def:exu-first-integral).

2. $u(t) = x(-t)$ ve $v(t) = -y(-t)$ olsun. O zaman $u'(t) = -x'(-t) = -y(-t) = v(t)$ ve $v'(t) = y'(-t) = -V'(x(-t)) = -V'(u(t))$.

3. Alan, $y = 0$ ve $V'(x) = 0$ olduğu yerde sıfırdır. $(c, 0)$ noktasındaki Jacobi matrisi $\begin{pmatrix} 0 & 1 \\ -V''(c) & 0 \end{pmatrix}$ ve karakteristik polinomu $\lambda^2 + V''(c)$ olur. $V''(c) < 0$ ise kökleri gerçek ve zıt işaretlidir.
:::

::: lean thm:phpl-energy
:::

$V''(c) > 0$ olan bir $c$ noktasında doğrusal sistem bir merkezdir ve doğrusal tür hiçbir şeye karar vermez (@sec:phpl-portraits kısmındaki tarifin 2. adımı). Enerji karar verir. $E = e$ düzey kümesi, $V(x) \le e$ olan $x$ değerleri için $y = \pm\sqrt{2(e - V(x))}$ noktalarının kümesidir. Toplam enerjisi $e$ olan ve $V$'nin grafiği üzerinde yuvarlanan bir bilye düşünün. Bilye $V(x) \le e$ olan yerde hareket eder ve $V(x) = e$ olan yerde geri döner. İki dönüş noktası arasındaki bir kuyudaysa sonsuza kadar ileri geri yuvarlanır.

::: proposition prop:phpl-period (Bir kuyudaki hareket)
$a < b$, $I$ içinde $V(a) = V(b) = e$ olan noktalar olsun. $a < x < b$ için $V(x) < e$ ve $V'(a) < 0 < V'(b)$ olsun. O zaman
$$ C = \{ (x, y) : a \le x \le b , \ y^2 = 2(e - V(x)) \} $$
kümesi denge noktası içermeyen kapalı bir eğridir, tek bir yörüngedir ve üzerindeki çözümler şu periyotla periyodiktir:
$$ T = 2 \int_a^b \frac{dx}{\sqrt{2(e - V(x))}} . $$ {#eq:phpl-period}
:::

::: proof
$C$ kümesi, $[a, b]$ üzerinde $\pm\sqrt{2(e - V(x))}$ fonksiyonlarının grafiklerinin birleşimidir ve bu grafikler $(a, 0)$ ve $(b, 0)$ noktalarında buluşur. $C$ üzerinde $y = 0$ yalnızca bu iki noktada olur ve orada $V' \ne 0$ olur. Yani $C$ hiçbir denge noktası içermez. İntegral yakınsar: $a$ yakınında $V'(a) < 0$ olduğundan $e - V(x) \ge \frac12 |V'(a)| (x - a)$ olur, bu yüzden integrand en çok bir sabit çarpı $(x - a)^{-1/2}$ kadardır. Aynısı $b$ yakınında da geçerlidir. $\tau = \int_a^b dx / \sqrt{2(e - V(x))}$ olsun.

$V'(a) < 0 < V'(b)$ olduğundan $a$'nın hemen solunda ve $b$'nin hemen sağında $V > e$ olur. Bu yüzden öyle bir $\eta > 0$ vardır ki $E = e$ düzey kümesi $(a - \eta, b + \eta) \times \mathbb{R}$ şeridiyle tam olarak $C$'de kesişir. $C$ üzerinde başlayan bir çözüm düzey kümesinde kalır ve süreklilikten dolayı $C$'den onun başka bir kısmına sıçrayamaz. Yani $C$ değişmezdir. $C$ kompakt olduğundan @thm:exu-blowup, $(x(0), y(0)) = (a, 0)$ olan çözümün her zaman için var olduğunu gösterir. $t = 0$ anında $y' = -V'(a) > 0$ olduğundan $(0, t^*)$ aralığında $y > 0$ olur ve bu aralığı maksimal alırız. Bu aralıkta $x$ artar ve $x' = \sqrt{2(e - V(x))}$ olur. Değişkenlerine ayırma, $0 < t < t^*$ için $t = \int_a^{x(t)} ds / \sqrt{2(e - V(s))} \le \tau$ verir. Yani $t^*$ sonludur, $y(t^*) = 0$ olur ve $x$, $a$'dan artmış olduğundan $x(t^*) = b$ olur. O zaman $t^* = \tau$. $(b, 0)$ noktasında $-V'(b)$ kuvveti negatiftir ve $C$'nin alt yarısında aynı argüman çözümü $2\tau$ anında $(a, 0)$ noktasına geri getirir. Böylece çözüm başlangıcına döner, @exr:exu-periodic gereğince $2\tau$ periyoduyla periyodiktir ve yörüngesi $C$'nin iki yarısının her noktasından geçer.
:::

Bu, Bölüm 3'teki iddiayı korunumlu bir sistemin kapalı düzey eğrileri için ispatlar. @sec:phpl-index ise bunu her ilk integral için ispatlar. $V$'nin kesin bir minimumu, bu tür eğrilerden oluşan bütün bir aile verir.

::: corollary cor:phpl-minimum (Potansiyelin bir minimumu bir merkezdir)
$V'(c) = 0$ ve $V''(c) > 0$ olsun. O zaman $(c, 0)$ noktasının, $(c, 0)$ dışındaki her yörüngenin $(c, 0)$ etrafında kapalı bir yörünge olduğu bir komşuluğu vardır.
:::

::: proof
$[c - \delta, c + \delta]$ üzerinde $V'' > 0$ olacak şekilde $\delta > 0$ seçin. O zaman $V'$ artar, bu yüzden $[c - \delta, c)$ üzerinde $V' < 0$ ve $(c, c + \delta]$ üzerinde $V' > 0$ olur. $m = \min \{ V(c - \delta), V(c + \delta) \} > V(c)$ olsun. $V(c) < e < m$ için ara değer teoremi, $V(a) = V(b) = e$ olan bir $a \in (c - \delta, c)$ ve bir $b \in (c, c + \delta)$ verir ve @prop:phpl-period uygulanır. $\{ E < m \} \cap ((c - \delta, c + \delta) \times \mathbb{R})$ kümesi $(c, 0)$ noktasının bir komşuluğudur ve $(c, 0)$ dışındaki her noktası bu eğrilerden birinin üzerindedir.
:::

## Sarkaç ve çift kuyu

Sarkaç için $V = -\cos x$ ve $V''(0) = 1$ olur. Genliği $a \in (0, \pi)$ olan yörüngede $e = -\cos a$ olur ve yörünge $\pm a$ noktalarında döner. $k = \sin(a/2)$ olmak üzere $\sin(x/2) = k \sin\varphi$ yerine koyması @eq:phpl-period integralini şu biçime getirir:
$$ T(a) = 4 \int_0^{\pi/2} \frac{d\varphi}{\sqrt{1 - k^2 \sin^2\varphi}} , $$ {#eq:phpl-pendulum-period}
Bu, birinci tür tam bir eliptik integraldir. Küçük $a$ için integrand $1 + \frac12 k^2 \sin^2\varphi$ değerine yakındır ve $T(a) \approx 2\pi(1 + a^2/16)$ olur. $a \to \pi$ iken $k \to 1$ ve $T(a) \to \infty$ olur, çünkü yörünge $(\pi, 0)$ eyerine yaklaşır ve orada yavaş hareket eder. @fig:phpl-period grafiği gösteriyor.

::: figure fig:phpl-period {fig=n4-phpl-period width=0.9}
Genliği $a$ olan sarkacın $T(a)$ periyodu, @eq:phpl-pendulum-period ile hesaplanmış (vurgu renginde) ve $2\pi(1 + a^2/16)$ yaklaşımı (kesikli). $T = 2\pi$ doğrusu, $x'' = -x$ doğrusal denkleminin periyodudur. $a = \pi/2$ için periyot $7.416$, $a = 3$ için $16.16$ olur.
:::

::: pitfall pit:phpl-isochronous (Sarkaç kusursuz bir saat değildir)
$x'' = -x$ doğrusal denkleminin periyodu her genlik için $2\pi$'dir ve aynısını sarkaç için söylemek cazip gelir. $\pi/3$ genliği için, yani $60$ derecede, periyot $6.743$ olur ve $2\pi$'den $\%7$ fazladır. Sarkaçlı bir saat, ancak genliği sabit kalırsa zamanı doğru tutar.
:::

::: example ex:phpl-double-well (İki kuyulu bir potansiyel)
$V(x) = \frac14 x^4 - \frac13 x^3 - x^2$ olsun. O zaman $V'(x) = x(x - 2)(x + 1)$ ve $V''(x) = 3x^2 - 2x - 2$ olur. Kuyular $-1$ noktasında ($V = -\frac{5}{12}$, $V'' = 3$) ve $2$ noktasındadır ($V = -\frac83$, $V'' = 6$). İkisinin arasında $0$ noktasında tümsek vardır ($V = 0$, $V'' = -2$). Yani @cor:phpl-minimum gereğince $(-1, 0)$ ve $(2, 0)$ merkezdir, $(0, 0)$ ise $\pm\sqrt2$ özdeğerleriyle bir eyerdir.

Eyerin $E = 0$ düzeyi eksenle $3x^2 - 4x - 12$ polinomunun $-1.4415$ ve $2.7749$ köklerinde kesişir. Bu bir sekiz şeklidir: her biri eyerden çıkıp ona geri dönen iki halka. Bunlar eyerin ayırıcı eğrileridir. $V(-1) < E < 0$ olan yörüngeler sol kuyunun etrafında döner, sağ halkanın içindeki $-\frac83 < E < 0$ olan yörüngeler sağ kuyunun etrafında döner, $E > 0$ olanlar ise ikisinin etrafında döner. @fig:phpl-potential, potansiyeli portrenin üstüne çiziyor. @eq:phpl-period ile hesaplanan periyotlar aynı hikâyeyi anlatır. Sol kuyuda periyotlar, $(-0.8, 0)$, $(-0.5, 0)$ ve $(-0.2, 0)$ noktalarından geçen yörüngeler için doğrusal değer $2\pi/\sqrt3 = 3.628$'den başlayarak $3.707$, $4.118$ ve $5.226$ değerlerine yükselir. Sağ kuyuda periyotlar, $(1.8, 0)$, $(1, 0)$ ve $(0.5, 0)$ için $2\pi/\sqrt6 = 2.565$'ten başlayarak $2.586$, $3.057$ ve $3.887$ değerlerine yükselir. Sekiz şeklinin dışında periyotlar yeniden düşer: $(2.9, 0)$ üzerinden $5.454$ ve $(3.2, 0)$ üzerinden $3.750$.
:::

::: figure fig:phpl-potential {fig=n4-phpl-potential panels=2 width=1.0}
(a) $V(x) = \frac14 x^4 - \frac13 x^3 - x^2$ potansiyeli ve aşağıdaki yörüngelerin enerji düzeyleri. (b) $x'' = -V'(x)$ portresi: $(-1, 0)$ ve $(2, 0)$ merkezlerinin (noktalar) etrafındaki ve her ikisinin etrafındaki $E = \frac12 y^2 + V(x)$ düzey eğrileri. $E = 0$ sekiz şekli (vurgu renginde) $(0, 0)$ eyerini kendisine bağlar ve eksenle $-1.4415$ ve $2.7749$ noktalarında kesişir.
:::

Bir ayırıcı eğrinin yakınında periyot sınırsız büyür. Eyere yakın yerde $V(x) \approx -x^2$ olur ve @eq:phpl-period integralinin $x = 0$ yakınındaki kısmı $\int dx / \sqrt{2(e + x^2)}$ gibi davranır. Bu integral $e \to 0$ iken $\log(1/|e|)$ gibi büyür. Yörünge eyerin yakınında giderek daha fazla zaman geçirir.

::: check chk:phpl-conservative
1. $x'' = -x + x^3$ için potansiyeli, denge noktalarını ve türlerini bulun.
2. Korunumlu bir sistemin bir denge noktası neden hiçbir zaman kararlı bir odak olamaz?
3. $x'' = -4x - x^3$ denkleminin $0$ etrafındaki küçük salınımlarının periyodu kaçtır?
:::
