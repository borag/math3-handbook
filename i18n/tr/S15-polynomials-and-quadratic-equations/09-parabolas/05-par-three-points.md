---
title: Üç noktadan geçen parabol
source: content/S15-polynomials-and-quadratic-equations/09-parabolas/05-par-three-points.md
source_hash: "8de5e23b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki nokta bir doğruyu belirler. Bir parabolü kaç nokta belirler? $y = ax^2 + bx + c$ parabolünde $a$, $b$, $c$ olmak üzere üç sayı var, bu yüzden üç nokta bekleriz. Bu kısımda üç noktanın parabolü belirlediğini ispatlıyoruz ve fıskiyenin denklemini buluyoruz.

## Üç denklem

::: example ex:par-three-points
$(0, 3)$, $(1, 0)$ ve $(2, -1)$ noktalarından geçen $y = ax^2 + bx + c$ parabolünü bulun (@fig:par-three-points).

Her noktayı denklemde yerine koyun:
$$ c = 3, \qquad a + b + c = 0, \qquad 4a + 2b + c = -1. $$
$c = 3$ ile diğer iki denklem $a + b = -3$ ve $4a + 2b = -4$ olur, yani $2a + b = -2$. Çıkarın: $a = 1$. O zaman $b = -4$. Parabol $y = x^2 - 4x + 3$ olur. Kontrol edin: $x = 2$ için değer $4 - 8 + 3 = -1$.
:::

::: figure fig:par-three-points {fig=s15-par-three-points width=1}
(a) $(0, 3)$, $(1, 0)$, $(2, -1)$ noktaları ve bunlardan geçen $y = x^2 - 4x + 3$ parabolü. (b) Aynı parabol, ilk iki noktadan geçen doğru ile $a(x - 0)(x - 1)$ düzeltmesinin toplamı olarak. Düzeltme bu iki noktada 0'dır.
:::

$(0, 3)$ noktası $c$'yi hemen verdi. Noktalardan biri $y$ ekseni üzerindeyse işe onunla başlayın.

## Tam olarak bir parabol

Her üç nokta kümesinden bir parabol geçer mi? Her kümeden geçmez. $x$ değerleri aynı olan iki nokta düşey bir doğru üzerindedir ve bir fonksiyonun grafiğinde her $x$ değerinin üzerinde yalnızca bir nokta bulunur. Bir doğru üzerindeki üç noktadan o doğru geçer, parabol geçmez. Sıradaki önerme, engellerin yalnızca bunlar olduğunu söyler.

::: proposition prop:par-three-points (Üç nokta)
$(x_1, y_1)$, $(x_2, y_2)$, $(x_3, y_3)$, $x$ koordinatları birbirinden farklı üç nokta olsun.

1. Grafiği bu üç noktadan geçen ve $a$'nın 0 da olabildiği, $f(x) = ax^2 + bx + c$ biçiminde tek bir fonksiyon vardır.
2. Bu fonksiyon için ancak ve ancak üç nokta bir doğru üzerinde değilse $a \ne 0$ olur.
:::

::: proof
*Varlık.* $m = \frac{y_2 - y_1}{x_2 - x_1}$, ilk iki noktadan geçen doğrunun eğimi olsun. Bir $A$ sayısı için şunu alalım:
$$ f(x) = y_1 + m(x - x_1) + A(x - x_1)(x - x_2). $$
O zaman her $A$ için $f(x_1) = y_1$ ve $f(x_2) = y_1 + m(x_2 - x_1) = y_2$ olur. $f(x_3) = y_3$ olmasını istiyoruz, yani
$$ A(x_3 - x_1)(x_3 - x_2) = y_3 - y_1 - m(x_3 - x_1). $$
$(x_3 - x_1)(x_3 - x_2)$ çarpanı 0 değildir, bu yüzden böyle bir $A$ vardır ve tektir. $f$'yi açtığımızda $x^2$'nin katsayısı $A$ olur.

*Teklik.* $f$ ve $g$ fonksiyonlarının ikisi de $ax^2 + bx + c$ biçiminde olsun ve iki grafik de üç noktadan geçsin. $d(x) = f(x) - g(x) = px^2 + qx + r$ olsun. O zaman $d$'nin birbirinden farklı üç kökü vardır: $x_1$, $x_2$, $x_3$. $p \ne 0$ ise bu, @prop:zp-at-most-two gereği mümkün değildir. Bu yüzden $p = 0$. $q \ne 0$ ise $qx + r = 0$ birinci dereceden denkleminin yalnızca bir kökü vardır: $-\frac{r}{q}$. Bu yüzden $q = 0$. O zaman $d(x) = r$ olur ve $d(x_1) = 0$ ifadesinden $r = 0$ çıkar. Yani $d$ sıfır polinomudur ve $f = g$.

