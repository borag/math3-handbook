---
title: "Ağırlıklar ve kapalı alt şemalar"
source: content/G13-schemes/07-proj/03-prj-examples.md
source_hash: "8cd1216a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Homojen ideallerden kapalı alt şemalar

$I$, $S_\bullet$'nin bir homojen ideali ve $f$, derecesi $d \ge 1$ olan bir homojen eleman olsun. $S_\bullet/I$ bölüm halkası derecelidir. Yerelleştirme tam dizileri korur, derecesi $0$ olan parçayı almak da öyle. Bu yüzden
$$ (S_\bullet/I)_{(f)} = S_{(f)}/I_{(f)} , \qquad I_{(f)} = \{ a/f^m : m \ge 0, \ a \in I \cap S_{md} \} . $$ {#eq:prj-ideal-pieces}
Bu izomorfizmalar kesirlerle uyumludur. Demek ki $D_+(f)$ üzerinde $\operatorname{Spec} S_{(f)}/I_{(f)} \to \operatorname{Spec} S_{(f)}$ olan bir $\operatorname{Proj} S_\bullet/I \to \operatorname{Proj} S_\bullet$ morfizması elde ederiz. Bu, görüntüsü $V_+(I)$ olan bir kapalı daldırmadır. $I$'nın bu kapalı alt şemayı *tanımladığını* söyleriz.

::: example ex:prj-two-ideals (İki ideal, tek bir alt şema)
$S_\bullet = k[x, y]$'de $I = (x)$ ve $J = (x^2, xy)$ olsun. $x \notin J$ olduğundan $J \subsetneq I$'dır. $D_+(x)$ üzerinde ikisi de $x^2/x^2 = 1$'i içerir, dolayısıyla iki alt şema da orada boştur. $D_+(y)$ üzerinde $u = x/y$ olsun. O zaman $I_{(y)} = (u)$ ve $J_{(y)} = (u^2, u) = (u)$'dur. Demek ki $I$ ve $J$, $\mathbb{P}^1_k$'nin aynı alt şemasını, $(0 : 1)$ indirgenmiş noktasını tanımlar. $\operatorname{Spec} k[x, y]$ düzleminde idealler farklı alt şemalar tanımlar. İkincisinin orijinde fazladan bir teğet yönü vardır (@fig:prj-saturation) ve $\operatorname{Proj}$'un dışarıda bıraktığı şey orijindir.
:::

::: figure fig:prj-saturation {fig=g13-prj-saturation width=0.95}
$(x)$ ve $(x^2, xy)$ idealleri. Solda ve ortada: düzlemin alt şemaları yalnızca, ikincinin nilpotent bir $x$ fonksiyonunun bulunduğu orijinde farklıdır. Sağda: $\mathbb{P}^1$'de ikisi de aynı indirgenmiş noktayı verir.
:::

## Ağırlıklı koordinatlar

$A$ bir halka ve $a_0, \dots, a_n \ge 1$ tam sayılar olsun. $\mathbb{P}_A(a_0, \dots, a_n)$ **ağırlıklı projektif uzay**ı (weighted projective space), $\deg x_i = a_i$ ve $A$'nın elemanları $0$ derecesinde olmak üzere, $\operatorname{Proj} A[x_0, \dots, x_n]$'dir. $D_+(x_i)$ kümeleri onu örter. Cebirsel kapalı bir $k$ cismi üzerinde, değerleri $k$'de olan noktaları sıfırdan farklı vektörlerdir; burada $\lambda \in k^\times$ olmak üzere $(x_0, \dots, x_n)$ ve $(\lambda^{a_0}x_0, \dots, \lambda^{a_n}x_n)$ aynı noktadır. İspatı dışarıda bırakıyoruz ve bunu kullanmıyoruz.

Böyle uzayları karşılaştırmak için derecelendirmeyi değiştiririz. $d \ge 1$ için $S_\bullet^{(d)}$, $n$ derecesinde $S_{nd}$ olan dereceli halka olsun. Halka olarak bu, $S_\bullet$'nin, dereceleri $d$'nin katları olan parçasıdır.

::: proposition prop:prj-veronese (Bir derecenin katları) {lean="none: the proof is long and is left to a later pass"}
Her $S_\bullet$ dereceli halkası ve her $d \ge 1$ için $\mathfrak{p} \mapsto \mathfrak{p} \cap S_\bullet^{(d)}$ dönüşümü, $S_0$ üzerindeki şemaların bir $\operatorname{Proj} S_\bullet \cong \operatorname{Proj} S_\bullet^{(d)}$ izomorfizmasıdır. $D_+(f)$'yi $D_+(f^d)$'ye gönderir.
:::

::: proof
$f \in S_\bullet$, derecesi $e \ge 1$ olan bir homojen eleman olsun. O zaman $D_+(f) = D_+(f^d)$ ve $S_f = S_{f^d}$'dir, dolayısıyla $S_{(f)} = S_{(f^d)}$'dir. $S_{(f^d)}$'nin bir elemanı, $a \in S_{dem}$ ile $a/f^{dm}$'dir ve $a$ ile $f^d$, $S_\bullet^{(d)}$'dedir. Demek ki $S_{(f^d)}$, $D_+(f^d) \subseteq \operatorname{Proj} S_\bullet^{(d)}$'nin de halkasıdır. $\mathfrak{p} \in D_+(f)$ için $a/f^{dm}$ kesri, ancak ve ancak $a \in \mathfrak{p} \cap S_\bullet^{(d)}$ ise $\mathfrak{p}S_f$'dedir, dolayısıyla noktalar üzerinde izomorfizma $\mathfrak{p} \mapsto \mathfrak{p} \cap S_\bullet^{(d)}$'dir. Bu eşitlikler kesirlere uyar ve $f^dg^d = (fg)^d$'dir, dolayısıyla $D_+(f^d)$ kümelerinin birleşimi üzerine bir izomorfizmaya yapışırlar. Her homojen $g \in S_\bullet^{(d)}$ için $D_+(g) = D_+(g^d)$ olduğundan bu birleşim $\operatorname{Proj} S_\bullet^{(d)}$'nin tamamıdır.
:::

::: proposition prop:prj-weighted (Ağırlıklı bir düzlem bir konidir) {lean="none: the proof is long and is left to a later pass"}
$A$ bir halka olsun. $\mathbb{P}_A(1, 1, 2)$ ağırlıklı projektif uzayı, $x, y, z, w$ koordinatlar olmak üzere, $\mathbb{P}^3_A$'nın $xz - y^2$ ile tanımlanan kapalı alt şemasına $A$ üzerinde izomorftur.
:::

::: proof
Dereceleri $1, 1, 2$ olmak üzere $S_\bullet = A[u, v, w]$ olsun. $i + j$ çift sayı olan $u^iv^jw^l$ tek terimlileri, $S_\bullet^{(2)}$'nin $A$ üzerindeki bir tabanıdır. Böyle bir tek terimli, $S_\bullet^{(2)}$'deki derecesi $1$ olan $u^2, uv, v^2, w$ elemanlarının bir çarpımıdır. Demek ki dereceli $A$-cebirlerinin
$$ \Phi : A[x, y, z, w] \to S_\bullet^{(2)} , \qquad x \mapsto u^2 , \quad y \mapsto uv , \quad z \mapsto v^2 , \quad w \mapsto w $$ {#eq:prj-weighted}
homomorfizması örtendir ve $xz - y^2$ çekirdeğindedir. $xz - y^2$ modülünde her polinom, $x^az^bw^l$ ve $x^ayz^bw^l$ tek terimlilerinin bir bileşimidir. Bunların görüntüleri $u^{2a}v^{2b}w^l$ ve $u^{2a + 1}v^{2b + 1}w^l$'dir ve bunlar farklı tek terimlilerdir. Demek ki bileşim yalnızca $0$ ise $0$'a gider ve çekirdek $(xz - y^2)$'dir. İddia @prop:prj-veronese ve @eq:prj-ideal-pieces gereğince çıkar.
:::

İspat $A$ üzerinde hiçbir varsayım gerektirmez. $w$ olmadan $\mathbb{P}^1_A$'nın $\mathbb{P}^2_A$'daki $xz = y^2$ koniğine izomorf olduğunu gösterir. $w$ ile bu konik üzerindeki koniyi elde ederiz (@fig:prj-weighted). $u = v = 0$ tepe noktası $\operatorname{Spec} A$'nın bir kopyasıdır ve bir cisim üzerinde yalnız bir noktadır. Öteki parçalar düzlemdir: $D_+(u) = \operatorname{Spec} A[v/u, w/u^2]$'dir ve $D_+(v)$ benzerdir. Tepe noktasındaki parça $\operatorname{Spec} A[u^2/w, uv/w, v^2/w]$'dir.

::: figure fig:prj-weighted {fig=g13-prj-weighted width=0.95}
$xz = y^2$ konisi olarak $\mathbb{P}(1, 1, 2)$ düzlemi. Solda: ağırlıklı düzlemin $v = cu$ eğrilerinin hepsi $u = v = 0$ noktasından geçer. Sağda: bunlar, koninin tepe noktasından geçen doğrularıdır.
:::

## Hangi idealler aynı alt şemayı tanımlar

Bundan sonra $S_\bullet$, $S_0$ üzerinde, derecesi $1$ olan sonlu sayıda $x_0, \dots, x_n$ elemanıyla üretilsin. $S_0$ halkası keyfîdir. $D_+(x_i)$ kümeleri $\operatorname{Proj} S_\bullet$'yi örter ve $S_{(x_i)}$ ve $I_{(x_i)}$ için $S_{(i)}$ ve $I_{(i)}$ yazarız.

::: definition def:prj-saturation (Doygunlaştırma)
$S_\bullet$'nin bir $I$ homojen ideali için **homojen idealin doygunlaştırması** (saturation of a homogeneous ideal) şudur:
$$ I^{\mathrm{sat}} = \{ a \in S_\bullet : S_+^N a \subseteq I \text{, şu tam sayılardan biri için: } N \ge 0 \} . $$ {#eq:prj-saturation}
$I = I^{\mathrm{sat}}$ ise $I$ idealine *doygun* denir.
:::

::: lean def:prj-saturation
:::

Bu, $I \subseteq I^{\mathrm{sat}}$ olan bir idealdir. Homojendir, çünkü $S_+^N$ homojen $b$ elemanlarıyla üretilir ve $ba \in I$ olması $a$'nın her $a_m$ parçası için $ba_m \in I$ olmasını gerektirir. Derecesi $0$ olan elemanlara izin verilir: $\mathbb{Z}[x_0, \dots, x_n]$'de $(2x_0, \dots, 2x_n)$ idealinin doygunlaştırması $(2)$'dir. Şu geçerlidir:
$$ a \in I^{\mathrm{sat}} \iff \text{her } i \text{ için, bir } N \text{ ile } x_i^Na \in I . $$ {#eq:prj-saturation-charts}
Soldan sağa doğru bu, tanım gereğince geçerlidir. Tersine, $n + 1$ indisin hepsi için ortak bir $N$ alın. $S_+^{(n + 1)N}$ ideali, $x_i$'lerin $(n + 1)N$ dereceli tek terimlileriyle üretilir ve bunların her biri bir $x_i^N$ ile bölünür.

::: theorem thm:prj-saturation (Kapalı alt şemalar ve doygun idealler) {lean="none: the proof is long and is left to a later pass"}
$S_\bullet$, $S_0$ üzerinde, derecesi $1$ olan sonlu sayıda $x_0, \dots, x_n$ elemanıyla üretilsin.

1. $\operatorname{Proj} S_\bullet$'nin her kapalı alt şeması bir homojen idealle tanımlanır.
2. İki homojen ideal $I$ ve $J$, ancak ve ancak $I^{\mathrm{sat}} = J^{\mathrm{sat}}$ ise aynı kapalı alt şemayı tanımlar. Demek ki $\operatorname{Proj} S_\bullet$'nin kapalı alt şemaları doygun homojen ideallere karşılık gelir.
3. Bütün büyük $m$'ler için $I \cap S_m = J \cap S_m$ ise $I$ ve $J$ aynı alt şemayı tanımlar. $S_0$ bir Noether halkası ise karşıtı da geçerlidir.
:::

::: proof
*Kesirler.* $a \in S_m$ olsun. Şunu gösterelim:
$$ a/x_i^m \in I_{(i)} \iff x_i^Na \in I \text{, şu üslerden biri için: } N . $$ {#eq:prj-chart-test}
$b \in I \cap S_l$ ile $a/x_i^m = b/x_i^l$ ise bir $r$ için $x_i^r(x_i^la - x_i^mb) = 0$'dır, dolayısıyla $x_i^{r + l}a \in I$'dır. Tersine $a/x_i^m = x_i^Na/x_i^{m + N}$'dir. @eq:prj-saturation-charts denkleminden, bütün $I$ homojen idealleri ve bütün $a \in S_m$'ler için şunu elde ederiz:
$$ a \in I^{\mathrm{sat}} \iff a/x_i^m \in I_{(i)} \text{, şu değerler için: } i = 0, \dots, n . $$ {#eq:prj-sat-test}

*Madde 2.* Alt şema $I_{(i)}$ ideallerini belirler (@thm:fpr-closed-affine) ve @eq:prj-sat-test gereğince bunlar $I^{\mathrm{sat}}$'ı belirler. Tersine $I$ ve $I^{\mathrm{sat}}$ aynı alt şemayı tanımlar. $I_{(i)} \subseteq (I^{\mathrm{sat}})_{(i)}$'dir ve @eq:prj-sat-test öteki kapsamayı verir. Özel olarak $(I^{\mathrm{sat}})^{\mathrm{sat}} = I^{\mathrm{sat}}$'tır.

*Madde 1.* $Z$ bir kapalı alt şema ve $\mathfrak{a}_i \subseteq S_{(i)}$, $Z \cap D_+(x_i)$'nin ideali olsun. $I$, şu grupların direkt toplamı olsun:
$$ I_m = \{ a \in S_m : a/x_i^m \in \mathfrak{a}_i \text{, şu değerler için: } i = 0, \dots, n \} . $$ {#eq:prj-ideal-of-z}
$b \in S_l$ için $ba/x_i^{l + m} = (b/x_i^l)(a/x_i^m)$'dir, dolayısıyla $I$ bir homojen idealdir. Kuruluş gereğince $I_{(i)} \subseteq \mathfrak{a}_i$'dir. Eşitliği gösterelim. $a/x_i^m \in \mathfrak{a}_i$ ve $j$ herhangi bir indis olsun. $D_+(x_ix_j)$ üzerinde $\mathfrak{a}_i$ ve $\mathfrak{a}_j$ aynı ideali, $Z$'nin idealini üretir. Bu ideal $a/x_j^m = (a/x_i^m)(x_i/x_j)^m$'yi içerir. $D_+(x_ix_j)$'nin halkası, $x_i/x_j$ tersinir yapılmış $S_{(j)}$'dir (@thm:prj-proj, madde 2). Demek ki şunu sağlayan bir $N_j$ vardır:
$$ (x_i/x_j)^{N_j} \cdot a/x_j^m \in \mathfrak{a}_j . $$ {#eq:prj-extend}
$N$, $n + 1$ tane $N_j$ sayısının en büyüğü olsun. O zaman bütün $j$'ler için $x_i^Na/x_j^{m + N} \in \mathfrak{a}_j$'dir, dolayısıyla $x_i^Na \in I$ ve $a/x_i^m \in I_{(i)}$'dir.

*Madde 3.* $I$ ve $J$ bütün $m \ge N$ derecelerinde uyuşsun. O zaman $S_+^NI \subseteq J$'dir, çünkü sol tarafın bir elemanının yalnızca derecesi en az $N$ olan parçaları vardır ve bunlar $I$'dadır. Demek ki $I \subseteq J^{\mathrm{sat}}$'tır ve simetri gereğince $I^{\mathrm{sat}} = J^{\mathrm{sat}}$'tır. Karşıtı için $I$'yı $I^{\mathrm{sat}}$ ile karşılaştırırız. $S_0$ bir Noether halkası ise $S_\bullet$ de öyledir ve $I^{\mathrm{sat}}$'ın, dereceleri en çok $r$ olan sonlu sayıda homojen üreteci vardır. $S_+^NI^{\mathrm{sat}} \subseteq I$ olan bir $N$ vardır. $m \ge r + N$ için $I^{\mathrm{sat}}$'ın $m$ dereceli bir elemanı, bir üreteç ile $S_+^N$'nin bir elemanının çarpımlarının bir toplamıdır. Demek ki $I$'dadır.
:::

Sonlu sayıda harita ortak bir $N$ üssü verir ve sonluluk burada kullanılır. $1$ derecesi de önemlidir. $\deg x = 1$ ve $\deg y = 2$ olan $k[x, y]$'de $(x)$ ve $(x^2)$ ideallerini alın. $D_+(x)$ üzerinde ikisi de $1$'i içerir. $D_+(y)$'nin halkası $k[x^2/y]$'dir ve iki ideal de orada $(x^2/y)$'yi verir. Demek ki aynı alt şemayı tanımlarlar. Ama ikisi de doygundur, çünkü $y^Na \in (x^i)$ olması $a \in (x^i)$ olmasını gerektirir. $x$ elemanının derecesi tek sayıdır ve paydası $y$'nin bir kuvveti olan hiçbir kesir onu göremez.

::: check chk:prj-examples
1. Bütün değişkenlerin derecesi $1$ olmak üzere, $k[x, y, z]$'de $(x^2, xy)$'nin doygunlaştırmasını bulun. @ex:prj-two-ideals ile karşılaştırın.
2. $A[x_0, \dots, x_n]$'nin hangi homojen idealleri $\mathbb{P}^n_A$'nın boş alt şemasını tanımlar?
3. $\ell_1, \ell_2 \in k[x, y]$, birbirinin katı olmayan doğrusal formlar olsun. Hangi doygun ideal, $\mathbb{P}^1_k$'nin iki sıfırlarıyla verilen indirgenmiş alt şemasını tanımlar?
4. $d \ge 1$ için $\mathbb{P}_A(d, d, \dots, d)$'yi betimleyin.
:::
