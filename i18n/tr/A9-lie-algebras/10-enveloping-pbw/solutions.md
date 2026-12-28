---
title: "Çözümler"
source: content/A9-lie-algebras/10-enveloping-pbw/solutions.md
source_hash: "93b3de92"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pbw-opening
1. $xyx = y(x + 1)x = yx^2 + yx$ ve $x^2y^2 = y^2(x + 2)^2 = y^2x^2 + 4y^2x + 4y^2$'dir.
2. $k[x]$ polinom cebiridir. Bütün parantezler $0$'dır ve $L = kx$ için $T(L)$ zaten $k[x]$'tir.
3. $\rho(x) = \rho(y) = 0$ ve $\rho(z) = 1$. $k$'deki çarpımlar değişmelidir, dolayısıyla kural $\rho([M, M]) = 0$'ı ister ve $[M, M]$'yi $x$ ile $y$ gerer.
:::

::: answer chk:pbw-universal
1. $k$ değişmeli olduğundan $F(\iota([x, y])) = F(\iota(x))F(\iota(y)) - F(\iota(y))F(\iota(x)) = 0$'dır.
2. $S(ef) = S(f)S(e) = (-f)(-e) = fe$'dir. Aynı biçimde $S(fe) = ef$ ve $S(h^2) = h^2$'dir, dolayısıyla $S$, $ef + fe + \tfrac12h^2$'yi sabit bırakır.
3. @ex:pbw-counit örneğindeki $\varepsilon(u)$ skaleriyle. Hem $u \mapsto \varepsilon(u)\,\mathrm{id}$ hem de etki, cebir homomorfizmalarıdır ve $\iota(L)$ üzerinde uyuşurlar.
:::

::: answer chk:pbw-filtrations
1. $U(L)$'de $xy - yx - y = 0$'dır. Demek ki eleman $2yx^2$'dir. Karakteristik $2$'den farklıyken baş terimi, derecesi $3$ olan $2\bar y\bar x^2$'dir. Karakteristik $2$'de eleman $0$'dır ve baş terimi yoktur.
2. $n = 8$, $\binom91 = 9$ ve $\binom{10}2 = 45$ verir.
3. $\operatorname{gr}_0 A = k$'dir, $\operatorname{gr}_1 A = A/k$'yi $t$'nin sınıfı gerer ve $p \ge 2$ için $\operatorname{gr}_p A = 0$'dır. Demek ki $t$'nin derecesi $1$ olmak üzere $\operatorname{gr} A \cong k[t]/(t^2)$'dir.
:::

::: answer chk:pbw-theorem
1. $U_2(L)$ uzayının boyutu $\binom42 = 6$'dır ve yedi eleman arasındaki biricik bağıntı $xy - yx = y$'dir. Demek ki $xy$, $yx$ ve $y$'den yalnız birini çıkarabilirsiniz, ötekilerden hiçbirini çıkaramazsınız.
2. $x, y$'yi $L$'nin, sıralamada $x < y$ olan bir tabanına genişletin. O zaman $xy$ sıralı bir tek terimlidir, dolayısıyla $0$ değildir. $a\,xy + b\,yx = 0$ olsun. Bu, $(a + b)xy - b[x, y] = 0$ olduğunu söyler. $[x, y]$ elemanı, uzunluğu $1$ olan sıralı tek terimlilerin bir bileşimidir. Demek ki $a + b = 0$ ve $b[x, y] = 0$'dır. Demek ki $xy$ ve $yx$ ancak ve ancak $[x, y] \neq 0$ ise doğrusal bağımsızdır. Aksi hâlde eşittirler.
3. $(C_p)$'nin $i = j$ durumunda ve $[x, x] = 0$'dan çıkan $[x_j, x_i] = -[x_i, x_j]$ için.
:::

::: answer chk:pbw-sl2
1. $hf = f(h - 2)$, $h^2f = f(h - 2)^2 = fh^2 - 4fh + 4f$ verir. $eh = (h - 2)e$ de $eh^2 = (h - 2)^2e = h^2e - 4he + 4e$ verir.
2. $V(2)$ üzerinde $c$ elemanı $\tfrac12 \cdot 2 \cdot 4 = 4$ ile etki eder, dolayısıyla $c^2 - 4c$, $0$ ile etki eder. Ama $c$ ve $c^2$ doğrusal bağımsız olduğundan $c^2 - 4c \neq 0$'dır.
3. $h$ elemanı: kendisiyle değişmelidir, ama $[h, e] = 2e \neq 0$'dır. Bir başkası $fe$'dir.
:::

::: answer chk:pbw-free
1. Parantezi $0$ olan, $1$ boyutlu $kx$ uzayıdır. $x$, $M$'nin herhangi bir elemanına gidebildiğinden evrensel özelliği vardır.
2. $\ell_1 = 3$, $\ell_2 = \tfrac12(9 - 3) = 3$ ve $\ell_3 = \tfrac13(27 - 3) = 8$'dir.
3. $y(xy - yx) - (xy - yx)y = 2yxy - yyx - xyy$.
:::

