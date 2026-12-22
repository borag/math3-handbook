---
title: Çözümler
source: content/A6-modules/03-projective-modules/solutions.md
source_hash: "713cfc64"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:proj-free
1. Bir kaldırma, $g(1) \equiv 5 \pmod 6$ koşulunu sağlayan bir $g: \mathbb{Z} \to \mathbb{Z}$ homomorfizmasıdır. Yani kaldırmalar $5 + 6t$ ile çarpmalardır, her $t \in \mathbb{Z}$ için bir tane.
2. $e_1$, $e_2$ üreteçlerini ve $4e_1 = 0$ bağıntısını alın. $A = \begin{pmatrix} 4 \\ 0 \end{pmatrix}$ olmak üzere $\mathbb{Z} \xrightarrow{A} \mathbb{Z}^2 \to \mathbb{Z}/4 \oplus \mathbb{Z} \to 0$ dizisi tamdır.
3. $ae_2$, $a$'nın ikinci sütunudur ve her sütun bir matrisin ikinci sütunudur, bu yüzden dönüşüm örtendir. Çekirdeği, ikinci sütunu $0$ olan matrisler kümesidir, yani $Se_{11}$.
:::

::: answer chk:proj-lifting
1. $\mathbb{Z} \to \mathbb{Z}/3$ için bir kesit $s$, $3s(1) = s(0) = 0$ sağlardı. Bu durumda $s(1) = 0$ olur ve $p(s(1)) = 0 \neq 1$ çıkar. Yani $0 \to \mathbb{Z} \xrightarrow{3} \mathbb{Z} \to \mathbb{Z}/3 \to 0$ dizisi parçalanmaz ve biçim 2 gereğince $\mathbb{Z}/3$ projektif değildir.
2. $Q$, serbest bir modülün direkt toplam terimidir, bu yüzden biçim 3 gereğince projektiftir.
3. Bir $k$-modülü bir vektör uzayıdır, dolayısıyla tabanı vardır ve serbesttir. Serbest modüller projektiftir.
:::

::: answer chk:proj-examples
1. İdempotentler $0$, $1$, $5$ ve $6$'dır, çünkü $25 \equiv 5$ ve $36 \equiv 6 \pmod{10}$. $R = \mathbb{Z}/10$ ile $R = 5R \oplus 6R$ olur. Burada $5R = \{0, 5\} \cong \mathbb{Z}/2$ ve $6R = \{0, 2, 4, 6, 8\} \cong \mathbb{Z}/5$. Serbest bir $R$-modülünün $10^n$ elemanı vardır, bu yüzden toplam terimlerinden hiçbiri serbest değildir.
2. Her $Se_{jj}$, $k^3$ sütunlarına izomorftur, bu yüzden toplamın boyutu $6$'dır. Serbest bir $S$-modülünün boyutu $9$'un katıdır, bu yüzden serbest değildir.
3. Hayır. $\mathbb{Q}$, $1$ ile üretilir ve $\mathbb{Q}[x]$ bir esas ideal bölgesidir. $\mathbb{Q}$ projektif olsaydı @thm:proj-pid-free gereğince serbest olurdu. Sıfırdan farklı serbest bir $\mathbb{Q}[x]$-modülünün $\mathbb{Q}$ üzerindeki boyutu sonsuzdur, oysa $\mathbb{Q}$'nun boyutu $1$'dir.
:::

::: answer chk:proj-ideal
1. @eq:proj-ideal gereğince: $4$ ve $6$, $I$ içindedir ($b = 0$), $3 + \sqrt{-5}$, $I$ içindedir ve $1 + 2\sqrt{-5}$ içinde değildir, çünkü $1 \not\equiv 2 \pmod 2$.
2. $\varphi(2) = (-2, 1 - \sqrt{-5})$ ve $\varphi(1 + \sqrt{-5}) = \bigl(-1 - \sqrt{-5}, \tfrac{(1 - \sqrt{-5})(1 + \sqrt{-5})}{2}\bigr) = (-1 - \sqrt{-5}, 3)$. Bunlar @eq:proj-ideal-idempotent içindeki matrisin iki sütunudur.
3. $(r, s) = (-1 - \sqrt{-5}, 2)$, çünkü $2(-1 - \sqrt{-5}) + (1 + \sqrt{-5}) \cdot 2 = 0$.
:::

