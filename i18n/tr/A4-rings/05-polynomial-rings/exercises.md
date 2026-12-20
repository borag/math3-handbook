---
title: Alıştırmalar
source: content/A4-rings/05-polynomial-rings/exercises.md
source_hash: "5fbeff70"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pring-degree-z6 {level=1}
$(\mathbb{Z}/6)[x]$ içinde çalışın.

1. $(2x + 1)(3x + 2)$ ve $(3x^2 + 1)(2x + 3)$ çarpımlarını hesaplayın ve her çarpımın derecesini çarpanların derecelerinin toplamıyla karşılaştırın.
2. $fg = 0$ olacak şekilde derecesi $1$ olan iki polinom $f$ ve $g$ bulun.
3. @prop:pring-degree önermesinin hangi maddesi burada geçersizdir ve neden?
:::

::: exercise exr:pring-divide-monic {level=1}
1. $\mathbb{Z}[x]$ içinde $x^5 - 3x^3 + 2x + 7$ polinomunu $x^2 + 2x - 1$ polinomuna bölün ve cevabı çarpıp açarak kontrol edin.
2. $(\mathbb{Z}/5)[x]$ içinde $x^4 + 1$ polinomunu $x^2 + 2$ polinomuna bölün. Kalan, $x^4 + 1$ polinomu hakkında $\mathbb{F}_5$ üzerinde size ne söylüyor?
:::

::: exercise exr:pring-content-compute {level=1}
1. $\mathbb{Z}[x]$ içinde $18x^4 - 12x^2 + 30$, $-14x^3 + 21x - 35$ ve $20x^3 - 30x^2 + 45x$ polinomlarının içeriğini ve ilkel kısmını, @sec:pring-content kısmındaki işaret kuralıyla bulun.
2. $\tfrac34 x^2 - \tfrac12 x + \tfrac56$ polinomunu, $c \in \mathbb{Q}$ ve $f_1$ polinomu $\mathbb{Z}[x]$ içinde ilkel olmak üzere, $c f_1$ biçiminde yazın.
:::

::: exercise exr:pring-rational-roots-find {level=1}
@alg:pring-rational-roots algoritmasını kullanarak $2x^4 - x^3 - 8x^2 + x + 6$ ve $3x^3 - x^2 + 3x - 1$ polinomlarının bütün rasyonel köklerini bulun. Sonra iki polinomu da $\mathbb{Z}[x]$ içindeki indirgenemez elemanların çarpımı olarak yazın.
:::

::: exercise exr:pring-units-z4 {level=2}
$(\mathbb{Z}/4)[x]$ içinde çalışın.

1. $1 + 2x$ polinomunun tersinir olduğunu gösterin ve tersini bulun.
2. $a_0 \in \{1, 3\}$ ve $a_1, a_2 \in \{0, 2\}$ olan her $a_0 + a_1 x + a_2 x^2$ polinomunun tersinir olduğunu gösterin. Bu, derecesi en çok $2$ olan kaç tersinir polinom verir?
3. Bunun @prop:pring-units ile çelişmediğini açıklayın.
:::

::: exercise exr:pring-roots-z15 {level=2}
1. $\mathbb{Z}/15$ içinde $x^2 - 1$ polinomunun bütün köklerini bulun ve $x^2 - 1$ polinomunu derecesi $1$ olan iki monik çarpanın çarpımı olarak iki farklı biçimde yazın.
2. Dört kökü, $x^2 - 1$ polinomunun $3$ modülündeki ve $5$ modülündeki kökleriyle açıklayın.
3. @thm:pring-roots teoreminin hangi varsayımı $\mathbb{Z}/15$ için sağlanmaz?
:::

::: exercise exr:pring-content-product {level=2}
1. $f = 4x^2 + 6x + 2$ ve $g = 9x + 6$ olsun. $fg$ çarpımını hesaplayın ve $\operatorname{cont}(fg) = \operatorname{cont}(f) \operatorname{cont}(g)$ eşitliğini kontrol edin.
2. $R$ bir UFD olsun. $fg$ ilkel ise $f$ ve $g$ polinomlarının ilkel olduğunu gösterin.
3. $f$ ilkel ve $g$ monik ise $fg$ polinomunun ilkel olduğunu Gauss lemması kullanmadan gösterin. İpucu: baş katsayıya ve verilen bir asalın bölmediği ilk $f$ katsayısına bakın.
:::

