---
title: Aksiyomlardan eksenler
source: content/S16-euclidean-geometry/12-coordinate-proofs/01-cop-axes.md
source_hash: "a7094434"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S8 ve S10'da koordinatlarla kareli kâğıt üzerinde tanıştınız; ızgara hazır verilmişti. Bölüm 7'de koordinatları uzaklık formülü için kullandık. Orada önceki ciltlerden iki bilgiyi hazır aldık: yatay bir doğru üzerinde uzaklık, $x$ koordinatlarının farkıdır ve yatay doğrular düşey doğrulara diktir. Bu kısım eksenleri aksiyomlarımızdan kurar ve bu bilgileri ispatlar. Bundan sonra koordinatlarla yapılan her ispat, Bölüm 1'den 3'e kadar olan aksiyomlara dayanır.

## Bir noktanın koordinatları

::: definition def:cop-axes (Eksenler ve koordinatlar)
Bir doğru seçin ve ona $x$ ekseni deyin. Bu doğru üzerinde bir $O$ noktası seçin ve $y$ ekseni, $O$ noktasından geçen ve $x$ eksenine dik olan doğru olsun (@thm:prf-perpendicular-unique). Her eksen üzerinde, cetvel aksiyomundaki gibi (@def:prf-axiom-ruler), gerçek sayılarla bir eşleme seçin; 0 sayısı $O$ noktasında olsun.

$P$ bir nokta olsun. $X$, $P$ noktasından $x$ eksenine inen dikmenin ayağı olsun (@thm:pll-perpendicular-exists); $P$ noktası $x$ ekseni üzerindeyse $X = P$ olsun. $Y$ de $P$ noktasından $y$ eksenine inen dikmenin ayağı olsun ve aynı biçimde tanımlansın. $X$ noktasının $x$ ekseni üzerindeki sayısı $P$ noktasının $x$ koordinatıdır, $Y$ noktasının $y$ ekseni üzerindeki sayısı ise $y$ koordinatıdır. $P = (x, y)$ yazarız (@fig:cop-axes).

$x$ eksenine dik olan bir doğru düşeydir, $y$ eksenine dik olan bir doğru yataydır.
:::

::: figure fig:cop-axes {fig=s16-cop-axes width=0.45}
$P$ noktasının koordinatları. $P$ noktasından eksenlere inen dikmelerin ayakları $X$ ve $Y$'dir. $X$ noktasının $x$ ekseni üzerindeki sayısı $x$, $Y$ noktasının $y$ ekseni üzerindeki sayısı $y$'dir.
:::

@fig:cop-axes tanımı gösterir. $y$ ekseninin kendisi düşey, $x$ ekseni yataydır. Her noktanın her eksen üzerinde tek bir ayağı vardır, bu yüzden her noktanın koordinatları tek bir sıralı ikilidir. Sonraki iki sonuç, her sıralı ikilinin tek bir noktaya ait olduğunu gösterir.

::: lemma lem:cop-vertical (Düşey ve yatay doğrular)
$a$ bir sayı olsun ve $X_a$, $x$ ekseninin $a$ sayısına karşılık gelen noktası olsun. $x$ koordinatı $a$ olan noktalar, $X_a$ noktasından geçen $v_a$ düşey doğrusunun noktalarıdır; başka nokta yoktur. Aynı biçimde, $y$ koordinatı $b$ olan noktalar, $y$ ekseninin $b$ sayısına karşılık gelen $Y_b$ noktasından geçen $h_b$ yatay doğrusunun noktalarıdır; başka nokta yoktur.
:::

::: proof
$P$, $v_a$ üzerinde bir nokta olsun. $P = X_a$ ise $P$ noktasının $x$ eksenindeki ayağı $X_a$'dır. $P \ne X_a$ ise $P X_a$ doğrusu $v_a$'dır; bu doğru $x$ eksenine diktir, bu yüzden $P$ noktasının ayağı yine $X_a$'dır. Her iki durumda da $P$ noktasının $x$ koordinatı $a$'dır.

Tersine, $P$ noktasının $x$ koordinatı $a$ olsun, yani ayağı $X_a$ olsun. Ya $P = X_a$'dır ve bu nokta $v_a$ üzerindedir, ya da $P X_a$ doğrusu $X_a$ noktasında $x$ eksenine diktir. Böyle bir doğru yalnızca bir tanedir (@thm:prf-perpendicular-unique), bu yüzden o doğru $v_a$'dır ve $P$, $v_a$ üzerindedir. $h_b$ için ispat aynıdır.
:::

