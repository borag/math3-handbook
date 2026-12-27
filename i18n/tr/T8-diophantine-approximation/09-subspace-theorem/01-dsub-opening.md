---
title: Sonsuz çoklukta çözüm, ama az sayıda düzlemde
source: content/T8-diophantine-approximation/09-subspace-theorem/01-dsub-opening.md
source_hash: "5920f66f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Roth teoremi (@thm:drot-roth), $\lvert q\alpha - p\rvert\cdot\lvert q\rvert < \lvert q\rvert^{-\delta}$ eşitsizliğinin yalnızca sonlu sayıda çözümü olduğunu söyler. Sol taraf, $(q, p)$ değişkenlerindeki iki doğrusal formun çarpımıdır. Bu bölüm, $n$ değişkenli $n$ formun çarpımları hakkındadır.

## Üç form

$L_1$, $L_2$ ve $L_3$ sırasıyla $x + \sqrt2\,y + \sqrt3\,z$, $x + \sqrt2\,y - \sqrt3\,z$ ve $x - \sqrt2\,y - \sqrt3\,z$ formları olsun. Determinantları $-4\sqrt6$'dır, bu yüzden doğrusal bağımsızdırlar. Bir $u = (x, y, z)$ tam sayı noktası için $\lvert u\rvert = \max(\lvert x\rvert, \lvert y\rvert, \lvert z\rvert)$ yazarız.

::: example ex:dsub-three-forms (Çarpımların küçük olduğu üç düzlem)
$z = 0$ düzleminde çarpım $L_1L_2L_3 = (x + \sqrt2\,y)^2(x - \sqrt2\,y) = (x^2 - 2y^2)(x + \sqrt2\,y)$ olur. $x^2 - 2y^2 = 1$ denkleminin $y < 0$ olan çözümleri $x + \sqrt2\,y = 1/(x - \sqrt2\,y) \approx 1/(2x)$ verir.

| $u$ noktası | $L_1L_2L_3(u)$ | $\lvert u\rvert\,L_1L_2L_3(u)$ |
| --- | --- | --- |
| $(3, -2, 0)$ | $0.17157\ldots$ | $0.51471\ldots$ |
| $(17, -12, 0)$ | $0.029437\ldots$ | $0.50043\ldots$ |
| $(2, 0, 1)$ | $0.26794\ldots$ | $0.53589\ldots$ |
| $(0, 11, -9)$ | $-0.032108\ldots$ | $-0.35318\ldots$ |

$y = 0$ üzerinde çarpım $(x^2 - 3z^2)(x - \sqrt3\,z)$, $x = 0$ üzerinde ise $-(2y^2 - 3z^2)(\sqrt2\,y + \sqrt3\,z)$ olur. $x^2 - 3z^2 = 1$ ve $2y^2 - 3z^2 = -1$ denklemlerinin çözümleri aynı yolla küçük değerler verir.
:::

Demek ki her koordinat düzlemi, $\lvert L_1L_2L_3(u)\rvert < c/\lvert u\rvert$ koşulunu sağlayan sonsuz çoklukta nokta içerir (@fig:dsub-planes).

Şekilde düzlemlerin dışında kalan dört nokta $\pm(1, -35, 28)$ ve $\pm(1, 35, -28)$ noktalarıdır. Bu bölümün teoremi, çözümlerin hepsinin her zaman sonlu sayıda öz alt uzayın içinde bulunduğunu söyler.

## Teorem

$\mathbb{Q}^n$'nin bir *öz alt uzayı*, $V \neq \mathbb{Q}^n$ olan bir $V$ alt uzayıdır. Bir tam sayı noktası $V$'nin bir vektörü ise $V$'nin içindedir. Bir $x \in \mathbb{R}^n$ vektörü için, koordinatların mutlak değerlerinin en büyüğünü $\lvert x\rvert = \lvert x\rvert_\infty$ ile, Öklid uzunluğunu $\lvert x\rvert_2$ ile gösteririz.