::: exercise exr:pring-x4-plus-1 {level=2}
$x^4 + 1$ polinomunun $\mathbb{Z}[x]$ içinde ve $\mathbb{Q}[x]$ içinde indirgenemez olduğunu gösterin.

1. Rasyonel kökünün olmadığını gösterin.
2. $\mathbb{Q}$ üzerinde iki ikinci dereceden polinoma çarpanlara ayırmayı, $a, b, c, d$ tam sayılar olmak üzere $(x^2 + ax + b)(x^2 + cx + d)$ biçimindeki bir çarpanlara ayırmaya indirmek için @prop:pring-irreducible-over-fraction-field önermesini kullanın.
3. Katsayıları karşılaştırın ve denklemleri sağlayan tam sayıların olmadığını gösterin.
:::

::: exercise exr:pring-two-x {level=2}
1. $\mathbb{Z}[x]$ içindeki $(2, x)$ idealinin, sabit terimi çift olan polinomların kümesi olduğunu gösterin.
2. $(2, x)$ idealinin esas olmadığını gösterin. İpucu: bir üreteç $2$'yi bölerdi, yani bir sabit olurdu.
3. $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$ olduğunu gösterin; böylece $(2, x)$ maksimaldir.
:::

::: exercise exr:pring-evaluation-kernel {level=2}
Her homomorfizmanın çekirdeğini bulun ve cevabınızı monik bir polinoma bölmeyle ispatlayın.

1. $\mathbb{Z}[x] \to \mathbb{Z}$, $f \mapsto f(3)$.
2. $\mathbb{Z}[x] \to \mathbb{Z}[i]$, $f \mapsto f(i)$.
3. $\mathbb{Q}[x] \to \mathbb{R}$, $f \mapsto f(\sqrt 2)$.

Bu üç görüntüden hangisi bir cisimdir?
:::

::: exercise exr:pring-gauss-proof {level=3}
@thm:pring-gauss-lemma teoremini $R = \mathbb{Z}$ için bölüm halkasını kullanmadan ispatlayın. $f = \sum a_i x^i$ ve $g = \sum b_j x^j$ ilkel olsun ve $p$ bir asal olsun. $p \nmid a_i$ olan en küçük indeks $i$, $p \nmid b_j$ olan en küçük indeks $j$ olsun. $p$ asalının, $fg$ çarpımındaki $x^{i + j}$ katsayısını bölmediğini gösterin. İspat $p$ asalının hangi özelliğini kullanıyor ve @sec:pring-gauss-lemma kısmındaki ispat aynı özelliği nerede kullanıyor?
:::

::: exercise exr:pring-ufd-proof {level=3}
1. @thm:pring-ufd teoreminin ispatını $R = \mathbb{Z}$ için yazın ve Gauss lemmasının kullanıldığı her yeri gösterin.
2. $F[x, y] = F[x][y]$ içinde $y^2 - x^3$ polinomunun indirgenemez olduğunu gösterin. İpucu: $F(x)$ içindeki bir $r$ kökü $F[x]$ içinde olurdu ve o zaman $2 \deg r = 3$ olurdu.
3. $x^3 y - x y^3$ polinomunu $\mathbb{Q}[x, y]$ içindeki indirgenemez elemanların çarpımı olarak yazın.
:::

::: exercise exr:pring-pid-field {level=3}
$R$ bir tamlık bölgesi olsun.

1. $R[x]/(x) \cong R$ olduğunu gösterin.
2. $R[x]$ bir PID ise $(x)$ idealinin maksimal olduğunu, dolayısıyla $R$ halkasının bir cisim olduğunu gösterin. @prop:ufd-pid-irreducible-maximal önermesini kullanın.
3. $R[x]$ halkasının ancak ve ancak $R$ bir cisim ise PID olduğu sonucunu çıkarın.
4. $a \in R$ sıfırdan farklı ve tersinir olmayan bir eleman olsun. $R[x]$ içinde esas olmayan bir ideal bulun.
:::

::: exercise exr:pring-nilpotent-units {level=3}
$R$ değişmeli bir halka olsun ve $R[x]$ içinde $f = a_0 + a_1 x + \dots + a_n x^n$ olsun.

