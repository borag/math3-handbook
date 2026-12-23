---
title: "Whitehead lemmaları"
source: content/A10-homological-algebra/07-lie-hochschild/05-lieh-whitehead.md
source_hash: "9a2764e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Merkezî bir eleman kohomolojiyi sıfırlar

$U(\mathfrak{g})$'nin merkezinin bir elemanı $H^q(\mathfrak{g}, M)$ üzerinde hem $k$ hem $M$ yoluyla etki eder ve bu iki etki uyuşur. Biri $0$, öteki tersinir ise geriye hiçbir şey kalmaz.

::: lemma lem:lieh-central (Merkezî bir elemanın kullanılışı) {lean="none: the proof is long and is left to a later pass"}
$c$, $U(\mathfrak{g})$'nin merkezinde olsun ve $\varepsilon(c) = 0$ olsun; $M$, $c$'nin üzerinde birebir örten olarak etki ettiği bir $\mathfrak{g}$-modülü olsun. O zaman her $q \geq 0$ için $H^q(\mathfrak{g}, M) = 0$'dır.
:::

::: proof
$P \to k$, serbest $U$-modülleriyle bir çözülüm olsun. $c$ merkezî olduğundan $c$ ile çarpma $U$-doğrusal bir $P \to P$ dönüşümüdür. Bu, $k$'nin $\varepsilon(c) = 0$ dönüşümünün bir kaldırmasıdır, dolayısıyla $0$'a homotoptur (@thm:resl-comparison). Demek ki $H^q(\operatorname{Hom}_U(P, M))$ üzerinde $0$'ı indükler. Ama $f \in \operatorname{Hom}_U(P_q, M)$ için $f(cp) = cf(p)$'dir. Demek ki indüklenen dönüşüm, aynı zamanda $M$'nin birebir örten $m \mapsto cm$ dönüşümünden gelen dönüşümdür ve birebir örtendir. $0$ olan birebir örten bir dönüşümün kaynağı $0$'dır.
:::

## $\mathfrak{sl}_2$ cebiri

Buradan bu kısmın sonuna kadar $k$'nin karakteristiği $0$'dır, $\mathfrak{g} = \mathfrak{sl}_2$'dir ve bütün modüller sonlu boyutludur. Bir *alt modül*, $\mathfrak{g}$'nin kendi içine gönderdiği bir alt uzaydır. Bir $V \neq 0$ modülünün alt modülleri yalnızca $0$ ve $V$ ise $V$ *basit*tir. @eq:lieh-casimir içindeki $c$ Casimir elemanı merkezîdir ve $\varepsilon(c) = 0$'dır.

::: theorem thm:lieh-casimir (Basit modüller üzerinde Casimir elemanı) {lean="none: the proof is long and is left to a later pass"}
$V$, sonlu boyutlu basit bir $\mathfrak{sl}_2$-modülü olsun. $V$ aşikâr değilse $c$, $V$ üzerinde birebir örten olarak etki eder.
:::