::: answer chk:pbw-relations
1. Boyutu $2$ olan, değişmeli olmayan Lie cebiri. $x$ ve $y$'nin sınıfları onu gerer ve @ex:pbw-affine örneğindeki cebir bağıntıyı sağlar.
2. Bağıntılar $x = [x, y] = y$ verir. Demek ki $x = [x, x] = 0$ ve $y = 0$'dır.
3. @prop:pbw-relations-envelope gereğince $k\langle x, y \rangle/(xy - yx) = k[x, y]$'dir.
:::

::: answer chk:pbw-limits
1. $[h, e] = 2e = 0$ ve $[h, f] = -2f = 0$'dır ve $h$ kendisiyle değişmelidir. Demek ki $h$ üreteçlerle değişmelidir.
2. $y^p$ ve $x^p - x$. $L$ üzerinde $(\operatorname{ad} y)^2 = 0$'dır, dolayısıyla $(\operatorname{ad} y)^p = 0$'dır. $\operatorname{ad} x$'in özdeğerleri $0$ ve $1$'dir, dolayısıyla $(\operatorname{ad} x)^p = \operatorname{ad} x$'tir. Şimdi @lem:pbw-p-power lemmasını kullanın.
3. @eq:pbw-weight gereğince $[h, e^m] = 2m\,e^m$'dir. Karakteristik $0$'da bu $0$ değildir.
:::

## Alıştırmalar

::: solution exr:pbw-ef2
@eq:pbw-eff gereğince $f^2e = ef^2 - 2fh + 2f$'dir. Yeni sırada $fh$ yanlıştır ve $fh = hf + 2f$'dir. Demek ki
$$ f^2e = ef^2 - 2hf - 4f + 2f = ef^2 - 2hf - 2f . $$
Doğrudan kurallardan: $f^2e = f(ef - h) = (ef - h)f - fh = ef^2 - hf - (hf + 2f)$. Bu aynıdır.
:::

::: solution exr:pbw-dims
@eq:pbw-dimension gereğince $n = 3$ ile boyut $\binom{p+3}{3} = \tfrac16(p + 1)(p + 2)(p + 3)$'tür. $p = 0, \dots, 5$ için bu $1, 4, 10, 20, 35, 56$'dır. $h$ içermeyen tek terimliler, $a + c \le 5$ olan $f^ae^c$'lerdir. Bunlardan $\binom{5+2}{2} = 21$ tane vardır.
:::

::: solution exr:pbw-abelian
Bütün parantezler $0$ ise $J$'yi $x \otimes y - y \otimes x$ elemanları üretir. Bu, $S(L)$'nin tanımındaki idealdir (@def:talg-symmetric-algebra), dolayısıyla $U(L) = S(L)$'dir.

Tersine, $U(L)$ değişmeli olsun. O zaman bütün $x, y \in L$ için $\iota([x, y]) = \iota(x)\iota(y) - \iota(y)\iota(x) = 0$'dır. @cor:pbw-injective gereğince $\iota$ birebirdir, dolayısıyla $[x, y] = 0$'dır.
:::

::: solution exr:pbw-affine
$y < x$ sırasını alın. PBW teoremi gereğince her eleman, biricik $g_b$ polinomlarıyla $z = \sum_b y^bg_b(x)$'tir. $z$ merkezî olsun. @eq:pbw-affine gereğince $xy^b = y^b(x + b)$'dir, dolayısıyla
$$ 0 = [x, z] = \sum_b b\, y^bg_b(x) . $$
Karakteristik $0$'da bu, $b \ge 1$ için $g_b = 0$ verir. Demek ki $g = g_0$ olmak üzere $z = g(x)$'tir. Sonra, $g(x)y = yg(x + 1)$'dir. Demek ki $0 = [z, y] = y\bigl(g(x + 1) - g(x)\bigr)$ ve $g(x + 1) = g(x)$'tir. O zaman bütün $m \ge 0$ tam sayıları için $g(m) = g(0)$'dır. $g - g(0)$ polinomunun sonsuz sayıda sıfırı vardır, dolayısıyla $g$ sabittir. Demek ki $z \in k$'dir. Skalerler merkezîdir, dolayısıyla merkez $k$'dir.
:::

::: solution exr:pbw-weyl-quotient
*İzomorfizma.* $\partial x - x\partial = 1$ olduğundan ve $1$ merkezî olduğundan, $p \mapsto \partial$, $q \mapsto x$, $z \mapsto 1$ doğrusal dönüşümü parantezlere uyar. Demek ki bir $F \colon U(H) \to A_1(k)$ homomorfizmasına genişler. Bu örtendir ve $F(z - 1) = 0$'dır. Demek ki bir $U(H)/(z - 1) \to A_1(k)$ homomorfizması verir. $q < p < z$ sırası için $q^ap^bz^c$ tek terimlileri $U(H)$'nin bir tabanıdır. Bölüm cebirinde $z = 1$'dir, dolayısıyla onu $q^ap^b$'nin sınıfları gerer. Bunlar $x^a\partial^b$'ye gider ve bu operatörler @ex:pbw-weyl-graded gereğince doğrusal bağımsızdır. Demek ki homomorfizma birebirdir.

