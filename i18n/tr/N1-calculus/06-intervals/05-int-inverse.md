---
title: Monoton fonksiyonlar ve tersleri
source: content/N1-calculus/06-intervals/05-int-inverse.md
source_hash: "051cd977"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Karekök kareyi geri alır: $x \ge 0$ için $\sqrt{x^2} = x$ ve $(\sqrt x)^2 = x$. Yani $\sqrt{\phantom{x}}$, $[0, \infty)$ üzerinde $x^2$ fonksiyonunun tersidir. Bölüm 1, $n$. dereceden köklerin var olduğunu ispatladı (@thm:reals-nth-root) ve Bölüm 5, $\sqrt x$ fonksiyonunun sürekli olduğunu bir hesapla ispatladı (@ex:cont-sqrt). Bu kısım, iki olguyu da bütün $n$ değerleri için birden ispatlar. Bunun için $x^n$ fonksiyonunun $[0, \infty)$ üzerindeki iki özelliğini kullanır: süreklidir ve kesin artandır.

::: definition def:strictly-monotone (Kesin monoton fonksiyonlar)
$f : D \to \mathbb{R}$ olsun. Her $x, y \in D$ için $x < y$ iken $f(x) < f(y)$ oluyorsa $f$ fonksiyonuna $D$ üzerinde **kesin artan** (strictly increasing) denir; $x < y$ iken $f(x) > f(y)$ oluyorsa **kesin azalan** denir. Kesin artan ya da kesin azalan bir fonksiyona kesin monoton denir.
:::

::: lean def:strictly-monotone
:::

Kesin monoton bir fonksiyon birebirdir: $x \ne y$ iken $f(x) \ne f(y)$ olur. Bu yüzden $f(D)$ görüntüsü üzerinde, $f(x) = v$ iken $f^{-1}(v) = x$ ile tanımlı bir $f^{-1}$ tersi vardır. Grafikte ters fonksiyon iki koordinatın yerini değiştirir: $f$ grafiğinin $(a, f(a))$ noktası, $f^{-1}$ grafiğinin $(f(a), a)$ noktasıdır. @fig:int-inverse bu yansımayı $y = x$ doğrusuna göre gösteriyor.

::: figure fig:int-inverse {fig=n1-monotone-inverse width=0.6}
$[0, 1.5]$ üzerinde $f(x) = x^2$ fonksiyonu ve $[0, 2.25]$ üzerinde tersi $\sqrt x$. Ters fonksiyonun grafiği, $f$ grafiğinin kesikli $y = x$ doğrusuna göre yansımasıdır. $a = 1.2$ için $(a, f(a))$ noktası $(f(a), a)$ noktasına gider.
:::

Bir aralık üzerindeki sürekli fonksiyonlar için bunun karşıtı doğrudur: birebir bir fonksiyon kesin monotondur. Süreklilik olmadan bu sonuç geçersizdir. $[0, 2]$ üzerinde $x \le 1$ için $f(x) = x$ ve $x > 1$ için $f(x) = 5 - x$ olan fonksiyon birebirdir, çünkü $(1, 2]$ üzerindeki değerler $[3, 4)$ içindedir; ama monoton değildir.

::: proposition prop:int-injective-monotone (Sürekli birebir fonksiyonlar monotondur)
$f$, bir $I$ aralığı üzerinde sürekli ve birebir olsun. O zaman $f$, $I$ üzerinde kesin monotondur.
:::

::: proof
Önce, $I$ içindeki herhangi üç $x < y < z$ noktası için $f(y)$ değerinin $f(x)$ ile $f(z)$ arasında kesin olarak bulunduğunu gösterelim. Bunun tersine, $f(y)$'nin ikisinden de büyük olduğunu varsayın. $\max(f(x), f(z)) < w < f(y)$ olacak şekilde bir $w$ alın. @thm:intermediate-value gereğince $f(s) = w$ olan bir $s \in (x, y)$ ve $f(t) = w$ olan bir $t \in (y, z)$ vardır. O zaman $s < t$ ve $f(s) = f(t)$ olur, bu da birebirlikle çelişir. $f(y)$ ikisinden de küçükse akıl yürütme aynıdır.

