---
title: "Çözümler"
source: content/T4-elliptic-curves/11-congruent-numbers/solutions.md
source_hash: "7291b0dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cnum-problem
1. Evet. $54 = 6 \cdot 3^2$ olduğundan $9, 12, 15$ üçgeninin alanı $54$'tür. 2. $(u, v) = (2, 1)$ ve $uv(u - v)(u + v) = 2 \cdot 1 \cdot 1 \cdot 3 = 6$. 3. $c/2 = 5/2$ ile: $1/4$, $25/4$ ve $49/4$, yani ortak farkı 6 olan $1/2$, $5/2$ ve $7/2$ sayılarının kareleri.
:::

::: answer chk:cnum-curve
1. $x = 6 \cdot 3/(5 - 4) = 18$ ve $y = 72/(5 - 4) = 72$ olur, yani tablodaki gibi $(18, 72)$. 2. $a = (16 - 25)/6 = -3/2$, $b = 2 \cdot 5 \cdot (-4)/6 = -20/3$ ve $c = (16 + 25)/6 = 41/6$ olur. Alan $\frac12 \cdot \frac32 \cdot \frac{20}{3} = 5$ olur. 3. Burada $D = 4 \cdot (-36)^3 = -186624$ olur ve $186624 = 81 \cdot 2304$ olduğundan $y^2 = 81$ onu böler. Bu yüzden Nagell-Lutz $(-3, 9)$ noktasına izin verir. Nokta bir sonraki adımda elenir: $x(2P) = 25/4$ bir tam sayı değildir.
:::

::: answer chk:cnum-torsion
1. 3 modülünde $x^3 - 25x \equiv x^3 - x$ olur ve bu, $x = 0, 1, 2$ için 0'dır. Bu yüzden $\tilde{E}_5(\mathbb{F}_3)$, $O$ ile mertebesi 2 olan üç noktadan, yani dört noktadan oluşur. $3 \nmid 2 \cdot 4 \cdot 5^6$ olduğundan burulmanın mertebesi 4'ü böler ve burulma, mertebesi en çok 2 olan dört noktayı içerir. 2. $y$-koordinatı 0 değildir, bu yüzden @thm:cnum-torsion içindeki dört burulma noktasından biri değildir. 3. $d \in \{\pm 1, \pm 2, \pm 3, \pm 6\}$ olmak üzere $12 = du^2/t^2$: $d = 3$, $u = 2$, $t = 1$.
:::

::: answer chk:cnum-twists
1. $E_{10} = E_1^{(10)}$. İki eğri, $x = 10X$, $y = 10\sqrt{10}\,Y$ ile $\mathbb{Q}(\sqrt{10})$ üzerinde izomorftur. 2. $(2/13) = -1$ olduğundan $\#E_2(\mathbb{F}_{13}) = 14 + 6 = 20$ olur. $4^2 = 16 \equiv 3$ olduğundan $(3/13) = 1$ olur, bu yüzden $\#E_3(\mathbb{F}_{13}) = 14 - 6 = 8$ olur. 3. $13 \equiv 5$ ve $14 \equiv 6 \pmod 8$ olur, bu yüzden kök numarası $-1$'dir ve rankın tek sayı olması öngörülür. $17 \equiv 1 \pmod 8$ olur, bu yüzden kök numarası $+1$'dir ve rankın çift sayı olması öngörülür.
:::

::: answer chk:cnum-tunnell
1. $x^2 + 2y^2 + 8z^2 = 3$ denkleminin çözümleri $(\pm 1, \pm 1, 0)$'dır, bu yüzden $A(3) = 4$ ve aynı şekilde $B(3) = 4$ olur. $4 \neq 8$ olduğundan 3 kongrüent değildir. 2. $13 \equiv 5 \pmod 8$ olur ve @prop:cnum-tunnell-zero $A(13) = 0$ verir. 3. $x^2 + 4y^2 + 8z^2 = 21$ denkleminin $z = 0$ olan çözümü yoktur, $z = \pm 1$ için ise $(\pm 3, \pm 1)$ çözümleri vardır. Demek ki $C(21) = 8$ ve $D(21) = 0$ olur. $8 \neq 0$ olduğundan 42 kongrüent değildir.
:::

