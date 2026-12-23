---
title: "İdealleri esas yapmak"
source: content/T2-algebraic-number-theory/06-class-group/06-fcls-s-integers.md
source_hash: "1c10b444"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sınıf grubu sonludur, dolayısıyla esas olmayan bütün ideallerden sonlu sayıda ideal sorumludur. Bu kısımda onları iki yolla ortadan kaldırırız. Birinci yolda paydalarda sonlu sayıda asala izin veririz. İkinci yolda cismi büyütürüz.

## Paydalarda sonlu sayıda asal

::: definition def:fcls-s-integers (S-tam sayılar)
$S$, $K$'nin sıfırdan farklı asallarının sonlu bir kümesi olsun. $\alpha = 0$ ise ya da sıfırdan farklı her $\mathfrak{p} \notin S$ asalı için $v_{\mathfrak{p}}(\alpha) \geq 0$ ise bir $\alpha \in K$ elemanına **S-tam sayı** (S-integer) denir. $K$'nin bütün S-tam sayılarının kümesi $\mathcal{O}_{K,S}$ diye yazılır.
:::

::: lean def:fcls-s-integers
:::

$\mathcal{O}_{K,S}$ kümesi bir halkadır, çünkü $v_{\mathfrak{p}}(\alpha\beta) = v_{\mathfrak{p}}(\alpha) + v_{\mathfrak{p}}(\beta)$ ve $v_{\mathfrak{p}}(\alpha + \beta) \geq \min(v_{\mathfrak{p}}(\alpha), v_{\mathfrak{p}}(\beta))$'dır. $\mathcal{O}_K$'yi içerir. $S$ kümesi boş olabilir ve o zaman $\mathcal{O}_{K,S} = \mathcal{O}_K$ olur (@prop:idfn-divides). $K = \mathbb{Q}$ ve $S = \{(2), (5)\}$ için S-tam sayılar $a/10^m$ kesirleri, yani sonlu ondalık sayılardır. Bir sonraki önerme bu örneğin tipik olduğunu söyler.

::: proposition prop:fcls-s-integers (S-tam sayılar halkası) {lean="none: the description of the S-integers as a localization and of their class group needs a long argument that Mathlib does not have"}
$S$, $K$'nin sıfırdan farklı asallarının sonlu bir kümesi olsun.

1. $S$'nin asallarında bulunan ve başka hiçbir asalda bulunmayan bir $f \in \mathcal{O}_K$ vardır ve $\mathcal{O}_{K,S} = \mathcal{O}_K[1/f]$ olur.
2. $\mathcal{O}_{K,S}$ halkası bir Dedekind bölgesidir. Sıfırdan farklı asalları, $\mathfrak{p} \notin S$ olan $\mathfrak{p}\mathcal{O}_{K,S}$ idealleridir. $\mathfrak{p} \in S$ için $\mathfrak{p}\mathcal{O}_{K,S} = \mathcal{O}_{K,S}$ olur.
3. $S$'deki asalların sınıfları $\operatorname{Cl}(K)$'yi üretiyorsa $\mathcal{O}_{K,S}$ bir esas ideal bölgesidir.
:::

::: proof
1. $h = h_K$ olsun. $\mathfrak{p} \in S$ için $\mathfrak{p}^h$ ideali esastır, diyelim ki $\mathfrak{p}^h = (\pi_{\mathfrak{p}})$. $f$ bu $\pi_{\mathfrak{p}}$ sayılarının çarpımı olsun; boş $S$ için $f = 1$ olsun. O zaman $\mathfrak{p} \in S$ için $v_{\mathfrak{p}}(f) = h$ ve $\mathfrak{q} \notin S$ için $v_{\mathfrak{q}}(f) = 0$ olur. Demek ki $a \in \mathcal{O}_K$ olan $a/f^m$ elemanları S-tam sayılardır. Tersine, $\alpha \neq 0$ bir S-tam sayı olsun. Sonlu sayıdaki $\mathfrak{p} \in S$ için $mh + v_{\mathfrak{p}}(\alpha) \geq 0$ olacak biçimde bir $m \geq 0$ seçin. O zaman $f^m\alpha$'nın hiçbir değerlemesi negatif değildir, dolayısıyla bu eleman $\mathcal{O}_K$'dedir ve $\alpha \in \mathcal{O}_K[1/f]$ olur.

