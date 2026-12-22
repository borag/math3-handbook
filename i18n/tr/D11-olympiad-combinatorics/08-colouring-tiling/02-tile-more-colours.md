---
title: Daha fazla renk
source: content/D11-olympiad-combinatorics/08-colouring-tiling/02-tile-more-colours.md
source_hash: "dd72c189"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dominonun iki hücresi vardır ve ona iki renk uyar. Bir satırda ya da bir sütunda yan yana $k$ hücreden oluşan çubuğa, yani $1 \times k$ çubuğuna, $k$ renk uyar. $(x, y)$ hücresine $(x + y) \bmod k$ rengini verin; bu, $0, 1, \dots, k - 1$ renklerinden biridir. Bir satır boyunca renkler $0, 1, \dots, k - 1, 0, 1, \dots$ diye gider ve aynısı bir sütun için de geçerlidir. Bu yüzden bir satırdaki ya da bir sütundaki ardışık $k$ hücrelik her çubuk her rengi tam bir kez kapsar. $t$ çubukla döşenmiş bir tahtada her renkten tam $t$ hücre vardır.

## $k$ uzunluğundaki çubuklar

::: theorem thm:tile-bars (Çubuklar)
$k \ge 1$ olsun. $a \times b$ tahtası, satır ve sütun yönlerinde $1 \times k$ çubuklarıyla ancak ve ancak $k$, $a$'yı ya da $b$'yi bölüyorsa döşenebilir.
:::

::: proof
$k$, $b$'yi bölüyorsa her satıra uç uca $b/k$ çubuk koyun. $k$, $a$'yı bölüyorsa aynısını her sütunda yapın.

Şimdi $k$, ne $a$'yı ne de $b$'yi bölsün. $a = qk + r$ ve $b = sk + t$ yazın; burada $0 < r < k$ ve $0 < t < k$ olsun ve satırlarla sütunların simetrisinden dolayı $r \le t$ alın. Tahtayı, @fig:tile-strips içinde sağda olduğu gibi üç parçaya ayırın. 0'dan $qk - 1$'e kadar olan satırlar $qk$ satırlı bir tahta oluşturur. 0'dan $sk - 1$'e kadar olan sütunların geri kalanı $sk$ sütunlu bir tahta oluşturur. Artakalan köşede $r$ satır ve $t$ sütun vardır. İlk iki parça çubuklarla döşenebilir, bu yüzden her rengi eşit sayıda içerir. Köşenin böyle olmadığını göstermek kalıyor.

Köşenin hücrelerini, köşenin kendi sol alt köşesinden başlayarak $(u, v)$ diye numaralandırın; burada $0 \le u < t$ ve $0 \le v < r$ olsun. Köşe $(sk, qk)$ hücresinden başladığı için bir hücrenin rengi $(u + v) \bmod k$'dır. $u + v$ toplamı en çok $r + t - 2 < 2k$ olur. $r - 1 + k > r + t - 2$ olduğundan $r - 1$ rengi yalnızca $u + v = r - 1$ toplamından gelir. Bu toplamın $v = 0, 1, \dots, r - 1$ ile $r$ çözümü vardır. $t$ rengi yalnızca $u + v = t$ toplamından gelir; $u \le t - 1$ olması $v \ge 1$ gerektirdiği için bu toplamın $v = 1, \dots, r - 1$ ile $r - 1$ çözümü vardır. $r - 1 < t < k$ olduğundan $r - 1$ ve $t$ renkleri farklıdır. Böylece köşede, ve onunla birlikte bütün tahtada, $r - 1$ renginden $t$ renginden daha fazla hücre vardır. Çubuklarla bir döşeme eşit sayılar verirdi, bu yüzden böyle bir döşeme yoktur.
:::

::: figure fig:tile-strips {fig=d11-tile-strips}
$6 \times 6$ tahtasında $(x + y) \bmod 4$ rengi. Solda: dört hücrelik her çubuk 0, 1, 2, 3 renklerini birer kez kapsar, ama tahtada dört renkten sırasıyla 9, 10, 9 ve 8 hücre vardır. Sağda: tahta, $4 \times 6$ bir parça, $2 \times 4$ bir parça ve $2 \times 2$ bir köşe olarak gösterilmiştir. İki parça her rengi eşit sayıda içerir, köşede ise 1 renginden iki hücre vardır ve 3 renginden hiç yoktur.
:::

