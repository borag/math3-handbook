---
title: "Devirli gruplar ve serbest gruplar"
source: content/A10-homological-algebra/06-group-cohomology/03-grco-cyclic.md
source_hash: "639ed23a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sırayla gelen iki dönüşüm

$G = C_n$, $s$ üreteciyle $n$ mertebeli devirli grup olsun. $\mathbb{Z}[G]$'de şu elemanları alın:
$$ s - 1 \qquad \text{ve} \qquad N = 1 + s + s^2 + \cdots + s^{n-1} , $$
dolayısıyla $(s - 1)N = s^n - 1 = 0$'dır. $N$ elemanı *norm elemanıdır*. Her $G$-modülü üzerinde etki eder. @fig:grco-cyclic içindeki resim $n = 6$ için iki dönüşümü de gösterir.

::: figure fig:grco-cyclic {fig=a10-grco-cyclic width=0.95}
$s$'nin kuvvetleri bir altıgen üzerinde olmak üzere, $\mathbb{Z}[C_6]$ üzerindeki iki dönüşüm. Solda: $s - 1$ bir köşeyi, bir sonraki köşe eksi kendisine gönderir, dolayısıyla görüntülerin toplamı $0$'dır. Sağda: $N$ her köşeyi bütün köşelerin toplamına gönderir. Bir dönüşümün $0$'a gönderdiği şey, ötekinin görüntüsüdür.
:::

