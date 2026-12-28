---
title: "Yansımalar"
source: content/S17-functions-and-graphs/02-moving-graphs/04-tr-reflect.md
source_hash: "a72b73f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a > 0$ çarpanıyla yapılan bir uzatmada her nokta $x$ ekseninin aynı tarafında kalır. Negatif bir çarpan grafiği ters çevirir. $x$ ekseni boyunca bir ayna koyun: eksenin yukarısındaki bir noktanın görüntüsü, aynı uzaklıkta eksenin altına düşer. Çıktı üzerindeki $-1$ çarpanı bunu yapar. Girdi üzerindeki $-1$ çarpanı ise aynayı $y$ ekseni boyunca koyar.

## $x$ eksenine göre yansıma

$(p, q)$ noktasının $x$ eksenine göre görüntüsü $(p, -q)$ noktasıdır. $(p, q)$ noktasından $(p, -q)$ noktasına giden doğru parçası düşeydir ve $x$ ekseni onu ortadan ikiye böler.

::: theorem thm:tr-mirror-x (x eksenine göre yansıma)
$f$ bir fonksiyon olsun ve $f$'nin tanım kümesinde $g(x) = -f(x)$ olsun. O zaman $(p, q)$ noktası, ancak ve ancak $(p, -q)$ noktası $g$'nin grafiği üzerindeyse $f$'nin grafiği üzerindedir. Yani $g$'nin grafiği, $f$'nin grafiğinin $x$ eksenine göre görüntüsüdür.
:::

::: proof
Tanım kümeleri aynıdır. Tanım kümesindeki $p$ için ancak ve ancak $-q = -f(p) = g(p)$ ise $q = f(p)$ olur.
:::

Bu harekete **x eksenine göre yansıma** denir. Tanım kümesini korur. Her değerin işaretini değiştirir, bu yüzden $-f$'nin görüntü kümesi, $y$ değeri $f$'nin görüntü kümesinde olan $-y$ sayılarının kümesidir. $x$ ekseni üzerindeki noktalar yerinden oynamaz, bu yüzden $f$ ve $-f$ aynı köklere sahiptir. İki grafik yalnızca bu noktalarda kesişir, çünkü $f(p) = -f(p)$ eşitliği $f(p) = 0$ verir.

::: example ex:tr-mirror-parabola
$y = -x^2$ grafiği, $y = x^2$ parabolünün $x$ eksenine göre görüntüsüdür. Aşağı doğru açılır ve görüntü kümesi $(-\infty, 0]$'dır. Aynı biçimde $y = -\sqrt x$, $x = y^2$ parabolünün alt yarısıdır; görüntü kümesi $(-\infty, 0]$, tanım kümesi $[0, \infty)$'dur.
:::

Negatif bir $a$ çarpanı, bir uzatma ile bir yansımanın birleşimidir. $c > 0$ olmak üzere $a = -c$ için $a f(x) = -(c f(x))$ olur. Yani $y = -3x^2$, $y = x^2$ parabolünün yüksekliği üç katına çekilip sonra $x$ eksenine göre yansıtılmış hâlidir. S15 bu parabolleri @prop:par-ax2 içinde anlatmıştı.

## $y$ eksenine göre yansıma

$(p, q)$ noktasının $y$ eksenine göre görüntüsü $(-p, q)$ noktasıdır.

::: theorem thm:tr-mirror-y (y eksenine göre yansıma)
$f$ bir fonksiyon olsun ve $-x$ değeri $f$'nin tanım kümesinde olan her $x$ için $g(x) = f(-x)$ olsun. O zaman $(p, q)$ noktası, ancak ve ancak $(-p, q)$ noktası $g$'nin grafiği üzerindeyse $f$'nin grafiği üzerindedir. Yani $g$'nin grafiği, $f$'nin grafiğinin $y$ eksenine göre görüntüsüdür.
:::

::: proof
$(p, q)$ noktası $f$'nin grafiği üzerinde olsun. $x = -p$ sayısı için $-x = p$ değeri $f$'nin tanım kümesindedir ve $g(-p) = f(p) = q$ olur. Yani $(-p, q)$ noktası $g$'nin grafiği üzerindedir. Şimdi $(c, q)$ noktası $g$'nin grafiği üzerinde olsun ve $p = -c$ alalım. O zaman $p$, $f$'nin tanım kümesindedir ve $q = g(c) = f(-c) = f(p)$ olur. Yani $(p, q)$ noktası $f$'nin grafiği üzerindedir ve $(c, q) = (-p, q)$ olur.
:::

Bu harekete **y eksenine göre yansıma** denir. Görüntü kümesini korur ve tanım kümesini yansıtır: $x$ sayısı, ancak ve ancak $-x$ sayısı $f$'nin tanım kümesindeyse $f(-x)$'in tanım kümesindedir. $y$ ekseni üzerindeki noktalar yerinden oynamaz.

