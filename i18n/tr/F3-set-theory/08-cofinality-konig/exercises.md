---
title: Alıştırmalar
source: content/F3-set-theory/08-cofinality-konig/exercises.md
source_hash: "b109dfe6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cof-small-ordinals {level=1}
Her ordinalin kofinalitesini bulun: $0$, $7$, $\omega + 3$, $\omega \cdot 2$, $\omega^2$, $\omega^\omega + \omega$, $\omega_1 + \omega$ ve $\omega_1 \cdot 2$.
:::

::: exercise exr:cof-which-regular {level=1}
Bu kardinallerden hangilerinin düzenli olduğunu söyleyin ve her birinin kofinalitesini verin: $\aleph_0$, $\aleph_5$, $\aleph_\omega$, $\aleph_{\omega + 1}$, $\aleph_{\omega \cdot 2}$, $\aleph_{\omega_1}$ ve $\aleph_{\omega_1 + 1}$.
:::

::: exercise exr:cof-cofinal-subsets {level=1}
$\omega + \omega$ ordinalinin şu alt kümelerinden hangileri kofinaldir: $\{\omega\}$, çift sayılar kümesi, $\{\omega + n^2 : n < \omega\}$, $\{\omega + 1\}$ ve $(\omega + \omega) \setminus \omega$?
:::

::: exercise exr:cof-finite-sums {level=1}
1. $\kappa = (1, 2, 3)$ ve $\lambda = (2, 3, 4)$ için, ayrıca $\kappa = (0, 0, 0)$ ve $\lambda = (1, 1, 1)$ için $\sum_i \kappa_i$ ve $\prod_i \lambda_i$ değerlerini hesaplayın.
2. $\kappa = \lambda = (2, 2)$ için $\sum_i \kappa_i$ ile $\prod_i \lambda_i$ değerlerini karşılaştırın.
3. $n < \omega$ olmak üzere $\kappa_n = \lambda_n = 1$ için $\sum_n \kappa_n$ ile $\prod_n \lambda_n$ değerlerini karşılaştırın. König teoreminin hangi hipotezi madde 2 ve 3'te sağlanmaz?
:::

::: exercise exr:cof-cof-cof {level=2}
@prop:cof-cof-cof önermesinin madde 2'sini ispatlayın: $\operatorname{cf} \operatorname{cf} \alpha = \operatorname{cf} \alpha$. $\operatorname{cf} \alpha$'dan $\alpha$'ya giden kesin artan bir kofinal dönüşümü, $\operatorname{cf} \operatorname{cf} \alpha$'dan $\operatorname{cf} \alpha$'ya giden böyle bir dönüşümle bileştirin.
:::

::: exercise exr:cof-aleph-indices {level=2}
$\operatorname{cf} \omega_{\omega + \omega}$, $\operatorname{cf} \omega_{\omega_1}$, $\operatorname{cf} \omega_{\omega_\omega}$ ve $\operatorname{cf} \omega_{\omega_1 + 1}$ değerlerini bulun.
:::

::: exercise exr:cof-konig-finite {level=2}
König teoremini doğal sayıların sonlu aileleri için indis sayısı üzerinde tümevarımla ispatlayın: $i < n$ için $\kappa_i < \lambda_i$ ise $\sum_{i < n} \kappa_i < \prod_{i < n} \lambda_i$.
:::

::: exercise exr:cof-omega1-omega {level=2}
$\operatorname{cf} (\omega_1 \cdot \omega)$ ve $\operatorname{cf} (\omega \cdot \omega_1)$ değerlerini bulun. Önce her çarpımı bir supremum olarak yazın.
:::

::: exercise exr:cof-compute {level=2 compute=true}
1. @alg:cof-ordinal algoritmasındaki `Cof` ve `Seq` işlemlerini kullanarak $\omega^2 \cdot 3$, $\omega^3 + \omega$, $\omega^5$ ve $\omega^\omega$ için kofinaliteyi ve $\alpha[0], \dots, \alpha[3]$ terimlerini bulun.
2. $0 < \alpha < \omega^\omega$ olan bir ordinalin kofinalitesinin ancak ve ancak normal biçiminin son teriminin üssü pozitifse $\omega$ olduğunu ispatlayın.
:::

::: exercise exr:cof-strong-limits {level=2}
1. $\aleph_1$ sayısının bir güçlü limit kardinal olmadığını gösterin.
2. $\beth_\omega$ sayısının tekil bir güçlü limit kardinal olduğunu gösterin.
3. $\mathsf{GCH}$ altında $\aleph_\omega$ sayısının bir güçlü limit kardinal olduğunu gösterin.
:::