::: answer chk:proj-idempotents
1. $e^2 = \begin{pmatrix} 4 - 2 & -4 + 2 \\ 2 - 1 & -2 + 1 \end{pmatrix} = e$ ve $\operatorname{tr} e = 1$. Sütunlar üzerinde görüntü, $(2, 1)$ ile gerilen doğrudur ve çekirdek $(1, 1)$ ile gerilen doğrudur.
2. Hayır. Eşleme rankı korur, birim matrisin rankı $2$'dir ve $M_2(\mathbb{Q})$ içinde izi $1$ olan bir idempotentin rankı @prop:proj-trace-rank gereğince $1$'dir.
3. $ue = (3u_1, u_2)$, bu yüzden görüntü $3R \oplus R$'dir ve $2 \cdot 6 = 12$ elemanı vardır. Projektiftir ve serbest değildir, çünkü serbest bir $R$-modülünün $6^n$ elemanı vardır.
:::

::: answer chk:proj-stably-free
1. Evet: $2 \cdot (-1) + 3 \cdot 1 = 1$. Çekirdeğin tabanı, @exr:proj-length-two gereğince $(-3, 2)$'dir.
2. @prop:proj-sphere gereğince $K \oplus R \cong R^3$, bu yüzden $R \oplus R \oplus K \cong R \oplus R^3 = R^4$.
3. Hayır. $3R \oplus R^m \cong R^n$ olsaydı elemanları saymak $2 \cdot 6^m = 6^n$ verirdi. Bu imkânsızdır, çünkü sol taraf $2^{m + 1}3^m$'dir.
:::

::: answer chk:proj-resolutions
1. $D = \operatorname{diag}(4, 6)$ olmak üzere $0 \to \mathbb{Z}^2 \xrightarrow{D} \mathbb{Z}^2 \to \mathbb{Z}/4 \oplus \mathbb{Z}/6 \to 0$.
2. $d_1(y, -x) = xy - yx = 0$. $d_2(r) = (-yr, xr)$ olduğundan $r = -1$ elemanı $(y, -x)$ verir.
3. Dizi tamdır ama serbest çözülüm değildir, çünkü $kx$'in $k$ üzerindeki boyutu $1$'dir ve serbest bir $R$-modülünün boyutu çifttir.
:::

## Alıştırmalar

::: solution exr:proj-z2-z4
1. Ancak ve ancak $n$ çiftse $p(n) = 0$ olur, yani $\ker p = \{0, 2\}$. $\mathbb{Z}/2 \to 2R$, $1 \mapsto 2$ dönüşümü birebir örtendir ve $R$-doğrusaldır, çünkü $R$ içinde $r \cdot 2 = 2(r \bmod 2)$.
2. $s$ bir homomorfizma olsun ve $x = s(1)$ alın. Bu durumda $2x = s(2 \cdot 1) = s(0) = 0$, yani $x \in \{0, 2\}$ ve $p(x) = 0 \neq 1$.
3. Madde 2 gereğince $0 \to 2R \to R \xrightarrow{p} \mathbb{Z}/2 \to 0$ dizisi parçalanmaz, bu yüzden @thm:proj-equivalent içindeki biçim 2 gereğince $\mathbb{Z}/2$ projektif değildir. Madde 1 gereğince $R$'nin $2R$ alt modülüne izomorftur.
:::