::: theorem thm:cop-coordinates (Her çift bir noktaya aittir)
Herhangi $a$ ve $b$ sayıları için koordinatları $(a, b)$ olan tek bir nokta vardır. Bu nokta, $v_a$ düşey doğrusu ile $h_b$ yatay doğrusunun ortak noktasıdır ve bu iki doğru birbirine diktir.
:::

::: proof
$v_a$ doğrusu ve $y$ ekseni, ikisi de $x$ eksenine diktir. Bu yüzden ya $v_a$ doğrusu $y$ eksenidir ($a = 0$ iken), ya da iki doğru paraleldir (@cor:pll-corresponding-parallel). $h_b$ doğrusu $y$ eksenine diktir. Birinci durumda $h_b$, tanımı gereği $v_a$ doğrusuna diktir. İkinci durumda $h_b$, $v_a$ doğrusunu keser ve ona diktir; bu, paralellik aksiyomunu kullanan @cor:pll-perp-to-parallel sonucundan çıkar. İki doğru farklıdır, bu yüzden tek bir $P$ noktasında kesişirler (@thm:prf-lines-meet-once). @lem:cop-vertical gereği $P$ noktasının koordinatları $(a, b)$'dir ve bu koordinatlara sahip her nokta iki doğru üzerinde de bulunur, yani $P$ noktasıdır.
:::

Böylece koordinatlar, düzlemin noktalarını sıralı ikililerle eşler: her nokta tek bir sıralı ikiliyle, her sıralı ikili tek bir noktayla eşlenir. Teorem, Bölüm 7'nin hazır aldığı ikinci bilgiyi de verir: her yatay doğru her düşey doğruya diktir.

## Uzaklıklar

::: proposition prop:cop-level-distance (Yatay bir doğru boyunca uzaklık)
$P = (x_1, b)$ ve $Q = (x_2, b)$ aynı yatay doğru üzerindeyse $PQ = |x_2 - x_1|$ olur. $P = (a, y_1)$ ve $Q = (a, y_2)$ aynı düşey doğru üzerindeyse $PQ = |y_2 - y_1|$ olur.
:::

::: proof
Yatay durumu ve $x_1 \ne x_2$ olmasını alın; $x_1 = x_2$ ise $P = Q$ olur ve iki taraf da 0'dır. $X_1$ ve $X_2$, $P$ ve $Q$ noktalarının $x$ eksenindeki ayakları olsun. $b = 0$ ise $P = X_1$ ve $Q = X_2$ olur ve cetvel aksiyomu $PQ = |x_2 - x_1|$ sonucunu verir.

$b \ne 0$ olsun. $P X_1$ ve $Q X_2$ doğruları farklı düşey doğrulardır, bu yüzden paraleldirler (@cor:pll-corresponding-parallel). $PQ$ doğrusu $h_b$'dir ve $x$ ekseni $h_0$'dır. İkisi de $y$ eksenine diktir ve farklıdırlar, bu yüzden bunlar da paraleldir. Böylece $X_1 X_2 Q P$ dörtgeninin karşılıklı kenar çiftlerinin ikisi de paraleldir ve dörtgen bir paralelkenardır. Karşılıklı kenarları eşittir (@thm:pgm-properties), bu yüzden cetvel aksiyomuna göre $PQ = X_1 X_2 = |x_2 - x_1|$ olur. Düşey durum aynıdır.
:::