1. $a$ nilpotent ise $1 + a$ elemanının $R$ içinde tersinir olduğunu gösterin. İpucu: $(1 + a)(1 - a + a^2 - \cdots)$.
2. $a_0$ tersinir ve $a_1, \dots, a_n$ nilpotent ise $f$ polinomunun $R[x]$ içinde tersinir olduğunu gösterin.
3. Tersine, $f$ tersinir olsun ve $fg = 1$ olsun. $a_0$ elemanının tersinir olduğunu gösterin. Sonra $m = \deg g$ olmak üzere, $a_n^{r + 1}$ ile $g$ içindeki $x^{m - r}$ katsayısının çarpımının $0$ olduğunu $r$ üzerinden tümevarımla gösterin. $a_n$ elemanının nilpotent olduğunu çıkarın ve $n$ üzerinden tümevarımla bitirin.
4. Sonucu @exr:pring-units-z4 ile karşılaştırarak kontrol edin.
:::

::: exercise exr:pring-gauss-art42 {level=4 source=gauss1801}
Gauss, *Disquisitiones Arithmeticae* kitabının 42. maddesinde şunu ispatlar. Rasyonel katsayılı iki monik polinomun çarpımı tam sayı katsayılıysa, ikisi de tam sayı katsayılıdır. Maddeyi bir çeviriden okuyun.

1. Gauss'un ifadesini @thm:pring-gauss-lemma teoreminden çıkarın.
2. @thm:pring-gauss-lemma teoremini $R = \mathbb{Z}$ için Gauss'un ifadesinden çıkarın.
3. Gauss'un ispatı paydalardaki asal kuvvetleriyle çalışır. Bunu @exr:pring-gauss-proof alıştırmasındaki ispatla karşılaştırın.
:::

::: exercise exr:pring-lagrange {level=4 source=gauss1801}
Gauss, *Disquisitiones Arithmeticae* kitabının 43. maddesinde, bir $p$ asalı modülünde $m$ dereceli bir denkliğin en çok $m$ kökü olduğunu ispatlar ve teoremi Lagrange'a atfeder.

1. Onun ispatını $R = \mathbb{F}_p$ için @thm:pring-roots teoreminin ispatıyla karşılaştırın.
2. Wilson teoremini ispatlamak için @eq:pring-fermat-product eşitliğini kullanın: $(p - 1)! \equiv -1 \pmod p$.
3. Sınırın $8$ modülünde ve $15$ modülünde geçersiz olduğunu gösterin ve ispatın hangi adımının bozulduğunu söyleyin.
:::

::: exercise exr:pring-content-compute-go {level=2 compute=true}
@alg:pring-content ve @alg:pring-rational-roots algoritmalarının `zpoly` paketini kullanın.

1. Derecesi en çok $6$ olan ve katsayıları $-20$ ile $20$ arasında olan 1000 rastgele polinom ikilisi alın. Her ikili için $\operatorname{cont}(fg) = \operatorname{cont}(f) \operatorname{cont}(g)$ eşitliğini kontrol edin.
2. Katsayıları $-N$ ile $N$ arasında olan derecesi $4$ olan rastgele bir polinomun ne sıklıkla ilkel olduğunu $N = 10$, $100$ ve $1000$ için sayın. Sayımları, beş rastgele tam sayının ortak asal çarpanı olmama olasılığına yakın olan $0.964$ ile karşılaştırın.
3. $\prod_{k=1}^{8} (kx - (k + 1))$ polinomunun bütün rasyonel köklerini bulun ve aramanın süresini ölçün.
:::

## Konuşalım

- Bir cisim üzerinde, bir çarpanlara ayırmadaki sabitler tersinir elemanlardır ve kimse onları saymaz. $\mathbb{Z}$ üzerinde ise sabitler çarpanlara ayırmanın parçasıdır. İçeriğin neden $\mathbb{Z}[x]$ içinde gerektiğini ama $\mathbb{Q}[x]$ içinde gerekmediğini bir arkadaşınızla tartışın.
- Gauss lemmasının ispatı bir çarpımı bir asal modülünde okur. $(R/(p))[x]$ halkasının bir tamlık bölgesi olmasının neden yeterli olduğunu ve ispatın asal olmayan bir sayı modülünde neden bozulduğunu bir arkadaşınıza açıklayın.
- $\mathbb{Z}[x]$ ve $F[x, y]$ halkalarında tek türlü çarpanlama vardır ama Bézout özdeşliği geçersizdir. F1 ispatlarından hangilerinin bu halkalarda hâlâ işlediğini ve hangilerinin Bézout özdeşliğine ihtiyaç duyduğunu konuşun.
- Küçük bir proje: $\mathbb{Z}$ üzerinde katsayıları $-3$ ile $3$ arasında olan ikinci ve üçüncü dereceden monik polinomları listeleyin ve onları rasyonel kök sayısına göre sıralayın.