::: exercise exr:cof-successor-countable {level=3}
$\aleph_1$ sayısının, seçim aksiyomu yerine sayılabilir seçimle düzenli olduğunu ispatlayın. @prop:cho-countable-union önermesini kullanın ve ispatın sonsuz sayıda seçimi nerede yaptığını söyleyin.
:::

::: exercise exr:cof-aleph-omega-power {level=3}
1. $\sum_{n < \omega} \aleph_n = \aleph_\omega$ olduğunu gösterin.
2. König teoremini $\kappa_n = \aleph_n < \lambda_n = \aleph_{n + 1}$ için uygulayın ve $\aleph_\omega < \aleph_\omega^{\aleph_0}$ olduğunu çıkarın.
3. Bu ispatı @thm:cof-power-cof teoreminin ispatıyla karşılaştırın.
:::

::: exercise exr:cof-continuum-values {level=3}
$2^{\aleph_0} \ne \aleph_{\omega + \omega}$ olduğunu ispatlayın. Sonra bu bölümün sonuçlarının $2^{\aleph_0} \ne \aleph_\alpha$ olduğunu ispatladığı her $\alpha$ ordinalini bulun.
:::

::: exercise exr:cof-hausdorff-powers {level=3}
1. @thm:cof-hausdorff teoremini kullanarak her $n < \omega$ için $\aleph_n^{\aleph_0} = \aleph_n \cdot 2^{\aleph_0}$ olduğunu ispatlayın.
2. $\aleph_n \le 2^{\aleph_0}$ ise $\aleph_n^{\aleph_0} = 2^{\aleph_0}$ olduğunu çıkarın.
3. $\mathsf{GCH}$ altında madde 1'i @prop:cof-gch-powers önermesiyle kontrol edin.
:::

::: exercise exr:cof-two-to-aleph-omega {level=3}
$\operatorname{cf} 2^{\aleph_\omega} > \aleph_\omega$ olduğunu ispatlayın. $2^{\aleph_\omega} \ne \aleph_{\omega \cdot 2}$ ve $2^{\aleph_\omega} \ne \aleph_{\omega_1}$ olduğunu çıkarın.
:::

::: exercise exr:cof-konig-paper {level=4 source=konig1905}
1904 kongresinde König, @thm:cof-konig teoreminin daha zayıf bir biçimini ifade etti: $\kappa_0 < \kappa_1 < \kappa_2 < \dots$ sıfırdan farklı kardinaller ise $\sum_n \kappa_n < \prod_n \kappa_n$. Bu biçimi @thm:cof-konig teoreminden çıkarın ve ispatın $\kappa_0 \ne 0$ koşuluna nerede ihtiyaç duyduğunu söyleyin. Bunu kullanarak $\aleph_\omega < \aleph_\omega^{\aleph_0}$ olduğunu ispatlayın. Sonra König'in 1905 tarihli makalesini okuyun ve onun argümanını @thm:cof-konig teoreminin ispatıyla karşılaştırın.
:::

::: exercise exr:cof-hausdorff-paper {level=4 source=hausdorff1908}
Hausdorff yalnızca ordinallerin değil, doğrusal sıralamaların da kofinalitesini inceledi. Bir $L$ doğrusal sıralaması için $\operatorname{cf} L$, $L$'nin iyi sıralı kofinal alt kümelerinin sıra tiplerinin en küçüğü olsun.

1. Seçim aksiyomunu kullanarak her doğrusal sıralamanın iyi sıralı bir kofinal alt kümesi olduğunu ispatlayın.
2. $\operatorname{cf} L$ değerinin $0$, $1$ ya da düzenli bir kardinal olduğunu ispatlayın.
3. $\operatorname{cf} \mathbb{Q}$, $\operatorname{cf} \mathbb{R}$ ve $\mathbb{Q}$ sıralamasının ardına $\omega_1$ gelen sıralamanın kofinalitesini bulun.
:::

::: exercise exr:cof-easton-paper {level=4 source=easton1970}
1. ZFC içinde $\kappa \mapsto 2^\kappa$ fonksiyonunun @rem:cof-easton açıklamasındaki iki koşulu sağladığını ispatlayın.
2. $2^{\aleph_0}$ ve $2^{\aleph_1}$ için şu seçimlerden hangileri iki koşulu da sağlar: $(\aleph_2, \aleph_2)$; $(\aleph_3, \aleph_2)$; $(\aleph_{\omega_1}, \aleph_{\omega_1})$; $(\aleph_{\omega_1}, \aleph_{\omega_1 + 1})$?
:::
