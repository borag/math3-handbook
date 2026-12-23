---
title: "Düz limitler"
source: content/G13-schemes/11-flat-morphisms/06-flm-limits.md
source_hash: "d7a2fe95"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Problem

$k$ bir cisim olsun ve $a \in k$, $a \neq 0$ için $C_a$, uzayda noktaları şunlar olan eğri olsun:
$$ x = s^2 - 1, \qquad y = s^3 - s, \qquad z = as . $$ {#eq:flm-cubic}
$z/a = s$'dir, dolayısıyla $C_a$ uzayın içine doğru bükülmüş bir doğrudur ve $x = (z/a)^2 - 1$ ve $y = x \cdot z/a$ ile verilir. Küçük $a$ için $z = 0$ düzlemine doğru bastırılır (@fig:flm-cubic). $a \to 0$ için limiti nedir?

Denklemlerde $a = 0$ koymak yetmez. Paydasız yazılınca denklemler $z^2 = a^2(x + 1)$ ve $xz = ay$'dir. $a = 0$ için $z^2 = xz = 0$ elde ederiz ve bu bütün bir düzlemdir. Noktalar da tam bir yanıt vermez. @eq:flm-cubic içinde $a = 0$ olan noktalar düzlemdeki $y^2 = x^2(x + 1)$ düğümlü kübiğini oluşturur, ama limitin daha fazlasını içerdiğini göreceğiz.

Ne yapacağımızı düzlük söyler. @prop:flm-curve gereğince, yapabildiğimiz her seferinde denklemleri $a$'ya bölmeliyiz.

## Varlık ve biriciklik

::: theorem thm:flm-limit (Düz limitler vardır ve biriciktir) {lean="none: the proof is long and is left to a later pass"}
$C$, boyutu $1$ olan düzenli bir Noether tamlık şeması, $o \in C$ bir kapalı nokta ve $C^\ast = C \setminus \{o\}$ olsun. $X$, $C$ üzerinde bir şema ve $Z^\ast$, $X^\ast = X \times_C C^\ast$'ın, $C^\ast$ üzerinde düz olan bir kapalı alt şeması olsun. O zaman $X$'in, $C$ üzerinde düz olan ve $Z \cap X^\ast = Z^\ast$'ı sağlayan yalnız bir $Z$ kapalı alt şeması vardır.
:::

::: proof
*Yerel ifade.* $\mathcal{O}_{C,o}$'nun maksimal ideali tek bir elemanla üretilir. Demek ki $o$'nun, $o$'nun asal idealini üreten bir $\pi \in A$ elemanı olan bir $V = \operatorname{Spec} A$ afin açık komşuluğu vardır. $U = \operatorname{Spec} R$, $X$'in, $V$'nin içine giden bir afin açık kümesi olsun. O zaman $U \cap X^\ast = \operatorname{Spec} R_\pi$'dir ve $Z^\ast$ orada $R_\pi$'nin bir $J^\ast$ idealiyle verilir. $U$'nun bir $Z$ kapalı alt şeması, ancak ve ancak $J$ ideali $J_\pi = J^\ast$'ı sağlıyorsa $Z^\ast \cap U$'nun bir genişlemesidir. Şunu koyun:
$$ J^{\mathrm{c}} = \{ g \in R : g/1 \in J^\ast \} . $$ {#eq:flm-closure-ideal}
O zaman $(J^{\mathrm{c}})_\pi = J^\ast$'dır ve $R/J^{\mathrm{c}}$, $R_\pi/J^\ast$'ın bir alt halkasıdır. $J_\pi = J^\ast$ olan $J$'nin, ancak ve ancak $J = J^{\mathrm{c}}$ ise düz bir $Z$ verdiğini gösteriyoruz.

$A$ halkası bir Dedekind bölgesidir, dolayısıyla düz olmak burulmasız olmak demektir (@prop:flt-dedekind). $R_\pi/J^\ast$ halkası $A_\pi$ üzerinde düzdür, dolayısıyla $A_\pi$ üzerinde ve $A$ üzerinde burulmasızdır. Demek ki alt halkası $R/J^{\mathrm{c}}$, $A$ üzerinde burulmasızdır. Tersine, $R/J$, $A$ üzerinde düz olsun. O zaman $\pi$, $R/J$ üzerinde bir sıfır bölen değildir, dolayısıyla $R/J \to (R/J)_\pi = R_\pi/J^\ast$ birebirdir. Bu, $J = J^{\mathrm{c}}$ demektir.

*Yapıştırma.* $X$'i $X^\ast$ ile ve yukarıdaki gibi $U$ kümeleriyle örtün. $X^\ast$ üzerinde $Z^\ast$'ı, $U$ üzerinde $J^{\mathrm{c}}$ idealini alın. Böyle iki alt şema, kesişimdeki her afin açık küme üzerinde aynıdır, çünkü orada ikisi de $C$ üzerinde düzdür ve $Z^\ast$'ın bir genişlemesidir ve yerel ifade biricikliği verir. Demek ki $X$'in bir $Z$ kapalı alt şemasına yapışırlar. $Z$'nin biricikliği de yerel ifadeden çıkar.
:::

@eq:flm-closure-ideal gereğince bir fonksiyon, $Z^\ast$ üzerinde $0$ olduğunda $Z$'nin idealindedir. $C^\ast \to C$ kuazi kompakt olduğundan $Z^\ast \to X$ morfizması kuazi kompakttır. Demek ki $Z$ onun şema anlamında görüntüsüdür (@prop:fpr-image) ve $Z$'nin noktalarının kümesi $Z^\ast$'ın $X$'teki kapanışıdır.

::: definition def:flm-limit (Düz limit) {lean="none: the definition is left to a later pass, with the results that use it"}
Teoremin durumunda, $Z$'nin $o$ üzerindeki $Z_o \subseteq X_o$ lifine $Z^\ast$'ın $o$'daki **düz limit**i (flat limit) denir.
:::

Düz limitin ideali $J^{\mathrm{c}}$'nin $R/\pi R$'deki görüntüsüdür. Projektif uzay için homojen ideallerle çalışabiliriz.

::: corollary cor:flm-limit-ideal (Projektif uzayda bir limitin ideali) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
$C = \operatorname{Spec} A$ olsun, $o$, $(\pi)$ idealiyle verilsin ve $Z^\ast \subseteq \mathbb{P}^n_{A_\pi}$, $A_\pi$ üzerinde düz olsun ve $A[x_0, \dots, x_n]$'nin bir homojen $I$ idealiyle tanımlansın. Şunu koyun:
$$ J = (I : \pi^\infty) = \{ F \in A[x_0, \dots, x_n] : \pi^NF \in I \text{, şu üslerden biri için: } N \ge 0 \} . $$ {#eq:flm-saturation}
O zaman $J$, $\mathbb{P}^n_A$'nın teoremdeki $Z$ kapalı alt şemasını tanımlar. Düz limiti $J$'nin $\kappa(o)[x_0, \dots, x_n]$'deki $J_o$ görüntüsü tanımlar.
:::

::: proof
$D_+(x_i)$ üzerinde $R = A[x_0/x_i, \dots, x_n/x_i]$ olsun. $F$, $m$ dereceli bir form olmak üzere $g = F/x_i^m \in R$ olsun. O zaman $g/1 \in J^\ast$, bir $N$ ve bir $l$ için $\pi^Nx_i^lF \in I$ demektir. Bu, bir $l$ için $x_i^lF \in J$ koşuludur, yani $g$, $J$'nin $D_+(x_i)$ üzerinde tanımladığı idealdedir. Demek ki bu ideal $J^{\mathrm{c}}$'dir. Son iddia, $\pi$'ye göre bölüm halkasına geçerek çıkar.
:::

## Düzlemdeki burulmuş kübik

::: example ex:flm-cubic (Burulmuş bir kübik, fazladan bir noktası olan bir düzlem kübiği olur)
$C_a$ eğrilerinin $\mathbb{P}^3$'teki düz limitini herhangi bir $k$ cismi üzerinde hesaplıyoruz. $C = \mathbb{A}^1_k$ ve $a$ koordinatıyla, $C_a$'nın kapanışı şunun görüntüsüdür:
$$ (u : s) \mapsto (w : x : y : z) = (u^3 : us^2 - u^3 : s^3 - su^2 : asu^2) . $$
$a$ bir değişken olarak alındığında da, onun üzerinde şu dört form sıfır olur:
$$ z^2 - a^2w(x + w), \quad xz - ayw, \quad yz - ax(x + w), \quad y^2w - x^2(x + w) . $$ {#eq:flm-cubic-forms}
$J \subseteq k[a][w, x, y, z]$ bunların ürettiği ideal ve $T$ bölüm halkası olsun.

*$T$ halkası $k[a]$ üzerinde serbesttir.* Dört formu kural olarak kullanıyoruz: $z^2$, $xz$, $yz$ ve $y^2w$'nin yerine öteki terimleri koyun. $w, x, y, z$'ye $0, 2, 4, 3$ ağırlıklarını verin. Her kural bir tek terimlinin yerine daha küçük ağırlıklı tek terimliler koyar, dolayısıyla bu süreç durur. Bu yüzden $T$, $k[a]$ üzerinde, $z^2, xz, yz, y^2w$'nin hiçbirinin bölmediği tek terimlilerle gerilir. $m \ge 1$ derecesinde bunlar şunlardır:
$$ w^{m - j}x^j \ (0 \le j \le m), \quad w^{m - 1 - j}x^jy \ (0 \le j < m), \quad x^{m - i}y^i \ (2 \le i \le m), \quad w^{m - 1}z . $$ {#eq:flm-cubic-monomials}
Parametrelemeyi $u = 1$ ile yerine koyun. $s$'nin, dereceleri önce $2j$, sonra $2j + 3$, sonra $2m + i$ ve $1$ olan polinomlarını elde ederiz. Demek ki $0$'dan $3m$'ye kadar her derece yalnız bir kez ortaya çıkar ve baş katsayılar $1$ ya da $a$'dır. Bu yüzden tek terimliler, yerine koymadan sonra $k[a]$ üzerinde doğrusal bağımsızdır ve $T$'de de öyledir. $T_m$'nin bir tabanıdırlar ve sayıları $3m + 1$'dir.

Demek ki $T$ burulmasızdır ve $J = (J : a^\infty)$'dur. $a$'nın tersinir olduğu yerde baş katsayılar tersinir elemanlardır. Orada $T_m$, $u$ ve $s$'nin $3m$ dereceli bütün formlarının üzerine gider ve $J$ bir burulmuş kübik tanımlar (@ex:lbd-twisted-cubic). @cor:flm-limit-ideal gereğince düz limiti, $a = 0$ olan formlar tanımlar:
$$ J_0 = (z^2,\ xz,\ yz,\ y^2w - x^2(x + w)) . $$ {#eq:flm-cubic-limit}

*Limitin biçimi.* $w = 1$ haritasında bu, $(z^2, xz, yz, y^2 - x^2(x + 1))$ idealidir. $z$ fonksiyonu limit üzerinde $0$ değildir ve $x$, $y$ ve $z$ onu sıfırlar. $z$'nin ürettiği ideale göre bölüm halkasına geçersek $z = 0$ düzlemindeki düğümlü kübik kalır. Demek ki limit, bu kübik ile $(0, 0, 0)$ düğümündeki bir gömülü noktadır. $w = 0$ için formlar $x = 0$ ve $z = 0$ verir. Bu $(0 : 0 : 1 : 0)$ noktasıdır. Onun yakınında $y$ bir tersinir elemandır, dolayısıyla $yz = 0$, $z = 0$'ı verir ve sonsuzda gömülü nokta yoktur.
:::

::: figure fig:flm-cubic {fig=g13-flm-cubic width=0.98}
$a = 1$, $a = 1/2$ ve $a = 1/5$ için $C_a$ eğrileri ve düz limitleri. Limit, $z = 0$ düzlemindeki, düğümünde bir gömülü nokta olan düğümlü kübiktir. İşaretli iki nokta $s = 1$ ve $s = -1$'e aittir. Düğümdeki ok $z$'nin yönüdür.
:::

Düğüm neden bir şey alıkoyar? $C_a$ eğrisi $s = 1$ için $(0, 0, a)$'dan ve $s = -1$ için $(0, 0, -a)$'dan geçer. Kendini kesmez. Limitte iki nokta $z$'nin yönü boyunca bir araya gelir ve $z$ fonksiyonu bu yönü hâlâ görür: $z \neq 0$, ama $z^2 = 0$'dır. Karakteristik $2$'de $1 = -1$'dir ve $y^2 = x^2(x + 1)$ eğrisi $(x + y)^2 = x^3$'tür. O zaman tekil nokta bir sivri noktadır, düğüm değildir. Limitin hesabı aynıdır.

::: check chk:flm-limits
1. $Z^\ast \subset \mathbb{A}^1 \times (\mathbb{A}^1 \setminus 0)$, $tx = 1$ ile verilsin. $t = 0$'daki düz limiti $\mathbb{A}^1$'de nedir ve $\mathbb{P}^1$'de nedir?
2. $y = x/t$ doğrularının düzlemde $t \to 0$ için düz limitini bulun.
3. $\mathbb{P}^n_k$'nin sabit tutulan bir $Y$ kapalı alt şeması ile $Z^\ast = Y \times C^\ast$ ailesinin düz limitinin ($\kappa(o)$'ya taban değişimi farkıyla) $Y$ olduğunu gösterin.
4. $(I : a^\infty)$'un, $I = (z^2 - a^2w(x + w),\ xz - ayw)$'de olmayan, sıfırdan farklı bir elemanını bulun.
:::
