---
title: "Kesitler ve direkt görüntüler"
source: content/A10-homological-algebra/13-total-derived-functors/06-tdrf-sheaves.md
source_hash: "702319c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek bir izomorfizma olarak Leray

Buradaki bütün demetler değişmeli grup demetleridir. $f\colon X \to Y$ sürekli bir dönüşüm olsun. $\Gamma(X, -)$ ve $f_\ast$ funktörleri soldan tamdır ve $X$ üzerindeki demetler yeterince injektif nesneye sahiptir (@thm:resl-sheaves). Dolayısıyla şu türetilmiş funktörler vardır:
$$ \mathbf{R}\Gamma(X, -)\colon \mathsf{D}^+(\mathsf{Sh}(X)) \to \mathsf{D}^+(\mathsf{Ab}), \qquad \mathbf{R}f_\ast\colon \mathsf{D}^+(\mathsf{Sh}(X)) \to \mathsf{D}^+(\mathsf{Sh}(Y)) , $$ {#eq:tdrf-sheaf-functors}
bunların bir $\mathcal{F}$ demetindeki kohomolojisi $H^i(X, \mathcal{F})$ ve $R^if_\ast\mathcal{F}$'dir. $Y$ bir nokta ise bunlar aynı funktördür.

::: corollary cor:tdrf-leray (Bir bileşkenin direkt görüntüleri) {lean="none: the statement uses the derived direct image of sheaves, which Mathlib does not have"}
Sürekli $f\colon X \to Y$ ve $g\colon Y \to Z$ dönüşümleri için doğal bir $\mathbf{R}(gf)_\ast \cong \mathbf{R}g_\ast \circ \mathbf{R}f_\ast$ izomorfizması vardır. Özel olarak
$$ \mathbf{R}\Gamma(Y, \mathbf{R}f_\ast\mathcal{F}) \cong \mathbf{R}\Gamma(X, \mathcal{F}) . $$ {#eq:tdrf-leray}
:::

::: proof
$f_\ast$ funktörünün sol eşleniği $f^{-1}$'dir (@thm:shv-image-adjunction). Bu funktör iki yandan tamdır, çünkü sapları verilen demetin saplarıdır. Dolayısıyla $f_\ast$ injektif demetleri injektif demetlere gönderir (@prop:resl-adjoint). Şimdi injektif demetlerin alttan sınırlı komplekslerine @thm:tdrf-composite teoremini uygulayın.
:::

@thm:tdrf-spectral ile bu, @thm:grss-leray teoreminin Leray spektral dizisini yeniden verir: $2$. sayfa ve limit aynıdır.

::: proposition prop:tdrf-inverse-image (Ters görüntü ve türetilmiş direkt görüntü) {lean="none: the statement uses the derived direct image of sheaves, which Mathlib does not have"}
$\mathsf{D}(\mathsf{Sh}(Y))$'deki $\mathcal{G}$ ve $\mathsf{D}^+(\mathsf{Sh}(X))$'teki $\mathcal{F}$ için şu doğal izomorfizma vardır:
$$ \operatorname{Hom}_{\mathsf{D}(\mathsf{Sh}(X))}(f^{-1}\mathcal{G}, \mathcal{F}) \cong \operatorname{Hom}_{\mathsf{D}(\mathsf{Sh}(Y))}(\mathcal{G}, \mathbf{R}f_\ast\mathcal{F}) . $$ {#eq:tdrf-inverse-image}
:::

::: proof
$\mathcal{F}$ yerine injektif demetlerin alttan sınırlı bir $\mathcal{I}$ kompleksini koyun. Her derecedeki eşleniklik $\operatorname{Hom}_{\mathsf{K}}(f^{-1}\mathcal{G}, \mathcal{I}) \cong \operatorname{Hom}_{\mathsf{K}}(\mathcal{G}, f_\ast\mathcal{I})$ verir. $\mathcal{I}$ ve $f_\ast\mathcal{I}$'nın ikisi de injektif nesnelerin alttan sınırlı kompleksleridir. Dolayısıyla @thm:dcat-injectives gereğince bunlar türetilmiş kategorilerdeki morfizma gruplarıdır.
:::

Demetlerin yeterince projektif nesnesi yoktur (@prop:resl-no-projectives), dolayısıyla @prop:tdrf-adjoint-pair burada uygulanmaz. Gerekli de değildir, çünkü $f^{-1}$ iki yandan tamdır.

## Çember ve iki katlı örtüsü

::: example ex:tdrf-circle-point (Bir nokta üzerindeki çember)
$f$, $S^1$'den bir noktaya giden dönüşüm olsun. $\mathbf{R}f_\ast\mathbb{Z} = \mathbf{R}\Gamma(S^1, \mathbb{Z})$ kompleksinin kohomolojisi $0$ ve $1$ derecelerinde $\mathbb{Z}$'dir (@prop:drvf-circle). @thm:dcat-hereditary gereğince
$$ \mathbf{R}f_\ast\mathbb{Z} \cong \mathbb{Z} \oplus \mathbb{Z}[-1] . $$
Dolayısıyla bu uzay için kompleks, kohomoloji gruplarından fazlasını bilmez.
:::

::: example ex:tdrf-double-cover (İki katlı örtü)
$p\colon S^1 \to S^1$, mutlak değeri $1$ olan karmaşık sayılar üzerinde $z \mapsto z^2$ olsun. Kısa bir $V$ yayının ters görüntüsü iki yaydır ve bunların her biri $V$'ye homeomorf olarak gönderilir. Dolayısıyla $i > 0$ olmak üzere $H^i(p^{-1}(V), \mathcal{F})$'deki bir sınıf daha küçük yaylar üzerinde $0$ olur (@prop:drvf-locally-zero). @thm:grss-leray gereğince $i > 0$ için $R^ip_\ast\mathcal{F} = 0$'dır ve
$$ \mathbf{R}p_\ast\mathcal{F} = p_\ast\mathcal{F}, \qquad H^i(S^1, p_\ast\mathcal{F}) \cong H^i(S^1, \mathcal{F}) . $$ {#eq:tdrf-double-cover}
$p_\ast\mathbb{Z}$ demeti her kısa yay üzerinde $\mathbb{Z}^2$'dir ve çemberin çevresinde bir tur, iki toplam teriminin yerini birbiriyle değiştirir. Sabit fonksiyonlar bir $\mathbb{Z}$ alt demeti verir. $\mathbb{Z}_-$ bölüm demeti, $(a, b) \mapsto a - b$ ile, kısa yaylar üzerinde $\mathbb{Z}$'dir ve bir tur işareti değiştirir:
$$ 0 \to \mathbb{Z} \to p_\ast\mathbb{Z} \to \mathbb{Z}_- \to 0 . $$ {#eq:tdrf-cover-sequence}

Çemberi, iki noktada kesişen iki kapalı yayla örtün. Yaylar üzerinde $\mathbb{Z}_-$ sabittir ve yüksek kohomolojisi yoktur. @prop:drvf-mayer-vietoris-closed gereğince kohomolojisi, determinantı $2$ olan $\mathbb{Z}^2 \to \mathbb{Z}^2$, $(a, b) \mapsto (a - b, a + b)$'ninkidir. Dolayısıyla $H^0(S^1, \mathbb{Z}_-) = 0$ ve $H^1(S^1, \mathbb{Z}_-) = \mathbb{Z}/2$'dir. @eq:tdrf-cover-sequence dizisinin uzun tam dizisi şöyle biter:
$$ 0 \to H^1(S^1, \mathbb{Z}) \xrightarrow{\ p^\ast\ } H^1(S^1, \mathbb{Z}) \to \mathbb{Z}/2 \to 0 . $$
Dolayısıyla $p^\ast$, $2$ ya da $-2$ ile çarpmadır; çünkü dönüşüm çemberin çevresini iki kez dolanır.
:::

::: check chk:tdrf-sheaves
1. $i\colon Z \to X$ kapalı bir alt kümenin içermesi olsun. $\mathbf{R}i_\ast$'yi bulun ve onun için @eq:tdrf-leray izomorfizmasını okuyun.
2. @eq:tdrf-cover-sequence parçalanır mı? $H^0$'a ve $H^1$'e bakın.
3. @eq:tdrf-inverse-image içinde $\mathcal{G} = \mathbb{Z}[-n]$ alın. Hangi izomorfizmayı elde edersiniz?
:::
