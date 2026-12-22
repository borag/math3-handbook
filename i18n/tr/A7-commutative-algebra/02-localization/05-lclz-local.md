---
title: "Yerel özellikler"
source: content/A7-commutative-algebra/02-localization/05-lclz-local.md
source_hash: "e34b7a94"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A6, bir modülün her maksimal idealde $0$ ise $0$ olduğunu ve birebir ve örten dönüşümlerin aynı yolla test edilebildiğini ispatladı (A6, @thm:injf-local-global). @fig:lclz-local-global, testi $\mathbb{Z}$ üzerinde $6$ ile çarpma için gösterir. Her $p \nmid 6$ asalında dönüşüm, $\mathbb{Z}_{(p)}$'nin tersinir bir elemanıyla çarpmadır. $2$ ve $3$'te birebirdir ve örten değildir. Dolayısıyla dönüşüm birebirdir ve örten değildir.

::: figure fig:lclz-local-global {fig=a7-lclz-local-global width=0.9}
Asal asal, $\mathbb{Z}$ üzerinde $6$ ile çarpma. Dolu bir nokta, o asaldaki yerelleştirilmiş dönüşümün kendi satırındaki özelliği taşıdığını, içi boş bir nokta ise taşımadığını gösterir. Her asal birebirlik testini geçer, $2$ ve $3$ ise örtenlik testinde kalır.
:::

::: definition def:lclz-local-property (Yerel özellik)
Halkaların bir özelliği şu koşulu sağlıyorsa ona **yerel özellik** (local property) denir: bir $A$ halkasında bu özellik, ancak ve ancak $A$'nın her $\mathfrak{p}$ asalı için $A_{\mathfrak{p}}$'de varsa vardır. Aynı sözler, $M_{\mathfrak{p}}$ ve $f_{\mathfrak{p}}$ ile, modüllerin ve modül dönüşümlerinin özellikleri için de kullanılır.
:::

::: lean def:lclz-local-property
:::

::: proposition prop:lclz-exact-local (Tamlık yereldir)
$M$ bir $A$-modül, $L \xrightarrow{f} M \xrightarrow{g} N$ de $A$-modül dönüşümleri olsun. Aşağıdakiler yereldir ve her birinin sağlanması için her maksimal idealde sağlanması yeterlidir:

1. $M = 0$'dır;
2. $f$ birebirdir ya da $f$ örtendir;
3. dizi $M$'de tamdır.
:::

::: proof
$M = 0$ ise her $M_{\mathfrak{p}} = 0$'dır ve maksimal idealler asalların arasındadır. Karşıtını @thm:injf-local-global teoreminin 1. maddesi verir. 2. madde aynı biçimde o teoremin 2. maddesinden çıkar. 3. madde için $H = \ker g / \operatorname{im} f$ olsun. Yerelleştirme tamlığı koruduğundan $H_{\mathfrak{p}} \cong \ker g_{\mathfrak{p}} / \operatorname{im} f_{\mathfrak{p}}$'dir. Dolayısıyla dizi, ancak ve ancak $H_{\mathfrak{p}} = 0$ ise $M_{\mathfrak{p}}$'de tamdır ve 1. madde $H$'ye uygulanır.
:::

::: lean prop:lclz-exact-local
:::

Dolayısıyla $A$, maksimal idealler üzerinden alınan $\prod_{\mathfrak{m}} A_{\mathfrak{m}}$ çarpımının içine gömülür, çünkü çekirdek her $\mathfrak{m}$'de $0$'dır. $\mathbb{Z}/360$ için bu, Çin kalan teoreminin bir izomorfizma yaptığı, $\mathbb{Z}/8 \times \mathbb{Z}/9 \times \mathbb{Z}/5$'e giden dönüşümdür. $\mathbb{Z}$ için $\mathbb{Z} \to \prod_p \mathbb{Z}_{(p)}$ dönüşümü birebirdir ve örten olmaktan uzaktır: $p = 2$'de $1/3$, öteki her asalda $1$ olan $(1/3, 1, 1, \dots)$ elemanı bir tam sayının görüntüsü değildir.

