---
title: "Artin, boyutu 0 olan Noether demektir"
source: content/A7-commutative-algebra/03-noetherian-artinian/05-nart-akizuki.md
source_hash: "c128ce37"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ana teoremin iki yönü de, çarpanları vektör uzayı olan bir ideal zinciri hakkındaki tek bir lemmaya dayanır. Bir cisim üzerindeki $V$ vektör uzayının, $\dim V = \infty$ olduğunda, hiç durmayan bir artan ve bir azalan alt uzay zinciri vardır. Bağımsız $v_1, v_2, \dots$ vektörleri seçin ve $v_1, \dots, v_n$'nin gerdiği uzayları ve $v_{n + 1}, v_{n + 2}, \dots$'nin gerdiği uzayları kullanın. $\dim V = n$ sonlu olduğunda $V$'nin uzunluğu $n$'dir (A6, @prop:flen-vector-space). Demek ki bir vektör uzayı, iki zincir koşulundan herhangi birini ancak ve ancak boyutu sonlu ise sağlar.

::: lemma lem:nart-chain-length (Maksimal ideallerin sıfıra eşit bir çarpımı)
$A$, $\mathfrak{m}_1 \mathfrak{m}_2 \cdots \mathfrak{m}_n = 0$ olacak biçimde, farklı olmaları gerekmeyen $\mathfrak{m}_1, \dots, \mathfrak{m}_n$ maksimal idealleri olan bir halka olsun. O zaman $A$ ancak ve ancak Artin halkası ise Noether halkasıdır ve bu durumda $A$ sonlu uzunlukludur.
:::

