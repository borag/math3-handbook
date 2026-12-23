---
title: "Dual eğri ve jenerik pürüzsüzlük"
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/07-tspc-dual.md
source_hash: "2609be5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teğet doğruların eğrisi

Bir nokta $\mathbb{P}^2$ içindeki bir eğri boyunca hareket ederken teğet doğrusu $\check{\mathbb{P}}^2$ dual düzlemi içindeki bir eğri boyunca hareket eder.

::: definition def:tspc-dual (Dual varyete)
$X \subsetneq \mathbb{P}^n$ indirgenemez bir projektif varyete olsun. $X$'in en az bir $p$ pürüzsüz noktası için $\mathbb{T}_pX$'i içeren bütün hiperdüzlemlerin kümesinin $X^* \subseteq \check{\mathbb{P}}^n$ kapanışına **dual varyete** (dual variety) denir. $X$, $\mathbb{P}^2$ içinde bir eğri ise $X^*$'a **dual eğri** (dual curve) deriz.
:::

::: lean def:tspc-dual
:::

@thm:tspc-bertini teoreminin ispatındaki kötü hiperdüzlemler $X^*$'ın noktalarıdır. Bir konik için $X^*$'ı bir matrisle bulabiliriz. Karakteristik $2$ değilken kuadratik formu simetrik bir $A$ matrisiyle $v^{\mathsf{T}}Av$ olarak yazın. Formun $v$'deki türevleri $2Av$'nin elemanlarıdır. Bunlar $0$ ise $v^{\mathsf{T}}Av = 0$ da olur. Demek ki form ancak ve ancak $A$ tersinir ise pürüzsüzdür ve o zaman konik indirgenemezdir (@thm:pvar-quadrics).

::: proposition prop:tspc-dual-conic (Bir koniğin duali) {lean="none: the dual of a conic needs the tangent lines of a conic and the closure in the dual plane, a computation with Projectivization that Mathlib does not give as a short proof"}
$\operatorname{char} k \ne 2$ ve $C = \{ [v] \in \mathbb{P}^2 : v^{\mathsf{T}}Av = 0 \}$ olsun; burada $A$ tersinir simetrik bir matristir. O zaman şu geçerlidir:
$$ C^* = \{ [w] \in \check{\mathbb{P}}^2 : w^{\mathsf{T}}A^{-1}w = 0 \} , $$
ve $C^{**} = C$ olur.
:::

::: proof
$v$'deki kısmi türevlerin $2Av$ vektörü $0$ değildir. Demek ki $[v]$'deki teğet doğrunun katsayı vektörü $w = Av$'dir. $[v] \mapsto [Av]$ dönüşümü bir $\mathbb{P}^2 \to \check{\mathbb{P}}^2$ izomorfizmasıdır ve $w^{\mathsf{T}}A^{-1}w = v^{\mathsf{T}}Av$'dir. Demek ki teğet doğruların kümesi sağ taraftaki koniktir ve zaten kapalıdır. $C^*$'ın matrisi $A^{-1}$'dir, dolayısıyla $C^{**}$'ın matrisi $A$'dır.
:::

$C^{**} = C$ eşitliğinin geometrik bir anlamı vardır (@fig:tspc-dual). $\mathbb{P}^2$'nin $q$ noktaları dual düzlemin doğrularıdır. Böyle bir doğru, ancak ve ancak $q$, $C$ üzerindeyse $C^*$'a teğettir. Demek ki bir konik teğet doğrularıyla belirlenir.

::: figure fig:tspc-dual {fig=g7-tspc-dual width=0.95}
$x^2 + 4y^2 = 1$ koniği ve duali $u^2 + v^2/4 = 1$; burada $(u, v)$, $ux + vy = 1$ doğrusudur. Soldaki üç teğet doğru sağda üç noktadır. $q$'dan geçen iki teğet doğru, $q$'ya ait doğru üzerinde iki nokta verir.
:::

Tam sayılarla ya da sonlu bir cisimde hesaplamak için $A^{-1} = \operatorname{adj} A/\det A$'nın yerine $\operatorname{adj} A$ ek matrisini kullanırız. Aynı koniği verir.

::: algorithm alg:tspc-dual (Dual konik)
*Girdi:* $p \ne 2$ ve $\det A \ne 0$ olmak üzere $\mathbb{F}_p$ üzerinde simetrik bir $3 \times 3$ matris $A$. *Çıktı:* dual koniğin matrisi.

1. $A$'nın dokuz kofaktörünü hesaplayın. $i$ satırındaki ve $j$ sütunundaki eleman, $a_{ji}$'nin kofaktörüdür.
:::

