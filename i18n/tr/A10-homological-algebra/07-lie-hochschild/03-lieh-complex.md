---
title: "Chevalley-Eilenberg kompleksi"
source: content/A10-homological-algebra/07-lie-hochschild/03-lieh-complex.md
source_hash: "98467883"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Değişmezler ve türetilmiş funktörleri

$\mathfrak{g}$, boyutu sonlu bir $n$ sayısı olan bir Lie cebiri ve $M$ bir $\mathfrak{g}$-modülü olsun. $M$'nin *değişmezler*i şunlardır:
$$ M^{\mathfrak{g}} = \{m \in M : xm = 0 \text{, şunların her biri için: } x \in \mathfrak{g}\} = \operatorname{Hom}_{U(\mathfrak{g})}(k, M) . $$ {#eq:lieh-invariants}
$M \mapsto M^{\mathfrak{g}}$ funktörü soldan tamdır.

::: definition def:lieh-cohomology (Lie cebiri kohomolojisi) {lean="none: Mathlib has the Chevalley Eilenberg cochains in low degrees, but not Lie algebra cohomology in all degrees as Ext"}
$\mathfrak{g}$'nin $M$'de değerli **Lie cebiri kohomolojisi** (Lie algebra cohomology), $q \geq 0$ için $H^q(\mathfrak{g}, M) = \operatorname{Ext}^q_{U(\mathfrak{g})}(k, M)$'dir; bunlar değişmezlerin sağ türetilmiş funktörleridir.
:::

Onu hesaplamak için $k$'nin $U = U(\mathfrak{g})$ üzerinde bir projektif çözülümüne ihtiyacımız var. $\mathfrak{g}$ değişmeli ve tabanı $x_1, \dots, x_n$ ise $U = k[x_1, \dots, x_n]$'dir ve $U \otimes \Lambda^\bullet(\mathfrak{g})$ Koszul kompleksi bir serbest çözülümdür (@thm:exto-koszul-regular). Genel bir $\mathfrak{g}$ için tek bir düzeltme yeter. $V_q = U \otimes_k \Lambda^q(\mathfrak{g})$ koyun ve şunu tanımlayın:
$$ \begin{aligned} d(u \otimes x_1 \wedge \dots \wedge x_q) = {} & \sum_{i} (-1)^{i+1} ux_i \otimes x_1 \wedge \dots \widehat{x_i} \dots \wedge x_q \\ & + \sum_{i<j} (-1)^{i+j} u \otimes [x_i, x_j] \wedge x_1 \wedge \dots \widehat{x_i} \dots \widehat{x_j} \dots \wedge x_q . \end{aligned} $$ {#eq:lieh-ce-d}
Şapka, çarpanın atıldığını gösterir. Komşu iki $x_i$ ve $x_{i+1}$ birbirine eşitse sağdaki terimler $0$'dır ya da ikişer ikişer birbirini götürür, dolayısıyla $d$, $\Lambda^q(\mathfrak{g})$ üzerinde iyi tanımlıdır. $d$, sol $U$-modüllerinin bir homomorfizmasıdır. @fig:lieh-complex $n = 3$ için terimleri gösterir.

::: figure fig:lieh-complex {fig=a10-lieh-complex width=0.95}
Tabanı $x, y, z$ olan bir Lie cebirinin kompleksi. Her ok, dış çarpımdan tek bir çarpan çıkarır ve onu $U$'ya koyar. Kesikli ok, $[x, y] = z$ parantezinden gelen düzeltmedir. Öteki parantezler $0$'dır.
:::

::: lemma lem:lieh-homotopy (İki operatör) {lean="none: the statement uses Lie algebra cohomology as Ext over the enveloping algebra, which Mathlib does not have"}
$y \in \mathfrak{g}$ için $e_y(u \otimes \omega) = u \otimes y \wedge \omega$ ve $L_y(u \otimes \omega) = uy \otimes \omega - u \otimes \operatorname{ad}_y\omega$ olsun; burada $\operatorname{ad}_y(x_1 \wedge \dots \wedge x_q) = \sum_j x_1 \wedge \dots \wedge [y, x_j] \wedge \dots \wedge x_q$'dur. O zaman şu eşitlikler sağlanır:
$$ de_y + e_yd = L_y, \qquad dL_y = L_yd, \qquad d^2 = 0 . $$ {#eq:lieh-cartan}
:::

::: proof
$d(u \otimes y \wedge \omega)$'da $y$ çarpanı ilk sırada durur. Onu $U$'ya taşıyan terim $uy \otimes \omega$'dır. $[y, x_j]$ parantezli terimlerin işareti $(-1)^{1 + (j+1)} = (-1)^j$'dir ve toplamları $-u \otimes \operatorname{ad}_y\omega$'dır. Bütün öteki terimlerde $y$ kalır ve her indis $d(u \otimes \omega)$'dakinden bir büyüktür. Birinci toplamın işaretleri değişir, ama $(-1)^{i+j}$'de değişiklik olmaz. Bu son terimlerde $[x_i, x_j]$, $y$'den önce durur ve $y$'yi öne taşımak yine $-1$ verir. Demek ki toplamları $-e_yd(u \otimes \omega)$'dır. Bu, birinci eşitliktir.

Doğrudan bir hesap, ikincisi için Jacobi özdeşliğiyle, şunu verir:
$$ L_ye_z - e_zL_y = -e_{[y,z]}, \qquad L_yL_z - L_zL_y = -L_{[y,z]} . $$ {#eq:lieh-operators}
$D = dL_y - L_yd$ koyun. Bu, $V_0$ üzerinde $0$'dır. Birinci eşitlik ve @eq:lieh-operators gereğince
$$ \begin{aligned} De_z &= d(e_zL_y - e_{[y,z]}) - L_y(L_z - e_zd) \\ &= (L_z - e_zd)L_y - L_{[y,z]} + e_{[y,z]}d - L_yL_z + (e_zL_y - e_{[y,z]})d \\ &= (L_zL_y - L_yL_z - L_{[y,z]}) - e_z(dL_y - L_yd) = -e_zD . \end{aligned} $$
$e_z(u \otimes \omega)$ elemanları $V_{q+1}$'i gerer, dolayısıyla $q$ üzerinden tümevarımla bütün $V_q$'lar üzerinde $D = 0$'dır. O zaman
$$ d^2e_y = d(L_y - e_yd) = L_yd - (L_y - e_yd)d = e_yd^2 , $$
olur ve $V_0$ üzerinde $d^2 = 0$ olduğundan, aynı tümevarımla $d^2 = 0$ çıkar.
:::

::: theorem thm:lieh-resolution (Chevalley-Eilenberg çözülümü) {lean="none: the statement uses Lie algebra cohomology as Ext over the enveloping algebra, which Mathlib does not have"}
$0 \to V_n \xrightarrow{d} \cdots \xrightarrow{d} V_1 \xrightarrow{d} V_0 \xrightarrow{\varepsilon} k \to 0$ kompleksi tamdır. Demek ki $V$, $k$'nin rankı sonlu serbest $U(\mathfrak{g})$-modülleriyle bir çözülümüdür.
:::

::: proof
$F_pV$, $q$ derecesindeki terimleri $F_{p-q} \otimes \Lambda^q(\mathfrak{g})$ olan alt kompleks olsun; burada $F_p \subseteq U$, @eq:lieh-graded içindeki gibidir. $F_pV/F_{p-1}V$'de @eq:lieh-ce-d formülünün ikinci toplamı $0$'dır, çünkü $U$'daki dereceyi artırmaz. @eq:lieh-graded gereğince $F_pV/F_{p-1}V$ komplekslerinin direkt toplamı, $x_1, \dots, x_n$'nin Koszul kompleksinin diferansiyeliyle $k[x_1, \dots, x_n] \otimes \Lambda^\bullet(\mathfrak{g})$'dir. Değişkenler bir düzenli dizidir, dolayısıyla homoloji $0$ derecesinde $k$'dir (@thm:exto-koszul-regular) ve bu $k$, $p = 0$'dan gelir. Demek ki $p \geq 1$ için $F_pV/F_{p-1}V$ asikliktir ve $F_0V = k$'dir. Uzun tam dizi gereğince $p \geq 1$ için $F_{p-1}V \to F_pV$ bir kuazi izomorfizmadır. $V$ kompleksi $F_pV$'lerin birleşimidir, dolayısıyla @prop:lexh-filtered gereğince $k = F_0V \to V$ bir kuazi izomorfizmadır. Buradan $q > 0$ için $H_q(V) = 0$ çıkar. $k \to H_0(V) \xrightarrow{\varepsilon} k$ dönüşümü birim dönüşümdür, dolayısıyla $\varepsilon$, $H_0(V)$ üzerinde bir izomorfizmadır.
:::

## Kozincirler için formül

$U$-doğrusal bir $V_q \to M$ dönüşümü, doğrusal bir $\Lambda^q(\mathfrak{g}) \to M$ dönüşümüdür, yani $\mathfrak{g}$'de $q$ değişkenli, $M$'de değerli alterne bir $f$ dönüşümüdür. $C^q(\mathfrak{g}, M)$ bu dönüşümlerin uzayı olsun. @eq:lieh-ce-d gereğince diferansiyel şu hâle gelir:
$$ \begin{aligned} (df)(x_1, \dots, x_{q+1}) = {} & \sum_{i} (-1)^{i+1} x_i f(\dots \widehat{x_i} \dots) \\ & + \sum_{i<j} (-1)^{i+j} f([x_i, x_j], \dots \widehat{x_i} \dots \widehat{x_j} \dots) . \end{aligned} $$ {#eq:lieh-ce}
Bu komplekse **Chevalley-Eilenberg kompleksi** (Chevalley-Eilenberg complex) $C^\bullet(\mathfrak{g}, M)$ denir ve kohomolojisi $H^\bullet(\mathfrak{g}, M)$'dir. Gruplarda olduğu gibi, işaretsiz kozincirler kullanırız. @eq:exto-epsilon içindeki $f \mapsto \varepsilon_qf$ dönüşümü bunları Bölüm 5'in kozincirleriyle karşılaştırır. Düşük derecelerde, $m \in M$ ve bir ve iki değişkenli $f$ dönüşümleri için:
$$ \begin{aligned} (dm)(x) &= xm, \\ (df)(x, y) &= x f(y) - y f(x) - f([x, y]), \\ (df)(x, y, z) &= x f(y, z) - y f(x, z) + z f(x, y) \\ &\quad - f([x, y], z) + f([x, z], y) - f([y, z], x) . \end{aligned} $$ {#eq:lieh-low}

::: corollary cor:lieh-vanishing (Boyutun üstünde sıfır olma) {lean="none: the statement uses Lie algebra cohomology as Ext over the enveloping algebra, which Mathlib does not have"}
$q > \dim \mathfrak{g}$ için $H^q(\mathfrak{g}, M) = 0$'dır. $\dim M$ sonlu ise $\dim C^q(\mathfrak{g}, M) = \binom{n}{q}\dim M$'dir.
:::

Bu, @thm:talg-exterior-basis teoremidir.

::: example ex:lieh-affine (Boyutu 2 olan cebir)
$[x, y] = y$ olan $\mathfrak{b}$'yi alın ve $k_\lambda$, $x$'in $\lambda \in k$ olarak, $y$'nin $0$ olarak etki ettiği, boyutu $1$ olan modül olsun. Kompleks $k \to k^2 \to k$'dir. $m \in k_\lambda$ için $(dm)(x) = \lambda m$ ve $(dm)(y) = 0$'dır. $f \in C^1$ için $(df)(x, y) = \lambda f(y) - f(y) = (\lambda - 1)f(y)$'dir. Demek ki $H^0, H^1, H^2$'nin boyutları $\lambda = 0$ için $1, 1, 0$, $\lambda = 1$ için $0, 1, 1$ ve bütün öteki $\lambda$'lar için $0, 0, 0$'dır.
:::

::: algorithm alg:lieh-ce (Bir Lie cebirinin kohomolojisi)
Girdi: $[e_i, e_j] = \sum_l c_{ij}^le_l$ olan $c_{ij}^l$ sayıları, $e_1, \dots, e_n$'nin $M$ üzerindeki matrisleri ve $\mathbb{Q}$ ya da $\mathbb{F}_p$ cismi. Çıktı: her $q$ için $\dim H^q(\mathfrak{g}, M)$.

1. Her $q$ için $q$ elemanlı $S \subseteq \{1, \dots, n\}$ alt kümelerini numaralandırın. Bir $f$ kozinciri, $f(e_S) \in M$ değerlerinin listesidir.
2. $q + 1$ elemanlı her $T$ için $(df)(e_T)$'yi @eq:lieh-ce ile yazın. İkinci toplamda $[e_i, e_j]$'yi tabanda yazın ve her dış çarpımı sıralayın. Geri kalanın $r$ elemanı yeni indisten küçükse işaret $(-1)^r$'dir. Geri kalan o indisi içeriyorsa terim $0$'dır.
3. $r_q$, $d$'nin $C^q$ üzerindeki matrisinin rankı olsun ve $r_{-1} = 0$ olsun. $\binom{n}{q}\dim M - r_q - r_{q-1}$'i döndürün.
:::

`examples/A10/lieh` paketinin `Cochains` fonksiyonu 1. ve 2. adımları, `Betti` ise 3. adımı yapar.

::: check chk:lieh-complex
1. $V_0$'da $d^2(1 \otimes x \wedge y) = 0$ olduğunu kontrol edin.
2. Her $f \in C^2(\mathfrak{sl}_2, k)$ için $df = 0$ olduğunu gösterin.
3. $n$ boyutlu değişmeli bir $\mathfrak{g}$ için $\dim H^n(\mathfrak{g}, k)$'yi bulun.
:::