::: answer chk:cnum-known
1. İkisi için de evet. $101$, $101 \equiv 5 \pmod 8$ olan bir asaldır ve $19 \equiv 3 \pmod 4$ olmak üzere $38 = 2 \cdot 19$ olur. İkisi de @prop:cnum-heegner önermesinden çıkar. 2. $E_n$ eğrisinin rankının paritesinin, L-fonksiyonunun sıfır olma mertebesinin paritesiyle aynı olduğu ya da Ш$(E_n)$ grubunun sonlu olduğu. Bunlardan herhangi biri yeter. 3. Rank, @thm:cnum-congruent-rank gereğince pozitif ve @thm:cnum-parity teoreminin 3. maddesi gereğince çifttir. Demek ki en az 2'dir.
:::

## Alıştırmalar

::: solution exr:cnum-area-six
$a = (144 - 36)/36 = 3$, $b = 2 \cdot 6 \cdot 12/36 = 4$ ve $c = (144 + 36)/36 = 5$ olur. Alan $3 \cdot 4/2 = 6$ olur. Geri dönüş: $x = 6 \cdot 4/(5 - 3) = 12$ ve $y = 72/2 = 36$.
:::

::: solution exr:cnum-four
Alanı 4 olan bir üçgen $1/2$ ile ölçeklenince alanı 1 olur; bu, @thm:dio-right-triangle gereğince imkânsızdır. Demek ki 4 kongrüent değildir. İkinci yol: $(x, y) \mapsto (4x, 8y)$, $E_1$ eğrisinden $E_4$ eğrisine bir izomorfizmadır; bu, @sec:cnum-curve kısmındaki $k = 2$ ölçeklemesidir. @prop:tdsc-x3-minus-x gereğince $E_1$ eğrisinin rankı 0'dır, bu yüzden $E_4$ eğrisinin rankı da 0'dır ve @thm:cnum-congruent-rank gereğince 4 kongrüent değildir.
:::

::: solution exr:cnum-tunnell-one
Sağ tarafı 1 olan dört denklemin her birinde $2y^2$, $4y^2$, $8z^2$ ve $32z^2$ terimleri sıfır olmak zorundadır. Bu yüzden çözümler yalnızca $(\pm 1, 0, 0)$'dır ve $A(1) = B(1) = C(1) = D(1) = 2$ olur. O zaman $A(1) \neq 2B(1)$ olur, bu yüzden 1 kongrüent değildir. $n = 2$ için sayılar $C(1) = 2$ ve $D(1) = 2$'dir, bu yüzden 2 kongrüent değildir. İkisi de @prop:cnum-one-two-three ile uyuşur.
:::

::: solution exr:cnum-lean
Özdeşlik $81 = -27 + 108$ eşitliğidir. Eğri için `equation_iff`, `Equation` ifadesini $y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6$ denklemine çevirir; $a_4 = -36$ ve öteki $a_i = 0$ için bu, özdeşliğin kendisidir.

```lean
import Mathlib.AlgebraicGeometry.EllipticCurve.Affine.Basic
import Mathlib.Tactic.NormNum

def E6 : WeierstrassCurve ℚ := ⟨0, 0, 0, -36, 0⟩

example : (9 : ℚ) ^ 2 = (-3) ^ 3 - 36 * (-3) := by norm_num

example : E6.toAffine.Equation (-3) 9 := by
  rw [WeierstrassCurve.Affine.equation_iff]
  norm_num [E6]
```
:::