`mod` fonksiyonu $p$ modunda indirger.

```go file=examples/G7/tangent/tangent.go region=dual
var b [3][3]int
for i := range 3 {
    for j := range 3 {
        i1, i2 := (i+1)%3, (i+2)%3 // the other two rows
        j1, j2 := (j+1)%3, (j+2)%3 // the other two columns
        b[j][i] = mod(a[i1][j1]*a[i2][j2]-a[i1][j2]*a[i2][j1], p)
    }
}
return b
```

$3$ modundaki indisler kofaktörlerin işaretlerini verir. Programı iki kez uygularsak $\operatorname{adj}(\operatorname{adj} A) = \det(A) \cdot A$ elde ederiz; bu yine $C$ koniğidir.

Karakteristik $2$'de önerme yanlıştır. $F$ üç değişkenli pürüzsüz bir kuadratik form ve $C = V(F)$ olsun. $F$'nin $v$'deki türevleri bir $Bv$ vektörü oluşturur; burada $B$ simetriktir ve $x^2$'nin türevi $0$ olduğundan köşegeninde sıfırlar vardır. Boyu $3$ olan böyle bir matris için $\det B = 2b_{12}b_{13}b_{23} = 0$'dır. Demek ki $Bu = 0$ olan bir $u \ne 0$ vektörü vardır. O zaman bütün $v$'ler için $u^{\mathsf{T}}(Bv) = (Bu)^{\mathsf{T}}v = 0$ olur: bütün teğet doğrular $[u]$ noktasından geçer. Demek ki $C^*$, $\check{\mathbb{P}}^2$'nin bir doğrusunun içindedir ve $C$ ondan bulunamaz. $xz = y^2$ için $[a : b : c]$'deki teğet doğru $cx + az = 0$'dır ve ortak nokta $[0 : 1 : 0]$'dır (@fig:tspc-char2).

::: figure fig:tspc-char2 {fig=g7-tspc-char2 width=0.62}
$\mathbb{F}_4 = \{ 0, 1, \omega, \omega^2 \}$ cismi üzerinde $xz = y^2$ koniği, $z = 1$ haritasında; sonsuzdaki doğru en üsttedir. Beş noktası vardır. Bunların beş teğet doğrusu, koniğin üzerinde olmayan tek bir ortak noktadan geçer.
:::

Karakteristik $0$'da $X^{**} = X$ eşitliği, $X \ne \emptyset$ olan her indirgenemez $X \subsetneq \mathbb{P}^n$ projektif varyetesi için geçerlidir. Bu, bidualite teoremidir (@exr:tspc-biduality).

## Genel lifler

$\varphi : X \to Y$, $X$'in pürüzsüz olduğu bir morfizma olsun. Genel lifler pürüzsüz müdür?

::: example ex:tspc-cusp-family (Sivri noktalı eğrilerin bir ailesi)
$\varphi : \mathbb{A}^2 \to \mathbb{A}^1$, $\varphi(x, y) = y^2 - x^3$ olsun. $t$ üzerindeki lif $y^2 = x^3 + t$ eğrisidir ve ideali $y^2 - x^3 - t$ ile üretilir. Türevler $-3x^2$ ve $2y$'dir.

- $\operatorname{char} k \ne 2, 3$ ise tekil bir noktada $x = y = 0$, o zaman da $t = 0$ olur. Demek ki yalnızca $0$ üzerindeki lif tekildir.
- $\operatorname{char} k = 3$ ve $\tau^3 = t$ olsun. O zaman $x^3 + t = (x + \tau)^3$ olur. Her $t$ için lif, tekil noktası $(-\tau, 0)$ olan $y^2 = (x + \tau)^3$ sivri noktalı eğrisidir.
- $\operatorname{char} k = 2$ ve $\tau^2 = t$ olsun. O zaman $y^2 - t = (y - \tau)^2$ olur. Her $t$ için lif, tekil noktası $(0, \tau)$ olan $(y - \tau)^2 = x^3$ sivri noktalı eğrisidir.

Demek ki $2$ ve $3$ karakteristiklerinde, düzlem pürüzsüz olduğu hâlde her lif tekildir.
:::

::: lemma lem:tspc-generic-surjective (Genel bir noktada örten) {lean="none: Mathlib has no separable function fields of varieties and no differentials of morphisms of varieties, so this lemma has no statement there"}
$\operatorname{char} k = 0$ ve $\varphi : X \to Y$, indirgenemez kuazi projektif varyetelerin baskın bir morfizması olsun. $X$'in, $\varphi(p)$'nin $Y$'nin pürüzsüz bir noktası ve $d_p\varphi$'nin örten olduğu $p$ pürüzsüz noktalarından oluşan, boş olmayan bir açık küme vardır.
:::

