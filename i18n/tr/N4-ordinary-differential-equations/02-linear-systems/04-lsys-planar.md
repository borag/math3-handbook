---
title: Düzlemde doğrusal sistemler
source: content/N4-ordinary-differential-equations/02-linear-systems/04-lsys-planar.md
source_hash: "cd78113e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemdeki bir sistem için, yani gerçek bir $2 \times 2$ $A$ matrisiyle verilen $\mathbf{x}' = A\mathbf{x}$ için, bütün çözümleri tek bir resimde çizebiliriz. Her $\mathbf{x}(t)$ çözümü düzlemde bir eğri çizer. Bu eğri çözümün yörüngesidir ve eğri üzerindeki bir ok zamanın yönünü gösterir. Sistemin **faz portresi** (phase portrait), bütün yörüngelerin davranışını gösteren seçilmiş yörüngelerle birlikte düzlemdir. A1 böyle dört portre çizdi (@fig:phase-gallery). Bu kısım onlara ad verir, A1'in dışarıda bıraktığı durumları ekler ve hangi resmi elde edeceğimizi iz ile determinantın belirlediğini ispatlar.

Yörüngeler kesişmez. İki yörünge bir $\mathbf{p}$ noktasında buluşsaydı, yani $\mathbf{x}(t_1) = \mathbf{y}(t_2) = \mathbf{p}$ olsaydı, $t \mapsto \mathbf{y}(t + t_2 - t_1)$ fonksiyonu $t_1$ anında $\mathbf{p}$ değerini alan bir çözüm olurdu ve @thm:lsys-exp-solution gereğince $\mathbf{x}$'e eşit olurdu. Yani iki yörünge aynı eğridir. Orijin her zaman bir denge noktasıdır ve $\det A \ne 0$ ise tek denge noktasıdır.

## Dört tür

$\lambda_1$ ve $\lambda_2$, $A$'nın özdeğerleri olsun ve $\det A = \lambda_1 \lambda_2 \ne 0$ varsayalım.

::: definition def:lsys-saddle (Eyer)
Özdeğerler gerçek ve $\lambda_1 < 0 < \lambda_2$ ise, $\mathbf{x}' = A\mathbf{x}$ sisteminin $\mathbf{0}$ denge noktası bir **eyer**dir (saddle).
:::

::: lean def:lsys-saddle
:::

Bir eyer için $\mathbf{v}_1$ ve $\mathbf{v}_2$ özvektörler olsun. $\mathbf{v}_1$ doğrusu üzerindeki çözümler $\mathbf{0}$'a gider, $\mathbf{v}_2$ doğrusu üzerindekiler ondan uzaklaşır. $\mathbf{x} = y_1 \mathbf{v}_1 + y_2 \mathbf{v}_2$ koordinatlarında çözümler $y_1 = c_1 e^{\lambda_1 t}$ ve $y_2 = c_2 e^{\lambda_2 t}$ olur. Bu yüzden $|y_1|^{\lambda_2} |y_2|^{-\lambda_1} = |c_1|^{\lambda_2} |c_2|^{-\lambda_1}$ her çözüm boyunca sabittir. İki doğrunun dışındaki yörüngeler hiperbole benzeyen eğrilerdir: $\mathbf{v}_1$ doğrusu boyunca gelir, $\mathbf{v}_2$ doğrusu boyunca ayrılırlar. @fig:lsys-saddle bunları gösteriyor.

::: figure fig:lsys-saddle {fig=n4-lsys-saddle width=0.55}
$A = \begin{bmatrix} 1 & 1 \\ 4 & 1 \end{bmatrix}$ ve özdeğerleri $3$ ile $-1$ olan $\mathbf{x}' = A\mathbf{x}$ eyerinin faz portresi. Özdoğrular (vurgulu), $(1, 2)$ boyunca dosdoğru dışarı giden ve $(1, -2)$ boyunca dosdoğru içeri gelen çözümleri taşır. Diğer bütün yörüngeler kararlı doğrunun yakınından gelir ve kararsız doğrunun yakınından ayrılır.
:::

::: definition def:lsys-node (Düğüm)
Özdeğerler gerçek ve aynı işaretliyse $\mathbf{0}$ denge noktası bir **düğüm**dür (node). İkisi de negatifse kararlı düğüm, ikisi de pozitifse kararsız düğümdür. $\lambda_1 = \lambda_2$ olan bir düğüm, $A = \lambda_1 I$ ise [yıldız düğüm]{.idx}, değilse [dejenere düğüm]{.idx} olur.
:::

