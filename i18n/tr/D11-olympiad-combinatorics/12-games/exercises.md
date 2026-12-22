---
title: Alıştırmalar
source: content/D11-olympiad-combinatorics/12-games/exercises.md
source_hash: "6f259386"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cgt-take-three {level=1}
$S = \{1, 2, 3\}$ olan çıkarma oyununda P-konumlarının 4'ün katları olduğunu gösterin. 21 taşlık bir yığından ve 40 taşlık bir yığından başlayınca kim kazanır? Varsa kazandıran bir ilk hamle verin.
:::

::: exercise exr:cgt-powers-two {level=1}
Bir hamle, bir yığından 2'nin bir kuvveti kadar taş alır: 1, 2, 4, 8 ya da daha fazla taş. P-konumlarının 3'ün katları olduğunu gösterin.
:::

::: exercise exr:cgt-sub-25 {level=1}
$S = \{2, 5\}$ olan çıkarma oyununda 0'dan 13'e kadar yığınların Grundy değerlerini hesaplayın. Değerlerin baştan itibaren 7 periyotlu olduğunu göstermek için @lem:cgt-subtraction-period sonrasındaki testi kullanın ve P-konumlarını listeleyin. 100 taşlık bir yığından kazandıran bütün hamleleri bulun.
:::

::: exercise exr:cgt-nim-small {level=1}
3, 5 ve 6 taşlık yığınlarla oynanan Nim bir P-konumu mudur? 2, 5 ve 6 taşlık yığınlardan kazandıran bütün hamleleri bulun.
:::

::: exercise exr:cgt-mex-small {level=1}
Bir hamle, $n$ taşlık bir yığından en az bir taş ve en çok yarısını, yani en çok $\lfloor n/2 \rfloor$ taşı alır. @eq:cgt-grundy ile 0'dan 15'e kadar yığınların Grundy değerlerini hesaplayın. Hangi yığınlar P-konumudur? Kuralı tahmin edin.
:::

::: exercise exr:cgt-tetrahedron {level=1}
@prop:cgt-polyhedron içindeki oyunu, dört yüzü ve her köşesinde üç ayrıtı olan bir dörtyüzlü üzerinde oynayın. Oyuncular ne yaparsa yapsın oyunun kazananı olmadan bittiğini gösterin.
:::

::: exercise exr:cgt-wythoff-small {level=1}
@prop:cgt-wythoff ile Wythoff oyununun $b_k \le 20$ olan P-konumlarını $(a_k, b_k)$ olarak listeleyin. Sonra $(5, 9)$ konumundan kazandıran bütün hamleleri bulun.
:::

::: exercise exr:cgt-chomp-square {level=2}
$n$ satırlı ve $n$ sütunlu kare bir tahtada, $n \ge 2$ için, Chomp oyununda ilk oyuncu için bir kazanma stratejisi bulun. (İlk hamleyi $(1, 1)$ karesinde yapın ve ardından gelen cevapları anlatın.)
:::

::: exercise exr:cgt-chomp-two-rows {level=2}
Üst satırın alt satırdan hiçbir zaman uzun olmadığı, iki satırlı tahtalarda Chomp oyununu düşünün. Bir konumu $(t, b)$ diye yazın: üst satırda $t$ hücre, alt satırda zehirli hücre dahil $b$ hücre vardır. P-konumlarının $b = t + 1$ olan konumlar olduğunu gösterin. 2 satırlı ve $n$ sütunlu dolu tahtada kazandıran ilk hamle nedir?
:::

::: exercise exr:cgt-kayles-first {level=2}
Kayles oyununun değerlerini kullanmadan, $n \ge 1$ lobutlu her sırada ilk oyuncunun kazandığını gösterin. (İki eşit sıra bırakan bir ilk hamle kullanın, sonra bir eşleştirme stratejisi uygulayın.)
:::

::: exercise exr:cgt-nim-sum-props {level=2}
$a$, $b$ ve $c$ doğal sayılar olsun.

