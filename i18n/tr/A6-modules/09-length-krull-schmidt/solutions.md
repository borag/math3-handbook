---
title: Çözümler
source: content/A6-modules/09-length-krull-schmidt/solutions.md
source_hash: "a35b178c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:flen-chains
1. @cor:flen-finitely-generated gereğince Noether modülüdür. Artin modülü değildir, çünkü $2^k\mathbb{Z} \oplus 0$ sonsuza kadar azalır.
2. $0 \oplus 2^k\mathbb{Z}$ zinciri sonsuza kadar azalır ve @prop:flen-prufer içindeki $H_k \oplus 0$ zinciri sonsuza kadar artar.
3. Birbirinden farklı $e_1, e_2, \dots$ taban vektörlerini seçin. $e_1, \dots, e_k$ vektörlerinin gerdiği $V_k$ uzayları artar. $e_1, \dots, e_k$ dışındaki bütün taban vektörlerinin gerdiği $W_k$ uzayları azalır.
:::

::: answer chk:flen-rings
1. $a = c = 0$ ve $b \in B$ olan matrisler bir sağ ideal oluşturur, çünkü sağdaki çarpan $b$'yi $c' \in \mathbb{Z}$ ile çarpar. Yani $R'$ sağ Noether değildir. $\begin{bmatrix} a & b \\ 0 & c \end{bmatrix} \mapsto \begin{bmatrix} c & b \\ 0 & a \end{bmatrix}$ dönüşümü çarpımların sırasını tersine çevirir ve $R'$ halkasını @prop:flen-left-not-right içindeki $R$ halkasının üzerine götürür. Dolayısıyla $R'$ halkasının sol idealleri $R$ halkasının sağ idealleridir ve $R'$ sol Noether'dir.
2. Bir sol ideal $\mathbb{Z}^4$ grubunun bir alt grubudur, bu yüzden $M_2(\mathbb{Z})$ sol Noether'dir. $M_2(2^k\mathbb{Z})$ idealleri sonsuza kadar azalır, bu yüzden sol Artin değildir.
3. Dört tanedir: $kE_{12}$, $kE_{11} + kE_{12}$ (ikinci satır $0$), $kE_{12} + kE_{22}$ (birinci sütun $0$) ve $T_2(k)$. $E_{12} \in L$ olan bir $L$ içinde $a, d \neq 0$ için $aE_{11} + dE_{22}$ elemanı varsa, $E_{11}$ ve $E_{22}$ de $L$ içindedir ve $L = T_2(k)$ olur.
:::

::: answer chk:flen-jordan-holder
1. Seriler $2, 2, 3$ asal çarpanlarının sırasını izler: $\mathbb{Z}/12 \supset (2) \supset (4) \supset 0$, $\mathbb{Z}/12 \supset (2) \supset (6) \supset 0$ ve $\mathbb{Z}/12 \supset (3) \supset (6) \supset 0$. Üç tanedir.
2. $\mathbb{Z}/2 \oplus \mathbb{Z}/4 \supset \mathbb{Z}/2 \oplus (2) \supset 0 \oplus (2) \supset 0$; çarpanlar $\mathbb{Z}/2$, $\mathbb{Z}/2$ ve $\mathbb{Z}/2$'dir.
3. Her seri, bir $L$ doğrusu için $0 \subset L \subset V$ biçimindedir. Sonsuz sayıda doğru vardır, bu yüzden sonsuz sayıda seri vardır.
:::

::: answer chk:flen-length
1. $72 = 2^3 \cdot 3^2$ olduğundan $\ell = 5$; çarpanlar üç kez $\mathbb{Z}/2$ ve iki kez $\mathbb{Z}/3$'tür.
2. $x^4 + x = x(x + 1)(x^2 + x + 1)$ ve $x^2 + x + 1$ polinomunun $\mathbb{F}_2$ içinde kökü yoktur. Bu yüzden uzunluk $3$'tür.
3. $\ell(B) = \ell(\mathbb{Z}/4) + \ell(\mathbb{Z}/6) = 4$ ve $|B| = 4 \cdot 6 = 24$.
:::

