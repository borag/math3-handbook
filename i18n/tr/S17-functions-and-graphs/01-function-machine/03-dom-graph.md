---
title: "Fonksiyonun grafiği"
source: content/S17-functions-and-graphs/01-function-machine/03-dom-graph.md
source_hash: "d2a509d1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tablo, bir fonksiyonun yalnızca birkaç değerini gösterir. Bir grafik ise hepsini aynı anda gösterir. S14, Bölüm 1'de ve S15, Bölüm 9'da doğruların ve parabollerin grafiklerini çizdik. Şimdi herhangi bir fonksiyonun grafiğini tanımlıyoruz ve düzlemdeki hangi eğrilerin birer grafik olduğunu buluyoruz.

## Grafiğin noktaları

::: definition def:dom-graph (Fonksiyonun grafiği)
$f$, tanım kümesi ve değer kümesi gerçek sayı kümeleri olan bir fonksiyon olsun. $f$'nin tanım kümesindeki her $x$ için koordinat düzleminin $(x, f(x))$ noktalarından oluşan kümeye bu **fonksiyonun grafiği** denir.
:::

Demek ki bir $(a, b)$ noktası, ancak ve ancak iki koşul sağlandığında $f$'nin grafiği üzerindedir: $a$ tanım kümesindedir ve $b = f(a)$'dır. Birinci koordinat (apsis) girdi, ikinci koordinat (ordinat) çıktıdır. $f$'nin grafiğine, denklemi $y = f(x)$ olan eğri de deriz.

::: example ex:dom-on-graph
$f(x) = x^2 + 1$ olsun. $(2, 5)$ noktası grafik üzerinde mi? Evet, çünkü $f(2) = 4 + 1 = 5$. $(-3, 8)$ noktası grafik üzerinde mi? Hayır, çünkü $f(-3) = 10 \ne 8$. $(5, 2)$ noktası grafik üzerinde mi? Hayır: $f(5) = 26$. $(2, 5)$ noktası grafik üzerindedir ama koordinatları ters sırayla yazılırsa değildir.
:::

Tanım kümesi sonlu olan bir fonksiyonun grafiği, @fig:dom-temperature içindeki gibi sonlu bir nokta kümesidir. Tanım kümesi bir aralık olduğunda grafik genellikle bir eğridir. Bir çizim onun yalnızca bir parçasını ve yalnızca kalemin duyarlığı kadar gösterir. Hangi noktaların grafiğe ait olduğuna çizim değil, tanım karar verir.

## Düşey doğru testi

Noktaların hangi kümeleri birer fonksiyonun grafiğidir? $x = a$ düşey doğrusuna bakın. Bu doğrunun noktalarının birinci koordinatı $a$'dır. $f$'nin grafiğinin birinci koordinatı $a$ olan bir noktası $(a, f(a))$ noktası olmak zorundadır. Böyle tek bir nokta vardır ve yalnızca $a$ tanım kümesindeyse vardır.

::: theorem thm:dom-vertical-line (Düşey doğru testi)
$G$, koordinat düzleminin bir nokta kümesi olsun. Bu durumda $G$, ancak ve ancak her düşey doğru $G$ ile en çok bir noktada kesişiyorsa bir fonksiyonun grafiğidir. Bu durumda fonksiyonun tanım kümesi, $x = a$ doğrusunun $G$ ile kesiştiği $a$ sayılarının kümesidir.
:::

Bu koşula **düşey doğru testi** denir.

::: proof
Önce $G$, tanım kümesi $A$ olan bir $f$ fonksiyonunun grafiği olsun. $x = a$ düşey doğrusunu alın. Doğru $G$ ile bir $(a, b)$ noktasında kesişiyorsa grafiğin tanımına göre $a$, $A$ içindedir ve $b = f(a)$'dır. Yani doğrunun ve $G$'nin her ortak noktası $(a, f(a))$ noktasıdır. Böyle en çok bir nokta vardır.

Şimdi her düşey doğru $G$ ile en çok bir noktada kesişsin. $A$, $x = a$ doğrusunun $G$ ile kesiştiği $a$ sayılarının kümesi olsun. $A$ içindeki bir $a$ için $x = a$ doğrusu $G$ ile tek bir $(a, b)$ noktasında kesişir. $f(a) = b$ tanımlayın. Bu, $A$'nın her elemanına tek bir çıktı verir, bu yüzden $f$ tanım kümesi $A$ olan bir fonksiyondur. Grafiği $(a, f(a))$ noktalarının kümesidir ve bunlar $G$'nin bütün noktalarıdır. Dolayısıyla $G$, $f$'nin grafiğidir.
:::

::: example ex:dom-circle
$x^2 + y^2 = 25$ çemberi testi geçemez (@fig:dom-vlt, (b) resmi). $x = 3$ doğrusu onunla $(3, 4)$ ve $(3, -4)$ noktalarında kesişir, çünkü $9 + 16 = 25$. Bu yüzden çember bir fonksiyonun grafiği değildir: 3 girdisi için iki çıktı gerekirdi.

Çemberin üst yarısı testi geçer. Üst yarıda $y \ge 0$ olduğundan $y = \sqrt{25 - x^2}$ olur. $-5 \le a \le 5$ olan her $a$ için $x = a$ doğrusu üst yarıyla tek bir noktada kesişir, diğer $a$ değerleri için hiçbir noktada kesişmez. Dolayısıyla üst yarı, tanım kümesi $-5$ ile $5$ arasındaki sayılar olan $x \mapsto \sqrt{25 - x^2}$ fonksiyonunun grafiğidir.
:::