*Nilpotent etki.* $V$, $\mathbb{C}$ üzerinde sonlu boyutlu bir modül olsun. $z$'nin $V_\lambda$ genelleştirilmiş özuzaylarının direkt toplamıdır. $p$ ve $q$ operatörleri $z$ ile değişmelidir, dolayısıyla $V_\lambda$'yı kendisine gönderirler. $V_\lambda$ üzerinde $z = pq - qp$'nin izi $0$'dır. Bu iz ayrıca $\lambda \dim V_\lambda$'dır. Demek ki $\lambda \neq 0$ için $V_\lambda = 0$'dır. Demek ki $V = V_0$'dır ve $z$ onun üzerinde nilpotenttir.
:::

::: solution exr:pbw-modules
1. @thm:talg-universal gereğince $\rho \colon L \to \operatorname{End}(V)$ dönüşümü bir $\tilde\rho \colon T(L) \to \operatorname{End}(V)$ homomorfizmasına genişler. Bu, $x \otimes y - y \otimes x - [x, y]$'yi $\rho(x)\rho(y) - \rho(y)\rho(x) - \rho([x, y]) = 0$'a gönderir. Demek ki $J$'yi $0$'a gönderir ve $T(L)/J = U(L)$, $V$ üzerinde etki eder. Her $\iota(x)$, $\rho(x)$ ile etki eder. Bu elemanlar $U(L)$'yi üretir, dolayısıyla başka hiçbir etkinin bu özelliği yoktur. Tersine, @eq:pbw-iota gereğince bir sol $U(L)$-modülü, $xv = \iota(x)v$ ile bir $L$-modülü olur. Önermenin 2. maddesi için: $\iota(x)$ üreteçleriyle uyumlu olan bir alt uzay ya da doğrusal dönüşüm $U(L)$'nin tamamıyla uyumludur; karşıtı da doğrudur.
2. $U(L)v$ alt uzayı $v = 1v$'yi içerir ve $L$ altında kapalıdır. $v$'yi içeren bir alt modül $U(L)$ altında kapalıdır, dolayısıyla $U(L)v$'yi içerir. $u \mapsto uv$ dönüşümü $U(L)$'den $U(L)v$ üzerine bir homomorfizmadır. $I$ çekirdeği bir sol idealdir, dolayısıyla $U(L)v \cong U(L)/I$'dır.

$V(1)$ için $ev_0 = 0$, $hv_0 = v_0$ ve $f^2v_0 = 0$'dır. Demek ki $I$, $e$, $h - 1$ ve $f^2$'nin ürettiği $I'$ sol idealini içerir. $I = I'$ olduğunu iddia ediyoruz. $I'$ modülünde bir $f^ah^be^c$ taban elemanı $c \ge 1$ ise $0$'dır. $c = 0$ için $f^a$'ya denktir, çünkü $h^b - 1$, $h - 1$'in bir sol katıdır. $a \ge 2$ için de $f^a \in I'$'dür. Demek ki $U/I'$'yü $1$ ve $f$'nin sınıfları gerer. Onun $U/I \cong V(1)$ bölüm modülünün boyutu $2$'dir. Demek ki $I = I'$'dür ve $I$'yı $e$, $h - 1$ ve $f^2$ üretir.
:::

::: solution exr:pbw-surjection
$A_p$, $V$'nin en çok $p$ elemanının çarpımlarının gerdiği uzay olsun. Demek ki $A_0 = k$ ve $A_1 = k + V$'dir. $\bar v$, $v \in V$'nin $\operatorname{gr}_1 A$'daki sınıfı olsun. $v_1 \cdots v_p$'nin $\operatorname{gr}_p A$'daki sınıfı $\bar v_1 \cdots \bar v_p$'dir, dolayısıyla $\bar v$'ler $\operatorname{gr} A$'yı üretir. Varsayım gereğince $vw - wv \in A_1$'dir, dolayısıyla $A_2/A_1$'de $\bar v\bar w - \bar w\bar v = 0$'dır. Demek ki $\operatorname{gr} A$ değişmelidir ve $v \mapsto \bar v$, $S(V)$'den $\operatorname{gr} A$ üzerine bir homomorfizmaya genişler.

$A = M_2(k)$ ve $V = \mathfrak{sl}_2(k)$ için, bir komütatörün izi $0$ olduğundan varsayım geçerlidir. Karakteristik $2$'den farklıyken birim matrisin izi $2 \neq 0$'dır, dolayısıyla $k \cap V = 0$'dır. Demek ki $\dim A_1 = 1 + 3 = 4$ ve $A_1 = A$'dır. Demek ki $\operatorname{gr}_0 A = k$, $\operatorname{gr}_1 A \cong V$ ve $p \ge 2$ için $\operatorname{gr}_p A = 0$'dır. Demek ki $V \cdot V = 0$ olmak üzere $\operatorname{gr} A = k \oplus V$'dir. Bu, $k[f, h, e]$'nin, derecesi $0$ ve $1$ olan terimleri bulunmayan bütün polinomlara göre bölüm cebiridir.
:::

