---
title: "Çözümler"
source: content/N15-several-complex-variables/07-weierstrass-preparation/solutions.md
source_hash: "c59d66c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:wprp-opening
$-a_1$'in üç terimi, yuvarlanmış olarak, $0.0666667 - 0.0002963 - 0.0000009 = 0.0663694$'tür ve $a_2$'nin iki terimi $0.2 - 0.0011111 = 0.1988889$'dur. $0.0664$ ve $0.1989$ sayıları bunlarla uyuşur. $z = 0$ için iki sıfır da $0$'dır, dolayısıyla toplam ve çarpım $0$'dır.
:::

::: answer chk:wprp-germs
1. $z$ filizi $z = 0$ için $0$'dır, dolayısıyla $w$'ye göre düzenli değildir. Ötekiler, 3, 1 ve $0$ mertebeleriyle, düzenlidir: $z = 0$ için bunlar $w^3$, $w$ ve $1$'dir.
2. $f(L_b(z, w)) = (z + bw)^2 - w^2$'dir ve $z = 0$ için bu $(b^2 - 1)w^2$'dir. Demek ki $1$ ve $-1$ dışında bütün $b$'ler işe yarar. $b = \pm 1$ için filiz $z^2 \pm 2zw$'dir ve $w$'ye göre düzenli değildir.
:::

::: answer chk:wprp-preparation
1. $w^3$'ün kendisi bir Weierstrass polinomudur. İkinci filizde $1 + z + w$ tersinirdir, dolayısıyla polinom $w^2 - z$'dir.
2. $0 < |w| \le 1$ için $|e^w - 1 - w| \ge |w|^2 \left( \frac12 - \sum_{m \ge 3} \frac{1}{m!} \right) = (3 - e)|w|^2 > 0$'dır. Bu, 1. koşuldur. $|w| = 1$ ve $|z| \le 0.28$ için alt sınır $3 - e > 0.28 \ge |z|$'dir, dolayısıyla toplam $0$ değildir. Bu, 2. koşuldur.
:::

::: answer chk:wprp-division
1. $w^2 = (w + z)(w - z) + z^2$'dir, dolayısıyla kalan $z^2$'dir. Herhangi bir $g$ için kalan bir $r(z)$ fonksiyonudur. $g = q \cdot (w - z) + r$'de $w = z$ koyun. Bu, $r(z) = g(z, z)$ verir.
2. $q = 0$ ve $r = z$. $z$ fonksiyonu zaten $w$'ye göre, derecesi 2'den küçük bir polinomdur ve bölme tek türlü belirlidir.
:::

::: answer chk:wprp-noetherian
1. $w^2 - z^5$ indirgenemezdir: bir çarpanlara ayrılış $a^2 = z^5$ olan bir $a \in \mathcal{O}_1$ verirdi, ama bir karenin mertebesi çift sayıdır. $w^2 - z^4 = (w - z^2)(w + z^2)$ indirgenemez değildir.
2. $\mathcal{O}_1$'de $0$ olmayan her filiz, $z^k$ ile tersinir bir elemanın çarpımıdır. Demek ki tersinir çarpan farkıyla $z$'den başka indirgenemez eleman yoktur.
:::

::: answer chk:wprp-closure
1. $z$'nin kalanı $(r_0, r_1) = (z, 0)$'dır ve $z^2$, $z$'yi bölmez. $z^2$ katı $I$'dadır: $w \cdot zw - z(w^2 - z)$'dir.
2. Hayır. Limit $w^2 - z$'dir ve tersinir değildir. Tersinir elemanlar bir modül oluşturmaz. Tersinir elemanların ürettiği ideal bütün $\mathcal{O}_2$'dir ve limit, teoremin söylediği gibi, onun içindedir.
:::

::: answer chk:wprp-puiseux
1. Sıfırlar $j = 0, 1, 2, 3$ için $i^jz^{1/2}$'dir. Bir tur $z^{1/2}$'yi $-1$ ile çarpar. Demek ki $j = 0, 2$ olan sıfırların yerini birbiriyle, $j = 1, 3$ olanların yerini de birbiriyle değiştirir. Permütasyonun iki devri vardır ve polinom indirgenemez değildir: $w^4 - z^2 = (w^2 - z)(w^2 + z)$.
2. Kenar $(0, 3)$'ten $(2, 0)$'a gider. Eğimi $-\frac32$, uzunluğu 2'dir. İki sıfırın da mertebesi $\frac32$'dir ve ilk katsayılar $X^2 - 1 = 0$'ın çözümleridir. Seri $z^{3/2}$'dir, yani $h(t) = t^3$ ve $d = 2$'dir.
:::