Şimdi $I$ içinde $a < b$ noktalarını sabitleyin; o zaman $f(a) \ne f(b)$ olur. $f(a) > f(b)$ ise $f$ yerine $-f$ alın, böylece $f(a) < f(b)$ olsun. $x \in I$ için ilk adımı üç noktaya sıralarıyla uygularsak şunu buluruz: $x < a$ ise $f(x) < f(a)$; $a < x < b$ ise $f(a) < f(x)$; $x > b$ ise $f(x) > f(b) > f(a)$. Bunu $f(b) > f(a)$ ile birleştirirsek şu çıkar: $I$ içinde $x \ne a$ için, $x < a$ iken $f(x) < f(a)$ ve $x > a$ iken $f(x) > f(a)$ olur.

$I$ içinde $x < y$ olsun. $x \le a \le y$ ise bu, en az biri kesin olan $f(x) \le f(a) \le f(y)$ eşitsizliklerini verir. $x < y < a$ ise ilk adım $x < y < a$ üçlüsüne uygulanınca $f(y)$ değerini $f(x)$ ile $f(a)$ arasına yerleştirir ve $f(x) < f(a)$ olduğundan $f(x) < f(y)$ olur. $a < x < y$ ise ilk adım $f(x)$ değerini $f(a)$ ile $f(y)$ arasına yerleştirir ve $f(a) < f(y)$ olduğundan $f(x) < f(y)$ olur. Demek ki $f$ kesin artandır.
:::

::: lean prop:int-injective-monotone
:::

Bir aralık üzerinde sürekli ve kesin artan bir fonksiyonun tersi de süreklidir. Nedenini bir resim açıklar: ters fonksiyonun grafiği bir yansımadır ve sıçraması olmayan bir grafiğin yansımasında da sıçrama olmaz. $f^{-1}$ fonksiyonunun bir sıçraması, grafiğinde dikey bir boşluk, yani $f$ grafiğinde yatay bir boşluk olurdu; @cor:int-image-interval gereğince ise $f$'nin görüntüsünde boşluk yoktur.

::: theorem thm:continuous-inverse (Ters fonksiyonun sürekliliği)
$f$, bir $I$ aralığı üzerinde sürekli ve kesin artan olsun ve $J = f(I)$ olsun. O zaman $J$ bir aralıktır ve $f^{-1} : J \to I$ ters fonksiyonu sürekli ve kesin artandır. “Artan” yerine “azalan” yazılırsa da aynısı geçerlidir.
:::

::: proof
@cor:int-image-interval gereğince $J$ bir aralıktır. $g = f^{-1}$ olsun. $J$ içinde $u < v$ ve $g(u) \ge g(v)$ olsaydı, $f$ artan olduğundan $u = f(g(u)) \ge f(g(v)) = v$ olurdu. Bu yanlıştır, dolayısıyla $g$ kesin artandır.

$v \in J$, $c = g(v)$ ve $\varepsilon > 0$ olsun. Önce $c$ noktasının $I$ aralığının bir ucu olmadığını varsayın. $0 < \eta \le \varepsilon$ ve $c \pm \eta \in I$ olacak şekilde bir $\eta$ seçin. O zaman $f(c - \eta) < v < f(c + \eta)$ olur. $\delta$, $v - f(c - \eta)$ ile $f(c + \eta) - v$ sayılarının küçüğü olsun. $|u - v| < \delta$ olan $u \in J$ için $f(c - \eta) < u < f(c + \eta)$ olur. $g$ artan olduğundan $c - \eta < g(u) < c + \eta$ olur, yani $|g(u) - g(v)| < \varepsilon$ çıkar. $c$ noktası $I$ aralığının sol ucuysa $v$ noktası $J$ aralığının sol ucudur. O durumda yalnızca $c + \eta$ ve $\delta = f(c + \eta) - v$ kullanın. Sağ uç için de aynısı yapılır. $f$ azalansa bunu $-f$ fonksiyonuna uygulayın.
:::