::: answer chk:flen-fitting
1. $2, 4, 8$ ile çarpmanın çekirdekleri $(6), (3), (3)$ ve görüntüleri $(2), (4), (4)$'tür. Yani $n = 2$ ve $\mathbb{Z}/12 = (3) \oplus (4)$; burada $(3) \cong \mathbb{Z}/4$ ve $(4) \cong \mathbb{Z}/3$'tür.
2. $A^2 = A$ ve rankı $1$'dir. Yani $n = 1$, $\ker A = \mathbb{Q}e_1$ ve $A(\mathbb{Q}^2) = \mathbb{Q}(1, 1)$.
3. $a/b$ ve $c/d$, iki alt grubun sıfırdan farklı elemanları olsun. O zaman $ac = cb \cdot \frac{a}{b} = ad \cdot \frac{c}{d}$ her ikisinin de sıfırdan farklı bir elemanıdır. Yani sıfırdan farklı iki alt grup her zaman kesişir.
:::

::: answer chk:flen-local
1. $\mathbb{Z}/9$ yereldir ve $\mathfrak{m} = (3)$. $\mathbb{Z}/10$ yerel değildir, çünkü $5 + 6 = 1$. $\mathbb{Q}[x]/(x^2 + 1)$ bir cisimdir, bu yüzden $\mathfrak{m} = 0$ ile yereldir.
2. Tersinir olmayanlar $0$, $x$, $x^2$ ve $x + x^2$ elemanlarıdır, yani $a_0 = 0$ olan elemanlar. Bunlar $(x)$ idealini oluşturur.
3. $N = E_{12}$ olsun, yani $N^2 = 0$. $a \neq 0$ için $(aI + bN)^{-1} = a^{-1}I - a^{-2}bN$. $bN$ elemanları nilpotenttir ve toplamları da aynı biçimdedir. Yani $R$ yereldir ve $\mathfrak{m} = kN$.
:::

::: answer chk:flen-krull-schmidt
1. $\mathbb{Z}/4 \oplus \mathbb{Z}/3 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/9$. Her $\mathbb{Z}/p^k$ ayrışmazdır, çünkü alt grupları bir zincir oluşturur.
2. $V_A = \mathbb{Q}e_1 \oplus \mathbb{Q}e_2 \oplus \mathbb{Q}e_3 \cong \mathbb{Q}[x]/(x - 2) \oplus \mathbb{Q}[x]/(x - 2) \oplus \mathbb{Q}[x]/(x - 3)$. Toplam terimleri tek değildir: $\mathbb{Q}(e_1 + e_2) \oplus \mathbb{Q}e_2 \oplus \mathbb{Q}e_3$ başka bir ayrışımdır.
3. Hayır. Sıfırdan farklı $a\mathbb{Z}$ ve $b\mathbb{Z}$ alt gruplarının kesişimi $ab \neq 0$ elemanını içerir.
:::

## Alıştırmalar

::: solution exr:flen-z360
$360 = 2^3 \cdot 3^2 \cdot 5$ olduğundan @prop:flen-zn-length gereğince $\ell = 6$. Çarpanlar üç kez $\mathbb{Z}/2$, iki kez $\mathbb{Z}/3$ ve bir kez $\mathbb{Z}/5$'tir. Bir seri: $\mathbb{Z}/360 \supset (2) \supset (4) \supset (8) \supset (24) \supset (72) \supset 0$.
:::

::: solution exr:flen-kx3
Alt modüller $j = 0, 1, 2, 3$ için $(x^j)/(x^3)$ idealleridir ve bir zincir oluştururlar. Yani tek seri $k[x]/(x^3) \supset (x) \supset (x^2) \supset 0$'dır. $x^3 - x = x(x - 1)(x + 1)$ için iki seri $M \supset (x) \supset (x(x - 1)) \supset 0$ ve $M \supset (x - 1) \supset ((x - 1)(x + 1)) \supset 0$'dır.
:::

::: solution exr:flen-prufer-fg
$S$ sonlu bir alt küme olsun. Her elemanın mertebesi bir $j$ için $p^j$'dir, bu yüzden en büyük $j = k$ için $S \subseteq H_k$ olur. O zaman $S$, $H_k$ içinde bir alt grup üretir ve $H_k \neq \mathbb{Z}(p^\infty)$.
:::

::: solution exr:flen-which-finite
$\mathbb{Z}/8 \oplus \mathbb{Z}/9$ grubunun uzunluğu $3 + 2 = 5$'tir. Diğerlerinin uzunluğu sonsuzdur. $\mathbb{Q}$ içinde sonsuza kadar azalan $2^k\mathbb{Z}$ zinciri vardır. $\mathbb{Z}(2^\infty) \oplus \mathbb{Z}/2$ ve $\mathbb{Q}/\mathbb{Z}$, Noether olmayan $\mathbb{Z}(2^\infty)$ grubunu içerir.
:::