::: answer chk:wprp-finite
1. Halka, $\mathbb{C}\{z\} = \mathcal{O}_1$'in sonlu bir genişlemesi olduğundan, @thm:wprp-noether gereğince boyut 1'dir. Taban $1, w, w^2$'dir.
2. @ex:wprp-ideal gereğince $F$, ancak ve ancak Taylor katsayıları üzerindeki üç doğrusal koşul sağlanıyorsa $I$'dadır. Demek ki $\mathcal{O}_2/I$'nın $\mathbb{C}$ üzerindeki boyutu 3'tür ve $d = 0$'dır. Koşullar $z$, $w$ ve $w^2$'nin $I$'da olmadığını gösterir. Ama $z^2 \in I$ ve $w^3 = wW + zw \in I$'dır. Demek ki $I$, $j \ge 2$ için $z^j$'yi ve $j \ge 3$ için $w^j$'yi içerir.
:::

## Alıştırmalar

::: solution exr:wprp-orders
$z = 0$ koyar ve $w$'nin ilk kuvvetine bakarız.

1. $\sin w$'nin 1. mertebeden bir sıfırı vardır. Filizin mertebesi 1'dir.
2. $w^2$, dolayısıyla $w$'ye göre mertebe 2'dir ve filizin mertebesi 2'dir.
3. $z e^w$, $z = 0$ için $0$'dır. $w$'ye göre düzenli değildir. Filizin mertebesi 1'dir.
4. $\cos w - 1 = -\frac{w^2}{2} + \cdots$, dolayısıyla $w$'ye göre mertebe 2'dir. İlk kısım $z^2 - \frac{w^2}{2}$'dir, dolayısıyla filizin mertebesi 2'dir.
5. $w - \sin w = \frac{w^3}{6} - \cdots$, dolayısıyla $w$'ye göre mertebe 3'tür. İlk kısım $zw$'dir, dolayısıyla filizin mertebesi 2'dir.
:::

::: solution exr:wprp-units
$0$'daki değerler $1$, $0$, $1$ ve $2$'dir. Demek ki $e^z - 1$ dışında bütün filizler tersinirdir. Genel olarak, @prop:wprp-ring gereğince, $f$ ancak ve ancak $f(0) \ne 0$ ise tersinirdir. Tek değişkenli $f(0, z_n)$ fonksiyonunun $z_n = 0$'daki değeri $f(0)$'dır. $f(0) \ne 0$ ise $1/f(0, z_n)$, $0$ yakınında holomorftur. $f(0) = 0$ ise $f(0, z_n)$, $z_n = 0$ noktasında $0$'dır ve hiçbir holomorf fonksiyon orada onun çarpmaya göre tersi değildir.
:::

::: solution exr:wprp-sine
Filiz $w$'ye göre 1. mertebeden düzenlidir. $z$ üzerindeki sıfırı $w = \arcsin z$, yani sinüsün $0$ yakınındaki ters fonksiyonudur. Demek ki polinom şudur:
$$ W = w - \arcsin z = w - z - \frac{z^3}{6} - \frac{3z^5}{40} - \cdots . $$
Filiz $z$'ye göre de 1. mertebeden düzenlidir ve $\sin w - z = (-1) \cdot (z - \sin w)$'dir. Polinom $z - \sin w$, tersinir çarpan $-1$'dir.
:::

::: solution exr:wprp-fourth
$w^4 = (w^2 + z)(w^2 - z) + z^2$. Demek ki $q = w^2 + z$ ve $r = z^2$'dir.

$f = w^2 + zw - z$ olsun. Bu bir Weierstrass polinomudur ve polinomların bölmesini kullanabiliriz. $w^2 = f + z - zw$'den şunu elde ederiz:
$$ w^4 = w^2f + zw^2 - zw^3 , \qquad w^3 = wf + zw - zw^2 . $$
Demek ki $w^4 = (w^2 - zw)f + (z + z^2)w^2 - z^2w$'dir ve yeniden $w^2 = f + z - zw$ ile
$$ w^4 = (w^2 - zw + z + z^2)f + (z^2 + z^3) - (2z^2 + z^3)w . $$
Kalan $r = z^2 + z^3 - (2z^2 + z^3)w$'dir.
:::

::: solution exr:wprp-cubic-discriminant
Katsayılar $a_1 = 0$, $a_2 = a$ ve $a_3 = b$'dir. Newton formülleri $s_1 = 0$, $s_2 = -2a$ ve $s_3 = -3b$ verir. $w_i^4 = -aw_i^2 - bw_i$'den $s_4 = -as_2 - bs_1 = 2a^2$ elde ederiz. $s_0 = 3$ ile determinant şudur:
$$ \begin{vmatrix} 3 & 0 & -2a \\ 0 & -2a & -3b \\ -2a & -3b & 2a^2 \end{vmatrix} = 3(-4a^3 - 9b^2) + 8a^3 = -4a^3 - 27b^2 . $$
$\mathcal{O}_1$'deki bu filiz $0$ değilse küçük $z \ne 0$ için sıfırı yoktur ve orada üç sıfır birbirinden farklıdır. İstisna $4a^3 = -27b^2$'dir. $a = b = 0$ ise $c = 0$ alın. Yoksa $3 \operatorname{ord} a = 2 \operatorname{ord} b$'dir, dolayısıyla $\operatorname{ord} a$ çift sayıdır. O hâlde $c \in \mathcal{O}_1$ ile $a = -3c^2$ ve $b^2 = 4c^6$'dır. $c$'nin işaretini $b = 2c^3$ olacak biçimde seçeriz. Demek ki istisnalar, $c \in \mathcal{O}_1$ ve $c(0) = 0$ ile $(w - c)^2(w + 2c)$ polinomlarıdır.
:::

