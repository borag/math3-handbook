---
title: "Düz taban değişimi"
source: content/G14-cohomology-of-schemes/02-cech-cohomology/07-cech-flat-base-change.md
source_hash: "2ca80a33"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Taban değişimi dönüşümü

$X$ bir $A$ halkası üzerindeki denklemlerle tanımlansın ve $A \to B$ bir halka homomorfizması olsun. $B$ üzerindeki aynı denklemler $X_B = X \times_{\operatorname{Spec} A} \operatorname{Spec} B$'yi tanımlar. $X_B$'nin kohomolojisi, $X$'in kohomolojisinin $B$ ile tensör çarpımı mıdır? Doğru için öyledir: @ex:cech-line örneğinin tek terimlileri her halka üzerinde bir tabandır.

Önce sınıfların geri çekilmesi gerekir. $h : X' \to X$ şemaların bir morfizması ve $\mathcal{F}$ bir $\mathcal{O}_X$-modülü olsun. A10 bir $H^i(X, \mathcal{F}) \to H^i(X', h^{-1}\mathcal{F})$ dönüşümü verir (@prop:drvf-pullback). $h^{-1}\mathcal{F} \to h^\ast\mathcal{F}$ ile şunu elde ederiz:
$$ h^\ast : H^i(X, \mathcal{F}) \to H^i(X', h^\ast\mathcal{F}) . $$ {#eq:cech-pullback}
Godement çözülümü üzerinde bu, bir $(s_x)_{x \in X}$ filiz ailesini $(h^\ast s_{h(x')})_{x' \in X'}$ ailesine gönderir. @prop:drvf-pullback önermesindeki biriciklik gereğince bu, aynı dönüşümü betimler. Betimleme, $h^\ast$'ın açık kümelere kısıtlamalarla, Mayer-Vietoris dizisiyle ve, $X$'in bir $\mathfrak{U}$ açık örtüsü ile $X'$'nün $h^{-1}(\mathfrak{U})$ açık örtüsü için, $\kappa$ karşılaştırma dönüşümüyle değişmeli olduğunu gösterir.

Şimdi $X' = X \times_Y Y'$ ve $\mathcal{F}' = g'^\ast\mathcal{F}$ ile @fig:cech-base-change içindeki kareyi ele alın. $V \subseteq Y$ ve $V' \subseteq g^{-1}(V)$ açık kümeleri için $f^{-1}(V)$ üzerindeki bir sınıfı geri çeker ve kısıtlarız:
$$ H^i(f^{-1}(V), \mathcal{F}) \to H^i(g'^{-1}(f^{-1}(V)), \mathcal{F}') \to H^i(f'^{-1}(V'), \mathcal{F}') . $$ {#eq:cech-base-change-local}
Bu dönüşümler $\mathcal{O}_Y(V)$ üzerinde doğrusaldır. Bir $R^if_\ast\mathcal{F} \to g_\ast R^if'_\ast\mathcal{F}'$ morfizması verirler ve $g^\ast$, $g_\ast$'ın sol eşleniği olduğundan, şu *taban değişimi dönüşümünü* verirler:
$$ g^\ast R^if_\ast\mathcal{F} \to R^if'_\ast\mathcal{F}' . $$ {#eq:cech-base-change}

::: figure fig:cech-base-change {fig=g14-cech-base-change width=0.95}
Bir taban değişiminin karesi. Taban değişimi dönüşümü $X$'ten $Y'$'ye iki yolu karşılaştırır: $f$ boyunca kohomoloji alıp $g$ ile geri çekmek ya da $g'$ ile geri çekip $f'$ boyunca kohomoloji almak.
:::

## Teorem

::: theorem thm:cech-flat-base-change (Düz taban değişimi) {lean="none: the statement uses higher direct images of quasi-coherent sheaves, which this library has not stated yet"}
$f : X \to Y$ bir kuazi kompakt ve kuazi ayrılmış morfizma, $g : Y' \to Y$ bir düz morfizma ve $\mathcal{F}$, $X$ üzerinde bir kuazi koherent demet olsun. O zaman @eq:cech-base-change taban değişimi dönüşümü her $i \geq 0$ için bir izomorfizmadır. Özel olarak $Y = \operatorname{Spec} A$, $Y' = \operatorname{Spec} B$ ve $B$, $A$ üzerinde düz ise
$$ B \otimes_A H^i(X, \mathcal{F}) \to H^i(X_B, \mathcal{F}_B) $$ {#eq:cech-flat-affine}
bir izomorfizmadır; burada $\mathcal{F}_B$, $\mathcal{F}$'nin $X_B$'ye geri çekmesidir.
:::

Teoremin adı **düz taban değişimi**dir (flat base change). $X$ ayrılmış ve $Y = \operatorname{Spec} A$ ise kısa bir neden vardır. $B$ üzerindeki Čech kompleksi, $A$ üzerindeki Čech kompleksinin $B$ ile tensör çarpımıdır ve bir düz tensör çarpımı, bir kompleksin kohomolojisiyle değişmelidir. Kuazi ayrılmış $X$ için her defasında bir afin parça ekleriz. Bir düz tensör çarpımından sonra tam kalan Mayer-Vietoris dizisini kullanırız.

::: proof
*Afin durum.* $Y = \operatorname{Spec} A$ ve $Y' = \operatorname{Spec} B$ olsun. $U \subseteq X$ açık ve kuazi kompakt kümesi için $U_B$, $U$'nun $X_B$'deki ters görüntüsü ve $P(U)$, $B \otimes_A H^i(U, \mathcal{F}) \to H^i(U_B, \mathcal{F}_B)$'nin her $i \geq 0$ için bir izomorfizma olduğu ifadesi olsun. $U = \operatorname{Spec} C$ afin ve $\mathcal{F}|_U = \widetilde{M}$ olsun. O zaman $U_B = \operatorname{Spec}(B \otimes_A C)$'dir ve $\mathcal{F}_B|_{U_B}$, $(B \otimes_A C) \otimes_C M = B \otimes_A M$ modülüne aittir (@prop:qcoh-tilde-rules). Demek ki $P(U)$, $i = 0$ için geçerlidir; $i > 0$ için @thm:cech-affine gereğince iki yan da $0$'dır.

Şimdi $P(U)$, $P(V)$ ve $P(U \cap V)$'yi varsayın. $U$ ve $V$'nin Mayer-Vietoris dizisi, düz $A$-modülü $B$ ile tensör çarpımından sonra tam kalır. $U_B \cap V_B = (U \cap V)_B$ olduğundan bu dizi $U_B$ ve $V_B$'nin dizisine gider. Beş lemması (@thm:chcx-five) gereğince $P(U \cup V)$ geçerlidir. Demek ki $P(X)$, @lem:cech-induction lemmasından çıkar.

*Genel durum.* İddia $Y'$ üzerinde yereldir. $V' = \operatorname{Spec} B$, $Y$'nin bir $V = \operatorname{Spec} A$ afin açık kümesi için $g(V') \subseteq V$ olan, $Y'$'nün bir afin açık kümesi olsun. O zaman $B$, $A$ üzerinde düzdür (@prop:flm-affine). $f'$ morfizması da kuazi kompakt ve kuazi ayrılmıştır (@prop:mph-permanence). @thm:cech-direct-image gereğince @eq:cech-base-change dönüşümünün iki yanı da $V'$ üzerinde kuazi koherenttir ve $B \otimes_A H^i(f^{-1}(V), \mathcal{F})$ ve $H^i(f'^{-1}(V'), \mathcal{F}')$ $B$-modüllerine aittir. Bunların arasındaki dönüşüm afin durumdakidir.
:::

$A \to A_a$ yerelleştirmesi düzdür ve bu durum, tabandan gelen bir fonksiyon için @prop:cech-localize önermesidir. Sık kullanılan öteki durum bir $k \subseteq K$ cisim genişlemesidir. O zaman $H^i(X_K, \mathcal{F}_K) = K \otimes_k H^i(X, \mathcal{F})$'dir, dolayısıyla $h^i$ boyutları değişmez.

::: example ex:cech-conic (Gerçek noktası olmayan bir konik)
$C \subseteq \mathbb{P}^2_{\mathbb{R}}$, $x^2 + y^2 + z^2 = 0$ ile verilsin ve $\mathcal{O}_C(n)$, $\mathcal{O}(n)$'nin kısıtlaması olsun. Gerçek koordinatlı hiçbir noktası yoktur, dolayısıyla $\mathbb{P}^1_{\mathbb{R}}$'ye izomorf değildir. $\mathbb{C}$ üzerinde denklem $(x + iy)(x - iy) = (iz)^2$'dir. Demek ki $x + iy = u^2$, $x - iy = v^2$, $iz = uv$ ile $C_{\mathbb{C}} \cong \mathbb{P}^1_{\mathbb{C}}$'dir ve $\mathcal{O}_C(n)$, $\mathcal{O}(2n)$'ye dönüşür. Düz taban değişimi gereğince $n \geq 0$ için $h^0(C, \mathcal{O}_C(n)) = 2n + 1$ ve $n \leq -1$ için $h^1(C, \mathcal{O}_C(n)) = -2n - 1$'dir. $n = 0$ için bu, $d = 2$ ile @ex:cech-plane-curve örneğindeki gibi, $h^1(C, \mathcal{O}_C) = 0$ verir.
:::

## Afinliğin aşağı inmesi

Bir $A \to B$ halka homomorfizması için $B$ düz ise ve her $N \neq 0$ $A$-modülü için $N \otimes_A B \neq 0$ ise homomorfizma sadık düzdür (@def:flt-faithfully-flat). Her cisim genişlemesi bir örnektir.

::: corollary cor:cech-descent-affine (Sadık düz bir genişlemeden sonra afinlik) {lean="none: the proof uses the cohomological criterion for affine schemes, which Mathlib does not have"}
$A \to B$ bir sadık düz halka homomorfizması ve $X$, $A$ üzerinde bir şema olsun. $X_B$ afin ise $X$ afindir. Özel olarak bir $k$ cismi üzerindeki bir $X$ şeması, $k$'nin en az bir $K$ genişleme cismi için $X_K$ afin ise afindir.
:::

::: proof
$h : X_B \to X$ morfizması örtendir. Gerçekten de $x \in X$, $\mathfrak{p} \in \operatorname{Spec} A$'nın üzerinde olsun. $\kappa(\mathfrak{p}) \otimes_A B$ halkası $0$ değildir, dolayısıyla $\kappa(x) \otimes_{\kappa(\mathfrak{p})} (\kappa(\mathfrak{p}) \otimes_A B)$ de $0$ değildir ve spektrumu $h$'nin $x$ üzerindeki lifidir. Demek ki $X = h(X_B)$ kuazi kompakttır. $U$ ve $V$, $X$'in afin açık kümeleri olsun. O zaman $U_B$ ve $V_B$, $X_B$ afin şemasının afin açık kümeleridir ve $U_B \cap V_B$ afindir. Bunun $h$ altındaki görüntüsü $U \cap V$'dir, dolayısıyla $U \cap V$ kuazi kompakttır. Buradan $X$'in kuazi ayrılmış olduğu çıkar (@lem:schm-qs-test).

Şimdi $\mathcal{I}$, $X$ üzerinde bir kuazi koherent ideal demeti olsun. @thm:cech-flat-base-change gereğince $B \otimes_A H^1(X, \mathcal{I}) \cong H^1(X_B, \mathcal{I}_B)$'dir ve $X_B$ afin olduğundan bu $0$'dır. $B$ sadık düz olduğundan $H^1(X, \mathcal{I}) = 0$'dır. Demek ki $X$, @thm:cech-serre-criterion gereğince afindir.
:::

## Düz olmayan bir taban değişimi

::: example ex:cech-not-flat (Orijini çıkarılmış düzlemin lifi)
$X = \mathbb{A}^2_k \setminus \{0\}$, koordinatları $x, y$ olan şema, $A = k[x]$ ve $B = k = k[x]/(x)$ olsun; $B$, $A$ üzerinde düz değildir. Lif $X_0 = \{x = 0\} = \operatorname{Spec} k[y, y^{-1}]$'dir. $0$ derecesinde @eq:cech-flat-affine dönüşümü $k \otimes_{k[x]} k[x, y] = k[y] \to k[y, y^{-1}]$'dir ve örten değildir. $x$ ile çarpma $0 \to \mathcal{O}_X \to \mathcal{O}_X \to \mathcal{O}_{X_0} \to 0$ tam dizisini verir. Bunun uzun tam dizisi, eksik fonksiyonların nereye gittiğini gösterir:
$$ 0 \to H^0(X, \mathcal{O}_X)/x \to H^0(X_0, \mathcal{O}_{X_0}) \xrightarrow{\ \delta\ } \{\alpha \in H^1(X, \mathcal{O}_X) : x\alpha = 0\} \to 0 . $$ {#eq:cech-not-flat-delta}
$b \geq 1$ için lif üzerindeki $y^{-b}$ fonksiyonu, işaret farkıyla, $x^{-1}y^{-b}$'nin sınıfına gider. Bu fonksiyon, $X$ üzerindeki bir fonksiyonun kısıtlaması değildir.
:::

Demek ki bir life taban değişimi yeni kesitler oluşturabilir ve bunları, tabanın bir fonksiyonunun sıfırladığı sınıflar ölçer.

::: check chk:cech-flat-base-change

1. $X$, $\mathbb{Z}$ üzerinde bir kuazi kompakt ve kuazi ayrılmış şema ve $\mathcal{F}$ kuazi koherent olsun. $H^i(X_{\mathbb{Q}}, \mathcal{F}_{\mathbb{Q}})$'yu $H^i(X, \mathcal{F})$ ile ifade edin. $6\alpha = 0$ olan bir $\alpha$ sınıfına ne olur?
2. $\mathbb{Z} \to \mathbb{Q}$ sadık düz müdür? $\mathbb{Z} \to \mathbb{Z}[\frac{1}{2}] \times \mathbb{Z}[\frac{1}{3}]$ sadık düz müdür?
3. @ex:cech-not-flat örneğinde $i = 1$ için @eq:cech-flat-affine dönüşümünün iki yanını hesaplayın.
:::
