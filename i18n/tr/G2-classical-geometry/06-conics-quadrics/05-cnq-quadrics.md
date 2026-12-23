---
title: Uzayda kuadrikler
source: content/G2-classical-geometry/06-conics-quadrics/05-cnq-quadrics.md
source_hash: "fad9ef13"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^2/4 + z^2 = 1$ elipsini $z$ ekseni etrafında döndürün. Kapalı bir yüzey elde edersiniz: $(x^2 + y^2)/4 + z^2 = 1$. $x^2 - z^2 = 1$ hiperbolünü aynı eksen etrafında döndürürseniz beli olan bir yüzey elde edersiniz: $x^2 + y^2 - z^2 = 1$. Her iki denklemin de üç değişkende derecesi $2$'dir. @sec:cnq-affine içindeki yöntem, bir değişken daha olan bütün bu denklemler için çalışır: matrisler $3 \times 3$ ve $4 \times 4$ boyutuna çıkar, türlerin listesi dokuzdan on yediye çıkar.

::: definition def:cnq-quadric (Kuadrik)
$x = (x_1, x_2, x_3)$ değişkenlerinde, sıfırdan farklı bir çarpan farkıyla alınan şu biçimdeki bir polinoma **kuadrik** (quadric) denir:
$$ q(x) = x^{\mathsf T} A x + 2 b^{\mathsf T} x + c $$
Burada $A \ne 0$ simetrik bir $3 \times 3$ matris, $b \in \mathbb{R}^3$ bir vektör ve $c$ bir sayıdır. Kuadriğin matrisi şu simetrik $4 \times 4$ matristir:
$$ \hat A = \begin{pmatrix} A & b \\ b^{\mathsf T} & c \end{pmatrix} , $$
ve $\hat x = (x_1, x_2, x_3, 1)$ için $q(x) = \hat x^{\mathsf T} \hat A \hat x$ eşitliği geçerlidir. $q$'nun sıfırlarının kümesi $Z(q)$, kuadriğin noktalarının kümesidir.
:::

::: lean def:cnq-quadric
:::

Uzayın $x = M x' + t$ afin dönüşümü, matrisleri $\hat M^{\mathsf T} \hat A \hat M$ ve $M^{\mathsf T} A M$ olarak değiştirir. Hesap @eq:cnq-change için yapılanla aynıdır. Bu yüzden Sylvester'in eylemsizlik yasası düzlemdekiyle aynı değişmezi verir. $q$'nun işaretini @sec:cnq-affine içindeki kurala göre seçeriz ve iki imzaya $q$'nun imza çifti deriz.

::: theorem thm:cnq-quadric-classification (Kuadriklerin afin sınıflandırması) {lean="none: the proof is long and is left to a later pass"}
Her kuadrik için, onu sıfırdan farklı bir çarpan farkıyla tablodaki on yedi kuadrikten tek birine taşıyan bir afin dönüşüm vardır. İki kuadrik, aynı kuadriğe ancak ve ancak imza çiftleri aynıysa taşınır.

| | Normal biçim | Noktalar | $A$'nın imzası | $\hat A$'nın imzası |
| --- | --- | --- | --- | --- |
| 1 | $x^2 + y^2 + z^2 - 1$ | elipsoit | $(3, 0)$ | $(3, 1)$ |
| 2 | $x^2 + y^2 + z^2 + 1$ | yok | $(3, 0)$ | $(4, 0)$ |
| 3 | $x^2 + y^2 - z^2 - 1$ | tek kanatlı hiperboloit | $(2, 1)$ | $(2, 2)$ |
| 4 | $x^2 + y^2 - z^2 + 1$ | iki kanatlı hiperboloit | $(2, 1)$ | $(3, 1)$ |
| 5 | $x^2 + y^2 + z^2$ | tek nokta | $(3, 0)$ | $(3, 0)$ |
| 6 | $x^2 + y^2 - z^2$ | koni | $(2, 1)$ | $(2, 1)$ |
| 7 | $x^2 + y^2 - z$ | eliptik paraboloit | $(2, 0)$ | $(3, 1)$ |
| 8 | $x^2 - y^2 - z$ | hiperbolik paraboloit | $(1, 1)$ | $(2, 2)$ |
| 9 | $x^2 + y^2 - 1$ | eliptik silindir | $(2, 0)$ | $(2, 1)$ |
| 10 | $x^2 + y^2 + 1$ | yok | $(2, 0)$ | $(3, 0)$ |
| 11 | $x^2 - y^2 - 1$ | hiperbolik silindir | $(1, 1)$ | $(2, 1)$ |
| 12 | $x^2 + y^2$ | tek doğru | $(2, 0)$ | $(2, 0)$ |
| 13 | $x^2 - y^2$ | birbirini kesen iki düzlem | $(1, 1)$ | $(1, 1)$ |
| 14 | $x^2 - y$ | parabolik silindir | $(1, 0)$ | $(2, 1)$ |
| 15 | $x^2 - 1$ | paralel iki düzlem | $(1, 0)$ | $(1, 1)$ |
| 16 | $x^2 + 1$ | yok | $(1, 0)$ | $(2, 0)$ |
| 17 | $x^2$ | çift düzlem | $(1, 0)$ | $(1, 0)$ |
:::