::: solution exr:wprp-principal
$I \ne 0$ olsun ve $m$, $I$'nın elemanlarının en küçük mertebesi olsun. Mertebesi $m$ olan bir $f$ elemanı, tersinir bir $u$ ile $z^mu$'dur, dolayısıyla $z^m \in I$'dır. Öteki her elemanın mertebesi en az $m$'dir, dolayısıyla $z^m$'nin bir katıdır. O hâlde $I = (z^m)$'dir.

$f_1, \dots, f_s$, $I$'yı üretiyorsa her bileşimin mertebesi en az $f_i$'lerin en küçük mertebesidir. Demek ki $m = \min_i \operatorname{ord} f_i$'dir. $(z^a)$ ile $(z^b)$'nin kesişimi, mertebesi hem en az $a$ hem en az $b$ olan filizlerden oluşur. Onu $z^{\max(a, b)}$ üretir.
:::

::: solution exr:wprp-irreducible
1. $w^2 - z^2(1 + z^2) = (w - z\sqrt{1 + z^2})(w + z\sqrt{1 + z^2})$. İki çarpanın da mertebesi 1'dir, dolayısıyla ikisi de indirgenemezdir.
2. Newton çokgeninin, $(0, 4)$'ten $(3, 0)$'a giden bir kenarı vardır. Demek ki üç sıfırın mertebesi $\frac43$'tür. @lem:wprp-factors gereğince bir çarpanlara ayrılışın, çarpan olarak 1. ya da 2. dereceden bir Weierstrass polinomu olurdu. Onun sabit terimi, işaret farkıyla, bir ya da iki sıfırın çarpımıdır. Mertebesi $\frac43$ ya da $\frac83$'tür. Ama $\mathcal{O}_1$'deki bir filizin mertebesi bir tam sayıdır. Demek ki $w^3 - z^4$ indirgenemezdir.
3. Filiz $(w - z)^2 - z^3$'tür. $v = w - z$ ile $(z, v)$ koordinatlarında $v^2 - z^3$'tür. $z^3$, $\mathcal{O}_1$'de bir kare olmadığından bu indirgenemezdir. Bir koordinat değişimi $\mathcal{O}_2$'nin bir otomorfizmasıdır, dolayısıyla verilen filiz indirgenemezdir.
:::

::: solution exr:wprp-entire
1. $I$, sonlu sayıda tam sayı dışında bütün $m$ tam sayıları için $f(m) = 0$ olan $f$ tam fonksiyonlarının kümesi olsun. Böyle iki fonksiyonun toplamı ve böyle bir fonksiyonun her katı bu türdendir, dolayısıyla $I$ bir idealdir. $f_1, \dots, f_s$'nin onu ürettiğini varsayalım. O zaman bütün $f_i$'lerin, dolayısıyla $I$'nın bütün elemanlarının sıfır olduğu bir $N$ tam sayısı vardır. Ama $\sin(\pi z)/(z - N)$ bir tam fonksiyondur, $I$'dadır ve $N$'deki değeri $\pi \cos \pi N \ne 0$'dır. Bu bir çelişkidir.
2. Tersinir elemanlar, sıfırı olmayan tam fonksiyonlardır. $f$ indirgenemez olsun. Tersinir değildir, dolayısıyla bir $a$ sıfırı vardır ve bir $g$ tam fonksiyonuyla $f = (z - a)g$'dir. $z - a$ tersinir olmadığından $g$ tersinirdir. Demek ki $f$'nin tam olarak bir sıfırı vardır ve indirgenemez elemanların sonlu bir çarpımının sonlu sayıda sıfırı vardır. Ama $\sin \pi z$'nin sonsuz çoklukta sıfırı vardır. Faktöriyel bir halkada $0$'dan ve tersinir elemanlardan farklı her eleman, indirgenemez elemanların sonlu bir çarpımıdır. Demek ki $\mathcal{O}(\mathbb{C})$ faktöriyel değildir.
:::

