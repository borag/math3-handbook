---
title: "Bileşke fonksiyonun tanım kümesi ve görüntü kümesi"
source: content/S17-functions-and-graphs/05-composite-functions/03-fcomp-domain.md
source_hash: "cd92b168"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir makine dizisi, ancak her makine girdisini alabildiğinde çalışır. İlk makinenin çıktısı, ikinci makinenin kabul etmediği bir sayı olabilir. Bu kısımda bir bileşke fonksiyonun önce tanım kümesini, sonra görüntü kümesini buluruz.

## Tanım kümesi

@def:fcomp-composition tanımına göre $g \circ f$ fonksiyonunun tanım kümesi, $f$ fonksiyonunun tanım kümesinde olan ve $f(x)$ değeri $g$ fonksiyonunun tanım kümesinde bulunan $x$ sayılarından oluşur. Bunu iki adımda buluruz. Önce $f$ fonksiyonunun tanım kümesini yazarız. Sonra $f(x)$ değerinin $g$ için uygun bir girdi olduğu koşulunu ekleriz.

::: example ex:fcomp-domain-root (İkinci dereceden ifadenin karekökü)
$f(x) = x^2 - 4$ ve $g(u) = \sqrt u$ olsun. $g \circ f$ fonksiyonunu ve tanım kümesini bulun.

Kural $(g \circ f)(x) = \sqrt{x^2 - 4}$ olur. $f$ fonksiyonunun tanım kümesi $\mathbb{R}$, $g$ fonksiyonunun tanım kümesi $[0, \infty)$ aralığıdır. Bu yüzden $x^2 - 4 \ge 0$ olmalıdır, yani $x^2 \ge 4$, başka bir deyişle $|x| \ge 2$. Tanım kümesi $(-\infty, -2] \cup [2, \infty)$ olur. @fig:fcomp-domain grafiği gösteriyor. $-2$ ile 2 arasında grafik yoktur, çünkü orada $y = x^2 - 4$ parabolü $x$ ekseninin altında kalır.
:::

::: figure fig:fcomp-domain {fig=s17-fcomp-domain width=0.7}
$y = x^2 - 4$ parabolü (noktalı) ve $y = \sqrt{x^2 - 4}$ grafiği (düz çizgi). Bileşke yalnızca parabolün $x$ ekseniyle kesiştiği ya da eksenin yukarısında kaldığı yerlerde vardır, yani $|x| \ge 2$ için.
:::

Bu tanım kümesi, @def:dom-natural anlamında $\sqrt{x^2 - 4}$ formülünün en geniş tanım kümesidir. Genel olarak bir formülün en geniş tanım kümesi, formülün anlattığı bileşkenin tanım kümesidir. İki adımlı yöntem onu bulur.

## Formül tanım kümesini gizleyebilir

$g \circ f$ için bir formülü sadeleştirdikten sonra, sadeleşmiş formülün en geniş tanım kümesi daha büyük olabilir. $g \circ f$ fonksiyonunun tanım kümesi sadeleştirmeyle değişmez. Bu yüzden tanım kümesini sadeleştirmeden önce bulmalı ve korumalıyız.

::: example ex:fcomp-simplify (Ucu olan bir doğru)
$f(x) = \sqrt x$ ve $g(x) = x^2 - 4$ olsun. $g \circ f$ fonksiyonunu ve tanım kümesini bulun.

$f$ fonksiyonunun tanım kümesi $[0, \infty)$ aralığıdır ve $g$ her gerçek girdiyi alır. Bu yüzden $g \circ f$ fonksiyonunun tanım kümesi $[0, \infty)$ olur. $x \ge 0$ için $(\sqrt x)^2 = x$ olduğundan
$$ (g \circ f)(x) = (\sqrt x)^2 - 4 = x - 4 \quad \text{burada } x \ge 0. $$
Grafik, $y = x - 4$ doğrusunun tamamı değildir. @fig:fcomp-simplify içindeki gibi, başlangıç noktası $(0, -4)$ olan bir ışındır. Öbür sırada $(f \circ g)(x) = \sqrt{x^2 - 4}$ olur, bu da @ex:fcomp-domain-root örneğindeki fonksiyondur.
:::

::: figure fig:fcomp-simplify {fig=s17-fcomp-simplify width=0.7}
$y = (\sqrt x)^2 - 4$ grafiği, $y = x - 4$ doğrusunun $x \ge 0$ için kalan ışınıdır (düz çizgi) ve başlangıç noktası $(0, -4)$ noktasıdır. Doğrunun geri kalanı (noktalı) grafiğin parçası değildir.
:::

::: pitfall pit:fcomp-root-square (İki farklı bileşke)
$(\sqrt x)^2$ ve $\sqrt{x^2}$ fonksiyonları farklıdır. Birincisi “önce karekök, sonra kare” bileşkesidir. Tanım kümesi $[0, \infty)$ aralığıdır ve orada $x$ değerine eşittir. İkincisi “önce kare, sonra karekök” bileşkesidir. Tanım kümesi $\mathbb{R}$ olur ve @prop:surd-sqrt-square gereği $|x|$ değerine eşittir. $x = -3$ için birincisi tanımsızdır, ikincisi 3 olur.
:::

## Görüntü kümesi

$g \circ f$ fonksiyonunun görüntü kümesini bulmak için önce $f$ fonksiyonunun çıktılarını buluruz. Sonra $g$ fonksiyonunun bu çıktılar üzerinde hangi değerleri aldığına bakarız.

