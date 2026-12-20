---
title: Çizilebilir uzunluklar
source: content/S16-euclidean-geometry/11-constructions/04-cns-lengths.md
source_hash: "7e89bf4a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İşaretsiz bir cetvel ölçme yapamaz. Uzunluklardan söz etmek için iki nokta $O$ ve $I$ ile başlarız ve aralarındaki uzaklığa 1 deriz. Bu $OI$ doğru parçası birimdir.

::: definition def:cns-constructible (Çizilebilir uzunluk)
Aralarındaki uzaklık 1 olan iki noktadan başlayan bir cetvel ve pergel çizimi, aralarındaki uzaklık $a$ olan iki nokta veriyorsa pozitif $a$ sayısı bir **çizilebilir uzunluk**tur.
:::

Örneğin 2 çizilebilir bir uzunluktur: birimi bir doğru boyunca iki kez kopyalayın. $\sqrt2$ de çizilebilir bir uzunluktur. Bu sayı kenarı 1 olan bir karenin köşegenidir ve kare dikmelerle çizilebilir. Bu kısımda aritmetiğin dört işlemiyle ve karekökle çok daha fazlasını buluruz.

## Toplamlar, farklar ve eşit parçalar

$a$ ve $b$ çizilebilir uzunluklar olsun. Uzunluğu $a$ olan bir doğru parçasını bir doğru üzerine, $X$ noktasından $Y$ noktasına kopyalayın. $b$ uzunluğunu $Y$ noktasından $YX$ ışınının zıt ışını üzerine, bir $Z$ noktasına kopyalayın. O zaman $Y$, $X$ ile $Z$ arasındadır ve $XZ = a + b$ olur. $a > b$ ise $b$ uzunluğunu bunun yerine $Y$ noktasından $YX$ ışını üzerine kopyalayın. O zaman $XZ = a - b$ olur. Demek ki çizilebilir uzunlukların toplamları ve farkları çizilebilirdir.

::: proposition prop:cns-divide (Bir doğru parçasını eşit parçalara bölmek)
$AB$ bir doğru parçası ve $n \ge 2$ bir doğal sayı olsun. $A$ noktasından, $AB$ doğrusu üzerinde olmayan bir ışın çizin ve bu ışın üzerinde $A A_1 = A_1 A_2 = \cdots = A_{n-1} A_n$ olacak şekilde $A_1, A_2, \ldots, A_n$ noktalarını işaretleyin. $A_1, \ldots, A_{n-1}$ noktalarının her birinden $A_n B$ doğrusuna paralel çizin ve bu paralellerin $AB$ ile kesiştiği noktalara $B_1, \ldots, B_{n-1}$ deyin. O zaman bu noktalar $AB$ doğru parçasını $n$ eşit parçaya böler (@fig:cns-divide).
:::

::: figure fig:cns-divide {fig=s16-cns-divide width=0.6}
$A$ noktasından çıkan bir ışın üzerinde beş eşit adım ve $A_5 B$ doğrusuna paraleller. Bunlar $AB$ doğru parçasını beş eşit parçaya böler.
:::

::: proof
Paraleller @prop:cns-parallel gereğince vardır. $1 \le k \le n - 1$ olacak şekilde bir $k$ seçin. @lem:smr-one-point gereğince $AB$ doğru parçasının $A B_k / AB = k / n$ olan bir $B_k$ noktası vardır. $A A_n B$ üçgeninde ayrıca $A A_k / A A_n = k / n$ olur. Bu yüzden temel orantı teoreminin karşıtına göre (@thm:smr-intercept-converse) $A_k B_k$ doğrusu $A_n B$ doğrusuna paraleldir. Paralellik aksiyomuna göre bu doğru, $A_k$ noktasından geçen ve bizim çizdiğimiz paraleldir. Demek ki bu paralel, $A B_k = \frac{k}{n} AB$ olan $B_k$ noktasında $AB$ ile kesişir. O zaman $B_0 = A$ ve $B_n = B$ olmak üzere her $B_{k-1} B_k$ parçasının uzunluğu $\frac1n AB$ olur.
:::

@fig:cns-divide içindeki paraleller ışın üzerinde eşit adımlar ayırır, bu yüzden @thm:pgm-equal-intercepts gereğince $AB$ üzerinde de eşit adımlar ayırır. Bu, temel orantı teoremi olmadan ikinci bir ispat verir.