1. $a + b = (a \oplus b) + 2 d$ olduğunu gösterin. Burada $d$, ikili gösteriminde bir basamağı, ancak ve ancak hem $a$ hem $b$ o basamakta 1'e sahipse 1 olan sayıdır.
2. $a \oplus b \le a + b$ olduğunu ve $a \oplus b$ ile $a + b$ sayılarının ikisinin de çift ya da ikisinin de tek sayı olduğunu çıkarın.
3. $a \oplus b \oplus c = 0$ ise $a$, $b$ ve $c$ sayılarının en büyüğünün diğer ikisinin toplamından büyük olmadığını gösterin.
:::

::: exercise exr:cgt-dominoes {level=2}
İki oyuncu sırayla $m$ satırlı ve $n$ sütunlu bir tahtaya domino koyar. Her domino, bir kenarı ortak olan iki boş hücreyi kaplar ve domino koyamayan oyuncu kaybeder. $m$ ve $n$ ikisi de çift olduğunda ikinci oyuncunun, $m$ çift ve $n$ tek sayı olduğunda ilk oyuncunun kazandığını gösterin.
:::

::: exercise exr:cgt-pegs-small {level=2}
@prop:cgt-pegs içinde $n = 4$ ve $k = 2$ alın. Alice'in dört ilk hamlesinin her biri için Bob'un ispattaki cevabını verin ve oyunu sonuna kadar oynayın. Sonra $n = 5$ ve $k = 2$ alın ve Alice'in kazandıran bütün ilk hamlelerini bir tarama ile bulun.
:::

::: exercise exr:cgt-sum-values {level=2}
Bir konum, $S = \{1, 2\}$ olan çıkarma oyunundaki 11 taşlık bir yığın ile $S = \{1, 3, 4\}$ olan çıkarma oyunundaki 12 taşlık bir yığının toplamıdır. Toplamın Grundy değerini ve kazandıran bütün hamleleri bulun.
:::

::: exercise exr:cgt-hex-small {level=2}
Bir Hex tahtasının satırlarını üstten başlayarak 0'dan, her satırın hücrelerini soldan başlayarak 0'dan numaralayın. @fig:cgt-hex içindeki gibi her satır, üstündeki satıra göre yarım hücre sağa kaymıştır. Bu yüzden $(r, c)$ hücresi $(r, c \pm 1)$, $(r - 1, c)$, $(r - 1, c + 1)$, $(r + 1, c - 1)$ ve $(r + 1, c)$ hücrelerine değer. İlk oyuncu üst kenarı alt kenara bağlar.

1. 2 satırlı tahtada kazandıran bir ilk hamle ve ardından gelen cevapları bulun.
2. 3 satırlı tahtada, ilk taşın merkezdeki $(1, 1)$ hücresine konmasıyla ilk oyuncunun kazandığını gösterin.
:::

::: exercise exr:cgt-rook-queen {level=2}
Büyük bir tahtanın $(a, b)$ hücresinde bir kale durur. Sütunlar ve satırlar sol alttan başlayarak 0'dan numaralanmıştır. Bir hamle, kaleyi sola ya da aşağı doğru herhangi bir pozitif sayıda hücre götürür. Hamle yapamayan oyuncu kaybeder.

1. Bu oyunun iki yığınlı Nim olduğunu gösterin ve P-konumlarını bulun.
2. Şimdi $(a, b)$ hücresinde bir vezir durur ve vezir ayrıca sol aşağı çaprazda herhangi bir sayıda hücre de gidebilir. Bu oyunun Wythoff oyunu olduğunu gösterin ve $(9, 14)$ konumundan kazandıran bir hamle bulun.
:::

::: exercise exr:cgt-grundy-code {level=2 compute=true}
examples/D11/grundy programını, Subtraction fonksiyonuyla kullanarak, $S = \{2, 5, 6\}$ olan çıkarma oyununun 0'dan 40'a kadar yığınlar için Grundy değerlerini hesaplayın. Periyodu bulun ve @lem:cgt-subtraction-period sonrasındaki testle ispatlayın.
:::