::: figure fig:dom-vlt {fig=s17-dom-vlt width=1}
Düşey doğru testi. (a) $y = x^2 - 2$ parabolü her düşey doğruyla bir kez kesişir: bir fonksiyonun grafiğidir. (b) $x = 3$ doğrusu $x^2 + y^2 = 25$ çemberiyle iki kez kesişir: çember bir fonksiyonun grafiği değildir. (c) $x = 4$ doğrusu $x = y^2$ eğrisiyle $(4, 2)$ ve $(4, -2)$ noktalarında kesişir: eğri bir fonksiyonun grafiği değildir.
:::

::: pitfall pit:dom-horizontal-test (Yanlış yön)
Test yatay doğruları değil, düşey doğruları kullanır. $y = x^2$ parabolü $y = 4$ yatay doğrusuyla $x = 2$ ve $x = -2$ noktalarında iki kez kesişir ve yine de bir fonksiyonun grafiğidir. Bir grafikle iki kez kesişen yatay doğru, aynı çıktıya sahip iki girdi gösterir ve buna izin verilir. Bölüm 6, yatay doğruları başka bir soru için kullanır.
:::

## Bir grafiği okumak

Bir grafik, formül olmadan fonksiyon hakkındaki soruları cevaplar.

1. $f(a)$ değeri: $x$ ekseni üzerindeki $a$'dan düşey olarak grafiğe, sonra yatay olarak $y$ eksenine gidin.
2. Tanım kümesi: $x$ ekseninin grafiğin altında ya da yukarısında kalan noktalarının kümesi. Bu, grafiğin $x$ eksenindeki gölgesidir.
3. Görüntü kümesi: grafiğin $y$ eksenindeki gölgesi.
4. $f(x) = c$ denkleminin çözümleri: $y = c$ yatay doğrusunun grafikle kesiştiği noktaların birinci koordinatları.

Bir çizimden okuma yaklaşıktır. Kesin cevabı ise formül verir.

::: example ex:dom-read
Bütün gerçek $x$ için $f(x) = \frac12 (x + 1)(x - 1)(x - 3)$ olsun (@fig:dom-read). Grafik $x$ ekseniyle $-1$, $1$ ve $3$ noktalarında kesişir, bu yüzden bunlar $f(x) = 0$ denkleminin çözümleridir. Grafik $y$ ekseniyle $f(0) = \frac12 \cdot 1 \cdot (-1) \cdot (-3) = \frac32$ noktasında kesişir.

Hangi girdiler $\frac32$ değerini verir? $y = \frac32$ yatay doğrusu grafikle yaklaşık $x = -0.3$, $x = 0$ ve $x = 3.3$ noktalarında olmak üzere üç kez kesişir. Şimdi cebir. Açın: $f(x) = \frac12 (x^3 - 3x^2 - x + 3)$. $f(x) = \frac32$ denklemi $x^3 - 3x^2 - x + 3 = 3$ olur, yani $x(x^2 - 3x - 1) = 0$. Demek ki $x = 0$ ya da $x^2 - 3x - 1 = 0$. Kök formülü şunu verir:
$$ x = \frac{3 + \sqrt{13}}{2} \approx 3.30, \qquad x = \frac{3 - \sqrt{13}}{2} \approx -0.30. $$
Grafikten okuma, onda birler basamağına kadar doğruydu.
:::

::: figure fig:dom-read {fig=s17-dom-read width=0.8}
$f(x) = \frac12 (x + 1)(x - 1)(x - 3)$ fonksiyonunun grafiği ve $y = \frac32$ yatay doğrusu. Doğru grafikle $x = 0$ ve $x = \frac{3 \pm \sqrt{13}}{2}$ noktalarında kesişir, yani yaklaşık $-0.30$ ve $3.30$.
:::

::: example ex:dom-two-graphs
$x^2 - 2x$ nerede $x + 4$'ten büyüktür? $f(x) = x^2 - 2x$ ve $g(x) = x + 4$ fonksiyonlarının grafiklerini çizin. Grafikler $x^2 - 2x = x + 4$ olduğunda, yani $x^2 - 3x - 4 = (x - 4)(x + 1) = 0$ olduğunda, $x = -1$ ve $x = 4$ noktalarında kesişir. Parabol, $-1$'in solunda ve $4$'ün sağında doğrunun yukarısındadır. Demek ki $f(x) > g(x)$ eşitsizliği ancak ve ancak $x < -1$ ya da $x > 4$ ise sağlanır. Bölüm 12, bu tür cevapları bir işaret tablosuyla ispatlar.
:::

::: check chk:dom-graph
1. $f(x) = 2x^2 - 3$ olsun. $(1, -1)$, $(-2, 5)$, $(0, 3)$ ve $(-1, -1)$ noktalarından hangileri grafiği üzerindedir?
2. $x = 2$ doğrusu bir fonksiyonun grafiği midir? $y = 2$ doğrusu bir fonksiyonun grafiği midir?
3. $y^2 = x + 1$ eğrisi bir fonksiyonun grafiği midir? Alt yarısı olan $y = -\sqrt{x + 1}$ bir fonksiyonun grafiği midir?
4. @ex:dom-read içinde $f(x) = 5$ denkleminin kaç çözümü vardır? Grafiği kullanın.
:::