::: solution exr:proj-z2-z6
1. $s(n \bmod 2) = 3n \bmod 6$ olsun. İyi tanımlıdır, çünkü $R$ içinde $3 \cdot 2 = 0$, $R$-doğrusaldır ve $p(3) = 1$. Yani indirgeme parçalanır, $\mathbb{Z}/2$, $R$'nin direkt toplam terimidir ve projektiftir. @prop:proj-crt-summands içindeki gösterimle $s$, $\mathbb{Z}/2 \cong 3R$ izomorfizmasıdır.
2. $9^2 = 81 = 6 \cdot 12 + 9$, yani $9$ bir idempotenttir. $9R = \{0, 9, 6, 3\}$ modülü $4$ mertebeli devirlidir ve $R \to 9R$, $r \mapsto 9r$ dönüşümünün çekirdeği $\{0, 4, 8\} = 4R$'dir, bu yüzden $9R \cong R/4R \cong \mathbb{Z}/4$. @eq:proj-ring-split gereğince $R$'nin direkt toplam terimidir, yani $\mathbb{Z}/4$, $\mathbb{Z}/12$ üzerinde projektiftir.
3. Hayır. @exr:proj-z2-z4 içindeki gibi, $R \to \mathbb{Z}/2$ indirgemesinin bir kesiti $s$ için $2s(1) = 0$, yani $s(1) \in \{0, 6\}$ ve bu çifttir. Dolayısıyla dizi parçalanmaz.
:::

::: solution exr:proj-zn-not-projective
1. $\mathbb{Z} \to \mathbb{Z}/n$ için bir kesit $s$, $\mathbb{Z}$ içinde $ns(1) = s(0) = 0$ sağlar, yani $s(1) = 0$ ve $p(s(1)) = 0 \neq 1$. Dizi parçalanmaz.
2. $\mathbb{Z}/n$, $1$ ile üretilir. Projektif olsaydı @thm:proj-pid-free gereğince serbest, yani $\mathbb{Z}^r$'ye izomorf olurdu. Ama $\mathbb{Z}/n$ sonludur ve sıfır değildir, $\mathbb{Z}^r$ ise $0$ ya da sonsuzdur.
3. $f: \mathbb{Z}/n \to \mathbb{Z}$ için $nf(1) = f(0) = 0$, yani $f = 0$. Birim dönüşümün bir kaldırması $g$ için $pg = \mathrm{id}$ olurdu, ama $g = 0$ ve $\mathrm{id} \neq 0$.
:::

::: solution exr:proj-trace-rank
1. $e^2$'nin satırları $(1, 0, 2)e = (1, 0, 2)$, $(0, 1, 3)e = (0, 1, 3)$ ve $0$'dır. Yani $e^2 = e$, $\operatorname{tr} e = 2$ ve @prop:proj-trace-rank ile öngörüldüğü gibi $e$'nin rankı $2$'dir.
2. $(1, 0, 0)$, $(0, 1, 0)$ ve $(2, 3, 0)$ sütunları, görüntü olan $v_3 = 0$ düzlemini gerer. Çekirdek $v_1 + 2v_3 = 0$ ve $v_2 + 3v_3 = 0$ ile verilir, yani $(-2, -3, 1)$ ile gerilen doğrudur.
3. $g$'nin sütunları $(1, 0, 0)$, $(0, 1, 0)$ ve $(-2, -3, 1)$ olsun: görüntünün bir tabanı ve ardından çekirdeğin bir tabanı. Determinantı $1$'dir ve $eg$'nin sütunları $(1, 0, 0)$, $(0, 1, 0)$ ve $0$'dır, yani $g \operatorname{diag}(1, 1, 0)$.
4. İndirgeme $\begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{pmatrix}$ matrisidir. $e^2 = e$ eşitliğini $2$ modülünde indirgemek bunun idempotent olduğunu gösterir. İzi $\mathbb{F}_2$ içinde $2 = 0$'dır ve rankı $2$'dir.
:::