::: lean def:lsys-node
:::

$\lambda_1 < \lambda_2 < 0$ olan ve özvektörleri $\mathbf{v}_1$ ile $\mathbf{v}_2$ olan kararlı bir düğüm alın. $c_1 e^{\lambda_1 t}\mathbf{v}_1 + c_2 e^{\lambda_2 t}\mathbf{v}_2$ çözümünde iki terim de sönümlenir ve birincisi daha hızlı sönümlenir. $c_2 \ne 0$ ise şunu buluruz:
$$ \frac{\mathbf{x}(t)}{e^{\lambda_2 t}} = c_1 e^{(\lambda_1 - \lambda_2)t}\mathbf{v}_1 + c_2 \mathbf{v}_2 \to c_2 \mathbf{v}_2 , $$
yani çözüm $\mathbf{0}$'a, daha yavaş sönümlenmenin özvektörü olan $\mathbf{v}_2$ doğrusuna teğet olarak girer. Yalnızca $\mathbf{v}_1$ doğrusu üzerindeki iki çözüm $\mathbf{v}_1$ boyunca gelir. Yıldız düğümde bütün çözümler $e^{\lambda t}\mathbf{x}_0$ biçimindedir ve yörüngeler ışındır. Dejenere düğüm için @ex:lsys-double ve @fig:lsys-jordan-shear, çözümlerin döndüğünü ve tek özdoğru boyunca girdiğini gösterir. @fig:lsys-nodes üç türü gösteriyor.

::: figure fig:lsys-nodes {fig=n4-lsys-nodes width=1}
Üç kararlı düğüm. (a) Özdeğerleri $-1$ ve $-3$ olan $A = \begin{bmatrix} -2 & 1 \\ 1 & -2 \end{bmatrix}$: yörüngeler yavaş özdoğru $(1, 1)$'e teğet olarak girer. (b) Yıldız düğüm $A = -I$: yörüngeler ışındır. (c) Dejenere düğüm $A = \begin{bmatrix} -1 & 1 \\ 0 & -1 \end{bmatrix}$: tek özdoğru vardır ve yörüngeler dönerek onun boyunca girer.
:::

::: definition def:lsys-focus (Odak)
Özdeğerler $b \ne 0$ ve $a \ne 0$ olmak üzere $a \pm ib$ ise $\mathbf{0}$ denge noktası bir **odak**tır (focus) ya da spiral noktadır. $a < 0$ ise kararlı, $a > 0$ ise kararsızdır.
:::

::: lean def:lsys-focus
:::

::: definition def:lsys-center (Merkez)
Özdeğerler $b \ne 0$ için $\pm ib$ ise $\mathbf{0}$ denge noktası bir **merkez**dir (center).
:::

::: lean def:lsys-center
:::

@prop:lsys-real-pair gereğince, $(\mathbf{u}, \mathbf{w})$ tabanının koordinatlarında her çözüm, $e^{at}$ ile $b$ açısal hızlı bir dönmenin çarpımıdır. Bu koordinatlarda bir odağın yörüngeleri $r = r_0 e^{-(a/b)\theta}$ logaritmik spiralleridir ve bir merkezin yörüngeleri çemberlerdir. Asıl koordinatlarda çemberler elipse dönüşür ve spiraller bozulur; @fig:lsys-spirals içindeki resim bunu gösterir. Bir spiral yine de $\mathbf{0}$'ın etrafında sonsuz kez dolanır ve bir elips yine kapalı bir yörüngedir: bir merkezin her çözümü $2\pi/b$ periyoduyla periyodiktir.

Dönme yönü doğrudan $A$'dan okunabilir. Kutupsal koordinatlarda bir çözümün açısı şu hızla değişir:
$$ \theta' = \frac{x_1 x_2' - x_2 x_1'}{x_1^2 + x_2^2} = \frac{a_{21} x_1^2 + (a_{22} - a_{11}) x_1 x_2 - a_{12} x_2^2}{x_1^2 + x_2^2} . $$
Paydaki kuadratik formun diskriminantı, bir sonraki alt başlığın gösterimiyle, $(a_{22} - a_{11})^2 + 4a_{12}a_{21} = T^2 - 4D$'dir ve bu, bir odak ile bir merkez için negatiftir. Yani formun, $\mathbf{0}$ çıkarılmış bütün düzlemde tek bir işareti vardır: $(1, 0)$ noktasındaki değeri olan $a_{21}$'in işareti. $a_{21} > 0$ ise dönme saat yönünün tersinedir, $a_{21} < 0$ ise saat yönündedir.

