---
title: "Tychonoff örneği"
source: content/N9-partial-differential-equations/05-heat-equation/07-pht-tychonoff.md
source_hash: "ee6bd818"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Nedensiz ısınan bir çubuk

Bir çubuğun sıcaklığı $0$ anında her yerde $0$'dır ve kaynak yoktur. Şimdi, sonraki anlarda $0$ olmayan bir çözüm yazıyoruz. Andrey Tychonoff onu 1935'te buldu ve ona **Tychonoff örneği** (Tychonoff's example) denir [@tychonoff1935b]. @thm:pht-growth teoremiyle çelişmez, çünkü $|x| \to \infty$ iken fazla hızlı büyür.

Düşünce, $x$ ile $t$'nin rollerinin yerini değiştirmektir. $x = 0$ noktasında sıcaklığı bütün zamanlar için, diyelim ki $\varphi(t)$ olarak ve $u_x(0, t) = 0$ ile verin. Bir $u(x, t) = \sum_k c_k(t) x^k$ kuvvet serisi arayın. $u_{xx} = u_t$ denklemi $(k + 2)(k + 1) c_{k+2} = c_k'$ verir ve $c_0 = \varphi$, $c_1 = 0$ ile şunu elde ederiz:
$$ u(x, t) = \sum_{k=0}^\infty \frac{\varphi^{(k)}(t)}{(2k)!} \, x^{2k} . $$ {#eq:pht-tychonoff}
$t \le 0$ için $0$ olan, daha sonra ise $0$ olmayan bir $\varphi$ fonksiyonu istiyoruz. Şu pürüzsüz fonksiyon bunu yapar:
$$ \varphi(t) = e^{-1/t^2} \ \text{ şunun için: } t > 0 , \qquad \varphi(t) = 0 \ \text{ şunun için: } t \le 0 $$ {#eq:pht-flat}
Bütün türevleri $0$'da $0$'dır (@ex:tay-flat). $t > 0$ için türevleri büyüktür ve soru, serinin yakınsayıp yakınsamadığıdır.

::: lemma lem:pht-flat-derivatives (Düz fonksiyonun türevleri) {lean="none: Mathlib has no Cauchy estimates for the derivatives of exp(-1/t^2) of all orders in this form"}
Bütün $k \ge 0$ ve $t > 0$ için şu geçerlidir:
$$ |\varphi^{(k)}(t)| \le k! \Big( \frac8t \Big)^k e^{-1/(2t^2)} \le k! \, 8^k \Big( \frac ke \Big)^{k/2} , $$ {#eq:pht-flat-bound}
burada $k = 0$ için son çarpan $1$'dir.
:::

::: proof
$t > 0$'ı sabitleyin. $z \mapsto e^{-1/z^2}$ fonksiyonu $z \ne 0$ için holomorftur ve gerçek $z > 0$ için $\varphi$'dir. $|z - t| = \frac t8$ çemberi üzerinde Cauchy kestirimini kullanırız. Bu çember üzerinde, $|w| = \frac18$ olmak üzere $z = t(1 + w)$'dir ve şu geçerlidir:
$$ \Big| \frac{1}{(1 + w)^2} - 1 \Big| = \frac{|2w + w^2|}{|1 + w|^2} \le \frac{\frac28 + \frac1{64}}{(\frac78)^2} = \frac{17}{49} < \frac12 . $$
Demek ki $\frac{1}{(1+w)^2}$'nin gerçek kısmı en az $\frac12$, $\frac{1}{z^2}$'nin gerçek kısmı ise en az $\frac{1}{2t^2}$'dir. Dolayısıyla çember üzerinde $|e^{-1/z^2}| \le e^{-1/(2t^2)}$'dir. $\frac t8$ yarıçapıyla @thm:cif-estimates gereğince birinci eşitsizliği elde ederiz.

İkincisi için $s = \frac1t$ alın. $s^k e^{-s^2/2}$ fonksiyonu $s > 0$ üzerinde maksimumunu $ks^{k-1} = s^{k+1}$ olan yerde, dolayısıyla $s = \sqrt k$'de alır. Oradaki değer $k^{k/2} e^{-k/2}$'dir.
:::

::: theorem thm:pht-tychonoff (Tychonoff örneği) {lean="none: needs the bounds for the derivatives of the flat function and a series of them, which Mathlib does not have"}
$\varphi$, @eq:pht-flat fonksiyonu olsun. @eq:pht-tychonoff serisi bütün $(x, t) \in \mathbb{R}^2$ için yakınsar ve $u$ toplamının şu özellikleri vardır.

1. $u$'nun $\mathbb{R}^2$ üzerinde her mertebeden sürekli kısmi türevleri vardır ve $u_t = u_{xx}$'tir.
2. Bütün $x$'ler ve bütün $t \le 0$ için $u(x, t) = 0$'dır. Ama $t > 0$ için $u(0, t) = e^{-1/t^2} > 0$'dır.
3. Bütün $x$'ler ve bütün $t > 0$ için $|u(x, t)| \le \exp\big( \frac{8x^2}{t} - \frac{1}{2t^2} \big) \le e^{32x^4}$'tür.
4. Hangi $T > 0$ alınırsa alınsın, $\mathbb{R} \times [0, T]$ üzerinde $|u(x, t)| \le A e^{a|x|^2}$ olan $A, a$ sabitleri yoktur.
:::

::: proof
Plan. Adım 1, türevi alınmış bütün serilerin her $|x| \le R$ şeridi üzerinde düzgün yakınsadığını gösterir. Bu, 1. maddeyi verir. Öteki maddeler formülden ve lemmadan çıkar.

Adım 1. $m_k = k! \, 8^k (\frac ke)^{k/2}$, @eq:pht-flat-bound içindeki sınır olsun. Bütün gerçek $t$'ler için geçerlidir, çünkü $t \le 0$ için $\varphi^{(k)}(t) = 0$'dır. Bir terimin $t$'ye göre $i$ kez ve $x$'e göre $j$ kez türevini alın. Sonuç $2k < j$ ise $0$'dır, değilse $|x| \le R$ için şu geçerlidir:
$$ \Big| \varphi^{(k+i)}(t) \, \frac{x^{2k - j}}{(2k - j)!} \Big| \le m_{k+i} \, \frac{R^{2k - j}}{(2k - j)!} . $$
Sağ taraf $(x, t)$'ye bağlı değildir. $k$ üzerinden toplamının yakınsadığını oran testiyle gösteriyoruz. $l = k + i \ge 1$ ile şu geçerlidir:
$$ \frac{m_{l+1}}{m_l} = 8(l + 1) \, \sqrt{\frac{l + 1}{e}} \, \Big( 1 + \frac1l \Big)^{l/2} \le 8(l + 1)^{3/2} , $$
çünkü $(1 + \frac1l)^l \le e$'dir. Demek ki komşu iki sınırın oranı en çok şudur:
$$ \frac{8(k + i + 1)^{3/2} R^2}{(2k - j + 1)(2k - j + 2)} , $$
ve bu, $k \to \infty$ iken $0$'a yakınsar.

Weierstrass testi (@thm:weierstrass-m-test) gereğince bütün bu seriler $[-R, R] \times \mathbb{R}$ üzerinde düzgün yakınsar. Terimleri süreklidir. Kısmi toplamlara her seferinde bir değişkende uygulanan @thm:uniform-limit-derivative gereğince $u$ toplamının bütün kısmi türevleri vardır, bunlar türevi alınmış serilerin toplamlarıdır ve süreklidir. $R$ keyfî olduğundan bu, $\mathbb{R}^2$ üzerinde geçerlidir. Özel olarak şu elde edilir:
$$ u_{xx} = \sum_{k=1}^\infty \varphi^{(k)}(t) \, \frac{x^{2k-2}}{(2k-2)!} = \sum_{k=0}^\infty \varphi^{(k+1)}(t) \, \frac{x^{2k}}{(2k)!} = u_t . $$

Madde 2. $t \le 0$ için bütün terimler $0$'dır. $x = 0$ için yalnızca $k = 0$ terimi kalır.

Madde 3. $\binom{2k}{k} \ge 1$ olduğundan $(2k)! \ge (k!)^2$'dir. Demek ki $\frac{k!}{(2k)!} \le \frac{1}{k!}$'dir ve lemma gereğince şu geçerlidir:
$$ |u(x, t)| \le e^{-1/(2t^2)} \sum_{k=0}^\infty \frac{1}{k!} \Big( \frac{8x^2}{t} \Big)^k = \exp\Big( \frac{8x^2}{t} - \frac{1}{2t^2} \Big) . $$
$s = \frac1t$'nin fonksiyonu olarak $8x^2 s - \frac{s^2}{2}$ üssü, $32x^4$ olan maksimumunu $s = 8x^2$'de alır.

Madde 4. Böyle sabitler olsaydı @thm:pht-growth, $u$ ve $-u$ için, $\mathbb{R} \times [0, T]$ üzerinde $u = 0$ verirdi; bu, 2. maddeyle çelişir.
:::

Demek ki $\mathbb{R}$ üzerinde bir çözümü olan bir Cauchy probleminin sonsuz çoklukta çözümü vardır: $u_1$ bunlardan biriyse her $b$ sayısı için $u_1 + bu$ da bir çözümdür.

3\. maddedeki $4$ üssü en iyisi değildir. $|x|$'in kuvvetleri arasında $2$ üssü, teklik ile tekliğin bozulması arasındaki sınırdır (@exr:pht-tychonoff-1935).

## Sayılar

::: example ex:pht-tychonoff (Bir andaki seri)
$t = 0.3$ alın. O zaman $u(0, t) = e^{-1/0.09} = 1.5 \cdot 10^{-5}$'tir. Tablodaki sayılar @eq:pht-tychonoff serisinin, $60$ ondalık basamakla hesaplanmış kısmi toplamlarıdır; son satır serinin toplamıdır.

| Şuraya kadarki terimler | $x = 3$ | $x = 4$ | $x = 5$ |
|---|---|---|---|
| $k = 5$ | $87.1$ | $1.31 \cdot 10^3$ | $1.12 \cdot 10^4$ |
| $k = 10$ | $290$ | $6.95 \cdot 10^4$ | $4.05 \cdot 10^6$ |
| $k = 20$ | $10.3$ | $4.76 \cdot 10^5$ | $7.09 \cdot 10^8$ |
| $k = 40$ | $3.60$ | $-71.2$ | $-7.68 \cdot 10^9$ |
| hepsi | $3.60$ | $0.204$ | $0.729$ |

Terimlerin hem pozitif hem negatif olanları vardır ve terimler hemen hemen tümüyle birbirini götürür. $x = 5$'te en büyük terim yaklaşık $2.7 \cdot 10^{11}$, toplam ise $0.729$'dur. Demek ki her terim son basamağına kadar kesin olsa bile toplamada yaklaşık $12$ basamak yitirilir. @fig:pht-tychonoff kısmi toplamları gösteriyor.

$0.3$ anında toplamın kendisi küçük kalır. Büyüme, küçük zamanlardaki kısa patlamalarla gelir. $u(x, t)$'nin $0 < t \le 1$ üzerindeki en büyük değeri $x = 3$ için, $t = 0.16$'da, yaklaşık $23$; $x = 4$ için, $t = 0.084$'te, yaklaşık $5 \cdot 10^3$'tür.
:::

::: figure fig:pht-tychonoff {fig=n9-pht-tychonoff width=0.85}
@eq:pht-tychonoff serisinin $t = 0.3$'teki, $k = 5$, $10$, $20$ ve $40$'a kadar terimleri içeren kısmi toplamları (ince) ve serinin toplamı (kalın), $x$'e göre. Düşey ölçek $-1$'den $1$'e kadar doğrusal, bunun ötesinde iki yönde de logaritmiktir. Terim eklendikçe, ince bir eğrinin kalın eğriden ayrıldığı büküm sağa kayar.
:::

Isı nereden gelir? Küçük $t$ için çözüm, çok uzaklarda, sıcak ve soğuk yerler yan yana olmak üzere çılgınca salınır ve $t \to 0$ iken bu yerler sonsuza gider. Isının sonsuzdan içeri geldiği söylenebilir. Gerçek bir çubuk sonludur, dolayısıyla bu çözümün onun için bir anlamı yoktur.

Başka bir koşul da işe yarar. David Widder 1944'te, büyüme üzerinde hiçbir sınır olmadan, bir $u \ge 0$ çözümünü başlangıcının belirlediğini ispatladı [@widder1944]. @exr:pht-widder alıştırması ispatı adım adım yaptırır.

::: check chk:pht-tychonoff
1. $\varphi(t) = t^2$ için $u(x, t) = \sum_k \frac{\varphi^{(k)}(t)}{(2k)!} x^{2k}$'nin $x$ ve $t$'ye göre bir polinom olduğunu gösterin ve denklemi kontrol edin.
2. @eq:pht-flat-bound içindeki, $t$'yi içermeyen sınır, ispatın hangi adımı için gereklidir?
3. $v = u_x$ fonksiyonu da başlangıcı $0$ olan bir çözümdür. $v(0, t)$ nedir? $v = 0$ mıdır?
:::
