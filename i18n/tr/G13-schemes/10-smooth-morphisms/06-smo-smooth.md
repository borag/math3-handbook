---
title: "Pürüzsüz morfizmalar"
source: content/G13-schemes/10-smooth-morphisms/06-smo-smooth.md
source_hash: "507d95eb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Standart biçim

$f = (f_1, \dots, f_r)$, $n$ değişkenli $r$ fonksiyon olsun. Analizde $f = c$ kümesi, türevler matrisinin rankının $r$ olduğu yerde, boyutu $n - r$ olan bir manifolddur. Bunu bir tanıma dönüştürüyoruz. Bir $r \times r$ minörü $0$ değilse matrisin rankı $r$'dir. Değişkenleri, bu minör birincisi olacak biçimde sıralarız.

::: definition def:smo-smooth (Pürüzsüz morfizma)
$A$ üzerinde bir $B$ cebiri şuna izomorf ise *standart pürüzsüzdür*:
$$ A[x_1, \dots, x_n]/(f_1, \dots, f_r) \quad\text{, öyle ki}\quad 0 \le r \le n \quad\text{ve}\quad \det\Bigl(\frac{\partial f_i}{\partial x_j}\Bigr)_{1 \le i, j \le r} \in B^\times . $$ {#eq:smo-standard}
$f(U) \subseteq V$ olan ve $B$'nin $A$ üzerinde standart pürüzsüz olduğu $U = \operatorname{Spec} B \ni x$ ve $V = \operatorname{Spec} A$ afin açık kümeleri varsa şemaların bir $f : X \to S$ morfizması $x \in X$'te *pürüzsüzdür*. $n - r$ sayısı $f$'nin $x$'teki **göreli boyut**udur (relative dimension). Morfizma her noktada pürüzsüz ise bir **şemaların pürüzsüz morfizması**dır (smooth morphism of schemes); ayrıca her noktada $n - r = d$ ise *göreli boyutu $d$ olan pürüzsüz* bir morfizmadır.
:::

::: lean def:smo-smooth
:::

$f$'nin pürüzsüz olduğu noktaların kümesi açıktır. Bir sonraki önerme $n - r$'nin sunuma bağlı olmadığını gösterir. [@grothendieck1967] içindeki tanım farklıdır: $f$ yerel olarak sonlu sunumludur ve @sec:smo-lifting kısmının kaldırma özelliğini taşır. Oradaki denk bir biçim “düz, yerel olarak sonlu sunumlu, lifleri geometrik olarak düzenli”dir. Pürüzsüz morfizmaların düz olduğu Bölüm 11'deki @thm:flm-smooth teoremidir ve onu daha önce kullanmayız.

::: proposition prop:smo-locally-free (Pürüzsüz bir morfizmanın diferansiyelleri)
1. $B$, $A$ üzerinde @eq:smo-standard biçiminde standart pürüzsüz olsun. O zaman $\Omega_{B/A}$ serbesttir ve tabanı $dx_{r + 1}, \dots, dx_n$'dir. Demek ki $f : X \to S$, $x$'te pürüzsüz ise $\Omega_{X/S}$, $x$'in yakınında serbesttir ve rankı $x$'teki göreli boyuttur.
2. $f : X \to Y$, $S$ üzerindeki şemaların pürüzsüz bir morfizması olsun. O zaman
$$ 0 \to f^\ast\Omega_{Y/S} \to \Omega_{X/S} \to \Omega_{X/Y} \to 0 $$ {#eq:smo-smooth-sequence}
dizisi tamdır ve küçük açık kümeler üzerinde parçalanır.
:::

::: proof
1. @prop:smo-jacobian gereğince bağıntılar $i = 1, \dots, r$ için $\sum_j (\partial f_i/\partial x_j)dx_j = 0$'dır. Bu sistemin ilk $r$ sütunu tersinir bir matris oluşturur (A6, @prop:talg-det-unit). Demek ki $dx_1, \dots, dx_r$'yi çözebiliriz ve öteki $dx_j$'ler için hiçbir bağıntı kalmaz. $\Omega_{X/S}$'nin $x$'teki lifinin boyutu her sunum için $n - r$'dir.
2. Soru yereldir. Demek ki @def:smo-smooth gereğince $S = \operatorname{Spec} A$, $Y = \operatorname{Spec} B$ ve $C = B[x_1, \dots, x_n]/(f_1, \dots, f_r)$, $B$ üzerinde standart pürüzsüz olmak üzere $X = \operatorname{Spec} C$ alabiliriz. $D : B \to M$ bir $C$-modülüne giden bir $A$-türetmesi olsun. $D(x_{r + 1}) = \dots = D(x_n) = 0$ için $D(x_1), \dots, D(x_r)$ elemanları
$$ f_i^D(x) + \sum_{j = 1}^{r} \frac{\partial f_i}{\partial x_j}\,D(x_j) = 0 \qquad (i = 1, \dots, r), $$
sistemini çözmelidir; burada $f_i^D$'nin katsayıları, $f_i$'ninkilere $D$ uygulanarak elde edilir. Matris $C$ üzerinde tersinirdir, dolayısıyla bir çözüm vardır ve $D$, $C$'ye genişler. @thm:smo-sequences gereğince birinci dönüşüm birebirdir ve parçalanır.
:::

::: lean prop:smo-locally-free
:::

Tek bir noktada $0$ olmayan bir minör yeter, çünkü onu tersinir yapabiliriz.

::: lemma lem:smo-minor (Tek bir noktada tek bir minör) {lean="none: the proof is long and is left to a later pass"}
$B = A[x_1, \dots, x_n]/(f_1, \dots, f_r)$ ve $x \in \operatorname{Spec} B$ olsun. $(\partial f_i/\partial x_j)$ matrisinin bir $r \times r$ minörünün $\kappa(x)$'te $0$ olmadığını varsayın. O zaman $\operatorname{Spec} B \to \operatorname{Spec} A$, $x$'te göreli boyutu $n - r$ olan pürüzsüz bir morfizmadır. $B$, $A$ üzerinde standart pürüzsüz ve $b \in B$ ise $B_b$, $A$ üzerinde standart pürüzsüzdür.
:::

::: proof
Değişkenleri, minör $h = \det(\partial f_i/\partial x_j)_{i, j \le r}$ olacak biçimde sıralayın. Bir $g \in A[x_1, \dots, x_n]$ kaldırmasıyla herhangi bir $b \in B$ için
$$ B_b = A[y, x_1, \dots, x_n]/(gy - 1, f_1, \dots, f_r) . $$
olur. Bu sunumun $y, x_1, \dots, x_r$ değişkenlerine ait minörü $g \cdot h$'dir, çünkü $y$, $f_i$'lerde geçmez. Birinci iddiada $b = h$ alın. İkinci iddiada $h$, $B$'de tersinirdir. İki durumda da $gh$, $B_b$'de tersinirdir ve göreli boyut $(n + 1) - (r + 1)$'dir.
:::

## Örnekler

$\mathbb{A}^n_S$ ve $\mathbb{P}^n_S$ uzayları, $r = 0$ ile, $S$ üzerinde göreli boyutu $n$ olan pürüzsüz şemalardır. Açık daldırmalar göreli boyutu $0$ olan pürüzsüz morfizmalardır.

::: example ex:smo-circles (Çemberler)
$q : \mathbb{A}^2_k \to \mathbb{A}^1_k$, $(x, y) \mapsto x^2 + y^2$ olsun ve $k$'nin karakteristiği $2$'den farklı olsun. Hedefteki $c$ koordinatıyla kaynak $\operatorname{Spec} k[c][x, y]/(x^2 + y^2 - c)$'dir. Türevler $2x$ ve $2y$'dir. Demek ki $q$, orijin dışındaki her noktada göreli boyutu $1$ olan pürüzsüz bir morfizmadır (@fig:smo-standard). Orijinde $\Omega_{\mathbb{A}^2/\mathbb{A}^1}$'in lifinin boyutu $2$'dir, yakınında ise boyut $1$'dir. Demek ki bu demet orijinin yakınında serbest değildir ve $q$ orada pürüzsüz değildir. Karakteristik $2$'de demet rankı $2$ olan serbest bir demettir, ama $q$'nun lifleri eğrilerdir. @thm:smo-regular gereğince $q$ hiçbir noktada pürüzsüz değildir.
:::

::: figure fig:smo-standard {fig=g13-smo-standard width=0.65}
$(x, y) \mapsto x^2 + y^2$'nin bazı liflerinin gerçek noktaları. Orijin dışındaki her noktada türevlerin $(2x, 2y)$ vektörünün rankı $1$'dir. Lif orada pürüzsüzdür ve teğeti vektöre diktir. Vektörler uzunluklarının dörtte biriyle çizilmiştir.
:::

::: example ex:smo-good-reduction ($\mathbb{Z}[1/2]$ üzerinde bir eğri)
$B = \mathbb{Z}[x, y]/(y^2 - x^3 + x)$ ve $X = \operatorname{Spec} B$ olsun. @ex:smo-tangent-line örneğinin hesabı her kalan sınıfı cisminde işler. $2y$ ve $1 - 3x^2$ türevlerinin $X$ üzerinde yalnızca karakteristiği $2$ olan noktalarda ortak bir sıfırı vardır. Demek ki @lem:smo-minor gereğince $X$, $\mathbb{Z}[1/2]$ üzerinde göreli boyutu $1$ olan pürüzsüz bir şemadır. $2$ üzerindeki lif $\mathbb{F}_2$ üzerindeki $y^2 = x^3 - x$ eğrisidir. Türevleri $0$ ve $(1 + x)^2$'dir. Demek ki $X \to \operatorname{Spec}\mathbb{Z}$, $z = (2, x - 1, y)$ dışındaki her noktada pürüzsüzdür. $z$'de $\Omega_{X/\mathbb{Z}}$'nin lifinin boyutu $2$'dir. $X$, $z$'de pürüzsüz olsaydı göreli boyut $z$'nin yakınında $2$ olurdu. Ama öteki noktalarda $1$'dir ve $z$'nin her komşuluğu bunlardan bazılarını içerir.
:::

## Taban değişimi ve bileşke

::: proposition prop:smo-permanence (Taban değişimi ve bileşke)
1. $X \to S$ göreli boyutu $d$ olan pürüzsüz bir morfizma ve $S' \to S$ herhangi bir morfizma ise $X \times_S S' \to S'$ göreli boyutu $d$ olan pürüzsüz bir morfizmadır. Özel olarak $X_s$ lifleri $\kappa(s)$ cisimleri üzerinde pürüzsüzdür.
2. $f : X \to Y$, $x$'te ve $g : Y \to S$, $f(x)$'te pürüzsüz ise $g \circ f$, $x$'te pürüzsüzdür. Göreli boyutlar toplanır.
:::

::: lean prop:smo-permanence
:::

1\. maddenin ispatı kısadır: $B$'nin $A$ üzerindeki bir @eq:smo-standard sunumu, $B \otimes_A A'$'nün $A'$ üzerindeki bir sunumudur ve halkaların bir homomorfizması tersinir elemanları tersinir elemanlara gönderir. 2\. maddenin ispatı @exr:smo-composition alıştırmasıdır.

Pürüzsüz lifler pürüzsüz bir morfizma için yetmez. Orijinin $\mathbb{A}^1_k$'deki kapalı daldırmasının lifleri $\operatorname{Spec} k$ ve $\varnothing$'dir ve bunlar pürüzsüzdür. Ama morfizma pürüzsüz değildir. Aksi hâlde @thm:smo-lifting gereğince $\operatorname{Spec} k$'nin birim dönüşümü, doğru üzerinde bir $\operatorname{Spec} k[t]/(t^2) \to \operatorname{Spec} k$ morfizmasına kaldırılırdı. O zaman $k[t]/(t^2)$'de $t = 0$ olurdu, bu ise yanlıştır. Eksik olan özellik düzlüktür (Bölüm 11).

::: check chk:smo-smooth
1. Hangi $A$ halkaları için $\operatorname{Spec} A[x]/(x^2 - 2)$, $\operatorname{Spec} A$ üzerinde pürüzsüzdür? $A = \mathbb{Z}$, $\mathbb{Z}[1/2]$ ve $\mathbb{F}_2$'yi test edin.
2. $\mathbb{G}_{m, S}$'nin $S$ üzerinde pürüzsüz olduğunu gösterin. Hangi sunumu kullanırsınız?
3. $xy = 0$ düğümünün $x$ eksenine izdüşümü nerede pürüzsüzdür? $\Omega$'nın liflerinin boyutunu kullanın.
4. $X \to S$ göreli boyutu $d$ olan pürüzsüz bir morfizma ve $S' \to S$ bir morfizma olsun. $X \times_S S'$ boş olabilir mi? O zaman göreli boyutu nedir?
:::