::: solution exr:flen-matrix-length
1. $X \in R$ ve $C \in C_1$ için $XC$ matrisinin ikinci sütunu $X \cdot 0 = 0$'dır. $C \in C_1$ matrisinin birinci sütunu $v \neq 0$ olsun. Her $w$ sütunu için $Xv = w$ olan bir $X$ vardır. Yani $C$, $C_1$'i üretir ve $C_1$ basittir.
2. $R = C_1 \oplus C_2$ ve $C_2$ birinci sütunu $0$ olan matrislerdir; $C_2 \cong C_1$. Yani $\ell({}_R R) = 2$. $E_{ij}X$ çarpımının $i$. satırı $X$'in $j$. satırıdır. Bu yüzden bir sol ideal, satırları $k^2$'nin bir $W$ alt uzayında olan matrislerin $L_W$ kümesidir. Bir seri, bir $W$ doğrusu için $0 \subset L_W \subset R$ biçimindedir ve $\mathbb{F}_q^2$ içinde $q + 1$ doğru vardır.
:::

::: solution exr:flen-z8
1. Endomorfizmalar $a \in \mathbb{Z}/8$ ile çarpmalardır. $a$ çiftse $a^3 = 0$, $a$ tek sayıysa $a$ tersinirdir. Nilpotent olanlar $0, 2, 4, 6$'dır.
2. $\mathbb{Z}/12$ üzerinde $4$ ile çarpma için $4^2 = 4$ olur, yani ne nilpotenttir ne tersinir. @cor:flen-nilpotent-or-unit ayrışmaz bir modül ister ve $\mathbb{Z}/12 = (3) \oplus (4)$.
:::

::: solution exr:flen-fitting-matrix
$A$ matrisinin satırları rank $2$ verir. $A^2$ matrisinin satırları $0$, $0$ ve $(-1, 2, 9)$, $A^3$ matrisinin satırları $0$, $0$ ve $(-3, 6, 27)$'dir. Yani ranklar $2, 1, 1$ ve $n = 2$. $\ker A^2$, $-a + 2b + 9c = 0$ düzlemidir ve tabanı $u = (2, 1, 0)$ ile $Au = (3, -3, 1)$'dir. $A^2(\mathbb{Q}^3) = \mathbb{Q}e_3$ ve $Ae_3 = 3e_3$. $u, Au, e_3$ tabanında matris $\begin{bmatrix} 0 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 3 \end{bmatrix}$'tür.
:::

::: solution exr:flen-t2-ideals
1. $L = kX$ ve $X = \begin{bmatrix} a & b \\ 0 & d \end{bmatrix}$ olsun. $d \neq 0$ ise $E_{12}X = dE_{12}$, $X$'in katı değildir. Yani $d = 0$ ve o zaman $\begin{bmatrix} p & q \\ 0 & r \end{bmatrix} X = pX$. Cevap, $(a, b) \neq (0, 0)$ için $k(aE_{11} + bE_{12})$ doğrularıdır.
2. $X \begin{bmatrix} p & q \\ 0 & r \end{bmatrix} = \begin{bmatrix} ap & aq + br \\ 0 & 0 \end{bmatrix}$. $p = r = 0$ ve $q = 1$ için bu $aE_{12}$ olur ve ancak $a = 0$ iken $X$'in katıdır. Yani yalnızca $kE_{12}$ aynı zamanda bir sağ idealdir.
:::

::: solution exr:flen-local-examples
$\mathbb{Z}/27$, $\mathfrak{m} = (3)$ ile yereldir. $\mathbb{Z}/12$ yerel değildir, çünkü $4 + 9 = 1$. $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$, $\mathfrak{m} = 0$ ile yereldir. $\mathbb{R}[x]/(x^2 - 1)$ içinde $\frac{1}{2}(1 + x)$ ve $\frac{1}{2}(1 - x)$ sıfır bölenlerinin toplamı $1$'dir. $\mathbb{Q}[[x]]$, $\mathfrak{m} = (x)$ ile yereldir. $M_2(k)$ yerel değildir, çünkü $E_{11} + E_{22} = I$.
:::

