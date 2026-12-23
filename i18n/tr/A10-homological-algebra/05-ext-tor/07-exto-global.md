---
title: "Global boyut"
source: content/A10-homological-algebra/05-ext-tor/07-exto-global.md
source_hash: "0edcdf44"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir halka için tek bir sayı

Bir halkanın ihtiyaç duyduğu çözülümler ne kadar uzundur? @prop:exto-dimension gereğince “bütün $M$ için $\operatorname{pd} M \leq n$” ve “bütün $N$ için $\operatorname{id} N \leq n$” koşullarının ikisi de $\operatorname{Ext}_R^{n+1}$'in bütün modül çiftleri üzerinde $0$ olduğunu söyler. Demek ki sıradaki tanımdaki iki supremum uyuşur.

::: definition def:exto-global-dimension (Global boyut) {lean="none: Mathlib has no the global dimension of a ring"}
Bir $R \neq 0$ halkasının **global boyut**u (global dimension) şudur:
$$ \operatorname{gl.dim} R = \sup_M \operatorname{pd} M = \sup_N \operatorname{id} N \in \{0, 1, 2, \dots, \infty\} , $$ {#eq:exto-global-dimension}
burada $M$ ve $N$ bütün sol $R$-modüllerini dolaşır.
:::

Kısmın tamamında sol modüller kullanırız.

::: example ex:exto-global (Küçük değerler)
1. Ancak ve ancak bütün modüller projektif ise, yani $R$ yarı basit ise $\operatorname{gl.dim} R = 0$'dır (@thm:ssm-ring-modules).
2. Cisim olmayan bir esas ideal bölgesinin global boyutu $1$'dir. @cor:exto-pid gereğince en çok $1$'dir. Tersinir olmayan bir $a \neq 0$ için $R/(a)$ modülünün burulması vardır, dolayısıyla projektif değildir.
3. @ex:exto-tor-z4 gereğince $\operatorname{gl.dim} \mathbb{Z}/4 = \infty$ ve @ex:exto-algebras gereğince $\operatorname{gl.dim} k[x]/(x^2) = \infty$'dur.
:::

Auslander, devirli modüllerin yettiğini ispatladı.

::: theorem thm:exto-cyclic-test (Auslander testi) {lean="none: the statement uses the global dimension of a ring, which Mathlib does not have"}
$\operatorname{gl.dim} R = \sup_I \operatorname{pd}(R/I)$'dır; burada $I$, $R$'nin bütün sol ideallerini dolaşır.
:::

::: proof
Sağ taraf en çok sol taraf kadardır. Sağ taraf $n < \infty$ olsun ve $N$ bir modül olsun. Bir
$$ 0 \to N \to I^0 \to \cdots \to I^{n-1} \to C \to 0 $$
tam dizisi alın; $I^j$'ler injektif olsun ve $n = 0$ ise $C = N$ olsun. Boyut kaydırma, her $I$ sol ideali için $\operatorname{Ext}_R^1(R/I, C) \cong \operatorname{Ext}_R^{n+1}(R/I, N) = 0$ verir. @eq:exto-ext-long-first gereğince $\operatorname{Hom}_R(R, C) \to \operatorname{Hom}_R(I, C)$ kısıtlaması örtendir. Demek ki Baer ölçütü (@thm:injf-baer) gereğince $C$ injektiftir ve $\operatorname{id} N \leq n$'dir.
:::

## Polinom halkaları

::: theorem thm:exto-polynomial-ring (Bir polinom halkasının global boyutu) {lean="none: the statement uses the global dimension of a ring, which Mathlib does not have"}
$R \neq 0$ bir halka olsun. O zaman, $\infty + 1 = \infty$ olmak üzere, $\operatorname{gl.dim} R[x] = \operatorname{gl.dim} R + 1$'dir.
:::

::: proof
*Kısa bir çözülüm.* Bir $L$ $R$-modülü için $R[x] \otimes_R L$'nin elemanları $\sum_j x^j \otimes m_j$ toplamlarıdır. $R[x]$ halkası, sağ $R$-modülü olarak serbesttir. Demek ki $L$'nin $R$ üzerindeki bir projektif çözülümü, $R[x] \otimes_R L$'nin $R[x]$ üzerindeki bir projektif çözülümünü verir ve @thm:chcx-adjunction gereğince
$$ \operatorname{Ext}_{R[x]}^i(R[x] \otimes_R L, X) \cong \operatorname{Ext}_R^i(L, X) $$ {#eq:exto-induced}
her $X$ $R[x]$-modülü için doğrudur. Şimdi $M$ bir $R[x]$-modülü olsun. Sağda $f \otimes m \mapsto fm$ ile
$$ 0 \to R[x] \otimes_R M \xrightarrow{\ \varphi\ } R[x] \otimes_R M \to M \to 0, \qquad \varphi(f \otimes m) = fx \otimes m - f \otimes xm , $$ {#eq:exto-characteristic}
dizisi tamdır. Gerçekten de, $m_{-1} = 0$ ile, $\varphi(\sum_j x^j \otimes m_j) = \sum_j x^j \otimes (m_{j-1} - xm_j)$'dir. Bu $0$ ise ve $m_r$ sıfır olmayan son terimse $x^{r+1}$'in katsayısı olan $m_r$, $0$'dır; bu bir çelişkidir. Demek ki $\varphi$ birebirdir. $\varphi$'nin görüntüsü modülünde $x^j \otimes m \equiv 1 \otimes x^jm$'dir. Demek ki bir $\sum_j x^j \otimes m_j$ elemanı $1 \otimes \sum_j x^jm_j$'ye denktir ve $\sum_j x^jm_j = 0$ ise görüntüdedir.

*En çok $n + 1$.* $\operatorname{gl.dim} R = n$ olsun. @eq:exto-induced gereğince $i > n$ için $\operatorname{Ext}_{R[x]}^i(R[x] \otimes_R M, X) = 0$'dır. @eq:exto-characteristic dizisinin uzun tam dizisi, bütün $M$ ve $X$ için $\operatorname{Ext}_{R[x]}^{n+2}(M, X) = 0$ verir.

*En az $n + 1$.* $L$ ve $X$, $\operatorname{Ext}_R^n(L, X) \neq 0$ olan $R$-modülleri olsun. $x$ ikisi üzerinde de $0$ olarak etki etsin. $M = L$ için $\varphi$ dönüşümü $x$ ile çarpmadır. $x$ elemanı $R[x]$'in merkezindedir, dolayısıyla $\varphi$, $\operatorname{Ext}_{R[x]}^i(R[x] \otimes_R L, X)$ üzerinde, $X$ üzerindeki $x$ ile çarpmayla aynı biçimde etki eder; bu çarpma $0$'dır. Demek ki uzun tam dizi şu kısa tam dizilere ayrılır:
$$ 0 \to \operatorname{Ext}_R^{i}(L, X) \to \operatorname{Ext}_{R[x]}^{i+1}(L, X) \to \operatorname{Ext}_R^{i+1}(L, X) \to 0 . $$
$i = n$ için $\operatorname{Ext}_{R[x]}^{n+1}(L, X) \neq 0$ elde ederiz. $\operatorname{gl.dim} R = n$ sonlu ise böyle $L$ ve $X$ vardır. $\infty$ ise bunlar istenildiği kadar büyük $n$'ler için vardır.
:::

Demek ki bir $k$ cismi için $\operatorname{gl.dim} k[x_1, \dots, x_n] = n$ ve $\operatorname{gl.dim} \mathbb{Z}[x_1, \dots, x_n] = n + 1$'dir.

::: proposition prop:exto-morita (Morita değişmezliği) {lean="none: the statement uses Morita equivalence of rings, which Mathlib does not have"}
Modül kategorileri denk olan halkaların global boyutu aynıdır. Özel olarak $r \geq 1$ için $\operatorname{gl.dim} M_r(R) = \operatorname{gl.dim} R$'dir.
:::

::: proof
Kategorilerin bir denkliği tam dizileri ve projektif nesneleri korur (@thm:mrt-keeps). Demek ki projektif çözülümleri ve uzunluklarını korur. $R$ ve $M_r(R)$ halkaları @thm:mrt-matrix gereğince denktir.
:::

::: check chk:exto-global
1. $\mathbb{Z}[x]$'in, $\mathbb{Q} \times \mathbb{Q}$'nun ve $M_3(\mathbb{Z})$'nin global boyutunu bulun.
2. $k[x, y]$ üzerinde, projektif boyutu $1$ olan bir modül verin.
3. $\operatorname{gl.dim} k[x]/(x^2) = \infty$ olması neden $\operatorname{gl.dim} k[x] = 1$ ile çelişmez?
:::
