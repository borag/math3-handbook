---
title: "Dönüşümler ve taban değişimi"
source: content/G13-schemes/07-proj/04-prj-functorial.md
source_hash: "2441eb0f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Dereceli halkaların homomorfizmaları

İki değişkenli, aynı dereceden üç $F_0, F_1, F_2$ formu, hepsinin birden $0$ olmadığı yerde, doğrudan düzleme bir $(s : t) \mapsto (F_0 : F_1 : F_2)$ dönüşümü tanımlar. Halkalar cinsinden bu, dereceleri bir sabitle çarpan bir $x_i \mapsto F_i$ homomorfizmasıdır.

::: proposition prop:prj-maps (Homomorfizmalardan morfizmalar) {lean="none: Mathlib has the morphism only for elements of degree one, and not the uniqueness"}
$\varphi : S_\bullet \to T_\bullet$ halkaların bir homomorfizması ve $d \ge 1$, bütün $n$'ler için $\varphi(S_n) \subseteq T_{dn}$ olacak biçimde olsun. $U$, $\varphi(S_+) \not\subseteq \mathfrak{q}$ olan $\mathfrak{q} \in \operatorname{Proj} T_\bullet$'lerin kümesi olsun.

1. $U$ açıktır ve şu özelliği taşıyan yalnız bir $\psi : U \to \operatorname{Proj} S_\bullet$ morfizması vardır. Pozitif dereceli bütün homojen $f \in S_\bullet$'ler için $\psi^{-1}(D_+(f)) = D_+(\varphi(f))$'dir ve bu küme üzerinde $\psi$, $S_{(f)} \to T_{(\varphi(f))}$, $a/f^m \mapsto \varphi(a)/\varphi(f)^m$ ile verilir.
2. $d = 1$ ve $\varphi$ örten ise $U = \operatorname{Proj} T_\bullet$'dir ve $\psi$, görüntüsü $V_+(\ker\varphi)$ olan bir kapalı daldırmadır.
:::

::: proof
1. $U$ kümesi $D_+(\varphi(f))$'lerin birleşimidir. Verilen homomorfizmalar, kesirlerin $S_{(f)} \to S_{(fg)}$ dönüşümleriyle değişmelidir. Demek ki $D_+(\varphi(f)) \cap D_+(\varphi(g))$ üzerinde $f$ ve $g$ için morfizmalar uyuşur ve yapışırlar (@prop:lrs-glue-morphisms). Noktalar üzerinde $\psi$, $\mathfrak{q} \mapsto \varphi^{-1}(\mathfrak{q})$'dur ve bu, $D_+(f)$'nin ters görüntüsünü verir.
2. Burada $\varphi(S_+) = T_+$'dır ve dereceli halka olarak $T_\bullet = S_\bullet/\ker\varphi$'dir. Gerisi @eq:prj-ideal-pieces denklemidir.
:::