::: solution exr:flen-length-lattice
1. @thm:modh-isomorphism-theorems teoreminin 2. maddesi ve @thm:flen-length-additive gereğince $\ell(N + K) - \ell(K) = \ell(N) - \ell(N \cap K)$.
2. $N$ grubunun mertebesi $15$, $K$ grubunun mertebesi $10$'dur. $N + K = (2)$ grubunun mertebesi $30$, $N \cap K = (12)$ grubunun mertebesi $5$'tir. Yani $\ell(N + K) + \ell(N \cap K) = 3 + 1$ ve $\ell(N) + \ell(K) = 2 + 2$.
:::

::: solution exr:flen-noetherian-onto
1. $\ker f^n = \ker f^{n+1}$ olsun ve $x \in \ker f$ alalım. $f^n$ örten olduğundan $x = f^n(y)$. O zaman $f^{n+1}(y) = 0$, yani $y \in \ker f^n$ ve $x = 0$.
2. $f^n(M) = f^{n+1}(M)$ olsun ve $m \in M$ alalım. O zaman bir $y$ için $f^n(m) = f^{n+1}(y)$. Yani $f^n(m - f(y)) = 0$ ve $f^n$ birebir olduğundan $m = f(y)$.
3. $\mathbb{Z}(p^\infty)$ üzerinde $p$ ile çarpma örtendir ve birebir değildir. $\mathbb{Z}$ üzerinde $2$ ile çarpma birebirdir ve örten değildir.
:::

::: solution exr:flen-cancel
@thm:flen-krull-schmidt gereğince $M$, $N$ ve $N'$ modüllerini ayrışmaz modüllere ayırın. $M \oplus N \cong M \oplus N'$ modülünün iki ayrışımı, aynı katlılıklarla izomorfizma farkıyla aynı toplam terimlerine sahiptir. $M$'nin toplam terimlerini çıkarın; geriye $N$ ile $N'$ modüllerinin toplam terimleri kalır ve bunlar örtüşür. Yani $N \cong N'$. Örnek için $(a, (x_1, x_2, \dots)) \mapsto (a, x_1, x_2, \dots)$ dönüşümü $\mathbb{Z} \oplus \mathbb{Z}^{(\mathbb{N})} \to \mathbb{Z}^{(\mathbb{N})}$ bir izomorfizmadır. Yani $M \oplus N \cong M \oplus N'$ ama $\mathbb{Z} \not\cong 0$.
:::

::: solution exr:flen-local-one-minus
1. $R$ yerelse ve $x$ ile $1 - x$ tersinir değilse, toplamları $1$ tersinir olmamalıdır; bu yanlıştır. Tersine, $a, b$ tersinir olmayan elemanlar ve $a + b = u$ tersinir olsun. O zaman $x = u^{-1}a$ ve $1 - x = u^{-1}b$ tersinir değildir; bu, varsayımla çelişir.
2. $R$ yerelse @prop:flen-local-ideal tek maksimal sol ideal $\mathfrak{m}$'yi verir. Tersine, $L$ tek maksimal sol ideal olsun. Zorn lemması gereğince $R$'den farklı her sol ideal bir maksimal sol idealin içindedir, yani $L$ içindedir; çünkü $1$ içermeyen sol ideallerin bir zincirinin birleşimi $1$'i içermez. Bir tersinir eleman $L$ içinde değildir. $x \notin L$ olsun. O zaman $Rx = R$, yani bir $y$ için $yx = 1$.

   $1 - xy \notin L$ ise bir $w$ için $w(1 - xy) = 1$ olur. Sağdan $x$ ile çarpın: $w(x - xyx) = 0$, yani $x = 0$; bu yanlıştır. Demek ki $1 - xy \in L$. $y \in L$ ise $xy \in L$ ve $1 \in L$ olur; bu yanlıştır. Yani $y \notin L$ ve bir $z$ için $zy = 1$. O zaman $z = z(yx) = (zy)x = x$, yani $x$ tersinirdir. Böylece $L$, tersinir olmayanların kümesidir ve tersinir olmayan iki elemanın toplamı tersinir değildir.
:::