::: example ex:tr-mirror-root
$\sqrt{-x}$ fonksiyonu $-x \ge 0$ olduğunda, yani $x \le 0$ için tanımlıdır. Grafiği, $\sqrt x$ grafiğinin $y$ eksenine göre görüntüsüdür. $(0, 0)$ noktasından başlar ve sola doğru gider. Örneğin $x = -4$ için $\sqrt{-(-4)} = \sqrt4 = 2$ buluruz; bu, $\sqrt x$ fonksiyonunun 4'teki değeridir. Görüntü kümesi $[0, \infty)$ olarak kalır.
:::

::: example ex:tr-mirror-shape
@fig:tr-reflect, @fig:tr-shape içindeki $f$ fonksiyonunun yansımalarını gösteriyor. $y = -f(x)$ grafiği $(-3, -1)$, $(-1, -3)$, $(1, 0)$ ve $(3, -2)$ noktalarından geçer ve görüntü kümesi $[-3, 0]$'dır. $y = f(-x)$ grafiği $(3, 1)$, $(1, 3)$, $(-1, 0)$ ve $(-3, 2)$ noktalarından geçer. Tanım kümesi yine $[-3, 3]$'tür, çünkü bu aralık $y$ eksenine göre kendi görüntüsüdür.
:::

::: figure fig:tr-reflect {fig=s17-tr-reflect width=1}
$f$ fonksiyonu (düz çizgi) ve üç görüntüsü (kesikli çizgi). (a) $y = -f(x)$, $x$ eksenine göre görüntü. (b) $y = f(-x)$, $y$ eksenine göre görüntü. (c) $y = -f(-x)$, iki eksene göre art arda yansıma: orijin etrafında yarım dönüş.
:::

## İki yansıma birlikte

$g(x) = -f(-x)$ fonksiyonu iki yansımayı birlikte kullanır. @thm:tr-mirror-y ve @thm:tr-mirror-x gereğince, $f$'nin grafiğindeki $(p, q)$ noktası önce $(-p, q)$ noktasına, sonra $(-p, -q)$ noktasına gider. $(-p, -q)$ noktası, $(p, q)$ noktasının orijin etrafındaki yarım dönüşle elde edilen görüntüsüdür: orijin, aralarındaki doğru parçasının orta noktasıdır. Yani $y = -f(-x)$ grafiği, $f$'nin grafiğinin orijin etrafında yarım dönüş yapmış hâlidir. @fig:tr-reflect içindeki (c) resmi bunu gösterir.

Bazı grafikler kendi görüntüleridir. $y = x^2$ parabolü $y$ eksenine göre yansıtılınca değişmez, çünkü $(-x)^2 = x^2$. $y = x^3$ grafiği yarım dönüş altında değişmez, çünkü $-(-x)^3 = x^3$. Bölüm 3 bu iki simetri türünü inceler. $f(-x) = f(x)$ olan bir fonksiyona çift, $f(-x) = -f(x)$ olan bir fonksiyona tek fonksiyon der.

::: example ex:tr-mirror-cubic
$f(x) = x^3 - 3x + 4$ olsun. O zaman $f(-x) = -x^3 + 3x + 4$ ve $-f(-x) = x^3 - 3x - 4$ olur. Yani $f$'nin grafiğinin orijin etrafındaki yarım dönüşü, $y = x^3 - 3x - 4$ grafiğidir. İki grafik, $y = x^3 - 3x$ grafiğinin 4 birim yukarı ve 4 birim aşağı düşey ötelemeleridir.
:::

::: pitfall pit:tr-minus-placement (Eksi işareti nereye gider)
$-x^2$, $(-x)^2$ ve $-(-x)^2$ fonksiyonları sırasıyla $-x^2$, $x^2$ ve $-x^2$'dir. Öndeki eksi işareti çıktıya etki eder. Parantez içindeki eksi işareti girdiye etki eder. Parantez yoksa $-x^2$, $-(x^2)$ demektir, çünkü önce kuvvet alınır, sonra eksi işareti uygulanır.
:::

::: check chk:tr-reflect
1. $(2, 5)$ noktası $f$'nin grafiği üzerinde. $y = -f(x)$, $y = f(-x)$ ve $y = -f(-x)$ grafiklerinin üzerinde hangi nokta bulunur?
2. $y = -\sqrt{-x}$ fonksiyonunun tanım kümesini ve görüntü kümesini bulun ve grafiğini yansımalarla anlatın.
3. $f(x) = x^2 - 4x$ olsun. $f(-x)$ ve $-f(x)$ için formülleri yazın ve her grafiğin tepe noktasını verin.
4. $f$'nin tanım kümesi $[1, 4]$. $y = f(-x)$ fonksiyonunun tanım kümesi nedir?
:::
