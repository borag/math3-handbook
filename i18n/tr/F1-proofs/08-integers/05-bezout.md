---
title: Bézout özdeşliği
source: content/F1-proofs/08-integers/05-bezout.md
source_hash: "aa7b4ab5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dükkânda bir terazi ve istenildiği kadar 5 gramlık ve 3 gramlık iki çeşit ağırlık var. Dükkân 1 gram safran tartabilir mi? Bir kefeye 5 gramlık iki ağırlık, öbür kefeye 3 gramlık üç ağırlık koyun: fark $2 \cdot 5 - 3 \cdot 3 = 1$ gramdır. 4 gramlık ve 6 gramlık ağırlıklarla bunu yapamaz: bu ağırlıkların her toplamı ya da farkı çifttir. Soru şudur: hangi tam sayılar, negatif değerlere de izin verilerek, tam sayı olan $x$ ve $y$ için $ax + by$ biçiminde yazılabilir? Cevap: $\gcd(a, b)$ sayısının katları ve yalnızca onlar. Bu kısım bunu ispatlar ve $x$ ile $y$'yi bulan bir algoritma verir.

## Özdeşlik

::: theorem thm:bezout (Bézout özdeşliği)
$a$ ve $b$, ikisi birden 0 olmayan tam sayılar olsun. Şu eşitliği sağlayan $x$ ve $y$ tam sayıları vardır:
$$ ax + by = \gcd(a, b) . $$
Üstelik $\gcd(a, b)$, $x, y \in \mathbb{Z}$ için $ax + by$ biçimindeki en küçük pozitif tam sayıdır.
:::

::: lean thm:bezout
:::

