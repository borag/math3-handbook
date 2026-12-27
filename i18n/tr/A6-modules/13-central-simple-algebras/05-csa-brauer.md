---
title: Brauer grubu
source: content/A6-modules/13-central-simple-algebras/05-csa-brauer.md
source_hash: "8306aed4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her merkezî basit cebir, merkezî bir $D$ bölme cebiri için $M_n(D)$ biçimindedir. $n$ boyunu göz ardı edersek tensör çarpımı bu bölme cebirleri üzerinde bir grup işlemi olur. Bu gruba $k$'nin Brauer grubu denir.

## Brauer denkliği

Bir $A$ cebiri için $M_m(A)$ matris halkası, $a \otimes E_{rs} \mapsto aE_{rs}$ ile $A \otimes M_m(k)$'ye izomorftur. Burada $aE_{rs}$, $(r, s)$ yerinde $a$ olan matristir. Blok matrisler $M_m(M_r(D)) \cong M_{mr}(D)$ verir.

::: definition def:csa-brauer-equivalence (Brauer denkliği)
$k$ üzerinde iki merkezî basit cebir $A$ ve $B$, bazı $m, n \geq 1$ için $M_m(A) \cong M_n(B)$ ise **Brauer denk**tir (Brauer equivalent). $A$'nın sınıfını $[A]$ ile yazarız.
:::

::: lean def:csa-brauer-equivalence
:::

