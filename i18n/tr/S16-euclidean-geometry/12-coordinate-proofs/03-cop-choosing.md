---
title: Eksenleri seçmek
source: content/S16-euclidean-geometry/12-coordinate-proofs/03-cop-choosing.md
source_hash: "3929e40d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi teoremleri ispatlamak için koordinatları kullanıyoruz. İş iki bölümden oluşur: şekli eksenler üzerine yerleştirmek, sonra hesaplamak. İyi seçilmiş eksenler hesabı kısaltır. Kötü seçilmiş eksenler hesabı uzatır ya da teoremin söylediğinden daha azını ispatlar.

::: definition def:cop-coordinate-proof (Analitik ispat)
Bir teoremin **analitik ispat**ı, eksenleri seçer, şeklin noktalarına harflerle koordinatlar verir ve ifadeyi @sec:cop-axes ve @sec:cop-lines kısımlarındaki formüllerle hesap yaparak ispatlar.
:::

## Eksenleri seçebiliriz

@def:cop-axes tanımında $x$ ekseni, $O$ noktası ve eksenler üzerindeki eşlemeler serbest seçimlerdi. Bu yüzden bir ispatta orijini şeklin herhangi bir noktasına, $x$ eksenini de bu noktadan geçen herhangi bir doğru boyunca yerleştirebiliriz. Her eksende $O$'nun hangi tarafının pozitif sayıları alacağını da seçebiliriz (@def:prf-axiom-ruler (c)). Bu kitabın teoremleri uzunluklardan, açılardan, paralel doğrulardan ve orta noktalardan söz eder ve bunların hiçbiri eksenlere bağlı değildir. Eksenler, şeklin üzerine koyduğumuz bir araçtır; tıpkı bir cetveli bir doğru parçası boyunca işimize geldiği yere koyduğumuz gibi.

Dört kural yardımcı olur:

1. Orijini birçok koşulun buluştuğu bir noktaya, örneğin bir köşeye ya da bir orta noktaya koyun ve bir ekseni şeklin bir doğrusu boyunca yerleştirin.
2. Koordinatları sayı olarak değil, harf olarak verin. Sayılarla yapılan bir ispat teoremi yalnızca tek bir şekil için ispatlar.
3. İspatta orta noktalar gerekiyorsa $a$ yerine $2a$ yazın. O zaman orta noktaların koordinatlarında kesir olmaz.
4. Aşağıdaki @pit:cop-special-position uyarısındaki gibi harfleri sayın.

## Paralelkenarlar ve orta noktalar

::: example ex:cop-parallelogram (Paralelkenarın köşegenleri)
@thm:pgm-properties teoremindeki gibi bir paralelkenarın köşegenlerinin birbirini ortaladığını koordinatlarla ispatlıyoruz. $ABCD$ bir paralelkenar olsun. $A$'yı orijine, $x$ eksenini $AB$ boyunca yerleştirin ve $B$ pozitif tarafta olsun; böylece $a > 0$ olmak üzere $A = (0, 0)$ ve $B = (a, 0)$ olur (@fig:cop-placing (a)). $D = (b, c)$ olsun; $D$ noktası $AB$ doğrusu üzerinde olmadığı için $c \ne 0$ olur. $C = (p, q)$ olsun.

$DC$ kenarı yatay olan $AB$'ye paraleldir, bu yüzden $DC$ yataydır (@thm:cop-parallel) ve $q = c$ olur. $BC$ kenarı $AD$'ye paraleldir. $b \ne 0$ ise $AD$ doğrusunun eğimi $\frac{c}{b}$, $BC$ doğrusunun eğimi $\frac{c}{p - a}$ olur, dolayısıyla $p - a = b$ bulunur. $b = 0$ ise $AD$ doğrusu düşeydir, bu yüzden $BC$ de düşeydir ve $p = a = a + b$ olur. Her iki durumda da
$$ C = (a + b,\ c) . $$
@cor:cop-midpoint gereği $AC$'nin orta noktası $\left( \frac{a + b}{2}, \frac{c}{2} \right)$, $BD$'nin orta noktası da $\left( \frac{a + b}{2}, \frac{c}{2} \right)$ olur. Yani köşegenler ortak orta noktalarında kesişir ve birbirini ortalar. Uzaklık formülü diğer özellikleri hemen verir: $AB = DC = a$ ve $AD^2 = BC^2 = b^2 + c^2$.
:::