::: proof
Spektral teorem gereğince bir dönme, $A$'yı köşegen yapar: $\operatorname{diag}(\lambda_1, \lambda_2, \lambda_3)$. Sıfırdan farklı özdeğerler başa alınır. Sonra $\lambda_k \ne 0$ olan her $x_k$ değişkeninde kareyi tamamlarız. Her eksenin ölçeklenmesi, sıfırdan farklı her $\lambda_k$'yı $\pm 1$ yapar.

$A$'nın rankı $3$ ise $\pm x^2 \pm y^2 \pm z^2 + k$ elde ederiz. $q$'nun işareti değiştirilip eksenler sıralandıktan sonra işaretler $+ + +$ ya da $+ + -$ olur. $k \ne 0$ iken $1/|k|$ ile ölçeklemek 1'den 6'ya kadar olan satırları verir. $A$'nın rankı $2$ ise $\pm x^2 \pm y^2 + 2 \beta z + k$ elde ederiz. $\beta \ne 0$ ise $z$ yönünde bir öteleme $k$'yi yok eder, $z$'nin ölçeklenmesi ise 7. ya da 8. satırı verir. $\beta = 0$ ise 9'dan 13'e kadar olan satırları elde ederiz. $A$'nın rankı $1$ ise $x^2 + 2 \beta_2 y + 2 \beta_3 z + k$ elde ederiz. $(y, z)$ düzleminde bir dönme, $(\beta_2, \beta_3)$ vektörünü $\beta = (\beta_2^2 + \beta_3^2)^{1/2}$ olmak üzere $(\beta, 0)$ vektörüne çevirir. $\beta \ne 0$ ise $y$ yönünde bir öteleme ve bir ölçekleme 14. satırı verir. $\beta = 0$ ise 15'ten 17'ye kadar olan satırları elde ederiz.

Tablodaki imzalar, @thm:cnq-affine-classification ispatındaki gibi okunabilir. On yedi çift birbirinden farklıdır, bu yüzden hiçbir afin dönüşüm bir satırı başka bir satıra taşımaz. Düzlemdeki gibi, imza çifti verilen bir kuadrik, o imza çiftinin satırına taşınır.
:::

Bir afin dönüşümün 1. satıra taşıdığı kuadrik bir **elipsoit** (ellipsoid), 3. satıra taşıdığı kuadrik bir **tek kanatlı hiperboloit** (hyperboloid of one sheet), 4. satıra taşıdığı kuadrik bir **iki kanatlı hiperboloit** (hyperboloid of two sheets) olur. 7. satıra taşınan kuadrik bir **eliptik paraboloit** (elliptic paraboloid), 8. satıra taşınan kuadrik bir **hiperbolik paraboloit** (hyperbolic paraboloid) olur. Bunlar gerçek noktaları olan ve $\det \hat A \ne 0$ koşulunu sağlayan beş satırdır ve @fig:cnq-quadrics içindeki resim bunları gösterir. Öbür satırlar koniler, @thm:cnq-affine-classification içindeki koniklerin üzerindeki silindirler ve düzlem çiftleridir. 9, 11 ve 14. satırlar sırasıyla **eliptik silindir** (elliptic cylinder), **hiperbolik silindir** (hyperbolic cylinder) ve **parabolik silindir**dir (parabolic cylinder).

