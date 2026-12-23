---
title: Süreklilik hipotezi
source: content/F3-set-theory/08-cofinality-konig/05-cof-continuum.md
source_hash: "1094d160"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, süreklilik hipotezini sözcüklerle ifade etmişti (@rem:card-continuum-hypothesis). Alef sayılarıyla hem onu hem de genel biçimini birer eşitlik olarak yazarız.

::: definition def:cof-ch (Süreklilik hipotezi)
$2^{\aleph_0} = \aleph_1$ önermesine **süreklilik hipotezi** (continuum hypothesis) denir ve $\mathsf{CH}$ ile gösterilir.
:::

::: lean def:cof-ch
:::

::: definition def:cof-gch (Genelleştirilmiş süreklilik hipotezi)
Her sonsuz $\kappa$ kardinali için $2^\kappa = \kappa^+$ olduğunu söyleyen önermeye **genelleştirilmiş süreklilik hipotezi** (generalized continuum hypothesis) denir ve $\mathsf{GCH}$ ile gösterilir. Buna denk olarak, her $\alpha$ ordinali için $2^{\aleph_\alpha} = \aleph_{\alpha + 1}$ olur.
:::

::: lean def:cof-gch
:::

@prop:crd-continuum gereğince $2^{\aleph_0}$, $\mathbb{R}$'nin kardinalidir. Bir gerçek sayı kümesinin büyüklüğü en çok $2^{\aleph_0}$ olur. Bu yüzden $\mathsf{CH}$ altında her gerçek sayı kümesi ya sayılabilirdir ya da büyüklüğü $\aleph_1 = |\mathbb{R}|$ olur.

## ZFC'nin ispatladıkları

$\kappa$ ve $\lambda$ sonsuz kardinaller olsun. ZFC, $\kappa \mapsto 2^\kappa$ fonksiyonu hakkında üç olguyu ispatlar:

1. $\kappa < 2^\kappa$, Cantor teoremi gereğince (@prop:cof-cantor-special);
2. $\kappa \le \lambda$ ise $2^\kappa \le 2^\lambda$;
3. $\operatorname{cf} 2^\kappa > \kappa$, @cor:cof-cof-power gereğince.

$\kappa$ tekil olduğunda ZFC, $2^\kappa$ hakkında daha fazlasını ispatlar ve biz bu durumu ele almıyoruz. Gödel, ZFC tutarlıysa ZFC'nin $\mathsf{CH}$'yi çürütmediğini gösterdi [@godel1938]. Cohen, zorlama yöntemiyle ZFC'nin $\mathsf{CH}$'yi ispatlamadığını gösterdi [@cohen1963]. F9 bu tür modelleri zorlama yöntemiyle kurar. Düzenli kardinaller için Easton, olgu 2 ve 3'ün ZFC'nin ispatladığı her şey olduğunu gösterdi.

::: remark rem:cof-easton (Easton teoremi)
$F$, düzenli kardinallerden kardinallere giden ve bir formülle verilen bir fonksiyon olsun. İki özelliği olsun: $\kappa \le \lambda$ ise $F(\kappa) \le F(\lambda)$ ve $\operatorname{cf} F(\kappa) > \kappa$. ZFC tutarlıysa ZFC'nin, $2^\kappa = F(\kappa)$ eşitliğini her düzenli $\kappa$ için birden sağlayan bir modeli vardır. Easton bunu zorlama yöntemiyle ispatladı [@easton1970]. Teoremi yalnızca ifade ediyoruz, ispatlamıyoruz.
:::

$\kappa = \aleph_0$ için Easton teoremi, $2^{\aleph_0}$'ın kofinalitesi sayılamaz olan herhangi bir kardinal olabileceğini söyler. Yani $\aleph_1$, $\aleph_2$, $\aleph_{\omega + 1}$ ya da $\aleph_{\omega_1}$ olabilir, ama $\aleph_\omega$ olamaz. @fig:cof-continuum-options içindeki resim ZFC'nin izin verdiği alefleri, @fig:cof-easton içindeki resim ise Easton'ın koşullarını sağlayan bir fonksiyonu gösteriyor.

::: figure fig:cof-continuum-options {fig=f3-cof-continuum-options width=0.9}
ZFC'nin $2^{\aleph_0}$ için izin verdiği değerler. $\aleph_\omega$ ve $\aleph_{\omega \cdot 2}$ gibi kofinalitesi $\omega$ olan alefler @cor:cof-cof-power gereğince elenir ve üzerleri çizilidir. $\aleph_1$'den itibaren diğer her alef, ZFC'nin bir modelinde $2^{\aleph_0}$'ın değeridir.
:::

::: figure fig:cof-easton {fig=f3-cof-easton width=0.55}
Düzenli $\aleph_0, \dots, \aleph_4$ kardinalleri üzerinde Easton'ın koşullarını sağlayan bir fonksiyon: $2^{\aleph_0} = 2^{\aleph_1} = \aleph_2$, $2^{\aleph_2} = 2^{\aleph_3} = \aleph_5$ ve $2^{\aleph_4} = \aleph_7$. Değerler hiçbir zaman azalmaz ve her biri $\kappa$'nın üstünde bir ardıl aleftir, bu yüzden kofinalitesi $\kappa$'nın üstündedir. Kesikli çizgi, en küçük değer olan $\kappa^+$'dır.
:::

::: check chk:cof-continuum
1. $\mathsf{GCH}$, $\mathsf{CH}$'yi gerektirir mi?
2. Bunlardan hangileri Easton'ın koşullarını sağlar: her $n$ için $F(\aleph_n) = \aleph_{n + 2}$; $F(\aleph_0) = \aleph_5$ ve $F(\aleph_1) = \aleph_3$?
3. $\mathsf{GCH}$ altında $2^{\aleph_\omega}$ kaçtır?
:::
