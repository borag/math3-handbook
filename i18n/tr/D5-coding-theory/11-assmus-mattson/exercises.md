---
title: "Alıştırmalar"
source: content/D5-coding-theory/11-assmus-mattson/exercises.md
source_hash: "fff185a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:asm-eight {level=1}
$[8, 4, 4]$ genişletilmiş Hamming kodunun ağırlığı 4 olan 14 kelimesi vardır. Bunların desteklerinin bir $3$-$(8, 4, 1)$ tasarımı oluşturduğunu, bu bölümün teoremleri olmadan ispatlayın.
:::

::: exercise exr:asm-lambda-two {level=1}
Bir $S(3, 4, 8)$ için $\lambda_2$, $\lambda_1$ ve $b$'yi hesaplayın. Kaç blok, verilen iki noktanın ikisini de içermez?
:::

::: exercise exr:asm-eleven {level=1}
Bir $S(4, 5, 11)$'in bloklarının sayısını önce @thm:asm-lambda-s ile, sonra bir $S(5, 6, 12)$'nin bir noktadan geçen bloklarından bulun.
:::

::: exercise exr:asm-recursion {level=2}
Bir $t$-$(v, k, \lambda)$ tasarımı ve $s < t$ olan $s$ elemanlı bir $S$ alt kümesi verilsin. Bir $p \notin S$ noktası ile $S$'yi ve $p$'yi içeren bir $B$ bloğundan oluşan $(p, B)$ ikililerini sayın. $(k - s) \lambda_s = (v - s) \lambda_{s+1}$ olduğunu ispatlayın ve buradan @thm:asm-lambda-s teoremini tümevarımla çıkarın.
:::

::: exercise exr:asm-quadruples {level=2}
$v \ge 4$ olsun. Bir $S(3, 4, v)$'nin yalnızca $v$'nin 6 ile bölümünden kalan 2 ya da 4 ise var olabileceğini ispatlayın. @ex:asm-hamming-family hangi $v$'ler için bir tane verir?
:::

::: exercise exr:asm-symmetric {level=2}
$2 \le k < v$ olan bir $2$-$(v, k, \lambda)$ tasarımının tam olarak $b = v$ bloğu vardır. Farklı herhangi iki bloğun tam olarak $\lambda$ ortak noktası olduğunu ispatlayın. Önce $\lambda_1 = k$ olduğunu gösterin, sonra $M^{\mathsf T} M = M^{-1} (M M^{\mathsf T}) M$'yi hesaplayın.
:::

::: exercise exr:asm-affine {level=2}
$m \ge 2$ ve $0 \le r \le m$ olsun. $\mathbb{F}_2^m$'nin, $A$ tersinir olmak üzere, $x \mapsto Ax + a$ dönüşümlerinin $\operatorname{RM}(r, m)$'yi kendisinin üzerine gönderdiğini ispatlayın. Bunların üç noktalı her kümeyi başka her birinin üzerine gönderebildiğini ispatlayın. $\operatorname{RM}(r, m)$'nin kelimeleri hangi tasarımları verir?
:::

::: exercise exr:asm-lean {level=2 lean=true}
Mathlib ile Lean 4'te `blocks`, sonlu bir tipin noktalarının sonlu kümelerinden oluşan bir `Finset` olsun. Blokların büyüklüklerinin toplamının, $x$'i içeren blokların sayısının $x$ noktaları üzerinden toplamına eşit olduğunu `Finset.sum_comm` ile ispatlayın.
:::