::: exercise exr:cgt-nim-player {level=2 compute=true}
Bir insana karşı Nim oynayan bir program yazın. Program yığınları okusun ve sırası geldiğinde examples/D11/grundy içindeki NimMove fonksiyonunu kullansın. Kazandıran hamle yoksa en büyük yığından bir taş alsın ve bir hata beklesin. Programı 3, 4 ve 5 taşlık yığınlardan, hem ilk hem ikinci oyuncu olarak oynayın.
:::

::: exercise exr:cgt-misere {level=3}
Misère Nim'de kurallar Nim'in kurallarıdır, ama son taşı alan oyuncu kaybeder. Bir konumda en az bir taş olsun. Bu konumun bir P-konumu olmasının tam olarak iki durumda gerçekleştiğini gösterin. Ya bir yığında en az 2 taş vardır ve Nim toplamı 0'dır, ya da her yığında en çok 1 taş vardır ve 1 taşlık yığınların sayısı tek sayıdır.
:::

::: exercise exr:cgt-staircase {level=3}
Kısım 4'ün sonundaki, sıradaki madenî paralarla ilgili iddiayı ispatlayın: orada tanımlanan $g_1, g_2, \dots$ boşlukları için bir konum, ancak ve ancak $g_1 \oplus g_3 \oplus g_5 \oplus \dots = 0$ ise bir P-konumudur.
:::

::: exercise exr:cgt-two-moves {level=3}
$1 \le a < b$ olsun ve $S = \{a, b\}$ olan çıkarma oyununu düşünün. $r$, $n$ sayısının $a + b$ ile bölümünden kalan olsun. $n$ yığınının ancak ve ancak $r < b$ ise ve $r$ sayısının $2a$ ile bölümünden kalan $a$'dan küçükse bir P-konumu olduğunu gösterin. Kuralı @exr:cgt-sub-25 ile kontrol edin.
:::

::: exercise exr:cgt-wythoff-mex {level=3}
Wythoff oyununun $a, b \le 5$ olan $(a, b)$ konumlarının Grundy değerlerini hesaplayın. Sonra tam tablonun her satırında, yani sabit bir $a$ için $(a, 0), (a, 1), (a, 2), \dots$ konumlarında, her doğal sayının tam olarak bir kez göründüğünü ispatlayın.
:::

::: exercise exr:cgt-kayles-period {level=4 source=guy1956}
$n_0 \ge 0$ ve $p \ge 1$ olsun ve $n_0 \le n < 2 n_0 + p + 2$ olan bütün $n$ için $K(n + p) = K(n)$ olduğunu varsayın. $n \ge n_0$ olan bütün $n$ için $K(n + p) = K(n)$ olduğunu ispatlayın. Sonra $n_0 = 71$ ve $p = 12$ için koşulu denetlemek üzere examples/D11/grundy programını kullanın ve Kayles değerlerinin 71'den itibaren 12 periyotlu olduğu sonucuna varın [@guy1956].
:::

::: exercise exr:cgt-hex-theorem {level=4 source=gale1979}
@thm:cgt-hex teoremini ispatlayın: dolu bir Hex tahtasında iki oyuncudan tam olarak birinin kenarları birleştiren bir zinciri vardır [@gale1979].
:::

## Konuşalım

- @thm:cgt-chomp ve @prop:cgt-hex-first ispatları bir kazanma stratejisinin var olduğunu gösterir ama stratejiyi vermez. Böyle bir ispatın bir oyuncuya bir yararı olup olmadığını ve ispatın size oyun hakkında ne söylediğini bir arkadaşınızla tartışın.
- Nim'i bir arkadaşınıza üç yığın madenî parayla öğretin. Her N-konumundan kazandığınız birkaç oyun oynayın, sonra arkadaşınızdan yığınların ikili gösterimlerinden sizin kuralınızı bulmasını isteyin.
- Küçük bir proje: Kayles'te olduğu gibi bir hamlenin bir yığını bölebildiği kendi oyununuzun değerlerini hesaplamak için examples/D11/grundy programını kullanın. Örneğin, bir hamlenin yan yana duran iki lobutu devirmek zorunda olduğu Kayles oynayın. Kayles'in periyodundan daha uzun olan bir periyot arayın ve onu @exr:cgt-kayles-period içindeki gibi test edin.
