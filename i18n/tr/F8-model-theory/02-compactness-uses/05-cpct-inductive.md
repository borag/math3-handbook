---
title: Zincirler ve “her biri için vardır”
source: content/F8-model-theory/02-compactness-uses/05-cpct-inductive.md
source_hash: "b8fccdfb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yoğun sıralamalardan oluşan bir zincirin birleşimi yoğundur: iki nokta bir üyenin içindedir ve bu üyenin bunların arasında bir noktası vardır. @ex:mstr-halved-steps örneğindeki zincirin birleşimi ise her üyede bulunan komşuları yitirir. Bu kısım, birleşime geçişte korunan aksiyomları bulur.

## Hangi cümleler korunur

Bir *$\forall\exists$-cümlesi*, $x$ ve $y$ değişkenlerin sonlu sıralıları ve $\theta$ niceleyicisiz olmak üzere $\forall x \, \exists y \, \theta(x, y)$ biçimindedir. Sıralılardan biri boş olabilir. Demek ki evrensel ve varlıksal cümleler bu sınıfa girer.

::: definition def:cpct-inductive-theory (Tümevarımsal teori)
Modelleri en az bir $\forall\exists$-cümleleri kümesinin modelleriyle aynı olan bir teoriye **tümevarımsal teori** (inductive theory) denir.
:::

Cebirin aksiyomlarının çoğu bu biçimdedir. “Her elemanın bir tersi vardır”, “derecesi 3 olan her polinomun bir kökü vardır” ve “iki nokta arasında bir üçüncüsü vardır” birer örnektir. Demek ki grupların, cisimlerin, cebirsel kapalı cisimlerin ve yoğun sıralamaların teorileri tümevarımsaldır.

::: theorem thm:cpct-chang-los-suszko (Chang, Łoś ve Suszko)
Bir $T$ $\mathcal{L}$-teorisi için şunlar denktir.

1. $T$ tümevarımsaldır.
2. $I$ boş olmayan herhangi bir doğrusal sıralama olmak üzere, $T$'nin modellerinden oluşan her $(\mathfrak{M}_i)_{i \in I}$ zincirinin birleşimi $T$'nin bir modelidir.
3. $T$'nin modellerinden oluşan her $\mathfrak{M}_0 \subseteq \mathfrak{M}_1 \subseteq \mathfrak{M}_2 \subseteq \cdots$ zincirinin birleşimi $T$'nin bir modelidir.
:::

Zincirlerin üyeleri birbirinin yalnızca alt yapılarıdır. Elemanter alt yapılar olsalardı, her $T$ teorisi için $T$'nin modellerinden oluşan bir zincirin birleşimi $T$'nin bir modeli olurdu (@thm:mstr-elementary-chain).

Zor yönün ispatı, @fig:cpct-sandwich içindeki gibi, art arda iki genişlemeye ihtiyaç duyar. $T_{\forall\exists}$, $T$'den çıkan bütün $\forall\exists$-cümlelerinin kümesi olsun.

::: lemma lem:cpct-sandwich (İki kopya arasında)
$\mathfrak{M}$, $T_{\forall\exists}$'nin bir modeli olsun. O zaman $\mathfrak{M} \subseteq \mathfrak{N} \subseteq \mathfrak{M}'$ ve $\mathfrak{M} \preccurlyeq \mathfrak{M}'$ olacak biçimde $T$'nin bir $\mathfrak{N}$ modeli ve bir $\mathfrak{M}'$ yapısı vardır.
:::