::: solution exr:proj-sum-projective
1. @prop:proj-crt-summands gereğince $3R \oplus 4R = R$ ve bu, rankı $1$ olan serbest bir modüldür.
2. @prop:proj-direct-sum gereğince bunun için $\mathbb{Z}/2$'nin projektif olması gerekirdi, ama değildir, bkz. @exr:proj-zn-not-projective.
3. @prop:proj-columns gereğince $S \cong V^2 = V \oplus V$.
:::

::: solution exr:proj-rank-one-q
1. $e$, rankı $1$ olan bir idempotent ise @prop:proj-trace-rank gereğince $\operatorname{tr} e = 1$, yani $d = 1 - a$ ve rank $2$'den küçük olduğu için $\det e = 0$. Böylece $a(1 - a) - bc = 0$. Tersine, $d = 1 - a$ ve $a(1 - a) = bc$ ise $\operatorname{tr} e = 1$ ve $\det e = 0$ olur ve ipucundaki özdeşlik $e^2 - e = 0$ der. $\det e = 0$ ve $e \neq 0$ olduğundan rankı $1$'dir.
2. $a = 0$ ile: $d = 1$ ve $bc = 0$. Yani idempotentler, $b \in \mathbb{Q}$ için $\begin{pmatrix} 0 & b \\ 0 & 1 \end{pmatrix}$ ve $c \in \mathbb{Q}$ için $\begin{pmatrix} 0 & 0 \\ c & 1 \end{pmatrix}$ matrisleridir.
3. Rankları aynıdır, bu yüzden @prop:proj-trace-rank gereğince eşleniktirler. $f = \begin{pmatrix} 0 & 1 \\ 0 & 1 \end{pmatrix}$ için görüntü $(1, 1)$ ile, çekirdek $(1, 0)$ ile gerilir. $g = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ ile $fg$'nin sütunları $(1, 1)$ ve $0$'dır, yani $fg = g\operatorname{diag}(1, 0)$.
:::

::: solution exr:proj-q-not-projective
$F$, $(b_j)$ üzerinde serbest olsun ve $F = i(\mathbb{Q}) \oplus Q'$ ile $i$ birebir olsun. Bu durumda $i(1) = \sum c_j b_j \neq 0$, yani bir $c_j \in \mathbb{Z}$ sıfırdan farklıdır. Her $t$ için $i(1) = 2^t i(2^{-t})$ ve $i(2^{-t})$'nin koordinatları tam sayıdır, bu yüzden $2^t$ her $t$ için $c_j$'yi böler. Bu, $c_j \neq 0$ için imkânsızdır. Demek ki $\mathbb{Q}$, serbest bir modülün direkt toplam terimi değildir ve @thm:proj-equivalent gereğince projektif değildir.
:::

::: solution exr:proj-triangular
1. $e_{11}$ ve $e_{22}$ idempotenttir ve $e_{11} + e_{22} = 1$, bu yüzden $e = e_{11}$ ile @eq:proj-ring-split, $R = Re_{11} \oplus Re_{22}$ verir. $ae_{jj}$ çarpımı $a$'nın $j$ numaralı sütununu korur. Üst üçgen bir matrisin ilk sütununda yalnızca $(1, 1)$ elemanı vardır, bu yüzden $Re_{11}$, $\begin{pmatrix} x & 0 \\ 0 & 0 \end{pmatrix}$ matrislerinin kümesidir ve boyutu $1$'dir. $Re_{22}$ ise $\begin{pmatrix} 0 & y \\ 0 & z \end{pmatrix}$ matrislerinin kümesidir ve boyutu $2$'dir.
2. $R$'nin boyutu $3$'tür, bu yüzden serbest bir modülün boyutu $3$'ün katıdır. $1$ de $2$ de değildir. Toplam terimlerinin boyutları farklıdır, bu yüzden izomorf değillerdir.
3. $q\begin{pmatrix} 0 & y \\ 0 & z \end{pmatrix} = z$ olsun. $\begin{pmatrix} a & b \\ 0 & d \end{pmatrix}\begin{pmatrix} 0 & y \\ 0 & z \end{pmatrix} = \begin{pmatrix} 0 & ay + bz \\ 0 & dz \end{pmatrix}$ olduğundan $q$, $R$-doğrusaldır ve örtendir. $s$ bir kesit olsun. Bu durumda $v = s(1)$ için $q(v) = 1$, yani bir $y$ için $v = \begin{pmatrix} 0 & y \\ 0 & 1 \end{pmatrix}$. $e_{12} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ için $d = 0$'dır, yani $S_2$ üzerinde $0$ olarak etki eder ve $e_{12}v = s(e_{12} \cdot 1) = 0$. Ama $e_{12}v = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \neq 0$. Dolayısıyla $q$'nun kesiti yoktur ve $S_2$ projektif değildir.
:::

