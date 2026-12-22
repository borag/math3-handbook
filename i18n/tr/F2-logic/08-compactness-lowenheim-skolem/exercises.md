---
title: Alıştırmalar
source: content/F2-logic/08-compactness-lowenheim-skolem/exercises.md
source_hash: "7155be26"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lsk-small-claims {level=1}
@thm:lsk-compactness ya da @cor:lsk-compactness-consequence sonucunu kullanın.

1. $T$ bir teori olsun ve $\sigma$, $T$'nin her sonsuz modelinde doğru olan bir cümle olsun. $\sigma$'nın, $T$'nin en az $n$ elemanlı her modelinde doğru olduğu bir $n$ sayısının var olduğunu gösterin.
2. $\mathcal{L} = \{ < \}$ olsun. $\operatorname{Th}(\mathbb{N}, <)$ teorisinin, altında sonsuz sayıda eleman bulunan bir elemanı olan bir modeli olduğunu gösterin.
3. Her $n \geq 1$ için $T$'nin, $P$'nin tam olarak $n$ elemanı olduğu bir modeli olsun. $T$'nin, $P$'nin sonsuz olduğu bir modeli olduğunu gösterin.
:::

::: exercise exr:lsk-q-substructures {level=1}
$(\mathbb{Q}, <)$ yapısının şu alt yapılarından hangileri elemanter alt yapıdır: $(\mathbb{Z}, <)$; sıralamasıyla pozitif rasyonel sayılar; sıralamasıyla $(0, 1)$ aralığındaki rasyonel sayılar; $\{0\}$ kümesi? Tarski-Vaught testini ve @ex:lsk-q-in-r örneğindeki yöntemi kullanın.
:::

::: exercise exr:lsk-finite-filters {level=1}
$I$, $n$ elemanlı sonlu bir küme olsun. $\mathcal{P}(I)$ üzerindeki her öz filtrenin, boş olmayan bir $X \subseteq I$ kümesinin $\{ Y : X \subseteq Y \}$ esas filtresi olduğunu gösterin. $I$ üzerindeki öz filtreleri ve ultrafiltreleri sayın ve $I = \{0, 1, 2\}$ için bunları listeleyin.
:::

::: exercise exr:lsk-finite-ultrapower {level=1}
$\mathfrak{A}$ sonlu bir yapı ve $U$, bir $I$ kümesi üzerinde bir ultrafiltre olsun. @prop:lsk-diagonal önermesindeki köşegen gömmenin $A$'dan $A^I / U$'ya birebir örten bir fonksiyon olduğunu gösterin. Yani $\mathfrak{A}^I / U \cong \mathfrak{A}$ olur. İpucu: bir $a \colon I \to A$ fonksiyonu sonlu sayıda değer alır.
:::

::: exercise exr:lsk-finite-variants {level=2}
$\mathcal{L}$ bir dil olsun.

1. Modelleri tam olarak çift sayıda elemanı olan sonlu yapılar olan hiçbir cümle kümesinin bulunmadığını gösterin.
2. Sonsuz yapıların $\{ \lambda_n : n \geq 1 \}$ kümesinin modelleri olduğunu, ama sonlu bir cümle kümesinin modelleri olmadığını gösterin.
:::

::: exercise exr:lsk-char-zero {level=2}
Modelleri tam olarak karakteristiği $0$ olan cisimler olan, $\mathcal{L}_{\mathrm{ring}}$ dilinde sonlu bir cümle kümesinin bulunmadığını gösterin. İpucu: sonlu bir küme tek bir cümleyle değiştirilebilir ve bu cümleye @prop:lsk-char-p önermesi uygulanır.
:::

::: exercise exr:lsk-shifted-n {level=2}
$\mathfrak{B} = (\mathbb{N}, <)$ olsun ve $\mathfrak{A}$, onun $\mathbb{N} \setminus \{0\}$ üzerindeki alt yapısı olsun. $n \mapsto n - 1$ dönüşümünün $\mathfrak{A}$'dan $\mathfrak{B}$'ye bir izomorfizma olduğunu gösterin. Böylece $\mathfrak{A} \equiv \mathfrak{B}$ olur. Sonra $\mathfrak{A} \models \varphi[a]$ doğru, $\mathfrak{B} \models \varphi[a]$ ise yanlış olacak biçimde bir $\varphi(x)$ formülü ve bir $a \in A$ elemanı verin. Tarski-Vaught testi hangi tanığı kaçırır?
:::

