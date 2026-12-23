---
title: Yaratıcı ve üretken kümeler
source: content/F5-computability/11-turing-degrees/02-tdeg-creative.md
source_hash: "52df77af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\overline{K}$ h.s. değildir ve ispat bundan fazlasını gösterir. $\overline{K}$ içinde kalan her h.s. $W_e$ kümesi için $e$ sayısı, $W_e$'nin kaçırdığı bir $\overline{K}$ elemanıdır. Post, tümleyeni bu özelliğe sahip olan h.s. bir kümeye yaratıcı adını verdi [@post1944].

::: definition def:tdeg-creative (Üretken ve yaratıcı kümeler)
Şunu her $e$ için sağlayan tam hesaplanabilir bir $p$ varsa $Y \subseteq \mathbb{N}$ kümesine **üretken** (productive) denir:
$$ W_e \subseteq Y \implies p(e) \in Y \setminus W_e . $$
Böyle bir $p$, $Y$ için bir *üretken fonksiyon*dur. $\overline{C}$ üretkense, h.s. bir $C$ kümesine **yaratıcı** (creative) denir.
:::

::: lean def:tdeg-creative
:::

Üretken bir $Y$ kümesi h.s. değildir: $Y = W_e$ ise $p(e) \in Y \setminus W_e = \emptyset$ olur. Bu yüzden yaratıcı bir küme karar verilebilir değildir (@thm:cenum-complement). @fig:tdeg-productive içindeki resim tanımı gösterir.

::: figure fig:tdeg-productive {fig=f5-tdeg-productive width=0.8}
$\mathbb{N}$ içinde üretken bir $Y$ kümesi. $W_e \subseteq Y$ olan her h.s. $W_e$ kümesi için üretken fonksiyon, $Y$ içinde ve $W_e$ dışında kalan bir $p(e)$ sayısı verir. $Y = \overline{K}$ için $p(e) = e$ alınabilir.
:::

::: proposition prop:tdeg-k-creative ($K$ yaratıcıdır)
1. $K$ yaratıcıdır ve $\overline{K}$ için üretken fonksiyon $p(e) = e$'dir.
2. $Y$ üretkense ve $Y \le_m Z$ ise $Z$ üretkendir. Yani $C$ yaratıcıysa, $D$ h.s. ise ve $C \le_m D$ ise $D$ yaratıcıdır.
:::

::: proof
1. @prop:cenum-k-ce gereğince $K$ h.s.'dir. $W_e \subseteq \overline{K}$ olsun. $e \in W_e$ ise $\varphi_e(e)$ tanımlıdır, yani $e \in K$ olur. Bu da $W_e \subseteq \overline{K}$ ile çelişir. Demek ki $e \notin W_e$ ve aynı $e \in W_e \iff e \in K$ denkliğinden $e \notin K$ olur.
2. $f$, $Y$'yi $Z$'ye indirgesin ve $p$, $Y$ için üretken olsun. s-m-n teoremi (@thm:halt-smn) gereğince şöyle bir tam hesaplanabilir $g$ vardır: $P_{g(e)}$ programı $x$ girdisinde $P_e$ programını $f(x)$ üzerinde çalıştırır. O zaman $W_{g(e)} = f^{-1}(W_e)$ olur. $W_e \subseteq Z$ olsun. O zaman $W_{g(e)} \subseteq f^{-1}(Z) = Y$ olur, dolayısıyla $z = p(g(e))$ sayısı $Y \setminus W_{g(e)}$ içindedir. Buradan $f(z) \in Z$ çıkar. $z \notin f^{-1}(W_e)$ olduğundan $f(z) \notin W_e$ olur. Yani $f \circ p \circ g$, $Z$ için üretkendir. İkinci iddia için @prop:rice-transitive gereğince $\overline{C} \le_m \overline{D}$ olur.
:::

::: lean prop:tdeg-k-creative
:::

Demek ki $K \le_m D$ olan her h.s. $D$ kümesi yaratıcıdır, örneğin $K_0$. Sonraki sonuç, mantıkta yaratıcı kümeler bulur.

::: proposition prop:tdeg-theory-creative (Teoremler yaratıcı bir küme oluşturur) {lean="none: Mathlib has no proof system for first order logic"}
$T \supseteq \mathsf{Q}$, $\mathcal{L}_A$ dilinde, aksiyomlarının kümesi h.s. olan tutarlı bir teori olsun. O zaman $T$'nin teoremlerinin kodlarından oluşan $\mathrm{Thm}_T$ kümesi yaratıcıdır.
:::

::: proof
@thm:cenum-theories gereğince $\mathrm{Thm}_T$ h.s.'dir. $A = \{ d : \varphi_d(d) = 0 \}$ ve $B = \{ d : \varphi_d(d) = 1 \}$ olsun. Bunlar h.s. ve ayrıktır, bu yüzden @prop:ginc-rosser, $d \in A$ için $\mathsf{Q} \vdash \alpha(\bar{d})$ ve $d \in B$ için $\mathsf{Q} \vdash \neg \alpha(\bar{d})$ sağlayan bir $\alpha(x)$ formülü verir. $P_{f(z, e)}$ programı, herhangi bir girdide $W_e$ ile $\mathrm{Thm}_T$ kümelerini sırayla listelesin ve $\alpha(\bar{z})$ formülünün kodunu beklesin. Kod önce $W_e$ içinde görünürse $0$ çıktısı versin. Önce $\mathrm{Thm}_T$ içinde görünürse $1$ çıktısı versin. s-m-n teoremi gereğince $f$ tam ve hesaplanabilirdir. @prop:cenum-parameters, $\varphi_{n(e)} = \varphi_{f(n(e), e)}$ sağlayan tam hesaplanabilir bir $n$ verir. $d = n(e)$ olsun ve $p(e)$, $\alpha(\bar{d})$ formülünün kodu olsun.

