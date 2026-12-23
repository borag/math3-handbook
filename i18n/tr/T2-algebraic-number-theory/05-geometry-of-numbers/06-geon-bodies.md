---
title: "Bir sayı cismi için dışbükey cisimler"
source: content/T2-algebraic-number-theory/05-geometry-of-numbers/06-geon-bodies.md
source_hash: "8a5beb42"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{a}$'nın normu küçük olan bir elemanını bulmak için, $\mathbb{R}^n$'de üzerinde @eq:geon-norm fonksiyonunun küçük olduğu simetrik bir dışbükey kümeye ihtiyacımız vardır. Sanal kuadratik bir cisim için $\lvert\operatorname{N}\rvert \leq c$ olan bütün noktaların kümesi bir disktir. Derecesi $n \geq 2$ olan öteki cisimler için bu küme dışbükey değildir. $\mathbb{Q}(\sqrt2)$ için hiperbollerin dört kolu arasındaki bölgedir. Demek ki böyle bir bölgenin içinde bir dışbükey küme seçiyoruz. İki seçim yararlıdır.

## Her gömme için bir sınır

Birinci kümenin her gömme için bir sınırı vardır.

::: proposition prop:geon-box (Verilen sınırları olan bir eleman)
$\mathfrak{a}$, $\mathcal{O}_K$'nin sıfırdan farklı bir ideali olsun ve $c_1, \dots, c_{r_1+r_2}$ şunu sağlayan pozitif sayılar olsun:
$$ \prod_{i=1}^{r_1} c_i \cdot \prod_{i=r_1+1}^{r_1+r_2} c_i^2 \;\geq\; \Bigl( \frac2\pi \Bigr)^{r_2}\sqrt{\lvert d_K \rvert} \cdot \operatorname{N}\mathfrak{a} . $$
O zaman $i = 1, \dots, r_1 + r_2$ için $\lvert\sigma_i(\alpha)\rvert \leq c_i$ olan bir $\alpha \in \mathfrak{a}$, $\alpha \neq 0$ vardır.
:::

::: proof
$\lvert x_i \rvert \leq c_i$ ve $\lvert z_k \rvert \leq c_{r_1+k}$ olan noktaların kümesi, aralıkların ve disklerin bir çarpımıdır. Kompakt, dışbükey ve simetriktir ve hacmi şudur:
$$ \prod_{i=1}^{r_1} 2c_i \cdot \prod_{i=r_1+1}^{r_1+r_2} \pi c_i^2 \;\geq\; 2^{r_1}\pi^{r_2}\Bigl( \frac2\pi \Bigr)^{r_2}\sqrt{\lvert d_K \rvert} \cdot \operatorname{N}\mathfrak{a} = 2^{r_1+r_2}\sqrt{\lvert d_K \rvert} \cdot \operatorname{N}\mathfrak{a} . $$
@thm:geon-covolume gereğince son sayı $2^{r_1+2r_2}\operatorname{covol}(j_K(\mathfrak{a})) = 2^n\operatorname{covol}(j_K(\mathfrak{a}))$'dır. Demek ki @cor:geon-compact elemanı verir.
:::

::: lean prop:geon-box
:::

Elemanın normunun mutlak değeri en çok $\prod c_i \prod c_i^2$'dir, dolayısıyla en küçük çarpımla $\lvert\operatorname{N}(\alpha)\rvert \leq (2/\pi)^{r_2}\sqrt{\lvert d_K \rvert} \cdot \operatorname{N}\mathfrak{a}$ elde ederiz. Bu, zaten istediğimiz tipte bir sınırdır. Ama kutunun, bir yönde uzun ve ötekilerde ince olma özgürlüğü vardır. @sec:geon-hermite bu özgürlüğü kullanır.

## Norm için en iyi dışbükey cisim

