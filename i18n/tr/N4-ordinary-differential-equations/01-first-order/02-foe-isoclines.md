---
title: Yön alanları ve izoklinler
source: content/N4-ordinary-differential-equations/01-first-order/02-foe-isoclines.md
source_hash: "6e2fbbf4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---
$y' = f(t, y)$ denkleminin [[direction-field]] her $(t, y)$ noktasında eğimi $f(t, y)$ olan kısa bir doğru parçası çizer. Bir çözüm, her noktasında bu parçaya teğet olan bir eğridir. Bir program alanı bir ızgara üzerinde çizer. Elle çizmek için daha iyi bir yöntem, eğimin sabit olduğu eğrileri çizmektir.

::: definition def:foe-isocline (İzoklin)
$f$, düzlemin bir $U$ açık kümesinde tanımlı bir fonksiyon ve $c$ bir gerçek sayı olsun. $y' = f(t, y)$ denkleminin $c$ eğimli **izoklin**i (isocline) şu kümedir:
$$ \{ (t, y) \in U : f(t, y) = c \} . $$
$0$ eğimli izokline [sıfır eğimli eğri]{.idx} denir.
:::

::: lean def:foe-isocline
:::

Bir izoklin üzerinde alanın bütün parçaları paraleldir. Bu yüzden izoklin ve üzerinde birkaç paralel parça çizilir. Bir çözüm $c$ eğimli izoklini $c$ eğimiyle keser. Sıfır eğimli eğrinin bir noktasında çözümün teğeti yataydır. Sıfır eğimli eğrinin her bir yanında, $f$'nin sürekli olduğu ve o yanın bağlantılı olduğu yerde $f$'nin işareti sabittir. Bu yüzden çözümler bir yanda yükselir, öbür yanda alçalır.

::: example ex:foe-circles (Çember olan izoklinler)
$y' = t^2 + y^2$ denklemi için $c > 0$ eğimli izoklin, orijin merkezli ve yarıçapı $\sqrt{c}$ olan çemberdir. Sıfır eğimli eğri yalnızca orijindir. @fig:foe-isoclines içindeki resim dört çemberi parçalarıyla birlikte gösterir. Eğimler orijin dışında pozitiftir, bu yüzden her çözüm artandır. Orijinin yakınında bir çözüm yataya yakındır, uzakta ise diktir. Alan $(t, y) \mapsto (-t, -y)$ dönüşümü altında değişmediği için orijinden geçen çözüm bir tek fonksiyondur. Bu çözüm resmin iki ucundan da çıkar. Bölüm 3, bu çözümün yalnızca sınırlı bir aralıkta var olduğunu gösterir.
:::

::: figure fig:foe-isoclines {fig=n4-foe-isoclines width=0.5}
$y' = t^2 + y^2$ denkleminin $c = \tfrac14, 1, \tfrac94, 4$ için $t^2 + y^2 = c$ izoklinleri (kesikli çemberler) ve her birinin üzerinde $c$ eğimli parçalar. $(0, 0)$ noktasından geçen çözüm orijinde yataydır ve daha büyük çemberleri keserken dikleşir.
:::

## Çitler

İzoklinler çözümlerin nereye gittiğine dair bir fikir verir ve basit bir karşılaştırma bunu kesinleştirir. Çözümlerin yalnızca tek bir yönde geçebildiği bir eğriye çit denir.

::: proposition prop:foe-fences (Çitler)
$f$, bir $U$ açık kümesinde sürekli olsun, $J = [t_0, t_1)$ olsun ve $\alpha \colon J \to \mathbb{R}$, grafiği $U$ içinde olan türevlenebilir bir fonksiyon olsun. $y$, $y' = f(t, y)$ denkleminin $J$ üzerinde bir çözümü olsun.

1. Her $t \in J$ için $\alpha'(t) < f(t, \alpha(t))$ ve $y(t_0) \ge \alpha(t_0)$ ise her $t \in (t_0, t_1)$ için $y(t) > \alpha(t)$ olur.
2. Her $t \in J$ için $\alpha'(t) > f(t, \alpha(t))$ ve $y(t_0) \le \alpha(t_0)$ ise her $t \in (t_0, t_1)$ için $y(t) < \alpha(t)$ olur.
:::