::: figure fig:cop-placing {fig=s16-cop-placing width=0.85}
(a) $A$ köşesi orijinde, $AB$ kenarı $x$ ekseni üzerinde olan bir paralelkenar. (b) $B$ köşesi orijinde, $BC$ kenarı $x$ ekseni üzerinde olan bir üçgen; koordinatlarda 2 çarpanı vardır, böylece $M$ ve $N$ orta noktalarında kesir olmaz.
:::

::: example ex:cop-midpoint-theorem (Orta taban teoremi)
$M$ ve $N$, bir $ABC$ üçgeninin $AB$ ve $AC$ kenarlarının orta noktaları olsun. @thm:pgm-midpoint teoremini yeniden ispatlıyoruz: $MN \parallel BC$ ve $MN = \frac12 BC$.

$B$'yi orijine, $x$ eksenini $BC$ boyunca yerleştirin: $c > 0$ ve $b \ne 0$ olmak üzere $B = (0, 0)$, $C = (2c, 0)$ ve $A = (2a, 2b)$ olsun (@fig:cop-placing (b)). O zaman
$$ M = (a, b) , \qquad N = (a + c,\ b) . $$
İki noktanın da $y$ koordinatı $b$'dir, bu yüzden $MN$ de $BC$ gibi yataydır ve $b \ne 0$ olduğundan $MN \parallel BC$ olur. @prop:cop-level-distance gereği $MN = (a + c) - a = c$ ve $BC = 2c$ bulunur.
:::

Bunu, ikinci bir paralelkenar gerektiren ve doğruların taraflarına dikkatle bakmayı isteyen Bölüm 5'teki ispatla karşılaştırın. Burada emek @sec:cop-axes ve @sec:cop-lines kısımlarında harcandı ve ispatın kendisi birkaç satırdır.

::: pitfall pit:cop-special-position (Durumları kaybettiren bir eksen seçimi)
Bir öğrenci, köşeleri $A = (0, a)$, $B = (-b, 0)$ ve $C = (b, 0)$ olan bütün üçgenler hakkında bir teorem ispatlıyor. Hesap kısa ve doğru. Ama bu üçgende $AB = AC = \sqrt{a^2 + b^2}$ olur, yani üçgen ikizkenardır ve ispat yalnızca ikizkenar üçgenleri kapsar.

Harfleri saymak hatayı bulur. Eksenlerin seçimi bir yana bırakılırsa bir üçgen üç sayıyla belirlenir, örneğin üç kenarıyla (@thm:cgr-sss). Bu yüzden genel bir üçgenin yerleştirilmesi üç harf ister. @ex:cop-midpoint-theorem örneğindeki yerleştirmede $a$, $b$ ve $c$ olmak üzere üç harf vardır, ama yukarıdaki yerleştirmede yalnızca iki harf vardır. Genel olarak $n$ noktanın $2n$ koordinatı vardır ve eksen seçimi bunlardan üçünü sabitleyebilir: ikisini orijin için, birini $x$ ekseninin yönü için. Bu yüzden $n$ serbest noktalı bir şekil $2n - 3$ harf ister. Bir paralelkenar üç köşesiyle belirlenir, dolayısıyla @ex:cop-parallelogram örneğindeki gibi $2 \cdot 3 - 3 = 3$ harf ister. Bir dörtgen 5 harf ister.
:::

## Varignon teoremi her dörtgen için

Sonraki lemma dört noktanın ne zaman bir paralelkenar oluşturduğunu söyler. Bir noktadan sonrakine geçen adımlara, yani iki koordinattaki değişimlere bakar.

::: lemma lem:cop-same-steps (Eşit adımlar paralelkenar verir)
$P$, $Q$, $R$, $S$ noktaları için $P$, $Q$, $R$ bir doğru üzerinde olmasın ve şu eşitlikler sağlansın:
$$ x_Q - x_P = x_R - x_S , \qquad y_Q - y_P = y_R - y_S . $$
O zaman $PQRS$ bir paralelkenardır ve $PQ = SR$ olur.
:::

