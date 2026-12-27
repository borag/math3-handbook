---
title: $e$ aşkındır
source: content/T8-diophantine-approximation/03-liouville-e-pi/05-dliu-e.md
source_hash: "962ce8df"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün parçalar hazır. @prop:dliu-hermite-fractions içindeki $Q, P_1, \dots, P_m$ tam sayıları $e$'nin kuvvetlerine yaklaşır ve sıfırların mertebesi $s$'yi biz seçebiliriz. İspat bir $s = p$ asalı alır.

::: theorem thm:dliu-e (Hermite teoremi) {lean="none: not in the pinned Mathlib, which has LindemannWeierstrass.exp_polynomial_approx; later versions have transcendental_e"}
$e$ sayısı aşkındır.
:::

$e$'nin aşkın olduğunu söyleyen teoreme **Hermite teoremi** (Hermite's theorem) denir. İspatın dört adımlı planı şudur:

1. Bağıntı, $e$'yi kök kabul eden $m$ dereceli bir polinomdur. Yardımcı fonksiyon, @eq:dliu-hermite-function içindeki $f$'dir; burada $s = p$ alınır.
2. $N = a_0Q + a_1P_1 + \dots + a_mP_m$ sayısı küçüktür, çünkü bütün $Qe^k - P_k$ sayıları küçüktür.
3. $N$, $0$ değildir, çünkü $p$ birinci terim dışındaki her terimi böler.
4. $N$ bir tam sayıdır, dolayısıyla $\lvert N\rvert \geq 1$.

::: proof
$e$'nin cebirsel olduğunu varsayalım. O zaman bir $m \geq 1$ ve hepsi birden $0$ olmayan $a_0, \dots, a_m$ tam sayıları vardır ki
$$ a_0 + a_1e + \dots + a_me^m = 0 . $$ {#eq:dliu-relation}
$a_0 \neq 0$ alabiliriz. Aksi hâlde $e$'nin bir kuvvetine bölün. Bundan sonra derece yine en az $1$'dir, çünkü $0$'dan farklı bir sabit $0$ değildir. Bundan böyle $m$ ve $a_k$ sayıları sabittir.

$p$, $p > m$ ve $p > \lvert a_0\rvert$ olan bir asal olsun. @prop:dliu-hermite-fractions içindeki $Q, P_1, \dots, P_m$ sayılarını $s = p$ ile alalım ve şunu yazalım:
$$ N = a_0Q + a_1P_1 + \dots + a_mP_m . $$

*$N$, $0$ değildir.* Önermenin 1. maddesi gereğince $p$, $P_1, \dots, P_m$ sayılarını böler ve 2. madde gereğince
$$ N \equiv a_0Q \equiv a_0\bigl((-1)^mm!\bigr)^p \pmod p . $$
$p > m$ olduğu için $p$ asalı $m!$'i bölmez. $0 < \lvert a_0\rvert < p$ olduğu için $a_0$'ı da bölmez. Bir çarpımı bölen bir asal, çarpanlardan birini böler. Dolayısıyla $p \nmid N$ ve özel olarak $N \neq 0$.

*$N$ küçüktür.* $N$'den @eq:dliu-relation eşitliğinin $Q$ katını çıkaralım ve önermenin 3. maddesini kullanalım:
$$ \lvert N\rvert = \Bigl\lvert\sum_{k=1}^{m}a_k(P_k - Qe^k)\Bigr\rvert \leq \Bigl(\sum_{k=1}^{m}\lvert a_k\rvert ke^k\Bigr)\frac{m^{(m+1)p-1}}{(p-1)!} . $$ {#eq:dliu-e-small}
Parantez içindeki çarpan $p$'ye bağlı değildir. Sonsuz sayıda asal vardır ve $p \to \infty$ iken sağ taraf $0$'a yakınsar. Dolayısıyla son olarak $p$'yi, sağ taraf $1$'den küçük olacak kadar büyük seçebiliriz. O zaman $\lvert N\rvert < 1$ olur, ama $N$, $0$'dan farklı bir tam sayıdır. Bu bir çelişkidir.
:::

Asal, bağıntıdan sonra seçilir. Bütün bağıntılara yeten bir asal yoktur.

Neden bir asal? $F(0)$ sayısı $(p-1)!$ ile bölünür ama $p!$ ile bölünmez ve $k \geq 1$ olan bütün $F(k)$ sayıları $p!$ ile bölünür. Bir tane $p$ çarpanından gelen bu fark, 3. adımın tamamıdır. Bileşik bir $s$ mertebesi için $a_0(m!)^s$ sayısı $s$ ile bölünüyor olabilir ve o zaman 3. adım hiçbir şey söylemez.

::: example ex:dliu-prime (Hangi asal yeter?)
$x^2 - 2x - 2$ polinomunun $e$'deki değeri $-0.0475\ldots$ sayısıdır. Teorem bu değerin $0$ olmadığını söyler, ama bunu hangi asal gösterir? Burada $m = 2$ ve $\lvert a_0\rvert = 2$, dolayısıyla $p \geq 3$. @eq:dliu-e-small içindeki sınır şudur:
$$ (2e + 2e^2)\,\frac{2^{3p-1}}{(p-1)!} = 20.21\ldots \cdot \frac{2^{3p-1}}{(p-1)!} . $$
Bu sınır yaklaşık olarak $5.3$'tür ($p = 23$ için) ve $0.0051$'dir ($p = 29$ için). Dolayısıyla $p = 29$, bu sınırın işe yaradığı en küçük asaldır. $\lvert f\rvert$'nin gerçek maksimumuyla çok daha küçük asallar yeter (@exr:dliu-degree-two).
:::

İspat, $0$'ı dışlamaktan fazlasını yapar. $a_0 \neq 0$ olan $a_k$ tam sayıları için $a_0 + a_1e + \dots + a_me^m = \eta$ olduğunu varsayalım. O zaman $N = Q\eta + \sum a_k(P_k - Qe^k)$ olur. $p > m$ ve $p > \lvert a_0\rvert$ olan bir $p$ asalı alalım; böylece $N \neq 0$ olur. $p$ ayrıca toplamın mutlak değeri en çok $\frac12$ olacak kadar büyükse, o zaman
$$ \lvert\eta\rvert \geq \frac{1}{2\lvert Q\rvert} . $$ {#eq:dliu-eta}
Bu, bir polinomun $e$'deki değeri için bir alt sınırdır. Bu sınır açıktır, çünkü $p$ ve $Q$, $m$'den ve $a_k$ sayılarından hesaplanabilir. @sec:dliu-classes kısmı böyle sınırlara bir ad verir.

::: pitfall pit:dliu-small-not-zero
Bir değer tablosu 3. adımın yerini tutamaz. $e$ sayısı $\lvert 71e - 193\rvert < 0.002$ eşitsizliğini sağlar ve $e$'deki değerleri istediğimiz kadar küçük olan tam sayı katsayılı polinomlar vardır. Küçük bir değer hiçbir zaman $0$ olmanın ispatı değildir ve “$0$ değil” ifadesinin ispatı, bölünebilirlik gibi bir gerekçe ister.
:::

::: check chk:dliu-e
1. İspat $p > m$ koşulunu nerede, $p > \lvert a_0\rvert$ koşulunu nerede kullanır?
2. $a_0 + a_1e + \dots + a_me^m = 0$ bağıntısında $a_0 = 0$ ve $a_1 \neq 0$. İspat nasıl başlar?
3. İspat $e^2$'nin aşkın olduğunu gösterir mi?
:::