::: solution exr:proj-length-two
1. $(a_1\ a_2)(-a_2, a_1) = 0$. $a_1u + a_2v = 0$ ve $t = b_1v - b_2u$ olsun. Bu durumda $ta_1 = a_1b_1v - b_2a_1u = a_1b_1v + a_2b_2v = v$ ve $-ta_2 = -b_1a_2v + a_2b_2u = a_1b_1u + a_2b_2u = u$. Yani $(u, v) = t(-a_2, a_1)$. $t(-a_2, a_1) = 0$ ise $t = t(a_1b_1 + a_2b_2) = 0$. Yani $(-a_2, a_1)$ bir tabandır.
2. Determinantı $a_1b_1 + a_2b_2 = 1$ bir tersinir elemandır, bu yüzden matris tersinirdir.
3. $(1 + x) \cdot 1 + x \cdot (-1) = 1$, yani $b = (1, -1)$. Çekirdeğin tabanı $(-x, 1 + x)$'tir ve satır, determinantı $1$ olan $\begin{pmatrix} 1 + x & x \\ 1 & 1 \end{pmatrix}$ matrisinin ilk satırıdır.
:::

::: solution exr:proj-resolve-z4
1. $\mathbb{Z}/4$ üzerinde $2$ ile çarpmanın çekirdeği $\{0, 2\}$, görüntüsü $\{0, 2\}$'dir ve $R \to \mathbb{Z}/2$ indirgemesinin çekirdeği de $\{0, 2\}$'dir. Yani dizi her yerde tamdır.
2. $0 \to R^{n_t} \to \cdots \to R^{n_0} \to \mathbb{Z}/2 \to 0$ tam olsun. Mertebeler $4^{n_i}$ ve $2$'dir ve @lem:exsq-alternating-product bunların dönüşümlü çarpımının $1$ olduğunu söyler. Bu çarpım, $c \in \mathbb{Z}$ için $2^{\pm 1} \cdot 4^c = 2^{2c \pm 1}$ biçimindedir ve $2c \pm 1$ tek sayı olduğundan asla $1$ olmaz.
:::

