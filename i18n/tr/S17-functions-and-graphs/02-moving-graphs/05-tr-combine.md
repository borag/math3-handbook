---
title: "Birkaç hareket birlikte"
source: content/S17-functions-and-graphs/02-moving-graphs/05-tr-combine.md
source_hash: "722738b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = -2(x + 1)^2 + 3$ grafiği bir paraboldür. Tepe noktasını S15 ile bulabiliriz ama bütün grafiği bir bakışta da görebiliriz. Bu grafik, $y = x^2$ parabolünün dört hareketten sonraki hâlidir: bir öteleme, bir uzatma, bir yansıma ve ikinci bir öteleme. Bu kısımda böyle bütün birleşimleri kapsayan bir teoremi ispatlayacağız ve hareketlerin sırasını öğreneceğiz.

## Bütün hareketler için tek bir teorem

Bu bölümdeki bütün hareketler, bir $(p, q)$ noktasını her koordinatta $x \mapsto$ (sayı) $\cdot\, x +$ (sayı) biçimindeki bir kuralla değiştirir. Sıradaki teorem bunları bir araya getirir.

::: theorem thm:tr-combined (Birleşik hareketler)
$f$ bir fonksiyon, $a \ne 0$, $b \ne 0$, $h$ ve $k$ birer sayı olsun ve $b(x - h)$ sayısı $f$'nin tanım kümesinde olan her $x$ için
$$ g(x) = a f\big(b(x - h)\big) + k $$
olsun. O zaman $(p, q)$ noktası, ancak ve ancak
$$ \left(\frac{p}{b} + h, \ aq + k\right) $$
noktası $g$'nin grafiği üzerindeyse $f$'nin grafiği üzerindedir.
:::

::: proof
$(p, q)$ noktası $f$'nin grafiği üzerinde olsun; yani $p$, $f$'nin tanım kümesindedir ve $q = f(p)$ olur. $x = \frac{p}{b} + h$ alalım. O zaman $b(x - h) = b \cdot \frac{p}{b} = p$ olur ve bu sayı $f$'nin tanım kümesindedir. Demek ki $x$, $g$'nin tanım kümesindedir ve $g(x) = a f(p) + k = aq + k$ olur.

Şimdi $(c, r)$ noktası $g$'nin grafiği üzerinde olsun. $p = b(c - h)$ alalım. O zaman $p$, $f$'nin tanım kümesindedir. $q = f(p)$ alalım. O zaman $r = g(c) = a f(p) + k = aq + k$ olur ve $\frac{p}{b} + h = (c - h) + h = c$ olur. Demek ki $(c, r)$, $f$'nin grafiğinin bir $(p, q)$ noktası için $\left(\frac{p}{b} + h, aq + k\right)$ noktasıdır.
:::

Önceki teoremler bunun özel durumlarıdır. Düşey ötelemede $a = b = 1$ ve $h = 0$ olur. Yatay ötelemede $a = b = 1$ ve $k = 0$ olur. Uzatmalarda $h = k = 0$ olur, yansımalarda ise $a = -1$ ya da $b = -1$ olur.

## Hareketlerin sırası

Teorem sırayı da verir. Yeni birinci koordinat $\frac{p}{b} + h$, $p$'den iki adımda elde edilir: önce $b$'ye bölünür, sonra $h$ eklenir. Yeni ikinci koordinat $aq + k$, $q$'dan iki adımda elde edilir: önce $a$ ile çarpılır, sonra $k$ eklenir. Yani her yönde uzatma, çarpan negatifse yansımasıyla birlikte, ötelemeden önce gelir. Yatay hareketler ve düşey hareketler farklı koordinatlara etki eder, bu yüzden birbirini bozmaz.

::: example ex:tr-parabola-steps
$y = -2(x + 1)^2 + 3$ grafiğini çizin. Burada $f(x) = x^2$, $a = -2$, $b = 1$, $h = -1$ ve $k = 3$ olur. $(p, q)$ noktası $(p - 1, -2q + 3)$ noktasına gider. @fig:tr-steps adımları gösteriyor.