::: solution exr:pbw-efk
$hf = fh - 2f = f(h - 2)$'yi $j$ kez kullanarak $h^jf = f(h - 2)^j$ elde ederiz. Demek ki her $g$ polinomu için $g(h)f = fg(h - 2)$ ve $g(h)f^r = f^rg(h - 2r)$'dir.

$\sum_{i=0}^{k-1} f^i(ef - fe)f^{k-1-i}$ toplamında $f^ief^{k-i}$ terimleri ikişer ikişer birbirini götürür ve geriye $ef^k - f^ke$ kalır. $[e, f] = h$ ve $r = k - 1 - i$ ile
$$ [e, f^k] = \sum_{i=0}^{k-1} f^ihf^{k-1-i} = \sum_{r=0}^{k-1} f^{k-1}(h - 2r) = f^{k-1}\bigl(kh - k(k - 1)\bigr) = kf^{k-1}(h - k + 1) . $$
:::

::: solution exr:pbw-e2f
1. Matrislerin devriği $e \mapsto f$, $f \mapsto e$ ve $h \mapsto h$ gönderir. $(xy)^T = y^Tx^T$'yi sağlar, dolayısıyla $[x, y]^T = [y^T, x^T]$'dir. Demek ki $x \mapsto \iota(x^T)$, $\mathfrak{sl}_2$'den, çarpımı $u * v = vu$ olan $U(\mathfrak{sl}_2)^{\mathrm{op}}$ cebirine bir Lie cebiri homomorfizmasıdır. @thm:pbw-universal gereğince bir $\tau \colon U(\mathfrak{sl}_2) \to U(\mathfrak{sl}_2)^{\mathrm{op}}$ homomorfizmasına genişler. Demek ki $\tau(uv) = \tau(v)\tau(u)$'dur. $\tau \circ \tau$ dönüşümü $e$, $f$, $h$'yi sabit bırakan bir homomorfizmadır, dolayısıyla birim dönüşümdür ve $\tau$ birebir örtendir.
2. $\tau$'yu $ef^k - f^ke = kf^{k-1}(h - k + 1)$'e uygularız. Sol taraf $e^kf - fe^k$ olur. Demek ki
$$ e^kf - fe^k = k(h - k + 1)e^{k-1} . $$
$k = 2$ için bu, @eq:pbw-eef içindeki gibi $2(h - 1)e = 2he - 2e$'dir.
:::

::: solution exr:pbw-products
1. $x, y \in L$ için $x \otimes 1$ ve $1 \otimes y$ elemanları birbiriyle değişmelidir. Demek ki $x \otimes 1 + 1 \otimes x$ ile $y \otimes 1 + 1 \otimes y$'nin komütatörü $[x, y] \otimes 1 + 1 \otimes [x, y]$'dir. @thm:pbw-universal gereğince $\Delta$ homomorfizması vardır. $V \otimes W$ üzerinde $x \in L$ elemanı $x \otimes 1 + 1 \otimes x = \Delta(x)$ ile etki eder (@prop:lalg-new-modules). Demek ki $u \mapsto \Delta(u)$ ve $U(L)$'nin etkisi, $L$ üzerinde uyuşan iki $U(L) \to \operatorname{End}(V \otimes W)$ homomorfizmasıdır. Demek ki eşittirler.
2. $\Delta(x)$'in iki terimi birbiriyle değişmelidir, dolayısıyla binom teoremi şunu verir:
$$ \Delta(x^m) = (x \otimes 1 + 1 \otimes x)^m = \sum_{i=0}^{m} \binom mi x^i \otimes x^{m-i} . $$
$a = (a_1, \dots, a_n)$ için $x^{(a)} = \frac{x_1^{a_1}}{a_1!} \cdots \frac{x_n^{a_n}}{a_n!}$ koyun. PBW teoremi gereğince karakteristik $0$'da bu elemanlar $U(L)$'nin bir tabanıdır. $\Delta(x^m)$ formülünde, $m!$'e bölününce, $\frac{x^i}{i!} \otimes \frac{x^{m-i}}{(m-i)!}$'in önündeki katsayılar $1$'dir. $n$ harf üzerinden sırayla çarpın:
$$ \Delta(x^{(a)}) = \sum_{b + c = a} x^{(b)} \otimes x^{(c)} . $$
$u = \sum_a u_ax^{(a)}$ olsun. $x^{(b)} \otimes x^{(c)}$ çarpımları $U(L) \otimes U(L)$'nin bir tabanıdır. $\Delta'(u)$'da $x^{(b)} \otimes x^{(c)}$'nin katsayısı, $b \neq 0$ ve $c \neq 0$ olduğunda $u_{b+c}$'dir. $b$, $c$'den tam olarak biri $0$ olduğunda $0$'dır. $b = c = 0$ için $u_0 - u_0 - u_0 = -u_0$'dır. Demek ki ancak ve ancak $u_0 = 0$ ise ve sıfırdan farklı iki vektörün toplamı olan her $a$ için $u_a = 0$ ise $\Delta'(u) = 0$'dır. Bunlar, $a_1 + \dots + a_n \ge 2$ olan $a$'lardır. Geriye $u = \sum_i u_ix_i \in L$ kalır.
:::