$A \cong M_r(D)$ ve $B \cong M_s(D')$ olsun; $D$ ve $D'$ bölme cebirleridir. $M_m(A) \cong M_n(B)$ ise $M_{mr}(D) \cong M_{ns}(D')$ olur ve @thm:artw-wedderburn içindeki teklik gereğince $D \cong D'$ bulunur. Tersine, $D \cong D'$ ise $M_s(A) \cong M_{rs}(D) \cong M_r(B)$ olur. Yani $A$ ve $B$, ancak ve ancak bölme cebirleri izomorf ise Brauer denktir. Bu, Brauer denkliğinin bir denklik bağıntısı olduğunu ve her sınıfın izomorfizma farkıyla tek bir bölme cebiri içerdiğini gösterir. Örneğin $[M_n(k)] = [k]$ ve $[M_n(\mathbb{H})] = [\mathbb{H}]$.

::: theorem thm:csa-brauer-group (Brauer grubu) {lean="none: Mathlib has the Brauer group only as a set of classes with no group law"}
$k$ üzerindeki merkezî basit cebirlerin sınıfları, şu işlemle bir $\operatorname{Br}(k)$ değişmeli grubu oluşturur:
$$ [A][B] = [A \otimes B], \qquad 1 = [k], \qquad [A]^{-1} = [A^{\mathrm{op}}] . $$
:::

$\operatorname{Br}(k)$ grubuna $k$'nin **Brauer grubu** (Brauer group) denir; ad, Brauer'in 1929 tarihli makalesinden gelir [@brauer1929].

::: proof
$A \otimes B$ cebiri, @thm:csa-tensor gereğince merkezî basittir. Çarpım iyi tanımlıdır: $M_m(A) \cong M_{m'}(A')$ ise şu izomorfizmalar vardır:
$$ M_m(A \otimes B) \cong M_m(k) \otimes A \otimes B \cong M_m(A) \otimes B \cong M_{m'}(A') \otimes B \cong M_{m'}(A' \otimes B) , $$
ve aynısı $B$ için de geçerlidir. $(a \otimes b) \otimes c \mapsto a \otimes (b \otimes c)$, $a \otimes b \mapsto b \otimes a$ ve $a \otimes 1 \mapsto a$ dönüşümleri, @lem:csa-commuting gereğince cebir izomorfizmalarıdır. Vektör uzaylarının aynı dönüşümleri birebir örten olduğu için bunlar da birebir örtendir. Böylece çarpım birleşmeli ve değişmelidir, $[k]$ birim elemandır. @prop:csa-opposite gereğince $[A][A^{\mathrm{op}}] = [M_N(k)] = [k]$ olur.
:::

@fig:csa-brauer, $\mathbb{R}$ üzerindeki iki sınıfın cebirlerini gösterir.

**Cebirsel kapalı cisimler.** $k$ cebirsel kapalı ise @cor:artw-closed ispatı, $k$ üzerindeki tek bölme cebirinin $k$ olduğunu gösterir. Yani $\operatorname{Br}(k) = 0$ olur. Örneğin $\operatorname{Br}(\mathbb{C}) = 0$.

**Kuaterniyon cebirleri.** $(a, b)_k$ içinde $x \mapsto \bar x$ eşlenik alma dönüşümü, @prop:csa-quaternion-norm gereğince $(a, b)_k \to (a, b)_k^{\mathrm{op}}$ izomorfizmasıdır. Bu yüzden $[(a, b)_k]^{-1} = [(a, b)_k]$ olur ve her kuaterniyon cebirinin $\operatorname{Br}(k)$ içindeki mertebesi $1$ ya da $2$'dir. Mertebesi ancak ve ancak $(a, b)_k \cong M_2(k)$ ise $1$'dir.

## Frobenius teoremi

Sonraki teoremde $D$'nin $\mathbb{R}$ üzerinde merkezî olması gerekmez.

::: theorem thm:csa-frobenius (Frobenius teoremi) {lean="none: Frobenius' theorem on real division algebras is not in Mathlib"}
$\mathbb{R}$ üzerindeki her bölme cebiri $\mathbb{R}$, $\mathbb{C}$ ya da $\mathbb{H}$'ye izomorftur.
:::

Bölüm 11 bunu @sec:artw-artin-wedderburn kısmında ifade etti. Frobenius onu 1878'de ispatladı [@frobenius1878]. İspat, $D$ içindeki saf kuaterniyonları bulur.

::: proof
**Her eleman bir gerçek sayıdır ya da derecesi $2$'dir.** $x \in D$ olsun. $\mathbb{R}[x]$ halkası değişmelidir, sıfır bölen içermez ve sonlu boyutludur. Bu yüzden @cor:artw-closed ispatındaki gibi bir cisimdir. Dolayısıyla $x$'in $\mathbb{R}$ üzerindeki minimal polinomu indirgenemezdir. [[fundamental-theorem-of-algebra|Cebirin temel teoremi]] gereğince derecesi $1$ ya da $2$'dir (@sec:irrt-eisenstein).

**$V$ kümesi.** $V = \{ x \in D : x^2 \in \mathbb{R} \text{ ve } x^2 \leq 0 \}$ olsun. $x \notin \mathbb{R}$ ise minimal polinomu $\beta^2 < 4\gamma$ olmak üzere $t^2 + \beta t + \gamma$ biçimindedir. O zaman $y = x + \beta/2$ için $y^2 = \beta^2/4 - \gamma < 0$ olur, yani $y \in V$. Ayrıca $\mathbb{R} \cap V = 0$ olur. Böylece $D = \mathbb{R} + V$ olur ve $V$ bir alt uzay olduğunda toplam direkttir.

**$V$ bir alt uzaydır.** $V$, gerçek katlar altında kapalıdır. $x, y \in V$ doğrusal bağımsız olsun. O zaman $1, x, y$ doğrusal bağımsızdır. Gerçekten, değilse $y = \alpha + \beta x$ olur. $\beta = 0$ ise $y \in \mathbb{R} \cap V = 0$ olur. $\beta \neq 0$ ise $y^2 = \alpha^2 + 2\alpha\beta x + \beta^2 x^2$ eşitliği $\alpha = 0$ olmasını gerektirir. İkisi de $x$ ve $y$'nin bağımsızlığına aykırıdır. Şimdi $x + y \notin \mathbb{R}$ ve $x - y \notin \mathbb{R}$ olduğundan, $p, q, r, s \in \mathbb{R}$ için $(x + y)^2 = p(x + y) + q$ ve $(x - y)^2 = r(x - y) + s$ yazılır. İki sol tarafın toplamı $2x^2 + 2y^2 \in \mathbb{R}$'dir. Bu yüzden $(p + r)x + (p - r)y \in \mathbb{R}$ olur ve $p = r = 0$ çıkar. O zaman $(x + y)^2 = q$ olur. $q \geq 0$ ise $(x + y - \sqrt q)(x + y + \sqrt q) = 0$ olur, yani $x + y = \pm\sqrt q \in \mathbb{R}$ çıkar. Bu yanlıştır. Demek ki $q < 0$ ve $x + y \in V$.

**Bir iç çarpım.** $x, y \in V$ için $xy + yx = (x + y)^2 - x^2 - y^2 \in \mathbb{R}$ olur. Bu yüzden $\langle x, y \rangle = -\frac{1}{2}(xy + yx)$, $V$ üzerinde simetrik bir çift doğrusal formdur ve $x \neq 0$ için $\langle x, x \rangle = -x^2 > 0$ olur. $V$'nin birbirine ortogonal iki elemanı ters değişmelidir.

**Üç durum.** $V = 0$ ise $D = \mathbb{R}$ olur. $\dim V = 1$ ise $i^2 = -1$ olmak üzere $V = \mathbb{R}i$ olur ve $D \cong \mathbb{C}$ bulunur. $\dim V \geq 2$ olsun ve $V$ içinde ortonormal $i, j$ alın. O zaman $i^2 = j^2 = -1$ ve $ji = -ij$ olur, bu yüzden @lem:csa-quaternion-maps bir $\mathbb{H} = (-1, -1)_{\mathbb{R}} \to D$ homomorfizması verir. $\mathbb{H}$ basit olduğu için bu homomorfizma birebirdir. Görüntüsünün tabanı $1, i, j, ij$'dir. Burada $ij \in V$, $i$ ve $j$'ye ortogonaldir; çünkü $(ij)^2 = -1$ ve $i(ij) = -j = -(ij)i$, $j$ için de aynısı geçerlidir. $V$ içinde $e \neq 0$ olan ve $i$, $j$, $ij$'ye ortogonal bir $e$ olduğunu varsayalım. O zaman $e$, $i$ ve $j$ ile ters değişmelidir, dolayısıyla $e(ij) = -iej = (ij)e$ olur. $e$ aynı zamanda $ij$ ile de ters değişmelidir, bu yüzden $2e(ij) = 0$ ve $e = 0$ çıkar. Böylece $V$'nin tabanı $i, j, ij$'dir ve $D \cong \mathbb{H}$ olur.
:::

## Gerçek sayıların Brauer grubu

@thm:csa-frobenius gereğince $\mathbb{R}$ üzerindeki merkezî bölme cebirleri $\mathbb{R}$ ve $\mathbb{H}$'dir. $\mathbb{C}$ cismi $\mathbb{R}$ üzerinde merkezî değildir. Bu yüzden $\operatorname{Br}(\mathbb{R})$'nin iki elemanı vardır, $[\mathbb{R}]$ ve $[\mathbb{H}]$. Yani şu izomorfizma vardır:
$$ \operatorname{Br}(\mathbb{R}) \cong \mathbb{Z}/2 . $$ {#eq:csa-br-r}
$[\mathbb{H}]^2 = 1$ bağıntısı $\mathbb{H} \otimes_{\mathbb{R}} \mathbb{H} \cong M_4(\mathbb{R})$ demektir. $x \mapsto \bar x$ bir $\mathbb{H} \to \mathbb{H}^{\mathrm{op}}$ izomorfizması olduğundan, @prop:csa-opposite bu izomorfizmayı açıkça verir: $p \otimes q$, $\mathbb{H} = \mathbb{R}^4$ üzerinde $x \mapsto px\bar q$ gerçek doğrusal dönüşümüne gider.

::: figure fig:csa-brauer {fig=a6-csa-brauer width=0.95}
$\mathbb{R}$ üzerindeki merkezî basit cebirler, izomorfizma farkıyla, iki satırda. $[\mathbb{R}]$ sınıfı boyutu $n^2$ olan $M_n(\mathbb{R})$ cebirlerini, $[\mathbb{H}]$ sınıfı boyutu $4n^2$ olan $M_n(\mathbb{H})$ cebirlerini içerir. Tensör çarpımı sınıfları $\mathbb{Z}/2$ içinde toplar: $\mathbb{H} \otimes \mathbb{H} \cong M_4(\mathbb{R})$.
:::

Demek ki gerçek sayılar üzerindeki bir merkezî basit cebir $M_n(\mathbb{R})$ ya da $M_n(\mathbb{H})$'dir. Gerçek sayılar üzerindeki bir kuaterniyon cebiri $(a, b)_{\mathbb{R}}$, $a < 0$ ve $b < 0$ ise $\mathbb{H}$, aksi halde $M_2(\mathbb{R})$'dir (@exr:csa-real-quaternions).

::: check chk:csa-brauer
1. $\mathbb{H} \otimes \mathbb{H} \otimes \mathbb{H}$ cebiri $\operatorname{Br}(\mathbb{R})$ içinde hangi sınıftadır ve boyutu kaçtır?
2. $\mathbb{C}$ neden $\operatorname{Br}(\mathbb{R})$ içinde değildir?
3. $M_2(\mathbb{H}) \cong M_4(\mathbb{R})$ midir?
:::