::: proof
$r = \dim X$ ve $s = \dim Y$ olsun. $Y$'nin yerine pürüzsüz noktalardan oluşan boş olmayan bir afin açık kümeyi, $X$'in yerine de bunun ters görüntüsü içinde pürüzsüz noktalardan oluşan boş olmayan bir afin açık kümeyi koyabiliriz. $k(Y)$'yi $\varphi^*$ ile $k(X)$'in bir alt cismi olarak görürüz. $k[Y]$'nin üreteçleri arasında $k(Y)$'nin bir $t_1, \dots, t_s$ aşkınlık tabanı vardır. $k[X]$'in bazı $t_{s + 1}, \dots, t_r$ elemanlarıyla bu, $k(X)$'in bir aşkınlık tabanı olur. $x_1, \dots, x_m$, $X$ üzerindeki koordinatlar olsun. Her $x_j$, $k(t_1, \dots, t_r)$ üzerinde cebirseldir. $P_j(T_1, \dots, T_r, U)$, $k(X)$ içinde $P_j(t_1, \dots, t_r, x_j) = 0$ olan ve $U$'ya göre derecesi pozitif olan bir polinom olsun ve bu derece olabildiğince küçük olsun. $\operatorname{char} k = 0$ olduğundan $\partial P_j/\partial U$ türevi sıfır polinomu değildir. $e_j = \partial P_j/\partial U(t_1, \dots, t_r, x_j)$ olsun. $\partial P_j/\partial U$'nun $U$'ya göre derecesi pozitif ise $P_j$'nin derecesi olabildiğince küçük olduğundan $k(X)$ içinde $e_j \ne 0$'dır. Aksi hâlde bu, $T_1, \dots, T_r$ değişkenli, sıfırdan farklı bir polinomdur. O zaman $t_1, \dots, t_r$ cebirsel bağımsız olduğundan $e_j \ne 0$'dır.

Bütün $j$'ler için $e_j(p) \ne 0$ olan $p \in X$ noktaları boş olmayan bir açık küme oluşturur. $p$ bunlardan biri ve $v \in T_pX$, bütün $i$'ler için $d_pt_i(v) = 0$ olan bir vektör olsun. $P_j(t_1, \dots, t_r, x_j) = 0$'a $d_p$'yi uygularız ve $e_j(p) \, d_px_j(v) = 0$ elde ederiz. Demek ki $v$'nin bütün koordinatları $0$'dır. Bu nedenle $r$ boyutlu $T_pX$ uzayı üzerindeki $r$ tane $d_pt_1, \dots, d_pt_r$ doğrusal formunun $0$'dan başka ortak sıfırı yoktur ve bunlar doğrusal bağımsızdır. $i \le s$ için zincir kuralı gereğince $d_pt_i = d_{\varphi(p)}t_i \circ d_p\varphi$'dir. Demek ki $d_p\varphi$'nin rankı en az $s$'dir. $\varphi(p)$ pürüzsüz olduğundan da $s = \dim T_{\varphi(p)}Y$'dir.
:::

Karakteristik $0$ tek bir yerde kullanılır: $\partial P_j/\partial U$ türevi $0$ değildir. $x \mapsto t = x^p$ Frobenius dönüşümü için bağıntı $P(T, U) = U^p - T$'dir ve $\partial P/\partial U = 0$'dır.

::: theorem thm:tspc-generic-smooth (Jenerik pürüzsüzlük) {lean="none: Mathlib has no morphisms of varieties with differentials and no theorem on the dimension of fibres, so generic smoothness has no statement there"}
$\operatorname{char} k = 0$ olsun. $\varphi : X \to Y$, $X$ pürüzsüz olmak üzere, indirgenemez kuazi projektif varyetelerin baskın bir morfizması ve $r = \dim X$, $s = \dim Y$ olsun. $Y$'nin pürüzsüz noktalarından oluşan, boş olmayan öyle bir $V \subseteq Y$ açık kümesi vardır ki her $q \in V$ için $\varphi^{-1}(q)$ lifi boş değildir, pürüzsüzdür ve saf boyutu $r - s$'dir. Böyle bir lifin her $p$ noktasında $d_p\varphi$ örtendir ve çekirdeği $T_p\varphi^{-1}(q)$'dur.
:::

::: proof
$Y$'nin yerine pürüzsüz noktalarının açık kümesini, $X$'in yerine de ters görüntüyü koyabiliriz. $W \subseteq X$, $d_p\varphi$'nin rankının $s$'den küçük olduğu $p$ noktalarının kümesi olsun.