::: figure fig:cnq-quadrics {fig=g2-cnq-quadrics width=1.0}
Gerçek noktaları olan beş dejenere olmayan kuadrik. Her yüzeyin üzerinde bir eğri ağı vardır. Üstte: bir elipsoit, bir tek kanatlı hiperboloit ve bir iki kanatlı hiperboloit. Altta: bir eliptik paraboloit ve bir hiperbolik paraboloit.
:::

Bir düzlem bir kuadriği bir konik boyunca keser ya da kuadrik düzlemi içerir: $x = p + s u + t v$ ifadesini $q$ içine koyarsanız $s$ ve $t$ cinsinden derecesi en çok $2$ olan bir polinom elde edersiniz. Örneğin $z = h$ düzlemleri $x^2 + y^2 - z^2 = 1$ hiperboloidini çemberler boyunca, $y = 0$ düzlemi ise $x^2 - z^2 = 1$ hiperbolü boyunca keser. $z = x^2 - y^2$ hiperbolik paraboloidine eyer de denir. $x = (u - v)/\sqrt2$, $y = (u + v)/\sqrt2$ dönmesi $x^2 - y^2$ ifadesini $-2uv$ yapar, bu yüzden $z = xy$ eyeri de 8. satırdadır.

::: example ex:cnq-quadric-type (Bir kuadriğin türü)
$q = x^2 + 2y^2 + 2yz + 2z^2 - 4x + 3$ olsun. $A$'nın $y$ ve $z$ değişkenlerine ait bloğunun satırları $(2, 1)$ ve $(1, 2)$'dir. Özdeğerleri $3$ ve $1$'dir, bu yüzden $A$'nın imzası $(3, 0)$'dır. Merkez $A t = -b = (2, 0, 0)$ denklemini sağlar, yani $t = (2, 0, 0)$ olur ve $q(t) = 4 - 8 + 3 = -1$ bulunur. Merkez etrafında $q = x'^{\mathsf T} A x' - 1$ olur ve $q$ bir elipsoittir.
:::

## Kuadrikler üzerindeki doğrular

Bir silindir ve bir koni doğruların birleşimidir. @fig:cnq-quadrics içindeki beş yüzeyden ikisi, iki yönde eğri olmalarına rağmen doğrular da içerir.

::: definition def:cnq-ruling (Doğrular ailesi)
$\mathbb{R}^3$ içindeki bir $S$ yüzeyinde, $S$'nin her noktası ailenin tek bir doğrusu üzerinde olacak biçimde $S$ içindeki doğrulardan oluşan bir aileye $S$'nin bir **doğrular ailesi** (ruling) denir.
:::

::: lean def:cnq-ruling
:::

::: theorem thm:cnq-rulings (İki doğrular ailesi) {lean="none: this library has not stated it yet"}
$x^2 + y^2 - z^2 = 1$ tek kanatlı hiperboloidinin ve $z = xy$ eyerinin her birinin iki doğrular ailesi vardır. Her yüzeyin her noktasından yüzeyin tam iki doğrusu geçer, her aileden bir tane.
:::

::: proof
Önce eyer. Her $\lambda \in \mathbb{R}$ için $x = \lambda$, $z = \lambda y$ doğrusu yüzeyin içindedir. $(x_0, y_0, x_0 y_0)$ noktası $\lambda = x_0$ olan doğru üzerindedir ve başka hiçbir doğru üzerinde değildir. $y = \mu$, $z = \mu x$ doğruları da aynı biçimde davranır. Şimdi yüzeyin içinde herhangi bir $p + t v$ doğrusu alalım. O zaman her $t$ için $p_3 + t v_3 = (p_1 + t v_1)(p_2 + t v_2)$ olur ve $t^2$'nin katsayısı $v_1 v_2 = 0$ verir. $v_1 = 0$ ise doğru bir $x = \lambda$ düzleminin içindedir ve o düzlemin $z = \lambda y$ doğrusudur. $v_2 = 0$ ise doğru ikinci ailenin bir doğrusudur.