(a) Parabolü 1 birim sola öteleyin: $y = (x + 1)^2$. Tepe noktası $(-1, 0)$ noktasına gider.

(b) Yüksekliğini iki katına çıkarın: $y = 2(x + 1)^2$.

(c) $x$ eksenine göre yansıtın: $y = -2(x + 1)^2$.

(d) 3 birim yukarı öteleyin: $y = -2(x + 1)^2 + 3$. Tepe noktası $(-1, 3)$ olur.

$(0, 0)$, $(1, 1)$ ve $(-1, 1)$ noktaları $(-1, 3)$, $(0, 1)$ ve $(-2, 1)$ noktalarına gider. Parabol aşağı doğru açılır ve görüntü kümesi $(-\infty, 3]$ olur.
:::

::: figure fig:tr-steps {fig=s17-tr-steps width=1}
$y = x^2$ grafiğinden $y = -2(x + 1)^2 + 3$ grafiğine dört adımda. Her resimde kesikli eğri, adımın sonucudur. (a) 1 birim sola. (b) 2 ile uzatma. (c) $x$ eksenine göre yansıma. (d) 3 birim yukarı.
:::

## Girdi b(x - h) biçiminde olmalıdır

$h$ değerini bir formülden okumak için $f$'nin girdisini $b(x - h)$ biçiminde yazın. Önce $b$ çarpanını dışarı alın.

::: example ex:tr-root-steps
$y = \sqrt{4 - 2x}$ grafiğini çizin ve tanım kümesini bulun. $4 - 2x = -2(x - 2)$ yazın. Böylece $f(x) = \sqrt x$, $a = 1$, $b = -2$, $h = 2$ ve $k = 0$ olur. $(p, q)$ noktası $\left(-\frac{p}{2} + 2, q\right)$ noktasına gider. @fig:tr-root adımları gösteriyor.

(a) $\sqrt x$ grafiğini genişliğinin yarısına sıkıştırın: $y = \sqrt{2x}$.

(b) $y$ eksenine göre yansıtın: $y = \sqrt{-2x}$.

(c) 2 birim sağa öteleyin: $y = \sqrt{-2(x - 2)} = \sqrt{4 - 2x}$.

Uç nokta $(0, 0)$, $(2, 0)$ noktasına gider. $(4, 2)$ noktası $(0, 2)$ noktasına gider ve gerçekten $\sqrt{4 - 0} = 2$ olur. $\sqrt x$ fonksiyonunun tanım kümesi $p \ge 0$ olduğundan, $g$'nin tanım kümesi $p \ge 0$ için $2 - \frac{p}{2}$ sayılarının kümesidir; yani $(-\infty, 2]$. Bu, $4 - 2x \ge 0$ koşuluyla uyuşur. Görüntü kümesi $[0, \infty)$ olur.
:::

::: figure fig:tr-root {fig=s17-tr-root width=1}
$y = \sqrt x$ grafiğinden $y = \sqrt{4 - 2x}$ grafiğine üç adımda. Her resimde kesikli eğri, adımın sonucudur. (a) Genişliğin yarısına sıkıştırma. (b) $y$ eksenine göre yansıma. (c) 2 birim sağa. Uç nokta $(0, 0)$ noktasından $(2, 0)$ noktasına gider.
:::

::: pitfall pit:tr-factor-first (Önce çarpanı dışarı alın)
$f(2x - 6)$ grafiği, $f(2x)$ grafiğinin 6 birim sağa ötelenmiş hâli değildir. $2x - 6 = 2(x - 3)$ yazın. Böylece $h = 3$ olur ve grafik, $f(2x)$ grafiğinin 3 birim sağa ötelenmiş hâlidir. $f(x) = x^2$ için $(2x - 6)^2$ grafiğinin tepe noktası, $2x - 6 = 0$ olan $x = 3$ noktasındadır.
:::