İkinci küme norm için daha iyi bir sınır verir. $t > 0$ için şöyle olsun:
$$ B_{r_1,r_2}(t) = \Bigl\{ (x_1, \dots, x_{r_1}, z_1, \dots, z_{r_2}) \in \mathbb{R}^n : \sum_{i=1}^{r_1}\lvert x_i \rvert + 2\sum_{k=1}^{r_2}\lvert z_k \rvert \leq t \Bigr\} . $$ {#eq:geon-body}
$2$ çarpanı, karmaşık bir koordinat iki gömmenin yerini tuttuğu için oradadır. Bir $j_K(\alpha)$ noktası için toplam, $n$ tane $\sigma$ gömmesinin hepsi üzerinden $\sum\lvert\sigma(\alpha)\rvert$'dır. Dışbükey cisim, $\mathbb{Q}(\sqrt2)$ için @fig:geon-real-field şeklindeki karedir, $\mathbb{Q}(\sqrt{-5})$ için yarıçapı $t/2$ olan bir disktir, $\mathbb{Q}(\sqrt[3]2)$ için ise bir çift konidir (@fig:geon-body).

::: figure fig:geon-body {fig=t2-geon-body width=0.37}
Yalnız bir gerçek gömmesi olan bir kübik cisim için, $\mathbb{R} \times \mathbb{C}$'deki $\lvert x \rvert + 2\lvert z \rvert \leq t$ dışbükey cismi. Yarıçapı $t/2$ olan ortak bir disk üzerinde, her birinin yüksekliği $t$ olan iki konidir. @lem:geon-volume lemmasının söylediği gibi hacmi $2 \cdot \frac13 \cdot \pi\frac{t^2}{4} \cdot t = \frac{\pi t^3}{6}$'dır.
:::

::: lemma lem:geon-volume ($B_{r_1,r_2}(t)$ dışbükey cismi)
$r_1, r_2 \geq 0$ ve $n = r_1 + 2r_2 \geq 1$ olsun.

1. $B_{r_1,r_2}(t)$ kompakt, dışbükey ve simetriktir ve hacmi şudur:
$$ v(B_{r_1,r_2}(t)) = 2^{r_1}\Bigl( \frac\pi2 \Bigr)^{r_2}\frac{t^n}{n!} . $$
2. Bu dışbükey cismin her noktası $\lvert x_1 \cdots x_{r_1} \rvert \, \lvert z_1 \rvert^2 \cdots \lvert z_{r_2} \rvert^2 \leq (t/n)^n$'yi sağlar.
:::

::: proof
1. $h(x, z) = \sum\lvert x_i \rvert + 2\sum\lvert z_k \rvert$ fonksiyonu süreklidir, $h(-p) = h(p)$'dir ve üçgen eşitsizliği gereğince $0 \leq s \leq 1$ için $h(sp + (1 - s)q) \leq s\,h(p) + (1 - s)h(q)$'dur. Demek ki $h \leq t$ kümesi kapalı, simetrik ve dışbükeydir. Sınırlıdır, çünkü her koordinatın mutlak değeri en çok $t$'dir. Hacim, $r_1 + r_2$ üzerinde tümevarımla, her defasında bir koordinat alınarak hesaplanır. $\lvert x \rvert \leq t$ olan bir gerçek $x$ koordinatı, $t$'nin yerinde $t - \lvert x \rvert$ olan, aynı tipte bir dışbükey cisim bırakır. Demek ki şu geçerlidir:
$$ v(B_{r_1+1,r_2}(t)) = \int_{-t}^{t} v(B_{r_1,r_2}(t - \lvert x \rvert)) \, dx . $$ {#eq:geon-volume-step}
$\lvert z \rvert \leq t/2$ olan bir karmaşık $z$ koordinatı $t - 2\lvert z \rvert$ bırakır. $\lvert z \rvert = \rho$ ile kutupsal koordinatlarda şu geçerlidir:
$$ v(B_{r_1,r_2+1}(t)) = \int_0^{t/2} v(B_{r_1,r_2}(t - 2\rho)) \cdot 2\pi\rho \, d\rho . $$ {#eq:geon-volume-complex}
Tümevarım gereğince integrallerin altındaki hacimler, bilinen çarpanlarla $t - \lvert x \rvert$ ve $t - 2\rho$'nun kuvvetleridir. Birinci adım çarpanı $2$ ile çarpar ve $t^n/n!$'in yerine $t^{n+1}/(n+1)!$ koyar. İkincisi çarpanı $\frac\pi2$ ile çarpar ve $t^n/n!$'in yerine $t^{n+2}/(n+2)!$ koyar. Tümevarımın başlangıcı ve iki integral @exr:geon-volume alıştırmasındadır.
2. $y_1, \dots, y_n$, $\lvert x_1 \rvert, \dots, \lvert x_{r_1} \rvert$ sayıları ve iki kez alınmış her $\lvert z_k \rvert$ olsun. Toplamları en çok $t$'dir ve $y_1 \cdots y_n \leq (t/n)^n$ olmasını istiyoruz. $u = ny_i/t - 1$ ile $1 + u \leq e^u$'dan $ny_i/t \leq e^{ny_i/t - 1}$ elde ederiz. Bütün $i$'ler üzerinden çarpım şudur:
$$ \Bigl( \frac nt \Bigr)^n y_1 \cdots y_n \leq e^{(n/t)\sum y_i - n} \leq e^0 = 1 . $$
:::

::: lean lem:geon-volume
:::

2\. madde, geometrik ve aritmetik ortalama arasındaki eşitsizliktir. Eşitlik yalnızca bütün $y_i$'ler $t/n$ olduğunda vardır.

Bu dışbükey cisim kutudan daha mı iyidir? $r_2 = 0$ için $\lvert x_1 \cdots x_n \rvert \leq c$ bölgesinin içindeki en büyük kutunun hacmi $2^nc$'dir. $(t/n)^n = c$ olan $B_{n,0}(t)$ dışbükey cisminin hacmi $2^nc \cdot n^n/n!$'dir. Bu, kutununkinin $n^n/n!$ katıdır; bu çarpan $n = 2$ için $2$, $n = 3$ için $4.5$ ve $n = 4$ için $10.6\ldots$'dır.

::: check chk:geon-bodies
1. $B_{1,1}(t)$'nin hacmini lemmadan hesaplayın ve onu çift koniyle karşılaştırın.
2. $K = \mathbb{Q}(\sqrt{10})$ için $B_{2,0}(t)$'nin hacmi hangi $t$ için $4\operatorname{covol}(j_K(\mathcal{O}_K))$'ye eşittir? Bu dışbükey cisim $\mathcal{O}_K$'nin hangi elemanlarını içerir?
3. $K = \mathbb{Q}(\sqrt2)$ olsun. $\mathcal{O}_K$'deki, $\lvert\alpha\rvert \leq 10$ olan bir $\alpha \neq 0$'ın eşleniği için bir sınır bulmak üzere $c_1 = 10$ ile @prop:geon-box önermesini kullanın. Böyle bir $\alpha$ verin.
:::