::: proof
*$\mathfrak{N}$ yapısı.* $M$'nin elemanları için adlar alın. $\Sigma$, $T$'den ve $\mathcal{L}(M)$'nin $\mathfrak{M}_M$ içinde doğru olan bütün evrensel cümlelerinden oluşsun. $\Sigma$'nın sonlu bir parçasında ikinci türden cümleler birlikte, $\psi(x)$ bir evrensel formül ve $m$ farklı elemanların bir sıralısı olmak üzere, tek bir $\psi(m)$ cümlesine denktir. $T \cup \{\psi(m)\}$'nin modeli olmasaydı @lem:mstr-new-constants gereğince $T \models \forall x \, \neg \psi(x)$ olurdu. Bu bir $\forall\exists$-cümlesine denktir, dolayısıyla $\mathfrak{M}$ içinde doğru olurdu. Ama $\mathfrak{M} \models \psi(m)$. Kompaktlık gereğince $\Sigma$'nın bir modeli vardır. Niceleyicisiz bir cümle bir evrensel cümleye denktir, dolayısıyla $\mathfrak{M}$'nin atomik diyagramı bu modelde doğrudur. @prop:mstr-diagram gereğince onu $\mathfrak{M}$'nin bir $\mathfrak{N}$ genişlemesi olarak alabiliriz.

*$\mathfrak{M}'$ yapısı.* $N$'nin elemanları için adlar alın ve $\Sigma'$, $M$'nin bir elemanının adı iki kümede de aynı olmak üzere, $\operatorname{Diag}_{\mathrm{el}}(\mathfrak{M}) \cup \operatorname{Diag}(\mathfrak{N})$ olsun. $\operatorname{Diag}(\mathfrak{N})$'nin sonlu bir parçadaki cümlelerinin tümel evetlemesi, $m$, $M$ içinde bir sıralı ve $n$, $N \setminus M$'nin farklı elemanlarının bir sıralısı olmak üzere, niceleyicisiz bir $\theta(m, n)$'dir. Demek ki $\mathfrak{N} \models \exists y \, \theta(m, y)$. Bu $\mathfrak{M}$ içinde yanlış olsaydı $\forall y \, \neg \theta(m, y)$ evrensel cümlesi $\Sigma$ içinde olurdu ve $\mathfrak{N}$ içinde doğru olurdu; bu bir çelişkidir. Demek ki $\mathfrak{M} \models \exists y \, \theta(m, y)$ olur ve $M$ içinde $\mathfrak{M} \models \theta(m, n')$ olan bir $n'$ sıralısı vardır. $n$'nin adlarına $n'$ değerlerini verin. O zaman $\mathfrak{M}$ sonlu parçayı sağlar. Kompaktlık gereğince $\Sigma'$'nün bir modeli vardır. $\mathfrak{N}$'ye uygulanan @prop:mstr-diagram gereğince onu, $\mathfrak{N}$'nin, her adın değerinin kendi elemanı olduğu bir $\mathfrak{M}'$ genişlemesi olarak alabiliriz. $\mathfrak{M}$'nin elemanter diyagramı onun içinde doğrudur, dolayısıyla $\mathfrak{M} \preccurlyeq \mathfrak{M}'$ olur.
:::

::: figure fig:cpct-sandwich {fig=f8-cpct-sandwich width=0.95}
İspattaki iki zincir. Zikzaktaki kapsamalar sıradan kapsamalardır. Üst satırda her yapı bir sonrakinin bir elemanter alt yapısıdır. Alt satırda bütün yapılar $T$'nin modelleridir. İki zincir de sonsuza kadar sürer ve birleşimleri aynıdır.
:::

::: proof {of=thm:cpct-chang-los-suszko}
*1'den 2'ye.* $\forall x \, \exists y \, \theta$ bir aksiyom, $\mathfrak{M}$ birleşim ve $a$, $M$ içinde bir sıralı olsun. En az bir $M_i$, $a$'yı içerir. $M_i$ içinde $\mathfrak{M}_i \models \theta(a, b)$ olan bir $b$ sıralısı vardır, dolayısıyla @prop:fol-substructure-qf gereğince $\mathfrak{M} \models \theta(a, b)$ olur.

*2'den 3'e.* Bu, $I = \mathbb{N}$ durumudur.