Birinci durumda $\alpha$'ya [alt çit]{.idx}, ikinci durumda [üst çit]{.idx} denir.

::: proof
Birinci maddeyi ispatlayalım. İkinci madde, $y' = -f(t, -y)$ denklemini çözen ve ters eşitsizliği sağlayan $-y$ ile $-\alpha$ için birinci maddeden çıkar. $d = y - \alpha$ olsun. Bu, $d(t_0) \ge 0$ olan türevlenebilir bir fonksiyondur. $d(s) = 0$ olan her $s$ noktasında $y(s) = \alpha(s)$ olduğundan şunu buluruz:
$$ d'(s) = f(s, \alpha(s)) - \alpha'(s) > 0 . $$
$d(t_0) = 0$ ise bu, bir $(t_0, t_0 + \delta)$ aralığında $d > 0$ olduğunu verir. $d(t_0) > 0$ ise aynısı süreklilikten çıkar. $d$'nin $(t_0, t_1)$ içinde bir sıfırı olduğunu varsayalım ve $s$, $t_0 + \delta/2$'den sonraki en küçük sıfır olsun. $d$'nin sıfır kümesi kapalı olduğundan böyle bir $s$ vardır. O zaman $(t_0, s)$ üzerinde $d > 0$ ve $d(s) = 0$ olur, bu yüzden $d'(s) = \lim_{h \to 0^+} (d(s) - d(s - h))/h \le 0$ olur. Bu, $d'(s) > 0$ ile çelişir.
:::

Eşitsizlikler kesin olduğu için ispat bir Lipschitz koşulu gerektirmez. Altta bir alt çit ve üstte bir üst çit ile sınırlanan bölgeye [huni]{.idx} denir: bölgeye giren bir çözüm onun içinde kalır. Altta bir üst çit ve üstte bir alt çit ile sınırlanan bölgeye [ters huni]{.idx} denir: çözümler bu bölgeyi iki çitten de terk eder. Bu adlar Hubbard ve West'in kitabındandır [@hubbard1991].

## Süregelen örnek

Çitleri @fig:foe-opening içindeki resmin denklemine uygulayalım:
$$ y' = y^2 - t . $$ {#eq:foe-running}
Bu denklemin $c$ eğimli izoklini $t = y^2 - c$ parabolüdür. Sıfır eğimli eğri olan $t = y^2$ iki yarıdan oluşur: $y = \sqrt{t}$ ve $y = -\sqrt{t}$. Bunların arasında $f < 0$ olur ve çözümler alçalır. Dışlarında $f > 0$ olur ve çözümler yükselir.

::: example ex:foe-funnel (Alt yarı boyunca bir huni)
$t > \tfrac54$ için $\alpha(t) = -\sqrt{t}$ ve $\beta(t) = -\sqrt{t - 1}$ olsun. O zaman $\alpha < \beta$ olur ve şu eşitsizlikler geçerlidir:
$$ \alpha'(t) = -\frac{1}{2\sqrt{t}} < 0 = f(t, \alpha(t)) , \qquad \beta'(t) = -\frac{1}{2\sqrt{t - 1}} > -1 = f(t, \beta(t)) , $$
Burada son eşitsizlik $\sqrt{t - 1} > \tfrac12$ eşitsizliğidir. Yani $\alpha$ bir alt çit, $\beta$ bir üst çittir. @prop:foe-fences gereğince, bir $t_0 > \tfrac54$ için $\alpha(t_0) \le y(t_0) \le \beta(t_0)$ olan bir çözüm, var olduğu bütün sonraki $t$ değerlerinde bunların arasında kalır. Huninin genişliği şudur:
$$ \sqrt{t} - \sqrt{t - 1} = \frac{1}{\sqrt{t} + \sqrt{t - 1}} \to 0 , $$
Bu yüzden hunideki her çözüm $y(t) + \sqrt{t} \to 0$ koşulunu sağlar. @fig:foe-opening içindeki resimde $y(0) = -2, -1, 0, \tfrac12$ olan çözümlerin hepsi bu huniye girer.
:::

