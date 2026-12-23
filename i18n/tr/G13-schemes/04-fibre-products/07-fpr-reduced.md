---
title: "İndirgenmiş yapı ve görüntü"
source: content/G13-schemes/04-fibre-products/07-fpr-reduced.md
source_hash: "2113444e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İdeallerden kapalı alt şemalar

Bir $X$ şemasının bir kapalı alt şemasını tanımlamak için her afin açık küme için bir ideal veririz. İdeallerin daha küçük kümeler üzerinde uyuşması gerekir.

::: lemma lem:fpr-ideals (İdeallerden kapalı alt şemalar) {lean="none: the proof is long and is left to a later pass"}
$X$ bir şema olsun. Her $U$ afin açık kümesi için $I_U$, her $f \in \mathcal{O}_X(U)$ için $I_{U_f} = I_U\,\mathcal{O}_X(U)_f$ olacak biçimde, $\mathcal{O}_X(U)$'nun bir ideali olsun.

1. Her $U$ afin açık kümesi için $i^{-1}(U) = \operatorname{Spec}\mathcal{O}_X(U)/I_U$ olan yalnız bir $i : Z \to X$ kapalı alt şeması vardır.
2. Bir $g : T \to X$ morfizması, ancak ve ancak bir afin açık örtünün bütün $U$ üyeleri için $\Gamma(g^{-1}(U), \mathcal{O}_T)$'de $g^\flat(I_U) = 0$ ise $Z$ üzerinden çarpanlanır.
:::

::: proof
1. $Z_U = \operatorname{Spec}\mathcal{O}_X(U)/I_U$, $U$'nun bir kapalı alt şeması, olsun. $U$ ve $V$ afin açık kümeler olsun. @prop:schm-basis önermesinin 3. maddesi gereğince $U \cap V$ kümesi, hem $U$'nun hem de $V$'nin temel açık kümeleri olan $W$ açık kümeleriyle örtülür. İdealler üzerindeki koşul gereğince $W$'nin $Z_U$'daki ters görüntüsü $Z_W$'dir, $W$'nin $Z_V$'deki ters görüntüsü de öyledir. Bu, iki ters görüntü arasında $W$ üzerinde bir izomorfizma verir. $W$ üzerinde bir izomorfizma biriciktir, çünkü bir morfizma bir kapalı daldırma üzerinden en çok bir biçimde çarpanlanır (@cor:fpr-closed-pieces). Demek ki bu izomorfizmalar ortak kısımlarda uyuşur ve $U \cap V$'nin $Z_U$'daki ve $Z_V$'deki ters görüntüleri arasında, $U \cap V$ üzerinde bir izomorfizmaya yapışır. Koçevrim koşulu aynı biriciklik gereğince sağlanır. @thm:schm-glue gereğince $Z_U$'lar, $X$'e giden bir $i$ morfizmasıyla birlikte bir $Z$ şemasına yapışır. @eq:fpr-preimage içindeki gibi $i^{-1}(U) = Z_U$'dur. Demek ki $i$ her $U$ üzerinde bir kapalı daldırmadır, dolayısıyla bir kapalı daldırmadır.

   $Z'$ böyle başka bir kapalı alt şema ise her $U$ üzerinde $Z$'ye, $U$ üzerinde yalnız bir izomorfizma vardır ve bu izomorfizmalar yapışır.
2. $g = i \circ h$ ise $g^\flat(I_U) = h^\flat(i^\flat(I_U)) = 0$'dır. Tersine, örtünün üyeleri için $g^\flat(I_U) = 0$ olsun. @prop:aff-closed önermesinin 3. maddesi gereğince $i \circ h_U = g$ olan biricik bir $h_U : g^{-1}(U) \to Z_U$ vardır. $h_U$'lar biriciklik gereğince ortak kısımlarda uyuşur ve yapışırlar.
:::