::: proof
$I_0 = A$ ve $I_j = \mathfrak{m}_1 \cdots \mathfrak{m}_j$ koyalım; böylece
$$ A = I_0 \supseteq I_1 \supseteq \dots \supseteq I_n = 0 . $$ {#eq:nart-chain}
$V_j = I_{j - 1}/I_j$ çarpanı, $\mathfrak{m}_j$'nin sıfırladığı bir $A$-modülüdür, dolayısıyla $A/\mathfrak{m}_j$ cismi üzerinde bir vektör uzayıdır. $A$-alt modülleri alt uzaylarıdır, dolayısıyla $V_j$ ancak ve ancak bir Artin $A$-modülü ise ve ancak ve ancak boyutu sonlu ise bir Noether $A$-modülüdür. $j = n, n - 1, \dots, 1$ için $I_j \subseteq I_{j - 1}$'e uygulanan A6, @prop:flen-extension gereğince $A$ halkası ancak ve ancak her $V_j$ Noether ise Noether'dir. Aynı şekilde $A$ ancak ve ancak her $V_j$ Artin ise Artin'dir. Demek ki iki koşul örtüşür. Noether ve Artin olan bir modül sonlu uzunlukludur (A6, @thm:flen-finite-length).
:::

::: lean lem:nart-chain-length
:::

$\mathbb{Z}/12$ için, $\mathfrak{m}_1 = \mathfrak{m}_2 = (2)$ ve $\mathfrak{m}_3 = (3)$ alındığında @eq:nart-chain zinciri, yukarıdan okunan @eq:nart-chain-z12 zinciridir. Çarpanları $\mathbb{Z}/2$, $\mathbb{Z}/2$, $\mathbb{Z}/3$'tür ve her birinin kendi cismi üzerindeki boyutu $1$'dir. $k[x]/(x^3)$ için zincir $A \supseteq (x) \supseteq (x^2) \supseteq 0$'dır; bu, üç çarpanı $k$'ye eşit olan bir bileşim serisidir (@fig:nart-length).

::: figure fig:nart-length {fig=a7-nart-length width=0.65}
$A = k[x]/(x^3)$'ün bir bileşim serisi. Her kutu, tek terimlilerden oluşan bir tabanı olan bir idealdir ve her ok bir tek terimliyi atar. Demek ki her çarpan $k$'nin bir kopyasıdır ve $\ell(A) = 3$ olur.
:::

::: theorem thm:nart-akizuki (Akizuki teoremi)
Bir $A$ halkası ancak ve ancak Noether halkası ise ve $A$'nın her asal ideali maksimal ise Artin halkasıdır. $A \neq 0$ için ikinci koşul $\dim A = 0$ olduğunu söyler.
:::

::: proof
$A$ bir Artin halkası olsun. @prop:nart-primes-maximal gereğince her asal maksimaldir. @cor:nart-artinian-radical gereğince sonlu sayıda maksimal ideal vardır ve $(\mathfrak{m}_1 \cdots \mathfrak{m}_r)^N = 0$ olur. Bu, $rN$ maksimal idealin $0$'a eşit bir çarpımıdır, dolayısıyla @lem:nart-chain-length gereğince $A$ Noether halkasıdır.

Tersine, $A \neq 0$, her asalı maksimal olan bir Noether halkası olsun. @sec:prsp-noetherian gereğince $A$'nın sonlu sayıda minimal asalı $\mathfrak{m}_1, \dots, \mathfrak{m}_r$ vardır ve bunlar maksimaldir. @prop:prsp-minimal-exist gereğince her maksimal ideal bir minimal asal içerir, dolayısıyla $\mathfrak{m}_i$'lerden biridir. $I = 0$ ile @eq:prsp-radical-minimal, $\operatorname{nil}(A) = \mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_r$ verir. Bu, @prop:nart-radical-power gereğince nilpotenttir; $\operatorname{nil}(A)^N = 0$ diyelim. O zaman $(\mathfrak{m}_1 \cdots \mathfrak{m}_r)^N = 0$ olur ve @lem:nart-chain-length, $A$'nın Artin halkası olduğunu gösterir.
:::

::: lean thm:nart-akizuki
:::

Bu, A4, @sec:noeth-artinian kısmında verilen sözü tutar: bir Artin halkası Noether halkasıdır. İspatın birinci yarısı için A6'nın, değişmeli olmayan halkalar için geçerli olan Hopkins-Levitzki teoremine de başvurulabilir (A6, @thm:jrad-hopkins-levitzki). O teorem daha fazlasını verir: bir Artin halkası kendi üzerinde bir modül olarak sonlu uzunlukludur ve üzerindeki her sonlu üreteçli modül de öyledir.

İkinci yarı, değişmeli olmayan halkalar için geçersizdir. $\mathbb{Q}$ üzerindeki birinci Weyl cebiri Noether ve basittir, dolayısıyla $(0)$ onun biricik asalıdır ve maksimaldir, ama cebir Artin değildir. İkinci yarı, Noether koşulu olmadan da geçersizdir. $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ halkasının boyutu $0$'dır ve bu halka Artin halkası değildir.

::: example ex:nart-akizuki-tests (Teoremle test etmek)
1. $k[x, y]/(x^2, xy)$ Noether halkasıdır. Asalları $x$'i içerir, dolayısıyla $k[y]$'nin asallarıyla eşleşir ve $(x) \subsetneq (x, y)$ uzunluğu $1$ olan bir zincirdir. Demek ki Artin halkası değildir. Bu, @ex:prsp-embedded örneğindeki gömülü noktalı doğrudur (@exr:nart-embedded).
2. $\mathbb{Z}[x]/(4, x^2)$ Noether halkasıdır ve asalları $2$'yi ve $x$'i içerir, dolayısıyla $(2, x)$ onun biricik asalıdır. Demek ki $16$ elemanlı bir Artin halkasıdır.
3. $(\mathbb{Z}/12)[x]$ Noether halkasıdır ve $(2) \subsetneq (2, x)$ bir asallar zinciridir. Demek ki boyutu en az $1$'dir ve Artin halkası değildir.
:::

::: check chk:nart-akizuki
1. $\mathbb{Z}/360$ için @eq:nart-chain zincirini ve çarpanlarını yazın.
2. $\mathbb{Z}_{(p)}/(p^n)$ bir Artin halkası mıdır? Uzunluğu nedir?
3. @thm:nart-akizuki ispatının hangi adımı $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ için bozulur?
:::