::: solution exr:cnum-thirty-four
$(-2)^3 - 34^2 \cdot (-2) = -8 + 2312 = 2304 = 48^2$ olur. Üçlü $a = (4 - 1156)/48 = -24$, $b = 2 \cdot 34 \cdot (-2)/48 = -17/6$ ve $c = (4 + 1156)/48 = 145/6$ olur. Demek ki üçgen $24$, $17/6$, $145/6$ üçgenidir ve alanı $24 \cdot 17/12 = 34$ olur. Ayrıca $576 + 289/36 = 21025/36 = (145/6)^2$ olur.
:::

::: solution exr:cnum-area-seven
$a = (625 - 49)/120 = 24/5$, $b = 2 \cdot 7 \cdot 25/120 = 35/12$ ve $c = (625 + 49)/120 = 337/60$ olur; bu, @fig:cnum-opening içindeki üçgendir. $(35/12, 24/5, 337/60)$ için $c - a = (337 - 175)/60 = 27/10$ olur. Bu yüzden $x = 7 \cdot (24/5)/(27/10) = 112/9$ ve $y = 98/(27/10) = 980/27$ olur; bu, aramanın bulduğu noktadır.
:::

::: solution exr:cnum-counts-five-eleven
5 için: iki formda da $z = 0$ olur ve $5$ ile $3$ kare olmadığından $x^2 + 2y^2 = 5$ denkleminin çözümü yoktur. Demek ki $A(5) = B(5) = 0$ olur ve ölçüt sağlanır; 5 kongrüent olduğundan böyle olmak zorundadır. 11 için: $x^2 + 2y^2 = 11$ denklemi $(\pm 3, \pm 1)$ verir ve $z = \pm 1$ için $x^2 + 2y^2 = 3$ denklemi $(\pm 1, \pm 1)$ verir. Demek ki $A(11) = 4 + 8 = 12$ olur ve $z = 0$ durumundan $B(11) = 4$ olur. $12 \neq 8$ olduğundan 11 kongrüent değildir.
:::

::: solution exr:cnum-progression
$(a, b, c)$ üçgeninin alanı $n$ ise $r = c/2$ alın. O zaman $r^2 \pm n = (a^2 + b^2 \pm 2ab)/4 = ((a \pm b)/2)^2$ olur. Tersine, $p, q \geq 0$ olmak üzere $r^2 - n = p^2$ ve $r^2 + n = q^2$ olsun. $a = q - p$, $b = q + p$ ve $c = 2r$ alın. O zaman $a^2 + b^2 = 2(p^2 + q^2) = 4r^2 = c^2$ ve $ab = q^2 - p^2 = 2n$ olur, bu yüzden $a, b > 0$ olur ve alan $n$'dir. 6 için: $r = 5/2$ değeri $1/4$, $25/4$, $49/4$ karelerini verir. 7 için: $r = 337/120$ değeri $113/120$, $337/120$, $463/120$ sayılarının karelerini verir.
:::

::: solution exr:cnum-torsion-five
(a) 3 modülünde eğri $y^2 = x^3 - x$ olur ve $\tilde{E}_5(\mathbb{F}_3) = \{O, (0, 0), (1, 0), (2, 0)\}$ olur. $3 \nmid 2 \cdot 4 \cdot 5^6$ olduğundan @thm:tors-reduction-injective, mertebesi 4'ü bölen bir burulma verir. Burulma $O$, $(0, 0)$, $(\pm 5, 0)$ noktalarını içerir, bu yüzden bu dört noktadan oluşur. (b) $P$ için $y = 6 \neq 0$ olur, bu yüzden bir burulma noktası değildir. (c) Teğetin eğimi $(3 \cdot 16 - 25)/12 = 23/12$ olur, bu yüzden $x(2P) = 529/144 + 8 = 1681/144 = (41/12)^2$ ve $y(2P) = -62279/1728$ olur. Üçlüsü $(-1519/492, -4920/1519, -3344161/747348)$ olur ve $\frac12 \cdot \frac{1519}{492} \cdot \frac{4920}{1519} = 5$ olur.
:::

