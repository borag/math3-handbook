---
title: "Kübikler"
source: content/G7-algebraic-varieties/06-plane-curves/07-pcrv-cubics.md
source_hash: "ed256cc6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üç terimli kübikler

Bir kübiğin on katsayısı, tersinir bir matrisin dokuz elemanı vardır. Bu yüzden geriye bir sayının kalmasını ve kübiklerin, pürüzsüz koniklerin tersine, tek bir normal formunun olmamasını bekleriz. Hangi biçime ulaşabiliriz?

::: example ex:pcrv-fermat-weierstrass (Fermat kübiğinin başka bir biçimi)
$\operatorname{char} k \ne 2, 3$ ve $F = x^3 + y^3 + z^3$ olsun. $[1 : -1 : 0]$ noktası, teğeti $x + y = 0$ olan bir büküm noktasıdır. $u = x + y$ ve $v = x - y$ koyun. O zaman $x^3 + y^3 = \frac{1}{4}(u^3 + 3uv^2)$'dir, dolayısıyla
$$ F = \tfrac{3}{4}uv^2 + \tfrac{1}{4}u^3 + z^3 . $$
$u = -\frac{4}{3}w$ ile bu, $F = -\bigl(v^2w - z^3 + \frac{16}{27}w^3\bigr)$ olur. Demek ki eğri $v^2w = z^3 - \frac{16}{27}w^3$'tür. Büküm noktası sonsuza taşınmıştır.
:::

::: theorem thm:pcrv-cubics (Kübiklerin normal formu) {lean="none: this library has only one direction of the smoothness criterion, not the normal form"}
$\operatorname{char} k \ne 2, 3$ olsun. $F$ indirgenemez bir kübik olsun.

