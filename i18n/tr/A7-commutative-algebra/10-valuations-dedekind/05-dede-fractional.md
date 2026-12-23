---
title: "Kesirli idealler ve çarpanlara ayırma"
source: content/A7-commutative-algebra/10-valuations-dedekind/05-dede-fractional.md
source_hash: "e58afde0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İdealleri çarpanlara ayırmak için onlara bölmek isteriz. $\tfrac12 P$ gibi bir oran artık halkanın içinde değildir, bu yüzden paydalara izin veriyoruz. Bu kısımda $A$, kesirler cismi $K$ olan bir tamlık bölgesidir.

::: definition def:dede-fractional (Kesirli ideal)
Sıfırdan farklı bir $a \in A$ için $aI \subseteq A$ olan, $K$'nin bir $A$-alt modülü $I$'ya $A$'nın bir **kesirli ideal**i (fractional ideal) denir. Bir $\alpha \in K$ için $I = \alpha A$ olduğunda bu ideal esastır.
:::

::: lean def:dede-fractional
:::

$A$'nın bir ideali, $a = 1$ ile bir kesirli idealdir. $K$'nin sonlu üreteçli bir alt modülü bir kesirli idealdir: bir ortak payda alın. $A$ Noether halkası ise karşıtı da doğrudur, çünkü $I \cong aI$, $A$'nın bir idealidir. $IJ$ çarpımı, $\alpha \in I$ ve $\beta \in J$ ile $\alpha\beta$ çarpımlarının sonlu toplamlarının kümesidir. Kesirli ideallerin çarpımları, toplamları ve kesişimleri yine kesirli ideallerdir.

::: definition def:dede-invertible (Tersinir ideal)
$IJ = A$ olan bir $J$ kesirli ideali olduğunda $I$ kesirli idealine **tersinir ideal** (invertible ideal) denir.
:::

::: lean def:dede-invertible
:::