## Çarpımlar ve bölümler

Temel orantı teoremi çarpar ve böler. Temel çiziminin kendi adı vardır.

::: proposition prop:cns-fourth (Dördüncü orantılı)
$a$, $b$ ve $c$ uzunluklar olsun. @fig:cns-arithmetic (a) içindeki gibi, bir $O$ noktasından aynı doğru üzerinde olmayan iki ışın çizin. Birinci ışın üzerinde $OA = a$ ve $OB = b$ olacak şekilde $A$ ve $B$ noktalarını işaretleyin. İkinci ışın üzerinde $OC = c$ olacak şekilde $C$ noktasını işaretleyin. $B$ noktasından $AC$ doğrusuna çizilen paralel, ikinci ışını bir $X$ noktasında keser ve
$$ OX = \frac{bc}{a} . $$
$OX$ uzunluğu, $a : b = c : OX$ olduğu için $a$, $b$ ve $c$ uzunluklarının **dördüncü orantılı**sıdır.
:::

::: figure fig:cns-arithmetic {fig=s16-cns-arithmetic width=0.85}
(a) $B$ noktasından $AC$ doğrusuna çizilen paralel $OX = bc / a$ uzunluğunu ayırır. (b) Çapı $a + 1$ olan bir yarım çember üzerinde, $H$ noktasındaki dikmenin uzunluğu $\sqrt a$ olur.
:::

::: proof
$b = a$ ise $B = A$ ve $X = C$ olur, yani $OX = c = bc / a$. $b > a$ ise $OBX$ üçgeninde $A$ noktası $OB$ kenarı üzerindedir, $C$ noktası $OX$ kenarı üzerindedir ve $AC$ doğrusu $BX$ doğrusuna paraleldir (@fig:cns-arithmetic (a)). @thm:smr-intercept gereğince $OA / OB = OC / OX$ olur, yani $a / b = c / OX$ ve $OX = bc / a$. $b < a$ ise aynı teorem $OAC$ üçgeninde, $BX$ paraleliyle birlikte, $OB / OA = OX / OC$ verir ve yine $OX = bc / a$ olur.
:::

$a = 1$ alındığında çizim $bc$ çarpımını verir. $c = 1$ alındığında $b / a$ bölümünü verir. Demek ki çizilebilir uzunlukların çarpımları ve bölümleri çizilebilirdir.

## Karekökler

::: proposition prop:cns-root (Bir uzunluğun karekökü)
$a$ bir uzunluk olsun. Bir doğru üzerinde, $H$ noktası $A$ ile $B$ arasında olacak şekilde, $AH = a$ ve $HB = 1$ olan $A$, $H$ ve $B$ noktalarını işaretleyin. Çapı $AB$ olan çemberi ve $AB$ doğrusuna $H$ noktasında dikmeyi çizin. Dikme çemberi bir $C$ noktasında keser ve
$$ HC = \sqrt a . $$
:::

::: proof
$AB$ doğru parçasının orta noktası @prop:cns-perp-bisector ile çizilir ve çemberin merkezidir. $H$ noktası $A$ ile $B$ arasındadır, bu yüzden @lem:cir-inside gereğince çemberin içindedir. Demek ki $H$ noktasındaki dikme, çemberin içindeki bir noktadan geçen bir doğrudur ve çemberi iki noktada keser (@prop:cir-line-distance). $C$ bu noktalardan biri olsun (@fig:cns-arithmetic (b)). @cor:cir-semicircle (a) gereğince $\angle ACB = 90^\circ$ olur ve $CH$, $ABC$ dik üçgeninin hipotenüse inen yüksekliğidir. @thm:pyt-altitude gereğince $HC^2 = AH \cdot HB = a \cdot 1 = a$ olur. Demek ki $HC = \sqrt a$.
:::

Aynı şekil $AH = a$ ve $HB = b$ ile $HC = \sqrt{ab}$ verir. Bu, $a$ ve $b$ uzunluklarının geometrik ortalamasıdır (@exr:cns-mean).

## İşlemlerin verdikleri

Dört önerme birlikte bu kısmın ana sonucunu verir.