::: solution exr:proj-compute-ideal
1. $v = c + d\sqrt{-5}$ ve $u = u_1 + u_2\sqrt{-5}$ ise $3u + (1 + \sqrt{-5})v$ için $a - b = 3(u_1 - u_2) - 6d$ olur, yani $a \equiv b \pmod 3$. Tersine, $a + b\sqrt{-5} = b(1 + \sqrt{-5}) + (a - b)$ ve $3 \mid a - b$.
2. $x = 3u + (1 + \sqrt{-5})v$ için $\tfrac{-1 + \sqrt{-5}}{3}x = (-1 + \sqrt{-5})u - 2v \in R$, çünkü $(1 + \sqrt{-5})(-1 + \sqrt{-5}) = -6$. Sonra $\psi\varphi(x) = 3x + (1 + \sqrt{-5})\tfrac{-1 + \sqrt{-5}}{3}x = 3x - 2x = x$.
3. Sütunlar $\varphi(3) = (3, -1 + \sqrt{-5})$ ve $\varphi(1 + \sqrt{-5}) = (1 + \sqrt{-5}, -2)$'dir, yani $e = \begin{pmatrix} 3 & 1 + \sqrt{-5} \\ -1 + \sqrt{-5} & -2 \end{pmatrix}$. $e^2$'nin elemanları $9 - 6 = 3$, $(3 - 2)(1 + \sqrt{-5})$, $(3 - 2)(-1 + \sqrt{-5})$ ve $-6 + 4 = -2$'dir, yani $e^2 = e$ ve $\operatorname{tr} e = 1$. `TestIdealThree` bunları ve rank $1$'i kontrol eder.
4. $e = 1 - e_I$ ve burada $e_I$, @eq:proj-ideal-idempotent matrisidir. Yani $e$'nin görüntüsü olan $\varphi(Q) \cong Q$, $1 - e_I$'nın görüntüsüdür. Bu da @eq:proj-psi-phi içindeki $\psi$ dönüşümünün çekirdeğidir ve @thm:proj-ideal-not-free gereğince $I$'ya izomorftur. Dolayısıyla, @exr:proj-ideal-three içinde elle gösterildiği gibi, $Q \cong I$ olur.
:::

::: solution exr:proj-lean-projective
İki serbest modülün çarpımı serbesttir ve Mathlib bunu bir örnek olarak içerir. `Module.Projective.of_free` örneği onu projektif yapar ve `infer_instance` zinciri bulur.

```lean
example : Module.Projective ℤ (ℤ × ℤ) := by
  infer_instance
```
:::

::: solution exr:proj-dual-basis
$P$ projektif olsun. $(b_j)_{j \in J}$ tabanlı serbest bir $F$ modülü ve örten bir $\psi: F \to P$ dönüşümü seçin. $\varphi$, @thm:proj-equivalent içindeki biçim 2 gereğince var olan bir kesit olsun. $x_j = \psi(b_j)$ alın ve $f_j(x)$, $\varphi(x)$'in $j$. koordinatı olsun. Her $f_j$ bir homomorfizmadır, $\varphi(x)$'in yalnızca sonlu sayıda koordinatı sıfırdan farklıdır ve $x = \psi\varphi(x) = \psi\bigl(\sum f_j(x)b_j\bigr) = \sum f_j(x)x_j$.

Tersine, $\psi: R^{(J)} \to P$, $b_j$'yi $x_j$'ye göndersin ve $\varphi(x) = \sum f_j(x)b_j$ olsun. Bu durumda $\varphi$ bir homomorfizmadır ve $\psi\varphi(x) = x$, yani $P$ serbest bir modülün direkt toplam terimidir ve projektiftir.

$I$ için @eq:proj-psi-phi, $x_1 = 2$, $x_2 = 1 + \sqrt{-5}$, $f_1(x) = -x$ ve $f_2(x) = \tfrac{1 - \sqrt{-5}}{2}x$ verir ve gerçekten $-2x + 3x = x$.
:::

::: solution exr:proj-ideal-three
1. Bir üreteç $\alpha$, $3$'ü ve $1 + \sqrt{-5}$'i böler, bu yüzden normu $N(3) = 9$'u ve $N(1 + \sqrt{-5}) = 6$'yı böler, yani $3$'ü böler. Hiçbir elemanın normu $a^2 + 5b^2 = 3$ değildir ve normu $1$ olan eleman $\pm 1$'dir. @exr:proj-compute-ideal gereğince bu $Q$ içinde değildir, çünkü $1 \not\equiv 0 \pmod 3$.
2. $\lambda = \tfrac{1 + \sqrt{-5}}{2}$ olsun. Bu durumda $\lambda \cdot 2 = 1 + \sqrt{-5}$ ve $\lambda(1 + \sqrt{-5}) = \tfrac{-4 + 2\sqrt{-5}}{2} = -2 + \sqrt{-5}$ ve ikisi de $Q$ içindedir. Yani $\lambda I = (1 + \sqrt{-5}, -2 + \sqrt{-5})$, $Q$ içinde yer alır ve $(1 + \sqrt{-5}) - (-2 + \sqrt{-5}) = 3$ değerini içerir, dolayısıyla $\lambda I = Q$. $\mathbb{Q}(\sqrt{-5})$ cismi içinde $\lambda \neq 0$ ile çarpma birebir ve $R$-doğrusaldır, bu yüzden $I \cong Q$.
3. $Q \cong I$ ve @thm:proj-ideal-not-free gereğince $I$ projektiftir ve serbest değildir.
:::