::: solution exr:cnum-twist-five
$E_1$ için $x^3 - x$ ifadesi $x = 0, \dots, 4$ noktalarında $0, 0, 1, 4, 0$ değerlerini alır. Bu yüzden $E_1(\mathbb{F}_5)$ sekiz noktadan oluşur: $O$, $(0, 0)$, $(1, 0)$, $(4, 0)$, $(2, \pm 1)$, $(3, \pm 2)$. $E_2$ için $x^3 - 4x$ ifadesi $0, 2, 0, 0, 3$ değerlerini alır ve 2 ile 3 kare değildir, bu yüzden 4 nokta vardır. $9 \equiv 4$ olduğundan $E_3$, 5 modülünde $E_2$'dir ve $16 \equiv 1$ olduğundan $E_4$, $E_1$'dir. @thm:cmul-gaussian-count gereğince, $-1 + 2 \equiv 1 \pmod 4$ olmak üzere $5 = (-1)^2 + 2^2$ olur, bu yüzden $a_5(E_1) = -2$ olur. Formül, $(n/5) = 1$ olan $n = 1, 4$ için $6 + 2 = 8$ ve $n = 2, 3$ için $6 - 2 = 4$ verir.
:::

::: solution exr:cnum-scaling
$(ka, kb, kc)$ üçlüsünün $E_{nk^2}$ üzerindeki noktası $(nk^2 \cdot kb/(k(c - a)), \ 2n^2k^4/(k(c - a)))$ olur; bu, $(a, b, c)$ üçlüsünün $(x, y)$ noktası için $(k^2x, k^3y)$ noktasıdır. $(3, 4, 5)$ ve $k = 2$ için: $E_6$ eğrisinin $(12, 36)$ noktası $(48, 288)$ noktasına gider ve $(6, 8, 10)$ üçlüsü $x = 24 \cdot 8/4 = 48$ ile $y = 2 \cdot 576/4 = 288$ verir.
:::

::: solution exr:cnum-compute
(a) 608 karesiz $n < 1000$ sayısı vardır. Bunların 247'si ölçütü sağlamaz: 1 sınıfında 76, 2 sınıfında 82, 3 sınıfında 89 sayı; 5, 6 ve 7 sınıflarında böyle bir sayı yoktur. (b) $n \leq 50$ için ölçüt 1, 2, 3, 10, 11, 17, 19, 26, 33, 35, 42 ve 43 için sağlanmaz. 17 dışında hepsinin Selmer rankı $s = 0$'dır, 17 için ise $s = 2$ olur. Demek ki Tunnell teoremi Bölüm 5'in listesine yalnızca 17'yi ekler. (c) 53 sayı için sağlanır. 300'ün altında bunlar 34, 41, 65, 137, 138, 145, 154, 161, 194, 210, 219, 226, 257, 265, 291 ve 299'dur. 300 ile 599 arasında bunlar 313, 323, 330, 353, 371, 386, 395, 410, 426, 434, 442, 457, 465, 505, 514, 546 ve 561'dir. 600'den itibaren bunlar 602, 609, 651, 658, 674, 689, 721, 723, 731, 761, 777, 793, 866, 889, 890, 905, 915, 985, 987 ve 995'tir.
:::