*$W$ kapalıdır.* Bu, $X \subseteq \mathbb{A}^m$ ve $\varphi$ polinomlarla verilmiş olmak üzere, afin açık kümelerde kontrol edilebilir. $J(p)$, @eq:tspc-kernel içindeki, $X$'e ait matris ve $M(p)$, $\varphi$'nin @eq:tspc-jacobian matrisi olsun. $d_p\varphi$'nin çekirdeği $J(p)$ ile $M(p)$'nin ortak çekirdeğidir. Demek ki $d_p\varphi$'nin rankı, ancak ve ancak satırları $J(p)$ ile $M(p)$'nin satırları olan matrisin rankı $m - r + s$'den küçükse $s$'den küçüktür. Bu, minörler üzerinde bir koşuldur.

*$W$'nin hiçbir bileşeni $Y$'ye baskın değildir.* $W'$, $W$'nin bir bileşeni olsun ve $\varphi(W')$'nün $Y$ içinde yoğun olduğunu varsayın. $W' \to Y$ için @lem:tspc-generic-surjective gereğince $T_pW' \to T_{\varphi(p)}Y$'nin örten olduğu bir $p \in W'$ noktası vardır. Bu dönüşüm $d_p\varphi$'nin $T_pW' \subseteq T_pX$'e kısıtlamasıdır. Demek ki $d_p\varphi$ örtendir ve rankı $s$'dir. Bu, $p \in W$ ile çelişir.

*$V$ kümesi.* @thm:vdim-fibres gereğince, üzerinde liflerin boş olmadığı ve saf boyutlarının $r - s$ olduğu, boş olmayan bir açık küme vardır. $W$'nin sonlu sayıdaki bileşeninin görüntülerinin kapanışlarını ondan çıkarırız ve geriye kalana $V$ deriz. $q \in V$, $F = \varphi^{-1}(q)$ ve $p \in F$ olsun. O zaman $p \notin W$'dir, dolayısıyla $d_p\varphi$ örtendir ve çekirdeğinin boyutu $r - s$'dir. @eq:tspc-dim-bound ve @prop:tspc-fibre gereğince şu geçerlidir:
$$ r - s = \dim_p F \le \dim T_pF \le \dim \ker d_p\varphi = r - s . $$
Demek ki $F$, $p$'de pürüzsüzdür ve $T_pF$ çekirdektir.
:::

@fig:tspc-generic, karakteristik $0$'ı @ex:tspc-cusp-family ile karşılaştırır.

::: figure fig:tspc-generic {fig=g7-tspc-generic width=0.95}
Solda: karakteristik $0$'da $x^2 + y^2 = t$ lifleri. Yalnızca $0$ üzerindeki lif tekildir. Sağda: $\overline{\mathbb{F}}_2$ üzerinde $y^2 - x^3$'ün bütün lifleri sivri noktalı eğrilerdir; bir taslak olarak çizilmiştir. $W$ kümesi $x = 0$ doğrusudur ve tabana baskındır.
:::

Karakteristik $2$'deki örnekte $\varphi$'nin diferansiyeli $(x^2, 0)$'dır. Genel bir noktada örtendir, dolayısıyla lemmanın sonucu düzlem için doğrudur. Ama $W$, $x = 0$ doğrusudur ve $\varphi$ onun üzerinde $y \mapsto y^2$ Frobenius dönüşümüdür. Demek ki lemma $W$ için yanlıştır.

Karakteristik $0$'da @thm:tspc-generic-smooth teoremini, varyeteleri transversal bir konuma taşımak için kullanabiliriz. $X$ ve $Y$, $\mathbb{P}^n$'nin pürüzsüz alt varyeteleri ve $g$, $\mathrm{GL}_{n + 1}(k)$ içinde genel bir matris olsun. O zaman $gX$ ve $Y$ transversal kesişir. Kleiman'ın bu teoremi @exr:tspc-kleiman alıştırmasıdır.

::: check chk:tspc-dual
1. Karakteristik $\ne 2$ iken $xz = y^2$ koniğinin dual eğrisini bulun ve $[1 : 1 : 1]$'deki teğet doğrunun onun üzerinde bir nokta verdiğini kontrol edin.
2. $\mathbb{P}^n$'nin bir noktasının dual varyetesi nedir ve $\mathbb{P}^2$ içindeki bir doğrunun dual varyetesi nedir?
3. $\varphi : \mathbb{A}^2 \to \mathbb{A}^1$, $\varphi(x, y) = xy$ olsun. İspattaki $W$ kümesini ve olabilecek en büyük $V$'yi her karakteristikte bulun.
:::
