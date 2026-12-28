---
title: Rasyonel kökü olmayan üçüncü dereceden polinomlar
source: content/S17-functions-and-graphs/09-rational-roots/05-rrt-cubics.md
source_hash: "0c28b36a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 3'teki arama, $x^3 - 3x + 1$ örneğinde olduğu gibi hiç kök bulmadan bitebilir. İkinci dereceden bir polinom için S15'teki formül (@thm:qf-formula) kökleri bir karekökle verir. Her üçüncü dereceden polinom için bu türden bir formül var mıdır? On altıncı yüzyılda İtalya'daki matematikçiler karekökler ve küpkökler içeren bir formül buldu. Bölümün sonundaki notlar bu hikâyeyi anlatır. Bu kısımda özel üçüncü dereceden bir polinom biçimi için formülü çıkarıyoruz ve onu rasyonel kök aramasıyla karşılaştırıyoruz.

Gerçek küpkökleri kullanıyoruz. Her $c$ gerçek sayısı için $u^3 = c$ olan tek bir $u$ gerçek sayısı vardır ve $u = \sqrt[3]{c}$ yazarız. Örneğin $\sqrt[3]{-8} = -2$, çünkü $(-2)^3 = -8$.

## Kare terimi yok etmek

::: definition def:rrt-depressed (İndirgenmiş üçüncü dereceden polinom)
Baş katsayısı 1 olan ve $t^2$ terimi bulunmayan $t^3 + pt + q$ polinomuna **indirgenmiş üçüncü dereceden polinom** denir.
:::

Bu kısımda $p$ ve $q$ harfleri indirgenmiş üçüncü dereceden bir polinomun iki katsayısıdır, bir payı ve bir paydayı göstermez. Sonraki önerme, her üçüncü dereceden denklemin indirgenmiş bir denkleme dönüştürülebileceğini gösterir. Fikir, S15'te ikinci dereceden bir polinom için yaptığımız tam kareye tamamlama ile aynıdır.

::: proposition prop:rrt-depress (Her üçüncü dereceden polinom indirgenebilir)
$a \ne 0$ olsun ve $h = \frac{b}{3a}$ olsun. $x = t - h$ yazmak, $ax^3 + bx^2 + cx + d$ polinomunu bazı $p$ ve $q$ sayıları için $a\left(t^3 + pt + q\right)$ polinomuna dönüştürür.
:::

::: proof
$(t - h)^3 = t^3 - 3ht^2 + 3h^2t - h^3$ ve $(t - h)^2 = t^2 - 2ht + h^2$ ifadelerini açalım.
$$ a(t - h)^3 + b(t - h)^2 + c(t - h) + d $$
ifadesinde $t^3$ terimi yalnızca ilk parçadan gelir ve katsayısı $a$'dır. $t^2$ terimleri ilk iki parçadan gelir ve katsayıları $-3ah + b$'dir. $h = \frac{b}{3a}$ için bu $-b + b = 0$ olur. Böylece sonuç, bazı $P$ ve $Q$ sayıları için $at^3 + Pt + Q$ olur. $p = \frac{P}{a}$ ve $q = \frac{Q}{a}$ ile bu $a\left(t^3 + pt + q\right)$ olur.
:::

Üçüncü dereceden polinomun $x$ kökleri ile indirgenmiş üçüncü dereceden polinomun $t$ kökleri $x = t - h$ ile bağlıdır. Yani indirgenmiş üçüncü dereceden polinomu çözersek üçüncü dereceden polinomu çözmüş oluruz.

::: example ex:rrt-depress-example (İndirgenmiş üçüncü dereceden bir polinom)
$f(x) = x^3 - 6x^2 + 18x - 40$ olsun. Burada $h = \frac{-6}{3} = -2$ olur, bu yüzden $x = t + 2$ yazarız:
$$ (t + 2)^3 - 6(t + 2)^2 + 18(t + 2) - 40 = \left(t^3 + 6t^2 + 12t + 8\right) - \left(6t^2 + 24t + 24\right) + 18t + 36 - 40. $$
$t^2$ terimleri sadeleşir ve $t^3 + 6t - 20$ elde ederiz. Yani $p = 6$ ve $q = -20$ olur.
:::

## Cardano formülü