::: example ex:prj-projection (Doğrusal izdüşüm)
$0 \le r < n$ için $A[x_0, \dots, x_r] \to A[x_0, \dots, x_n]$ kapsaması şu morfizmayı verir:
$$ \mathbb{P}^n_A \setminus V_+(x_0, \dots, x_r) \to \mathbb{P}^r_A , \qquad (a_0 : \dots : a_n) \mapsto (a_0 : \dots : a_r) . $$ {#eq:prj-projection}
$V_+(x_0, \dots, x_r)$ kapalı alt şeması izdüşümün *merkezidir*. $A$ üzerinde $n - r - 1$ boyutlu bir projektif uzaydır. $r = 0$ için hedef $\operatorname{Spec} A$'dır ve morfizma genişler. $r \ge 1$ ve $A \ne 0$ için $\mathbb{P}^n_A$'nın tamamına bir genişleme yoktur. Gerçekten, $A$'nın bir $\kappa$ kalan sınıfı cismi üzerinde çalışın ve merkezin, koordinatları $\kappa$'da olan bir noktasını sabit tutun. İzdüşüm, bu noktadan geçen ve merkezde olmayan her doğru üzerinde sabittir ve bu doğruların hepsinin değeri aynı değildir. Merkez yalnız bir nokta ise farklı doğruların değerleri farklıdır.
:::

$U$ kümesi, bir morfizmanın var olduğu kümeden küçük olabilir. $k[x, y]$ üzerinde $x \mapsto x^2$ ve $y \mapsto xy$ için $U = D_+(x)$'tir, ama $(x^2 : xy) = (x : y)$ morfizması orada birim dönüşümdür ve $\mathbb{P}^1_k$'ye genişler.

## Taban değişimi

Bir $A \to S_0$ halka homomorfizması $S_\bullet$'yi bir dereceli $A$-cebiri yapar. O zaman her $S_n$ bir $A$-modülüdür. $S_0$ halkası $A$'dan farklı olabilir.

::: proposition prop:prj-base-change (Proj taban değişimiyle değişmelidir) {lean="none: the proof is long and is left to a later pass"}
$S_\bullet$ bir dereceli $A$-cebiri ve $A \to B$ halkaların bir homomorfizması olsun. $S_\bullet \otimes_A B$'ye, $n$ derecesinde $S_n \otimes_A B$ parçasını verin. O zaman
$$ \operatorname{Proj}(S_\bullet \otimes_A B) \cong \operatorname{Proj} S_\bullet \times_{\operatorname{Spec} A} \operatorname{Spec} B , $$ {#eq:prj-base-change}
ve pozitif dereceli her homojen $f$ için $D_+(f \otimes 1)$, $D_+(f)$'nin ters görüntüsüdür.
:::

::: proof
$T_\bullet = S_\bullet \otimes_A B$ olsun. $T_{f \otimes 1} = S_f \otimes_A B$'dir. Tensör çarpımı direkt toplamları korur, dolayısıyla derecesi $0$ olan parça şudur:
$$ T_{(f \otimes 1)} = S_{(f)} \otimes_A B . $$ {#eq:prj-base-change-pieces}
$S_+$'nın homojen elemanlarının görüntüleri $T_+$ idealini üretir. Demek ki $D_+(f \otimes 1)$ kümeleri $\operatorname{Proj} T_\bullet$'yi örter. Lif çarpımı, $S_{(f)} \otimes_A B$ halkalarının spektrumları (@lem:fpr-affine) olan $D_+(f) \times_{\operatorname{Spec} A} \operatorname{Spec} B$ açık kümeleriyle örtülür (@lem:fpr-open). @eq:prj-base-change-pieces izomorfizmaları kesirlere uyar, dolayısıyla yapışırlar.
:::

Özel olarak $\operatorname{Proj} S_\bullet$'nin $\operatorname{Spec} A$'nın bir $\mathfrak{p}$ noktası üzerindeki lifi $\operatorname{Proj}(S_\bullet \otimes_A \kappa(\mathfrak{p}))$'dir. Katsayıları tam sayı olan denklemler için katsayıları $p$ modülünde indirgeriz.

::: example ex:prj-conic (Tam sayılar üzerinde bir konik)
$C = \operatorname{Proj} \mathbb{Z}[x, y, z]/(x^2 + y^2 - z^2)$ olsun. $2$'den farklı bir $p$ asalı üzerindeki lifi, $\mathbb{F}_p$ üzerindeki $x^2 + y^2 = z^2$ koniğidir. $u = z - x$, $v = y$, $w = z + x$ yerine koymasının determinantı, $p$ modülünde tersinir olan $\pm 2$'dir ve $uw = v^2$'yi verir. Demek ki bu lif, $w$ olmadan @eq:prj-weighted gereğince, $\mathbb{P}^1_{\mathbb{F}_p}$'ye izomorftur ve $\mathbb{F}_p$ üzerinde $p + 1$ noktası vardır. $2$ üzerinde şu geçerlidir:
$$ x^2 + y^2 - z^2 = (x + y + z)^2 \quad \text{şu halkada: } \mathbb{F}_2[x, y, z] . $$ {#eq:prj-double-line}
Bu lif çift katlı bir doğrudur. Küme olarak $\mathbb{F}_2$ üzerinde $3$ noktası olan bir doğrudur ve her parçanın sıfırdan farklı nilpotent fonksiyonları vardır (@fig:prj-conic-over-z).
:::

::: figure fig:prj-conic-over-z {fig=g13-prj-conic-over-z width=0.95}
$\operatorname{Spec}\mathbb{Z}$ üzerinde $x^2 + y^2 = z^2$ koniği. $3$, $5$ ve $7$ üzerinde lif pürüzsüz bir koniktir. $2$ üzerinde, iki çizgiyle çizilmiş çift katlı bir doğrudur. Sayılar $\mathbb{F}_p$ üzerindeki noktaları sayar.
:::

Afin olmayan bir $S$ şeması için burada $S$ üzerinde bir Proj tanımlamıyoruz. Girdi, $S$'nin afin açık kümeleri üzerinde dereceli cebirlerin bir ailesi olurdu ve bunun dili Bölüm 8'de gelir. $S$ üzerindeki projektif uzaya @eq:fpr-spaces ile zaten sahibiz.

::: check chk:prj-functorial
1. $x_0 \mapsto s^2$, $x_1 \mapsto st$, $x_2 \mapsto t^2$ olan $k[x_0, x_1, x_2] \to k[s, t]$'ye hangi morfizma aittir? $U$ ve görüntü nedir?
2. $\operatorname{Proj}\mathbb{Z}[x, y]/(x^2 - 5y^2)$'nin $2$, $3$, $5$ ve $11$ üzerindeki liflerini betimleyin.
3. $S_\bullet = \mathbb{Z}[x, y]/(2x, 2y)$ olsun. $\operatorname{Proj} S_\bullet \to \operatorname{Spec}\mathbb{Z}$'nin bütün liflerini bulun. $S_0$ nedir?
4. $\mathbb{P}^2_k$'nin $(0 : 0 : 1)$ noktasından izdüşümü neden bu noktaya genişlemez?
:::