::: proof
Denklemler $x_P + x_R = x_Q + x_S$ ve $y_P + y_R = y_Q + y_S$ verir. @cor:cop-midpoint gereği $PR$ ve $QS$ doğru parçalarının orta noktası aynı $M$ noktasıdır. $Q$ noktası $PR$ doğrusu üzerinde değildir, bu yüzden iki köşegen farklı doğru parçalarıdır ve $M$'de birbirini ortalar. @thm:pgm-tests teoreminin (c) maddesine göre $PQRS$ bir paralelkenardır. @eq:cop-distance ile $PQ^2 = (x_Q - x_P)^2 + (y_Q - y_P)^2 = SR^2$ olur.
:::

::: theorem thm:cop-varignon (Koordinatlarla Varignon teoremi)
$A$, $B$, $C$, $D$ dört nokta olsun ve $P$, $Q$, $R$, $S$ sırasıyla $AB$, $BC$, $CD$, $DA$ doğru parçalarının orta noktaları olsun. $P$, $Q$, $R$ bir doğru üzerinde değilse $PQRS$ bir paralelkenardır. $PQ$ ve $SR$ kenarları ya $AC$ ile aynı eğime sahiptir ya da $AC$ gibi düşeydir ve $PQ = SR = \frac12 AC$ olur.
:::

::: proof
@cor:cop-midpoint gereğince şunlar bulunur:
$$ x_Q - x_P = \frac{x_B + x_C}{2} - \frac{x_A + x_B}{2} = \frac{x_C - x_A}{2} , \qquad x_R - x_S = \frac{x_C + x_D}{2} - \frac{x_D + x_A}{2} = \frac{x_C - x_A}{2} , $$
ve aynısı $y$ koordinatları için de geçerlidir. @lem:cop-same-steps gereği $PQRS$ bir paralelkenardır. $P$'den $Q$'ya adım, $A$'dan $C$'ye adımın yarısıdır, bu yüzden iki doğrunun eğimi aynıdır ya da ikisi de düşeydir ve @eq:cop-distance ile $PQ^2 = \frac14 AC^2$ olur.
:::

Bölüm 5, Varignon teoremini (@thm:pgm-varignon) dışbükey bir dörtgen için ispatladı ve ispat doğruların taraflarını dikkatle kullandı. Analitik ispat böyle bir dikkat gerektirmez: ok ucu biçimindeki içbükey bir dörtgen için de, kendini kesen bir dörtgen için de geçerlidir (@fig:cop-varignon). $P$, $Q$, $R$ üzerindeki koşul yalnızca özel bir durumda sağlanmaz ve bu durumu @exr:cop-varignon-line bulur. Koordinatların bir gücü budur: bir hesap, bir doğru üzerindeki noktaların sırasına ya da bir doğrunun taraflarına bağlı değildir. @sec:cop-compare aynı özelliğin durumları gizleyebileceğini de gösterir.

::: figure fig:cop-varignon {fig=s16-cop-varignon width=0.8}
\(a) ok ucu biçiminde, yani $C$ köşesindeki açısı $180^\circ$'den büyük olan bir dörtgenin ve (b) kendini kesen bir dörtgenin kenarlarının $P$, $Q$, $R$, $S$ orta noktaları. İkisinde de $PQRS$, kenarları kesikli çizgiyle gösterilen $AC$ ve $BD$ köşegenlerine paralel olan bir paralelkenardır.
:::

## Bir kenarortayın uzunluğu

::: theorem thm:cop-apollonius (Kenarortay teoremi: Apollonios teoremi)
$D$, bir $ABC$ üçgeninin $BC$ kenarının orta noktası olsun. O zaman
$$ AB^2 + AC^2 = 2\,AD^2 + 2\,BD^2 . $$
:::