$6 \times 6$ tahtası ve $k = 4$ için ispatta $r = t = 2$ olur ve köşede $r - 1 = 1$ renginden iki hücre, $t = 2$ renginden bir hücre vardır. Tahtanın alanı olan 36, 4'e bölünür, bu yüzden hücreleri saymak bir döşemeyi dışlamaz. Boyama dışlar.

## Tuğlalar

Daha büyük dikdörtgenlerle döşenen bir dikdörtgen, çubuklara indirgenir. Tuğla, tahtaya iki yönden biriyle yerleştirilen $a \times b$ dikdörtgenidir.

::: corollary cor:tile-bricks (Düzlemde tuğlalar)
$m \times n$ tahtası $a \times b$ tuğlalarıyla döşenebiliyorsa $a$, $m$'yi ya da $n$'yi böler ve $b$, $m$'yi ya da $n$'yi böler.
:::

::: proof
Her tuğla, iki yönden hangisinde olursa olsun, $1 \times a$ çubuklarına kesilebilir: yan yana duran $a$ uzunluğunda $b$ çubuktur. Bu yüzden tuğlalarla yapılan bir döşeme, $1 \times a$ çubuklarıyla bir döşeme verir ve @thm:tile-bars, $a$'nın $m$'yi ya da $n$'yi böldüğünü gösterir. Aynısı $b$ için de geçerlidir.
:::

İki bölme aynı kenarı kullanabilir. $1 \times 2$ tuğlaları $2 \times 3$ tahtasını döşer ve 1 ile 2'nin ikisi de 2'yi böler. N. G. de Bruijn sonucu uzaydaki kutular için ispatladı ve hangi tuğlaların bir kutuyu bu biçimde hep doldurduğunu buldu [@debruijn1969]. Onun ispatı @sec:tile-weights içindeki karmaşık boyamayı kullanır.

## İki yöndeki köşegenler

Bir boyama eksik bir parçanın yerini de bulabilir. Burada bir tahta çubuklarla ve tek bir hücreyle döşenmiştir.

::: example ex:tile-monomino (Üçlü çubuklar ve bir hücre)
$8 \times 8$ tahtası 21 tane $1 \times 3$ çubuğuyla ve tek bir hücreyle döşenmiştir. Tek hücre nerede olabilir?

$(x, y)$ hücresini $(x + y) \bmod 3$ rengine boyayın. Her çubuk her rengi bir kez kapsar ve tahtada 1 renginden 22 hücre, 0 ve 2 renklerinin her birinden 21 hücre vardır. 21 çubuk her renkten 21 hücre kapsar, bu yüzden tek hücrenin rengi 1'dir: $x + y \equiv 1 \pmod 3$. Tahtayı düşey orta doğrusuna göre yansıtın; bu yansıma $(x, y)$'yi $(7 - x, y)$'ye götürür. Yansıtılmış döşemenin tek hücresi $(7 - x, y)$ noktasındadır, bu yüzden $7 - x + y \equiv 1$ olur, yani $x - y \equiv 0 \pmod 3$. O zaman $2x \equiv 1$ olur, yani $x \equiv 2$ ve $y \equiv 2 \pmod 3$. Tek hücre $(2, 2)$, $(2, 5)$, $(5, 2)$ ve $(5, 5)$ hücrelerinden biridir. Dört yerin her biri uygundur: döşemeyi @exr:tile-monomino-build ister.
:::

İkinci boyama, yani $(x - y) \bmod 3$, öbür köşegenler boyunca uzanır. Bu boyama burada tahtanın bir simetrisinden çıktı. Bu yaygın bir hiledir: bir boyama birkaç aday bıraktığında, tahtanın bir simetrisini boyamaya uygulayın ve kesişimi alın.

::: check chk:tile-more-colours
1. $6 \times 10$, $8 \times 9$ ve $10 \times 15$ tahtalarından hangileri $1 \times 4$ çubuklarıyla döşenebilir? Ya $1 \times 6$ çubuklarıyla?
2. @thm:tile-bars ispatında $k = 5$, $r = 2$ ve $t = 3$ için köşenin 1 ve 3 renkli hücrelerini listeleyin.
3. $12 \times 15$ tahtası $2 \times 8$ tuğlalarıyla döşenebilir mi?
:::