::: exercise exr:lsk-char-p-converse {level=2}
$\sigma$, $\mathcal{L}_{\mathrm{ring}}$ dilinde, sonsuz sayıda $p$ asalı için karakteristiği $p$ olan her cisimde doğru olan bir cümle olsun. @prop:lsk-char-p önermesini kullanarak $\sigma$'nın karakteristiği $0$ olan bir cisimde doğru olduğunu gösterin. $\sigma$'nın karakteristiği $0$ olan her cisimde doğru olmasının gerekmediğini gösteren bir örnek verin.
:::

::: exercise exr:lsk-compute {level=2 compute=true}
$\{0, 1, +, \cdot\}$ dilindeki cümleleri $\mathbb{F}_p$ içinde değerlendiren bir program yazın; örneğin examples/F2/fol içindeki `Structure` ve `True` ile. $p < 200$ olan her asal sayı için şunları değerlendirin: $\neg (1 + 1 = 0)$; $\exists x \, (x \cdot x = 1 + 1)$; $\exists x \, (x \cdot x + 1 = 0)$; $\exists x \, (x \cdot x + 1 + 1 = 0)$; son üçünün tikel evetlemesi; $\exists x \, \exists y \, (x \cdot x + y \cdot y + 1 = 0)$; $\forall x \, (x \cdot x \cdot x = x)$; $\forall x \, \exists y \, (y \cdot y \cdot y = x)$; $\forall x \, (\neg (x = 0) \to \exists y \, (x \cdot y = 1))$. Verilerinizde hangi cümleler bütün büyük $p$ için doğru? Bunlardan hangileri $\mathbb{Q}$ içinde doğru? @prop:lsk-char-p ve @exr:lsk-char-p-converse ile karşılaştırın ve sondan bir önceki cümlenin yanlış olduğu asal sayılar için bir örüntü bulun.
:::

::: exercise exr:lsk-ultrapower-order {level=2}
$\mathfrak{M} = \mathfrak{N}^{\mathbb{N}} / U$, @ex:lsk-ultrapower-n örneğindeki gibi olsun ve $d = [(0, 1, 2, 3, \dots)]$, $e = [(0, 2, 4, 6, \dots)]$ olsun. $\mathfrak{M}$ içinde $d + d = e$ ve $d < e$ olduğunu gösterin. $\forall x \, \exists y \, (y + y = x \vee S(y + y) = x)$ cümlesi $\mathfrak{N}$ içinde doğrudur. Çift sayılar kümesi $U$ içindeyse $d$'nin $\mathfrak{M}$ içinde çift, değilse tek olduğunu gösterin.
:::

::: exercise exr:lsk-los-forall {level=3}
@thm:lsk-los ispatını tamamlayın: $\varphi = (\psi \to \chi)$, $\varphi = (\psi \leftrightarrow \chi)$ ve $\varphi = \forall y \, \psi$ durumlarını ispatlayın. @sec:lsk-ultraproducts kısmındaki listede yer alan ultrafiltre özelliklerini kullanın. Her durum hangi özelliği kullanıyor ve ultrafiltre olmayan bir filtre için hangi durum bozulurdu?
:::

::: exercise exr:lsk-automorphisms {level=3}
$\mathfrak{A} \subseteq \mathfrak{B}$ olsun. Her sonlu $F \subseteq A$ kümesi ve her $b \in B$ için, $\mathfrak{B}$'den $\mathfrak{B}$'ye, her $a \in F$ için $h(a) = a$ ve $h(b) \in A$ olan bir $h$ izomorfizması bulunduğunu varsayın. $\mathfrak{A} \preccurlyeq \mathfrak{B}$ olduğunu gösterin. @ex:lsk-q-in-r örneğinin ve @exr:lsk-q-substructures alıştırmasının bunu nasıl kullandığını açıklayın.
:::

::: exercise exr:lsk-elementary-union {level=3}
$\mathfrak{A}_0 \preccurlyeq \mathfrak{A}_1 \preccurlyeq \mathfrak{A}_2 \preccurlyeq \dots$ bir $\mathcal{L}$-yapıları zinciri olsun ve $\mathfrak{A}$, $A = \bigcup_k A_k$ üzerinde, her $A_k$ üzerinde $\mathfrak{A}_k$ ile uyuşan yapı olsun. Her $k$ için $\mathfrak{A}_k \preccurlyeq \mathfrak{A}$ olduğunu gösterin. $\varphi$ üzerinde tümevarımla ispatlayın: $\vec{a}$, $A_k$ içinde olmak üzere, $\mathfrak{A}_k \models \varphi[\vec{a}]$ ancak ve ancak $\mathfrak{A} \models \varphi[\vec{a}]$ ise doğrudur.
:::