$t^3 + pt + q$ için bir formül nereden gelir? İki bilinmeyen $u$ ve $v$ sayısıyla $t = u + v$ deneyin. Binom açılımına göre
$$ (u + v)^3 = u^3 + v^3 + 3uv(u + v). $$
Yani $t = u + v$, $t^3 - 3uv\,t - \left(u^3 + v^3\right)$ polinomunun bir köküdür. $uv = -\frac{p}{3}$ ve $u^3 + v^3 = -q$ ise bu bizim üçüncü dereceden polinomumuzdur. O zaman $u^3$ ve $v^3$ sayılarının toplamı $-q$, çarpımı $-\left(\frac{p}{3}\right)^3$ olur. Vieta formüllerine (@thm:vieta-formulas) göre bunlar $z^2 + qz - \left(\frac{p}{3}\right)^3$ ikinci dereceden polinomunun kökleridir. Kök formülü şunu verir:
$$ z = -\frac{q}{2} \pm \sqrt{D}, \qquad D = \left(\frac{q}{2}\right)^2 + \left(\frac{p}{3}\right)^3. $$
Bu arayış formülü akla getirir. Teorem formülü ifade eder ve ispatı onu doğrudan kontrol eder.

::: theorem thm:rrt-cardano (Cardano formülü)
$p$ ve $q$ gerçek sayılar olsun ve $D = \left(\frac{q}{2}\right)^2 + \left(\frac{p}{3}\right)^3 \ge 0$ olsun. O zaman
$$ t_0 = \sqrt[3]{-\frac{q}{2} + \sqrt{D}} + \sqrt[3]{-\frac{q}{2} - \sqrt{D}} $$
sayısı $t^3 + pt + q$ polinomunun bir köküdür.
:::

::: proof
$u = \sqrt[3]{-\frac{q}{2} + \sqrt{D}}$ ve $v = \sqrt[3]{-\frac{q}{2} - \sqrt{D}}$ olsun. O zaman $u^3 + v^3 = -q$ olur ve
$$ (uv)^3 = u^3v^3 = \left(-\frac{q}{2} + \sqrt{D}\right)\left(-\frac{q}{2} - \sqrt{D}\right) = \left(\frac{q}{2}\right)^2 - D = -\left(\frac{p}{3}\right)^3 = \left(-\frac{p}{3}\right)^3. $$
Küpleri aynı olan iki gerçek sayı eşittir. Gerçekten, $a \ne b$ ise
$$ a^3 - b^3 = (a - b)\left(a^2 + ab + b^2\right), \qquad a^2 + ab + b^2 = \left(a + \frac{b}{2}\right)^2 + \frac{3b^2}{4}. $$
Son toplam pozitiftir, çünkü yalnızca $a = b = 0$ için 0 olur. Yani $a^3 \ne b^3$ olur. Böylece $uv = -\frac{p}{3}$ olur. Şimdi
$$ t_0^3 = (u + v)^3 = u^3 + v^3 + 3uv(u + v) = -q - p\,t_0, $$
yani $t_0^3 + pt_0 + q = 0$ olur.
:::

::: example ex:rrt-cardano-example (Formül bir tam sayıyı gizler)
$t^3 + 6t - 20$ için $\frac{q}{2} = -10$ ve $\frac{p}{3} = 2$ olur, bu yüzden $D = 100 + 8 = 108$ olur. Formül şunu verir:
$$ t_0 = \sqrt[3]{10 + \sqrt{108}} + \sqrt[3]{10 - \sqrt{108}}. $$
Bir hesap makinesi yaklaşık $2.732 - 0.732 = 2$ verir. Aslında $\sqrt{108} = 6\sqrt{3}$ ve
$$ \left(1 + \sqrt{3}\right)^3 = 1 + 3\sqrt{3} + 9 + 3\sqrt{3} = 10 + 6\sqrt{3}, \qquad \left(1 - \sqrt{3}\right)^3 = 10 - 6\sqrt{3}. $$
Böylece $t_0 = \left(1 + \sqrt{3}\right) + \left(1 - \sqrt{3}\right) = 2$ olur, bir tam sayı. Rasyonel kök araması bunu daha hızlı bulur: $2^3 + 12 - 20 = 0$. @ex:rrt-depress-example içindeki $x^3 - 6x^2 + 18x - 40$ üçüncü dereceden polinomu için kök $x = t_0 + 2 = 4$'tür. Rasyonel kök araması da 40'ın bölenleri arasında 4'ü bulur.
:::

## Bir kök mü, üç kök mü

Formül tek bir kök verir. Diğerlerini çarpan teoremi verir: $t - t_0$ ile bölün ve ikinci dereceden bir denklemi çözün. $D > 0$ için ikinci dereceden polinomun gerçek kökü yoktur.

::: proposition prop:rrt-one-root (Pozitif bir D tek bir gerçek kök verir)
$D > 0$ ise @thm:rrt-cardano içindeki $t_0$ sayısı, $t^3 + pt + q$ polinomunun tek gerçek köküdür.
:::