::: proof
$D$'yi orijine, $x$ eksenini $BC$ boyunca yerleştirin: $d > 0$ olmak üzere $B = (-d, 0)$, $C = (d, 0)$ ve $q \ne 0$ olmak üzere $A = (p, q)$ olsun. Bir üçgen için gerektiği gibi üç harf kullandık. @eq:cop-distance ile
$$ AB^2 + AC^2 = (p + d)^2 + q^2 + (p - d)^2 + q^2 = 2(p^2 + q^2) + 2d^2 = 2\,AD^2 + 2\,BD^2 . $$
:::

$a = BC$, $b = CA$ ve $c = AB$ kenarlarıyla teorem kenarortayın uzunluğunu verir: $BD = \frac{a}{2}$ olduğundan
$$ AD^2 = \frac{2b^2 + 2c^2 - a^2}{4} . $$ {#eq:cop-median}

::: example ex:cop-median (Kenarlardan bir kenarortay)
Bir üçgenin kenarları $AB = 5$, $AC = 7$ ve $BC = 6$ olsun. @eq:cop-median ile $A$'dan çizilen kenarortay için $AD^2 = \frac{50 + 98 - 36}{4} = 28$ olur, yani $AD = 2\sqrt7 \approx 5.29$.
:::

## Koordinatlardan alan

Bu son parça, üçgenin alanı için $\frac12 \cdot \text{taban} \cdot \text{yükseklik}$ formülünü kullanır; Bölüm 10 bu formülü alan aksiyomundan ispatlar.

::: proposition prop:cop-triangle-area (Bir üçgenin köşelerinden alanı)
$A = (x_A, y_A)$, $B = (x_B, y_B)$ ve $C = (x_C, y_C)$ bir üçgenin köşeleri olsun. $p = x_B - x_A$, $q = y_B - y_A$, $u = x_C - x_A$ ve $v = y_C - y_A$ yazın. O zaman
$$ \operatorname{A}(ABC) = \tfrac12\,|pv - qu| . $$ {#eq:cop-triangle-area}
:::

::: proof
$AB$ doğrusunun denklemi $qx - py = q x_A - p y_A$'dır. $A$ noktası bu denklemi sağlar, $B$ de sağlar, çünkü $q(x_A + p) - p(y_A + q) = q x_A - p y_A$ olur. @exr:cop-distance-line (b) gereğince $C$'den inen yükseklik şudur:
$$ h = \frac{|q x_C - p y_C - q x_A + p y_A|}{\sqrt{p^2 + q^2}} = \frac{|qu - pv|}{\sqrt{p^2 + q^2}} , $$
taban da $AB = \sqrt{p^2 + q^2}$'dir. Böylece alan $\frac12 \cdot AB \cdot h = \frac12 |pv - qu|$ olur.
:::

$pv - qu$ ifadesini açarsak şunu buluruz:
$$ (x_A y_B - x_B y_A) + (x_B y_C - x_C y_B) + (x_C y_A - x_A y_C) . $$
Aynı örüntü, kenarları birbirini kesmeyen bir $P_1 P_2 \dots P_n$ çokgeninin alanını verir: alan, $x_i y_{i+1} - x_{i+1} y_i$ sayılarının toplamının mutlak değerinin $\frac12$ katıdır; burada $P_{n+1}$, $P_1$ demektir. Bu, ayakkabı bağı formülüdür. Bunu $n > 3$ için burada ispatlamıyoruz; @exr:cop-shoelace formülü Bölüm 10'dan bir örnek üzerinde kontrol eder.

::: check chk:cop-choosing
1. Genel bir dikdörtgenin yerleştirilmesi kaç harf ister? Bir karenin yerleştirilmesi kaç harf ister?
2. Bir öğrenci, $A = (0, 0)$, $B = (a, 0)$, $C = (a, c)$ ve $D = (0, c)$ olan bütün paralelkenarlar hakkında bir özelliği ispatlıyor. Öğrenci ne ispatlamıştır?
3. Bir üçgenin kenarları $AB = 4$, $AC = 6$ ve $BC = 8$'dir. $A$'dan çizilen kenarortayın uzunluğunu bulun.
4. Köşeleri $(1, 1)$, $(5, 2)$ ve $(2, 4)$ olan üçgenin alanını bulun.
:::