::: exercise exr:lsk-finite-below {level=3}
$\mathcal{L} = \{ < \}$ olsun. Modelleri tam olarak her elemanın altında sonlu sayıda eleman bulunan doğrusal sıralamalar olan hiçbir cümle kümesinin bulunmadığını gösterin. @prop:lsk-well-order-not-axiomatizable ile karşılaştırın: iki sınıftan hangisi ötekini içerir?
:::

::: exercise exr:lsk-connected {level=3}
$\mathcal{L} = \{ E \}$ olsun ve $E$ ikili bir bağıntı sembolü olsun. Çizge, $E$'nin simetrik ve yansımasız olduğunu söyleyen cümlelerin bir modelidir; herhangi iki köşesi $E$ boyunca sonlu bir yolla birleştirilebiliyorsa çizgeye bağlantılı denir. $\mathcal{L}$ dilinde, modelleri bağlantılı çizgeler olan hiçbir cümle kümesinin bulunmadığını gösterin. $c$ ve $d$ sabitlerini ekleyin ve her $n$ için, $c$'den $d$'ye uzunluğu $n$ olan bir yol bulunmadığını söyleyen $\delta_n$ cümlesini ekleyin. Sonlu alt kümeler için çok köşeli bir yol kullanın.
:::

::: exercise exr:lsk-los {level=4 source=los1955}
[@los1955] kaynağındaki ultraçarpımlar teoreminin ifadesini okuyun. Onu @def:lsk-ultraproduct tanımının gösterimiyle yazın ve hipotezlerini @thm:lsk-los teoremininkilerle karşılaştırın. Sonra teoremin ultrakuvvet için şu biçimini ispatlayın. Her $\varphi(x_1, \dots, x_n)$ formülü ve $a_1, \dots, a_n \in B^I$ için, $\| \varphi[a_1, \dots, a_n] \|$ kümesi ancak ve ancak $\mathfrak{B}^I / U \models \varphi[[a_1], \dots, [a_n]]$ ise $U$ içindedir. Yalnızca $\neg$ ve $\wedge$ bağlaçlarını ve $\exists$ niceleyicisini kullanan, tümevarımla bir ispat verin.
:::

::: exercise exr:lsk-skolem {level=4 source=skolem1934}
[@skolem1934] kaynağında, aritmetiğin doğru cümlelerini sağlayan ve $\mathfrak{N}$ ile izomorf olmayan bir yapı, hiç ultrafiltre kullanılmadan $\mathbb{N}$ üzerindeki fonksiyonlardan kurulur. Ultrafiltrenin yerini alan adımı ispatlayın. $S_0, S_1, S_2, \dots$, $\mathbb{N}$'nin alt kümelerinin bir listesi olsun. Her $k$ için $J \cap S_k$ ya da $J \setminus S_k$ sonlu olacak biçimde sonsuz bir $J \subseteq \mathbb{N}$ kümesi kurun. İpucu: $J_{k + 1} \subseteq S_k$ ya da $J_{k + 1} \cap S_k = \emptyset$ olacak biçimde sonsuz $J_0 \supseteq J_1 \supseteq \dots$ kümelerini seçin ve her birinden birer eleman alın. Sonra, $f_i$ sayılabilir bir fonksiyon kümesinden olmak üzere, sayılabilir çoklukta $\| \varphi[f_1, \dots, f_n] \|$ kümesi için böyle bir $J$'nin @thm:lsk-los teoreminde $U$'nun yerini neden alabileceğini açıklayın.
:::

::: exercise exr:lsk-lowenheim {level=4 source=lowenheim1915}
[@lowenheim1915] kaynağındaki ana teoremin ifadesini okuyun; teorem bağıntılar hesabıyla (calculus of relatives) yazılmıştır. Teoremin şu durumunu bu bölümün diliyle ispatlayın. $\mathcal{L}$ yalnızca bağıntı sembolleri içersin ve $\sigma = \forall x \, \exists y \, \varphi(x, y)$ olsun; burada $\varphi$ niceleyicisizdir. $\mathfrak{B}$, $\sigma$'nın bir modeli, $b_0 \in B$ ve $g \colon B \to B$, her $b$ için $\mathfrak{B} \models \varphi[b, g(b)]$ olan bir fonksiyon olsun. $\{ b_0, g(b_0), g(g(b_0)), \dots \}$ üzerindeki alt yapının, $\sigma$'nın sayılabilir bir modeli olduğunu gösterin. $\forall x \, \forall y \, \exists z \, \varphi$ biçimindeki hangi cümleleri aynı yolla ele alabilirsiniz?
:::