::: proof
$t_0^3 + pt_0 + q = 0$ olduğundan $q = -t_0^3 - pt_0$ olur. Çarpımı açın ve bunu kullanın:
$$ (t - t_0)\left(t^2 + t_0t + t_0^2 + p\right) = t^3 + pt - t_0^3 - pt_0 = t^3 + pt + q. $$
$t_0$'dan farklı bir gerçek kök, ikinci dereceden çarpanın köküdür. Bu çarpanın diskriminantı $t_0^2 - 4\left(t_0^2 + p\right) = -3t_0^2 - 4p$ olur. Teoremin ispatındaki $t_0 = u + v$ ve $p = -3uv$ ile bu ifade şuna eşittir:
$$ -3(u + v)^2 + 12uv = -3(u - v)^2. $$
$D > 0$ ise $u^3 - v^3 = 2\sqrt{D} \ne 0$ olur, yani $u \ne v$ ve diskriminant negatiftir. @thm:qf-discriminant uyarınca ikinci dereceden polinomun gerçek kökü yoktur.
:::

$t^3 + 6t - 20 = (t - 2)\left(t^2 + 2t + 10\right)$ için ikinci dereceden çarpanın diskriminantı $4 - 40 = -36$'dır. Yani @fig:rrt-cubics (a) içinde olduğu gibi tek gerçek kök 2'dir.

::: figure fig:rrt-cubics {fig=s17-rrt-cubics width=1}
(a) $D = 108 > 0$ olan $t^3 + 6t - 20$ grafiği ekseni bir kez, 2'de keser. (b) $D = -121 < 0$ olan $x^3 - 15x - 4$ grafiği ekseni üç kez keser: 4'te ve $-2 \pm \sqrt{3}$'te.
:::

::: example ex:rrt-negative-d (Formülün kullanılamadığı bir örnek: $D$ negatif)
$f(x) = x^3 - 15x - 4$ olsun. Bu, $p = -15$ ve $q = -4$ olan indirgenmiş üçüncü dereceden bir polinomdur, bu yüzden
$$ D = (-2)^2 + (-5)^3 = 4 - 125 = -121 < 0. $$
Formül, gerçek sayı olmayan $\sqrt{-121}$ ifadesini ister. Yani @thm:rrt-cardano uygulanamaz. Ama rasyonel kök araması işe yarar: adaylar $\pm 1$, $\pm 2$ ve $\pm 4$'tür ve $f(4) = 64 - 60 - 4 = 0$ olur. Horner yöntemi şunu verir:
$$ x^3 - 15x - 4 = (x - 4)\left(x^2 + 4x + 1\right), $$
kök formülü de $-2 \pm \sqrt{3}$ köklerini verir. Yani $f$'nin üç gerçek kökü vardır ve formül bunların hiçbirini bulamaz. @fig:rrt-cubics (b) grafiği gösterir.
:::

@ex:rrt-monic içindeki $x^3 - 3x + 1$ için de $D = \frac{1}{4} - 1 = -\frac{3}{4} < 0$ olur. Üç gerçek kökü irrasyoneldir, bu yüzden arama hiçbir şey bulmaz ve formül uygulanamaz. S23'te karmaşık sayılar $\sqrt{-121}$ ifadesine bir anlam verir ve formül yeniden işler. @exr:rrt-negative-d ile bunu $x^3 - 15x - 4$ için deneyebilirsiniz.

::: pitfall pit:rrt-one-formula-root (Formül tek bir kök verir)
$f(t) = t^3 - 12t - 16$ olsun. Burada $D = 64 - 64 = 0$ olur ve formül $t_0 = \sqrt[3]{8} + \sqrt[3]{8} = 4$ verir. Burada durmak kolaydır. Ama çarpan teoremi şunu verir:
$$ t^3 - 12t - 16 = (t - 4)\left(t^2 + 4t + 4\right) = (t - 4)(t + 2)^2, $$
yani $-2$ de bir köktür. Formülden sonra her zaman $t - t_0$ ile bölün ve ikinci dereceden çarpana bakın.
:::

::: check chk:rrt-cubics
1. $x^3 - 3x^2 + 4x - 2$ içine $x = t + 1$ koyun. Hangi indirgenmiş üçüncü dereceden polinomu elde edersiniz? Üçüncü dereceden polinomun bir kökünü bulun.
2. $t^3 - 6t + 4$ için $D$ değerini hesaplayın. @thm:rrt-cardano kullanılabilir mi? Bir rasyonel kök bulun.
3. $\left(1 + \sqrt{2}\right)^3 = 7 + 5\sqrt{2}$ olduğunu gösterin. Bunu, formülün $t^3 + 3t - 14$ için verdiği kökü hesaplamak için kullanın.
:::
