---
title: "Gevşek demetler ve yapıştırma"
source: content/A10-homological-algebra/04-derived-functors/07-drvf-flasque.md
source_hash: "c2f7e69e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Her zaman genişleyen kesitler

$H^i(X, \mathcal{F})$'yi hesaplamak için, görür görmez tanıyabileceğimiz asiklik demetlere ihtiyacımız vardır.

::: definition def:drvf-flasque (Gevşek demet)
Her $U \subseteq X$ açık kümesi için $\mathcal{F}(X) \to \mathcal{F}(U)$ kısıtlaması örten ise $X$ üzerindeki $\mathcal{F}$ demetine **gevşek demet** (flasque sheaf) denir.
:::

::: lean def:drvf-flasque
:::

$\mathcal{F}$ gevşek ise her $U$ açık kümesi için $\mathcal{F}|_U$ da öyledir: $V \subseteq U$ üzerindeki bir kesit $X$'e, dolayısıyla $U$'ya genişler. Her demet gevşek bir demetin içindedir. $\prod_{x \in X} x_\ast\mathcal{F}_x$ demetinin $U$ üzerindeki kesitleri $\prod_{x \in U} \mathcal{F}_x$'tir ve $U$ üzerindeki bir kesit $0$ ile genişler. Filizler $\mathcal{F}$'den bu demetin içine bir mono verir. Demek ki her demetin gevşek bir çözülümü, yani @thm:drvf-acyclic teoremindeki gibi, terimleri gevşek demetler olan bir çözülümü vardır. İngilizce ad olan “flasque”, “gevşek” anlamına gelen Fransızca sözcüktür.

::: lemma lem:drvf-flasque-sequence (Gevşek çekirdekler)
$0 \to \mathcal{F} \to \mathcal{G} \xrightarrow{p} \mathcal{H} \to 0$, $X$ üzerindeki demetlerin, $\mathcal{F}$'si gevşek olan bir tam dizisi olsun.

1. Her $U$ açık kümesi için $\mathcal{G}(U) \to \mathcal{H}(U)$ dönüşümü örtendir.
2. $\mathcal{G}$ gevşek ise $\mathcal{H}$ gevşektir.
3. Her injektif demet gevşektir.
:::