::: solution exr:pbw-compute-sl3
`Count`, $d = 8$ ve $4$ sınırıyla $1, 9, 45, 165, 495$ döndürür. Bunlar $\binom88$, $\binom98$, $\binom{10}8$, $\binom{11}8$ ve $\binom{12}8$'dir. `TestCount` testi bunları karşılaştırır.

İkinci kısım için $x_ix_jx_l$ kelimesini alın. Birinci yol `Rewrite`'ı $x_ix_j$ üzerinde çağırır, $x_l$ ile çarpar ve `Rewrite`'ı yeniden çağırır. İkinci yol $x_jx_l$ ile başlar ve soldan $x_i$ ile çarpar. `TestAssociative` testi iki sonucun $512$ üçlünün hepsi için uyuştuğunu kontrol eder. @thm:pbw-theorem gereğince bu böyle olmak zorundadır, çünkü bütün bu elemanlar $U(\mathfrak{sl}_3)$'te eşittir. Hesap, parantez tablosunu doğrular: Jacobi özdeşliğini bozan alterne bir tabloyla iki sonuç en az bir üçlü için farklıdır.
:::

::: solution exr:pbw-lean
`UniversalEnvelopingAlgebra.ι K` dönüşümü bir Lie cebiri homomorfizmasıdır. Demek ki `LieHom.map_lie` onu parantezin içine taşır, `Ring.lie_def` ise bir halkanın parantezini bir komütatör olarak yazar.

```lean
import Mathlib

attribute [local instance 100] LieRing.ofAssociativeRing

example (K L : Type*) [Field K] [LieRing L] [LieAlgebra K L] (x y : L) :
    UniversalEnvelopingAlgebra.ι K ⁅x, y⁆ =
      UniversalEnvelopingAlgebra.ι K x * UniversalEnvelopingAlgebra.ι K y -
        UniversalEnvelopingAlgebra.ι K y * UniversalEnvelopingAlgebra.ι K x := by
  rw [LieHom.map_lie, Ring.lie_def]
```
:::

::: solution exr:pbw-module-on-s
1. Değişkenler için $z_f, z_h, z_e$ yazın. $x \cdot 1 = z_x$ ve $z_f = f \cdot 1$'dir. Demek ki
$$ e \cdot z_f = f \cdot (e \cdot 1) + [e, f] \cdot 1 = f \cdot z_e + h \cdot 1 = z_fz_e + z_h , $$
$$ h \cdot z_f = f \cdot (h \cdot 1) + [h, f] \cdot 1 = z_fz_h - 2z_f . $$
Sonra, $z_f^2 = f \cdot z_f$'dir ve $f$ ilk harf olduğundan her $M$ için $f \cdot z_M = z_fz_M$'dir. Demek ki
$$ e \cdot z_f^2 = f \cdot (e \cdot z_f) + h \cdot z_f = z_f^2z_e + z_fz_h + z_fz_h - 2z_f = z_f^2z_e + 2z_fz_h - 2z_f . $$
Bu, birbiriyle değişmeli harflerle @eq:pbw-eff eşitliğidir.
2. $\rho(x)$, $S(L)$ üzerindeki $s \mapsto x \cdot s$ operatörü olsun. Varsayım $\rho([x, y]) = \rho(x)\rho(y) - \rho(y)\rho(x)$ olduğunu söyler. $j = [x, [y, z]] + [y, [z, x]] + [z, [x, y]]$ olsun. O zaman $\rho(j)$, $\rho(x)$, $\rho(y)$, $\rho(z)$ operatörlerinin komütatörlerinin aynı toplamıdır. Operatörlerin komütatörleri Jacobi özdeşliğini sağlar, dolayısıyla $\rho(j) = 0$'dır. Demek ki $j = j \cdot 1 = \rho(j)1 = 0$'dır. Parantez varsayım gereğince alternedir, dolayısıyla $L$ bir Lie cebiridir.
:::

::: solution exr:pbw-center-sl2
@thm:pbw-theorem gereğince $\operatorname{gr} U(\mathfrak{sl}_2)$'yi $S = k[f, h, e]$ olarak okuyabiliriz.