::: lean thm:continuous-inverse
:::

::: example ex:int-roots-inverse (Kökler ve logaritmalar)
1. $n \ge 1$ olsun. $x^n$ fonksiyonu $[0, \infty)$ üzerinde sürekli ve kesin artandır. Görüntüsü $[0, \infty)$'dir: $y \ge 0$ için $b = \max(1, y)$ alın. O zaman $0^n \le y \le b \le b^n$ olur ve @thm:intermediate-value, $x^n = y$ olan bir $x \in [0, b]$ verir. Böylece $n$. dereceden $\sqrt[n]{y}$ kökü vardır; bu, @thm:reals-nth-root için ikinci bir ispattır. @thm:continuous-inverse gereğince bu kök $[0, \infty)$ üzerinde süreklidir.
2. $n$ tek sayı ise $x^n$ fonksiyonu bütün $\mathbb{R}$ üzerinde kesin artandır ve görüntüsü $\mathbb{R}$'dir. Bu yüzden $\sqrt[n]{y}$, $\mathbb{R}$ üzerinde tanımlı ve süreklidir. Örneğin $\sqrt[3]{-8} = -2$.
3. Bölüm 16'daki $\exp$ ile: $\exp$ fonksiyonu $\mathbb{R}$ üzerinde sürekli ve kesin artandır, görüntüsü $(0, \infty)$'dir. Bu yüzden tersi $\ln$, $(0, \infty)$ üzerinde süreklidir. Aynı şekilde $\sin$, $[-\pi/2, \pi/2]$ üzerinde kesin artandır ve tersi $\arcsin$, $[-1, 1]$ üzerinde süreklidir.
:::

Teorem, tanım kümesi olarak bir aralık ister. $D = [0, 1) \cup [2, 3]$ olsun ve $[0, 1)$ üzerinde $f(x) = x$, $[2, 3]$ üzerinde $f(x) = x - 1$ olsun. O zaman $f$, $D$ üzerinde sürekli ve kesin artandır ve görüntüsü $[0, 2]$ aralığıdır. Ters fonksiyon $v < 1$ değerini $v$'ye, $v \ge 1$ değerini $v + 1$'e gönderir. Bu yüzden $v = 1$ noktasında 1'e yakın değerlerden 2'ye sıçrar ve orada sürekli değildir.

::: pitfall pit:int-inverse-notation
$f^{-1}$ ters fonksiyonu, çarpmaya göre ters olan $1/f$ ile aynı şey değildir. $\mathbb{R}$ üzerinde $f(x) = x^3$ için $f^{-1}(8) = 2$ olur, oysa $1/f(8) = 1/512$'dir. Ayrıca birebir olmayan bir fonksiyonun, tanım kümesi küçültülene kadar tersi yoktur: $\mathbb{R}$ üzerinde $x^2$ fonksiyonu 4 değerini iki kez alır ve $\sqrt{\phantom{x}}$ yalnızca $[0, \infty)$ üzerinde $x^2$ fonksiyonunun tersidir.
:::

::: check chk:int-inverse
1. $f(x) = x^3 + x$ fonksiyonunun $\mathbb{R}$ üzerinde kesin artan olduğunu ispatlayın ve görüntüsünü bulun. $f^{-1}$ neden süreklidir?
2. Bu $f$ için $f^{-1}(2)$ ve $f^{-1}(10)$ değerlerini bulun.
3. $[0, 1]$ üzerinde kesin artan ama sürekli olmayan bir fonksiyon verin. Görüntüsü bir aralık mıdır?
:::