::: example ex:foe-antifunnel (Üst yarı boyunca bir ters huni)
$t \ge 0$ için $\alpha(t) = \sqrt{t}$ ve $\beta(t) = \sqrt{t + 1}$ olsun. Şimdi $t > 0$ için $\alpha'(t) = 1/(2\sqrt{t}) > 0 = f(t, \alpha(t))$ ve $\beta'(t) = 1/(2\sqrt{t + 1}) < 1 = f(t, \beta(t))$ olur. Yani $\alpha$ altta bir üst çit, $\beta$ üstte bir alt çittir ve aralarındaki bölge bir ters hunidir. Bu bölgede her $t \ge 0$ için kalan tek bir çözüm olduğunu gösterelim.

Teklik. $y_1 > y_2$, bölgede kalan iki çözüm olsun ve $d = y_1 - y_2 > 0$ olsun. O zaman $t \ge 1$ için $d' = y_1^2 - y_2^2 = (y_1 + y_2) d \ge 2 \sqrt{t} \, d \ge 2d$ olur, dolayısıyla $d(t) \ge d(1) e^{2(t - 1)}$ sınırsız büyür. Ama $d(t) \le \beta(t) - \alpha(t) \to 0$ olur. Bu bir çelişkidir.

Varlık. $A$, çözümü ters huniyi $\alpha$ üzerinden terk eden $y_0 \in [0, 1]$ değerlerinin kümesi, $B$ ise çözümü $\beta$ üzerinden terk edenlerin kümesi olsun. Terk eden bir çözüm çiti sıfırdan farklı bir eğim farkıyla keser, bu yüzden yakındaki bir çözüm de aynı çitten çıkar. Çözümün $y_0$'a sürekli bağlılığıyla birlikte (@thm:cmap-dependence, $f$'nin Lipschitz olduğu sınırlı bir bölgede uygulanır) bu, $A$ ve $B$'nin $[0, 1]$ içinde açık olduğunu gösterir. Bu kümeler ayrıktır, $0 \in A$ ve $1 \in B$ olur. $[0, 1]$ aralığı bağlantılıdır, bu yüzden bir $y_0$ iki kümenin hiçbirinde değildir ve onun çözümü ters hunide kalır.
:::

Bir program bu değeri ikiye bölme yöntemiyle bulur: $y_0 = 0.7290$, @fig:foe-opening içindeki vurgulu eğrinin başlangıcıdır. Bunun üstündeki çözümler $\beta$ üzerinden çıkar ve Bölüm 3, bunların sonlu zamanda sonsuza ıraksadığını gösterir. @sec:foe-substitutions kısmında kesin değer $y_0 = -\mathrm{Ai}'(0)/\mathrm{Ai}(0)$ olarak bulunur. Burada $\mathrm{Ai}$ Airy fonksiyonudur.

::: pitfall pit:foe-antifunnel-numerics (Bir program ters huniyi izleyemez)
@eq:foe-running denkleminin $y(0) = 0.7290$ ile başlayan sayısal çözümü bir süre parabolün üst yarısını izler, sonra ondan ayrılır. Yuvarlama hatası başlangıç değerinde küçük bir değişikliktir ve ters hunide çözümler $e^{\frac43 t^{3/2}}$ gibi birbirinden uzaklaşır. @fig:foe-opening içindeki vurgulu eğrinin $t = 4.6$ noktasında bitmesinin nedeni budur. Huni bunun tersidir: hataları unutur ve bir program onu her zaman için izler.
:::

::: check chk:foe-isoclines
1. $y' = y - t$ denkleminin izoklinlerini tarif edin ve doğru olan çözümü bulun.
2. $y = t^2$ eğrisinin $(0, \infty)$ üzerinde $y' = y - t^2$ denkleminin bir üst çiti olduğunu gösterin ve $y = at^2 + bt + c$ biçiminde bir çözüm bulun.
3. $y' = y^2 - t$ denkleminin sıfır eğimli eğrisinin hangi yanında çözümler azalandır?
:::