$ax + by = \gcd(a, b)$ denklemine **Bézout özdeşliği** (Bézout's identity) denir ve $x$ ile $y$ Bézout katsayılarıdır. Örneğin $\gcd(5, 3) = 1 = 5 \cdot 2 + 3 \cdot (-1)$, bu da safran tartısıdır; ayrıca $\gcd(30, 12) = 6 = 30 \cdot 1 + 12 \cdot (-2)$.

İspat, @thm:division-algorithm ispatında olduğu gibi, iyi sıralama ilkesini yine kullanır. $a$ ile $b$'nin en küçük pozitif tam sayı bileşimini alır ve onun en büyük ortak bölen olduğunu gösteririz.

::: proof
$S = \{ax + by \mid x, y \in \mathbb{Z} \text{ ve } ax + by \geq 1\}$ olsun; bu, doğal sayılardan oluşan bir kümedir. Boş değildir: $a$ ve $b$ ikisi birden 0 olmadığından $x = a$ ve $y = b$ için $a^2 + b^2 \geq 1$ elde ederiz. @thm:well-ordering gereğince $S$'nin bir en küçük elemanı vardır: $d = ax_0 + by_0$.

Önce $d$, $a$'yı böler. Bölelim: $a = qd + r$, $0 \leq r < d$. O zaman
$$ r = a - q(ax_0 + by_0) = a(1 - qx_0) + b(-qy_0) $$
sayısı $a$ ile $b$'nin bir tam sayı bileşimidir. $r \geq 1$ ise $r \in S$ ve $r < d$ olur, bu da $d$'nin seçimiyle çelişir. Demek ki $r = 0$ ve $d \mid a$. Aynı yolla $d \mid b$. Yani $d$ bir ortak bölendir ve $d \leq \gcd(a, b)$.

İkinci olarak, $g = \gcd(a, b)$, $a$'yı ve $b$'yi böler; bu yüzden @prop:divides-rules (madde 3) gereğince $ax_0 + by_0 = d$'yi de böler. $g$ ve $d$ pozitif olduğundan madde 4 gereğince $g \leq d$. Dolayısıyla $d = g$.
:::

İspat, en büyük ortak bölenin $ax + by$ biçiminde var olduğunu gösterir ama $x$ ile $y$'nin nasıl bulunacağını söylemez. Buna aşağıda geleceğiz. Önce bir sonuç: en büyük ortak bölen yalnızca büyüklükte değil, bölünebilme bakımından da en büyüktür.

::: corollary cor:div-divides-gcd (Ortak bölenler en büyük ortak böleni böler)
$a$ ile $b$'nin her ortak böleni $\gcd(a, b)$'yi böler.
:::

::: proof
$a = b = 0$ ise $\gcd(a, b) = 0$ olur ve her tam sayı 0'ı böler. Değilse $\gcd(a, b) = ax + by$ yazın. $a$ ile $b$'nin bir ortak böleni, @prop:divides-rules (madde 3) gereğince $ax + by$'yi böler.
:::

::: lean cor:div-divides-gcd
:::

## Genişletilmiş algoritma

$x$ ile $y$'yi bulmak için Öklid algoritmasını çalıştırın ve her kalanı $a$ ile $b$'nin bir tam sayı bileşimi olarak izleyin. İlk iki sayı $a = a \cdot 1 + b \cdot 0$ ve $b = a \cdot 0 + b \cdot 1$'dir. Her yeni kalan $r_{k+1} = r_{k-1} - q r_k$ olduğundan katsayıları, $r_{k-1}$'in katsayılarından $r_k$'nin katsayılarının $q$ katını çıkararak bulunur. Buna **genişletilmiş Öklid algoritması** (extended Euclidean algorithm) denir. @sec:gcd kısmında en büyük ortak bölenini bulduğumuz $a = 252$ ve $b = 198$ için şöyledir:

| kalan | bölüm | $x$ | $y$ | kontrol |
| --- | --- | --- | --- | --- |
| 252 | | 1 | 0 | $252 = 252 \cdot 1 + 198 \cdot 0$ |
| 198 | 1 | 0 | 1 | $198 = 252 \cdot 0 + 198 \cdot 1$ |
| 54 | 3 | 1 | $-1$ | $54 = 252 - 198$ |
| 36 | 1 | $-3$ | 4 | $36 = 198 - 3 \cdot 54$ |
| 18 | 2 | 4 | $-5$ | $18 = 54 - 36$ |
| 0 | | $-11$ | 14 | $0 = 36 - 2 \cdot 18$ |

Bir satırdaki bölüm, bir önceki satırdaki kalanın bu satırdaki kalana bölümüdür ve sonraki satırı verir. Sıfırdan farklı son kalanın satırı $18 = 252 \cdot 4 + 198 \cdot (-5)$ verir. Kontrol: $1008 - 990 = 18$.

::: algorithm alg:extended-euclid (Genişletilmiş Öklid algoritması)
1. girdi: $a, b \in \mathbb{N}$
2. $(r_0, x_0, y_0) = (a, 1, 0)$ ve $(r_1, x_1, y_1) = (b, 0, 1)$ olsun
3. $r_1 \neq 0$ olduğu sürece:
4. | $q$, $r_0$'ın $r_1$'e bölümü olsun
5. | $(r_0, x_0, y_0, r_1, x_1, y_1) = (r_1, x_1, y_1, r_0 - q r_1, x_0 - q x_1, y_0 - q y_1)$ olsun
6. $(r_0, x_0, y_0)$ değerini döndürün
:::

::: lean alg:extended-euclid
:::

$r_0$ ve $r_1$ sayıları @alg:euclid algoritmasındaki gibi değişir, bu yüzden algoritma durur ve sonunda $r_0 = \gcd(a, b)$ olur. Döngü değişmezi $r_0 = a x_0 + b y_0$ ve $r_1 = a x_1 + b y_1$'dir. Başlangıçta geçerlidir ve bir tur onu korur, çünkü
$$ r_0 - q r_1 = (a x_0 + b y_0) - q (a x_1 + b y_1) = a (x_0 - q x_1) + b (y_0 - q y_1) . $$
Böylece sonunda $\gcd(a, b) = a x_0 + b y_0$ olur. Bu, @thm:bezout teoremini doğal sayılar için ikinci kez ispatlar ve $x$ ile $y$'yi hesaplayan bir yöntem verir. Aynı satırlar Go ile:

```go file=examples/F1/euclid/euclid.go region=extended
// Invariant: r0 = a*x0 + b*y0 and r1 = a*x1 + b*y1.
r0, x0, y0 := a, int64(1), int64(0)
r1, x1, y1 := b, int64(0), int64(1)
for r1 != 0 {
    q := r0 / r1
    r0, r1 = r1, r0-q*r1
    x0, x1 = x1, x0-q*x1
    y0, y1 = y1, y0-q*y1
}
return r0, x0, y0
```

Bézout katsayıları tek değildir. $18 = 252 \cdot 4 + 198 \cdot (-5)$ ve $0 = 252 \cdot (-11) + 198 \cdot 14$ eşitliklerinden her $t$ tam sayısı için $18 = 252 \cdot (4 - 11t) + 198 \cdot (-5 + 14t)$ elde ederiz. @exr:div-all-solutions alıştırması, bütün Bézout katsayılarının bunlar olduğunu gösterir.

## Hangi denklemlerin çözümü var

::: proposition prop:div-linear-solvable (Birinci dereceden bir denklemin tam sayı çözümleri)
$a$ ve $b$ ikisi birden 0 olmayan tam sayılar, $c$ de bir tam sayı olsun. $ax + by = c$ denkleminin $x$ ve $y$ tam sayılarında bir çözümü, ancak ve ancak $\gcd(a, b) \mid c$ ise vardır.
:::

::: proof
$g = \gcd(a, b)$ olsun. $ax + by = c$ ise $g$, $a$'yı ve $b$'yi böldüğü için $c$'yi böler. Tersine, $c = gk$ olsun. @thm:bezout gereğince $g = ax_0 + by_0$. O zaman $c = a(kx_0) + b(ky_0)$.
:::

::: lean prop:div-linear-solvable
:::

@fig:bezout-line içindeki resim, çözümleri nokta olarak gösteriyor. $ax + by = c$ denklemi düzlemde bir doğrudur ve bir tam sayı çözümü, doğrunun koordinatları tam sayı olan bir noktasıdır. $3x + 5y = 1$ doğrusu, birbirinden $(5, -3)$ adım uzaktaki böyle noktalardan geçer. $4x + 6y = 1$ doğrusu bunlardan hiçbirinden geçmez, çünkü $\gcd(4, 6) = 2$ sayısı 1'i bölmez.

::: figure fig:bezout-line {fig=f1-bezout-line width=1.0}
Doğrular üzerindeki tam sayı noktaları. (a) $3x + 5y = 1$ doğrusu $(-3, 2)$, $(2, -1)$ ve $(7, -4)$ tam sayı noktalarından geçer. (b) $4x + 6y = 1$ doğrusu tam sayı noktalarının arasından geçer ve hiçbirinden geçmez. Kesikli $4x + 6y = 2$ doğrusu içi boş $(-1, 1)$ ve $(2, -1)$ noktalarından geçer.
:::

## Aralarında asal tam sayılar

::: definition def:coprime (Aralarında asal tam sayılar)
$\gcd(a, b) = 1$ ise $a$ ve $b$ tam sayılarına **aralarında asal** (coprime, relatively prime) denir.
:::

::: lean def:coprime
:::

Yani 15 ve 28 aralarında asaldır, 12 ve 18 değildir. Ardışık iki tam sayı aralarında asaldır (@ex:div-consecutive), ardışık Fibonacci sayıları da öyledir (@exr:div-fibonacci-coprime). @thm:bezout ve @prop:div-linear-solvable gereğince $a$ ile $b$, ancak ve ancak $ax + by = 1$ denkleminin bir tam sayı çözümü varsa aralarında asaldır. @fig:visible-points içindeki resim bunu gösterir: koordinatları pozitif tam sayı olan bir $(x, y)$ noktası için, ancak ve ancak orijinden o noktaya giden doğru parçası üzerinde başka hiçbir tam sayı noktası yoksa $\gcd(x, y) = 1$ olur.

::: figure fig:visible-points {fig=f1-visible-points width=0.5}
$1 \leq x, y \leq 12$ olan $(x, y)$ tam sayı noktaları. Dolu noktalar için $\gcd(x, y) = 1$, içi boş olanlar için değildir. $(6, 4)$ noktasından geçen ışın önce $(3, 2)$ noktasından geçer. Orijinden bakıldığında $(3, 2)$ noktası $(6, 4)$, $(9, 6)$ ve $(12, 8)$ noktalarını gizler.
:::

Sıradaki lemma, aralarında asal sayıların başlıca kullanımıdır. Bölüm 9'un asal çarpanlara ayırmanın tekliği için ihtiyaç duyduğu araçtır.

::: lemma lem:div-coprime-divides (Aralarında asal bir çarpanı sadeleştirmek)
$a$, $b$ ve $c$ tam sayıları için $a \mid bc$ ve $\gcd(a, b) = 1$ olsun. O zaman $a \mid c$.
:::

::: proof
@thm:bezout gereğince $ax + by = 1$ olan $x$ ve $y$ vardır. $c$ ile çarpın: $c = acx + bcy$. $a$, $acx$'i böler ve $a \mid bc$ olduğu için $bcy$'yi de böler. Böylece $a$, toplamları olan $c$'yi böler.
:::

::: lean lem:div-coprime-divides
:::

Bu, @ex:div-combination örneğini tamamlar. $7 \mid 2(5n + 4)$ idi ve $\gcd(7, 2) = 1$, bu yüzden $7 \mid 5n + 4$. $\gcd(a, b) = 1$ hipotezi gereklidir: $6 \mid 4 \cdot 3$ ama $6 \nmid 3$.

::: corollary cor:div-coprime-product (Aralarında asal bölenler)
$a \mid c$, $b \mid c$ ve $\gcd(a, b) = 1$ ise $ab \mid c$.
:::

::: proof
$c = ak$ yazın. O zaman $b \mid ak$ ve $\gcd(b, a) = 1$ olduğundan @lem:div-coprime-divides gereğince $b \mid k$. $k = bl$ yazın. O zaman $c = abl$.
:::

::: lean cor:div-coprime-product
:::

Örneğin 3'e ve 4'e bölünen bir tam sayı 12'ye bölünür. Bu sonuç, hipotez olmadan geçersizdir: 12, 4'e ve 6'ya bölünür ama 24'e bölünmez.

## En küçük ortak kat

::: definition def:lcm (En küçük ortak kat)
$a$ ve $b$ tam sayılar olsun. $a \mid m$ ve $b \mid m$ olan bir $m$ tam sayısı, $a$ ile $b$'nin bir **ortak kat**ıdır (common multiple). $a$ ve $b$ ikisi de sıfırdan farklıysa **en küçük ortak kat** (least common multiple) $\operatorname{lcm}(a, b)$, en küçük pozitif ortak kattır. Ayrıca $\operatorname{lcm}(a, 0) = \operatorname{lcm}(0, b) = 0$ alırız.
:::

::: lean def:lcm
:::

$a$ ile $b$'nin pozitif ortak katları arasında $\lvert ab \rvert$ vardır, bu yüzden iyi sıralama ilkesi gereğince bir en küçüğü bulunur. Örneğin 4'ün katları $4, 8, 12, 16, 20, 24, \dots$, 6'nın katları $6, 12, 18, 24, \dots$ olduğundan $\operatorname{lcm}(4, 6) = 12$. En küçük ortak kat, kesirleri toplarken kullandığınız ortak paydadır: $\frac14 + \frac16 = \frac{3}{12} + \frac{2}{12} = \frac{5}{12}$.

::: proposition prop:div-lcm-divides (Ortak katlar, en küçük ortak katın katlarıdır)
$a$ ile $b$'nin her ortak katı, $\operatorname{lcm}(a, b)$ sayısının bir katıdır.
:::

::: proof
$a$ ya da $b$ 0 ise tek ortak kat 0'dır ve 0, 0'ın katıdır. Değilse $l = \operatorname{lcm}(a, b)$ olsun, $m$ bir ortak kat olsun ve bölün: $m = ql + r$, $0 \leq r < l$. $a$ ile $b$ hem $m$'yi hem $l$'yi böldüğü için $r = m - ql$ bir ortak kattır. $r \geq 1$ ise $l$'den küçük bir pozitif ortak kat olur ki bu olamaz. Demek ki $r = 0$ ve $l \mid m$.
:::

::: lean prop:div-lcm-divides
:::

En büyük ortak bölen ve en küçük ortak kat bir formülle birbirine bağlıdır.

::: proposition prop:gcd-times-lcm (En büyük ortak bölenle en küçük ortak katın çarpımı)
$a$ ve $b$ pozitif tam sayıları için $\gcd(a, b) \cdot \operatorname{lcm}(a, b) = ab$.
:::

::: proof
$d = \gcd(a, b)$ olsun ve $a = da'$, $b = db'$ yazın. $d = ax + by$ eşitliğinden $d = d(a'x + b'y)$ bulunur, yani $a'x + b'y = 1$ ve $a'$ ile $b'$ aralarında asaldır. $L = da'b'$ olsun. O zaman $L = ab' = a'b$, $a$ ile $b$'nin bir ortak katıdır.

$m$ bir pozitif ortak kat olsun, $m = ak = da'k$. $b = db'$, $m = da'k$'yi böldüğünden $d$'yi sadeleştirince $b' \mid a'k$ bulunur. $\gcd(b', a') = 1$ olduğundan @lem:div-coprime-divides gereğince $b' \mid k$ olur; $t \geq 1$ olmak üzere $k = b't$ yazalım. O zaman $m = da'b't = Lt \geq L$. Demek ki $L$ en küçük pozitif ortak kattır: $L = \operatorname{lcm}(a, b)$. Son olarak $d \cdot L = da' \cdot db' = ab$.
:::

::: lean prop:gcd-times-lcm
:::

$a = 252$ ve $b = 198$ için bu, $\operatorname{lcm}(252, 198) = 252 \cdot 198 / 18 = 14 \cdot 198 = 2772$ verir. Bir en küçük ortak katı hesaplamak için en büyük ortak böleni Öklid algoritmasıyla hesaplayın ve bölün. Bunun için katlardan oluşan bir listeye gerek yoktur.

En büyük ortak bölen ve en küçük ortak kat, Bölüm 6'daki iki sınırdır da. 60'ın pozitif bölenlerini, @fig:hasse-divisors-12 içindeki Hasse diyagramında olduğu gibi, bölünebilmeye göre sıralayın. @fig:divisor-lattice-60 içindeki resimde 12 ile 20'nin ortak bölenleri ikisinin de altındaki bölenlerdir ve @cor:div-divides-gcd gereğince bu sıralamada bunların en büyüğü $\gcd(12, 20) = 4$'tür. Ortak katlar ikisinin de üstündeki elemanlardır ve @prop:div-lcm-divides gereğince bunların en küçüğü $\operatorname{lcm}(12, 20) = 60$'tır. Bölüm 6'nın diliyle, en küçük ortak kat bölünebilme bakımından $\{a, b\}$ kümesinin en küçük üst sınırıdır (@def:least-upper-bound), en büyük ortak bölen ise en büyük alt sınırıdır.

::: figure fig:divisor-lattice-60 {fig=f1-divisor-lattice-60 width=0.5}
60'ın on iki pozitif böleni, bölünebilmeye göre sıralanmış: bir $p$ asalı için $d$'den $pd$'ye bir çizgi gider. 12 ve 20 bölenleri işaretlenmiştir. Bunların en büyük ortak böleni olan 4, ikisinin de altındaki en yüksek bölendir. En küçük ortak katları olan 60 ise ikisinin de üstündeki en alçak bölendir.
:::

::: pitfall pit:div-bezout-converse
$ax + by = c$ eşitliğinden $\gcd(a, b)$ sayısının $c$'yi böldüğü sonucunu çıkarabilirsiniz ama $\gcd(a, b) = c$ sonucunu çıkaramazsınız. Örneğin $3 \cdot 2 + 4 \cdot (-1) = 2$ ama $\gcd(3, 4) = 1$. Karşıtı yalnızca $c = 1$ için geçerlidir: $ax + by = 1$ ise $\gcd(a, b)$ sayısı 1'i böler, yani 1'dir. $d = \gcd(a, b)$ olduğunu ispatlamak için $d$'nin bir ortak bölen olduğunu ve bazı $x$ ile $y$ tam sayıları için $d = ax + by$ olduğunu gösterin.
:::

::: check chk:div-bezout
1. Genişletilmiş algoritmayla $21x + 13y = 1$ olan $x$ ve $y$ tam sayılarını bulun.
2. $6x + 15y = 9$ denkleminin tam sayı çözümü var mı? $6x + 15y = 10$ denkleminin var mı?
3. @prop:gcd-times-lcm ile $\operatorname{lcm}(21, 6)$ değerini hesaplayın.
4. $\gcd(a, b) = 1$ ise $\gcd(a, a + b) = 1$ olduğunu ispatlayın.
:::
