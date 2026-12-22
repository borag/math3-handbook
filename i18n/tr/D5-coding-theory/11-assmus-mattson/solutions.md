---
title: "Çözümler"
source: content/D5-coding-theory/11-assmus-mattson/solutions.md
source_hash: "69ab51a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:asm-opening
1. Doğru 356'dır, dolayısıyla üçüncü nokta 5'tir. 145 ve 246 doğrularının ortak noktası 4'tür.
2. $8 + 8 - 2 \cdot 4 = 8$.
3. Desteği bu olan $2^3 = 8$ kelime vardır. Bunların ikisi, $111$ ve $222$, $111$'in katıdır.
:::

::: answer chk:asm-designs
1. $\lambda_0 = \binom{9}{2}/\binom{3}{2} = 12$ blok ve bir noktadan geçen $\lambda_1 = 8/2 = 4$ blok vardır.
2. Hayır. $2 \le 6 < 16$ olduğu için Fisher eşitsizliği uygulanır ve $b \ge 16$ gerektirir.
3. $\lambda_1 - \lambda_2 = 253 - 77 = 176$.
:::

::: answer chk:asm-transitive
1. Kaydırmalar her konumu başka her konuma gönderebilir, dolayısıyla $t = 1$ uygundur ve destekler bir 1-tasarımı oluşturur. $t = 2$ için 15 kaydırma 105 ikili üzerinde geçişli olamaz.
2. $\lambda \ge 1$ için: $w < t$ elemanlı bir destek, $t$ elemanlı hiçbir alt küme içermez.
3. Yalnızca $t = n$ için; o zaman $t$ elemanlı bir tek alt küme vardır. $t < n$ için en az iki tane vardır.
:::

::: answer chk:asm-theorem
1. $t = 5$ için $12, 16, \dots, 36$ ağırlıkları en çok 43'tür, dolayısıyla $s = 7 = d - t$. $6 \le t \le 11$ için $n - t \ge 37$ sınırı yine $s = 7 > d - t$ bırakır. Demek ki $t = 5$.
2. Adım 2'de: denklemler, $C^T$'nin ağırlığı $1, \dots, s - 1$ olan kelimesinin olmamasını gerektirir ve onun ağırlıkları en az $d - t$'dir.
3. Burada $w \le 11$ için $w - \lfloor (w + 1)/2 \rfloor = \lfloor w/2 \rfloor < 6$'dır, dolayısıyla $v_0 = 11$.
:::

::: answer chk:asm-golay
1. $\lambda_2 - \lambda_3 = 77 - 21 = 56$.
2. $t = 6$ için $8, 12, 16$ ağırlıkları en çok 18'dir, dolayısıyla $s = 3$'tür, ama $d - t = 2$'dir.
3. Tümleyenler, ağırlığı 7 olan 253 destektir. Ağırlığı 16 olan bir kelime dört konumu, tümleyeni bunların hiçbirini içermediğinde içerir. Demek ki $\lambda = 253 \cdot \binom{16}{4} / \binom{23}{4} = 253 \cdot 1820/8855 = 52$.
:::

::: answer chk:asm-witt
1. @thm:act-orbit-stabilizer gereğince $244\,823\,040/759 = 322\,560$ tane vardır.
2. @thm:asm-witt ve @ex:asm-count-systems örneğindeki argüman gereğince $24!/244\,823\,040$.
3. Birim permütasyon, çünkü $(1, 2, 3, 4, 5)$'i kendisine gönderen tek bir otomorfizma vardır.
:::

::: answer chk:asm-limits
1. $\lambda_1 = 42/6 = 7$ ve $b = 43$. Fisher eşitsizliği $b \ge 43$ gerektirir ve onu dışlamaz. Bu, mertebesi 6 olan düzlemdir; onu başka bir teorem dışlar.
2. $11 + 11 - 2 = 20$.
3. Hayır. O, tasarımlar hakkında bir ifadedir ve ispatı programlara dayanır. Sertifikalı bağımsız programlar bir hatayı daha az olası kılar.
:::

## Alıştırmalar

::: solution exr:asm-eight
Ağırlığı 4 olan ve desteklerinin üç ortak konumu bulunan iki farklı kelimenin toplamının ağırlığı 2 olurdu, ama en küçük uzaklık 4'tür. Demek ki üç konumlu her küme en çok bir destekte bulunur. 14 destek böyle $14 \cdot 4 = 56 = \binom{8}{3}$ küme içerir, dolayısıyla her küme tek bir destekte bulunur.
:::