1. $z$, derecesi $n$ ve baş terimi $s \in S^n$ olan merkezî bir eleman olsun. $x, y_1, \dots, y_n \in \mathfrak{sl}_2$ için çarpım kuralı şunu verir:
$$ [x, y_1 \cdots y_n] = \sum_{i=1}^{n} y_1 \cdots [x, y_i] \cdots y_n . $$
Sağ tarafın $\operatorname{gr}_n$'deki sınıfı $D_x(y_1 \cdots y_n)$'dir. Demek ki her $u \in U_n(\mathfrak{sl}_2)$ için $[x, u]$'nun $\operatorname{gr}_n$'deki sınıfı, $D_x$'in $u$'nun sınıfındaki değeridir. $u = z$ için bu $D_x(s) = 0$ verir. $x = e$ ve $x = h$ alın.
2. $D_h(f^ah^be^c) = 2(c - a)f^ah^be^c$'dir. Karakteristik $0$'da $D_h$'nin sıfırladığı bir polinomda yalnızca $a = c$ olan tek terimliler vardır. Demek ki bu, $h$ ve $fe$'nin bir polinomudur. $fe = \tfrac12w - \tfrac14h^2$ olduğundan bir $P(h, w)$ polinomudur ve $h$ ile $w$ cebirsel bağımsızdır. Sonra, $D_e(e) = 0$, $D_e(h) = -2e$ ve $D_e(f) = h$'dir. Demek ki $D_e(w) = 2he + \tfrac12 \cdot 2h \cdot (-2e) = 0$'dır ve
$$ D_e(P(h, w)) = -2e\, \frac{\partial P}{\partial h}(h, w) . $$
Bu $0$ ise $\partial P/\partial h = 0$'dır. Karakteristik $0$'da bu, $P$'nin yalnızca $w$'nin bir polinomu olduğunu söyler.
3. $c$ elemanı merkezîdir: $c = 2fe + h + \tfrac12h^2$ olduğundan @eq:pbw-weight gereğince $[h, c] = 0$'dır. $e$ için
$$ [e, c] = 2he - 2e + \tfrac12(-2eh - 2he) = 2he - 2e - (2he - 2e) = 0 . $$
Burada $[e, fe] = he$, $[e, h] = -2e$ ve $eh = he - 2e$'yi kullandık. @exr:pbw-e2f alıştırmasındaki $\tau$ ters otomorfizması $c$'yi sabit bırakır ve $e$'yi $f$'ye gönderir, dolayısıyla $[f, c] = 0$ da geçerlidir. $c$'nin baş terimi $w$'dir. Şimdi $z$, derecesi $n$ olan merkezî bir eleman olsun. $n$ üzerinde tümevarımla $z \in k[c]$ olduğunu gösteririz. $n = 0$ için bir skalerdir. $n \ge 1$ için baş terimi $n$ dereceli homojendir ve $w$'nin bir polinomudur; $w$'nin derecesi ise $2$'dir. Demek ki $n$ çift sayıdır ve baş terim, $\alpha \in k$ olmak üzere $\alpha w^{n/2}$'dir. O zaman $z - \alpha c^{n/2}$ merkezîdir ve ya $0$'dır ya da derecesi daha küçüktür. Tümevarımla $k[c]$'dedir, dolayısıyla $z$ de öyledir.
:::

::: solution exr:pbw-witt
1. $w$, uzunluğu $m \ge 1$ olan bir kelime olsun. $w$'yi sabit bırakan döndürmeler $\mathbb{Z}/m$'nin bir alt grubunu oluşturur. Demek ki onu $m$'nin bir $d$ böleni üretir ve $v$, ilk $d$ harfin kelimesi olmak üzere $w = v^{m/d}$'dir. $u$, uzunluğu $d'$ olan ilkel bir kelime olmak üzere $w = u^r$ olsun. $d'$ kadar döndürme $w$'yi sabit bırakır, dolayısıyla $d$, $d'$'yü böler. Demek ki $u$, $v$'nin bir kuvvetidir ve $u$ ilkel olduğundan $u = v$'dir. Böyle bir $u$ vardır: $w$'nin, bir kuvveti olduğu en kısa kelimelerden birini alın. Demek ki $w$ tam olarak bir ilkel kelimenin kuvvetidir.

$q_d$, uzunluğu $d$ olan ilkel kelimelerin sayısı olsun. Bütün $m \ge 1$ için $n^m = \sum_{d \mid m} q_d$ olduğunu gösterdik. @eq:pbw-witt gereğince $d\,\ell_d$ sayıları aynı denklemleri sağlar. Bu denklemler sayıları birbiri ardına belirler. Demek ki $q_m = m\,\ell_m$'dir.

$w$ ilkel ise $d = m$'dir. Demek ki $m$ döndürülmüşü birbirinden farklıdır ve bunlar da ilkeldir. Demek ki uzunluğu $m$ olan ilkel kelimeler, döndürme farkıyla $q_m/m = \ell_m$ sınıfa ayrılır.

2. $n = 2$ için her sınıftan bir kelime şöyledir: $m = 1$ için $x$, $y$; $m = 2$ için $xy$; $m = 3$ için $xxy$, $xyy$; $m = 4$ için $xxxy$, $xxyy$, $xyyy$. $xyxy$ kelimesi ilkel değildir. Bu $2, 1, 2, 3$ verir. $n \ge 2$ için $xy^{m-1}$ kelimesi $x$ harfini yalnız bir kez içerir, dolayısıyla ilkeldir ve $\ell_m > 0$'dır. Bir $q$ asalı için @eq:pbw-witt, $\ell_1 = n$ olmak üzere $q\,\ell_q + \ell_1 = n^q$ olduğunu söyler. Demek ki $n^q - n = q\,\ell_q$, $q$ ile bölünür.
:::