::: proof
Önce $k$ cebirsel kapalı olsun. $v$, $h$'nin $hv = \lambda v$ olan bir özvektörü olsun. @eq:lieh-sl2 gereğince
$$ h(ev) = e(hv) + 2ev = (\lambda + 2)ev . $$ {#eq:lieh-raise}
Demek ki $v, ev, e^2v, \dots$ vektörlerinin, $0$ olmadıkları sürece, birbirinden farklı $\lambda, \lambda + 2, \lambda + 4, \dots$ özdeğerleri vardır. $\dim V$ sonlu olduğundan bir $e^iv$, $0$'dır. Demek ki $hw = \mu w$ ve $ew = 0$ olan bir $w \neq 0$ vardır. $w_j = f^jw$ koyun. Aynı biçimde $hw_j = (\mu - 2j)w_j$'dir ve tümevarımla
$$ ew_j = j(\mu - j + 1)w_{j-1} , $$ {#eq:lieh-lower}
elde edilir, çünkü $ew_{j+1} = few_j + hw_j$ ve $j(\mu - j + 1) + \mu - 2j = (j + 1)(\mu - j)$'dir. $m \geq 0$, $w_{m+1} = 0$ olan en küçük sayı olsun. O zaman @eq:lieh-lower $0 = (m + 1)(\mu - m)w_m$ verir, dolayısıyla $\mu = m$'dir. @eq:lieh-casimir gereğince
$$ cw = 2few + hw + \tfrac12h^2w = \tfrac12m(m + 2)w . $$ {#eq:lieh-casimir-value}
$cv' = \tfrac12m(m + 2)v'$ olan bütün $v' \in V$'lerin kümesi, $c$ merkezî olduğundan bir alt modüldür. $w$'yi içerir, dolayısıyla $V$'dir. $m \geq 1$ ise $c$, $0$'dan farklı bir skalerdir. $m = 0$ ise $w$ değişmezdir, dolayısıyla $V = kw$ aşikârdır.

Şimdi $k$, karakteristiği $0$ olan herhangi bir cisim olsun. $c$'nin $V$ üzerindeki çekirdeği bir alt modüldür, dolayısıyla $0$ ya da $V$'dir. $V$ üzerinde $c = 0$ olduğunu varsayın. $K$, $k$'nin cebirsel kapanışı olsun. O zaman $K \otimes_k V$ üzerinde ve onun alt modüllerinin her biri üzerinde $c = 0$'dır. Basit bir $W$ alt modülünde yukarıdaki gibi bir $w$ vektörü vardır ve @eq:lieh-casimir-value gereğince $m = 0$'dır. Demek ki $x \in \{e, f, h\}$ için $xv = 0$ doğrusal denklem sisteminin $K$ üzerinde, dolayısıyla $k$ üzerinde de, $0$'dan farklı bir çözümü vardır. Böylece $V^{\mathfrak{g}} \neq 0$'dır ve $V$ aşikârdır.
:::

@eq:lieh-casimir-value ile verilen, $V(m)$ üzerindeki değer @fig:lieh-casimir içindedir. İspattaki formüller, $k$ cebirsel kapalı ise $V \cong V(m)$ olduğunu da gösterir.

::: figure fig:lieh-casimir {fig=a10-lieh-casimir width=0.85}
Casimir elemanının $V(m)$ üzerindeki $\tfrac12m(m + 2)$ skaleri. Bu, yalnızca aşikâr $V(0)$ modülü için $0$'dır, dolayısıyla yalnızca bu modülün kohomolojisi vardır.
:::

Sıradaki teoremin $1$ ve $2$ derecelerindeki iki sıfırına **Whitehead lemmaları** (Whitehead's lemmas) denir.

::: theorem thm:lieh-whitehead ($\mathfrak{sl}_2$ için Whitehead lemmaları) {lean="none: the statement uses Lie algebra cohomology as Ext over the enveloping algebra, which Mathlib does not have"}
$M$, karakteristiği $0$ olan bir cisim üzerinde sonlu boyutlu bir $\mathfrak{sl}_2$-modülü olsun. O zaman $H^1(\mathfrak{sl}_2, M) = 0$ ve $H^2(\mathfrak{sl}_2, M) = 0$'dır. $M$ basitse ve aşikâr değilse her $q$ için $H^q(\mathfrak{sl}_2, M) = 0$'dır.
:::

::: proof
Son iddia @lem:lieh-central ve @thm:lieh-casimir sonuçlarından çıkar. Şimdi $M = k$ olsun. @eq:lieh-sl2 gereğince her eleman parantezlerin bir toplamıdır, dolayısıyla @prop:lieh-h1 gereğince $H^1(\mathfrak{sl}_2, k) = 0$'dır. $C^1$ uzayının boyutu $3$'tür ve $d\colon k \to C^1$, $0$'dır. Demek ki $d\colon C^1 \to C^2$ birebirdir. $\dim C^2 = 3$ olduğundan birebir örtendir ve $H^2(\mathfrak{sl}_2, k) = 0$'dır.

Şimdi $\dim M$ üzerinden tümevarım kullanın. $M$ basit değilse ve $0$ değilse $0 \neq N \neq M$ olan bir $N$ alt modülü alın.
$$ H^q(\mathfrak{sl}_2, N) \to H^q(\mathfrak{sl}_2, M) \to H^q(\mathfrak{sl}_2, M/N) $$
uzun tam dizisinde $q = 1, 2$ için dıştaki terimler $0$'dır, dolayısıyla ortadaki de $0$'dır.
:::

::: remark rem:lieh-h3 (3 derecesi)
İspatta $M = k$ için $d\colon C^2 \to C^3$, $0$'dır, dolayısıyla $H^3(\mathfrak{sl}_2, k) \cong k$'dir.
:::

::: corollary cor:lieh-reducible (Tam indirgenebilirlik) {lean="none: the proof is long and is left to a later pass"}
$k$'nin karakteristiği $0$ olsun ve $W$, sonlu boyutlu bir $V$ $\mathfrak{sl}_2$-modülünün bir alt modülü olsun. O zaman bir $W'$ alt modülü için $V = W \oplus W'$'dür. Demek ki $V$, basit modüllerin bir direkt toplamıdır.
:::

::: proof
$p\colon V \to V/W$ izdüşüm olsun. Şu modül dizisi tamdır:
$$ 0 \to \operatorname{Hom}_k(V/W, W) \to \operatorname{Hom}_k(V/W, V) \to \operatorname{Hom}_k(V/W, V/W) \to 0 $$
Değişmezler modül homomorfizmalarıdır ve $H^1(\mathfrak{sl}_2, \operatorname{Hom}_k(V/W, W)) = 0$'dır. Demek ki $\operatorname{id}_{V/W}$, $ps = 1$ olan bir $s\colon V/W \to V$ homomorfizmasının görüntüsüdür. $W' = s(V/W)$ alın. İkinci iddia $\dim V$ üzerinden tümevarımla çıkar.
:::

::: example ex:lieh-char-p (Karakteristik $p$)
$k$'nin karakteristiği $p > 2$ olsun ve boyutu $p - 1$ olan $V(p - 2)$'yi alın. Burada $\tfrac12m(m + 2) = \tfrac12(p - 2)p = 0$'dır. @alg:lieh-ce algoritmasının programı $p = 3, 5, 7$ için $H^1(\mathfrak{sl}_2, V(p - 2)) \neq 0$ verir. Demek ki lemmalar ve @cor:lieh-reducible, karakteristiğin $0$ olmasını gerektirir. @exr:lieh-char-p, tümleyeni olmayan bir alt modül bulur.
:::

::: check chk:lieh-whitehead
1. $V(1)$ üzerinde $c$'yi matrislerden hesaplayın.
2. $\dim M$ sonlu ise karakteristik $0$'da $H^q(\mathfrak{sl}_2, M) \cong H^q(\mathfrak{sl}_2, k) \otimes M^{\mathfrak{sl}_2}$ olduğunu gösterin.
3. @thm:lieh-casimir teoreminin ispatı karakteristiğin $0$ olmasını nerede kullanır?
:::
