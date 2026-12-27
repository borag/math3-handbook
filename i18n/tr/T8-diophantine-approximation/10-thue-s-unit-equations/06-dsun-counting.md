---
title: Sayma ve bulma
source: content/T8-diophantine-approximation/10-thue-s-unit-equations/06-dsun-counting.md
source_hash: "3b6b72e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Küçük asal kümeleri

$K = \mathbb{Q}$ alalım ve $S$ ilk $t$ asalın kümesi olsun. $\mathbb{Q}$'nun $S$-birimlerinden oluşan ve $x + y = 1$ eşitliğini sağlayan $(x, y)$ sıralı ikililerini sayıyoruz. Paydalar ve negatif terimler giderilince her çözüm, asal çarpanları $S$ içinde olan aralarında asal $a \leq b$ pozitif tam sayılarıyla yazılan bir $a + b = c$ denklemine dönüşür. $a < b$ ise denklem tam altı ikiliden gelir: $x$ şunlardan biridir: $\frac ac$, $\frac bc$, $\frac ca$, $\frac cb$, $-\frac ab$, $-\frac ba$. $1 + 1 = 2$ denklemi, $x \in \{\frac12, 2, -1\}$ olan üç ikiliden gelir. Demek ki $k$ denklem $6(k - 1) + 3$ ikili verir.

| $S$ | denklemler | ikililer | $c$'si en büyük olan denklem |
| --- | --- | --- | --- |
| $\{2\}$ | $1$ | $3$ | $1 + 1 = 2$ |
| $\{2, 3\}$ | $4$ | $21$ | $1 + 8 = 9$ |
| $\{2, 3, 5\}$ | $17$ | $99$ | $3 + 125 = 128$ |
| $\{2, 3, 5, 7\}$ | $63$ | $375$ | $1 + 4374 = 4375$ |

İlk satır @ex:unth-two, ikinci satır @prop:unth-two-three ile verilmiştir; her ikisi de ispatlıdır. Son iki satır için programımız $c = 10^8$ değerine kadar olan denklemleri listeler ve bu yalnızca en az bu kadar denklem olduğunu gösterir. Listelerin tam olduğu, de Weger'in bir teoremidir: $13$'e kadar olan asallar tam $545$ denklem verir [@deweger1987, Teorem 5.4]. Programımız da $545$ denklem bulur, yani hepsini bulur; yukarıdaki listeler de bunların daha az asal içeren parçalarıdır. De Weger'in yöntemi Kısım 10.3'teki gibi ilerler. $a$, $c$'den çok daha küçükse $\log\frac cb = \sum_{p\in S}n_p\log p$ çok küçüktür ve bu doğrusal form için bir alt sınır, $n_p$ sayılarını sınırlar. Bir $p$ asalının yüksek bir kuvveti $a$'yı bölüyorsa bunun yerini $p$-adik logaritmalar için bir sınır alır. Sonra kafeslerle yapılan bir indirgeme, sınırları bir aramanın yapılabileceği büyüklüğe indirir.

@fig:dsun-counts, ikililerin sayılarını her $S$ için geçerli olan iki sınırla birlikte gösterir.

::: figure fig:dsun-counts {fig=t8-dsun-counts width=0.85}
İlk $t$ asal için, $t = 1, \dots, 4$ olmak üzere, $x + y = 1$ denkleminin $S$-birimlerdeki çözümlerinin sayısı, logaritmik ölçekte: $3$, $21$, $99$, $375$. İki doğru, @thm:dsun-bounds içindeki sınırların $K = \mathbb{Q}$ için olan hâlidir.
:::

## Sayı ve büyüklük için sınırlar

::: theorem thm:dsun-bounds (Evertse; Beukers ve Schlickewei; Győry, ispatsız) {lean="none: Mathlib has neither S-units nor linear forms in logarithms"}
$K$'nin derecesi $d$ olsun ve $s = \lvert M_S\rvert$, sonsuz yerler ile $S$ içindeki asalların toplam sayısı olsun.

