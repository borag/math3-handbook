---
title: Morita teoremi
source: content/A6-modules/14-morita-equivalence/04-mrt-theorem.md
source_hash: "ac15d075"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir proüreteç $P$ bir denklik verir ve her denklik bir proüreteçten gelir.

## Bir modülün funktörleri

$P$ bir sol $R$-modül, $E = \operatorname{End}_R(P)$ ve $S = E^{\mathrm{op}}$ olsun. O zaman $P$, $p \cdot s = s(p)$ ile bir $(R, S)$-[[bimodule]] (@def:lmod-bimodule) olur: $S$'de $st$ çarpımı $t \circ s$ dönüşümüdür, bu yüzden $p \cdot (st) = t(s(p)) = (p \cdot s) \cdot t$. Bir sol $R$-modül $M$ için $\operatorname{Hom}_R(P, M)$ grubu, $(sf)(p) = f(s(p))$ ile bir sol $S$-modül olur. Bu, iki toplamsal funktör verir:
$$ H = \operatorname{Hom}_R(P, -) \colon R\text{-Mod} \to S\text{-Mod}, \qquad T = P \otimes_S - \colon S\text{-Mod} \to R\text{-Mod} , $$
ve iki doğal dönüşüm verir:
$$ \mu_M \colon P \otimes_S \operatorname{Hom}_R(P, M) \to M, \ p \otimes f \mapsto f(p), \qquad \nu_N \colon N \to \operatorname{Hom}_R(P, P \otimes_S N), \ \nu_N(n)(p) = p \otimes n . $$ {#eq:mrt-unit-counit}
$\mu_M$ dönüşümü iyi tanımlıdır, çünkü $(p \cdot s, f)$ ve $(p, sf)$ ikisi de $f(s(p))$'ye gider. $\nu_N$ dönüşümü $S$-doğrusaldır, çünkü $\nu_N(sn)$ ve $s\nu_N(n)$ ikisi de $p$'yi $p \cdot s \otimes n$'ye gönderir.

## Teorem

::: theorem thm:mrt-morita (Morita teoremi) {lean="none: the Morita theorem for a progenerator is not in Mathlib"}
$P$, $R\text{-Mod}$'un bir [[progenerator|proüreteci]] ve $S = \operatorname{End}_R(P)^{\mathrm{op}}$ olsun. O zaman @eq:mrt-unit-counit içindeki $\mu$ ve $\nu$ dönüşümleri, $TH \to 1$ ve $1 \to HT$ doğal izomorfizmalarıdır. Dolayısıyla $H = \operatorname{Hom}_R(P, -)$ ve $T = P \otimes_S -$ birer denkliktir ve @def:mrt-equivalence içindeki $\eta = \mu^{-1}$ ve $\varepsilon = \nu^{-1}$ olur. Yani $R$ ve $S$ Morita denktir. $R$, bir değişmeli $k$ halkası üzerinde bir cebirse, bunlar $k$ üzerinde Morita denktir.
:::

::: proof
**Adım 1: tamlık.** $P$ projektif olduğundan $H$ tamdır: tam dizileri korur. $P$ sonlu üreteçli olduğundan $H$ direkt toplamlarla değişmelidir. $\bigoplus_i \operatorname{Hom}_R(P, M_i) \to \operatorname{Hom}_R(P, \bigoplus_i M_i)$ doğal dönüşümü birebirdir. Örtendir de, çünkü her $f \colon P \to \bigoplus_i M_i$ dönüşümünün görüntüsü $P$'nin üreteçlerinin görüntüleriyle üretilir, dolayısıyla sonlu bir alt toplamın içinde kalır. $T$ funktörü @thm:tnsm-right-exact gereğince sağdan tamdır ve @prop:tnsm-direct-sums gereğince direkt toplamlarla değişmelidir. Böylece $TH$ ve $HT$ sağdan tamdır ve direkt toplamlarla değişmelidir.

**Adım 2: serbest haller.** Sol $S$-modül $\operatorname{Hom}_R(P, P)$, $S$'nin kendisidir, çünkü $(sf)(p) = f(s(p))$ eşitliği $sf = f \circ s$ der, bu da $S$'deki çarpımdır. Yani $\mu_P$, $P \otimes_S S \to P$, $p \otimes s \mapsto p \cdot s$ dönüşümüdür ve @prop:tnsm-unit gereğince bir izomorfizmadır. Aynı $P \otimes_S S \cong P$ izomorfizması altında $\nu_S$, $s$'yi $p \mapsto p \cdot s$ dönüşümüne gönderir ve bu dönüşüm $s$'dir. Yani $\nu_S$ birim dönüşümdür. Adım 1 ve doğallık gereğince $\mu$ her $P^{(I)}$ direkt toplamında, $\nu$ da her $S^{(I)}$ serbest modülünde bir izomorfizmadır.

**Adım 3: bütün modüller.** $M$ bir sol $R$-modül olsun. $P$ bir üreteç olduğundan @lem:mrt-generator gereğince örten bir $P^{(I)} \to M$ dönüşümü vardır ve $P^{(J)}$'den bu dönüşümün çekirdeği üzerine örten bir dönüşüm vardır. Bu, $P^{(J)} \to P^{(I)} \to M \to 0$ tam dizisini verir. $TH$ uygulayın ve yeni satırı eskisine götürmek için $\mu$ kullanın:
$$ \begin{array}{ccccccc} TH(P^{(J)}) & \to & TH(P^{(I)}) & \to & TH(M) & \to & 0 \\ \downarrow \mu & & \downarrow \mu & & \downarrow \mu_M & & \\ P^{(J)} & \to & P^{(I)} & \to & M & \to & 0 \end{array} $$
$\mu$ doğal olduğundan kareler değişmelidir ve Adım 1 gereğince satırlar tamdır. Her satırın sağına iki sıfır modül ekleyin. Aşağı giden ilk iki dönüşüm Adım 2 gereğince izomorfizmadır, bu yüzden [[five-lemma]] (@thm:exsq-five) gereğince $\mu_M$ bir izomorfizmadır. Bir $S$-modül $N$ için, $S^{(J)} \to S^{(I)} \to N \to 0$ sunumu ve sağdan tam $HT$ funktörü, $\nu_N$'nin aynı şekilde bir izomorfizma olduğunu gösterir.

$R$ bir $k$-cebiriyse $E$ ve $S$ de $k$-cebiridir ve $H$ ile $T$ dönüşümler üzerinde $k$-doğrusaldır.
:::

Tam bir idempotent $e$ ile $P = Re$ için @prop:mrt-full-idempotent, $S = eRe$ ve $H(M) \cong eM$ verir.

::: corollary cor:mrt-corner (Köşe halkaları) {lean="none: the proof rests on the Morita theorem, which is not in Lean yet"}
$e$, $R$'nin tam bir idempotenti olsun. O zaman $R$ ve $eRe$ Morita denktir ve denklik $M \mapsto eM$ ile $N \mapsto Re \otimes_{eRe} N$ ile verilir.
:::

$R = M_n(R')$ ve $e = E_{11}$ ile bu, @thm:mrt-matrix teoremini geri verir. @fig:mrt-theorem içindeki resim iki funktörü gösterir.

::: figure fig:mrt-theorem {fig=a6-mrt-theorem width=0.9}
$S = \operatorname{End}_R(P)^{\mathrm{op}}$ olan bir proüreteç $P$ için Morita teoremi. $\operatorname{Hom}_R(P, -)$ funktörü $P$'yi $S$'ye, $P \otimes_S -$ funktörü $S$'yi yeniden $P$'ye gönderir.
:::

::: example ex:mrt-product ($k \times k$ için bir proüreteç)
$R = k \times k$, $e_1 = (1, 0)$ ve $e_2 = (0, 1)$ olsun ve $P = Re_1 \oplus Re_1 \oplus Re_2$ alın. Bu modül sonlu üreteçli ve projektiftir. Bir üreteçtir de, çünkü $Re_1 \oplus Re_2 = R$ onun bir toplam terimidir. $Re_1$'den $Re_2$'ye giden tek dönüşüm $0$'dır, çünkü $Re_1$ üzerinde $e_1x = x$ ve $e_1Re_2 = 0$'dır. Geri yönde de aynı şey geçerlidir. Böylece $\operatorname{End}_R(P) \cong \operatorname{End}_R(Re_1^2) \times \operatorname{End}_R(Re_2) \cong M_2(k) \times k$ olur ve devrik alma, karşıt halkasını yine $M_2(k) \times k$'ye izomorf yapar. Yani $k \times k \sim M_2(k) \times k$.
:::

Karşıtı da doğrudur. $F \colon R\text{-Mod} \to S\text{-Mod}$, $G$ ile bir denklik olsun ve $P = G(S)$ alın. O zaman $P$ bir proüreteçtir, $\operatorname{End}_R(P) \cong \operatorname{End}_S(S) \cong S^{\mathrm{op}}$ olur ve $F \cong \operatorname{Hom}_R(P, -)$ olur, çünkü $\operatorname{Hom}_R(P, M) \cong \operatorname{Hom}_S(S, FM) \cong FM$. Ayrıntılar @exr:mrt-converse alıştırmasında istenir.

::: check chk:mrt-theorem
1. $R^2$ proüreteci hangi halkayı verir?
2. İspatın hangi adımı $P$'nin sonlu üreteçli olmasını gerektirir?
3. $e = (1, 0)$, $k \times k$'nın tam bir idempotenti midir?
:::