::: theorem thm:dsub-subspace (Schmidt'in alt uzay teoremi) {lean="none: Mathlib has no approximation theorem for algebraic numbers beyond Liouville's"}
$n \geq 2$ olsun, $L_1, \dots, L_n$ cebirsel katsayılı, $n$ değişkenli, doğrusal bağımsız doğrusal formlar olsun ve $\delta > 0$ olsun. O zaman $x \in \mathbb{Z}^n$, $x \neq 0$ olan ve
$$ \lvert L_1(x)\cdots L_n(x)\rvert < \lvert x\rvert^{-\delta} $$ {#eq:dsub-subspace}
eşitsizliğini sağlayan noktalar, $\mathbb{Q}^n$'nin sonlu sayıda öz alt uzayının birleşiminde bulunur.
:::

Bu teoreme **Schmidt'in alt uzay teoremi** (Schmidt's subspace theorem) denir. Schmidt onu 1972'de ispatladı [@schmidt1972]. Biz onu $n = 2$ için (@prop:dsub-two) ve $n = 3$ için (@thm:dsub-three) ispatlarız. $n \geq 4$ için teoremi yalnızca ifade ederiz; ispatı Schmidt'in kitabında [@schmidt1980, Bölüm VI] ve Bombieri ile Gubler'in kitabındadır [@bombierigubler2006, Bölüm 7]. Bu bölümün sonraki her sonucu, bu durumlardan hangisine dayandığını söyler.

Bunu üç açıklama izliyor.

1. @ex:dsub-three-forms gereğince, alt uzayların yerine sonlu sayıda nokta konamaz. Bu bölümün ispatı, alt uzayları bulmak için bir yol vermez. Daha sonraki sürümler onların sayısını sınırlar, ama onları bulmaz (notlara bakın).
2. $n = 1$ için tek öz alt uzay $0$'dır ve doğru önerme, çözümlerin sonlu sayıda olduğudur (@exr:dsub-one).
3. Her iki varsayım da gereklidir: bağımlı formların (@exr:dsub-independent) ve aşkın katsayılı bazı formların (@exr:dsub-algebraic) çözümleri, alt uzaylardan oluşan hiçbir sonlu kümeye sığmaz.

Sonraki açıklama, karmaşık katsayıları gerçek katsayılara indirger. Bundan sonra bütün formların katsayıları gerçek cebirsel sayılardır.

::: remark rem:dsub-complex (Karmaşık katsayılar)
$\bar L$, katsayıları $L$'nin katsayılarının eşlenikleri olan form olsun. Gerçek $x$ için $\lvert\bar L(x)\rvert = \lvert L(x)\rvert$ olur ve $\operatorname{Re}L$ ile $\operatorname{Im}L$ formlarının katsayıları gerçek cebirsel sayılardır. $L$ ve $\bar L \neq L$ formlarının her ikisi de formlar arasındaysa, onların yerine $\operatorname{Re}L$ ve $\operatorname{Im}L$ koyun: germe aynı kalır ve $\lvert\operatorname{Re}L(x)\operatorname{Im}L(x)\rvert \leq \lvert L(x)\bar L(x)\rvert$ olur. Aksi hâlde $L$'nin yerine $\operatorname{Re}L$ ya da $\operatorname{Im}L$ formlarından hangisi diğer formlardan bağımsızsa onu koyun. @eq:dsub-subspace eşitsizliğinin her çözümü, yeni formlar için de bir çözümdür.
:::

## İki değişken

$n = 2$ için teorem, Roth teoreminin başka bir biçimidir. @fig:dsub-region bu türden bir bölge gösterir.

::: figure fig:dsub-region {fig=t8-dsub-region width=0.8}
Düzlemdeki $\lvert xy(x + y)\rvert < 6$ bölgesi ve içindeki tam sayı noktaları. Bölge, $0$'dan uzakta $x = 0$, $y = 0$ ve $x + y = 0$ doğrularının üçünün yakınında uzanır. Eğimleri cebirsel irrasyonel sayılar olan iki form ve $\lvert x\rvert^{-\delta}$ sınırı için bölge yalnızca sonlu sayıda tam sayı noktası içerir.
:::

::: proposition prop:dsub-two (İki değişken durumu) {lean="none: rests on Roth's theorem, which is not in Mathlib"}
@thm:dsub-subspace, $n = 2$ için doğrudur.
:::

::: proof
$L_1, L_2$ bağımsız gerçek formlar olsun ve $z = (z_1, z_2) \in \mathbb{Z}^2$, $z \neq 0$ noktası @eq:dsub-subspace eşitsizliğini sağlasın. Formlar bağımsız olduğundan, öyle bir $c > 0$ vardır ki $\max(\lvert L_1(z)\rvert, \lvert L_2(z)\rvert) \geq c\lvert z\rvert$ eşitsizliği bütün gerçek $z$ için sağlanır. Demek ki formlardan biri, diyelim $L = az_1 + bz_2$, $\lvert L(z)\rvert < c^{-1}\lvert z\rvert^{-1-\delta}$ eşitsizliğini sağlar. Formları sırayla ele alırız.

$b = 0$ ise büyük $\lvert z\rvert$ için $z_1 = 0$ olur. $b \neq 0$ ise $\alpha = -a/b$ olsun; böylece $C = 1/(c\lvert b\rvert)$ ile $\lvert z_2 - \alpha z_1\rvert < C\lvert z\rvert^{-1-\delta}$ olur.

$\alpha = u/v$ rasyonel ise, $vz_2 - uz_1$ tam sayısı büyük $\lvert z\rvert$ için $0$'dır ve bu noktalar bir doğru üzerinde bulunur.

$\alpha$ irrasyonel ise, büyük $\lvert z\rvert$ için $z_1 \neq 0$ olur, çünkü $z_1 = 0$ olması $\lvert z_2\rvert < 1$ verir. Ayrıca $\lvert z\rvert \geq \lvert z_1\rvert$ olur. Bir $t \neq 0$ tam sayısı ve $q > 0$ olan bir $z' = (q, p)$ ilkel noktası ile $z = tz'$ yazın. O zaman şu elde edilir:
$$ \left\lvert\alpha - \frac pq\right\rvert = \frac{\lvert z_2 - \alpha z_1\rvert}{\lvert z_1\rvert} < \frac C{\lvert z_1\rvert^{2+\delta}} \leq \frac C{q^{2+\delta}} . $$
$q^{\delta/2} > C$ için sağ taraf $q^{-2-\delta/2}$'den küçüktür ve $\varepsilon = \frac\delta2$ ile Roth teoremi geriye sonlu sayıda $p/q$ kesri bırakır. $q^{\delta/2} \leq C$ olan sonlu sayıda $q$ vardır ve $\lvert\alpha - p/q\rvert < C$ olduğundan her biri için sonlu sayıda $p$ vardır. Her kesir bir $\mathbb{Q}z'$ doğrusu verir.

$\lvert z\rvert$ değeri küçük olan noktalar sonlu sayıdadır ve her biri bir doğru üzerinde bulunur. Demek ki bütün çözümler sonlu sayıda doğru üzerinde bulunur.
:::

Tersine, $n = 2$ durumu Roth teoremini geri verir (@exr:dsub-roth-back).

## Bölümün planı

Kısım 9.2, yaklaşım için sonuçları çıkarır. $n = 3$ için ispat Schmidt'i izler [@schmidt1980, Bölüm VI]. $m$ değişken bloğundaki bir yardımcı polinomun formlar boyunca mertebesi yüksektir ve bu polinom ilk $n - 1$ minimumun düzlemlerinde sıfır olur (Kısım 9.4). Büyük yükseklikli düzlemler için Roth lemması, sıfır yeri mertebesini sınırlar (Kısım 9.5 ve 9.6). Düzlemler sonlu sayıda olmadıkça bu iki sınır birbiriyle çelişir (Kısım 9.7).

@fig:dsub-plan adımların sırasını gösterir.

::: figure fig:dsub-plan {fig=t8-dsub-plan width=0.95}
Bir diyagram olarak ispat. Düz çizgili kutular bu bölümde ispatlanır, kesikli çizgili kutular ise yalnızca ifade edilir. Oklar bir sonuçtan, onu kullanan sonuçlara gider.
:::

::: check chk:dsub-opening
1. $L_1L_2L_3$ çarpımını $(577, -408, 0)$ noktasında üç basamakla hesaplayın ve $1/(2\lvert u\rvert)$ ile karşılaştırın.
2. @thm:dsub-subspace, alt uzaylı biçimiyle $n = 1$ için, $L(x) = x/10$ formunda neden yanlış olur?
3. @prop:dsub-two ispatında hangi adım $\alpha$'nın cebirsel olduğunu kullanır?
:::