::: solution exr:asm-lambda-two
$\lambda_2 = \binom{6}{1}/\binom{2}{1} = 3$, $\lambda_1 = \binom{7}{2}/\binom{3}{2} = 7$ ve $b = \binom{8}{3}/\binom{4}{3} = 14$. @prop:asm-avoid gereğince $14 - 2 \cdot 7 + 3 = 3$ blok, verilen iki noktanın ikisini de içermez.
:::

::: solution exr:asm-eleven
$b = \binom{11}{4}/\binom{5}{4} = 330/5 = 66$. Bir $S(5, 6, 12)$'nin her noktadan geçen $132 \cdot 6/12 = 66$ bloğu vardır ve noktayı çıkarmak bir $S(4, 5, 11)$'in bloklarını verir.
:::

::: solution exr:asm-recursion
$s = t$'den $s = 0$'a doğru tümevarımla, $s$ elemanlı her alt kümenin aynı $\lambda_s$ sayıda blokta bulunduğunu ve $\lambda_t = \lambda$ olduğunu gösteriyoruz. $s < t$ olan $S$, $m$ blokta bulunsun. Bu blokların her birinin $S$'nin dışında $k - s$ noktası vardır, dolayısıyla $m(k - s)$ ikili vardır. $v - s$ tane $p \notin S$ noktası vardır ve $S \cup \{p\}$, $\lambda_{s+1}$ blokta bulunur. Demek ki $m(k - s) = (v - s)\lambda_{s+1}$. $k > s$ olduğu için $m$ sayısı $S$'ye bağlı değildir. Bu denklemlerin çarpımı
$$ \lambda_s = \lambda \prod_{i=s}^{t-1} \frac{v - i}{k - i} , $$
olur ve $\binom{v-s}{t-s} = \prod_{i=s}^{t-1} (v - i) / (t - s)!$ olduğu için bu, @eq:asm-lambda-s eşitliğidir.
:::

::: solution exr:asm-quadruples
$\lambda_2 = (v - 2)/2$ ve $\lambda_1 = (v - 1)(v - 2)/6$ sayıları tam sayıdır. Demek ki $v$ çift sayıdır ve 3, $(v - 1)(v - 2)$'yi böler, dolayısıyla 3, $v$'yi bölmez. Geriye 2 ve 4 kalanları kalır. Örnek, $r \ge 2$ ile $v = 2^r$ olan sistemleri verir.
:::

::: solution exr:asm-symmetric
$b k = v \lambda_1$ ve $b = v$'den $\lambda_1 = k$ elde ederiz. @thm:asm-fisher teoreminin ispatı gereğince $M^{\mathsf T}$ kare matrisinin sıfır uzayı $\{0\}$'dır, dolayısıyla $M$ tersinirdir. $J$, bütün elemanları 1 olan $v \times v$ matris olsun. $M$'nin her satırının ve her sütununun toplamı $k$'dir, dolayısıyla $MJ = kJ = JM$. Demek ki $M^{-1} J = \frac{1}{k} J$ ve $M^{-1} J M = J$'dir. $M M^{\mathsf T} = (k - \lambda) I + \lambda J$ ile $M^{\mathsf T} M = (k - \lambda) I + \lambda J$ elde ederiz. Bunun farklı iki bloğa karşılık gelen elemanı onların ortak noktalarını sayar ve $\lambda$'dır.
:::

::: solution exr:asm-affine
$f$ derecesi en çok $r$ olan bir polinomsa, $x_i^2 = x_i$ ile indirgemeden sonra $f(Ax + a)$ da öyledir. Böyle bir dönüşümün tersi aynı biçimdedir. Demek ki her dönüşüm konumlara bir permütasyon uygular ve kodu kendisinin üzerine gönderir.

$x, y, z$ üç farklı nokta olsun. $x + y$ ve $x + z$ vektörleri sıfırdan ve birbirinden farklıdır, dolayısıyla $\mathbb{F}_2$ üzerinde doğrusal bağımsızdır. Aynısı $x', y', z'$ için geçerlidir. Demek ki tersinir bir $A$, $x + y$'yi $x' + y'$'ye ve $x + z$'yi $x' + z'$'ye gönderir ve $u \mapsto A(u + x) + x'$; $x, y, z$'yi $x', y', z'$'ye gönderir. @thm:asm-transitive gereğince, ortaya çıkan her $w \ge 3$ ağırlığının kelimelerinin destekleri bir 3-tasarımı oluşturur.
:::