::: solution exr:proj-not-projective-m
1. $R^n/\mathfrak{m}R^n = (R/\mathfrak{m})^n = k^n$. $\mathfrak{m}$ ideali $k$ üzerinde $i + j \geq 1$ olan $x^iy^j$ tek terimlileriyle gerilir, $\mathfrak{m}^2 = (x^2, xy, y^2)$ ise $i + j \geq 2$ olanlarla gerilir. Yani $x$ ve $y$'nin görüntüleri $\mathfrak{m}/\mathfrak{m}^2$'nin bir tabanıdır.
2. $\mathfrak{m}(M \oplus N) = \mathfrak{m}M \oplus \mathfrak{m}N$ ve bölüm dönüşümü her bileşende çalışır.
3. @thm:proj-koszul gereğince $0 \to R \xrightarrow{d_2} R^2 \xrightarrow{d_1} \mathfrak{m} \to 0$ tamdır, çünkü $d_1$, $\ker \varepsilon = \mathfrak{m}$ üzerine örtendir. $\mathfrak{m}$ projektif olsaydı bu dizi biçim 2 gereğince parçalanırdı, yani $R^2 \cong \mathfrak{m} \oplus R$ olurdu. Madde 1 ve madde 2 gereğince indirgemeden sonra boyutlar $2 = 2 + 1$ verirdi. Demek ki $\mathfrak{m}$ projektif değildir.
:::

::: solution exr:proj-conjugate
1. $\alpha: R^n e \to R^n f$ ve $\beta: R^n(1 - e) \to R^n(1 - f)$ izomorfizma olsun ve $\theta(u) = \alpha(ue) + \beta(u(1 - e))$ alın. @thm:proj-idempotent içindeki madde 2 gereğince $R^n = R^n e \oplus R^n(1 - e) = R^n f \oplus R^n(1 - f)$, bu yüzden $\theta$ birebir örtendir. $R^n$ sol modülünün bir endomorfizmasıdır, yani bir $g \in M_n(R)$ için $\theta(u) = ug$ (@thm:lmod-end-free) ve aynı biçimde $\theta^{-1}(u) = uh$. Sonra her $u$ için $ugh = uhg = u$, yani $gh = hg = 1$.
2. $ueg = \theta(ue) = \alpha(ue)$, $R^n f$ içindedir, bu yüzden $uegf = ueg$. Ayrıca $u(1 - e)g = \beta(u(1 - e))$, $R^n(1 - f)$ içindedir, bu yüzden $u(1 - e)gf = 0$. Toplarsak her $u$ için $ugf = ueg$, yani $gf = eg$ ve $f = g^{-1}eg$.
3. Bir cisim üzerinde rankı $r$ olan $e$ ve $f$ idempotentlerinin görüntülerinin boyutu $r$, tümleyenlerinin boyutu $n - r$'dir ve aynı boyutlu vektör uzayları izomorftur. Yani madde 2 gereğince $e$ ve $f$ eşleniktir. Eşlenik matrislerin rankı aynıdır.
:::