Bölüm 7'deki uzaklık formülünün ispatı (@cor:pyt-distance) yalnızca @prop:cop-level-distance önermesini, yatay ve düşey doğrular arasındaki dik açıyı ve Pisagor bağıntısını kullandı. Bu üçü de artık aksiyomlara dayanır. Bu yüzden $P = (x_1, y_1)$ ve $Q = (x_2, y_2)$ noktaları için
$$ PQ^2 = (x_2 - x_1)^2 + (y_2 - y_1)^2 . $$ {#eq:cop-distance}
Formülü bu kareli hâliyle kullanırız, çünkü bu biçimde karekök yoktur.

## İki nokta arasındaki noktalar

::: proposition prop:cop-section (Bir doğru parçası üzerinde verilen bir kesre karşılık gelen nokta)
$A = (x_1, y_1)$ ve $B = (x_2, y_2)$ farklı noktalar olsun ve $0 < t < 1$ olsun.
$$ P = \bigl( x_1 + t(x_2 - x_1),\ y_1 + t(y_2 - y_1) \bigr) $$
noktası $AB$ doğru parçası üzerindedir ve $AP = t \cdot AB$, $PB = (1 - t) \cdot AB$ olur. $AB$ doğru parçasının $AP = t \cdot AB$ olan tek noktası budur.
:::

::: proof
$d^2 = (x_2 - x_1)^2 + (y_2 - y_1)^2$ yazın; @eq:cop-distance gereği $AB = d$ olur. Aynı formül şunu verir:
$$ AP^2 = t^2 (x_2 - x_1)^2 + t^2 (y_2 - y_1)^2 = t^2 d^2 , \qquad PB^2 = (1 - t)^2 d^2 , $$
dolayısıyla $t$ ve $1 - t$ pozitif olduğundan $AP = t d$ ve $PB = (1 - t) d$ olur. O zaman $AP + PB = d = AB$ olur.

$A$, $P$ ve $B$ aynı doğru üzerinde olmasaydı bir üçgen oluştururlardı ve üçgen eşitsizliği (@thm:iso-triangle-inequality) $AP + PB > AB$ sonucunu verirdi. Demek ki doğrusaldırlar. $AP > 0$ ve $PB > 0$ olduğundan üç farklı noktadır. Arasında olma tanımı gereği (@def:prf-between) $P$, $A$ ile $B$ arasındadır. $AB$ ışını üzerinde $A$ noktasından $t d$ uzaklıkta yalnızca bir nokta vardır (@def:prf-axiom-ruler), bu yüzden doğru parçasının bu özellikteki tek noktası $P$'dir.
:::

$AB$ doğru parçasının bir $P$ noktası, $m, n > 0$ olmak üzere $AP : PB = m : n$ ise onu $m : n$ oranında böler. O zaman $AP = \frac{m}{m + n} AB$ olur, yani $t = \frac{m}{m + n}$ ve $x_1 + t(x_2 - x_1) = \frac{n x_1 + m x_2}{m + n}$ eder. Bu, **bölen nokta formülü**nü verir: $AB$ doğru parçasını $m : n$ oranında bölen nokta şudur:
$$ P = \left( \frac{n x_1 + m x_2}{m + n},\ \frac{n y_1 + m y_2}{m + n} \right) . $$ {#eq:cop-section}
@fig:cop-section içindeki sıraya dikkat edin: $A$ noktasının yanındaki parçaya ait olan $m$ sayısı, $B$ noktasının koordinatlarını çarpar. $m$ küçüldükçe nokta $A$ noktasına yaklaşır, bu yüzden $A$ noktası daha büyük olan $n$ ağırlığını almalıdır.

::: corollary cor:cop-midpoint (Orta nokta formülü)
$(x_1, y_1)$ noktasından $(x_2, y_2)$ noktasına giden doğru parçasının orta noktası $\left( \frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2} \right)$ noktasıdır.
:::

::: proof
Orta nokta doğru parçasını $1 : 1$ oranında böler. @eq:cop-section formülünde $m = n = 1$ alın.
:::

::: figure fig:cop-section {fig=s16-cop-section width=0.55}
$P$ noktası $AB$ doğru parçasını $m : n = 1 : 2$ oranında böler. $x$ koordinatı, $x$ ekseni üzerinde $x_1$'den $x_2$'ye giden aralığı aynı oranda böler.
:::

::: example ex:cop-section-numbers (Yolun üçte birindeki nokta)
@fig:cop-section içindeki gibi $A = (1, 1)$ ve $B = (7, 4)$ olsun. $AP : PB = 1 : 2$ olan $P$ noktası şudur:
$$ P = \left( \frac{2 \cdot 1 + 1 \cdot 7}{3},\ \frac{2 \cdot 1 + 1 \cdot 4}{3} \right) = (3, 2) . $$
@eq:cop-distance ile kontrol edin: $AP^2 = 4 + 1 = 5$ ve $PB^2 = 16 + 4 = 20$, bu yüzden $PB = 2 \sqrt5 = 2\,AP$ olur. $AB$ doğru parçasının orta noktası $(4, 2.5)$ noktasıdır.
:::

$t > 1$ ya da $t < 0$ için aynı formül, $AB$ doğrusunun doğru parçasının dışında kalan noktalarını verir (@exr:cop-outside). Örneğin $t = 2$, $B$ noktasının $AC$ doğru parçasının orta noktası olduğu $C$ noktasını verir.

::: check chk:cop-axes
1. $(-3, 5)$ noktasından $(7, -1)$ noktasına giden doğru parçasının orta noktasını bulun.
2. $(0, 0)$ noktasından $(9, 6)$ noktasına giden doğru parçasını $2 : 1$ oranında bölen noktayı bulun.
3. @def:cop-axes tanımındaki $X$ ve $Y$ ayaklarını hangi teorem verir ve @thm:cop-coordinates teoreminin ispatı paralellik aksiyomunu nerede kullanır?
:::