::: solution exr:cnum-triangles-points-proof
(a) $b^2 = (c - a)(c + a)$ olduğundan $t^2 = (c - a)^2/b^2 = (c - a)/(c + a)$ olur. Bu yüzden $(1 - t^2)/(1 + t^2) = 2a/2c = a/c$ ve $2t/(1 + t^2) = 2(c - a)/b \cdot (c + a)/(2c) = b/c$ olur. (b) $ab = c^2 \cdot 2t(1 - t^2)/(1 + t^2)^2 = 2n$ olur, bu yüzden $c^2t(1 - t^2) = n(1 + t^2)^2$ olur. O zaman $x^3 - n^2x = n^3(1 - t^2)/t^3 = n^4(1 + t^2)^2/(c^2t^4) = y^2$ olur. (c) $x = n/t = nb/(c - a)$ olur. (a) gereğince $c - a = 2t^2c/(1 + t^2)$ olur, bu yüzden $y = n^2(1 + t^2)/(t^2c) = 2n^2/(c - a)$ olur. (d) $y \neq 0$ olan $(x, y)$ için $x \neq 0$ olur. $t = n/x$ ve $c = n^2(1 + t^2)/(t^2y) = (x^2 + n^2)/y$ alın. O zaman (a), $a = c(1 - t^2)/(1 + t^2) = (x^2 - n^2)/y$ ve $b = 2tc/(1 + t^2) = 2nx/y$ verir; bu, @eq:cnum-to-triangle dönüşümüdür.
:::

::: solution exr:cnum-torsion-proof
(a) Mazur teoremi gereğince, mertebesi en çok 2 olan dört noktası bulunan bir burulma grubu, $N \leq 4$ olmak üzere $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2N\mathbb{Z}$ grubudur. $N = 2$ ya da $4$ için mertebesi 4 olan bir noktası, $N = 3$ için mertebesi 3 olan bir noktası vardır. (b) @eq:tors-double-x gereğince $x(2P) = (x^2 + n^2)^2/(4y^2) > 0$ olur. Bu yüzden $x(2P) \neq 0, -n$ olur. $x(2P) = n$ ise $(x^2 + n^2)^2 = 4n(x^3 - n^2x)$ olur; bu, $(x^2 - 2nx - n^2)^2 = 0$ demektir. Demek ki $x = n(1 \pm \sqrt2)$ olur ve bu rasyonel değildir. (c) $a = -n^2$ ve $b = 0$ ile $\psi_3 = 3x^4 - 6n^2x^2 - n^4$ olur. Kökleri $x^2 = n^2(3 \pm 2\sqrt3)/3$ eşitliğini sağlar ve bu rasyonel değildir. (d) Demek ki $N = 1$ olur ve burulmanın mertebesi 4'tür.
:::

::: solution exr:cnum-twist-count-proof
(a) $(x, y) \mapsto (m^2x, m^3y)$ dönüşümü $y^2 = x^3 - x$ eğrisini $y^2 = x^3 - m^4x = x^3 - n^2x$ eğrisine götürür. (b) $f(x) = 0$ ise denklemlerin her birinin tek çözümü $y = 0$'dır. $f(x)$ sıfırdan farklı bir kare ise $y^2 = f(x)$ denkleminin 2 çözümü vardır ve $f(x)/n$ bir kare olmadığından $y^2 = f(x)/n$ denkleminin çözümü yoktur. $f(x)$ bir kare değilse durum bunun tersidir. (c) $x$ üzerinden toplamak iki eğride $2p$ afin nokta verir ve her birinde bir $O$ noktası vardır. @sec:cnum-twists kısmındaki üçüncü olgu gereğince $ny^2 = x^3 - x$ eğrisi $E_n$ eğrisine izomorftur. Demek ki $\#E_n(\mathbb{F}_p) = 2p + 2 - (p + 1 - a_p) = p + 1 + a_p$ olur; bu, $(n/p) = -1$ için @eq:cnum-twist-count eşitliğidir. (a) durumunda $\#E_n(\mathbb{F}_p) = p + 1 - a_p$ olur.
:::