1. $x + y = 1$ denkleminin $K$'nin $S$-birimlerinde en çok $3 \cdot 7^{d+2s}$ çözümü vardır.
2. $\Gamma$, $\mathbb{C}^\times \times \mathbb{C}^\times$ grubunun sonlu $r$ ranklı bir alt grubu olsun. O zaman $x + y = 1$ denkleminin en çok $2^{8(r+1)}$ tane $(x, y) \in \Gamma$ çözümü vardır.
3. $K$ ve $S$'den hesaplanabilen öyle bir $C$ sayısı vardır ki $x + y = 1$ denkleminin $S$-birimlerdeki bütün çözümleri $h(x), h(y) \leq C$ koşulunu sağlar.
:::

Madde (1) Evertse'ye [@evertse1984], (2) Beukers ve Schlickewei'ye [@beukersschlickewei1996], (3) ise Győry'ye [@gyory1979] aittir. İlk iki sınır $S$ içindeki asallara değil, yalnızca onların sayısına bağlıdır ve çözümlerin büyüklüğü hakkında hiçbir şey söylemez. Madde (3) etkindir ve logaritmalarda doğrusal formlara dayanır. $K = \mathbb{Q}$ ve $t$ asal için (1) $3 \cdot 7^{2t+3}$ sınırını, $r = 2t$ ile (2) ise $2^{16t+8}$ sınırını verir.

## Thue ve Mahler denklemleri

::: definition def:dsun-thue-mahler (Thue-Mahler denklemi)
$F$, derecesi en az $3$ olan, tam sayı katsayılı ve $\mathbb{Q}$ üzerinde indirgenemez bir ikili form olsun; $p_1, \dots, p_t$ de asallar olsun. $\gcd(x, y) = 1$ koşulunu sağlayan $x$, $y$ tam sayıları ve $z_1, \dots, z_t \geq 0$ için $F(x, y) = \pm p_1^{z_1}\cdots p_t^{z_t}$ denklemine **Thue-Mahler denklemi** (Thue-Mahler equation) denir.
:::

Mahler 1933'te bu denklemin sonlu sayıda çözümü olduğunu ispatladı [@mahler1933]. Bunu @thm:dsun-s-unit ile elde ederiz. $L$, $F(t, 1)$'in bütün $\theta_i$ köklerini içeren bir cisim olsun. Yeterince büyük bir $S$ için bir çözümün $x - \theta_iy$ çarpanları $L$'nin $S$-birimleridir. Siegel'in @eq:dsun-siegel-identity özdeşliği, sağ tarafına bölününce, $S$-birimlerde bir $u + v = 1$ denklemidir; bu yüzden geriye sonlu sayıda aralarında asal $(x, y)$ ikilisi kalır. @exr:dsun-from-units, bu akıl yürütmenin ayrıntılarını bir Thue denklemi için sorar. @thm:dsun-bounds içindeki madde (3) ile sonuç etkin olur. Örneğin $x^3 - 2y^3 = \pm2^{z_1}3^{z_2}$ denkleminin çözümleri arasında $(1, 0)$, $(0, 1)$, $(1, 1)$, $(1, -1)$, $(2, 1)$ ve $(5, 4)$ vardır ve ortak bir işaret farkıyla, $\lvert x\rvert, \lvert y\rvert \leq 60$ koşulunu sağlayan başka çözüm yoktur.

::: check chk:dsun-counting
1. $x + y = 1$ denkleminin $1 + 8 = 9$ eşitliğinden gelen altı çözümünü yazın.
2. @thm:dsun-bounds içindeki hangi madde, bir aramayı $\{2, 3, 5\}$ için listenin tam olduğunun bir ispatına dönüştürebilir?
3. @def:dsun-thue-mahler neden $\gcd(x, y) = 1$ koşulunu ister?
:::