::: proposition prop:fcomp-range (Bileşke fonksiyonun görüntü kümesi)
$R$, $f$ fonksiyonunun görüntü kümesi olsun. $g \circ f$ fonksiyonunun görüntü kümesi, $u$ sayısı $R$ içinde ve $g$ fonksiyonunun tanım kümesinde olmak üzere, bütün $g(u)$ değerlerinin kümesidir.
:::

::: proof
$y$, $g \circ f$ fonksiyonunun görüntü kümesinde olsun. O zaman $g \circ f$ fonksiyonunun tanım kümesinde bir $x$ için $y = g(f(x))$ olur. $u = f(x)$ diyelim. O zaman $u$ sayısı $R$ içindedir, $g$ fonksiyonunun tanım kümesindedir ve $y = g(u)$ olur.

Tersine, $u$ sayısı $R$ içinde ve $g$ fonksiyonunun tanım kümesinde olsun. O zaman $f$ fonksiyonunun tanım kümesindeki bir $x$ için $u = f(x)$ olur. Bu $x$, $g \circ f$ fonksiyonunun tanım kümesindedir, çünkü $f(x) = u$ sayısı $g$ fonksiyonunun tanım kümesindedir. Bu yüzden $g(u) = (g \circ f)(x)$ değeri $g \circ f$ fonksiyonunun görüntü kümesindedir.
:::

Demek ki bir bileşke fonksiyonun görüntü kümesi iki adım ister. Önce iç fonksiyonun çıktıları $u$ sayılarını bulun. Sonra dış fonksiyonun değerlerini yalnızca bu $u$ sayıları üzerinde bulun.

::: example ex:fcomp-range-two (İki görüntü kümesi)
(a) $F(x) = \frac{1}{x^2 + 1}$ fonksiyonunun görüntü kümesini bulun.

$u = x^2 + 1$ iç fonksiyonunun görüntü kümesi, @prop:dom-quadratic-range gereği $[1, \infty)$ aralığıdır. $u \ge 1$ için $0 < \frac1u \le 1$ olur. $0 < y \le 1$ olan her $y$ bir değerdir: $u = \frac1y$ alın, o zaman $u \ge 1$ ve $\frac1u = y$ olur. Bu yüzden $F$ fonksiyonunun görüntü kümesi $(0, 1]$ olur. @fig:fcomp-range (a) grafiği gösteriyor. Grafik $y = 0$ ve $y = 1$ doğruları arasında kalır ve $y = 1$ değerine yalnızca $x = 0$ için ulaşır.

(b) $G(x) = \sqrt{4 - x^2}$ fonksiyonunun görüntü kümesini bulun.

$u = 4 - x^2$ iç fonksiyonunun görüntü kümesi $(-\infty, 4]$ aralığıdır. Karekök yalnızca $u \ge 0$ girdilerini alır, bu yüzden işe yarayan çıktılar $0 \le u \le 4$ olanlardır. Bunlar üzerinde $\sqrt u$, 0 ile 2 arasındaki bütün değerleri alır. Bu yüzden $G$ fonksiyonunun görüntü kümesi $[0, 2]$ olur. @fig:fcomp-range (b) içindeki grafik, merkezi $(0, 0)$ ve yarıçapı 2 olan çemberin üst yarısıdır: $y = \sqrt{4 - x^2}$ olan bir $(x, y)$ noktası için $y \ge 0$ ve $x^2 + y^2 = 4$ olur.
:::

::: figure fig:fcomp-range {fig=s17-fcomp-range width=1}
(a) $y = \frac{1}{x^2 + 1}$ grafiği, görüntü kümesi $(0, 1]$. (b) $y = \sqrt{4 - x^2}$ grafiği, bir çemberin üst yarısı, görüntü kümesi $[0, 2]$.
:::

::: pitfall pit:fcomp-range-vertex (Tepe noktasına ulaşılamayabilir)
$H(x) = x^4 + 2x^2$ fonksiyonunun görüntü kümesini bulun. Burada $H = g \circ f$ olup $f(x) = x^2$ ve $g(u) = u^2 + 2u = (u + 1)^2 - 1$ alınır. $g$ fonksiyonunun bütün $\mathbb{R}$ üzerindeki görüntü kümesi $[-1, \infty)$ aralığıdır ama bu, $H$ fonksiyonunun görüntü kümesi değildir. İç fonksiyon yalnızca $u \ge 0$ verir ve $g$ fonksiyonunun $u = -1$ tepe noktası bunların arasında yoktur. $u \ge 0$ için $g(u) = u(u + 2) \ge 0$ olur. $y \ge 0$ olan her $y$ bir değerdir: $u = \sqrt{1 + y} - 1$ sayısı en az 0'dır ve $g(u) = (u + 1)^2 - 1 = y$ olur. Bu yüzden $H$ fonksiyonunun görüntü kümesi $[0, \infty)$ aralığıdır.
:::

::: check chk:fcomp-domain
1. $\sqrt{9 - x^2}$ ve $\frac{1}{x^2 - 9}$ fonksiyonlarının tanım kümesini bulun.
2. $f(x) = \sqrt{x - 1}$ ve $g(x) = x^2 + 1$ olsun. $g \circ f$ fonksiyonunu tanım kümesiyle birlikte bulun ve grafiğini çizin.
3. $\sqrt{x^2 + 16}$ ve $x^4 - 2x^2$ fonksiyonlarının görüntü kümesini bulun.
:::