@cor:fpr-closed-pieces gereğince her kapalı alt şema böyle bir idealler ailesinden gelir. Bölüm 8 aileyi tek bir ideal demetinde toplar. Bazı ideal demetleri bir kapalı alt şema vermez (@exr:fpr-dvr-ideal).

## İndirgenmiş yapı

::: proposition prop:fpr-reduced (Kapalı bir küme üzerindeki indirgenmiş yapı) {lean="none: the proof is long and is left to a later pass"}
$Z$, bir $X$ şemasının kapalı bir alt kümesi olsun. $X$'in, altta yatan kümesi $Z$ olan yalnız bir indirgenmiş kapalı alt şeması vardır. Bir $U$ afin açık kümesi üzerinde ideali şudur:
$$ I_U = \{ a \in \mathcal{O}_X(U) : a(x) = 0 \text{, şu noktaların hepsinde: } x \in Z \cap U \} . $$ {#eq:fpr-vanishing}
$T$ indirgenmiş bir şema ve $g : T \to X$, $g(T) \subseteq Z$ olan bir morfizma olsun. O zaman $g$ bu kapalı alt şema üzerinden yalnız bir biçimde çarpanlanır.
:::

::: proof
*İdealler uyuşur.* $f \in \mathcal{O}_X(U)$ olsun. $\mathcal{O}_X(U)_f$'deki bir $a/f^n$ kesri, ancak ve ancak $af$, $Z \cap U$'nun bütün noktalarında sıfır oluyorsa $Z \cap U_f$'nin bütün noktalarında sıfır olur. Bu, $af \in I_U$ demektir. Demek ki $I_{U_f} = I_U\,\mathcal{O}_X(U)_f$'dir ve @lem:fpr-ideals bir kapalı alt şema verir.

*Küme ve fonksiyonlar.* $U = \operatorname{Spec} A$ olsun. @thm:prsp-correspondence gereğince $I_U$, $Z \cap U$ kapalı kümesinin radikal idealidir. Demek ki $V(I_U) = Z \cap U$'dur ve $A/I_U$ indirgenmiş bir halkadır.

*Biriciklik.* $Z'$, aynı kümeye sahip bir indirgenmiş kapalı alt şema olsun. $U$ üzerinde, $V(J) = Z \cap U$ olan bir $J$ radikal ideali için $\operatorname{Spec} A/J$'dir. Bir radikal ideal kapalı kümesiyle belirlenir, dolayısıyla $J = I_U$'dur.

*İndirgenmiş şemalardan çıkan morfizmalar.* $a \in I_U$ olsun. $g^{-1}(U)$ üzerindeki $g^\flat(a)$ fonksiyonunun her $t$ noktasındaki değeri $0$'dır, çünkü $a(g(t)) = 0$'dır (@prop:lrs-vanish). $g^{-1}(U)$'nun bir afin açık kümesi üzerinde fonksiyon bütün asal ideallerdedir, dolayısıyla nilpotenttir. $T$ şeması indirgenmiştir, dolayısıyla $g^\flat(a) = 0$'dır. Şimdi @lem:fpr-ideals lemmasının 2. maddesini kullanın. Çarpanlanma @cor:fpr-closed-pieces gereğince biriciktir.
:::

Buna $Z$ üzerindeki **indüklenmiş indirgenmiş yapı** (reduced induced structure) deriz. $Z = X$ için $X_{\mathrm{red}}$ yazarız. Bu, afin açık kümeler üzerinde idealleri nilpotent fonksiyonların idealleri olan kapalı alt şemadır ve indirgenmiş bir şemadan çıkan her $T \to X$ morfizması $X_{\mathrm{red}}$ üzerinden çarpanlanır. Demek ki bir $u : X \to Y$ morfizması bir $X_{\mathrm{red}} \to Y_{\mathrm{red}}$ morfizması verir.

::: pitfall pit:fpr-reduced (İndirgenmiş olma nerede gerekir)
1. *$T$ şeması.* $X = \operatorname{Spec} k[\varepsilon]$ olsun. $X$'in birim morfizmasının görüntüsü $X_{\mathrm{red}} = \operatorname{Spec} k$'nin kümesindedir, ama bu morfizma $X_{\mathrm{red}}$ üzerinden çarpanlanmaz. $\varepsilon$ fonksiyonu $0$'a giderdi.
2. *Kesişimler.* @ex:fpr-conic-lines içindeki konik ve teğet doğrusu indirgenmiştir, ama kesişimleri değildir. “İndirgenmiş yapıyı al” işlemi $2$ katlılığını kaybeder.
:::

Şimdi bir daldırmanın tanımındaki iki sırayı karşılaştırabiliriz. $i : Z \to U$, indirgenmiş bir $Z$ ile bir kapalı daldırma ve $U$, $X$'te açık olsun. $i(Z)$'nin $X$'teki $\overline{Z}$ kapanışına indirgenmiş yapıyı verin. O zaman $\overline{Z} \cap U$, $U$'nun, kümesi $i(Z)$ olan bir indirgenmiş kapalı alt şemasıdır. Demek ki $Z$'dir ve $Z \to X$, $Z \to \overline{Z}$ açık daldırması ile onun ardından gelen bir kapalı daldırmanın bileşkesidir.

## Bir morfizmanın görüntüsü

Bir morfizmanın görüntüsü bir kümedir. Görüntüyü içeren ve olabildiğince küçük olan bir kapalı alt şema arıyoruz. Bir $g : T \to X$ morfizmasına, $X$'in her $U$ afin açık kümesi için $g^{-1}(U)$ kuazi kompakt ise *kuazi kompakt* deriz. Bölüm 5 bu morfizmaları inceler. $T$ ve $X$ afin ise $g^{-1}(U) = T \times_X U$, @lem:fpr-affine gereğince afindir, dolayısıyla $g$ kuazi kompakttır.

::: proposition prop:fpr-image (Şema anlamında görüntü) {lean="none: the proof is long and is left to a later pass"}
$g : T \to X$ kuazi kompakt bir morfizma olsun. $I_U = \ker\big(\mathcal{O}_X(U) \to \Gamma(g^{-1}(U), \mathcal{O}_T)\big)$ idealleri $X$'in bir $Z$ kapalı alt şemasını tanımlar.

1. $g$ morfizması $Z$ üzerinden çarpanlanır. $g$ bir $Z'$ kapalı alt şeması üzerinden çarpanlanıyorsa $Z \to X$, $Z'$ üzerinden çarpanlanır.
2. $Z$'nin altta yatan kümesi $g(T)$'nin kapanışıdır.
3. $T$ indirgenmiş ise $Z$ bu kapanış üzerindeki indirgenmiş yapıdır.
:::

::: proof
*İdealler uyuşur.* $U$ afin, $f \in \mathcal{O}_X(U)$ ve $T' = g^{-1}(U)$ olsun. $f$ fonksiyonu $T'$ üzerinde bir $f'$ fonksiyonu verir ve $g^{-1}(U_f) = T'_{f'}$'dür. $a/f^n$, $U_f$ için olan çekirdekte olsun. O zaman $a$'nın $a'$ geri çekmesi $T'_{f'}$ üzerinde $0$'dır. $T'$ şeması kuazi kompakttır, dolayısıyla @lem:schm-qcqs lemmasının 1. maddesi gereğince bir $m$ için $T'$ üzerinde $f'^m a' = 0$'dır. Demek ki $f^ma \in I_U$ ve $a/f^n \in I_U\,\mathcal{O}_X(U)_f$'dir. Öteki kapsama $I_U$'nun tanımından açıktır. Demek ki @lem:fpr-ideals uygulanır.

1. Birinci cümle @lem:fpr-ideals lemmasının 2. maddesidir. $g$, idealleri $I'_U$ olan $Z'$ üzerinden çarpanlansın. O zaman $I'_U$, $\Gamma(g^{-1}(U), \mathcal{O}_T)$'de $0$'a gider, dolayısıyla $I'_U \subseteq I_U$'dur. Aynı lemma gereğince $Z \to X$, $Z'$ üzerinden çarpanlanır.
2. $Z$'nin kümesi kapalıdır ve $g(T)$'yi içerir. $x \in X$, $g(T)$'nin kapanışının dışında bir nokta olsun. $x$ çevresinde, $g(T)$ ile kesişmeyen bir $U$ afin açık kümesi alın. O zaman $g^{-1}(U) = \varnothing$'dir ve halkası $0$'dır. Demek ki $I_U = \mathcal{O}_X(U)$'dur ve $x \notin Z$'dir.
3. $T$ indirgenmiş ise $\Gamma(g^{-1}(U), \mathcal{O}_T)$ halkası indirgenmiştir. Demek ki onun bir alt halkası olan $\mathcal{O}_X(U)/I_U$ indirgenmiştir. @prop:fpr-reduced içindeki biricikliği kullanın.
:::

$Z$ kapalı alt şemasına $g$ için **şema anlamında görüntü** (scheme-theoretic image) denir. $T = \operatorname{Spec} B$ ve $X = \operatorname{Spec} A$ için bu, $A \to B$'nin görüntüsünün $\operatorname{Spec}$'idir.

::: example ex:fpr-images (İki görüntü)
$k$ bir cisim olsun.

1. $\mathbb{A}^1_k \to \mathbb{A}^2_k$, $t \mapsto (t^2, t^3)$ morfizması $k[x, y] \to k[t]$'ye aittir. Çekirdek $(y^2 - x^3)$'tür, çünkü bu polinom modülünde her eleman $a(x) + b(x)y$'dir ve $t$'nin üsleri çift sayı ve tek sayı olan kuvvetleriyle $a(t^2) + b(t^2)t^3$'e gider. Demek ki şema anlamında görüntü sivri noktalı kübiktir. Doğrudan ona giden morfizma birebir örtendir, ama bir izomorfizma değildir. Orijinin dışında $t = y/x$ bir terstir ve orijinin üzerinde $k[t]/(t^2, t^3)$'ün yalnız bir asal ideali vardır.
2. *İki noktanın bir limiti.* $T$, $\operatorname{Spec} k[t, t^{-1}, x]$'in $x(x - t) = 0$ kapalı alt şeması olsun. $t \ne 0$ için, bir doğru üzerindeki $0$ ve $t$ noktalarından oluşur. $\operatorname{Spec} k[t, x]$'teki görüntüsü $\operatorname{Spec} k[t, x]/(x^2 - tx)$'tir, çünkü $t$ bu halkada bir sıfır bölen değildir. $t = 0$ üzerindeki lif $\operatorname{Spec} k[x]/(x^2)$'dir. Birleşen iki nokta, katlılığı $2$ olan tek bir nokta olur.
:::

$g$ kuazi kompakt değilse 2. madde geçersiz olabilir. @exr:fpr-thickenings alıştırmasında $g$'nin görüntüsü doğrunun tek bir kapalı noktasıdır, ama $g$'nin üzerinden çarpanlandığı biricik kapalı alt şema bütün doğrudur.

::: check chk:fpr-reduced
1. $X = \operatorname{Spec}\mathbb{Z}/72$ olsun. $X_{\mathrm{red}}$'i ve $X$'in bütün kapalı alt şemalarını bulun.
2. $A$ bir tamlık bölgesi ve $f \ne 0$ olduğunda bir $D(f) \to \operatorname{Spec} A$ açık daldırmasının şema anlamında görüntüsü nedir? Ya $f$ nilpotent olduğunda?
3. Bir $k$ cismi üzerindeki bir $X$ şeması ve $k$ üzerindeki bir $K$ cismi için $(X_K)_{\mathrm{red}} = (X_{\mathrm{red}})_K$ mıdır?
:::