$W_e \subseteq \overline{\mathrm{Thm}_T}$ olsun. $p(e) \in W_e$ ise kod $\mathrm{Thm}_T$ içinde görünmez, yani $\varphi_d(d) = 0$ olur. O zaman $d \in A$ ve $T \vdash \alpha(\bar{d})$ olur, yani $p(e) \in \mathrm{Thm}_T$ çıkar. Bu bir çelişkidir. $p(e) \in \mathrm{Thm}_T$ ise kod $W_e$ içinde görünmez, yani $\varphi_d(d) = 1$ olur. O zaman $d \in B$ olur ve $T$ hem $\alpha(\bar{d})$ hem $\neg \alpha(\bar{d})$ formülünü ispatlar. Bu tutarlılığa aykırıdır. Demek ki $p(e) \in \overline{\mathrm{Thm}_T} \setminus W_e$ olur.
:::

Bu, @thm:ginc-undecidable sonucunu keskinleştirir: sıradaki teoreme göre $\mathrm{Thm}_T$, $K$ kadar zordur.

::: theorem thm:tdeg-myhill-creative (Myhill) {lean="none: the proof is long and is left to a later pass"}
Yaratıcı bir $C$ kümesi $1$-tamdır: her h.s. $A$ kümesi için $A \le_1 C$ olur. Dolayısıyla h.s. bir $C$ kümesi için şunlar denktir: $C$ yaratıcıdır, $K \le_m C$ ve $K \le_1 C$.
:::

Önce üretken fonksiyonu birebir yapalım. s-m-n teoremi gereğince $W_{g(e)} = W_e \cup \{ p(e) \}$ olacak şekilde tam hesaplanabilir bir $g$ vardır. $W_e \subseteq Y$ ise $k$ üzerinden tümevarımla her $k$ için $W_{g^k(e)} = W_e \cup \{ p(g^j(e)) : j < k \} \subseteq Y$ olur. Her $p(g^k(e))$ değeri $Y \setminus W_{g^k(e)}$ içindedir. Bu yüzden bu değerler ikişer ikişer farklıdır ve $Y \setminus W_e$ içinde yer alır.

::: lemma lem:tdeg-injective (Birebir bir üretken fonksiyon) {lean="none: the proof is long and is left to a later pass"}
Her üretken $Y$ kümesinin birebir bir üretken fonksiyonu vardır.
:::

::: proof
$p$, $Y$ için üretken olsun ve $g$ yukarıdaki gibi olsun. $q(e)$ değerini $e$ üzerinden özyinelemeyle tanımlayalım: $q(e)$, $p(e), p(g(e)), \dots, p(g^e(e))$ değerlerinden $q(0), \dots, q(e - 1)$ arasında olmayan ilkidir. Böyle bir değer yoksa $q(e)$, $q(0), \dots, q(e - 1)$ arasında olmayan en küçük sayıdır. O zaman $q$ tam, hesaplanabilir ve birebirdir. $W_e \subseteq Y$ ise $e + 1$ değer birbirinden farklıdır, bu yüzden bunlardan en az biri $q$'nun önceki $e$ değeri arasında değildir ve $q(e)$, $Y \setminus W_e$ içinde bir $p(g^k(e))$ değeridir.
:::

::: proof (@thm:tdeg-myhill-creative ispatı)
$p$, $\overline{C}$ için birebir bir üretken fonksiyon olsun ve $A$ h.s. olsun. s-m-n teoremi gereğince şöyle bir tam hesaplanabilir $f$ vardır: $P_{f(z, y)}$ programı $x$ girdisinde $y$'nin $A$ içinde görünmesini bekler, sonra $x = p(z)$ ise durur, değilse döngüye girer. Yani $y \in A$ ise $W_{f(z, y)} = \{ p(z) \}$, $y \notin A$ ise $W_{f(z, y)} = \emptyset$ olur. @prop:cenum-parameters içindeki $n$ fonksiyonunu alın, böylece $W_{n(y)} = W_{f(n(y), y)}$ olur. Onun ispatı $n(y) = d(v(y))$ verir. Burada $d$ ve $y \mapsto v(y) = s^1_1(b, y)$ birebirdir (@exr:halt-smn-length). Böylece $h = p \circ n$ tam, hesaplanabilir ve birebirdir.

$y \notin A$ ise $W_{n(y)} = \emptyset \subseteq \overline{C}$ olur, dolayısıyla $h(y) \in \overline{C}$ olur. $y \in A$ ise $W_{n(y)} = \{ h(y) \}$ olur. $h(y) \in \overline{C}$ olsaydı $W_{n(y)} \subseteq \overline{C}$ olurdu, yani $h(y) \notin W_{n(y)}$ çıkardı. Bu bir çelişkidir. Demek ki $h(y) \in C$ olur. Böylece $h$, $A$'nın $C$'ye bir bir-bir indirgemesidir.

Denklik için: yaratıcı bir küme $1$-tamdır, yani $K \le_1 C$ olur. $K \le_1 C$ ise $K \le_m C$ olur. $C$ h.s. iken $K \le_m C$ ise @prop:tdeg-k-creative gereğince $C$ yaratıcıdır.
:::

::: check chk:tdeg-creative
1. $\mathbb{N}$ üretken midir? $\emptyset$ üretken midir?
2. @prop:tdeg-theory-creative ispatı $T$'nin tutarlılığını nerede kullanır?
3. @lem:tdeg-injective lemmasında $W_e \subseteq Y$ olduğunda $p(g^k(e))$ değerleri neden farklıdır?
:::