::: solution exr:asm-lean
```lean
import Mathlib.Algebra.BigOperators.Group.Finset.Sigma
import Mathlib.Algebra.BigOperators.Ring.Finset

example {α : Type*} [Fintype α] [DecidableEq α] (blocks : Finset (Finset α)) :
    ∑ B ∈ blocks, B.card = ∑ x : α, (blocks.filter (fun B => x ∈ B)).card := by
  simp_rw [Finset.card_filter]
  rw [Finset.sum_comm]
  refine Finset.sum_congr rfl fun B _ => ?_
  simp
```
Birinci adımdan sonra sağ taraf 0 ve 1 sayılarının bir çift toplamıdır. İkinci adım iki toplamın yerlerini değiştirir. Son adım, $x$ üzerinden toplamın $B$'nin büyüklüğü olduğunu söyler.
:::

::: solution exr:asm-one-weight
$T$'nin $t$ elemanı olsun ve $N = n - t$ diyelim. Adım 1'deki gibi $C^T$'nin uzaklığı en az $d - t = 1$'dir ve onun duali $D_T$'nin $K = 2^{N-k}$ kelimesi vardır: 0 ve ağırlığı $w_1$ olan $K - 1$ kelime. @thm:macw-krawtchouk teoremini $K_1(X) = N - 2X$ ile $D_T$'ye uygulayın. $C^T$'nin ağırlığı 1 olan kelimelerinin sayısı şudur:
$$ \frac{1}{K} \bigl( N + (K - 1)(N - 2w_1) \bigr) = N - 2w_1 + \frac{2w_1}{K} . $$
Ağırlığı 1 olan bir kelimeye dönüşen bir kod kelimesinin ağırlığı en çok $1 + t = d$'dir. Demek ki ağırlığı $d$'dir ve $T$'nin tamamında 1'dir. Demek ki bu sayı $\lambda$'dır.

$[7, 4, 3]$ kodu için $t = 2$, $w_1 = 4$ ve $K = 2$, $5 - 8 + 4 = 1$ verir. $[8, 4, 4]$ kodu için $t = 3$, $w_1 = 4$ ve $K = 2$ aynısını verir.
:::

::: solution exr:asm-forty-eight
$t = 5$ olsun. Dual kodun en çok 43 olan ağırlıkları $12, 16, 20, 24, 28, 32, 36$'dır. Demek ki $s = 7 = 12 - 5$'tir ve @thm:asm-assmus-mattson, $\lambda = 17\,296 \binom{12}{5} / \binom{48}{5} = 17\,296 \cdot 792/1\,712\,304 = 8$ ile bir 5-tasarımı verir. @exr:asm-recursion gereğince $\lambda_4 = 8 \cdot 44/8 = 44$, $\lambda_3 = 44 \cdot 45/9 = 220$, $\lambda_2 = 220 \cdot 46/10 = 1012$, $\lambda_1 = 1012 \cdot 47/11 = 4324$ ve $\lambda_0 = 4324 \cdot 48/12 = 17\,296$'dır.
:::

::: solution exr:asm-hexads
$c$ ve $c'$, ağırlığı 6 olan ve desteklerinin en az beş ortak konumu bulunan kelimeler olsun. Beş ortak konumda $c_i/c'_i$ oranları 1 ya da $-1$'dir, dolayısıyla bir $a$ değeri en az üç kez ortaya çıkar. İki destekte birlikte en çok $6 + 6 - 5 = 7$ konum vardır. Demek ki $c - ac'$'nün ağırlığı en çok $7 - 3 = 4 < 6$'dır ve $c = ac'$ olur.

Demek ki 264 kelimenin $264/2 = 132$ desteği vardır ve hiçbir beş konum bunların ikisinde birden bulunmaz. Destekler beş konumlu $132 \cdot 6 = 792 = \binom{12}{5}$ küme içerir, dolayısıyla her küme tek bir destekte bulunur.
:::

::: solution exr:asm-split
$O$'nun $D$ ile $j$ ortak konumu olsun. İki kelimenin toplamının ağırlığı $20 - 2j$'dir; bu, 4 ile 20 arasında olduğu için 8, 12 ya da 16 olmalıdır. Demek ki $j$ 6, 4 ya da 2'dir. $D$'nin beş konumu tek bir oktadda bulunur. Bu oktadın $D$ ile en az beş ortak konumu vardır, dolayısıyla altı ortak konumu vardır. Demek ki büyüklüğü 6 olan $O \cap D$ kümeleri $D$ üzerinde bir $S(5, 6, 12)$ oluşturur. Farklı iki oktad aynı kümeyi vermez, çünkü en çok dört ortak konumları vardır. Demek ki $j = 6$ olan 132 oktad vardır.