*2. madde.* Varlık ispatında $a = A$'dır. Ayrıca ancak ve ancak $y_3 = y_1 + m(x_3 - x_1)$ ise, yani üçüncü nokta ilk iki noktadan geçen doğru üzerindeyse $A = 0$ olur.
:::

İspattaki formül bir tariftir. İki noktadan geçen doğruyla başlar ve bu iki noktayı yerinden oynatmayan bir düzeltme ekler. @fig:par-three-points içindeki (b) resmi bunu @ex:par-three-points için gösterir: doğru $y = 3 - 3x$, düzeltme $x(x - 1)$'dir. Toplam $3 - 3x + x^2 - x = x^2 - 4x + 3$ olur.

::: pitfall pit:par-two-points
İki nokta bir parabolü belirlemez. $y = x^2$ ve $y = 2x^2 - x$ parabollerinin ikisi de $(0, 0)$ ve $(1, 1)$ noktalarından geçer. Üçüncü bir noktaya ya da tepe noktası gibi başka bir bilgiye ihtiyacınız vardır.
:::

## Fıskiye

Şimdi bölümün başındaki su damlasına dönelim. Tablodan üç nokta kullanıyoruz: $(0, 0.5)$, $(0.4, 1.3)$ ve $(0.8, 0.5)$.

::: example ex:par-fountain
$t = 0$ ve $t = 0.8$ anlarındaki yükseklikler eşittir. @prop:par-equal-values gereği eksen $t = 0.4$ doğrusudur, yani tepe noktası $(0.4, 1.3)$'tür. @prop:par-vertex-form gereği
$$ h = a(t - 0.4)^2 + 1.3. $$
$t = 0$ için: $0.16a + 1.3 = 0.5$, yani $a = -5$. Böylece $h = -5(t - 0.4)^2 + 1.3$ olur. Açın: $h = -5t^2 + 4t - 0.8 + 1.3 = 0.5 + 4t - 5t^2$. Bu, bölümün açılışındaki eğridir ve tablodaki dokuz noktanın hepsinden geçer.

Damla havuza $h = 0$ olduğunda ulaşır:
$$ 5(t - 0.4)^2 = 1.3, \qquad (t - 0.4)^2 = 0.26, \qquad t = 0.4 \pm \sqrt{0.26}. $$
Zaman pozitif olmalıdır, bu yüzden $t = 0.4 + \sqrt{0.26} = \frac{4 + \sqrt{26}}{10} \approx 0.91$ s.
:::

$-5$ sayısı bir rastlantı değildir. Düşen bir cismin $9.8\ \text{m}/\text{s}^2$ olan ivmesinin yuvarlanmış yarısıdır. Yukarı ya da aşağı hareket eden ve üzerine ağırlığından başka kuvvet etki etmeyen bir cismin yüksekliği $h = h_0 + vt - 4.9t^2$ biçimindedir. Galileo, parabolü atılan bir cismin yolu olarak buldu [@galilei1914]. Notlar daha fazlasını anlatır.

::: pitfall pit:par-negative-time
$h = 0$ denkleminin $t = 0.4 - \sqrt{0.26} \approx -0.11$ kökü de vardır. Bu kök hareketin bir zamanı değildir: damla ağızdan $t = 0$ anında çıkar. Bir model yalnızca hareketi anlattığı zamanlar için doğrudur.
:::

::: check chk:par-three-points
1. $(0, 1)$, $(1, 2)$ ve $(-1, 6)$ noktalarından geçen $y = ax^2 + bx + c$ parabolünü bulun.
2. $(0, 1)$, $(1, 3)$ ve $(2, 5)$ noktalarından geçen bir parabol var mı? Neden?
3. Bir parabolün tepe noktası $(2, 5)$'tir ve parabol $(0, 1)$ noktasından geçer. Denklemini bulun.
4. Bir top yukarı atılıyor. Yüksekliği metre cinsinden $h = 1.5 + 10t - 5t^2$'dir. En büyük yüksekliği ve topun yere ulaştığı zamanı bulun.
:::