::: theorem thm:cns-field (Çizilebilir uzunluklar)
1 sayısından başlayın ve sonlu bir sayı zinciri oluşturun. Zincirin her yeni sayısı, kendinden önceki iki sayının toplamı, farkı, çarpımı ya da bölümüdür; ya da kendinden önceki bir sayının kareköküdür. Zincirin her sayısı pozitifse, zincirin her sayısı çizilebilir bir uzunluktur.
:::

::: proof
Zincir boyunca sırayla ilerleyin. İlk sayı olan 1 birimdir. Sonraki her sayı, yukarıdaki çizimlerden biriyle, daha önce çizdiğimiz uzunluklardan oluşturulur. Bir toplam ya da fark doğru parçalarını kopyalamaktan, bir çarpım ya da bölüm @prop:cns-fourth ile, bir karekök de @prop:cns-root ile gelir. Böylece sonlu sayıda çizimden sonra zincirin her sayısı için bir doğru parçamız olur.
:::

Zincirin her sayısının pozitif olması koşulu gerçek bir sınır değildir. $1 - 2 + 5$ gibi bir zincir $(1 + 5) - 2$ biçiminde yeniden düzenlenebilir. Aynı biçimde her zincir, yalnızca pozitif sayılar kullanacak ve aynı pozitif sonucu verecek şekilde değiştirilebilir. Bu yüzden kısaca şöyle deriz: 1'den dört işlemle ve kareköklerle oluşturulan her pozitif sayı çizilebilir bir uzunluktur.

::: example ex:cns-golden (Altın oran)
$\varphi = \frac{1 + \sqrt5}{2}$ sayısı çizilebilir bir uzunluktur. Gerçekten, $5 = 1 + 1 + 1 + 1 + 1$, sonra $\sqrt5$, sonra $1 + \sqrt5$, sonra 2'ye bölme. Daha kısa bir yol var: dik kenarları 1 ve 2 olan bir dik üçgenin hipotenüsü, Pisagor bağıntısıyla $\sqrt5$'tir. Hipotenüsü 1 uzatın ve sonucu ikiye bölün. $\varphi$ sayısı, bir düzgün beşgende köşegenin kenara oranıdır (@exr:cns-pentagon) ve bu sayıyla düzgün beşgen çizilebilir.
:::

Daha fazla örnek: $\sqrt3$, $\sqrt{2 + \sqrt3}$, $\frac{3}{7}$ ve $\sqrt[4]{2} = \sqrt{\sqrt2}$ çizilebilir uzunluklardır. Her uzunluk çizilebilir mi? Cevap hayırdır ve nedeni @thm:cns-field teoreminin karşıtıdır.

::: remark rem:cns-only-these (Yalnızca bu uzunluklar)
@thm:cns-field teoreminin karşıtı da doğrudur: her çizilebilir uzunluk 1'den beş işlemle elde edilir. Fikir şudur. Düzleme, $O = (0, 0)$ ve $I = (1, 0)$ olacak şekilde koordinatlar koyun. İki noktadan geçen bir doğrunun denklemi $px + qy = s$ biçimindedir. Bir çemberin denklemi $(x - u)^2 + (y - v)^2 = t^2$ biçimindedir. Burada $p, q, s, u, v, t$ sayıları, önceki noktaların koordinatlarından dört işlemle ve kareköklerle hesaplanır. Yeni bir nokta iki böyle denklemi aynı anda sağlar. İki doğru, dört işlemle bir nokta verir. Bir doğru ile bir çember ya da iki çember ikinci dereceden bir denklem verir ve çözümleri yalnızca bir karekök daha gerektirir. Böylece her yeni noktanın koordinatları ve uzaklıkları 1'den beş işlemle oluşturulur. Bölüm 12 düzleme koordinatlar koyar ve sonraki bir cilt (A5, Bölüm 3) bu ispatı ayrıntılı yazar.
:::

::: check chk:cns-lengths
1. Birimden $\frac{2}{3}$ uzunluğunu hangi çizimler verir?
2. @prop:cns-root önermesinde $AH = 9$ ve $HB = 1$ alın. $HC$'nin uzunluğu nedir?
3. $\sqrt{1 + \sqrt{2}}$ çizilebilir bir uzunluk mudur? $\sqrt{\pi}$ 1'den beş işlemle elde edilir mi?
:::