2. Demek ki $\mathcal{O}_{K,S}$, $\mathcal{O}_K$'nin $f$ elemanındaki yerelleştirmesidir (@def:lclz-away). Noether'dir (@prop:lclz-noetherian). $K$ içinde tam kapalıdır, çünkü $\mathcal{O}_K$ öyledir ve yerelleştirme tam kapanışı korur (@prop:intx-normal-local). @thm:lclz-prime-correspondence gereğince asalları, $\mathcal{O}_K$'nin $f$'yi içermeyen asallarının genişlemeleridir ve kapsamalar korunur. Demek ki sıfırdan farklı asalları $\mathfrak{p} \notin S$ olan $\mathfrak{p}\mathcal{O}_{K,S}$'lerdir ve bunların her biri maksimaldir. Boyutu en çok $1$ olan, tam kapalı bir Noether bölgesi bir Dedekind bölgesidir. $\mathfrak{p} \in S$ ise $\mathfrak{p}$, $\mathcal{O}_{K,S}$'nin $f$ birimini içerir, dolayısıyla halkanın tamamını üretir.

3. $J$, $\mathcal{O}_{K,S}$'nin sıfırdan farklı bir ideali olsun. O zaman $\mathfrak{a} = J \cap \mathcal{O}_K$ ideali ile $J = \mathfrak{a}\mathcal{O}_{K,S}$ olur (@lem:lclz-ideals). Varsayım gereğince $[\mathfrak{a}]$, $\mathfrak{p} \in S$ olan $[\mathfrak{p}]$ sınıflarının kuvvetlerinin bir çarpımıdır. Demek ki $\alpha \in K^\times$ ve $k_{\mathfrak{p}}$ tam sayıları ile $\mathfrak{a} = \alpha\prod_{\mathfrak{p} \in S}\mathfrak{p}^{k_{\mathfrak{p}}}$ olur. İki tarafı da $\mathcal{O}_{K,S}$'ye genişletiriz. 2\. madde gereğince her $\mathfrak{p}$ çarpanı halkanın tamamı olur, dolayısıyla $J = \alpha\mathcal{O}_{K,S}$'dir.
:::

@prop:fcls-generators gereğince, normu en çok $M_K$ olan asalların kümesi 3. madde için her zaman yeterince büyüktür. Çoğu zaman daha küçük bir küme yeter, çünkü yalnızca üreteçler gerekir.

::: example ex:fcls-half ($\mathbb{Z}[\sqrt{-5}, \frac12]$ halkası)
$\mathbb{Q}(\sqrt{-5})$'in sınıf grubunu $\mathfrak{p}_2$'nin sınıfı üretir. Demek ki $S = \{\mathfrak{p}_2\}$ için $\mathcal{O}_{K,S} = \mathbb{Z}[\sqrt{-5}, \frac12]$ halkası bir esas ideal bölgesidir. Burada $\mathfrak{p}_2^2 = (2)$'dir, dolayısıyla $f = 2$ alabiliriz. $6$'nın iki çarpanlaması tek bir çarpanlama olur. Bu halkada $2$ bir birimdir ve şu geçerlidir:
$$ 3 = \tfrac12(1 + \sqrt{-5})(1 - \sqrt{-5}) . $$
Demek ki $3$, bir birim ile iki asal elemanın çarpımıdır ve $1 + \sqrt{-5}$, $\mathfrak{p}_3$'ün genişlemesini üretir.
:::

Bedeli daha büyük bir birimler grubudur: $2$ artık bir birimdir. Bölüm 7, $\mathcal{O}_{K,S}$'nin birimlerinin sonlu üreteçli bir grup oluşturduğunu gösterir. Bu bölümün son kısmının T4'ün okurlarına açıkladığı gibi, bu, $\mathcal{O}_{K,S}$ halkasını iniş argümanlarında yararlı yapar.

## Daha büyük tek bir cisim

İkinci yol paydaları olduğu gibi bırakır ve cismi büyütür. @thm:idfn-ideal-numbers gereğince tek bir ideal, uygun bir genişlemede esas olur ve bu genişleme ideale bağlıdır. Artık sonluluk elimizde olduğuna göre tek bir genişleme hepsine yeter.

