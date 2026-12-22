---
title: Alıştırmalar
source: content/D11-olympiad-combinatorics/08-colouring-tiling/exercises.md
source_hash: "8fe9f309"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tile-two-cells {level=1}
Bu tahtalardan hangileri dominolarla döşenebilir? (a) $8 \times 8$ tahtadan $(0, 0)$ ve $(3, 4)$ hücreleri çıkarılmış hâli. (b) $8 \times 8$ tahtadan $(0, 0)$ ve $(3, 5)$ hücreleri çıkarılmış hâli. (c) $7 \times 7$ tahtadan $(0, 1)$ hücresi çıkarılmış hâli.
:::

::: exercise exr:tile-odd-tour {level=1}
(a) Bir kale, hücre sayısı tek sayı olan bir tahtada, her seferinde bir satırda ya da bir sütunda bir hücre ilerleyerek yürüyor. Kalenin her hücreyi bir kez ziyaret edip bir adım daha atarak başladığı yere dönemeyeceğini gösterin. (b) $5 \times 5$ tahtanın kapalı bir at turuna sahip olmadığını gösterin.
:::

::: exercise exr:tile-ten-by-ten {level=1}
(a) $10 \times 10$ tahta $1 \times 4$ çubuklarla döşenebilir mi? (b) T-tetrominolarla döşenebilir mi? (c) $10 \times 12$ tahta $2 \times 4$ tuğlalarla döşenebilir mi?
:::

::: exercise exr:tile-five-tetrominoes {level=1}
@chk:tile-polyominoes içindeki beş tetrominodan her birini birer tane alın: çubuk, kare, T, L ve S. Bunların toplam 20 hücresi var. Bu beşinin $4 \times 5$ tahtayı döşeyemeyeceğini gösterin. Satranç tahtası boyamasını kullanın.
:::

::: exercise exr:tile-tromino-four {level=1}
@thm:tile-tromino ispatını kullanarak $4 \times 4$ tahtadan $(1, 2)$ hücresi çıkarılmış hâlini L-trominolarla döşeyin. Her trominonun hücrelerini listeleyin.
:::

::: exercise exr:tile-two-by-ten {level=1}
$n = 1, \dots, 10$ için $T(2, n)$ değerini bulun. $2 \times 10$ tahtanın döşemelerinden kaçında hiç düşey domino kullanılmaz? Kaçında tam iki düşey domino kullanılır?
:::

::: exercise exr:tile-three-table {level=1}
@prop:tile-three-by-n içindeki indirgeme bağıntılarını kullanarak $n \le 10$ için $f(n)$ ve $g(n)$ değerlerini bulun. Çift $n$ için $g(n) = 0$ ve $n$ tek sayıyken $f(n) = 0$ olduğunu kontrol edin ve her iki durumu da hücreleri sayarak açıklayın.
:::

::: exercise exr:tile-five-by-five {level=2}
$5 \times 5$ tahtadan bir hücre çıkarıldığında kalan tahtanın ancak ve ancak çıkarılan hücre koyuysa, yani $x + y$ çiftse dominolarla döşenebildiğini gösterin. Satırlar boyunca sırayla soldan sağa ve sağdan sola giden, bütün hücrelerden geçen bir yol kullanın.
:::

::: exercise exr:tile-monomino-build {level=2}
@ex:tile-monomino ile vaat edildiği gibi, $8 \times 8$ tahtayı 21 tane $1 \times 3$ çubukla ve $(2, 2)$ konumundaki tek bir hücreyle döşeyin. $x, y \le 4$ olan $(x, y)$ hücrelerinden oluşan $5 \times 5$ blokla başlayın. Diğer üç yerin de neden işe yaradığını açıklayın.
:::

::: exercise exr:tile-replace {level=2}
Dikdörtgen biçimli bir zemin, iki türden karolarla kaplanmıştır: $2 \times 2$ kareler ve her iki yönde de durabilen $1 \times 4$ çubuklar. Bir karo kırılır ve elde kalan tek yedek karo diğer türdendir. Zeminin, yedek karo kırılanın yerine konarak yeniden kaplanamayacağını gösterin. $x$ ve $y$ değerlerinin ikisi de çift olduğu $(x, y)$ hücrelerine bakın.
:::

::: exercise exr:tile-l-tetromino {level=2}
L-tetromino, üç hücreli bir çubuğun bir ucunun yanına dik açıyla bir hücre daha eklenmesiyle oluşan şekildir. $m \times n$ tahta L-tetrominolarla döşenebiliyorsa $8$'in $mn$'yi böldüğünü gösterin. Sütunları ya da satırları sırayla koyu ve açık renge boyayın.
:::

::: exercise exr:tile-seven-monomino {level=2}
$7 \times 7$ tahta 16 tane $1 \times 3$ çubukla ve tek bir hücreyle döşenmiştir. (a) @ex:tile-monomino yöntemini kullanarak tek hücrenin, $x$ ve $y$ değerlerinin $\{0, 3, 6\}$ kümesinde olduğu dokuz $(x, y)$ hücresinden biri olduğunu gösterin. (b) Tek hücrenin $(0, 0)$ ve $(3, 3)$ konumunda olduğu döşemeler bulun.
:::