Şimdi hiperboloit. Uzayın bir noktasını $w \in \mathbb{R}^2$ için $(w, z)$ diye yazalım ve $J$, $\mathbb{R}^2$'nin $\pi/2$ kadar dönmesi olsun. Yatay bir $(w + t u, z)$ doğrusu yüzeyin içinde değildir, çünkü $|w + t u|^2 - z^2$ ifadesinin $t^2$ katsayısı $|u|^2 \ne 0$'dır. Bu yüzden $(w, z)$ noktasından geçen her doğruyu $(w + t u, z + t)$ biçiminde yazabiliriz ve bu doğru üzerinde şu eşitlik geçerlidir:
$$ |w + t u|^2 - (z + t)^2 - 1 = \bigl( |w|^2 - z^2 - 1 \bigr) + 2t (w \cdot u - z) + t^2 \bigl( |u|^2 - 1 \bigr) . $$
$(w, z)$ yüzeyin içinde olsun. O zaman doğru, ancak ve ancak $|u| = 1$ ve $w \cdot u = z$ ise yüzeyin içindedir. $|w|^2 = 1 + z^2 > z^2$ olduğundan, $u$-düzleminin $w \cdot u = z$ doğrusunun $0$'a uzaklığı $|z| / |w| < 1$'dir. Bu yüzden doğru birim çemberi iki noktada keser:
$$ u_{\pm} = \frac{z w \pm J w}{1 + z^2} . $$
Gerçekten $w \cdot u_{\pm} = z |w|^2 / (1 + z^2) = z$ ve $|u_{\pm}|^2 = (z^2 + 1) |w|^2 / (1 + z^2)^2 = 1$ olur. Böylece yüzeyin her noktasından yüzeyin tam iki doğrusu geçer.

Şimdi doğrular ailelerine geçelim. $R_\varphi$, $\mathbb{R}^2$'nin $\varphi$ kadar dönmesi olsun. Bel çemberinin $(\cos\varphi, \sin\varphi, 0)$ noktasından geçen ve yönü $(-\sin\varphi, \cos\varphi, 1)$ olan doğruya $L_\varphi$, yönü $(\sin\varphi, -\cos\varphi, 1)$ olan doğruya $M_\varphi$ diyelim. $L_\varphi$'nin $z$ yüksekliğindeki noktası $(R_\varphi(1, z), z)$, $M_\varphi$'nin $z$ yüksekliğindeki noktası $(R_\varphi(1, -z), z)$'dir. İkisi de yüzeyin içindedir, çünkü $|(1, \pm z)|^2 = 1 + z^2$. Yüzeyin bir $(w, z)$ noktası için $|w|^2 = 1 + z^2$ olduğundan, $(1, z)$ vektörünü $w$ vektörüne taşıyan tek bir $R_\varphi$ dönmesi vardır ve nokta tek bir $L_\varphi$ doğrusu üzerindedir. Böylece $L_\varphi$ doğruları bir doğrular ailesi oluşturur, aynı biçimde $M_\varphi$ doğruları da ikinci bir doğrular ailesi oluşturur. Hiçbir $L_\varphi$ doğrusu bir $M_\psi$ doğrusu değildir: ikisi de $z = 0$ düzlemini tek noktada keser, bu yüzden $\psi = \varphi$ olur ve yönleri farklıdır. Yüzeyin her noktasından tam iki doğru geçtiği için bunlar, yüzeyin $L_\varphi$ ve $M_\psi$ doğrularıdır.
:::

@fig:cnq-rulings içindeki resim iki doğrular ailesini de gösterir. Hiperboloidin aynı ailesinden iki doğru hiçbir zaman kesişmez. Farklı ailelerden iki doğru ise kesişir ya da paraleldir (@exr:cnq-ruling-meet).

::: figure fig:cnq-rulings {fig=g2-cnq-rulings width=1.0}
Kuadrikler üzerindeki doğrular. (a) $x^2 + y^2 - z^2 = 1$ hiperboloidinin her doğrular ailesinden, bel çemberinin eşit aralıklı noktalarından geçen on altı doğru. (b) $z = xy$ eyeri üzerindeki $x = \lambda$, $z = \lambda y$ ve $y = \mu$, $z = \mu x$ doğruları.
:::

Bir elipsoit sınırlı olduğu için hiçbir doğru içermez. Bir iki kanatlı hiperboloit ve bir eliptik paraboloit de hiçbir doğru içermez (@exr:cnq-no-lines).

::: check chk:cnq-quadrics
1. $x^2 + y^2 - z^2 - 2z$ kuadriğinin afin türünü bulun.
2. $z = xy$ eyerinin $(1, 1, 1)$ noktasından geçen iki doğrusunu bulun.
3. @thm:cnq-quadric-classification içindeki tablonun hangi satırlarında $\det \hat A > 0$ olur?
:::