::: corollary cor:fcls-all-principal ($K$'nin bütün idealleri esas olur) {lean="none: the proof uses the theorem that the ideals become principal in a larger field, which Mathlib does not have"}
$K$ bir sayı cismi olsun. $K$'nin, $[L : K] \leq h_K$ olan ve $\mathcal{O}_K$'nin her $\mathfrak{a}$ ideali için $\mathfrak{a}\mathcal{O}_L$'nin esas olduğu bir $L$ genişlemesi vardır.
:::

İspat @exr:fcls-all-principal alıştırmasıdır. $\operatorname{Cl}(K)$'nin her devirli çarpanı için bir kök ekler ve $\mathfrak{a}\mathcal{O}_L$'nin yalnızca bir kuvvetinin değil, kendisinin bir üreteci olduğunu kullanır. Sonuç, $K$'den gelen ideallerden söz eder. $h_L = 1$ olduğunu söylemez, çünkü $\mathcal{O}_L$'nin yeni idealleri olabilir.

::: example ex:fcls-hilbert ($\mathbb{Q}(\sqrt{-5})$'in iki genişlemesi)
$K = \mathbb{Q}(\sqrt{-5})$ olsun. $\mathcal{O}_K$'nin her ideali $\alpha \in K$ ile $(\alpha)$ ya da $\alpha\mathfrak{p}_2$'dir, dolayısıyla $\mathfrak{p}_2 = (2, 1 + \sqrt{-5})$'in esas olduğu bir genişlemeye ihtiyacımız vardır. $K(\sqrt 2)$ cismi bunlardan biridir (@ex:idfn-sqrt-2). $L = K(i)$ cismi bir başkasıdır. Gerçekten, $(1 + i)^2 = 2i$'dir ve $i$, $\mathcal{O}_L$'nin bir birimidir, dolayısıyla şu geçerlidir:
$$ (\mathfrak{p}_2\mathcal{O}_L)^2 = 2\mathcal{O}_L = ((1 + i)\mathcal{O}_L)^2 . $$
$\mathcal{O}_L$'nin idealleri tek türlü çarpanlanır, dolayısıyla $\mathfrak{p}_2\mathcal{O}_L = (1 + i)\mathcal{O}_L$ olur. $\mathfrak{p}_2\mathfrak{p}_3 = (1 + \sqrt{-5})$'ten
$$ \frac{1 + \sqrt{-5}}{1 + i} = \frac{1 + \sqrt5}{2} + \frac{\sqrt5 - 1}{2}\,i $$
sayısını $\mathfrak{p}_3\mathcal{O}_L$'nin bir üreteci olarak elde ederiz. Sağ tarafın gösterdiği gibi bu sayı, $L$'nin bir tam sayısıdır (@ex:nrmd-i-sqrt5).
:::

İki cisim önemli bir noktada ayrılır. $K$'nin hiçbir asalı $K(i)$'de dallanmaz (@exr:ramk-unramified). Ama $2$, $K(\sqrt2)$'nin üç kuadratik alt cisminin, yani $\mathbb{Q}(\sqrt2)$, $\mathbb{Q}(\sqrt{-5})$ ve $\mathbb{Q}(\sqrt{-10})$'un her birinde dallanır. Demek ki $2$'nin üstündeki dallanma indeksi $K(\sqrt2)$'de $4$, $K$'de ise yalnızca $2$'dir ve $\mathfrak{p}_2$, $K(\sqrt 2)$'de dallanır. T6 cildi, her $K$ sayı cisminin, Galois grubu değişmeli olan en büyük bir dallanmamış $H$ genişlemesi olduğunu ispatlar; burada dallanmamış sözü, $K$'nin gerçek gömmelerinin gerçek kaldığını da söyler. Derecesi tam olarak $h_K$'dir, Galois grubu $\operatorname{Cl}(K)$'ye izomorftur ve $K$'nin her ideali onda esas olur. Ona $K$'nin *Hilbert sınıf cismi* denir. Bunu ispatsız ifade ediyoruz ve kullanmıyoruz. $\mathbb{Q}(\sqrt{-5})$ için bu, örnekteki $K(i)$ cismidir, çünkü bu genişleme dallanmamıştır, derecesi $2 = h_K$'dir ve $K$'nin gerçek gömmesi yoktur.

::: check chk:fcls-s-integers
1. $K = \mathbb{Q}$ ve $S = \{(2), (3)\}$ için $\mathcal{O}_{K,S}$'yi ve birimlerini betimleyin.
2. $K = \mathbb{Q}(\sqrt{-14})$ için, $\mathcal{O}_{K,S}$'nin bir esas ideal bölgesi olduğu tek elemanlı bir $S$ kümesi bulun. $S = \{\mathfrak{p}_2\}$ de işe yarar mı?
3. $\mathbb{Z}[\sqrt{-5}, \frac13]$'te her ideal esas mıdır?
:::
