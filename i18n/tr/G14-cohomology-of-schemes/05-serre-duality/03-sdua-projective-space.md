---
title: "Projektif uzay üzerinde dualite"
source: content/G14-cohomology-of-schemes/05-serre-duality/03-sdua-projective-space.md
source_hash: "f1209059"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir sınıf kohomolojiyi kaydırır

$\alpha \in \operatorname{Ext}^1(\mathcal{F}, \mathcal{G})$, bir $0 \to \mathcal{G} \to \mathcal{E} \to \mathcal{F} \to 0$ genişlemesinin sınıfı olsun. $H^j(\mathcal{F}) \to H^{j+1}(\mathcal{G})$ bağlantı dönüşümleri dereceyi $1$ artırır. Aynı biçimde, derecesi $i$ olan bir sınıf dereceyi $i$ artırır. Bu dönüşümü bütün $i$'ler için bir kerede tanımlarız.

$X$ bir halkalı uzay, $\mathcal{F}$ ve $\mathcal{G}$ iki $\mathcal{O}_X$-modülü, $\varepsilon : \mathcal{F} \to \mathcal{I}^\bullet$ ve $\mathcal{G} \to \mathcal{J}^\bullet$ injektif çözülümler ve $\alpha \in \operatorname{Ext}^i_X(\mathcal{F}, \mathcal{G})$ olsun. $\alpha$ sınıfı, $da = 0$ olan bir $a : \mathcal{F} \to \mathcal{J}^i$ morfizmasıyla verilir. @thm:resl-comparison gereğince $a^0\varepsilon = a$ ve $da^j = a^{j+1}d$ olan $a^j : \mathcal{I}^j \to \mathcal{J}^{i+j}$ morfizmaları vardır ve herhangi iki seçim homotoptur. $a$'nın, $b : \mathcal{F} \to \mathcal{J}^{i-1}$ ile $d \circ b$ kadar değiştirilmesi de homotop morfizmalar verir. Demek ki $\alpha$ şu iyi tanımlı dönüşümü verir:
$$ \alpha_\ast : H^j(X, \mathcal{F}) \to H^{i+j}(X, \mathcal{G}) , \qquad [s] \mapsto [a^j(s)] \quad \text{şunlar için: } s \in \Gamma(X, \mathcal{I}^j) , \ ds = 0 . $$ {#eq:sdua-action}
Bu dönüşüm $\alpha$'ya göre toplamsaldır. $i = 0$ için bilinen dönüşümdür. $\varphi : \mathcal{F}' \to \mathcal{F}$ için $(\varphi^\ast\alpha)_\ast = \alpha_\ast \circ \varphi_\ast$'dır. Bağlantı dönüşümleriyle işaret farkıyla uyuşur.

::: lemma lem:sdua-product (Bağlantı dönüşümleri ve çarpımlar) {lean="none: not in Mathlib for sheaves of modules at the pinned version"}
$0 \to \mathcal{K} \to \mathcal{E} \to \mathcal{F} \to 0$, $\mathcal{O}_X$-modüllerinin bir tam dizisi olsun. $\alpha \in \operatorname{Ext}^i_X(\mathcal{K}, \mathcal{G})$ ve $\beta \in H^j(X, \mathcal{F})$ olsun; bunların bağlantı dönüşümleri altındaki görüntüleri $\partial\alpha \in \operatorname{Ext}^{i+1}_X(\mathcal{F}, \mathcal{G})$ ve $\delta\beta \in H^{j+1}(X, \mathcal{K})$ olsun. O zaman $H^{i+j+1}(X, \mathcal{G})$'de $(\partial\alpha)_\ast(\beta) = (-1)^{j+1}\alpha_\ast(\delta\beta)$'dır.
:::

::: proof
@thm:resl-horseshoe teoreminin 2. maddesi gereğince, $0 \to \mathcal{I}_K^\bullet \to \mathcal{I}_E^\bullet \to \mathcal{I}_F^\bullet \to 0$ tam ve her derecede $\mathcal{I}_E^j = \mathcal{I}_K^j \oplus \mathcal{I}_F^j$ olacak biçimde injektif çözülümler vardır. $a^j : \mathcal{I}_K^j \to \mathcal{J}^{i+j}$, $\alpha$'ya ait olsun. $\tilde a^j : \mathcal{I}_E^j \to \mathcal{J}^{i+j}$, birinci toplanan üzerinde $a^j$, ikincisi üzerinde $0$ olsun. O zaman $c^j = d\tilde a^j - \tilde a^{j+1}d$, $\mathcal{I}_K^j$ üzerinde $0$'dır; dolayısıyla bir $\mathcal{I}_F^j \to \mathcal{J}^{i+j+1}$ morfizmasıdır ve $c^{j+1}d = d\tilde a^{j+1}d = -dc^j$'dir. Demek ki $(-1)^jc^j$ morfizmaları $d$ ile değişmelidir.

$\tilde a^0$'ın $\mathcal{E}$'ye kısıtlaması $a$'yı genişletir ve $d$ altındaki görüntüsü, $c^0$'ın $\mathcal{F}$'ye kısıtlamasıdır. Demek ki $\partial\alpha$, $c^0|_{\mathcal{F}}$ ile, $(\partial\alpha)_\ast$ ise $(-1)^jc^j$ ile verilir. $s \in \Gamma(X, \mathcal{I}_F^j)$, $\beta$ için bir koçevrim olsun ve onu $(0, s) \in \Gamma(X, \mathcal{I}_E^j)$'ye kaldırın. O zaman $\delta\beta$, $d(0, s) \in \Gamma(X, \mathcal{I}_K^{j+1})$'in sınıfıdır ve şu geçerlidir:
$$ (-1)^jc^j(s) = (-1)^j\bigl(d\tilde a^j(0, s) - \tilde a^{j+1}d(0, s)\bigr) = (-1)^{j+1}a^{j+1}(d(0, s)) . $$
:::

## Teorem

$k$ bir cisim, $P = \mathbb{P}^n_k$ ve $\omega = \omega_P \cong \mathcal{O}(-n-1)$ olsun. @prop:cpsp-trace gereğince kanonik bir $t : H^n(P, \omega) \to k$ izomorfizması, yani iz, vardır. $n = 0$ için $k$'nin özdeşliğidir. $k$ üzerindeki bir $V$ vektör uzayının duali için $V^\vee$ yazarız.

::: theorem thm:sdua-projective-space (Projektif uzay üzerinde dualite) {lean="none: not in Mathlib at the pinned version"}
$k$ bir cisim, $n \geq 0$, $P = \mathbb{P}^n_k$ ve $\mathcal{F}$, $P$ üzerinde koherent bir demet olsun.

1. $0 \leq i \leq n$ için
$$ \operatorname{Ext}^i_P(\mathcal{F}, \omega) \times H^{n-i}(P, \mathcal{F}) \to k , \qquad (\alpha, \beta) \mapsto t(\alpha_\ast(\beta)) $$ {#eq:sdua-projective-space}
eşlemesi, sonlu boyutlu vektör uzaylarının mükemmel bir eşlemesidir.

2. $i > n$ için $\operatorname{Ext}^i_P(\mathcal{F}, \omega) = 0$'dır.
:::

::: proof
Eşleme, $\mathcal{F}$'ye göre doğal olan $D^i_{\mathcal{F}} : \operatorname{Ext}^i_P(\mathcal{F}, \omega) \to H^{n-i}(P, \mathcal{F})^\vee$ doğrusal dönüşümlerini verir. @thm:sfin-serre gereğince $H^{n-i}(P, \mathcal{F})$ uzayları sonlu boyutludur. Demek ki 1. madde için $D^i_{\mathcal{F}}$'nin birebir örten olduğunu gösteririz. $n = 0$ ise $\mathcal{F}$ sonlu boyutlu bir vektör uzayıdır ve iki madde de tanımlardan çıkar. $n \geq 1$ olsun.

*$i = 0$ durumu.* $\mathcal{F} = \mathcal{O}(m)$ için eşleme $H^0(\omega(-m)) \times H^n(\mathcal{O}(m)) \to k$'dir ve @thm:cpsp-pairing gereğince mükemmeldir. Demek ki $D^0$, $\mathcal{O}(m)$ demetlerinin sonlu toplamları için birebir örtendir. @cor:qcoh-graded-presentation gereğince her $\mathcal{F}$'nin böyle toplamlarla bir $\mathcal{E}_1 \to \mathcal{E}_0 \to \mathcal{F} \to 0$ sunumu vardır. $\operatorname{Hom}(-, \omega)$ funktörü soldan tamdır. @cor:cech-bound gereğince $H^{n+1}$, $0$ olduğundan $H^n(P, -)$ funktörü koherent demetler üzerinde sağdan tamdır. Demek ki $H^n(P, -)^\vee$ de soldan tamdır. Şu iki satır ve düşey $D^0$ dönüşümleri için beş lemması (@thm:chcx-five),
$$ \begin{array}{ccccccc} 0 & \to & \operatorname{Hom}(\mathcal{F}, \omega) & \to & \operatorname{Hom}(\mathcal{E}_0, \omega) & \to & \operatorname{Hom}(\mathcal{E}_1, \omega) \\ 0 & \to & H^n(\mathcal{F})^\vee & \to & H^n(\mathcal{E}_0)^\vee & \to & H^n(\mathcal{E}_1)^\vee \end{array} $$
$D^0_{\mathcal{F}}$'nin birebir örten olduğunu gösterir.

*$i \geq 1$'e adım.* @thm:qcoh-serre gereğince, $m \geq 1$ ile örten bir $\mathcal{E} = \mathcal{O}(-m)^r \to \mathcal{F}$ morfizması vardır. $\mathcal{K}$ bunun çekirdeği olsun. $i \geq 1$ için, @thm:cpsp-cohomology ve @cor:cech-bound gereğince $\operatorname{Ext}^i(\mathcal{E}, \omega) = H^i(\omega(m))^r = 0$'dır. $1 \leq i \leq n$ için ayrıca $H^{n-i}(\mathcal{E}) = 0$'dır, çünkü $n - i < n$ ve $-m < 0$'dır. Demek ki şu diyagramın satırları
$$ \begin{array}{ccccccc} \operatorname{Ext}^{i-1}(\mathcal{E}, \omega) & \to & \operatorname{Ext}^{i-1}(\mathcal{K}, \omega) & \to & \operatorname{Ext}^i(\mathcal{F}, \omega) & \to & 0 \\ H^{n-i+1}(\mathcal{E})^\vee & \to & H^{n-i+1}(\mathcal{K})^\vee & \to & H^{n-i}(\mathcal{F})^\vee & \to & 0 \end{array} $$
$1 \leq i \leq n$ için tamdır. Düşey dönüşümler $D^{i-1}_{\mathcal{E}}$, $D^{i-1}_{\mathcal{K}}$ ve $D^i_{\mathcal{F}}$'dir. Soldaki kare değişmelidir, sağdaki ise @lem:sdua-product gereğince işaret farkıyla değişmelidir. $D^{i-1}$ bütün koherent demetler için birebir örten ise $D^i_{\mathcal{F}}$ birebir örtendir. Bu, 1. maddeyi tümevarımla ispatlar.

*$i > n$ dereceleri.* Üst satır her $i \geq 1$ için tamdır. $i = n + 1$ için $\operatorname{Ext}^n(\mathcal{K}, \omega)$ grubu $H^0(\mathcal{K}) \subseteq H^0(\mathcal{E}) = 0$'ın dualidir, dolayısıyla bütün koherent $\mathcal{F}$'ler için $\operatorname{Ext}^{n+1}(\mathcal{F}, \omega) = 0$'dır. $i > n + 1$ için satır $\operatorname{Ext}^i(\mathcal{F}, \omega) \cong \operatorname{Ext}^{i-1}(\mathcal{K}, \omega)$'yı verir ve bu, tümevarım gereğince $0$'dır.
:::

$\mathcal{F}$ yerel serbest iken teorem, $H^i(P, \mathcal{F}^\vee \otimes \omega)$ ile $H^{n-i}(P, \mathcal{F})$'nin birbirinin duali olduğunu söyler; $\mathcal{F} = \mathcal{O}(m)$ için bu yine @cor:cpsp-duality sonucudur. Kazanç, $\mathcal{F}$'nin bir alt şemanın yapı demeti olabilmesidir.

::: example ex:sdua-quartic-again (Kuartik tablosu, ikinci kez)
$C \subset P = \mathbb{P}^2_k$, derecesi $d \geq 1$ olan bir $f$ formunun sıfır şeması olsun. $0 \to \mathcal{O}(-d) \xrightarrow{f} \mathcal{O} \to \mathcal{O}_C \to 0$ çözülümü ve @prop:sdua-ext-rules önermesinin 4. maddesi şunu verir:
$$ \mathcal{E}xt^1(\mathcal{O}_C, \omega) = \mathcal{O}_C(d - 3) , \qquad \mathcal{E}xt^i(\mathcal{O}_C, \omega) = 0 \text{, şu değerler için: } i \neq 1 . $$
Demek ki spektral dizinin bir satırı vardır ve $\operatorname{Ext}^{1+p}_P(\mathcal{O}_C(m), \omega) = H^p(C, \mathcal{O}_C(d - 3 - m))$'dir. @thm:sdua-projective-space gereğince bu uzay $H^{1-p}(C, \mathcal{O}_C(m))$'nin dualidir. $d = 4$ ve $p = 0$ için bu, @eq:sdua-quartic eşitliğidir; bu kez sayıların arkasında bir eşleme vardır.
:::

Örnek, koboyutu $r$ olan bir $X$ alt şemasına nasıl geçileceğini gösterir. $\mathcal{E}xt^r(\mathcal{O}_X, \omega_P)$ demeti $\omega$'nın yerini alır. Buradaki gibi öteki $\operatorname{Ext}$ demetleri $0$ ise $P$'nin dualitesi bütün derecelerde $X$'e geçer.

::: check chk:sdua-projective-space

1. $Z \subset \mathbb{P}^n_k$, $s$ rasyonel noktadan oluşan sonlu bir küme olsun. Bütün $i$ ve $m$'ler için $\operatorname{Ext}^i(\mathcal{O}_Z(m), \omega)$'nın boyutlarını teoremden, $n = 2$ için bir kez de @prop:sdua-ext-affine önermesinden bulun.
2. $m = 0$ alırsak $i \geq 1$'e adımın ispatı nerede bozulur?
3. $L \subset \mathbb{P}^3_k$ bir doğru olsun. $\mathcal{E}xt^i(\mathcal{O}_L, \omega)$ demetlerinden hangisi $0$ değildir? Koszul kompleksini kullanın ve bu demeti bulun.
:::