*3'ten 1'e.* $T_{\forall\exists}$'nin her $\mathfrak{M}$ modelinin $T$'nin bir modeli olduğunu gösteriyoruz. $\mathfrak{M}_0 = \mathfrak{M}$ olsun. $T_{\forall\exists}$'nin bir $\mathfrak{M}_i$ modeli verildiğinde @lem:cpct-sandwich lemmasından, $\mathfrak{N}_i \models T$ ve $\mathfrak{M}_i \preccurlyeq \mathfrak{M}_{i + 1}$ olmak üzere, $\mathfrak{M}_i \subseteq \mathfrak{N}_i \subseteq \mathfrak{M}_{i + 1}$ alın. O zaman $\mathfrak{M}_{i + 1}$ de $T_{\forall\exists}$'nin bir modelidir ve devam edebiliriz. İki zincirin birleşimi aynı $\mathfrak{K}$ yapısıdır. 3 gereğince $\mathfrak{K}$, $T$'nin bir modelidir, çünkü $\mathfrak{N}_i$'lerin birleşimidir. @thm:mstr-elementary-chain gereğince $\mathfrak{M} \preccurlyeq \mathfrak{K}$ olur, çünkü $\mathfrak{K}$, $\mathfrak{M}_i$'lerin birleşimidir. Demek ki $\mathfrak{M}$, $T$'nin bir modelidir.
:::

## İki çeşit sıralama

::: example ex:cpct-discrete (Yoğun ve ayrık sıralamalar)
@def:dfn-dlo tanımındaki $\operatorname{DLO}$ aksiyomları evrensel cümleler ya da $\forall\exists$-cümleleridir. Demek ki uç noktasız yoğun sıralamalardan oluşan zincirlerin birleşimleri uç noktasız yoğun sıralamalardır.

$T$, $(\mathbb{Z}, <)$'nin teorisi olsun. $\mathbb{Z}$ içinde her noktanın bir sonraki noktası vardır ve bunun alışılmış aksiyomu şudur:
$$ \forall x \, \exists y \, \bigl( x < y \wedge \forall z \, \neg (x < z \wedge z < y) \bigr) . $$
Üçüncü bir niceleyici bloğu vardır. Daha iyisini yapabilir miyiz? @ex:mstr-halved-steps gereğince $2^{-n} \mathbb{Z}$ sıralamaları $T$'nin modellerinden oluşan bir zincirdir ve birleşimleri yoğundur. Demek ki birleşim $T$'nin bir modeli değildir ve teorem gereğince $T$ tümevarımsal değildir. Aynı zincir, $\{<\}$ dilinde modelleri uç noktasız ayrık sıralamalar olan hiçbir $\forall\exists$-cümleleri kümesi bulunmadığını gösterir.
:::

Bir sonraki eleman için bir $S$ fonksiyon sembolü ekleyin. Şimdi aksiyom $\forall x \, \forall z \, (x < S(x) \wedge \neg (x < z \wedge z < S(x)))$ der ve evrenseldir. Bu, zincirle çelişmez. $x \in \mathbb{Z}$ için $\frac{1}{2} \mathbb{Z}$ içindeki bir sonraki eleman $x + 1$ değil, $x + \frac{1}{2}$'dir. Demek ki dilde $S$ varken $\mathbb{Z}$, $\frac{1}{2} \mathbb{Z}$'nin bir alt yapısı değildir.

::: check chk:cpct-inductive

1. Bunlardan hangileri uygun bir dilde bir $\forall\exists$-cümlesi olarak yazılabilir: “bir en küçük eleman vardır”, “her elemanın sonlu sayıda öncülü vardır”, “her eleman bir karedir”?
2. İspat, $\mathfrak{N}$'nin yalnızca atomik diyagramı değil, parametreleri $M$'den olan evrensel cümleleri de sağladığını nerede kullanır?
3. Sonlu bir yapının teorisi tümevarımsal mıdır?
:::