$D$'nin tümleyeni de bir dodekaddır ve $j = 2$, $O$'nun onunla altı ortak konumu olduğu anlamına gelir. Demek ki $j = 2$ olan 132 oktad ve $j = 4$ olan $759 - 264 = 495$ oktad vardır.
:::

::: solution exr:asm-seven-unique
$p$ bir nokta olsun. $p$ üç blokta bulunur ve bunlar öteki noktaları $\{a, a'\}$, $\{b, b'\}$ ve $\{c, c'\}$ ikililerine ayırır. Öteki dört blok ne $p$'yi ne de bu ikililerden herhangi birini içerir, dolayısıyla her biri her ikiliden tek bir nokta içerir. Gerekirse $c$ ve $c'$ adlarının yerlerini değiştirin; böylece $a$ ve $b$'den geçen blok $abc$ olsun. $a$ ve $b'$'den geçen blok $c$'yi içeremez, çünkü $a$ ve $c$ zaten birliktedir. Demek ki o $ab'c'$'dür. Aynı yolla $a'$ ve $b$'den geçen blok $a'bc'$, sonuncusu da $a'b'c$'dir. Demek ki noktaların uygun adlarıyla böyle her sistem bu biçimdedir ve adlar bir izomorfizma verir.
:::

::: solution exr:asm-plane-code
1. Bir doğrunun 11 noktası vardır ve farklı iki doğrunun tek bir ortak noktası vardır. Demek ki $m$ doğrunun toplamının ağırlığı ancak ve ancak $m$ tek sayıysa tek sayıdır. Bir $\ell$ doğrusunun $m$ doğrunun her biriyle ortak noktalarının sayısı tek sayıdır: 11 ya da 1. Demek ki $\ell$'nin toplamla ortak noktalarının sayısı ancak ve ancak $m$ tek sayıysa tek sayıdır.

2. $c \ne 0$'ın ağırlığı çift sayı ve $p \in \operatorname{supp}(c)$ olsun. $p$'den geçen 11 doğrunun her biri desteğin ikinci bir noktasını içerir. Bu noktalar farklıdır, dolayısıyla $\operatorname{wt}(c) \ge 12$.

$w = \operatorname{wt}(c)$ tek sayı olsun ve $x_\ell \ge 1$, desteğin $\ell$ doğrusu üzerindeki noktalarının sayısı olsun. Her nokta 11 doğru üzerindedir, dolayısıyla $\sum x_\ell = 11w$. 111 doğru vardır, dolayısıyla $11 w \ge 111$ ve $w \ge 11$. $w = 11$ için $\sum (x_\ell - 1) = 121 - 111 = 10$'dur. Desteğin noktalarının her sıralı ikilisi bir tek doğru üzerindedir, dolayısıyla $\sum x_\ell (x_\ell - 1) = 110$. $x$ en büyük $x_\ell$ ise $110 \le 10x$ olur. Demek ki $x = 11$'dir ve destek bir doğrudur. Doğruların kendilerinin ağırlığı 11'dir.
:::

::: solution exr:asm-compute
`examples/D5/designs` içindeki `Supports` ve `Lambda` programları bunu birkaç saniyede yapar. Oktadlar $t = 5$ için $\lambda = 1$ verir. Dodekadlar $t = 5$ için $\lambda = 48$ verir. $t = 6$ için sayı sabit değildir: bir oktadın altı konumu ile hiçbir oktadda bulunmayan altı konumun sayımları farklıdır.
:::

::: hint exr:asm-paper
Madde 1 için $t = 5$ alın: en çok 19 olan ağırlıklar $9, 12, 15, 18$'dir, dolayısıyla $s = 4 = 9 - 5$. @eq:asm-v0 eşitsizliğinin sol tarafı $\lfloor w/2 \rfloor$'dir, dolayısıyla $v_0 = 17$. Madde 2'de altı bilinmeyen $A_9, A_{12}, \dots, A_{24}$ sayısı, $r = 0, \dots, 5$ için @eq:macw-binomial-moments eşitliklerini sağlar. Çözüm $A_9 = 4048$, $A_{12} = 61\,824$ ve $A_{15} = 242\,880$ ile başlar. Her destek iki kelimeye aittir.
:::
