---
title: "Matrisle verilen yöntemler"
source: content/N23-special-functions-asymptotics-approximation/03-summability/02-smby-matrix.md
source_hash: "2021fa2b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kurallar ve matrisler

$\sigma_n$ Cesàro ortalaması, $s_0, \dots, s_n$ sayılarının $\frac{1}{n + 1}$ katsayılarıyla bir birleşimidir. Şimdi her katsayı tablosuna izin veriyoruz. Bir yöntem $(s_n)$ *dizisi* üzerinde etki eder. Yöntem $s_n = a_0 + \dots + a_n$ kısmi toplamlarının dizisini topluyorsa $\sum a_n$ *serisini* topladığını söyleriz. Bir serinin terimleri için her zaman tek indisli $a_n$, bir matrisin elemanları için iki indisli $a_{nk}$ yazarız.

::: definition def:smby-method (Toplanabilme yöntemi) {lean="none: Mathlib has no summability methods for divergent series"}
Karmaşık dizilerin belli bir kümesinin, yani *tanım kümesinin*, her dizisine bir $s = M\text{-}\lim s_n$ sayısı veren bir $M$ kuralına **toplanabilme yöntemi** (summability method) denir. Tanım kümesindeki bir dizi, $M$ ile $s$'ye *toplanabilirdir*. Tanım kümesinde her yakınsak dizi bulunan ve bu dizilerin her biri için $M\text{-}\lim s_n = \lim s_n$ olan bir yönteme **düzenli toplanabilme yöntemi** (regular summability method) denir.