::: solution exr:pbw-no-zero-divisors
1. $uv = 1$ olsun. @cor:pbw-domain gereğince $\deg u + \deg v = \deg 1 = 0$'dır. Demek ki $\deg u = 0$'dır ve $u \in U_0(L) = k$ sıfırdan farklı bir skalerdir. Sıfırdan farklı skalerlerin tersi vardır.
2. $a = (a_1, \dots, a_n)$ için $x^a = x_1^{a_1} \cdots x_n^{a_n}$ ve $\lvert a \rvert$, $a_i$'lerin toplamı olsun. $\lvert a \rvert < \lvert b \rvert$ ise, ya da toplamlar eşitse ve farklı oldukları ilk $i$ yerinde $a_i < b_i$ ise $a < b$ yazın. Bu bir tam sıralamadır ve $a < b$, $a + c < b + c$'yi gerektirir. @prop:pbw-surjection gereğince bir çarpımda harflerin sırasını değiştirmek, çarpımı daha küçük dereceli bir eleman kadar değiştirir. Demek ki
$$ x^ax^b = x^{a+b} + \text{şu } x^c \text{ terimleri: } \lvert c \rvert < \lvert a \rvert + \lvert b \rvert . $$
$u, v \neq 0$'ın en büyük terimleri $\alpha x^a$ ve $\beta x^b$ olsun. $u$'nun $x^{a'}$ ve $v$'nin $x^{b'}$ terimlerinden oluşan başka herhangi bir çift için $a' + b' < a + b$'dir. Demek ki $x^{a'}x^{b'}$'nün bütün terimleri $x^{a+b}$'den küçüktür. Demek ki $x^{a+b}$'nin $uv$'deki katsayısı $\alpha\beta \neq 0$'dır. O bir taban elemanıdır, dolayısıyla $uv \neq 0$'dır.
:::

::: solution exr:pbw-poincare
$x_1 \otimes x_2 \otimes \cdots \otimes x_m$ tensörü için $x_1x_2 \cdots x_m$ yazarız. $\pi_m \colon T^m(L) \to T^m(L)$, çarpanların $m!$ permütasyonunun hepsi üzerinden alınan ortalama olsun. Karakteristik $0$'da vardır. Değerleri simetriktir ve simetrik elemanları sabit bırakır.

1. $x^m$ kuvveti simetriktir. Tersine, $\Sigma$'yı $\pi_m(x_1 \cdots x_m)$ elemanları gerer. Şunu iddia ediyoruz:
$$ m!\, \pi_m(x_1 \cdots x_m) = \sum_{A \subseteq \{1, \dots, m\}} (-1)^{m - \lvert A \rvert} \Bigl(\sum_{i \in A} x_i\Bigr)^m . $$
Sağ tarafı $x_{i_1} \cdots x_{i_m}$ kelimelerine açın ve $B = \{i_1, \dots, i_m\}$ olsun. Kelime her $A \supseteq B$ için bir kez ortaya çıkar, dolayısıyla katsayısı $\sum_{A \supseteq B} (-1)^{m - \lvert A \rvert}$'dır. Bu $(1 - 1)^{m - \lvert B \rvert}$'dir. $B$ kümenin tamamı değilse $0$, tamamı ise $1$'dir. Demek ki tam olarak, bütün indisleri farklı olan $m!$ kelime kalır. Bu, sol taraftır.
2. Derece üzerinde tümevarım kullanırız. $0$. derecede bütün elemanlar skalerdir ve $\Sigma$'dadır. $t = x_1 \cdots x_m$ olsun. $t'$, $t$'den iki komşu $x, y$'nin yerlerini değiştirmekle ortaya çıkıyorsa, $J$ modülünde $t - t' = u(xy - yx)v \equiv u[x, y]v$'dir. Bu, $T^{m-1}(L)$'nin bir elemanıdır. Her permütasyon böyle yer değiştirmelerin bir çarpımıdır. Demek ki $t - \pi_m(t)$, $J$ modülünde $T^{m-1}(L)$'nin bir elemanına denktir. Tümevarımla bu eleman $\Sigma$'nın bir elemanına denktir ve $\pi_m(t) \in \Sigma$'dır.
3. $\Sigma$'daki $t$ ve $t'$, $J$ modülünde denk olsun ve $s = t - t' \neq 0$ olduğunu varsayalım. Simetrik $s_i \in T^i(L)$'ler ve $s_m \neq 0$ ile $s = s_0 + \dots + s_m$ yazın. $s$'nin $U(L)$'deki görüntüsü $0$'dır, dolayısıyla $s_m$'nin $\operatorname{gr}_m U(L)$'deki görüntüsü $0$'dır. Bu görüntü $\varphi(\bar s_m)$'dir; burada $\bar s_m$, $s_m$'nin $S^m(L)$'deki sınıfıdır. @thm:pbw-theorem gereğince $\varphi$ birebirdir, dolayısıyla $\bar s_m = 0$'dır. Demek ki $s_m$, $u(xy - yx)v$ elemanlarının bir bileşimidir. $\pi_m$ ortalaması bunların her birini $0$'a gönderir. Demek ki $s_m = \pi_m(s_m) = 0$'dır, bir çelişki.

$t = ef$ için $ef - fe \equiv h$'dir, dolayısıyla
$$ ef = \tfrac12(ef + fe) + \tfrac12(ef - fe) \equiv \tfrac12(ef + fe) + \tfrac12h . $$
:::

::: solution exr:pbw-witt-construction
$\otimes$ işaretini yazmıyoruz ve “kelime”, $L$'nin taban elemanlarının bir çarpımı demektir.

1. Kural $u$, $x$, $y$, $v$'de doğrusaldır ve $\sigma$'nın $u(xy - yx - [x, y])v$'yi $0$'a gönderdiğini söyler. Demek ki $\sigma(J) = 0$'dır ve $\sigma$ bir $U(L) \to A$ doğrusal dönüşümü verir. Bu, sıralı tek terimlileri $A$'nın farklı taban elemanlarına gönderir. Demek ki sıralı tek terimliler doğrusal bağımsızdır. @prop:pbw-surjection gereğince uzayı gererler ve @thm:pbw-theorem teoreminin ispatının geri kalanı değişmez.
2. $T^0(L)$ ve $T^1(L)$ üzerinde her kelime artandır, dolayısıyla $\sigma$ verilmiştir ve hiçbir koşul yoktur. $m \ge 2$ olsun ve $\sigma$, $m$'den küçük derecelerde kuralla birlikte tanımlı olsun.

*Kusurlar.* Uzunluğu $m$ olan ve $a$'sı $i$ yerinde bulunan bir $w = u\,ab\,v$ kelimesi için $s_iw = u\,ba\,v$ olsun. $\delta_i(w) = \sigma(u[a, b]v)$ koyun; bu bilinir. $\sigma(w) = \sigma(s_iw) + \delta_i(w)$'ye ihtiyacımız vardır. $w$'de başlayan, yer değiştirmelerden oluşan bir yol için, yolun kusuru, adımlarının $\delta_i$'lerinin toplamıdır. $\sigma(w)$'yi şöyle tanımlamak istiyoruz. $w$'den, aynı harfleri olan artan $w_0$ kelimesine bir yol alın. $\sigma(w)$, $w_0$'ın dizisi ile yolun kusurunun toplamı olsun. Kusurun yola bağlı olmadığını göstermeliyiz.

*Aynı permütasyonu veren yollar.* $s_i$'lerin aynı permütasyonu veren iki çarpımı, üç bağıntıyla birbirine dönüştürülebilir. Demek ki her bağıntının iki tarafını, herhangi bir $w$ başlangıcından karşılaştırmak yeter.

$s_i^2 = 1$ için: $\delta_i(w) + \delta_i(s_iw) = \sigma(u[a, b]v) + \sigma(u[b, a]v) = 0$.

$s_is_j = s_js_i$ için $a$, $i$ yerinde ve $c$, $j$ yerinde olmak üzere $w = u\,ab\,v\,cd\,v'$ olsun. $m - 1$ derecesindeki kural gereğince
$$ \delta_i(w) - \delta_i(s_jw) = \sigma(u[a, b]v\,cd\,v') - \sigma(u[a, b]v\,dc\,v') = \sigma(u[a, b]v[c, d]v') . $$
Aynı biçimde $\delta_j(w) - \delta_j(s_iw)$'nin değeri de budur. Demek ki $\delta_i(w) + \delta_j(s_iw) = \delta_j(w) + \delta_i(s_jw)$'dir ve iki yolun kusuru aynıdır.

Son bağıntı için $w = u\,abc\,v$ olsun. Yalnızca orta parçayı yazarız. $abc \to bac \to bca \to cba$ yolunun kusuru $[a, b]c + b[a, c] + [b, c]a$'nınkidir. $abc \to acb \to cab \to cba$ yolunun kusuru $a[b, c] + [a, c]b + c[a, b]$'ninkidir. $m - 1$ derecesindeki kural gereğince fark, $\sigma$'nın şu elemandaki değeridir:
$$ u\bigl([[a, b], c] + [b, [a, c]] + [[b, c], a]\bigr)v . $$
$[b, [a, c]] = [[c, a], b]$ olduğundan, parantezlerin içindeki toplam Jacobi özdeşliği gereğince $0$'dır.

*Farklı permütasyonları veren yollar.* $w$'den $w_0$'a giden iki yol, yerlerin, $w_0$'ı sabit bırakan bir permütasyonu kadar farklıdır. $w_0$'da eşit harfler yan yana durur. Demek ki bu permütasyon, eşit komşuların yer değiştirmelerinin bir çarpımıdır. $w_0$'daki böyle bir yer değiştirmenin kusuru $\sigma(u[x, x]v) = 0$'dır. Demek ki $w$'den $w_0$'a giden bütün yolların kusuru aynıdır ve $\sigma(w)$ iyi tanımlıdır.

*Kural.* $w = w_0$ için boş yolu alın. Demek ki artan bir kelime kendi dizisine gider. $s_iw$'den $w_0$'a giden bir yol, önüne $w$'den $s_iw$'ye giden adım konunca, $w$'den başlayan bir yoldur. Demek ki $\sigma(w) = \sigma(s_iw) + \delta_i(w)$'dir. Bu, kelimeler için kuraldır ve doğrusallıkla bütün $u, x, y, v$'lere genişler.
:::