::: pitfall pit:tr-order (Girdinin hareketlerini yanlış sırayla yapmak)
Girdinin hareketleri başka bir sırayla yapılınca her zaman aynı sonucu vermez. $\sqrt x$ grafiğini $y$ eksenine göre yansıtın, sonra 2 birim sağa öteleyin. Yansıma $x$ yerine $-x$ koyar ve $\sqrt{-x}$ verir. Öteleme $x$ yerine $x - 2$ koyar ve tanım kümesi $(-\infty, 2]$ olan $\sqrt{-(x - 2)} = \sqrt{2 - x}$ verir. Diğer sırada önce $\sqrt{x - 2}$, sonra $\sqrt{-x - 2}$ elde ederiz ve tanım kümesi $(-\infty, -2]$ olur. Girdi üzerindeki her hareket, o andaki formülde $x$ yerine bir şey koyar ve formülün öbür kısımlarını değiştirmez.
:::

## Her parabol aynı paraboldür

Teorem, bütün parabollerin $y = x^2$ parabolünden düşey uzatma, yansıma ve ötelemelerle elde edildiğini gösterir.

::: proposition prop:tr-all-parabolas (Bütün parabollerin tek şekli)
$a \ne 0$ olsun. $y = ax^2 + bx + c$ grafiği, $y = x^2$ grafiğinden şu hareketlerle elde edilir: $|a|$ çarpanıyla bir düşey uzatma, $a < 0$ ise $x$ eksenine göre bir yansıma ve iki öteleme.
:::

::: proof
S15'teki tam kareye tamamlama ile $ax^2 + bx + c = a(x - h)^2 + k$ olur; burada $h = -\frac{b}{2a}$ ve $k = c - \frac{b^2}{4a}$ değerleridir. @thm:tr-combined teoremini $f(x) = x^2$, $a$ çarpanı, girdideki 1 çarpanı ve $h$ ile $k$ ötelemeleri için uygulayın. $a < 0$ çarpanı, $|a|$ ile uzatma ve $x$ eksenine göre yansımadır.
:::

::: example ex:tr-fraction-moved
@ex:dom-range-fraction örneğinde $\frac{x + 1}{x - 2}$ ifadesinin 1 değerini hiç almadığını bulmuştuk. Şimdi nedenini görüyoruz. $x + 1 = (x - 2) + 3$ yazın. O zaman şunu elde ederiz:
$$ \frac{x + 1}{x - 2} = 1 + \frac{3}{x - 2}. $$
Bu, $f(x) = \frac1x$, $a = 3$, $h = 2$ ve $k = 1$ için $a f(x - h) + k$ ifadesidir. $\frac1x$ fonksiyonu 0 değerini hiç almaz, bu yüzden $\frac{3}{x - 2}$ de 0 değerini almaz ve toplam 1 değerini almaz. Grafik, $\frac1x$ grafiğinin yüksekliğinin üç katına çıkarılması, 2 birim sağa ve 1 birim yukarı ötelenmesiyle elde edilir.
:::

::: check chk:tr-combine
1. $(2, 4)$ noktası $f$'nin grafiği üzerinde. $y = 3f(x - 1) - 2$ grafiği üzerinde hangi nokta vardır, $y = -f(2x) + 1$ grafiği üzerinde hangi nokta vardır?
2. $y = \frac12 (x - 4)^2 - 1$ grafiğini, $y = x^2$ grafiğinin hareketleri olarak anlatın. Tepe noktasını ve görüntü kümesini verin.
3. $y = \sqrt{3x + 6}$ grafiği için $\sqrt{3(x - h)}$ biçiminde yazarak $h$ değerini bulun. Tanım kümesini bulun.
4. $y = x^2$ grafiği 2 birim sola öteleniyor, sonra $y$ eksenine göre yansıtılıyor. Formülü yazın. Diğer sıranın formülüyle aynı mı?
:::