::: solution exr:cnum-congruent-rank-proof
(a) Alanı $n$ olan bir üçgen, $y \neq 0$ olan bir $P$ noktası verir. @thm:cnum-torsion gereğince bu bir burulma noktası değildir, bu yüzden rank pozitiftir. (b) $(6, 8, 10) = 2(3, 4, 5)$ için $q = 2$, yani $r = 2$ elde ederiz ve $r^2 = 4$, $n = 24$ sayısını böler. “$r = 1$” adımı bozulur. O zaman $c = 10$ olur ve $x(2P) = 25$ bir tam sayıdır, bu yüzden Nagell-Lutz hiçbir şey söylemez. İndirgeme, $E_{24}$ yerine $E_6$ eğrisini ve üçgenin yerine $(3, 4, 5)$ üçgenini koyar; orada $c = 5$ tek sayıdır.
:::

::: solution exr:cnum-fermat1670
(a) $(X^2/Y^2)^3 - X^2/Y^2 = X^2(X^4 - Y^4)/Y^6 = (XZ/Y^3)^2$ olur. (b) $ab = 2$ ve $a^2 + b^2 = c^2$ ise $c^4 - 2^4 = (a^2 + b^2)^2 - 4a^2b^2 = (a^2 - b^2)^2$ olur. $d$ bir ortak payda olmak üzere $d^4$ ile çarpmak tam sayılarda bir çözüm verir ve $a^2 = 2$ denkleminin rasyonel çözümü olmadığından $a^2 \neq b^2$ olur. $X = c$ ve $Y = 2$ ile (a)'daki noktanın $x$-koordinatı $x = c^2/4$ olur; bu, @thm:cnum-triangles-points gereğince $(a, b, c)$ üçlüsünün $P$ noktası için $x(2P)$'dir. (c) Fermat, alanı kare olan bir üçgenin aynı türden daha küçük bir üçgen verdiğini gösterir ve bunu tekrarlar. Böyle bir üçgen ölçeklenince alanı 1 olur, yani $E_1$ eğrisinin $y \neq 0$ olan bir $P$ noktasıdır ve (b) onu $2P$ noktasına çevirir. Onun daha küçük üçgeni, $2P$'den $P$'ye geri adımın yaptığı gibi, yüksekliği daha küçük olan bir noktaya karşılık gelir. $E_1(\mathbb{Q})$ grubunda yalnızca mertebesi en çok 2 olan dört nokta bulunduğundan (@prop:tdsc-x3-minus-x) böyle bir $P$ yoktur.
:::

::: solution exr:cnum-tunnell1983
(a) Çarpım, $g_1, g_3, \dots, g_{39}$ için şu değerleri verir:

$$ 1, 2, 0, 0, 1, -2, 0, 0, -4, -2, 0, 0, -3, 0, 0, 0, 4, -4, 0, 0 . $$

Örneğin $A(17) - 2B(17) = 16 - 8 = 8 = -2 \cdot (-4)$ olur. Makineyle yapılan bir kontrol, bütün $n < 600$ tek sayıları için $A(n) - 2B(n) = -2g_n$ olduğunu ve $n$ çift sayıları için $g_n = 0$ olduğunu doğrular. (b) $h = q\prod(1 - q^{8k})(1 - q^{16k})\sum q^{4m^2} = \sum h_n q^n$ ile aynı kontrol, $n < 600$ tek sayıları için $C(n) - 2D(n) = -2h_n$ verir. Örneğin $h_{21} = -4$ ve $C(21) - 2D(21) = 8$ olur. (c) Tunnell, karesiz $n$ tek sayıları için $L(E_n, 1)$ değerinin $g_n^2/\sqrt{n}$ ile sıfırdan farklı bir sabitin çarpımı olduğunu ve $n$ çift sayıları için $h_{n/2}$ ile benzer bir formülün geçerli olduğunu ispatlar. Bu yüzden $L(E_n, 1) = 0$ ancak ve ancak ölçüt sağlanıyorsa doğrudur. Coates ve Wiles teoremiyle birlikte bu, @thm:cnum-tunnell teoreminin 1. ve 2. maddelerini verir, sanı ise 3. maddeyi verir.
:::