::: solution exr:flen-length-two
Bu çarpanlara sahip bir $\mathbb{Z}$-modülünün, $M/N \cong \mathbb{Z}/p$ olan bir $N \cong \mathbb{Z}/p$ alt modülü vardır. Yani $p^2M = 0$ ve $|M| = p^2$; $M$, $\mathbb{Z}/p^2$ ya da $(\mathbb{Z}/p)^2$'dir. Birincisi ayrışmazdır, çünkü alt grupları bir zincir oluşturur; ikincisi ayrışmaz değildir. $k[x]$ için $M$, $x$'in $A^2 = 0$ olan bir $A$ matrisi ile etki ettiği $k^2$'dir. $A = 0$ ise $M \cong (k[x]/(x))^2$. $A \neq 0$ ise $M \cong k[x]/(x^2)$ ve bu ayrışmazdır, çünkü $A$ altında değişmez kalan tek doğru $\ker A$'dır.
:::

::: solution exr:flen-remak1911
1. Mertebesi $4$ olan ayrışmaz bir alt grup devirlidir, çünkü $(\mathbb{Z}/2)^2$ ayrışabilirdir. Devirli olanlar $\langle (1, 0) \rangle$ ve $\langle (1, 1) \rangle$'dir ve ikisi de $(2, 0)$ elemanını içerir. Mertebesi $2$ olan bir toplam terimi $(2, 0)$ elemanını içeremez, yani $\langle (0, 1) \rangle$ ya da $\langle (2, 1) \rangle$'dir. Dört çiftin her biri işe yarar.
2. $\langle (0, 1) \rangle \neq \langle (2, 1) \rangle$ ama ikisi de $\cong \mathbb{Z}/2$.
3. Sonlu bir değişmeli grup, sonlu uzunluklu bir $\mathbb{Z}$-modülüdür ve alt grupları onun alt modülleridir. Bu yüzden @thm:flen-krull-schmidt, ayrışmaz çarpanların tekliğini verir.
:::

::: solution exr:flen-lam2001
1. $I$ içinde $a \neq 0$ seçin. $b \in I$ için $af(b) = f(ab) = bf(a)$, yani $q = f(a)/a$ ile $f(b) = qb$. $I = (a)$ ise $qa \in (a)$, yani $q \in R$.
2. $I = 6\mathbb{Z}$ için $\operatorname{End}(I) \cong \mathbb{Z}$ ve $3 + (-2) = 1$. $I = (2, 1 + \sqrt{-5})$ için $I^2 = (2)$. $qI \subseteq I$ koşulundan $2qR = qI^2 \subseteq I^2 = 2R$ elde ederiz, yani $q \in R$ ve $\operatorname{End}(I) \cong R$. Yine tersinir olmayan $3$ ve $-2$ ile $3 + (-2) = 1$.
3. $(2, 1), (3, 2)$ vektörlerinin determinantı $1$'dir, yani $M = N_1 \oplus N_2$. $(2, 1), (0, 1)$ vektörlerinin determinantı $2$'dir, yani $N_1 \oplus M'$, $M$ içinde indeksi $2$ olan bir alt gruptur. $(3, 2), (0, 1)$ vektörlerinin determinantı $3$'tür, yani $N_2 \oplus M'$ alt grubunun indeksi $3$'tür. Lemma uygulanamaz, çünkü $\operatorname{End}(M_1) \cong \mathbb{Z}$ yerel değildir.
:::

::: solution exr:flen-compute
1. ve 2. Değişmez çarpanların çarpımı $n$'dir. Bu yüzden @thm:flen-length-additive ve @prop:flen-zn-length gereğince uzunluk, $n$'nin asal çarpanlarının sayısıdır ve çarpanlar bu asallar için $\mathbb{Z}/p$ gruplarıdır. $n = 128$ en çok gruba sahiptir: $15$, yani $7$'nin bölüntü sayısı.
3. $\mathbb{F}_2$ üzerinde $x^{15} - 1 = (x + 1)(x^2 + x + 1)(x^4 + x + 1)(x^4 + x^3 + 1)(x^4 + x^3 + x^2 + x + 1)$, yani uzunluk $5$'tir. $\mathbb{F}_3$ üzerinde $x^8 - 1 = (x - 1)(x + 1)(x^2 + 1)(x^2 + x + 2)(x^2 + 2x + 2)$, yani uzunluk $5$'tir.
:::

::: solution exr:flen-lean
Üs $3$'tür, çünkü $2^3 = 8 = 0$.

```lean
example : IsNilpotent (2 : ZMod 8) := ⟨3, by decide⟩
```
:::