Sıfırdan farklı bir $I$ kesirli ideali için şunu koyun:
$$ I^{-1} = \{\beta \in K : \beta I \subseteq A\} . $$ {#eq:dede-inverse}
Bu bir kesirli idealdir, çünkü sıfırdan farklı her $\alpha \in I$ için $\alpha I^{-1} \subseteq A$'dır ve $\alpha$'nın uygun bir katı $A \cap I$'nın sıfırdan farklı bir elemanıdır. Her zaman $II^{-1} \subseteq A$ olur. $IJ = A$ ise $J = I^{-1}$'dir: $J \subseteq I^{-1}$ ve $I^{-1} = I^{-1}IJ \subseteq AJ = J$ olur. Örneğin $\mathbb{Z}[\sqrt{-5}]$ içinde $P^2 = (2)$ denklemi $P^{-1} = \tfrac12 P$ verir.

::: lemma lem:dede-invertible (Tersinir idealler sonlu üreteçli ve projektiftir)
$I$, $A$'nın bir tersinir kesirli ideali olsun. O zaman $I$ sonlu üreteçli bir projektif $A$-modülüdür.
:::

::: proof
$1 \in II^{-1}$ olduğundan $\alpha_1\beta_1 + \dots + \alpha_n\beta_n = 1$ olan $\alpha_i \in I$ ve $\beta_i \in I^{-1}$ vardır. $\alpha \in I$ için $\alpha\beta_i \in A$ ile $\alpha = \sum_i (\alpha\beta_i)\alpha_i$ olur. Demek ki $\alpha_i$'ler $I$'yı üretir. $\alpha \mapsto (\alpha\beta_i)_i$ ile verilen $I \to A^n$ ve $(c_i)_i \mapsto \sum_i c_i\alpha_i$ ile verilen $A^n \to I$ dönüşümlerinin bileşkesi $I$'nın birim dönüşümüdür. Demek ki $I$, $A^n$'nin bir direkt toplam terimidir ve projektiftir (A6, @thm:proj-equivalent).
:::

::: lean lem:dede-invertible
:::

Tersine, sıfırdan farklı projektif bir $I$ kesirli ideali tersinirdir. Her $f \colon I \to A$ homomorfizması, $I^{-1}$'in bir elemanıyla çarpmadır, çünkü $f(\alpha)/\alpha$, sıfırdan farklı bütün $\alpha \in I$ için aynıdır. Demek ki bir dual taban (A6, @exr:proj-dual-basis), $\sum_i \alpha_i\beta_i = 1$ olan $\alpha_i \in I$ ve $\beta_i \in I^{-1}$ verir.

::: theorem thm:dede-invertible (Tersinir ideallerle Dedekind bölgeleri)
Bir $A$ tamlık bölgesi ancak ve ancak $A$'nın sıfırdan farklı her kesirli ideali tersinir ise bir Dedekind bölgesidir.
:::

::: proof
*Dedekind olmak tersinirliği gerektirir.* $I \ne 0$ bir kesirli ideal olsun. $A$ Noether halkası olduğundan $I$, sıfırdan farklı aldığımız bazı $\alpha_1, \dots, \alpha_n$ ile üretilir. $II^{-1}$ idealinin $A$ olmadığını varsayalım. O zaman bir $\mathfrak{m}$ maksimal idealinin içindedir ve $II^{-1} \ne 0$ olduğundan $\mathfrak{m} \ne 0$'dır. Demek ki @prop:dede-local gereğince $A_{\mathfrak{m}}$ bir DVR'dir. Üreteçleri, $v_{\mathfrak{m}}(\alpha_1)$ en küçük değer olacak biçimde sıralayın. O zaman her $i$ için $\alpha_i/\alpha_1 \in A_{\mathfrak{m}}$ olur. Bir ortak paydayla, $a_i \in A$ ve $s \in A \setminus \mathfrak{m}$ olmak üzere $\alpha_i/\alpha_1 = a_i/s$ olur. Demek ki her $i$ için $(s/\alpha_1)\alpha_i = a_i \in A$, yani $s/\alpha_1 \in I^{-1}$ olur. O hâlde $s = \alpha_1 \cdot (s/\alpha_1) \in II^{-1} \subseteq \mathfrak{m}$ olur; bu bir çelişkidir.

*Tersinirlik Dedekind olmayı gerektirir.* @lem:dede-invertible gereğince sıfırdan farklı her ideal sonlu üreteçlidir, dolayısıyla $A$ Noether halkasıdır.

$\alpha \in K$, $A$ üzerinde tam olsun. O zaman $I = A[\alpha]$ sonlu üreteçli bir $A$-modülüdür, dolayısıyla sıfırdan farklı bir kesirli idealdir ve bir halka olduğundan $I^2 = I$ olur. $I^{-1}$ ile çarpmak $I = A$ verir. Demek ki $\alpha \in A$ olur ve $A$ tam kapalıdır.

$\mathfrak{p}$ sıfırdan farklı bir asal ve $\mathfrak{m} \supseteq \mathfrak{p}$ bir maksimal ideal olsun. O zaman $J = \mathfrak{m}^{-1}\mathfrak{p} \subseteq \mathfrak{m}^{-1}\mathfrak{m} = A$ bir idealdir ve $\mathfrak{p} = \mathfrak{m}J$ olur. $\mathfrak{p}$ asal olduğundan $\mathfrak{m} \subseteq \mathfrak{p}$ ya da $J \subseteq \mathfrak{p}$ olur. İkinci durumda $\mathfrak{m}^{-1}\mathfrak{p} \subseteq \mathfrak{p}$'dir ve $\mathfrak{p}^{-1}$ ile çarpmak $\mathfrak{m}^{-1} \subseteq A$ verir. O zaman $A = \mathfrak{m}\mathfrak{m}^{-1} \subseteq \mathfrak{m}$ olur; bu yanlıştır. Demek ki $\mathfrak{p} = \mathfrak{m}$ maksimaldir ve $\dim A \le 1$ olur.
:::

::: lean thm:dede-invertible
:::

Demek ki bir Dedekind bölgesinin sıfırdan farklı kesirli idealleri çarpma altında bir değişmeli grup oluşturur. Bu grupta içermek bölmektir: sıfırdan farklı $I \subseteq J$ idealleri için, $C = J^{-1}I \subseteq A$ ideali ile $I = JC$ olur.

## İdeallerin çarpanlara tek türlü ayrılışı

::: theorem thm:dede-factorization (İdeallerin çarpanlara tek türlü ayrılışı)
$A$ bir Dedekind bölgesi olsun.

1. $A$'nın sıfırdan farklı her ideali, $r \ge 0$ ile sıfırdan farklı asalların bir $\mathfrak{p}_1 \cdots \mathfrak{p}_r$ çarpımıdır ve çarpanlar sıra farkıyla biriciktir.
2. Sıfırdan farklı her kesirli ideal, sıfırdan farklı asallar üzerinden $I = \prod_{\mathfrak{p}} \mathfrak{p}^{n_{\mathfrak{p}}}$'dir; burada $n_{\mathfrak{p}} \in \mathbb{Z}$'ler biriciktir ve sonlu sayıdakiler dışında hepsi $0$'dır. Burada $n_{\mathfrak{p}} = v_{\mathfrak{p}}(I)$'dır ve şu tanım geçerlidir:
$$ v_{\mathfrak{p}}(I) = \min\{v_{\mathfrak{p}}(\alpha) : \alpha \in I, \ \alpha \ne 0\} . $$ {#eq:dede-ideal-valuation}
:::

::: lean thm:dede-factorization
:::

Boş çarpım $A$'dır. Bir cisim için $A$ sıfırdan farklı biricik kesirli idealdir ve teorem bundan fazlasını söylemez.

::: proof
1. *Varlık.* Sıfırdan farklı ideallerden en az birinin böyle bir çarpım olmadığını varsayalım. $A$ Noether halkası olduğundan bunların arasında maksimal bir tane, $I$, vardır. $A$ boş çarpım olduğundan $I \ne A$'dır, dolayısıyla bir $\mathfrak{m} \ne 0$ maksimal ideali için $I \subseteq \mathfrak{m}$ olur. O zaman $I \subseteq \mathfrak{m}^{-1}I \subseteq A$ olur. $\mathfrak{m}^{-1}I = I$ ise $I^{-1}\mathfrak{m}$ ile çarpmak $A = \mathfrak{m}$ verir; bu yanlıştır. Demek ki $\mathfrak{m}^{-1}I$, $I$'dan büyüktür ve sıfırdan farklı asalların bir çarpımıdır. O zaman $I = \mathfrak{m} \cdot \mathfrak{m}^{-1}I$ da öyledir; bu bir çelişkidir.

   *Biriciklik.* $\mathfrak{p}_1 \cdots \mathfrak{p}_r = \mathfrak{q}_1 \cdots \mathfrak{q}_s$ olsun. $r = 0$ ise çarpım $A$'dır, dolayısıyla $s = 0$ olur. $r > 0$ ise çarpım $A$ değildir, dolayısıyla $s > 0$ olur. O zaman $\mathfrak{p}_1$, $\mathfrak{q}_1 \cdots \mathfrak{q}_s$'yi içerir, dolayısıyla bir $\mathfrak{q}_j$'yi içerir. Her ikisi de maksimaldir, dolayısıyla $\mathfrak{p}_1 = \mathfrak{q}_j$ olur. $\mathfrak{p}_1^{-1}$ ile çarpın ve $r$ üzerinde tümevarım kullanın.

2. $aI \subseteq A$ olan, sıfırdan farklı bir $a \in A$ seçin. O zaman 1. madde gereğince $I = (aI)(a)^{-1}$, asalların iki çarpımının bir oranıdır. $I$ için böyle iki ifade, asalların ortak bir çarpımıyla çarpıldıktan sonra 1. maddedeki eşit çarpımlara dönüşür. Demek ki üsler biriciktir. Formül için $\mathfrak{p}$'de yerelleştirin. Bir $\mathfrak{q} \ne \mathfrak{p}$ asalı için $\mathfrak{q} \not\subseteq \mathfrak{p}$, dolayısıyla $\mathfrak{q}A_{\mathfrak{p}} = A_{\mathfrak{p}}$ olur. O hâlde $IA_{\mathfrak{p}} = (\mathfrak{p}A_{\mathfrak{p}})^{n_{\mathfrak{p}}} = \{\alpha \in K : v_{\mathfrak{p}}(\alpha) \ge n_{\mathfrak{p}}\}$ olur. $I$'nın elemanları $IA_{\mathfrak{p}}$'yi $A_{\mathfrak{p}}$ üzerinde üretir, dolayısıyla $I$ üzerindeki en küçük değer $n_{\mathfrak{p}}$'dir.
:::

Sıfırdan farklı bir $\alpha \in K$ için $v_{\mathfrak{p}}(\alpha A) = v_{\mathfrak{p}}(\alpha)$ olur, dolayısıyla yalnızca sonlu sayıda $\mathfrak{p}$ için $v_{\mathfrak{p}}(\alpha) \ne 0$'dır. Üsler, ideallerin aritmetiğini tam sayılarınkine dönüştürür. Sıfırdan farklı $I$ ve $J$ kesirli idealleri ve sıfırdan farklı her $\mathfrak{p}$ asalı için şunlar geçerlidir:
$$ v_{\mathfrak{p}}(IJ) = v_{\mathfrak{p}}(I) + v_{\mathfrak{p}}(J), \quad v_{\mathfrak{p}}(I + J) = \min(v_{\mathfrak{p}}(I), v_{\mathfrak{p}}(J)), \quad v_{\mathfrak{p}}(I \cap J) = \max(v_{\mathfrak{p}}(I), v_{\mathfrak{p}}(J)) . $$ {#eq:dede-exponents}
Ayrıca $I \subseteq J$ ancak ve ancak her $\mathfrak{p}$ için $v_{\mathfrak{p}}(I) \ge v_{\mathfrak{p}}(J)$ ise geçerlidir, çünkü ikisi de $IJ^{-1}$'in $A$'nın bir ideali olduğunu söyler. $I + J$ ve $I \cap J$ için kurallar buradan çıkar, çünkü bunlar her ikisini de içeren en küçük kesirli ideal ve her ikisinin de içinde olan en büyük kesirli idealdir.

$\mathbb{Z}[\sqrt{-5}]$ içinde teorem @eq:dede-six eşitliğini açıklar. $(6)$ ideali tek bir biçimde $P^2QQ'$'dür ve @fig:dede-factorization, $6$ sayısını çarpanlara ayırmanın iki yolunun aynı dört çarpanı nasıl grupladığını gösterir.

::: figure fig:dede-factorization {fig=a7-dede-factorization width=0.8}
$\mathbb{Z}[\sqrt{-5}]$ içinde $(6)$ için iki ağaç. Ortadaki $P, P, Q, Q'$ dört asal çarpanından yukarıya doğru, bunlar $(2) = P^2$ ve $(3) = QQ'$ olarak gruplanır. Aşağıya doğru, $(1 + \sqrt{-5}) = PQ$ ve $(1 - \sqrt{-5}) = PQ'$ olarak gruplanır. Her iki gruplama da $(6)$'da sona erer.
:::

## Yaklaşım ve iki üreteç

::: proposition prop:dede-crt (Önceden verilen kalan sınıfları ve değerlemeler)
$A$ bir Dedekind bölgesi ve $\mathfrak{p}_1, \dots, \mathfrak{p}_r$ sıfırdan ve birbirinden farklı asallar olsun.

1. $a_i \in A$ ve $n_i \ge 0$ tam sayıları için, öyle bir $a \in A$ vardır ki her $i$ için $a \equiv a_i \pmod{\mathfrak{p}_i^{n_i}}$ olur.
2. $I$ sıfırdan farklı bir kesirli ideal olsun. Sıfırdan farklı öyle bir $\alpha \in I$ vardır ki her $i$ için $v_{\mathfrak{p}_i}(\alpha) = v_{\mathfrak{p}_i}(I)$ olur.
:::

::: proof
1. $\mathfrak{p}_i$'ler farklı maksimal ideallerdir, dolayısıyla $\mathfrak{p}_i^{n_i}$ kuvvetleri ikişer ikişer aralarında asaldır (A4, @lem:rcrt-coprime-product). Çin kalan teoremini (A4, @thm:rcrt-crt) uygulayın.
2. $I$'yı $A$'nın sıfırdan farklı bir elemanıyla çarptıktan sonra $I \subseteq A$ olduğunu varsayabiliriz. Listeye $I$'yı bölen asalları ekleyin ve $n_i = v_{\mathfrak{p}_i}(I)$ koyun. Liste boş ise $I = A$'dır ve $\alpha = 1$ işe yarar. Değilse $a_i \notin \mathfrak{p}_i^{n_i + 1}$ olan $a_i \in \mathfrak{p}_i^{n_i}$ seçin. Bu olanaklıdır, çünkü çarpanlara tek türlü ayrılış gereğince iki kuvvet farklıdır. 1. madde gereğince öyle bir $\alpha \in A$ vardır ki her $i$ için $\alpha \equiv a_i \pmod{\mathfrak{p}_i^{n_i + 1}}$ olur. O zaman $\alpha$, $\mathfrak{p}_i^{n_i}$ içindedir ve $\mathfrak{p}_i^{n_i + 1}$ içinde değildir, dolayısıyla $\alpha \ne 0$ ve $v_{\mathfrak{p}_i}(\alpha) = n_i$ olur. Öteki her asalda $v_{\mathfrak{p}}(\alpha) \ge 0 = v_{\mathfrak{p}}(I)$'dır. Demek ki $\alpha A \subseteq I$ olur.
:::

::: lean prop:dede-crt
:::

::: proposition prop:dede-two-generators (İki üreteç)
$A$ bir Dedekind bölgesi, $I$ sıfırdan farklı bir kesirli ideal ve $\alpha \in I$ sıfırdan farklı olsun. O zaman $I = \alpha A + \beta A$ olan bir $\beta \in I$ vardır.
:::

::: proof
Yalnızca sonlu sayıda $\mathfrak{p}$ asalı için $v_{\mathfrak{p}}(\alpha) \ne v_{\mathfrak{p}}(I)$'dır. @prop:dede-crt gereğince, bunların her birinde $v_{\mathfrak{p}}(\beta) = v_{\mathfrak{p}}(I)$ olan bir $\beta \in I$ vardır. @eq:dede-exponents gereğince sıfırdan farklı her $\mathfrak{p}$ asalında $v_{\mathfrak{p}}(\alpha A + \beta A) = \min(v_{\mathfrak{p}}(\alpha), v_{\mathfrak{p}}(\beta)) = v_{\mathfrak{p}}(I)$ olur. Demek ki iki ideal eşittir.
:::

::: lean prop:dede-two-generators
:::

Birinci üreteç serbestçe seçilebilir. @fig:dede-two-generators içinde bu, $3 \in Q$'dur.

::: figure fig:dede-two-generators {fig=a7-dede-two-generators width=0.62}
İçi dolu noktalardan oluşan bir kafes olarak $Q = (3, 1 + \sqrt{-5})$ ideali; iki üreteci oklarla işaretlenmiştir. $3$'ün halkadaki katları çember içine alınmıştır. Bunlar $Q$ içindeki indeksi $3$ olan $3\mathbb{Z}[\sqrt{-5}]$ kafesini oluşturur ve ikinci üreteç onun dışındadır.
:::

## Kafes olarak idealler

$d$, tam kare olmayan bir tam sayı olsun. $\mathbb{Z}[\sqrt d]$'nin sıfırdan farklı bir ideali, $\mathbb{Z} \oplus \mathbb{Z}\sqrt d$'nin sonlu indeksli bir alt kafesidir. A4, @prop:snf-sublattice-count gereğince, iki koordinatın yerini değiştirdikten sonra, $a, c > 0$ ve $0 \le b < a$ olan tek bir $a$, $b + c\sqrt d$ tabanı vardır ve indeksi $ac$'dir. Buna $[a, b, c]$ Hermite biçimi diyoruz. Örneğin $P = [2, 1, 1]$, $Q = [3, 1, 1]$, $Q' = [3, 2, 1]$ ve $(2) = [2, 0, 2]$'dir. İki idealin çarpımını $\mathbb{Z}$ üzerinde taban elemanlarının dört çarpımı gerer, dolayısıyla bilgisayar $P^2 = (2)$ eşitliğini satır işlemleriyle kontrol edebilir.

::: algorithm alg:dede-lattice ($\mathbb{Z}[\sqrt d]$'nin ideallerinin çarpımları)
Girdi: Hermite biçiminde, sıfırdan farklı $I$ ve $J$ idealleri. Çıktı: $IJ$'nin Hermite biçimi.

```go file=examples/A7/dedekind/dedekind.go region=product
w := []Elem{ // the products of the basis elements
    {i.A * j.A, 0},
    {i.A * j.B, i.A * j.C},
    {j.A * i.B, j.A * i.C},
    {i.B*j.B + d*i.C*j.C, i.B*j.C + i.C*j.B},
}
return hermite(w, d) // row operations give the Hermite form
```
:::

::: check chk:dede-fractional
1. $\mathbb{Z}[\sqrt{-5}]$ içinde $Q^{-1}$'i bir idealin katı olarak bulun.
2. $\mathbb{Z}$ içinde $\tfrac{12}{5}\mathbb{Z}$ kesirli idealini asal kuvvetlerinin bir çarpımı olarak yazın.
3. $k[x, y]$ tamlık bölgesinde $I = (x, y)$ için $I^{-1}$'i bulun. $I$ tersinir midir?
:::
