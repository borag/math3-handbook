---
title: "Hochschild kohomolojisi"
source: content/A10-homological-algebra/07-lie-hochschild/06-lieh-hochschild.md
source_hash: "909559a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çift modüller

$A$, $k$ üzerinde bir cebir olsun. Bir *$A$-çift modülü*, $A$'nın bir sol ve bir sağ etkisiyle birlikte, $(am)b = a(mb)$ olan bir $M$ vektör uzayıdır. $k$'nin iki etkisi uyuşur. Örneğin $A$ bir çift modüldür; $M$ ve $N$ sol modülleri için $(afb)(m) = a f(bm)$ ile $\operatorname{Hom}_k(M, N)$ de öyledir. Şunu koyun:
$$ A^e = A \otimes_k A^{\mathrm{op}} , $$ {#eq:lieh-enveloping-algebra}
buna **birleşmeli cebirin zarf cebiri** (enveloping algebra of an associative algebra) denir; buradaki cebir $A$'dır. Bir çift modül, $(a \otimes b)m = amb$ ile, bir sol $A^e$-modülü ile aynı şeydir.

$M$ çift modülü için $C^n(A, M) = \operatorname{Hom}_k(A^{\otimes n}, M)$, $n$-doğrusal dönüşümlerin uzayı olsun ve şunu koyun:
$$ \begin{aligned} (bf)(a_1, \dots, a_{n+1}) = {} & a_1 f(a_2, \dots, a_{n+1}) + \sum_{i=1}^{n} (-1)^i f(\dots, a_ia_{i+1}, \dots) \\ & + (-1)^{n+1} f(a_1, \dots, a_n)\,a_{n+1} . \end{aligned} $$ {#eq:lieh-b}

::: definition def:lieh-hochschild (Hochschild kohomolojisi) {lean="none: Mathlib has no Hochschild cohomology"}
$A$'nın $M$'de değerli **Hochschild kompleksi** (Hochschild complex), $b$ diferansiyeliyle $C^\bullet(A, M)$'dir. Bunun kohomolojisi $HH^n(A, M)$ **Hochschild kohomolojisi**dir (Hochschild cohomology). $HH^n(A, A)$ için $HH^n(A)$ yazarız.
:::

$n = 0$ için formül $(bm)(a) = am - ma$'dır. $n = 1$ ve $n = 2$ için şunlar elde edilir:
$$ \begin{aligned} (bf)(a_1, a_2) &= a_1f(a_2) - f(a_1a_2) + f(a_1)a_2 , \\ (bf)(a_1, a_2, a_3) &= a_1f(a_2, a_3) - f(a_1a_2, a_3) + f(a_1, a_2a_3) - f(a_1, a_2)a_3 . \end{aligned} $$ {#eq:lieh-b-low}
İkinci satır, açılıştaki @eq:lieh-opening-cocycle koşuludur.

::: theorem thm:lieh-ext (Hochschild kohomolojisi Ext'tir) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
$b^2 = 0$'dır ve her $n$ için $HH^n(A, M) \cong \operatorname{Ext}^n_{A^e}(A, M)$'dir.
:::

::: proof
$B_n = A \otimes_k A^{\otimes n} \otimes_k A$ olsun; bu, $\omega$, $A^{\otimes n}$'nin bir tabanını dolaşmak üzere, tabanı $1 \otimes \omega \otimes 1$ olan serbest bir $A^e$-modülüdür. $B_n \to B_{n-1}$'i şöyle tanımlayın:
$$ b'(a_0 \otimes \dots \otimes a_{n+1}) = \sum_{i=0}^{n} (-1)^i a_0 \otimes \dots \otimes a_ia_{i+1} \otimes \dots \otimes a_{n+1} , $$ {#eq:lieh-bar}
ve $b'\colon B_0 \to A$ çarpım olmak üzere $B_{-1} = A$ koyun. Bu dönüşümler $A^e$ üzerinde doğrusaldır. $s(\omega) = 1 \otimes \omega$ olsun. $b's(\omega)$'da $i = 0$ terimi $\omega$'dır ve ötekiler $-sb'(\omega)$'dır. Demek ki $b's = 1 - sb'$'dür. Buradan
$$ b'^2s = b'(1 - sb') = b' - (1 - sb')b' = sb'^2 . $$
Çarpım birleşmeli olduğundan $B_1$ üzerinde $b'^2 = 0$'dır. $s(\omega)$ elemanları $B_{n+1}$'i bir sol $A$-modülü olarak üretir, dolayısıyla tümevarımla bütün derecelerde $b'^2 = 0$'dır. $b's + sb' = 1$ eşitliği bir büzmedir, dolayısıyla $B \to A$, $A$'nın serbest $A^e$-modülleriyle bir çözülümüdür.

$A^e$-doğrusal bir $B_n \to M$ dönüşümü, doğrusal bir $f\colon A^{\otimes n} \to M$ dönüşümü ile aynı şeydir. Bunun $b'$ ile bileşkesi, $1 \otimes a_1 \otimes \dots \otimes a_{n+1} \otimes 1$'de, @eq:lieh-b formülüdür. Demek ki işaretsiz olarak $C^\bullet(A, M) = \operatorname{Hom}_{A^e}(B_\bullet, M)$'dir ve @eq:exto-epsilon içindeki $\varepsilon_n$ işaretleri kohomolojiyi değiştirmez.
:::

$0$ derecesindeki bir sınıf, her $a$ için $am = ma$ olan bir $m$ elemanıdır. Demek ki $HH^0(A)$, $A$'nın merkezidir. $1$ dereceli bir koçevrim, şu eşitliği sağlayan doğrusal bir $D\colon A \to M$ dönüşümüdür ve buna **çift modüle türetme** (derivation into a bimodule) denir:
$$ D(ab) = a D(b) + D(a) b . $$ {#eq:lieh-leibniz}
$a \mapsto am - ma$ kosınırları iç türetmelerdir. Demek ki Lie cebirlerindeki gibi $HH^1(A, M)$, türetmeler uzayının iç türetmelere göre bölüm uzayıdır.

## Ayrılabilir cebirler

::: definition def:lieh-separable (Ayrılabilir cebir) {lean="none: the definition is left to a later pass, with the results that use it"}
$A$ projektif bir $A^e$-modülü ise $A$ cebirine $k$ üzerinde bir **ayrılabilir cebir** (separable algebra) denir. $A$ ayrılabilirdir de deriz.
:::

::: theorem thm:lieh-separable (Ayrılabilir cebirler) {lean="none: the statement uses separable algebras, which Mathlib does not have"}
Aşağıdaki koşullar birbirine denktir.

1. $A$ ayrılabilirdir.
2. $A \otimes_k A$'nın, $\sum_i u_iv_i = 1$ ve her $a \in A$ için $ap = pa$ olan bir $p = \sum_i u_i \otimes v_i$ elemanı vardır. Burada $a(u \otimes v) = au \otimes v$ ve $(u \otimes v)a = u \otimes va$'dır.
3. Bütün $M$ çift modülleri ve bütün $n \geq 1$ için $HH^n(A, M) = 0$'dır.
4. Bütün $M$ çift modülleri için $HH^1(A, M) = 0$'dır.
:::

::: proof
$\mu\colon A \otimes_k A \to A$ çarpım olsun. Bu, çift modüllerin örten bir homomorfizmasıdır ve $A \otimes_k A$, $A^e$ üzerinde serbesttir.

*1'den 3* ve *3'ten 4*, @thm:lieh-ext teoreminden çıkar.

*4'ten 2.* $I = \ker \mu$ olsun; bu bir çift modüldür. $D(a) = 1 \otimes a - a \otimes 1$ dönüşümü $I$'ya bir türetmedir, çünkü $aD(b) + D(a)b = a \otimes b - ab \otimes 1 + 1 \otimes ab - a \otimes b$'dir. 4\. madde gereğince $D(a) = aq - qa$ olan bir $q \in I$ vardır. $p = 1 \otimes 1 + q$ koyun. O zaman $\mu(p) = 1$ ve $ap - pa = a \otimes 1 - 1 \otimes a + D(a) = 0$'dır.

*2'den 1.* $s(a) = ap$ olan $s\colon A \to A \otimes_k A$ dönüşümü çift modüllerin bir homomorfizmasıdır ve $\mu s = 1$'dir. Demek ki $A$, serbest bir $A^e$-modülünün bir direkt toplam terimidir.
:::

::: example ex:lieh-separable (Ayrılabilir olan ve olmayan)
1. $A = M_n(k)$ için $p = \sum_i E_{i1} \otimes E_{1i}$ alın. O zaman $\sum_i E_{i1}E_{1i} = 1$ ve $E_{ab}p = E_{a1} \otimes E_{1b} = pE_{ab}$'dir. Demek ki $M_n(k)$ ayrılabilirdir.
2. $A$ ve $B$, $p$ ve $p'$ elemanlarıyla ayrılabilir ise $A \times B$, $p + p'$ ile ayrılabilirdir. Demek ki her $M_{n_1}(k) \times \dots \times M_{n_r}(k)$ ayrılabilirdir.
3. $G$, mertebesi $k$'de $0$ olmayan sonlu bir grup olsun. O zaman $p = |G|^{-1}\sum_g g \otimes g^{-1}$, $k[G]$'nin ayrılabilir olduğunu gösterir.
4. $k$'nin karakteristiği $p$ olsun ve $t \in k$'nin $k$'de $p$. dereceden kökü olmasın. O zaman $K = k[x]/(x^p - t)$ bir cisimdir. $d/dx$ türevi $x^p - t$'yi $0$'a götürür, dolayısıyla $K$'nin bir türetmesidir. $0$ değildir, dolayısıyla iç türetme değildir. Demek ki $K$ ayrılabilir değildir.
:::

::: proposition prop:lieh-separable-semisimple (Ayrılabilir cebirler yarı basittir) {lean="none: the statement uses separable algebras, which Mathlib does not have"}
Ayrılabilir bir cebir yarı basit bir halkadır. $k$ cebirsel kapalı ise sonlu boyutlu her yarı basit cebir ayrılabilirdir.
:::

::: proof
$N$, bir $L$ sol $A$-modülünün bir alt modülü olsun ve $r\colon L \to N$, $n \in N$ için $r(n) = n$ olan doğrusal bir dönüşüm olsun. $p$, @thm:lieh-separable içindeki gibi olmak üzere $r'(l) = \sum_i u_i r(v_il)$ koyun. $ap = pa$ eşitliği $r'(al) = a r'(l)$ verir. $n \in N$ için $r'(n) = \sum_i u_iv_in = n$'dir. Demek ki modüller olarak $L = N \oplus \ker r'$'dür ve $A$ yarı basittir. İkinci iddia @cor:artw-closed ve @ex:lieh-separable sonuçlarından çıkar.
:::

Bu, Maschke teoreminin ispatındaki ortalama almadır [@maschke1899]; grup üzerinden toplamın yerini $p$ almıştır. İkinci iddia bütün mükemmel $k$ cisimleri için, özel olarak karakteristiği $0$ olan bütün cisimler ve bütün sonlu cisimler için geçerlidir [@weibel1994, Bölüm 9]. Yukarıdaki örneğin 4. maddesi, bu koşul olmadan iddianın bozulduğunu gösterir.

::: check chk:lieh-hochschild
1. $m \in C^0(A, M)$ için $b^2 = 0$ olduğunu doğrulayın.
2. $n = 0$ için $\operatorname{Ext}^n_A(M, N) \cong HH^n(A, \operatorname{Hom}_k(M, N))$ olduğunu gösterin.
3. $HH^1(k \times k)$'yi @eq:lieh-leibniz eşitliğinden hesaplayın.
:::