::: solution exr:wprp-no-isolated
$f = 0$ için iki ifade de geçerlidir, çünkü $\mathcal{O}_n$, $z_1$'in bütün kuvvetlerini içerir. $f \ne 0$ olsun. @lem:wprp-regular gereğince $f$'nin $z_n$'ye göre düzenli olduğunu varsayabiliriz. $f(0) = 0$ olduğundan $k$ mertebesi en az 1'dir. @lem:wprp-good gereğince $0$'ın her komşuluğu iyi bir $P' \times D$ polidiski içerir ve her $z' \in P'$ için $z_n \in D$ olan bir $(z', z_n)$ sıfırı vardır. $n - 1 \ge 1$ olduğundan $P'$ polidiskinin sonsuz çoklukta noktası vardır. Demek ki sonsuz çoklukta sıfır vardır.

@prop:wprp-free gereğince $\mathcal{O}_n/(f)$, $\mathcal{O}_{n - 1}$ üzerinde, rankı $k \ge 1$ olan bir serbest modüldür. $\mathcal{O}_{n - 1}$ halkası $z_1$'in kuvvetlerini içerir, dolayısıyla $\mathbb{C}$ üzerindeki boyutu sonsuzdur.

$\mathcal{O}_2$'deki $z$ ve $w$ filizlerinin tek ortak sıfırı $0$'dır.
:::

::: solution exr:wprp-hensel-root
1. @lem:wprp-hensel lemmasını $\lambda_1 = \lambda$ ve $k_1 = 1$ ile uygularız. $a \in \mathcal{O}_{n - 1}$, $a(0) = \lambda$ ve $G(0, \lambda) \ne 0$ ile $F = (w - a)G$ verir. Demek ki $a$ bir sıfırdır. $b$, $b(0) = \lambda$ olan bir başkası olsun. O zaman $(b - a) \, G(z', b(z')) = 0$'dır ve $G(z', b(z'))$'nin $0$'daki değeri $G(0, \lambda) \ne 0$'dır. Demek ki bu filiz tersinirdir ve $b = a$'dır.
2. $u$ tersinir olsun ve $F = w^m - u$ olsun. $u(0) \ne 0$ olduğundan $F(0, w) = w^m - u(0)$ polinomunun birbirinden farklı $m$ basit sıfırı vardır. 1. madde gereğince bunların her biri $F$'nin tam olarak bir $a \in \mathcal{O}_{n - 1}$ sıfırına aittir. $F$'nin her sıfırının $0$'daki değeri bu $m$ sayıdan biridir. Demek ki tam olarak $m$ kök vardır.
3. Burada $F = w^3 - w + z$ ve $F(0, w) = w(w - 1)(w + 1)$'dir, dolayısıyla $\lambda = 1$ basittir. $a = 1 + \alpha z + \beta z^2 + \cdots$ koyun. O zaman
$$ a^3 = 1 + 3\alpha z + (3\beta + 3\alpha^2)z^2 + \cdots . $$
$a^3 - a + z$'de $z$'nin katsayısı $2\alpha + 1$'dir, dolayısıyla $\alpha = -\frac12$'dir. $z^2$'nin katsayısı $2\beta + 3\alpha^2$'dir, dolayısıyla $\beta = -\frac38$'dir. O hâlde $a = 1 - \frac{z}{2} - \frac{3z^2}{8} + \cdots$'dir.
:::

::: solution exr:wprp-implicit
$m$ üzerinden tümevarım kullanırız.

*Bir denklem.* $m = 1$ olsun. O zaman $0$'da $\partial f/\partial y \ne 0$'dır, dolayısıyla $f(0, y)$'nin 1. mertebeden bir sıfırı vardır. $f$ filizi $y$'ye göre 1. mertebeden düzenlidir. @thm:wprp-preparation gereğince $0$ yakınında, sıfırı olmayan bir $u$ ile, $f = u \cdot (y - h(x))$'tir. Demek ki $f = 0$, $0$ yakınında $h$'nin grafiğidir.

*$m - 1$'den $m$'ye.* $(\partial f_i/\partial y_j)(0)$ matrisinin son sütunu $0$ değildir. Denklemleri, $0$'da $\partial f_m/\partial y_m \ne 0$ olacak biçimde numaralarız. $y' = (y_1, \dots, y_{m - 1})$ olsun. Birinci durum gereğince $f_m = 0$, $0$ yakınında $y_m = \eta(x, y')$ demektir. $i < m$ için $g_i(x, y') = f_i(x, y', \eta(x, y'))$ koyun. $f_m(x, y', \eta(x, y')) = 0$'dan $\partial \eta/\partial y_j = -(\partial f_m/\partial y_j)/(\partial f_m/\partial y_m)$ elde ederiz, dolayısıyla
$$ \frac{\partial g_i}{\partial y_j} = \frac{\partial f_i}{\partial y_j} - \frac{\partial f_i}{\partial y_m} \cdot \frac{\partial f_m/\partial y_j}{\partial f_m/\partial y_m} \quad \text{şu noktada: } 0 . $$
Bu, $(\partial f_i/\partial y_j)$'nin son sütununun katlarını öteki sütunlardan, son satır $(0, \dots, 0, \partial f_m/\partial y_m)$ olacak biçimde çıkarınca elde ettiğimiz matristir. Demek ki $(\partial f_i/\partial y_j)(0)$'ın determinantı, $\partial f_m/\partial y_m$ ile $(\partial g_i/\partial y_j)(0)$'ın determinantının çarpımıdır ve ikincisi $0$ değildir. Tümevarım varsayımı gereğince $g_1 = \dots = g_{m - 1} = 0$, $0$ yakınında bir $y' = h'(x)$ grafiğidir. Demek ki bütün denklemlerin çözümleri $h = (h', \eta(x, h'(x)))$'in grafiğidir.
:::

::: solution exr:wprp-monomials
İki tek terimliden biri $1$ ise $I = \mathcal{O}_2$ ve boyut $0$'dır. İkisi de $1$'den farklı olsun.

$\mathcal{O}_2/I$'nın boyutu sonluysa $1, z, z^2, \dots$'nin sınıfları doğrusal bağımlıdır. Demek ki sıfırdan farklı bir $p(z) = z^m \cdot (\text{tersinir})$ polinomu $I$'dadır ve $z^m \in I$'dır. $w = 0$ koyun: üreteçlerden en az biri orada $0$ değildir, dolayısıyla $a \ge 1$ ile bir $z^a$ kuvvetidir. Aynı biçimde öteki, $e \ge 1$ ile $w^e$'dir. Öteki yönde, $I = (z^a, w^e)$ olsun. Önce $w^e$'ye, sonra katsayıları $z^a$'ya böleriz. Demek ki her filiz, $I$ modülünde, $i < a$ ve $j < e$ olan $z^iw^j$ tek terimlilerinin bir bileşimidir. Bu tek terimlilerin bir bileşimi yalnızca $0$ ise $I$'dadır, çünkü $I$'nın bir elemanının her terimi $z^a$'nın ya da $w^e$'nin bir katıdır. Demek ki boyut $ae$'dir.

$\mathcal{O}_n$'de aynı akıl yürütme, üreteçlerin ya her değişkenin bir kuvvetini ya da $1$'i içerdiğini gösterir. Demek ki sonlu koboyutlu bir has ideal en az $n$ tek terimli gerektirir ve $(z_1, \dots, z_n)$'de bunlardan $n$ tane vardır. $\mathcal{O}_n$ idealinin kendisi yalnızca $1$ tek terimlisini gerektirir.
:::

::: solution exr:wprp-quartic
*Birinci terim.* Newton çokgeninin noktaları $(4, 0)$, $(2, 3)$, $(1, 5)$ ve $(0, 6)$'dır. $(0, 6)$'dan $(4, 0)$'a giden kenarın eğimi $-\frac32$'dir. $(2, 3)$ noktası onun üzerindedir, $(1, 5)$ ise yukarısındadır, çünkü kenarın $1$'deki yüksekliği $4.5$'tir. Demek ki bütün sıfırların mertebesi $\frac32$'dir ve ilk katsayılar $X^4 - 2X^2 + 1 = (X^2 - 1)^2 = 0$'ın çözümleridir. Sıfırlar $\pm z^{3/2}$ ile, her işaret iki kez olmak üzere, başlar.

*Sonraki terim.* Şöyle yazarız:
$$ W = (w^2 - z^3)^2 - 4z^5w - z^7 . $$
$z = t^4$ ve $w = t^6 + v$ koyun; burada $v$'nin $t$'ye göre mertebesi 6'dan büyüktür. O zaman $w^2 - z^3 = 2t^6v + v^2$'dir ve denklem $(2t^6v + v^2)^2 = 4t^{20}(t^6 + v) + t^{28}$'dir. En küçük terimler $4t^{12}v^2$ ve $4t^{26}$'dır, dolayısıyla $v = \pm t^7 + \cdots$'dir. $v = t^7$'yi deneriz. Sol taraf $(2t^{13} + t^{14})^2 = 4t^{26} + 4t^{27} + t^{28}$'dir. Sağ taraf $4t^{26} + 4t^{27} + t^{28}$'dir. Demek ki $h(t) = t^6 + t^7$ kesin bir çözümdür.

*Bütün sıfırlar.* $(\zeta t)^4 = t^4$ olduğundan, $\zeta^4 = 1$ için, $h(t)$ ile birlikte $h(\zeta t)$ de $W(t^4, \cdot)$'nin bir sıfırıdır. Bütün $t$'ler için $h(\zeta t) = h(t)$ ise $\zeta^6 = \zeta^7 = 1$ ve $\zeta = 1$'dir. Demek ki dört $h(\zeta t)$ sıfırı birbirinden farklıdır ve bütün sıfırlar bunlardır.

*İndirgenemezlik.* @lem:wprp-factors gereğince $\mathcal{O}_2$'de bir çarpanlara ayrılış, $W$'nin bir çarpanı olan ve derecesi 1, 2 ya da 3 olan bir $V \in \mathcal{O}_1[w]$ Weierstrass polinomu verirdi. $t$'nin yerine $it$ koyarsak $V(t^4, \cdot)$'nin sıfırlarının kümesi değişmez. Bu işlem $h(\zeta t)$'yi $h(i\zeta t)$'ye taşır, dolayısıyla dört sıfırı bir devirle permüte eder. Onun değiştirmediği kümeler yalnızca boş küme ve dördünün kümesidir. Demek ki böyle bir $V$ yoktur.
:::

::: solution exr:wprp-circle
Program, integralin yerine çember üzerindeki $N$ eşit adımın ortalama değerini koyarak, $s_m$ kuvvet toplamlarını @eq:wprp-power-sums eşitliğinden alır. Sonra @eq:wprp-newton-formulas eşitliğini kullanır.

```go file=examples/N15/weierstrass/circle.go region=circle
// Circle returns the coefficients a[1], ..., a[k] at one point z' of the
// Weierstrass polynomial of f, from N points on the circle |w| = r. Here f
// and df are the function w -> f(z', w) and its derivative.
func Circle(f, df func(complex128) complex128, k, N int, r float64) []complex128 {
    s := make([]complex128, k+1) // the power sums of the zeros
    for l := range N {
        w := cmplx.Rect(r, 2*math.Pi*float64(l)/float64(N))
        t := w * df(w) / f(w) / complex(float64(N), 0)
        for p := range s {
            s[p] += t
            t *= w
        }
    }
    a := make([]complex128, k+1)
    a[0] = 1
    for m := 1; m <= k; m++ {
        for j := range m {
            a[m] -= a[j] * s[m-j]
        }
        a[m] /= complex(float64(m), 0)
    }
    return a
}
```

$z = 0.1$'de kesin değerler, yuvarlanmış olarak, $a_1 = -0.0663694455$ ve $a_2 = 0.1988889407$'dir. Programın hataları şunlardır.

| Nokta | $a_1$'in hatası | $a_2$'nin hatası |
|---|---|---|
| 8 | $8.7 \cdot 10^{-4}$ | $2.9 \cdot 10^{-4}$ |
| 16 | $2.1 \cdot 10^{-6}$ | $2.5 \cdot 10^{-7}$ |
| 32 | $3.4 \cdot 10^{-12}$ | $7.5 \cdot 10^{-13}$ |

İki kat nokta yaklaşık iki kat doğru basamak verir. Nedeni bir geometrik seridir. $|\alpha| < 1$ için $w/(w - \alpha) = \sum_j \alpha^jw^{-j}$'nin, $w^N = 1$ olan $N$ nokta üzerindeki ortalama değeri $1 + \alpha^N + \alpha^{2N} + \cdots$'dir. İntegral $1$ verir. İki sıfırın mutlak değeri $0.446$'dır ve $0.446^{32} < 10^{-11}$'dir. $f$'nin öteki sıfırları çemberin çok dışındadır ve daha da küçük hatalar verir.
:::

::: solution exr:wprp-completion
1. @prop:wprp-ring gereğince $\mathfrak{m}_n^k$, derecesi $k$'den küçük terimi olmayan serilerden oluşur. Demek ki her $k$ için $\mathcal{O}_n/\mathfrak{m}_n^k = \mathbb{C}[z_1, \dots, z_n]/(z_1, \dots, z_n)^k$'dir. Tamlama bu halkaların ters limitidir. @prop:acmp-power-series gereğince o, $\hat{\mathcal{O}}_n$'dir. @thm:wprp-noetherian gereğince $\mathcal{O}_n$ halkası bir yerel Noether halkasıdır, dolayısıyla $\mathfrak{m}_n$ onun Jacobson radikalidir. @prop:flt-completion gereğince $\hat{\mathcal{O}}_n$, $\mathcal{O}_n$ üzerinde sadık düzdür.
2. $A$'nın $p$ satırı ve $q$ sütunu olsun ve $M = A\mathcal{O}_n^q \subseteq \mathcal{O}_n^p$ olsun. $\hat x$ formal bir çözüm olsun. Her $k$ için $x_k$, $\hat x$'in derecesi $k$'den küçük kısımlarının vektörü olsun. Bunlar polinomlardır. O zaman $b - Ax_k = A(\hat x - x_k)$'nin, derecesi $k$'den küçük terimi yoktur, dolayısıyla $\mathfrak{m}_n^k\mathcal{O}_n^p$'dedir. O hâlde her $k$ için $b \in M + \mathfrak{m}_n^k\mathcal{O}_n^p$'dir. @cor:acmp-embeds gereğince $b \in M$'dir.
3. $\mathcal{O}_1$'de $x_1 - x_2 = 0$ denklemini alın ve $h = \sum_k k! \, z^k$ ile $\hat x = (h, h)$ olsun. Bu seri yalnızca $z = 0$ için yakınsar. @prop:wprp-formal içinde, $fh = g$ ve $f \ne 0$ ile bir $h$ bilinmeyeni vardır ve çözüm tek türlü belirlidir. Demek ki formal çözüm yakınsak çözümdür.
:::

::: solution exr:wprp-closed-field
*Bir cisim.* İki Puiseux serisi, ortak bir $t = z^{1/d}$ kökünün fonksiyonlarıdır. Böyle bakıldığında küçük $t \ne 0$ için holomorfturlar ve $0$'da en fazla bir kutupları vardır. Toplamın ve çarpımın bu özelliği vardır; $h \ne 0$ için $1/h$'nin de vardır, çünkü tersinir bir $u$ ile $h = t^mu$'dur.

*Polinomların sıfırları.* $m \ge 1$ ve yakınsak $\alpha_j$ Puiseux serileriyle $p(w) = w^m + \alpha_1w^{m - 1} + \dots + \alpha_m$ olsun. $d$'yi, bütün $\alpha_j$'ler yukarıdaki gibi $t = z^{1/d}$'nin fonksiyonları olacak biçimde seçin. $N \ge 0$'ı, her $t^{jN}\alpha_j$, $t = 0$ yakınında holomorf olacak ve oradaki değeri $0$ olacak biçimde seçin. O zaman
$$ t^{mN}p(t^{-N}v) = v^m + t^N\alpha_1v^{m - 1} + t^{2N}\alpha_2v^{m - 2} + \dots + t^{mN}\alpha_m $$
$t$'ye göre filizlerin $\mathcal{O}_1$ halkası üzerinde, $v$'ye göre bir Weierstrass polinomudur. @thm:wprp-noetherian ve @lem:wprp-factors gereğince, derecesi bir $e \ge 1$ olan bir Weierstrass polinomu onun indirgenemez bir çarpanıdır. @thm:wprp-puiseux gereğince bu çarpanın bir $v = h(t^{1/e})$ sıfırı vardır. Demek ki $w = t^{-N}h(t^{1/e})$, $p$'nin bir sıfırıdır. Bu, $z$'ye göre, paydası $de$ olan yakınsak bir Puiseux serisidir.
:::

::: solution exr:wprp-determinacy
*Adım 1.* $\mu = 0$ olsun. O zaman $J = \mathcal{O}_n$'dir ve en az bir $i$ için $\partial_if(0) \ne 0$'dır. @thm:hsev-inverse gereğince, $f$ $i$ numaralı yerde olmak üzere, $\psi(z) = (z_1, \dots, f(z), \dots, z_n)$'nin $0$ yakınında holomorf bir $\varphi$ tersi vardır. O zaman $f \circ \varphi = z_i$ bir polinomdur.

$\mu \ge 1$ olsun. O zaman $J \ne \mathcal{O}_n$'dir, dolayısıyla bütün $\partial_if(0) = 0$'dır. $V_k = (\mathfrak{m}_n^k + J)/J$ olsun; bu, $V_0 = \mathcal{O}_n/J$'nin alt uzaylarının azalan bir dizisidir. $V_{k + 1} = V_k$ ise $\mathfrak{m}_nV_k = V_k$'dir ve @thm:jrad-nakayama gereğince $V_k = 0$'dır. Demek ki boyut, $0$ olana kadar her adımda azalır. $\mu$ ile başlar, dolayısıyla $V_\mu = 0$ ve $\mathfrak{m}_n^\mu \subseteq J$'dir. O zaman $\mathfrak{m}_n^{2\mu + 1} = \mathfrak{m}_n \cdot \mathfrak{m}_n^\mu \cdot \mathfrak{m}_n^\mu \subseteq \mathfrak{m}_nJ^2$'dir.

*Adım 2.* $g - f$ filizinin, derecesi $2\mu + 1$'den küçük terimi yoktur, dolayısıyla @prop:wprp-ring gereğince $g - f \in \mathfrak{m}_n^{2\mu + 1} \subseteq \mathfrak{m}_nJ^2$'dir. $\partial_if \, \partial_jf$ çarpımları $J^2$'yi üretir. Demek ki $H_{ij} \in \mathfrak{m}_n$ ile $g - f = \sum_{i, j} \partial_if \, \partial_jf \, H_{ij}$'dir.

*Adım 3.* $y$'ye göre Taylor formülü şudur:
$$ f(z + y) = f(z) + \sum_j \partial_jf(z) \, y_j + \sum_{a, b} y_ay_b \, q_{ab}(z, y) $$
burada $q_{ab}$ fonksiyonları $(0, 0)$ yakınında holomorftur, çünkü $y$'ye göre derecesi en az 2 olan terimler $y_ay_b$ çarpımlarının idealindedir. $y_j = \sum_i \partial_if(z) \, Y_{ij}$ koyun. O zaman
$$ f(z + y) - f(z) = \sum_{i, j} \partial_if \, \partial_jf \, \left( Y_{ij} + \sum_{a, b} Y_{ia}Y_{jb} \, q_{ab}(z, y) \right) . $$
Demek ki bütün $i, j$'ler için şu geçerliyse $f(z + y) = g(z)$ geçerlidir:
$$ Y_{ij} + \sum_{a, b} Y_{ia}Y_{jb} \, q_{ab}\Big( z, \Big( \sum_c \partial_cf(z) \, Y_{ce} \Big)_e \Big) = H_{ij}(z) . $$
Bunlar, $n^2$ tane $Y_{ij}$ bilinmeyeni için, $(z, Y) = (0, 0)$ yakınında holomorf $n^2$ denklemdir. $H_{ij}(0) = 0$ olduğundan $(0, 0)$'da iki taraf da $0$'dır. İkinci terim $Y$'ye göre ikinci dereceden olduğundan, $(0, 0)$'da $Y$'ye göre türev birim dönüşümdür. Kapalı fonksiyon teoremi (@thm:hsev-inverse) gereğince $Y(0) = 0$ olan holomorf bir $Y(z)$ çözümü vardır.

$y_j = \sum_i \partial_if \, Y_{ij}$ ile $\varphi(z) = z + y(z)$ koyun. $\partial_if$ ve $Y_{ij}$'nin ikisi de $0$'da $0$'dır, dolayısıyla $y$'nin mertebesi en az 2'dir ve $\varphi'(0)$ birim dönüşümdür. @thm:hsev-inverse gereğince $\varphi$, $0$ yakınında holomorf bir koordinat değişimidir. $f \circ \varphi = g$'yi sağlar.

Daha keskin bir sonuç, $\mu + 1$. dereceden Taylor polinomunun yettiğini söyler. Bu, L. Nicolaescu'nun notlarında Teorem 9.3.3'tür [@nicolaescu2013]. Oradaki ispat farklıdır: bir vektör alanının akışını kullanır.
:::

::: solution exr:wprp-lean-division
$WH$'de $X^{j + k}$'deki katsayıları karşılaştırın. $W_k = 1$ olan terim $H_j$'dir, öteki terimler ise $i < k$ ve $W_i \in I$ ile $W_iH_{j + k - i}$'dir ya da $0$'dır. Demek ki $H_j = -\sum_{i < k} W_iH_{j + k - i}$'dir. $H$'nin bütün katsayıları $I^m$'deyse bu denklem gereğince $I^{m + 1}$'dedir. Tümevarımla her katsayı $I$'nın bütün kuvvetlerindedir, dolayısıyla $0$'dır.

```lean
import Mathlib.RingTheory.Ideal.Operations
import Mathlib.RingTheory.PowerSeries.Basic

open PowerSeries Finset

theorem quotient_unique {R : Type*} [CommRing R] (I : Ideal R)
    (hI : ⨅ m : ℕ, I ^ m = ⊥) (k : ℕ) (W H : PowerSeries R)
    (h1 : coeff k W = 1) (hlt : ∀ i < k, coeff i W ∈ I)
    (hgt : ∀ i, k < i → coeff i W = 0)
    (h0 : ∀ j, coeff (j + k) (W * H) = 0) : H = 0 := by
  have key : ∀ m j, coeff j H ∈ I ^ m := by
    intro m
    induction m with
    | zero => intro j; simp
    | succ m ih =>
      intro j
      have h := h0 j
      rw [coeff_mul, ← add_sum_erase _ _ (a := (k, j))
        (by simp [add_comm]), h1, one_mul] at h
      rw [eq_neg_of_add_eq_zero_left h]
      refine neg_mem (sum_mem fun p hp => ?_)
      obtain ⟨hne, hp⟩ := mem_erase.1 hp
      have hs := mem_antidiagonal.1 hp
      rcases lt_trichotomy p.1 k with hl | he | hg
      · rw [pow_succ']
        exact Ideal.mul_mem_mul (hlt _ hl) (ih _)
      · exact absurd (Prod.ext he (by simp; omega)) hne
      · rw [hgt _ hg, zero_mul]
        exact zero_mem _
  ext j
  have : coeff j H ∈ ⨅ m : ℕ, I ^ m := by
    rw [Ideal.mem_iInf]
    exact fun m => key m j
  rw [hI] at this
  simpa using this
```
İspat Mathlib ile derlenir. $r$'nin derecesi $k$'den küçük olmak üzere $WH = r$ için `h0` varsayımı geçerlidir. $R = \mathcal{O}_{n - 1}$ ya da formal seriler halkası ve $I$ onun maksimal ideali olduğunda bu, bu bölümdeki tekliktir.
:::