::: theorem thm:grco-cyclic (Devirli bir grubun kohomolojisi)
$G = C_n = \langle s \rangle$ olsun. Şu kompleks tamdır:
$$ \cdots \xrightarrow{\ N\ } \mathbb{Z}[G] \xrightarrow{\ s-1\ } \mathbb{Z}[G] \xrightarrow{\ N\ } \mathbb{Z}[G] \xrightarrow{\ s-1\ } \mathbb{Z}[G] \xrightarrow{\ \varepsilon\ } \mathbb{Z} \to 0 $$ {#eq:grco-periodic}
Her $A$ $G$-modülü için ${}_NA = \{a \in A : Na = 0\}$ olsun. $i \geq 1$ için
$$ H^{2i-1}(G, A) \cong {}_NA/(s-1)A , \qquad H^{2i}(G, A) \cong A^G/NA , $$
$$ H_{2i-1}(G, A) \cong A^G/NA , \qquad H_{2i}(G, A) \cong {}_NA/(s-1)A . $$
:::

::: proof
$x = \sum x_i s^i \in \mathbb{Z}[G]$ olsun. O zaman ancak ve ancak bütün $x_i$'ler eşitse, yani $x = x_0N$ ise $sx = x$'tir. Demek ki $s - 1$'in çekirdeği $N$'nin görüntüsüdür. Sonra, $Nx = \varepsilon(x)N$'dir. Demek ki $N$'nin çekirdeği $I_G$, yani $\varepsilon$'un çekirdeğidir. Onu $s^i - 1$ elemanları gerer ve bunların her biri $s - 1$'in bir katıdır. Demek ki $I_G$, $s - 1$'in görüntüsüdür ve kompleks tamdır.

$\operatorname{Hom}_G(-, A)$ uygulayın. $\operatorname{Hom}_G(\mathbb{Z}[G], A) = A$ olduğundan, $0$ derecesinde başlayan $A \xrightarrow{s-1} A \xrightarrow{N} A \xrightarrow{s-1} \cdots$ kompleksini elde ederiz. $s - 1$'in $A$ üzerindeki çekirdeği $A^G$'dir. Bu, kohomolojiyi verir. Homoloji için $- \otimes_G A$ uygulayın. Kompleks $\cdots \xrightarrow{N} A \xrightarrow{s^{-1}-1} A$'dır, çünkü $s$ sağda $s^{-1}$ olarak etki eder. $s^{-1} - 1 = -s^{-1}(s - 1)$ elemanının çekirdeği ve görüntüsü $s - 1$'inkilerle aynıdır.
:::

::: lean thm:grco-cyclic
:::

$n = 2$ için ve $s$ ile yazılan $A$ için bu, @eq:drvf-c2-complex kompleksidir. Demek ki Bölüm 4'teki $T^1(A)$ grubu $H^1(C_2, A)$'dır ve @sec:grco-opening kısmındaki $T^2(A)$ grubu $H^2(C_2, A)$'dır.

::: example ex:grco-cyclic (Devirli bir grup için üç modül)
1. *$\mathbb{Z}$ aşikâr modülü.* Burada $s - 1 = 0$ ve $N = n$'dir. Demek ki $H^0 = \mathbb{Z}$, $H^{2i-1}(C_n, \mathbb{Z}) = 0$ ve $H^{2i}(C_n, \mathbb{Z}) = \mathbb{Z}/n$'dir. Homolojide $i \geq 1$ için $H_{2i-1} = \mathbb{Z}/n$ ve $H_{2i} = 0$'dır.
2. *İşaret.* $C_2$, $\mathbb{Z}^-$ üzerinde $s = -1$ ile etki etsin. O zaman $s - 1 = -2$ ve $N = 0$'dır. Demek ki $H^0 = 0$, $H^{2i-1}(C_2, \mathbb{Z}^-) = \mathbb{Z}/2$ ve $H^{2i}(C_2, \mathbb{Z}^-) = 0$'dır.
3. *$p$, $n$'yi böldüğünde $\mathbb{F}_p$ aşikâr modülü.* İki dönüşüm de $0$'dır, dolayısıyla bütün $i \geq 0$ için $H^i(C_n, \mathbb{F}_p) \cong \mathbb{F}_p$'dir.
:::

$C_n$'nin kohomolojisi hiç bitmez. Demek ki $n \geq 2$ için $\mathbb{Z}$'nin $\mathbb{Z}[C_n]$ üzerinde sonlu uzunlukta bir projektif çözülümü yoktur. Sıradaki gruplar bunun karşıtıdır.

## Serbest gruplar

::: theorem thm:grco-free (Serbest bir grubun kohomolojisi) {lean="none: the proof is long and is left to a later pass"}
$F$, bir $S$ kümesi üzerinde serbest grup olsun. O zaman $I_F$, tabanı $s \in S$ olan bütün $s - 1$'ler olan serbest bir $F$-modülüdür. Demek ki
$$ 0 \to \bigoplus_{s \in S} \mathbb{Z}[F] \, e_s \xrightarrow{\ d\ } \mathbb{Z}[F] \xrightarrow{\ \varepsilon\ } \mathbb{Z} \to 0 , \qquad d(e_s) = s - 1 , $$ {#eq:grco-free}
bir serbest çözülümdür, bütün $n \geq 2$ ve bütün $A$ için $H^n(F, A) = 0$ ve $H_n(F, A) = 0$'dır ve $H^1(F, A)$, $A \to \prod_{s \in S} A$, $a \mapsto (sa - a)_s$'nin koçekirdeğidir.
:::

::: proof
*Çaprazlanmış bir homomorfizmanın $S$ üzerindeki değerleri serbesttir.* $A$ bir $F$-modülü olsun ve her $s \in S$ için $a_s \in A$ seçin. $A \rtimes F$ yarı direkt çarpımında çarpım $(a, g)(b, h) = (a + gb, gh)$'dir. Bir $g \mapsto (f(g), g)$ dönüşümü ancak ve ancak $f$ çaprazlanmış ise bir homomorfizmadır. $F$'nin evrensel özelliği (@thm:pres-universal) gereğince $s \mapsto (a_s, s)$ olan yalnız bir $F \to A \rtimes F$ homomorfizması vardır. Onun ikinci koordinatı $S$'yi sabit bırakan bir homomorfizmadır, dolayısıyla $g \mapsto g$'dir. Demek ki öyle yalnız bir $f$ çaprazlanmış homomorfizması vardır ki bütün $s \in S$ için $f(s) = a_s$ olur.

*Taban.* @lem:grco-crossed gereğince her $A$ ve $a_s$'lerin her seçimi için, $\varphi(s - 1) = a_s$ olan, $F$-modüllerinin yalnız bir $\varphi\colon I_F \to A$ homomorfizması vardır. $A = \bigoplus \mathbb{Z}[F]e_s$ ve $a_s = e_s$ alın. $\varphi(s - 1) = e_s$ olan $\varphi$'yi elde ederiz. $\varphi$ ve $d$'nin bileşkeleri bütün $e_s$'leri ve bütün $s - 1$'leri sabit bırakır. Demek ki $\varphi d = 1$'dir ve $A = I_F$ için teklik gereğince $d\varphi = 1$'dir. Demek ki $d$, $I_F$'nin üzerine bir izomorfizmadır ve @eq:grco-free tamdır. Şimdi grupları @eq:grco-resolution verir.
:::

Çözülüm, $F$'nin Cayley çizgesinin bir resmidir (@fig:grco-tree). $F$'nin elemanları köşelerdir ve bunlar $\mathbb{Z}[F]$'nin tabanıdır. $ge_s$ elemanı $g$'den $gs$'ye giden kenardır ve $d(ge_s) = gs - g$, bitişi eksi başlangıcıdır. Kenarları yinelenmeyen kapalı bir yol, $d$'nin çekirdeğinin bir elemanını verirdi. Demek ki tam dizi, çizgenin bir ağaç olduğunu söyler.

::: figure fig:grco-tree {fig=a10-grco-tree width=0.95}
$a$ ve $b$ üzerindeki serbest grubun, uzunluğu $3$'e kadar olan kelimelerle Cayley çizgesi. Köşeler $\mathbb{Z}[F]$'nin, kenarlar $\mathbb{Z}[F]e_a \oplus \mathbb{Z}[F]e_b$'nin bir tabanıdır. Çizgenin kapalı yolu yoktur, dolayısıyla $d$ birebirdir. Renkli yol, $aba^{-1} - 1$'i kenarların bir bileşimi olarak verir.
:::

$s$ üreteciyle $F = \mathbb{Z}$ için teorem $H^0(\mathbb{Z}, A) = A^{\mathbb{Z}}$ ve $H^1(\mathbb{Z}, A) = A/(s-1)A$ verir. Bir tek $s - 1$ dönüşümünün çekirdeği ve koçekirdeği kohomolojinin tamamıdır.

@fig:grco-tree içindeki resimdeki renkli yol $\varphi$ çaprazlanmış homomorfizmasını kullanır. $aba^{-1} - 1$ elemanı, her harf için bir terimle $(a - 1) + a(b - 1) - aba^{-1}(a - 1)$'dir. Böyle bir toplamdaki $s - 1$'lerin katsayıları, kelimenin Fox türevleri olarak bilinir.

::: check chk:grco-cyclic
1. Bütün $n$ için $H_n(C_2, \mathbb{Z}^-)$'yi bulun.
2. $C_3$, $A = \mathbb{Z}[\zeta_3]$ üzerinde $\zeta_3$ ile çarpmayla etki etsin. Bütün $n$ için $H^n(C_3, A)$'yı bulun.
3. @thm:grco-free teoremini kullanarak, serbest bir grubun $1$ dışında sonlu mertebeli elemanı olmadığını gösterin.
:::