::: proof
*Madde 1.* $h \in \mathcal{H}(U)$ olsun. $V \subseteq U$ açık ve $g \in \mathcal{G}(V)$, $p(g) = h|_V$ olmak üzere $(V, g)$ ikililerini düşünün. Onları genişletmeyle sıralayın. Bir zincirin kesitleri, birleşim üzerindeki bir kesite yapışır, dolayısıyla her zincirin bir üst sınırı vardır. [[zorn-lemma|Zorn lemması]] gereğince maksimal bir $(V, g)$ ikilisi vardır. Bir $x \in U \setminus V$ noktası olduğunu varsayın. $p$ saplar üzerinde örten olduğundan, $x \in W$ olan bir $W \subseteq U$ açık kümesi ve $p(g') = h|_W$ olan bir $g' \in \mathcal{G}(W)$ vardır. $V \cap W$ üzerinde $g - g'$ farkı $p$'nin çekirdeğindedir, dolayısıyla $\mathcal{F}$'nin bir kesitidir. $\mathcal{F}$ gevşek olduğundan bu kesit bir $e \in \mathcal{F}(W)$'ye genişler. O zaman $g' + e$, $h|_W$'nin, $V \cap W$ üzerinde $g$ ile uyuşan bir kaldırmasıdır. Demek ki ikisi $V \cup W$ üzerinde bir kaldırmaya yapışır ve $(V, g)$ maksimal değildi. Demek ki $V = U$'dur. @fig:drvf-flasque içindeki resim bu adımı gösterir.

*Madde 2.* $\mathcal{G}(X) \to \mathcal{G}(U) \to \mathcal{H}(U)$ bileşkesi, madde 1 gereğince örtendir. $\mathcal{H}(X)$ üzerinden çarpanlara ayrılır, dolayısıyla $\mathcal{H}(X) \to \mathcal{H}(U)$ örtendir.

*Madde 3.* $\mathcal{I}$ injektif olsun ve $u\colon \mathcal{I} \to \mathcal{P}$ gevşek bir demetin içine bir mono olsun. $\mathcal{I}$ injektif olduğundan $ru = 1$ olan bir $r\colon \mathcal{P} \to \mathcal{I}$ vardır. $s \in \mathcal{I}(U)$ için $u(s)$'yi bir $t \in \mathcal{P}(X)$'e genişletin. O zaman $r(t)|_U = r(u(s)) = s$ olur.
:::

::: lean lem:drvf-flasque-sequence
:::

::: figure fig:drvf-flasque {fig=a10-drvf-flasque width=0.95}
Bir kaldırmayı iki adımda genişletmek. Solda: $V$ üzerindeki $g$ kaldırması ile $W$ üzerindeki $g'$ yerel kaldırması, $V \cap W$ üzerinde $\mathcal{F}$'nin bir kesiti kadar farklıdır. Ortada: bu kesit $W$ üzerinde $e$'ye genişler. Sağda: $g$ ile $g' + e$, $V \cap W$ üzerinde uyuşur ve yapışır.
:::

::: theorem thm:drvf-flasque (Gevşek demetler asikliktir) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
1. $\mathcal{F}$ gevşek ise her $i > 0$ için $H^i(X, \mathcal{F}) = 0$'dır.
2. $\mathcal{F} \to \mathcal{G}$, $\mathcal{G}^n$ gevşek demetleriyle bir çözülüm olsun. O zaman her $U$ açık kümesi ve her $i$ için $H^i(U, \mathcal{F}) \cong H^i(\mathcal{G}(U))$'dur. $U \subseteq V$ açık kümeleri için $\mathcal{G}$'nin kesitlerinin kısıtlaması, $H^i(V, \mathcal{F})$'den $H^i(U, \mathcal{F})$'ye giden $\alpha \mapsto \alpha|_U$ dönüşümünü indükler.
:::

::: proof
*Madde 1.* $0 \to \mathcal{F} \to \mathcal{I} \to \mathcal{Q} \to 0$, $\mathcal{I}$ injektif olmak üzere tam olsun. @lem:drvf-flasque-sequence gereğince $\mathcal{I}$ ve $\mathcal{Q}$ gevşektir ve $\mathcal{I}(X) \to \mathcal{Q}(X)$ örtendir. Demek ki @eq:drvf-sheaf-long gereğince $H^1(X, \mathcal{F}) = 0$'dır ve $i \geq 1$ için $H^{i+1}(X, \mathcal{F}) \cong H^i(X, \mathcal{Q})$'dur. $\mathcal{Q}$ gevşek olduğundan bu, tümevarımla $0$'dır.

*Madde 2.* $\mathcal{G}^n|_U$ demetleri gevşektir, dolayısıyla madde 1 gereğince asikliktir. $\mathcal{F}|_U$'nun bir çözülümünü oluştururlar ve @thm:drvf-acyclic izomorfizmayı verir. Kısıtlama için $V = X$ alabiliriz. $\mathcal{F} \mapsto \mathcal{F}|_U$ funktörü iki yandan tamdır ve injektif demetleri gevşek demetlere gönderir. @prop:drvf-exact-composite gereğince $\mathcal{F} \mapsto H^i(U, \mathcal{F})$ funktörleri, $\mathsf{Sh}(X, \mathsf{Ab})$ üzerindeki $\mathcal{F} \mapsto \mathcal{F}(U)$'nun türetilmiş funktörleridir. $\mathcal{F}(X) \to \mathcal{F}(U)$ doğal dönüşümü türetilmiş funktörler arasında dönüşümler indükler. $\mathcal{F}$'nin bir $\mathcal{I}$ injektif çözülümü üzerinde bunlar $H^i(\mathcal{I}(X)) \to H^i(\mathcal{I}(U))$ dönüşümleridir ve $\delta$ ile değişmelidir. @prop:drvf-pullback önermesindeki teklik gereğince bunlar $\alpha \mapsto \alpha|_U$ dönüşümleridir. @thm:drvf-acyclic teoreminin $H^i(\mathcal{I}(U)) \cong H^i(U, \mathcal{F})$ izomorfizmaları $\mathcal{F}$'de doğaldır, $\delta$ ile değişmelidir ve $0$ derecesinde birim dönüşümdür. Demek ki bunlar @prop:drvf-exact-composite önermesinin izomorfizmalarıdır. $\mathcal{F}$'nin birim morfizmasının bir $\mathcal{G} \to \mathcal{I}$ kaldırması kısıtlamayla değişmelidir, dolayısıyla iddia $\mathcal{G}$ için de geçerlidir.
:::

## İki açık küme

::: theorem thm:drvf-mayer-vietoris (İki açık küme için Mayer-Vietoris)
$U$ ve $V$ açık olmak üzere $X = U \cup V$ olsun ve $\mathcal{F}$, $X$ üzerinde bir değişmeli grup demeti olsun. Şu uzun tam dizi vardır:
$$ \cdots \to H^i(X, \mathcal{F}) \to H^i(U, \mathcal{F}) \oplus H^i(V, \mathcal{F}) \to H^i(U \cap V, \mathcal{F}) \xrightarrow{\ \delta\ } H^{i+1}(X, \mathcal{F}) \to \cdots . $$ {#eq:drvf-mayer-vietoris}
İlk dönüşüm $\alpha \mapsto (\alpha|_U, \alpha|_V)$, ikinci dönüşüm $(\beta, \gamma) \mapsto \beta|_{U \cap V} - \gamma|_{U \cap V}$'dir.
:::

::: proof
$\mathcal{F} \to \mathcal{G}$ gevşek bir çözülüm olsun. $s \mapsto (s|_U, s|_V)$ ve $(s, t) \mapsto s|_{U \cap V} - t|_{U \cap V}$ dönüşümleriyle alınan
$$ 0 \to \mathcal{G}^n(X) \to \mathcal{G}^n(U) \oplus \mathcal{G}^n(V) \to \mathcal{G}^n(U \cap V) \to 0 , $$
dizileri tamdır. İlk iki yerde bu, $U$ ve $V$ ile örtü için demet koşuludur. Son yerde ise $\mathcal{G}^n$ gevşek olduğundan her kesit $U$'ya genişler. Demek ki komplekslerin bir kısa tam dizisini elde ederiz. @thm:drvf-flasque gereğince bunun uzun tam dizisi iddiadır.
:::

::: lean thm:drvf-mayer-vietoris
:::

Bu, **demetler için Mayer-Vietoris dizisi**dir (Mayer-Vietoris sequence for sheaves).

::: example ex:drvf-finite-circle (Dört noktalı bir çember)
$X = \{a, b, c, d\}$ olsun; en küçük açık komşuluklar $U_a = \{a\}$, $U_b = \{b\}$, $U_c = \{a, b, c\}$ ve $U_d = \{a, b, d\}$ olsun. $U = U_c$ ve $V = U_d$ alın. @ex:drvf-one-point gereğince ikisinin de pozitif derecelerde kohomolojisi yoktur. Kesişimleri olan $\{a, b\}$ ayrıktır. Global kesitleri sapların çarpımıdır, dolayısıyla onun da pozitif derecelerde kohomolojisi yoktur. Bir $A$ grubunun sabit demeti için @eq:drvf-mayer-vietoris şudur:
$$ 0 \to H^0(X, A) \to A \oplus A \to A \oplus A \to H^1(X, A) \to 0 , \qquad (x, y) \mapsto (x - y, x - y) , $$
ve $i \geq 2$ için $H^i(X, A) = 0$'dır. Demek ki $H^0(X, A) \cong A$ ve $H^1(X, A) \cong A$'dır. $1$ dereceli bir sınıf için dört nokta yeter.
:::

## İki kapalı küme

$i\colon Z \to X$, kapalı bir alt kümenin içermesi olsun. $Z$ üzerindeki bir $\mathcal{G}$ demetinin $i_\ast\mathcal{G}$ direkt görüntüsünün $x \in Z$'deki sapı $\mathcal{G}_x$'tir. $x \notin Z$'de sap $0$'dır, çünkü $X \setminus Z$ açık kümesi $Z$ ile kesişmez. Demek ki $i_\ast$ iki yandan tamdır.

::: proposition prop:drvf-closed (Kapalı bir alt kümenin kohomolojisi) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
$i\colon Z \to X$, kapalı bir alt kümenin içermesi olsun. $Z$ üzerindeki $\mathcal{G}$ demetleri için $H^n(X, i_\ast\mathcal{G}) \cong H^n(Z, \mathcal{G})$ doğal izomorfizmaları vardır. $X$ üzerindeki bir $\mathcal{F}$ demeti için $H^n(X, \mathcal{F}) \to H^n(X, i_\ast(\mathcal{F}|_Z)) \cong H^n(Z, \mathcal{F})$ bileşkesi $\alpha \mapsto \alpha|_Z$ dönüşümüdür.
:::

::: proof
$\mathcal{G}$ gevşek ise $i_\ast\mathcal{G}$ de öyledir, çünkü $i_\ast\mathcal{G}(U) = \mathcal{G}(U \cap Z)$'dir. Demek ki $i_\ast$ iki yandan tamdır ve injektif demetleri asiklik demetlere gönderir; ayrıca $\Gamma(X, i_\ast\mathcal{G}) = \Gamma(Z, \mathcal{G})$'dir. Şimdi @prop:drvf-exact-composite izomorfizmaları verir ve bunlar $\delta$ ile değişmelidir. $\mathcal{F} \mapsto i_\ast(\mathcal{F}|_Z)$ iki yandan tam olduğundan bileşke $\mathcal{F}$'de doğaldır ve $\delta$ ile değişmelidir. $0$ derecesinde kesitlerin kısıtlamasıdır. @prop:drvf-pullback gereğince bu, $\alpha \mapsto \alpha|_Z$'dir.
:::

::: proposition prop:drvf-mayer-vietoris-closed (İki kapalı küme için Mayer-Vietoris) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
$Z_1$ ve $Z_2$ kapalı olmak üzere $X = Z_1 \cup Z_2$ olsun. $X$ üzerindeki her $\mathcal{F}$ değişmeli grup demeti için bir uzun tam dizi
$$ \cdots \to H^i(X, \mathcal{F}) \to H^i(Z_1, \mathcal{F}) \oplus H^i(Z_2, \mathcal{F}) \to H^i(Z_1 \cap Z_2, \mathcal{F}) \xrightarrow{\ \delta\ } H^{i+1}(X, \mathcal{F}) \to \cdots $$ {#eq:drvf-mayer-vietoris-closed}
vardır; dönüşümlerin formülleri @thm:drvf-mayer-vietoris teoremindekilerle aynıdır.
:::

::: proof
İçermesi $e\colon Z \to X$ olan kapalı bir $Z$ kümesi için $\mathcal{F}_Z = e_\ast(\mathcal{F}|_Z)$ ve $D = Z_1 \cap Z_2$ olsun. Kısıtlamalar, ikinci dönüşümü bir fark olan bir
$$ 0 \to \mathcal{F} \to \mathcal{F}_{Z_1} \oplus \mathcal{F}_{Z_2} \to \mathcal{F}_D \to 0 $$
dizisi oluşturur. $x \in D$'deki sap üzerinde bu dizi, $s \mapsto (s, s)$ ve $(s, t) \mapsto s - t$ ile $0 \to \mathcal{F}_x \to \mathcal{F}_x \oplus \mathcal{F}_x \to \mathcal{F}_x \to 0$'dır. İki kümeden yalnız birinde bulunan bir noktada $0 \to \mathcal{F}_x \to \mathcal{F}_x \to 0 \to 0$'dır. Demek ki tamdır. @prop:drvf-closed önermesinin izomorfizmalarıyla bunun uzun tam dizisi iddiadır. Aynı önerme gereğince ilk dönüşüm kısıtlamalardan oluşur. Diziden gelen $H^i(Z_k, \mathcal{F}) \to H^i(D, \mathcal{F})$ dönüşümü $\mathcal{F}|_{Z_k}$'de doğaldır, $\delta$ ile değişmelidir ve $0$ derecesinde kısıtlamadır. Demek ki @prop:drvf-pullback gereğince $\beta \mapsto \beta|_D$'dir.
:::

## Sonlu uzaylar

Sonlu bir uzay üzerinde bütün bunlar hesaplanabilir. $X$ sonlu olsun ve farklı $x$ noktalarının farklı $U_x$ en küçük açık komşulukları olduğunu varsayın. $y \in U_x$ ve $y \neq x$ olduğunda $y < x$ yazarız. @prop:shv-finite gereğince bir $\mathcal{F}$ demeti, $y < x$ için $\mathcal{F}_x \to \mathcal{F}_y$ kısıtlama dönüşümleriyle birlikte bir $\mathcal{F}_x = \mathcal{F}(U_x)$ grupları ailesidir. $z < y < x$ için $\mathcal{F}_x \to \mathcal{F}_y \to \mathcal{F}_z$ bileşkesi $\mathcal{F}_x \to \mathcal{F}_z$ kısıtlamasıdır. Şunlar olsun:
$$ C^n(X, \mathcal{F}) = \prod_{x_0 > x_1 > \cdots > x_n} \mathcal{F}_{x_n} , $$ {#eq:drvf-finite-complex}
$$ (dc)(x_0 > \cdots > x_{n+1}) = \sum_{j=0}^{n} (-1)^j c(\cdots > \widehat{x_j} > \cdots) + (-1)^{n+1} c(x_0 > \cdots > x_n)|_{x_{n+1}} , $$
burada şapka bir noktayı kaldırır.

::: proposition prop:drvf-finite-space (Sonlu bir uzayın kohomolojisi) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
$X$ yukarıdaki gibi sonlu bir uzay olsun. O zaman her $\mathcal{F}$ değişmeli grup demeti ve her $n$ için $H^n(X, \mathcal{F}) \cong H^n(C(X, \mathcal{F}))$'dir.
:::

::: proof
$ddc$'nin her değeri, kaldırılan nokta çiftleri üzerinden bir toplamdır. Her çift, zıt işaretlerle iki kez ortaya çıkar, dolayısıyla $dd = 0$'dır. Son iki nokta için bu, kısıtlamaların bileşkesinin kısıtlama olmasını kullanır. $\mathcal{G}^n(U) = C^n(U, \mathcal{F}|_U)$ grupları $X$ üzerinde bir demet oluşturur. Bu demet, bütün zincirler üzerinden, $x_0$'daki, grubu $\mathcal{F}_{x_n}$ olan gökdelen demetlerinin çarpımıdır, çünkü $x_0 \in U$ ise zincirin tümü $U$'dadır. Demek ki $\mathcal{G}^n$ gevşektir ve $\mathcal{G}^n(X) = C^n(X, \mathcal{F})$'dir. $\mathcal{F} \to \mathcal{G}$, $s \mapsto (s|_{x_0})$'ın bir çözülüm olduğunu gösteriyoruz. $x$'teki sap, önüne $\mathcal{F}_x$ konmuş olarak $U_x$'in kompleksidir. $n$ dereceli bir $c$ kozinciri için
$$ (hc)(x_0 > \cdots > x_{n-1}) = \begin{cases} c(x > x_0 > \cdots > x_{n-1}) & \text{eğer } x_0 \neq x, \\ 0 & \text{eğer } x_0 = x, \end{cases} $$
ve $n = 0$ ise $hc = c(x) \in \mathcal{F}_x$ olsun. $dh + hd = 1$ olduğunu kontrol ediyoruz. $x_0 \neq x$ olan bir zincir için $(dc)(x > x_0 > \cdots)$'un ilk terimi $c(x_0 > \cdots)$'dur ve öteki terimleri $-(dhc)(x_0 > \cdots)$'unkilerdir. $x_0 = x$ için $hdc$'nin değeri $0$'dır. $dhc$'de yalnızca $x_0$'sız terim kalır ve bu $c(x > x_1 > \cdots)$'dur ya da $n = 0$ ise $c(x)$'tir. Demek ki saplar tamdır ve @thm:drvf-flasque iddiayı verir.
:::

::: algorithm alg:drvf-finite-space (Sonlu bir uzay üzerindeki bir demetin kohomolojisi)
Girdi: sonlu bir kısmi sıralama ve $\mathbb{F}_p$ üzerinde sonlu boyutlu vektör uzaylarının bir demeti; bu demet, $y < x$ için bileşkeyle uyumlu $\mathcal{F}_x \to \mathcal{F}_y$ matrisleriyle verilir. Çıktı: bütün $H^n(X, \mathcal{F})$'lerin boyutları.

1. Her $n$ için $x_0 > \cdots > x_n$ zincirlerini listeleyin ve her zincire $\dim \mathcal{F}_{x_n}$ koordinatlık bir blok verin.
2. @eq:drvf-finite-complex içindeki $d\colon C^n \to C^{n+1}$'in matrisini blok blok yazın ve $\mathbb{F}_p$ üzerindeki $r_n$ rankını bulun.
3. Her $n$ için $\dim C^n - r_n - r_{n-1}$'i döndürün.
:::

Program, kaldırılan noktanın işaretini her bloğa koyar.

```go file=examples/A10/drvf/drvf.go region=differential
for k, c := range dst {
    sign, end := int64(1), len(c)-1
    for j := range c {
        face := slices.Delete(slices.Clone(c), j, j+1)
        block := chcx.Identity(f.Dim[c[end]])
        if j == end { // the last point goes, so restrict to it
            block = f.Res[[2]int{c[end-1], c[end]}]
        }
        l := slices.IndexFunc(src, func(s []int) bool { return slices.Equal(s, face) })
        for r, row := range block {
            for s, v := range row {
                d[to[k]+r][from[l]+s] += sign * v
            }
        }
        sign = -sign
    }
}
```

Dört noktalı çember için bir noktalı dört zincir ve iki noktalı dört zincir vardır. $d$'nin rankı $3$'tür, dolayısıyla @ex:drvf-finite-circle örneğindeki gibi $H^0$ ve $H^1$'in boyutu $1$'dir.

::: check chk:drvf-flasque
1. $\mathbb{R}$ üzerindeki $\underline{\mathbb{Z}}$ sabit demeti gevşek midir?
2. $U$ ve $V$ kesişmeyen açık kümeler olmak üzere $X = U \cup V$ olsun. @thm:drvf-mayer-vietoris ne söyler?
3. @prop:drvf-closed önermesinde, kapalı olmayan bir $Z$ açık kümesi için hangi adım geçersiz olur?
:::