::: exercise exr:asm-one-weight {level=3}
$C$, $d \ge 2$ olan ikili bir $[n, k, d]$ kodu ve $t = d - 1$ olsun. $C^{\perp}$'in sıfırdan farklı tek bir ağırlığı olduğunu, bunun $w_1$ ve $w_1 \le n - t$ olduğunu varsayın. @thm:macw-krawtchouk teoremini doğrudan kullanarak, $t$ elemanlı her alt kümenin, ağırlığı $d$ olan kelimelerin desteklerinden tam olarak
$$ \lambda = n - t - 2w_1 + \frac{2w_1}{2^{n-t-k}} $$ {#eq:asm-one-weight}
tanesinde bulunduğunu ispatlayın. Bunu $[7, 4, 3]$ ve $[8, 4, 4]$ kodları için kontrol edin.
:::

::: exercise exr:asm-forty-eight {level=3}
Uzunluğu 48 olan genişletilmiş karesel kalan kodu, sıfırdan farklı ağırlıkları $12, 16, \dots, 36, 48$ olan ve ağırlığı 12 olan 17 296 kelimesi bulunan bir öz-dual $[48, 24, 12]$ kodudur. Bu kelimelerin bir $5$-$(48, 12, 8)$ tasarımı verdiğini ispatlayın. $\lambda_0, \dots, \lambda_4$ sayılarını hesaplayın.
:::

::: exercise exr:asm-hexads {level=3}
$\mathcal{G}_{12}$'nin ağırlığı 6 olan kelimelerinin desteklerinin bir $S(5, 6, 12)$ oluşturduğunu @thm:asm-assmus-mattson olmadan ispatlayın. Ağırlığı 6 olan ve desteklerinin beş ortak konumu bulunan iki kelimenin birbirinin katı olduğunu gösterin, sonra sayın.
:::

::: exercise exr:asm-split {level=3}
$D$, $\mathcal{G}_{24}$'ün bir dodekadı olsun. Bir oktadın $D$ ile 2, 4 ya da 6 ortak konumu olduğunu ve büyüklüğü 6 olan $O \cap D$ kümelerinin $D$ üzerinde bir $S(5, 6, 12)$ oluşturduğunu ispatlayın. Her türden kaç oktad vardır?
:::

::: exercise exr:asm-seven-unique {level=3}
Herhangi iki $S(2, 3, 7)$ Steiner sisteminin izomorf olduğunu ispatlayın. Aynı noktadan geçen üç blokla başlayın.
:::

::: exercise exr:asm-plane-code {level=3}
Mertebesi 10 olan bir projektif düzlemin var olduğunu varsayın ve $C$, uzunluğu 111 olan ve düzlemin doğrularının gerdiği ikili kod olsun.

1. $c \in C$ olsun. Her doğrunun $\operatorname{supp}(c)$ ile ortak noktalarının sayısının, $\operatorname{wt}(c)$ çift sayıysa çift sayı, $\operatorname{wt}(c)$ tek sayıysa tek sayı olduğunu ispatlayın.
2. $C$'nin en küçük uzaklığının 11 olduğunu ve ağırlığı 11 olan kelimelerinin doğrular olduğunu ispatlayın.
:::

::: exercise exr:asm-compute {level=3 compute=true}
$\mathcal{G}_{24}$'ün 759 oktadını listeleyin ve beş konumlu 42 504 kümenin her birinin tam olarak bir oktadda bulunduğunu kontrol edin. Sonra dodekadların bir $t$-tasarımı oluşturduğu en büyük $t$'yi bulun.
:::

::: exercise exr:asm-paper {level=4 source=assmusmattson1969}
$C$ bir öz-dual $[24, 12, 9]_3$ kodu olsun. Bütün ağırlıkları 3'e bölünür.

1. Ağırlığı 9, 12 ve 15 olan kelimelerin desteklerinin 5-tasarımları oluşturduğunu ispatlayın.
2. $C$'nin ağırlık dağılımını MacWilliams özdeşliğinden bulun ve bu tasarımlar için $\lambda = 6$, $576$ ve $8580$ olduğunu gösterin.
3. Makalenin böyle tasarımlar veren teoremini bulun. Varsayımını ve ispatını bizim gösterimimize çevirin ve onları @thm:asm-assmus-mattson ile karşılaştırın.
:::