::: exercise exr:tile-four-by-n {level=2 compute=true}
`examples/D11/tiling` programını kullanarak $n \le 10$ için $T(4, n)$ değerini bulun. $a_n = T(4, n)$ dizisinin $4 \le n \le 10$ için $a_n = a_{n-1} + 5 a_{n-2} + a_{n-3} - a_{n-4}$ bağıntısını sağladığını kontrol edin. Sonra $T(5, 10)$, $T(6, 6)$ ve $T(8, 8)$ değerlerini bulun ve son ikisini @eq:tile-kasteleyn ile kontrol edin.
:::

::: exercise exr:tile-three-closed {level=2}
$t_k = T(3, 2k)$ olsun. $t_0 = 1$ ve $t_1 = 3$ ile $t_k = 4 t_{k-1} - t_{k-2}$ bağıntısını kullanarak şunu gösterin:
$$ t_k = \frac{(3 + \sqrt3)(2 + \sqrt3)^k + (3 - \sqrt3)(2 - \sqrt3)^k}{6}. $$
Formülü $k = 2$ için kontrol edin ve $t_k$ değerinin neden $(3 + \sqrt3)(2 + \sqrt3)^k / 6$ sayısına en yakın tam sayı olduğunu açıklayın.
:::

::: exercise exr:tile-kasteleyn-two {level=2}
$m = 2$ için @eq:tile-kasteleyn formülü $T(2, n) = \prod_{k=1}^{\lceil n/2 \rceil} \left(1 + 4 \cos^2 \frac{\pi k}{n + 1}\right)$ biçimini alır. Bunu $n = 1, 2, 3, 4$ için tam hesapla kontrol edin. $n = 4$ için $\cos \frac{\pi}{5} = \frac{1 + \sqrt5}{4}$ ve $\cos \frac{2\pi}{5} = \frac{\sqrt5 - 1}{4}$ değerlerini kullanın.
:::

::: exercise exr:tile-gomory-general {level=3}
$m \ge 2$ çift ve $n \ge 2$ olsun. $m \times n$ tahtanın, komşu hücreler arasındaki adımlarla bütün hücrelerden geçen kapalı bir yolu olduğunu gösterin. Bundan, tahtadan bir koyu ve bir açık hücre çıkarıldığında kalanın dominolarla döşenebildiği sonucunu çıkarın.
:::

::: exercise exr:tile-tromino-five {level=3}
$5 \times 5$ tahtadan $(x, y)$ hücresi çıkarıldığında kalan tahtanın ancak ve ancak $x$ ve $y$ ikisi de çiftse L-trominolarla döşenebildiğini gösterin. Gereklilik için iki koordinatı da çift olan dokuz hücreye bakın. Yeterlilik için tahtanın simetrilerini kullanarak üç hücreye indirgeyin.
:::

::: exercise exr:tile-integer-side-complex {level=3}
@thm:tile-integer-side için $f(x, y) = e^{2\pi i (x + y)}$ karmaşık ağırlığıyla ikinci bir ispat verin. $f$ fonksiyonunun $[a, b] \times [c, d]$ dikdörtgeni üzerindeki integralinin ancak ve ancak $b - a$ ya da $d - c$ bir tam sayıysa 0 olduğunu gösterin.
:::

::: exercise exr:tile-bars-box {level=3}
$a \times b \times c$ birim küpten oluşan bir kutu, üç yönde de durabilen $1 \times 1 \times k$ küplük çubuklarla doldurulmuştur. $k$ sayısının $a$, $b$ ya da $c$ sayısını böldüğünü gösterin. @sec:tile-weights içindeki $\omega^{x + y + z}$ ağırlığını kullanın.
:::

::: exercise exr:tile-l-tetromino-sufficient {level=3}
$m, n \ge 2$ için $m \times n$ tahtanın ancak ve ancak $8$, $mn$'yi bölüyorsa L-tetrominolarla döşenebildiğini gösterin. @exr:tile-l-tetromino sonucunu, $2 \times 4$ ve $3 \times 8$ tahtaların döşemelerini ve $m \ge 2$ olan her tam sayının 2'lerin ve 3'lerin toplamı olduğu bilgisini kullanın.
:::

::: exercise exr:tile-hooks {level=4 source=imo2004}
Kanca, altı hücreli bir şekildir: üç hücrelik bir sıra, sıranın her ucunun altında bir hücre daha ve bu iki hücrenin soldakinin altında bir hücre daha. Bir kancanın döndürmeleri ve yansımaları da kancadır. Kancalarla döşenebilen bütün $m \times n$ tahtaları bulun. Bu, 2004'te Atina'da düzenlenen 45. Uluslararası Matematik Olimpiyatı'nın 3. problemidir.
:::

## Konuşalım

- Bir boyama, bir döşemenin var olmadığını ispatlar, bir yapı ise var olduğunu ispatlar. @prop:tile-solitaire, @thm:tile-tromino ve @exr:tile-tromino-five için hangi yarının daha zor olduğunu ve nedenini bir arkadaşınızla konuşun.
- @ex:tile-mutilated içindeki kesilmiş satranç tahtasını ve sonra @thm:tile-gomory teoremini bir arkadaşınıza gerçek bir satranç tahtası ve iki madenî parayla öğretin. Paraları arkadaşınızın yerleştirmesine izin verin ve kapalı yolu birlikte çizin.
- Küçük bir proje: `examples/D11/tiling` programını, bazı hücreleri çıkarılmış bir tahtanın döşemelerini sayacak biçimde genişletin. $8 \times 8$ tahtadan, zıt renkli iki hücre çıkarıldığında domino döşemelerinin sayısını, hücrelerin birkaç farklı seçimi için bulun. Sonra sayıları $T(8, 8)$ ile karşılaştırın.