1. Projektif bir koordinat değişikliğinden ve bir sabitle çarpmadan sonra
$$ F = y^2z - x^3 - axz^2 - bz^3 \qquad \text{burada } a, b \in k . $$ {#eq:pcrv-normal-cubic}
2. Bütün $a, b \in k$ için @eq:pcrv-normal-cubic formu indirgenemezdir. Ancak ve ancak $4a^3 + 27b^2 \ne 0$ ise pürüzsüzdür.
3. Pürüzsüz olmayan indirgenemez bir kübiğin tek bir tekil noktası vardır, bu da bir düğüm ya da bir sivri noktadır. Düğümse, bir koordinat değişikliğinden ve bir sabitle çarpmadan sonra $F$, $y^2z - x^3 - x^2z$ olur. Sivri noktaysa, $F$ bu yolla $y^2z - x^3$ olur.
:::

@fig:pcrv-cubics olası gerçek şekilleri gösterir.

::: figure fig:pcrv-cubics {fig=g7-pcrv-cubics width=0.95}
$4a^3 + 27b^2$'nin değerleriyle birlikte dört gerçek $y^2 = x^3 + ax + b$ kübiği. Soldan başlayarak $(a, b)$ sırasıyla $(-3, 1)$, $(-3, 3)$, $(-3, 2)$ ve $(0, 0)$'dır. İlk ikisi pürüzsüzdür, üçüncünün bir düğümü, sonuncunun bir sivri noktası vardır.
:::

::: proof
*1'in pürüzsüz durumu.* $F$ pürüzsüz olsun. @cor:pcrv-flex gereğince bir büküm noktası vardır. Büküm noktasının $[0 : 1 : 0]$ ve teğetinin $z = 0$ olduğu koordinatlar seçin. $F$ indirgenemez olduğundan $z$, $F$'yi bölmez. Demek ki $F(x, y, 0)$, derecesi $3$ olan, sıfırdan farklı ve $x = 0$'da mertebesi $3$ olan bir sıfırı bulunan bir formdur, yani $c \ne 0$ ile $F(x, y, 0) = cx^3$'tür. Öteki bütün terimler $z$ içerir. $y = 1$ afin parçasında $F$'nin orijindeki doğrusal kısmı, $z$'nin $0$ olmayan bir katıdır. Demek ki $y^2z$ teriminin bir $\alpha \ne 0$ katsayısı vardır ve
$$ F = \alpha y^2z + yz(\beta x + \gamma z) + cx^3 + c_1x^2z + c_2xz^2 + c_3z^3 . $$
$y$'nin yerine $y - (\beta x + \gamma z)/(2\alpha)$ koyun. Bu, $yz$'li terimleri yok eder ve yalnızca $c_1, c_2, c_3$'ü değiştirir. $x$'in yerine $x - c_1z/(3c)$ koyun. Bu, $x^2z$ terimini yok eder. Artık $F = \alpha y^2z + cx^3 + c_2'xz^2 + c_3'z^3$'tür. $z$'nin yerine $-(c/\alpha)z$ koyun ve $-c$'ye bölün. Bu, @eq:pcrv-normal-cubic formunu verir.

*2'nin ispatı.* $z$ formu bölmediğinden, @eq:pcrv-normal-cubic formunun bir çarpanlara ayrılışı $f = y^2 - x^3 - ax - b$'ninkini verir (@lem:pvar-homogenization). $k[x]$ üzerinde $y$'nin bir polinomu olarak $f$, derecesi $2$ olan monik bir polinomdur. Aşikâr olmayan bir çarpanlara ayrılış, $g \in k[x]$ ve $g^2 = x^3 + ax + b$ ile $(y - g)(y + g)$ olurdu. Ama $g^2$'nin derecesi çift sayıdır. Demek ki form indirgenemezdir.

$z = 0$ için $x^3 = 0$ elde ederiz, dolayısıyla $[0 : 1 : 0]$ sonsuzdaki biricik noktadır. $y^2z$ terimi nedeniyle pürüzsüzdür. Afin düzlemde $c(x) = x^3 + ax + b$ olsun. $f$'nin türevleri $2y$ ve $-c'(x)$'tir. Demek ki tekil bir nokta, $c(r) = c'(r) = 0$ olan, yani $r$'nin $c$'nin katlı bir kökü olduğu bir $(r, 0)$ noktasıdır. $r$ katlı bir kökse, köklerin toplamı $0$ olduğundan, $c = (x - r)^2(x + 2r)$'dir. Demek ki
$$ a = -3r^2 , \qquad b = 2r^3 , \qquad 4a^3 + 27b^2 = -108r^6 + 108r^6 = 0 . $$ {#eq:pcrv-multiple-root}
Tersine, $4a^3 + 27b^2 = 0$ olsun. $a = 0$ ise $b = 0$'dır ve $r = 0$ katlı bir köktür. $a \ne 0$ ise $r = -3b/(2a)$ koyun. $27b^2 = -4a^3$ olduğundan $r^2 = 9b^2/(4a^2) = -a/3$'tür ve $2r^3 = 2r \cdot r^2 = b$'dir. Demek ki $a = -3r^2$ ve $b = 2r^3$'tür ve $r$, $c = (x - r)^2(x + 2r)$'nin katlı bir köküdür. Bu, 2'yi ispatlar.

*3'ün ispatı.* $F$, $p$'de tekil olsun. $q$ ikinci bir tekil nokta olsaydı, $2 + 2 > 3$ olduğundan @prop:pcrv-lines gereğince $p$ ve $q$'dan geçen doğru bir bileşen olurdu. Ama $F$ indirgenemezdir ve derecesi $3$'tür. Demek ki $p$ biricik tekil noktadır. $p$'yi $[0 : 0 : 1]$'e koyun. $z^3$, $xz^2$, $yz^2$ terimleri bulunmaz, dolayısıyla
$$ F = z\,Q(x, y) + B(x, y) , \qquad \deg Q = 2 , \quad \deg B = 3 . $$
$Q = 0$ ise $F = B$ üç doğrusal formun çarpımıdır (@prop:pvar-line-hypersurface), bu bir çelişkidir. Demek ki $p$ çift katlı bir noktadır. $Q$ formunun iki farklı doğrusal çarpanı ya da çift katlı bir doğrusal çarpanı vardır ve $x$ ile $y$'nin doğrusal bir değişikliğinden sonra $Q$, $xy$ ya da $y^2$'dir.

$Q = xy$ ve $B = \alpha x^3 + \beta x^2y + \gamma xy^2 + \delta y^3$ olsun. $z$'nin yerine $z - \beta x - \gamma y$ koyun. O zaman $F = xyz + \alpha x^3 + \delta y^3$'tür. Burada $\alpha \ne 0$ ve $\delta \ne 0$'dır, çünkü aksi hâlde $y$ ya da $x$, $F$'yi böler. $x$ ve $y$'yi $\alpha$ ve $\delta$'nın küpköklerine bölüp $z$'yi ölçekleyerek $F = xyz + x^3 + y^3$ elde ederiz. Demek ki düğümü olan bütün indirgenemez kübikler, koordinat değişikliği farkıyla, aynı eğridir. $y^2z - x^3 - x^2z$ kübiği bunlardan biridir: 2'deki gibi indirgenemezdir ve $[0 : 0 : 1]$'deki en düşük dereceli kısmı $y^2 - x^2$'dir.

$Q = y^2$ ve $B$ önceki gibi olsun. O zaman $\alpha \ne 0$'dır, çünkü aksi hâlde $y$, $F$'yi böler. $x$'in yerine $x - \beta y/(3\alpha)$ koyun. Bu, $x^2y$ terimini yok eder. $z$'nin yerine, $z$ eksi $x$ ile $y$'nin bir doğrusal bileşimini koyun. Bu, $xy^2$ ve $y^3$'ü yok eder. Demek ki $F = y^2z + \alpha x^3$'tür ve $z$'nin yerinde $-\alpha z$ ile $-\alpha(y^2z - x^3)$ elde ederiz. $z = 1$ afin parçasında bu, $y^2 = x^3$'tür, dolayısıyla $p$ bir sivri noktadır.

*1'in tekil durumu.* Sivri noktalı kübik, $a = b = 0$ ile @eq:pcrv-normal-cubic formundadır. $y^2z - x^3 - x^2z$'de $x$'in yerine $x - \frac{1}{3}z$ koyun. Şu
$$ \left(x - \tfrac{1}{3}\right)^3 + \left(x - \tfrac{1}{3}\right)^2 = x^3 - \tfrac{1}{3}x + \tfrac{2}{27} , $$ {#eq:pcrv-node-normal}
eşitliğinden, $a = -\frac{1}{3}$ ve $b = \frac{2}{27}$ ile normal formu elde ederiz.
:::

Kontrol olarak, @eq:pcrv-node-normal eşitliğindeki sayılar $4a^3 + 27b^2 = -\frac{4}{27} + \frac{4}{27} = 0$ verir. Demek ki tek bir normal form iki tekil kübiği de kapsar: $a = b = 0$ için bir sivri noktası, $4a^3 + 27b^2 = 0$ olan öteki bütün $a, b$ için bir düğümü vardır, çünkü o zaman @eq:pcrv-multiple-root içinde $r \ne 0$ ve $u = x - r$ ile $y^2 = 3ru^2 + u^3$'tür.

$-(4a^3 + 27b^2)$ sayısı $x^3 + ax + b$ polinomunun diskriminantıdır (@def:cgal-discriminant). Üç farklı gerçek kök için pozitiftir ve gerçek eğrinin, @fig:pcrv-cubics içindeki birinci resimdeki gibi, iki parçası vardır.

## Normal formun söylemediği

$a$ ve $b$ sayılarını eğri belirlemez. $s \ne 0$ ile $x$'in yerine $s^2x$, $y$'nin yerine $s^3y$ koyun ve $s^6$'ya bölün. Bu, $(a, b)$'yi $(a/s^4, b/s^6)$'ya dönüştürür. Örneğin $s = \frac{1}{3}$, @ex:pcrv-fermat-weierstrass örneğindeki $-\frac{16}{27}$ sayısını $-432$'ye dönüştürür. Demek ki $x^3 + y^3 + z^3 = 0$ aynı zamanda $y^2 = x^3 - 432$ eğrisidir. Pürüzsüz bir kübik için $a^3 / (4a^3 + 27b^2)$ oranı böyle bir yerine koymada değişmez. Bu oranın yalnızca eğriye bağlı olduğu gösterilebilir. Geriye kalmasını beklediğimiz sayı budur ve burada onun hakkında daha fazlası gerekmez.

::: check chk:pcrv-cubics
1. $\operatorname{char} k \ne 2, 3$ iken $y^2 = x^3 - 3x + b$ hangi $b \in k$ için pürüzsüzdür?
2. $k = \mathbb{C}$ için $y^2z = x^3 + x^2z + z^3$ pürüzsüz müdür?
3. Hangi indirgenebilir kübiklerin çift katlı bir noktası vardır, ama üç katlı noktası yoktur? Projektif denk olmayan iki örnek verin.
:::