::: figure fig:lsys-spirals {fig=n4-lsys-spirals width=0.75}
(a) @ex:lsys-spiral-exp içindeki kararlı odak $A = \begin{bmatrix} -1 & -4 \\ 1 & -1 \end{bmatrix}$, özdeğerleri $-1 \pm 2i$. $a_{21} = 1 > 0$ olduğundan yörüngeler saat yönünün tersine dönerek $\mathbf{0}$'a girer. (b) Özdeğerleri $\pm 2i$ olan merkez $A = \begin{bmatrix} 0 & 1 \\ -4 & 0 \end{bmatrix}$. Yörüngeler, saat yönünde dolanılan $4x_1^2 + x_2^2 = \text{sabit}$ elipsleridir.
:::

## İz-determinant düzlemi

$A$'nın karakteristik polinomu, $T = \operatorname{tr} A$ ve $D = \det A$ ile, $x^2 - Tx + D$'dir. Kökleri şunlardır:
$$ \lambda_{1,2} = \frac{T}{2} \pm \sqrt{\frac{T^2}{4} - D} , $$ {#eq:lsys-eigen-td}
yani $T$ ve $D$ sayıları özdeğerleri ve dolayısıyla denge noktasının türünü belirler. Her $2 \times 2$ matrisin bir nokta olduğu, $(T, D)$ koordinatlı düzleme **iz-determinant düzlemi** (trace-determinant plane) denir.

::: theorem thm:lsys-classification (Düzlemsel sistemlerin sınıflandırılması)
$A$, $T = \operatorname{tr} A$ ve $D = \det A \ne 0$ olan gerçek bir $2 \times 2$ matris olsun. $\mathbf{x}' = A\mathbf{x}$ sisteminin $\mathbf{0}$ denge noktası şudur:

1. $D < 0$ ise bir eyer;
2. $0 < D < T^2/4$ ise bir düğüm, $D = T^2/4$ ise bir yıldız düğüm ya da bir dejenere düğüm;
3. $D > T^2/4$ ve $T \ne 0$ ise bir odak;
4. $D > 0$ ve $T = 0$ ise bir merkez.

2\. ve 3. maddelerde denge noktası $T < 0$ iken kararlı, $T > 0$ iken kararsızdır. Ancak ve ancak $T < 0$ ve $D > 0$ ise bütün çözümler $t \to \infty$ iken $\mathbf{0}$'a yakınsar.
:::

::: proof
Özdeğerlerin çarpımı $D$, toplamı $T$'dir. $T^2/4 - D \ge 0$ ise @eq:lsys-eigen-td gereğince özdeğerler gerçektir. O zaman $D < 0$ zıt işaret, yani eyer demektir. $D > 0$ ise aynı işaret, yani bir düğüm demektir ve işareti $T$'nin işaretidir. Özdeğerler ancak ve ancak $D = T^2/4$ ise eşittir. $T^2/4 - D < 0$ ise $D > 0$'dır ve özdeğerler $b \ne 0$ için $T/2 \pm ib$ olur: $T \ne 0$ ise odak, $T = 0$ ise merkez, $T < 0$ iken kararlı. Bu durumlar $D \ne 0$ olan bütün $(T, D)$ noktalarını kapsar. Son ifade @cor:dyn-trace-det sonucudur. Bu ifade yukarıdaki betimlemelerden de çıkar, çünkü çözümler kararlı düğümler ve odaklar için $\mathbf{0}$'a yakınsar, eyerler, kararsız türler ve merkezler için yakınsamaz.
:::

::: lean thm:lsys-classification
:::

@fig:lsys-trace-det sınıflandırmayı çiziyor. $D = 0$ doğrusu ve $D = T^2/4$ parabolü düzlemi bölgelere ayırır ve pozitif $D$ ekseni merkezleri taşır.

::: figure fig:lsys-trace-det {fig=n4-lsys-trace-det width=1}
İz-determinant düzlemi. $D = 0$ ekseninin altında eyerler bulunur. Üstünde, $D = T^2/4$ parabolü (vurgulu) düğümleri (dışarıda) odaklardan (içeride) ayırır ve $T = 0$, $D > 0$ yarı ekseni merkezleri taşır. Sol yarı kararlı, sağ yarı kararsızdır. Her bölgede küçük bir portre vardır.
:::

Düzlemin açık bölgelerindeki bir nokta, $A$'nın elemanları biraz değiştiğinde kendi bölgesinde kalır, çünkü $T$ ve $D$ elemanlara sürekli olarak bağlıdır. Yani eyerler, farklı özdeğerli düğümler ve odaklar küçük değişikliklerde türlerini korur. Merkez korumaz: $A$'daki küçük bir değişiklik $T \ne 0$ yapar ve kapalı yörüngeler spirallere açılır. Parabol üzerindeki yıldız ve dejenere düğümler de korumaz. Bölüm 10 bu noktaya geri döner, çünkü doğrusal olmayan bir sistemin bir denge noktası yakınında doğrusal kısmına ne zaman benzediğini bu nokta belirler.

## Dejenere durumlar

$D = 0$ ise $0$ bir özdeğerdir ve $A$'nın çekirdeği, denge noktalarından oluşan bir doğru ya da bütün düzlemdir. $A = 0$ ise her nokta bir denge noktasıdır. $A \ne 0$ ve $T \ne 0$ ise diğer özdeğer, $\mathbf{v}$ özvektörüyle birlikte $T$'dir ve çözümler, $\mathbf{p}$ çekirdekte olmak üzere, $\mathbf{x}(t) = \mathbf{p} + c e^{Tt}\mathbf{v}$ biçimindedir. $T < 0$ ise denge noktaları doğrusuna doğru, $T > 0$ ise ondan uzağa, paralel doğrular üzerinde ilerler. $A \ne 0$ ve $T = D = 0$ ise $A^2 = 0$ olur, çözümler $\mathbf{x}_0 + tA\mathbf{x}_0$ biçimindedir ve resim @fig:lsys-jordan-shear içindeki kaymadır.

## Programla sınıflandırma

Sınıflandırma birkaç karşılaştırmadan ibarettir. Aşağıdaki program türü ve bütün çözümlerin $\mathbf{0}$'a yakınsayıp yakınsamadığını döndürür. Doğrunun, parabolün ya da eksenin $\varepsilon$ toleransı içindeki değerleri, onun üzerinde sayar. Hesaplanan izler ve determinantlar yuvarlama hataları taşır ve kesin eşitlik testi neredeyse hiçbir zaman bir merkez bildirmez.

::: algorithm alg:lsys-classify (Düzlemsel bir sistemin türü)
1. $\Delta \gets T^2 - 4D$
2. $|D| \le \varepsilon$ ise: dejenere döndürün
3. $D < 0$ ise: eyer döndürün
4. $|T| \le \varepsilon$ ise: merkez döndürün
5. $|\Delta| \le \varepsilon$ ise: dejenere ya da yıldız düğüm döndürün, $T < 0$ ise kararlı
6. $\Delta > 0$ ise: düğüm döndürün, $T < 0$ ise kararlı
7. odak döndürün, $T < 0$ ise kararlı
:::

```go file=examples/N4/linear/linear.go region=classify
disc := tr*tr - 4*det
switch {
case math.Abs(det) <= eps:
    return Degenerate, false
case det < 0:
    return Saddle, false
case math.Abs(tr) <= eps:
    return Center, false
case math.Abs(disc) <= eps:
    return DegenerateNode, tr < 0
case disc > 0:
    return Node, tr < 0
default:
    return Focus, tr < 0
}
```

::: pitfall pit:lsys-portrait-not-graph
Bir faz portresi zamanı göstermez. Aynı spiral üzerindeki iki çözüm zaman bakımından birbirinden çok uzak olabilir ve bir yayın uzunluğu, çözümün o yay boyunca ilerlemesinin ne kadar sürdüğü hakkında bir şey söylemez. Zamanı görmek için, @fig:lsys-opening içindeki gibi, koordinatları $t$'ye karşı çizin.
:::

::: check chk:lsys-planar
1. $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ ve $A = \begin{bmatrix} -1 & 2 \\ -2 & -1 \end{bmatrix}$ için $\mathbf{x}' = A\mathbf{x}$ sistemini sınıflandırın.
2. $y'' + cy' + y = 0$ yayı hangi $c \ge 0$ değerleri için bir odak, bir düğüm ya da bir merkezdir?
3. Bir eyerin özdeğerleri $-1$ ve $2$'dir. Yörüngeler $\mathbf{0}$'ın komşuluğunu hangi özdoğru boyunca terk eder?
:::
