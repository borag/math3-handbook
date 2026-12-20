---
title: Beş nokta
source: content/G2-classical-geometry/06-conics-quadrics/06-cnq-five-points.md
source_hash: "4e3d7961"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki nokta bir doğruyu belirler. Bir koniği kaç nokta belirler? $q = a_{11} x^2 + 2 a_{12} xy + a_{22} y^2 + 2 b_1 x + 2 b_2 y + c$ koniğinin altı katsayısı vardır ve yalnızca oranları önemlidir. Koniğin geçmesi gereken her nokta, bu katsayılar için bir doğrusal denklem verir. O hâlde iki nokta bir doğruyu, üç nokta bir çemberi belirlediği gibi, beş noktanın bir koniği belirlemesini bekleriz. @fig:cnq-five-points içindeki resim beş noktayı ve onların koniğini gösterir. Bu kısım sayımın doğru olduğunu ispatlar ve ne zaman bozulduğunu söyler.

## Teğet doğrular

$P$, $q$ koniğinin bir noktası olsun ve $v \ne 0$ olsun. $P + t v$ doğrusu üzerinde şu eşitlik geçerlidir:
$$ q(P + t v) = \alpha t^2 + 2 \beta t , \qquad \alpha = v^{\mathsf T} A v , \quad \beta = v^{\mathsf T} (A P + b) , $$ {#eq:cnq-restrict}
burada $q(P) = 0$ olduğundan sabit terim yoktur.

::: definition def:cnq-tangent (Teğet doğru)
$P$'den geçen ve yönü $v$ olan doğru, $t = 0$ değeri @eq:cnq-restrict denkleminin çift katlı kökü ise, yani $\beta = 0$ ise, $q$'nun $P$'deki bir teğet doğrusudur.
:::

::: proposition prop:cnq-tangent (Teğet doğru)
$P$, $q$ koniğinin bir noktası olsun. $A P + b \ne 0$ ise koniğin $P$'de tek bir teğet doğrusu vardır, o da şu doğrudur:
$$ \hat P^{\mathsf T} \hat A \hat x = 0 , \qquad \text{ya da} \qquad (A P + b) \cdot (x - P) = 0 . $$
$A P + b = 0$ ise $\hat A \hat P = 0$ olur, $P$'den geçen her doğru bir teğet doğrudur ve $q$ dejeneredir.
:::

::: proof
Yönü $v$ olan doğru ancak ve ancak $v \cdot (A P + b) = 0$ ise teğet doğrudur. $A P + b \ne 0$ ise bu $v$ yönleri $0$'dan geçen bir doğru oluşturur ve teğet doğru $(A P + b) \cdot (x - P) = 0$ olur. Açalım: $(A P + b) \cdot x - P^{\mathsf T} A P - b \cdot P = (A P + b) \cdot x + b \cdot P + c - q(P)$. $q(P) = 0$ olduğundan bu, $\hat P^{\mathsf T} \hat A \hat x$ eder. $A P + b = 0$ ise $0 = q(P) = P^{\mathsf T} (A P + b) + b \cdot P + c = b \cdot P + c$ olur ve bu, $\hat A \hat P$ vektörünün son elemanıdır. Böylece $\hat A \hat P = 0$ ve $\det \hat A = 0$ olur.
:::

Demek ki $q$'nun $P$'deki gradyanının yarısı olan $A P + b$, teğet doğrunun bir normal vektörüdür. Dejenere olmayan bir koniğin her noktasının tek bir teğet doğrusu vardır. Birbirini kesen iki doğrunun kesişim noktası, ondan geçen her doğrunun teğet doğru olduğu bir noktadır ve böyle noktaları yalnızca dejenere koniklerde buluruz.

$\hat X^{\mathsf T} \hat A \hat x = 0$ formülü her $X$ noktası için anlamlıdır. $X$ koniğin üzerinde değilse $X$'in [[pole-and-polar>|kutup doğrusunu]] verir. Kutup doğrularını Bölüm 9 inceler. $T$'deki teğet doğru $X$'ten geçiyorsa $\hat X^{\mathsf T} \hat A \hat T = \hat T^{\mathsf T} \hat A \hat X = 0$ olur, yani $T$, $X$'in kutup doğrusu üzerindedir. Örneğin $x^2 + y^2 - 1$ çemberine göre $(2, 0)$'ın kutup doğrusu $2x - 1 = 0$'dır ve $(2, 0)$'dan çizilen teğet doğrular çembere $(1/2, \pm \sqrt3/2)$ noktalarında değer.

## Bir koniğin içindeki doğrular

Bir doğru, bütün doğru koniğin içinde değilse, konikle en çok iki noktada kesişir, çünkü @eq:cnq-restrict denkleminin en çok iki kökü vardır. Sıradaki lemma bunun ne zaman olduğunu söyler. $\ell$ ile birinci dereceden bir polinomu ve onun $Z(\ell)$ doğrusunu gösteririz.

::: lemma lem:cnq-line-in-conic (Koniğin içindeki doğru)
Bir $q$ koniği, bir $\ell$ doğrusunun üç noktasında sıfırsa, derecesi en çok $1$ olan bir $m$ polinomu için $q = \ell m$ olur. Özellikle $q$, $\ell$'nin her yerinde sıfırdır ve $q$ dejeneredir.
:::

::: proof
@eq:cnq-change kullanarak $\ell = x_2$ olacak biçimde afin koordinatlar seçin. O zaman $q(x_1, 0) = a_{11} x_1^2 + 2 b_1 x_1 + c$ polinomunun üç kökü vardır, dolayısıyla $a_{11} = b_1 = c = 0$ olur ve $q = x_2 (2 a_{12} x_1 + a_{22} x_2 + 2 b_2)$ bulunur.
:::

Derecesi en çok $1$ olan bir polinom, bir doğru üzerinde olmayan üç noktada sıfırsa sıfırdır. $P \ne Q$ olan iki noktada sıfırsa, $PQ$ doğrusunun polinomunun katıdır. Bu iki olguyu aşağıda kullanırız.

## Beş noktadan geçen konik

::: theorem thm:cnq-five-points (Beş nokta bir koniği belirler)
$P_1, \dots, P_5$ düzlemin birbirinden farklı beş noktası olsun.

1. Bu beş noktadan geçen bir konik vardır.
2. Hiçbir dördü bir doğru üzerinde değilse, bu konik bir çarpan farkıyla tektir.
3. Hiçbir üçü bir doğru üzerinde değilse, bu konik dejenere değildir. Üçü bir doğru üzerindeyse, onlardan geçen her konik dejeneredir.
:::

::: proof
Madde 1 için $q(P_i) = 0$ koşulu, $q$'nun altı katsayısı için bir doğrusal denklemdir. Altı bilinmeyenli beş denklemin $q \ne 0$ olan bir çözümü vardır. İkinci dereceden kısmı $0$ ise $q$ birinci dereceden bir polinomdur, çünkü sıfırdan farklı bir sabitin sıfırı yoktur. O zaman beş nokta $Z(q)$ doğrusu üzerindedir ve $q^2$ çift doğrusu bu noktalardan geçen bir koniktir.

Madde 2 için $q_1$ ve $q_2$, beş noktadan geçen ve birbirinin katı olmayan konikler olsun. Önce üç noktanın bir doğru üzerinde olduğunu varsayın, diyelim $P_1$, $P_2$, $P_3$, $\ell$ üzerinde. @lem:cnq-line-in-conic gereğince $q_1 = \ell m_1$ ve $q_2 = \ell m_2$ olur. Dört nokta bir doğru üzerinde olmadığından $P_4$ ve $P_5$, $\ell$ üzerinde değildir. Böylece $m_1$ ve $m_2$ polinomları $P_4$ ve $P_5$'te sıfırdır ve ikisi de $P_4 P_5$ doğrusunun polinomunun katıdır. O zaman $q_1$ ve $q_2$ birbirinin katıdır, bu ise yanlıştır. Şimdi hiçbir üç noktanın bir doğru üzerinde olmadığını varsayın. $\ell = P_1 P_2$ doğrusu üzerinde, $P_1$ ve $P_2$'den farklı bir $X$ noktası seçin. $X$'te sıfır olan ve $(s, t) \ne (0, 0)$ koşulunu sağlayan bir $q = s q_1 + t q_2$ vardır, çünkü bu, $s$ ve $t$ için bir doğrusal denklemdir. Ayrıca $q \ne 0$'dır. Şimdi $q$, $\ell$ üzerindeki $P_1$, $P_2$ ve $X$'te sıfırdır. Lemmanın ispatındaki gibi, derecesi en çok $1$ olan bir $m$ için $q = \ell m$ olur. $P_3$, $P_4$, $P_5$ noktaları $\ell$ üzerinde değildir, bu yüzden $m$ bu üç noktada sıfırdır ve bu noktalar bir doğru üzerinde değildir. Dolayısıyla $m = 0$ ve $q = 0$ olur, bu ise yanlıştır.

Madde 3 için @sec:cnq-matrices kısmından hatırlayın: dejenere bir koniğin gerçek noktaları en çok iki doğru üzerindedir. Beş noktadan geçen konik dejenere olsaydı, noktalardan üçü bu doğrulardan biri üzerinde olurdu. Tersine, noktalardan üçü bir doğru üzerindeyse, onlardan geçen her konik @lem:cnq-line-in-conic gereğince bu doğruyu içerir.
:::

Madde 2'deki koşul gereklidir: $P_1, \dots, P_4$ bir $\ell$ doğrusu üzerindeyse, $P_5$'ten geçen bir $m$ doğrusu ile yazılan her $\ell m$ çarpımı, beş noktadan geçen bir koniktir. Koniği hesaplamak için beş denklemi çözün.

::: example ex:cnq-five-points (Beş noktadan geçen konik)
$P_1 = (0, 0)$, $P_2 = (3, 1)$, $P_3 = (1, 3)$, $P_4 = (-1, 2)$, $P_5 = (2, -1)$ olsun ve $q = a x^2 + h xy + a' y^2 + d x + e y + c$ yazın. $P_1$ noktası $c = 0$ verir. $x$ ile $y$'yi değiştirmek $P_2$ ile $P_3$'ü ve $P_4$ ile $P_5$'i değiştirir, bu yüzden konik simetriktir ve $a' = a$, $e = d$ olur. Diğer noktalar şu denklemleri verir:
$$ 10 a + 3 h + 4 d = 0 , \qquad 5 a - 2 h + d = 0 . $$
$a = 11$ için çözüm $h = 10$ ve $d = -35$'tir. Demek ki konik $11 x^2 + 10 xy + 11 y^2 - 35 x - 35 y = 0$'dır. İkinci dereceden kısmı için $\det A = 121 - 25 = 96 > 0$'dır ve $\det \hat A = -3675$ sayısının işareti $a_{11}$'in işaretinin tersidir, bu yüzden @sec:cnq-affine kısmına göre bu bir elipstir. Teoremin 3. maddesinin gerektirdiği gibi, noktalardan hiçbir üçü bir doğru üzerinde değildir.
:::

::: figure fig:cnq-five-points {fig=g2-cnq-five-points width=0.5}
@ex:cnq-five-points içindeki, hiçbir üçü bir doğru üzerinde olmayan $P_1, \dots, P_5$ noktaları ve bunlardan geçen $11 x^2 + 10 xy + 11 y^2 - 35 x - 35 y = 0$ elipsi.
:::

## Konik demetleri

Beşten bir eksik olan dört nokta, bir oranı serbest bırakır. Bu yüzden dört noktadan geçen konikler tek parametreli bir aile oluşturur.

::: definition def:cnq-pencil (Konik demeti)
$q_1$ ve $q_2$ birbirinin katı olmayan konikler olsun. $(s, t) \ne (0, 0)$ olmak üzere, bir çarpan farkıyla alınan $s q_1 + t q_2$ polinomlarının ailesine $q_1$ ve $q_2$ ile gerilen **konik demeti** (pencil of conics) denir.
:::

Demetin her üyesi, $q_1$ ve $q_2$'nin her ortak noktasından geçer.

::: proposition prop:cnq-pencil (Dört noktadan geçen demet)
$P_1, \dots, P_4$ hiçbir üçü bir doğru üzerinde olmayan dört nokta olsun ve $\ell_{ij}$, $P_i P_j$ doğrusunun polinomu olsun. Dört noktadan geçen konikler, $\ell_{12} \ell_{34}$ ve $\ell_{13} \ell_{24}$ ile gerilen demetin üyeleridir. Her üye bir koniktir ve tam üç üye dejeneredir: $\ell_{12} \ell_{34}$, $\ell_{13} \ell_{24}$ ve $\ell_{14} \ell_{23}$ doğru çiftleri.
:::

::: proof
Derecesi en çok $2$ olan ve dört noktada sıfır olan polinomlar, $4 \times 6$ boyutlu bir matrisin sıfır uzayını oluşturur. Bu matrisin satırları doğrusal bağımsızdır. Gerçekten, $\ell_{23} \ell_{24}$ polinomu $P_2$, $P_3$, $P_4$'te sıfırdır ama $P_1$'de sıfır değildir, çünkü $P_1$ iki doğrunun da üzerinde değildir. Dolayısıyla $P_1$'in satırı diğerlerinin bir bileşimi değildir. Aynısı her nokta için geçerlidir. Böylece sıfır uzayının boyutu $6 - 4 = 2$ olur. Bu uzay $q_1 = \ell_{12} \ell_{34}$ ve $q_2 = \ell_{13} \ell_{24}$ polinomlarını içerir. Bunlar birbirinin katı değildir: $q_1$, $\ell_{12}$ doğrusu üzerinde sıfırdır ama bu doğru üzerinde $q_2$ yalnızca $P_1$ ve $P_2$'de sıfırdır. Dolayısıyla $q_1$ ve $q_2$ sıfır uzayını gerer. Kuadratik kısmı $0$ olan bir üye, bir doğru üzerinde olmayan dört noktada sıfır olan, derecesi en çok $1$ olan bir polinom olurdu, yani $0$ olurdu. Demek ki her üye bir koniktir.

$q$ dejenere bir üye olsun. @sec:cnq-matrices kısmına göre gerçek noktaları en çok iki doğru üzerindedir. Bu doğrular dört noktayı içerir ve hiçbir üç nokta bir doğru üzerinde olmadığından her doğru bu noktalardan tam olarak ikisini içerir, diyelim $P_1$, $P_2$ birinci doğruda ve $P_3$, $P_4$ ikinci doğruda. @lem:cnq-line-in-conic gereğince $q = \ell_{12} m$ olur ve $m$, $P_3$ ve $P_4$'te sıfırdır. Demek ki $q$, $\ell_{12} \ell_{34}$'ün katıdır. Dört noktayı iki çifte bölmenin üç yolu, üç dejenere üyeyi verir.
:::

Matris diliyle, dejenere üyeler $\det(s \hat A_1 + t \hat A_2) = 0$ denkleminin $s : t$ kökleridir. Bu, üçüncü dereceden homojen bir denklemdir.

::: example ex:cnq-pencil (Bir karenin köşelerinden geçen demet)
Dört nokta $(\pm 1, \pm 1)$ olsun. $x^2 - 1$ ve $y^2 - 1$ doğru çiftleri bu noktalardan geçer, bu yüzden demet $s (x^2 - 1) + t (y^2 - 1)$ olur. Matrisi $\operatorname{diag}(s, t, -s - t)$, determinantı $-s t (s + t)$'dir. $t = 0$, $s = 0$ ve $s = -t$ kökleri sırasıyla iki düşey doğruyu, iki yatay doğruyu ve $x^2 - y^2$ ile verilen iki köşegeni verir. $s t > 0$ için üye bir elipstir, $s = t$ olduğunda $x^2 + y^2 = 2$ çemberidir. $s t < 0$ ve $s \ne -t$ için bir hiperboldür. @fig:cnq-pencil içindeki resim demeti gösterir.
:::

::: figure fig:cnq-pencil {fig=g2-cnq-pencil width=0.9}
Dört $(\pm 1, \pm 1)$ noktasından geçen konik demeti. (a) Üç dejenere üye: iki düşey doğru, iki yatay doğru ve iki köşegen. (b) Başka bazı üyeler: düz çizgiyle çizilmiş bir çember ve iki elips, kesikli çizgiyle çizilmiş dört hiperbol.
:::

::: check chk:cnq-five-points
1. $x^2 + 4y^2 = 8$ elipsinin $(2, 1)$ noktasındaki teğet doğrusunu bulun.
2. $(0, 0)$, $(1, 0)$, $(2, 0)$, $(0, 1)$, $(1, 1)$ noktalarından geçen bir konik var mı? Tek midir?
3. $(0, 0)$, $(1, 0)$, $(0, 1)$, $(1, 1)$ noktalarından geçen demetin üç dejenere üyesini bulun.
:::