::: proposition prop:lclz-reduced-local (İndirgenmiş olmak yereldir)
Bir $A$ halkası, ancak ve ancak her $\mathfrak{p}$ asalı için $A_{\mathfrak{p}}$ indirgenmiş ise indirgenmiştir. Her $\mathfrak{m}$ maksimal ideali için $A_{\mathfrak{m}}$'nin indirgenmiş olması yeterlidir.
:::

::: proof
@prop:lclz-operations gereğince $\operatorname{nil}(A_{\mathfrak{p}}) = \operatorname{nil}(A)_{\mathfrak{p}}$'dir; bu, $A$-modülü olan $\operatorname{nil}(A)$'nın yerelleştirmesidir. Şimdi @prop:lclz-exact-local önermesinin 1. maddesi $\operatorname{nil}(A)$ modülüne uygulanır.
:::

::: lean prop:lclz-reduced-local
:::

İspat daha fazlasını söyler. $A_{\mathfrak{p}}$ halkası tam olarak $\operatorname{nil}(A)_{\mathfrak{p}} \neq 0$ olan asallarda indirgenmiş değildir. $A = k[x, y]/(x^2, xy)$, yani @ex:prsp-embedded örneğindeki gömülü noktası olan doğruyu alalım. $x^2 = 0$ ve $A/(x) \cong k[y]$ indirgenmiş olduğundan burada $\operatorname{nil}(A) = (x)$'tir. $y \notin \mathfrak{p}$ olan bir $\mathfrak{p}$ asalında, $A_{\mathfrak{p}}$ içinde $x = xy/y = 0$'dır. $x$'i ve $y$'yi içeren bir asalda, $\mathfrak{p}$'nin dışındaki hiçbir eleman $x$'i sıfırlamaz, çünkü $x$'i sıfırlayan elemanlar $(x, y)$'nin elemanlarıdır. Dolayısıyla halka, orijin dışındaki her noktada indirgenmiştir. @sec:lclz-support böyle bir nokta kümesine $\operatorname{nil}(A)$ modülünün desteği der.

Bazı özellikler yerel değildir. $k \times k$ halkasının $k \times 0$ ve $0 \times k$ olmak üzere iki asalı vardır ve bunlardaki yerel halkaları $k$'nin kopyalarıdır, dolayısıyla tamlık bölgeleridir. Ama $k \times k$ bir tamlık bölgesi değildir (@exr:lclz-domain-not-local). Noether halkası olmak da yerel değildir (@exr:lclz-product-fields). Bölüm 5, tamlık bölgeleri için tam kapalı olmanın yerel olduğunu, Bölüm 12 ise düzlüğün yerel olduğunu gösterir. $\mathbb{Z}$ üzerinde düzlük, A6'nın @exr:injf-flat-local alıştırmasıydı.

::: pitfall
Bir modül, serbest olmadan her asalda serbest olabilir. $\mathbb{Z}[\sqrt{-5}]$ üzerinde $(2, 1 + \sqrt{-5})$ ideali esas ideal değildir, dolayısıyla serbest değildir ve Bölüm 10, onun asallardaki yerelleştirmelerinin her birinin rankı $1$ olan bir serbest modül olduğunu gösterir. Serbestlik bir yerel özellik değildir.
:::

::: check chk:lclz-local
1. $f : \mathbb{Z} \to \mathbb{Z}$, $x \mapsto 10x$ için $f_{(p)}$'nin örten olmadığı $p$ asallarını bulun.
2. $\mathbb{Z}/4$ indirgenmiş midir? Bunu, biricik asalında kontrol edin.
3. $\mathbb{Z}/6$'nın indirgenmiş olduğunu, yerel halkalarını bularak gösterin.
:::