::: solution exr:proj-kaplansky
1. $M \neq 0$ olsun ve $n \geq 1$ en küçük olacak biçimde $m_1, \dots, m_n$ üreteçlerini alın. $m_1 \in \mathfrak{m}M$ olduğundan ve $M$'nin her elemanı $m_i$'lerin bir bileşimi olduğundan, bütün $r_i$'ler $\mathfrak{m}$ içinde olmak üzere $m_1 = r_1m_1 + \cdots + r_nm_n$ yazılır. $1 - r_1$ tersinir olmasaydı $\mathfrak{m}$ içinde olurdu ve $1 = r_1 + (1 - r_1)$ de öyle olurdu. Yani $1 - r_1$ tersinirdir ve $m_1 = (1 - r_1)^{-1}(r_2m_2 + \cdots + r_nm_n)$. O zaman $m_2, \dots, m_n$, $M$'yi üretir ve bu $n$'nin seçimine aykırıdır.
2. $N = Rx_1 + \cdots + Rx_n$ olsun. $x_i$'lerin görüntüleri $P/\mathfrak{m}P$'yi gerdiği için $P = N + \mathfrak{m}P$. Yani $M = P/N$ sonlu üreteçlidir ve $M = \mathfrak{m}M$, dolayısıyla madde 1 gereğince $M = 0$.
3. Madde 2 gereğince $p$ örtendir, bu yüzden @thm:proj-equivalent içindeki biçim 2 gereğince parçalanır ve $K = \ker p$ için $R^n \cong P \oplus K$. $K$, $R^n$'nin bir bölüm modülü olarak sonlu üreteçlidir. $\mathfrak{m}$ modülünde indirgemek $k^n \cong P/\mathfrak{m}P \oplus K/\mathfrak{m}K$ verir, yani $n = n + \dim_k K/\mathfrak{m}K$. Böylece $K = \mathfrak{m}K$, madde 1 gereğince $K = 0$ ve $p$ bir izomorfizmadır.
4. $\mathbb{Z}/4$ içinde tersinir olmayanlar $0$ ve $2$'dir ve $2\mathbb{Z}/4$ idealini oluşturur. $k[x]/(x^2)$ içinde $a \neq 0$ olan $a + bx$ elemanının tersi $a^{-1} - a^{-2}bx$'tir, yani tersinir olmayanlar $bx$ elemanlarıdır ve $kx$ idealini oluşturur. $\mathbb{Z}/2$ tek bir elemanla üretilir, bu yüzden $\mathbb{Z}/4$ üzerinde projektif olsaydı serbest olurdu ve $4^n$ elemanı olurdu. Oysa $2$ elemanı vardır.
:::

::: solution exr:proj-unimodular-completion
1. Sütunlar üzerinde etki edin. $gv$'nin ilk koordinatı $a_1v_1 + \cdots + a_nv_n$'dir, bu yüzden $\ker a = \{v : gv \in Re_2 \oplus \cdots \oplus Re_n\} = g^{-1}(Re_2 \oplus \cdots \oplus Re_n)$. $g^{-1}$ bir izomorfizma olduğundan $\ker a$, $g^{-1}e_2, \dots, g^{-1}e_n$ tabanıyla serbesttir.
2. Madde 1 gereğince @prop:proj-sphere içindeki $K$ modülü serbest olurdu, ama değildir.
3. Son satır boyunca açın: determinant $a_1b_1 - a_2(-b_2) = a_1b_1 + a_2b_2 = 1$.
4. $a \cdot b = 1$ olsun. Bu durumda @eq:proj-unimodular gereğince $R^n = \ker a \oplus Rb$. Yani $\ker a$ sonlu üreteçli ve projektiftir, @thm:proj-quillen-suslin gereğince serbesttir ve değişmeli halkaların değişmez taban sayısı olduğu için (@cor:lmod-ibn-commutative) rankı $n - 1$'dir. $v_2, \dots, v_n$ bir taban olsun ve $h$'nin sütunları $b, v_2, \dots, v_n$ olsun. Bunlar $R^n$'nin bir tabanını oluşturur, yani $h$ tersinirdir ve $ah = (1, 0, \dots, 0)$. Dolayısıyla $a$, $h^{-1}$'in ilk satırıdır.
:::