$A = (a_{nk})_{n, k \ge 0}$ sonsuz bir karmaşık matris olsun. $A$'nın yöntemi, aşağıdaki seri her $n \ge 0$ için yakınsıyorsa ve $n \to \infty$ iken $t_n \to s$ oluyorsa $(s_k)$ dizisini $s$'ye toplar:
$$ t_n = \sum_{k=0}^{\infty} a_{nk} s_k $$ {#eq:smby-transform}
Yöntemi düzenli olan bir $A$ matrisine de *düzenli* (regüler) deriz.
:::

Bu türden bir yöntem doğrusaldır, çünkü toplamlar ve limitler doğrusaldır. Cesàro ortalamalarının matrisinde $k \le n$ için $a_{nk} = \frac{1}{n + 1}$, $k > n$ için $a_{nk} = 0$'dır. Köşegenin üstünde sıfırlar bulunan böyle bir matrise *üçgensel* denir; o zaman @eq:smby-transform sonlu bir toplamdır.

::: theorem thm:smby-silverman-toeplitz (Silverman-Toeplitz teoremi) {lean="none: Mathlib has the Banach-Steinhaus theorem, but no summability methods"}
Karmaşık $A = (a_{nk})$ matrisi ancak ve ancak şu üç koşul sağlanıyorsa düzenlidir.

1. Her $n \ge 0$ için $\sum_{k=0}^{\infty} |a_{nk}| \le C$ olan bir $C$ sayısı vardır.
2. Her $k$ için, $n \to \infty$ iken $a_{nk} \to 0$ olur.
3. $n \to \infty$ iken $\sum_{k=0}^{\infty} a_{nk} \to 1$ olur.
:::

::: proof
*Koşullar yeterlidir.* $s_k \to s$ ve $H$, $|s_k - s|$ sayılarının bir sınırı olsun. $(s_k)$ sınırlı olduğundan $\sum_k a_{nk} s_k$ serisi koşul 1 gereğince mutlak yakınsar. Şunu yazarız:
$$ t_n - s = \sum_{k=0}^{\infty} a_{nk} (s_k - s) + s \Big( \sum_{k=0}^{\infty} a_{nk} - 1 \Big) . $$ {#eq:smby-split}
Son parça koşul 3 gereğince 0'a yakınsar. Birinci parça için $\varepsilon > 0$ olsun ve $k \ge K$ için $|s_k - s| \le \varepsilon$ olacak biçimde $K$ seçin. O zaman şu geçerlidir:
$$ \Big| \sum_{k=0}^{\infty} a_{nk} (s_k - s) \Big| \le H \sum_{k < K} |a_{nk}| + \varepsilon \sum_{k \ge K} |a_{nk}| \le H \sum_{k < K} |a_{nk}| + C \varepsilon . $$
$k < K$ üzerinden toplamın terim sayısı sabittir ve terimlerin her biri koşul 2 gereğince 0'a yakınsar. Dolayısıyla sol taraf büyük $n$'ler için en çok $2 C \varepsilon + \varepsilon$'dur. Demek ki $t_n \to s$'dir.

*Koşul 2 ve 3 gereklidir.* $A$ düzenli olsun. $k$ yerinde $1$, başka her yerde $0$ olan dizi 0'a yakınsar ve dönüşümü $t_n = a_{nk}$'dir. Bu, koşul 2'dir. Bütün $k$'ler için $s_k = 1$ olan dizi $t_n = \sum_k a_{nk}$ verir; bu toplam var olmalı ve 1'e yakınsamalıdır. Bu, koşul 3'tür.

*Koşul 1 gereklidir.* $c$, bütün yakınsak karmaşık dizilerin $\lVert x \rVert = \sup_k |x_k|$ normlu uzayı olsun. Yakınsak dizilerin düzgün limiti yakınsak olduğundan bu bir Banach uzayıdır. [[banach-steinhaus-theorem|Banach-Steinhaus teoremini]] (@thm:omap-banach-steinhaus) iki kez kullanırız.

Önce $n$'yi sabit tutun. $K \ge 0$ ve $x \in c$ için $T_{n,K} x = \sum_{k \le K} a_{nk} x_k$ olsun. Bu fonksiyonelin normu $\sum_{k \le K} |a_{nk}|$'dir. Üçgen eşitsizliği gereğince norm en çok bu sayıdır. Öbür yön için, $k \le K$ ve $a_{nk} \ne 0$ ise $x_k = \overline{a_{nk}} / |a_{nk}|$, bütün öbür $k$'ler için $x_k = 0$ alın. Bu dizi sıfırlarla biter, dolayısıyla $c$'dedir. Normu en çok 1'dir ve $T_{n,K} x = \sum_{k \le K} |a_{nk}|$ olur. $A$ düzenli olduğundan $T_{n,K} x$, her $x \in c$ için $K \to \infty$ iken yakınsar. Banach-Steinhaus teoremi gereğince normlar $K$'ye göre sınırlıdır, dolayısıyla $\sum_k |a_{nk}| < \infty$'dur.

Şimdi $T_n x = \sum_{k=0}^{\infty} a_{nk} x_k$, yani $T_{n,K} x$'lerin limiti olsun. O zaman $|T_n x| \le \lVert x \rVert \sum_k |a_{nk}|$'dir ve yukarıdaki test dizileri her $K$ için $\lVert T_n \rVert \ge \sum_{k \le K} |a_{nk}|$ olduğunu gösterir. Demek ki $\lVert T_n \rVert = \sum_k |a_{nk}|$'dir. $A$ düzenli olduğundan $T_n x = t_n$, her $x \in c$ için $n \to \infty$ iken yakınsar. Banach-Steinhaus teoremi $\sup_{n \ge 0} \lVert T_n \rVert < \infty$ verir ve bu, ilk satırlar da dâhil bütün satırlar için koşul 1'dir.
:::

Bu sonuç **Silverman-Toeplitz teoremi**dir (Silverman-Toeplitz theorem). Birinci yarısı temel araçlarla ispatlanır ve onu birçok kez kullanırız. Sıfıra yakınsayan diziler için, yine bize gereken bir varyantı vardır: koşul 1 ve 2 sağlanıyorsa ve $s_k \to 0$ ise $t_n \to 0$ olur. Bu, @eq:smby-split eşitliğinde $s = 0$ ile aynı ispattır ve koşul 3 kullanılmaz.

::: example ex:smby-three-matrices (Üç matrisin satır toplamları)
@fig:smby-matrix üç üçgensel matrisin ilk satırlarını gösterir.

(a) Cesàro ortalamalarının matrisi. Mutlak satır toplamları 1, satır toplamları 1'dir ve $k$ sütunundaki elemanlar $\frac{1}{n + 1} \to 0$'dır. Matris düzenlidir.

(b) $a_{nk} = 2^{-n} \binom nk$ olan matris. Elemanlar $\ge 0$'dır ve satır toplamları $2^{-n} (1 + 1)^n = 1$'dir. $k$ sütununda $2^{-n} \binom nk \le 2^{-n} n^k \to 0$ olur. Matris düzenlidir ve @sec:smby-euler kısmındaki Euler ortalamalarının matrisidir.

(c) $t_n = (n + 1) s_n - n s_{n-1}$'in matrisi. Satır toplamları $(n + 1) - n = 1$'dir ve her sütunda 0 olmayan yalnızca iki eleman vardır. Dolayısıyla koşul 2 ve 3 sağlanır. Ama mutlak satır toplamları $2n + 1$'dir ve sınırlı değildir. Matris düzenli değildir. Gerçekten, sıfıra yakınsayan $s_k = \frac{(-1)^k}{k + 1}$ dizisini $t_0 = 1$ ve $n \ge 1$ için $t_n = 2 (-1)^n$ dizisine gönderir; bu dizi yakınsamaz.
:::

::: figure fig:smby-matrix {fig=n23-smby-matrix width=1}
Üç üçgensel matrisin $n = 0, \dots, 9$ satırları; $n$ aşağıya, $k$ sağa doğru artar. Bir karenin koyuluğu, $|a_{nk}|$'nin kendi satırındaki en büyük mutlak değere oranıdır. (a) Cesàro ortalamaları ağırlığı, $k \le n$ olan bütün $s_k$'lere yayar. (b) $2^{-n} \binom nk$ ağırlıkları $k = \frac n2$ çevresinde sağa kayar. (c) $(n + 1) s_n - n s_{n-1}$'in matrisi düzenli değildir, çünkü elemanları büyür. Resim bunu göstermez, çünkü her satırın kendi ölçeği vardır.
:::

## Düzenli bir matrisin yapamadığı

Bir düzenli matris bütün sınırlı dizileri toplayabilir mi? Öyle olsaydı bu diziler için başka bir yönteme gerek kalmazdı. Cevap hayırdır ve matrisi iyi seçmek de işe yaramaz.

::: theorem thm:smby-steinhaus (Steinhaus teoremi) {lean="none: Mathlib has no summability methods for divergent series"}
Her düzenli $A$ matrisi için, sıfırlardan ve birlerden oluşan ve $A$'nın yönteminin toplamadığı bir dizi vardır.
:::

::: proof
Diziyi bloklar hâlinde kurarız. Her adımda belli bir satırın ağırlığı neredeyse bütünüyle yeni bir bloğun üzerinde bulunur.

$k_0 = -1$ olsun. $j = 1, 2, \dots$ için ($n_0 = 0$ ile) bir $n_j > n_{j-1}$ satırı ve ardından bir $k_j > k_{j-1}$ indisi, şunlar sağlanacak biçimde seçeriz:
$$ \sum_{k \le k_{j-1}} |a_{n_j k}| \le \frac18 , \qquad \Big| \sum_{k=0}^{\infty} a_{n_j k} - 1 \Big| \le \frac18 , \qquad \sum_{k > k_j} |a_{n_j k}| \le \frac18 . $$
İlk ikisi @thm:smby-silverman-toeplitz teoreminin 2. ve 3. koşulları gereğince bütün büyük $n_j$'ler için olanaklıdır. Üçüncüsü bütün büyük $k_j$'ler için sağlanır, çünkü koşul 1 gereğince satır mutlak toplanabilirdir.

$k_{j-1} < k \le k_j$ için, $j$ tek sayıysa $s_k = 1$, $j$ çift sayıysa $s_k = 0$ olsun. $(s_k)$ sınırlı olduğundan bütün $t_n$ dönüşümleri vardır.

$j$ tek sayı olsun. $1 - s_k$ sayısı $j$ numaralı blokta 0, başka yerlerde 0 ya da 1'dir. Dolayısıyla
$$ | t_{n_j} - 1 | \le \Big| \sum_{k=0}^{\infty} a_{n_j k} - 1 \Big| + \Big| \sum_{k=0}^{\infty} a_{n_j k} (1 - s_k) \Big| \le \frac18 + \frac18 + \frac18 = \frac38 . $$
$j$ çift sayı olsun. O zaman $j$ numaralı blokta $s_k = 0$'dır ve $|t_{n_j}| \le \frac18 + \frac18 = \frac14$ olur. Demek ki sonsuz çoklukta $t_n$, $|t| \le \frac14$ diskinde, sonsuz çoklukta $t_n$ de $|t - 1| \le \frac38$ diskinde bulunur. Bu disklerin uzaklığı $\frac38$'dir, yani $(t_n)$ yakınsamaz.
:::

Düzenli bir yöntem, bütün ağırlıklar $\ge 0$ ise, sınırlı bir diziyi değer aralığının dışına da çıkaramaz. Cesàro ortalamaları için bu açıktır. Genel bir matriste satır toplamları 1 olmayabilir ve ifade limitler hakkındadır.

::: proposition prop:smby-core (Limitler liminf ile limsup arasında kalır) {lean="none: Mathlib has no summability methods for divergent series"}
$A$, bütün $n, k$ için $a_{nk} \ge 0$ olan düzenli bir matris olsun. Her sınırlı gerçek $(s_k)$ dizisi için şu geçerlidir:
$$ \liminf_{k \to \infty} s_k \le \liminf_{n \to \infty} t_n \le \limsup_{n \to \infty} t_n \le \limsup_{k \to \infty} s_k . $$ {#eq:smby-core}
:::

::: proof
$L = \limsup s_k$, $|s_k| \le H$ ve $\varepsilon > 0$ olsun. $k \ge K$ için $s_k \le L + \varepsilon$ olan bir $K$ vardır. $k < K$ için $|L| \le H$ olduğundan $s_k \le (L + \varepsilon) + 2H$'dir. Ağırlıklar $\ge 0$'dır, dolayısıyla
$$ t_n \le (L + \varepsilon) \sum_{k=0}^{\infty} a_{nk} + 2H \sum_{k < K} a_{nk} . $$
$n \to \infty$ iken sağ taraf koşul 3 ve 2 gereğince $L + \varepsilon$'a yakınsar. Demek ki her $\varepsilon > 0$ için $\limsup t_n \le L + \varepsilon$'dur ve bu, son eşitsizliktir. İlk eşitsizlik, son eşitsizliğin $(-s_k)$ dizisi için yazılmış biçimidir. Ortadaki eşitsizlik her zaman doğrudur.
:::

::: example ex:smby-core (İşaretli ağırlıklar aralığın dışına çıkabilir)
$t_n = 2 s_n - s_{n-1}$'in ($t_0 = s_0$ ile) matrisi düzenlidir: mutlak satır toplamları en çok 3, satır toplamları 1'dir. $s_k = (-1)^k$ için $n \ge 1$ olduğunda $t_n = 3 (-1)^n$ verir. Demek ki @prop:smby-core içindeki $a_{nk} \ge 0$ koşulu gereklidir.
:::

Bazı yöntemler $n$ indisinin yerine sürekli bir parametre kullanır. Abel yöntemi $x \to 1-$ iken $\sum_k (1 - x) x^k s_k$'nin limitini alır. @thm:smby-silverman-toeplitz teoreminin yeterlilik yarısı bunları kapsar: $(0, 1)$ içinde $x_n \to 1$ olan her dizi boyunca limit varsa $x \to 1-$ iken limit de vardır ve o zaman $a_{nk} = (1 - x_n) x_n^k$ bir matristir.

::: check chk:smby-matrix
1. Hangi $c \in \mathbb{C}$ sayıları için $t_n = c s_n + (1 - c) s_{n+1}$'in matrisi düzenlidir?
2. $t_n = s_n + s_0$'ın matrisi için üç koşuldan hangileri sağlanmaz? Sağlanmayan her koşul için, bunu gösteren yakınsak bir dizi bulun.
3. @thm:smby-steinhaus teoreminin Cesàro ortalamaları için ispatında, $j$ numaralı blok kendisinden önceki bütün bloklarla karşılaştırıldığında ne kadar uzun olmalıdır?
:::
