---
title: Genelleştirilmiş süreklilik hipotezi altında kuvvetler
source: content/F3-set-theory/08-cofinality-konig/06-cof-gch.md
source_hash: "8e695b9d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathsf{GCH}$ altında, sonsuz kardinallerin her $\kappa^\lambda$ kuvvetinin bir değeri vardır ve bu değeri $\kappa$'nın kofinalitesi belirler. Önce, daha küçük kardinallerin kuvvetlerinin ulaşamadığı kardinallere ad verelim.

::: definition def:cof-strong-limit (Güçlü limit kardinal)
$\kappa$ sonsuz bir kardinal olsun. $\lambda < \kappa$ olan her $\lambda$ kardinali için $2^\lambda < \kappa$ ise $\kappa$'ya **güçlü limit kardinal** (strong limit cardinal) denir.
:::

::: lean def:cof-strong-limit
:::

$\aleph_0$ kardinali bir güçlü limittir, çünkü her $n$ için $2^n$ sonludur. $\beth_\omega$ bet sayısı da bir güçlü limittir (@def:crd-beth). Her $\lambda < \beth_\omega$ kardinali bir $\beth_n$'nin altındadır ve bu durumda $2^\lambda \le 2^{\beth_n} = \beth_{n + 1} < \beth_\omega$ olur. Bir güçlü limit, bir limit kardinaldir, çünkü $2^\lambda \ge \lambda^+$. $\mathsf{GCH}$ altında $2^\lambda = \lambda^+$ olduğundan her limit kardinal bir güçlü limittir.

::: proposition prop:cof-gch-powers (GCH altında kuvvetler)
$\mathsf{GCH}$'yi varsayın. $\kappa$ ve $\lambda$ sonsuz kardinaller olsun.

1. $\kappa \le \lambda$ ise $\kappa^\lambda = \lambda^+$.
2. $\operatorname{cf} \kappa \le \lambda < \kappa$ ise $\kappa^\lambda = \kappa^+$.
3. $\lambda < \operatorname{cf} \kappa$ ise $\kappa^\lambda = \kappa$.
:::

::: proof
1. $2^\lambda \le \kappa^\lambda \le (2^\kappa)^\lambda = 2^{\kappa \cdot \lambda} = 2^\lambda$ ve $2^\lambda = \lambda^+$.
2. @thm:cof-power-cof ve madde 1 gereğince $\kappa < \kappa^{\operatorname{cf} \kappa} \le \kappa^\lambda \le \kappa^\kappa = \kappa^+$.
3. Burada $\lambda < \kappa$. $f : \lambda \to \kappa$ biçimindeki her fonksiyonun görüntü kümesinin büyüklüğü en çok $\lambda < \operatorname{cf} \kappa$ kadardır. @lem:cof-bounded gereğince görüntü kümesi bir $\alpha < \kappa$ içinde kalır. Demek ki $\lambda$'dan $\kappa$'ya giden fonksiyonların kümesi, $\alpha < \kappa$ üzerinden, $\lambda$'dan $\alpha$'ya giden fonksiyon kümelerinin birleşimidir. $\alpha < \kappa$ için $\mu = \max(|\alpha|, \lambda)$ olsun. Bu, $\kappa$'nın altında sonsuz bir kardinaldir. O zaman $|\alpha|^\lambda \le \mu^\mu = 2^\mu = \mu^+ \le \kappa$. Birleşim sınırı $\kappa^\lambda \le \kappa \cdot \kappa = \kappa$ verir ve $\kappa \le \kappa^\lambda$ olur.
:::

::: lean prop:cof-gch-powers
:::

@fig:cof-gch-table beş kardinal için kuvvetleri gösteriyor. Yalnızca tekil $\aleph_\omega$ kardinalinin, madde 2'nin uygulandığı bir satırı vardır.

::: figure fig:cof-gch-table {fig=f3-cof-gch-table width=0.7}
$\mathsf{GCH}$ altında $\kappa^\lambda$ kuvvetleri; $\kappa$ satırlarda, $\lambda$ sütunlarda. Köşegende ve köşegenin üstünde $\kappa^\lambda = \lambda^+$. Köşegenin altında, $\aleph_\omega$ satırındaki gölgeli hücreler dışında $\kappa^\lambda = \kappa$; bu hücrelerde $\operatorname{cf} \aleph_\omega \le \lambda$ ve $\kappa^\lambda = \aleph_{\omega + 1}$ olur.
:::

$\mathsf{GCH}$ olmadan da ardıl aleflerin kuvvetleri daha küçük kuvvetlere indirgenir. Bu, Hausdorff formülüdür.

::: theorem thm:cof-hausdorff (Hausdorff formülü)
Her $\alpha$ ve $\beta$ ordinali için
$$\aleph_{\alpha + 1}^{\aleph_\beta} = \aleph_{\alpha + 1} \cdot \aleph_\alpha^{\aleph_\beta}.$$
:::

::: proof
Sağ taraf en çok sol taraf kadardır, çünkü iki çarpan da en çok $\aleph_{\alpha + 1}^{\aleph_\beta}$ kadardır ve sonsuz kardinallerin çarpımı bunların maksimumudur (@prop:crd-max). Karşıt yön için iki durum vardır.

$\beta \ge \alpha + 1$ ise $2 \le \aleph_\alpha < \aleph_{\alpha + 1} \le 2^{\aleph_\beta}$. Böylece $\aleph_{\alpha + 1}^{\aleph_\beta} \le (2^{\aleph_\beta})^{\aleph_\beta} = 2^{\aleph_\beta} \le \aleph_\alpha^{\aleph_\beta}$.

$\beta \le \alpha$ ise @thm:cof-successor-regular gereğince $\aleph_\beta < \aleph_{\alpha + 1} = \operatorname{cf} \aleph_{\alpha + 1}$. @prop:cof-gch-powers önermesinin madde 3'ündeki gibi, $\omega_\beta$'dan $\omega_{\alpha + 1}$'e giden her fonksiyonun görüntü kümesi bir $\gamma < \omega_{\alpha + 1}$ içindedir ve $|\gamma| \le \aleph_\alpha$. Birleşim sınırı $\aleph_{\alpha + 1}^{\aleph_\beta} \le \aleph_{\alpha + 1} \cdot \aleph_\alpha^{\aleph_\beta}$ verir.
:::

::: lean thm:cof-hausdorff
:::

Örneğin $\aleph_1^{\aleph_0} = \aleph_1 \cdot \aleph_0^{\aleph_0} = \aleph_1 \cdot 2^{\aleph_0} = 2^{\aleph_0}$. Tümevarımla, her $n < \omega$ için $\aleph_n^{\aleph_0} = \aleph_n \cdot 2^{\aleph_0}$ olur (@exr:cof-hausdorff-powers).

::: check chk:cof-gch
1. $\mathsf{GCH}$ altında $\aleph_\omega^{\aleph_0}$, $\aleph_\omega^{\aleph_\omega}$, $\aleph_1^{\aleph_0}$ ve $\aleph_{\omega_1}^{\aleph_0}$ değerlerini bulun.
2. $\aleph_1$ bir güçlü limit kardinal midir?
3. Hausdorff formülünü kullanarak $\aleph_2^{\aleph_0} = \aleph_2 \cdot 2^{\aleph_0}$ olduğunu gösterin.
:::
