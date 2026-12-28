---
title: Temsiller komodüllerdir
source: content/F14-monoidal-categories/11-tannakian-categories/03-tnag-representations.md
source_hash: "5b4719a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Toplamsal grup düzlem üzerinde, $r \in R$ olmak üzere, $\begin{pmatrix} 1 & r \\ 0 & 1 \end{pmatrix}$ matrisleriyle etki eder. Bunu bütün $R$ cebirleri için $K$ üzerindeki bir tek doğrusal dönüşümle nasıl yazabiliriz?

$R = K[x] = \mathcal{O}(\mathbb{G}_a)$ ve $r = x$ alın. O zaman $e_1$, $e_1$'e ve $e_2$, $e_2 + x e_1$'e gider. $x$ yerine bir değer koyarsak bütün öbür matrisler bundan gelir. Demek ki etki, şu $\rho \colon K^2 \to K^2 \otimes K[x]$ doğrusal dönüşümünde saklıdır:
$$ \rho(e_1) = e_1 \otimes 1 , \qquad \rho(e_2) = e_2 \otimes 1 + e_1 \otimes x . $$ {#eq:tnag-unipotent}

::: definition def:tnag-representation (Temsil)
$G$, $K$ üzerinde bir afin grup şeması olsun. $G$'nin bir $V$ vektör uzayı üzerinde bir *temsili*, $\mathsf{CAlg}_K$'deki her $R$ için $G(R)$ grubunun $V \otimes R$ $R$-modülü üzerinde $R$-doğrusal dönüşümlerle bir etkisidir. Her $u \colon R \to R'$ homomorfizması için $1 \otimes u \colon V \otimes R \to V \otimes R'$ dönüşümü $(1 \otimes u)(g z) = u(g) (1 \otimes u)(z)$ eşitliğini sağlamalıdır. Bir temsil dönüşümü, bütün $f \otimes 1_R$ dönüşümleri $G(R)$ ile değişmeli olan bir $f$ doğrusal dönüşümüdür. Sonlu boyutlu temsillerin kategorisi $\operatorname{Rep}_K(G)$'dir.
:::

Burada $u(g) = u \circ g$'dir. Sonlu boyutlu bir $V$ için bir temsil, bir $G \to \operatorname{GL}_V$ homomorfizmasıdır.

::: theorem thm:tnag-comodules (Temsiller komodüllerdir)
$G$, bir $K$ cismi üzerinde bir afin grup şeması, $A = \mathcal{O}(G)$ ve $V$, herhangi bir boyutta bir vektör uzayı olsun.

1. $G$'nin $V$ üzerindeki temsilleri, $V$ üzerindeki, $A$ üzerinde sağ [[comodule|komodül]] yapılarına şöyle karşılık gelir:
$$ g(v \otimes 1) = \sum v_0 \otimes v_1(g) \qquad (g \in G(R), \ v \in V) . $$ {#eq:tnag-action}
2. Bir doğrusal dönüşüm ancak ve ancak bir komodül dönüşümü ise bir temsil dönüşümüdür.
3. Temsillerin tensör çarpımı, aşikâr temsil ve bir temsilin duali @prop:rphf-comodule-tensor içindekilerdir. Demek ki $\operatorname{Rep}_K(G)$, takasla, bir rijit, simetrik monoidal Abel kategorisidir ve birim nesnesinin endomorfizmaları $K$'dir.
:::

::: proof
*Madde 1.* Bir temsil verilmiş olsun. $1_A$ birim dönüşümü, $G$'nin $A$ üzerinde bir noktasıdır. $\rho(v) = 1_A (v \otimes 1) \in V \otimes A$ tanımlayın. Her $g \colon A \to R$ noktası, $1_A$'nın $g$ homomorfizması altındaki görüntüsüdür. Demek ki homomorfizmalar üzerindeki koşul $g(v \otimes 1) = (1 \otimes g) \rho(v)$ verir; bu, @eq:tnag-action eşitliğidir. $g$, $R$-doğrusal olarak etki ettiğinden $\rho$ temsili belirler.

Tersine $\rho \colon V \to V \otimes A$ herhangi bir doğrusal dönüşüm olsun. $g \in G(R)$ için $T_g$, $V \otimes R$'nin $T_g(v \otimes 1) = (1 \otimes g) \rho(v)$ olan $R$-doğrusal dönüşümü olsun. Bu dönüşümler homomorfizmalar üzerindeki koşulu sağlar. Şunu hesaplarız:
$$ T_g T_h (v \otimes 1) = \bigl( 1 \otimes [g, h] \bigr) (\rho \otimes 1) \rho(v) , \qquad T_{gh}(v \otimes 1) = \bigl( 1 \otimes [g, h] \bigr) (1 \otimes \Delta) \rho(v) . $$
Birinci formülde $h$ son çarpana uygulanır, çünkü önce $T_h$ etki eder. $\rho$ bir koetki ise ikisi eşittir. Tersine, bütün $g$ ve $h$ için ikisi eşit olsun ve $G(A \otimes A)$ içinde $g = i_1$ ve $h = i_2$ alın. O zaman $[g, h]$ birim dönüşümdür ve $(\rho \otimes 1) \rho = (1 \otimes \Delta) \rho$ elde ederiz. Birim eleman, $V \otimes R$ üzerinde ancak ve ancak $(1 \otimes \varepsilon) \rho = 1_V$ ise birim dönüşüm olarak etki eder. $\rho$ bir koetki ise her iki yasa da geçerlidir ve her $T_g$ tersinirdir, tersi de $T_{g^{-1}}$'dir. Demek ki temsiller koetkilerdir.

*Madde 2.* $f \otimes 1_A$, $1_A \in G(A)$ ile değişmeli ise $\rho_W \circ f = (f \otimes 1) \circ \rho_V$ olur. Tersine bu eşitlik, $T_g$'nin tanımı gereğince, bütün $g$ için $(f \otimes 1) T_g = T_g (f \otimes 1)$ verir.

*Madde 3.* $g$ elemanı $(V \otimes R) \otimes_R (W \otimes R) = V \otimes W \otimes R$ üzerinde $g \otimes g$ ile etki eder. @eq:tnag-action gereğince bu, $v \otimes w \otimes 1$'i $\sum v_0 \otimes w_0 \otimes v_1(g) w_1(g)$'ye gönderir; bu da @eq:rphf-comodule-tensor koetkisidir. Sonlu boyutlu bir $V$ uzayının duali üzerinde $g$, $(g \xi)(v) = \xi(g^{-1} v)$ ile etki eder. $\rho(e_j) = \sum_i e_i \otimes c_{ij}$ ile, o önermedeki gibi, $(g e^i)(e_j) = c_{ij}(g^{-1}) = S(c_{ij})(g)$ elde ederiz. $S \circ S = 1$ ve kategori simetrik olduğundan her nesnenin bir sağ duali de vardır. Komodül dönüşümlerinin çekirdekleri ve koçekirdekleri komodüldür ve $K$'nin bir endomorfizması bir skalerdir.
:::

@thm:rphf-finiteness gereğince $G$'nin her temsili, sonlu boyutlu alt temsillerinin birleşimidir. $\rho = \Delta$ ile $A = \mathcal{O}(G)$ cebiri *düzenli temsil*dir. @eq:tnag-action gereğince $g$ noktası bir $f$ fonksiyonu üzerinde $(gf)(x) = f(xg)$ ile etki eder.

::: example ex:tnag-additive-rep ($\mathbb{G}_a$'nın iki temsili)
$x$ ilkel olduğundan @eq:tnag-unipotent bir koetkidir. Karakteristik $p$'de $x^p$ de ilkeldir. Demek ki $\rho(e_2) = e_2 \otimes 1 + e_1 \otimes x^p$, $K^2$ üzerinde, $\begin{pmatrix} 1 & r^p \\ 0 & 1 \end{pmatrix}$ matrisleriyle verilen başka bir temsildir.
:::

## Sadık temsiller

$V$, tabanı $e_1, \dots, e_n$ olan ve $\rho(e_j) = \sum_i e_i \otimes c_{ij}$ sağlayan, sonlu boyutlu bir temsil olsun. $c_{ij} \in \mathcal{O}(G)$ elemanları @eq:rphf-coefficients içindeki matris katsayılarıdır. $C(V) \subseteq \mathcal{O}(G)$ bunların gerdiği uzay olsun. Bu uzay, $v \in V$ ve $\xi \in V^*$ için bütün $\sum \xi(v_0) v_1$ elemanlarının gerdiği uzaydır da, dolayısıyla tabana bağlı değildir. $\Delta(c_{ij}) = \sum_k c_{ik} \otimes c_{kj}$ olduğundan bir alt kocebirdir.

::: definition def:tnag-faithful (Sadık temsil)
$G \to \operatorname{GL}_V$ bir kapalı gömme ise $G$'nin sonlu boyutlu bir $V$ uzayı üzerindeki temsili *sadık*tır.
:::

::: lemma lem:tnag-faithful (Sadıklık ve katsayılar)
$\mathcal{O}(\operatorname{GL}_V) \to \mathcal{O}(G)$'nin görüntüsü, $C(V)$ ve $S(C(V))$'nin ürettiği alt cebirdir. Demek ki $V$ ancak ve ancak $c_{ij}$ ve $S(c_{ij})$ elemanları $\mathcal{O}(G)$ cebirini üretiyorsa sadıktır.
:::

::: proof
Dönüşüm $x_{ij}$'yi $c_{ij}$'ye gönderir ve bir Hopf cebiri homomorfizmasıdır, dolayısıyla $S(x_{ij})$'yi $S(c_{ij})$'ye gönderir. $K[x_{ij}, 1/\det]$ cebirini $x_{ij}$'ler ve $S(x_{ij})$'ler üretir: $S(x_{ij})$'ler ters matrisin elemanlarıdır ve ters matrisin determinantı $1/\det$'tir.
:::

::: pitfall pit:tnag-kernel (Aşikâr bir çekirdek)
Birçok kitap, bütün $R$ için $G(R) \to \operatorname{GL}_V(R)$ birebir ise bir temsile sadık der. Bir kapalı gömmenin bu özelliği vardır; karşıtı ise sadık düzlük üzerine bir teorem gerektirir. Cisimler üzerindeki noktalar yetmez: @ex:tnag-additive-rep içindeki, $\mathbb{G}_a$'nın $x^p$ ile verilen temsili bu noktalar üzerinde birebirdir. Çekirdeği $\alpha_p$'dir ve katsayıları yalnızca $K[x^p]$'yi üretir. Demek ki sadık değildir.
:::

::: theorem thm:tnag-algebraic (Cebirsel gruplar ve limitler)
$G$, herhangi bir $K$ cismi üzerinde bir afin grup şeması ve $A = \mathcal{O}(G)$ olsun.

1. $G$ ancak ve ancak sonlu boyutlu bir sadık temsili varsa cebirseldir.
2. $A$'nın her sonlu alt kümesi, $A$'nın sonlu üreteçli bir alt Hopf cebirinin içindedir. Demek ki $A$, sonlu üreteçli $A_i$ alt Hopf cebirlerinin yönlendirilmiş birleşimidir ve $G(R)$, $\mathcal{O}(G_i) = A_i$ olan $G_i$ cebirsel gruplarının $G_i(R)$ gruplarının limitidir.
:::

::: proof
*Madde 1.* $V$ sadıksa $A$, sonlu üreteçli $\mathcal{O}(\operatorname{GL}_V)$ cebirinin bir bölümüdür. Tersine $f_1, \dots, f_r$, $A$ cebirini üretsin. @thm:rphf-finiteness gereğince bunlar, $\rho = \Delta$ için, sonlu boyutlu bir $V \subseteq A$ alt komodülünün içindedir. $e_1, \dots, e_n$, $V$'nin bir tabanı ve $\Delta(e_j) = \sum_i e_i \otimes c_{ij}$ olsun. $\varepsilon \otimes 1$'i uygular ve şunu elde ederiz:
$$ e_j = \sum_i \varepsilon(e_i) \, c_{ij} . $$ {#eq:tnag-regular-coefficients}
Demek ki $V \subseteq C(V)$ olur ve $c_{ij}$'ler $A$'yı üretir. @lem:tnag-faithful gereğince $V$ sadıktır.

*Madde 2.* $A$'nın bir sonlu alt kümesi, madde 1'deki gibi bir $V$ alt komodülünün içindedir. $A_V$, $c_{ij}$'lerin ve $S(c_{ij})$'lerin ürettiği alt cebir olsun. @eq:tnag-regular-coefficients gereğince $V$'yi içerir. $\Delta(c_{ij}) = \sum_k c_{ik} \otimes c_{kj}$ ve @thm:hpfm-antipode gereğince $\Delta(S(c_{ij})) = \sum_k S(c_{kj}) \otimes S(c_{ik})$ olur. Ayrıca $S \circ S = 1$'dir. Demek ki $\Delta(A_V) \subseteq A_V \otimes A_V$ ve $S(A_V) \subseteq A_V$ olur ve $A_V$ bir alt Hopf cebiridir. Böyle iki cebirin sonlu üreteç kümeleri birlikte bir üçüncüsünün içindedir, dolayısıyla birleşim yönlendirilmiştir. Bir $A \to R$ homomorfizması, $A_i \to R$ homomorfizmalarının uyumlu bir ailesidir ve @eq:tnag-group-law gereğince çarpım her $A_i$ içinde alınır. Bu, limittir.
:::

::: example ex:tnag-limit (Cebirsel olmayan bir grup)
$\Gamma$, $\mathbb{C}$ içindeki, mertebesi 2'nin bir kuvveti olan bütün birim köklerin grubu olsun. Bu grup, mertebesi $2^k$ olan $\Gamma_k$ devirli gruplarının birleşimidir. Demek ki $D(\Gamma)$, $D(\Gamma_k) \cong \mu_{2^k}$ gruplarının limitidir. $\mathbb{Z}/2^k \cong \Gamma_k \subset \Gamma_{k + 1} \cong \mathbb{Z}/2^{k + 1}$ kapsaması 2 ile çarpmadır, dolayısıyla $\mu_{2^{k + 1}} \to \mu_{2^k}$ dönüşümü $t \mapsto t^2$'dir. $D(\Gamma)$'nın bir noktası, @fig:tnag-limit içindeki gibi, $t_0 = 1$ ve $t_{k + 1}^2 = t_k$ olan bir $(t_0, t_1, \dots)$ dizisidir. $\Gamma$ grubu sonlu üreteçli değildir, dolayısıyla $D(\Gamma)$ cebirsel değildir ve sonlu boyutlu hiçbir sadık temsili yoktur.
:::

::: figure fig:tnag-limit {fig=f14-tnag-limit width=0.95}
$\mu_1$, $\mu_2$, $\mu_4$ ve $\mu_8$'in $\mathbb{C}$ üzerindeki noktaları. Her ok, kare alma dönüşümüdür. Limitin bir noktası işaretlenmiştir: her terimi bir sonrakinin karesi olan bir dizi.
:::

::: check chk:tnag-representations
1. $\mathbb{G}_m$'nin $K^2$ üzerindeki bir temsili için $\rho(e_1) = e_1 \otimes x^2$ ve $\rho(e_2) = e_2 \otimes x^{-3}$'tür. Bu temsil sadık mıdır? $e_2$'yi atarsak ne olur?
2. Bütün temsili belirleyen nokta hangi cebirdedir?
:::
