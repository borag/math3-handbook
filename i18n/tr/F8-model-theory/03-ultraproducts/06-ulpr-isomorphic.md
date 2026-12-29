---
title: İzomorf ultrakuvvetler
source: content/F8-model-theory/03-ultraproducts/06-ulpr-isomorphic.md
source_hash: "050da125"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{M}$ ve $\mathfrak{N}$'nin izomorf ultrakuvvetleri varsa $\mathfrak{M} \equiv \mathfrak{N}$ olur, çünkü bir yapı ultrakuvvetlerinin her birine elemanter denktir. Bu kısım karşıtını inceler.

## Süreklilik hipotezi altında

[[continuum-hypothesis|Süreklilik hipotezi]] $2^{\aleph_0} = \aleph_1$ der (@def:cof-ch). ZFC onu ne ispatlar ne çürütür, bu yüzden onu bir varsayım olarak yazarız.

::: theorem thm:ulpr-isomorphic-ch (Süreklilik hipotezi altında izomorf ultrakuvvetler)
$2^{\aleph_0} = \aleph_1$ olduğunu varsayalım. $\mathcal{L}$ sayılabilir bir dil, $\mathfrak{M} \equiv \mathfrak{N}$ en çok $2^{\aleph_0}$ elemanlı $\mathcal{L}$-yapıları ve $U$, $\mathbb{N}$ üzerinde esas olmayan bir ultrafiltre olsun. O zaman $\mathfrak{M}^{\mathbb{N}} / U \cong \mathfrak{N}^{\mathbb{N}} / U$ olur.
:::

İki yapı da sonsuzsa iki ultrakuvvetin de $\aleph_1$ elemanı vardır. Dolayısıyla ikisinin de elemanlarını $\omega_1$ uzunluğunda dizilerle listeleyebilir ve birbiri ardına ele alabiliriz. Her adımda yalnızca sayılabilir sayıda eleman ele alınmıştır ve o zaman @thm:ulpr-countable-saturation sonraki eleman için bir karşılık bulur (@fig:ulpr-back-forth).

::: figure fig:ulpr-back-forth {fig=f8-ulpr-back-forth width=0.9}
Kuruluşun bir adımı. $f_\alpha$ dönüşümü, soldaki ultrakuvvetin sayılabilir bir kümesini sağdakinin sayılabilir bir kümesiyle birleştirir. Önce $m_\alpha$ elemanı sağda bir karşılık alır, sonra $n_\alpha$ elemanı solda bir karşılık alır. Resim $\omega_1$ adımdan birini ve sayılabilir sayıda ikilisi olan bir dönüşümün dört ikilisini gösterir.
:::

::: proof
İki yapıdan biri sonluysa @cor:mstr-common-extension gereğince $\mathfrak{M} \cong \mathfrak{N}$ olur ve her indiste bir izomorfizma, ultrakuvvetlerin bir izomorfizmasını verir. Öyleyse ikisi de sonsuz olsun.

$\mathfrak{M}^* = \mathfrak{M}^{\mathbb{N}} / U$ ve $\mathfrak{N}^* = \mathfrak{N}^{\mathbb{N}} / U$ olsun. $U$ ultrafiltresi düzenlidir, dolayısıyla @thm:ulpr-size-regular gereğince $\lvert M^* \rvert = \lvert M \rvert^{\aleph_0}$ olur. $\aleph_0 \leq \lvert M \rvert \leq 2^{\aleph_0}$ eşitsizliklerinden şunu elde ederiz:
$$ 2^{\aleph_0} = \aleph_0^{\aleph_0} \leq \lvert M \rvert^{\aleph_0} \leq (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0} = \aleph_1 . $$
Aynısı $N^*$ için de geçerlidir. $M^* = \{m_\alpha : \alpha < \omega_1\}$ ve $N^* = \{n_\alpha : \alpha < \omega_1\}$ olsun.

$\alpha < \omega_1$ için, $\mathfrak{M}^*$'dan $\mathfrak{N}^*$'a, tanım kümeleri sayılabilir olan $f_\alpha$ kısmi elemanter dönüşümlerini, $\alpha < \beta$ için $f_\beta$, $f_\alpha$'yı genişletecek biçimde tanımlıyoruz.

*Başlangıç.* $f_0$ boş dönüşüm olsun. Kısmi elemanterdir, çünkü $\mathfrak{M}^* \equiv \mathfrak{M} \equiv \mathfrak{N} \equiv \mathfrak{N}^*$.

*Limit.* $\alpha$ bir limit ordinalse $f_\alpha$, $\beta < \alpha$ olan $f_\beta$'ların birleşimi olsun. Kısmi elemanterdir, çünkü bir formül sonlu sayıda elemanla ilgilidir ve bunlar bir $f_\beta$'nın tanım kümesinin içindedir. Tanım kümesi sayılabilir kümelerin sayılabilir bir birleşimidir, dolayısıyla sayılabilirdir.

*Ardıl.* Tanım kümesi $A$ olan $f_\alpha$ verilmiş olsun. $\mathfrak{N}^*$ içinde şu koşullar kümesini ele alın:
$$ \Sigma(x) = \{ \varphi(x, f_\alpha(a)) : \varphi(x, y) \text{ bir } \mathcal{L}\text{-formülü},\ a \text{ sıralısı şunun içinde: } A,\ \mathfrak{M}^* \models \varphi(m_\alpha, a) \} . $$
Bu kümenin sayılabilir sayıda parametresi vardır. $\varphi_1, \dots, \varphi_r$, $a_1, \dots, a_r$ sıralılarıyla, formüllerinden sonlu sayıda tanesi olsun. O zaman $\exists x \, (\varphi_1(x, a_1) \wedge \dots \wedge \varphi_r(x, a_r))$, $\mathfrak{M}^*$ içinde doğrudur. $f_\alpha$ kısmi elemanter olduğundan $f_\alpha(a_j)$ sıralılarıyla aynı formül $\mathfrak{N}^*$ içinde doğrudur. Demek ki $\Sigma$'nın her sonlu parçasının bir çözümü vardır ve @thm:ulpr-countable-saturation gereğince $\Sigma$'yı sağlayan bir $n \in N^*$ vardır. $g = f_\alpha \cup \{(m_\alpha, n)\}$ olsun. $m_\alpha = a \in A$ ise $x = f_\alpha(a)$ formülü $\Sigma$ içindedir, dolayısıyla $n = f_\alpha(a)$ olur ve $g$ bir dönüşümdür. Her $\varphi$ için ya $\varphi(x, f_\alpha(a))$ ya da $\neg \varphi(x, f_\alpha(a))$, $\Sigma$ içindedir, dolayısıyla $g$ kısmi elemanterdir.

Bir kısmi elemanter dönüşüm birebirdir ve tersi de kısmi elemanterdir. Dolayısıyla $g^{-1}$ için aynı argüman $n_\alpha$ için bir $m \in M^*$ karşılığı verir ve $f_{\alpha + 1} = g \cup \{(m, n_\alpha)\}$ alırız.

*Son.* Bütün $f_\alpha$'ların $f$ birleşimi kısmi elemanterdir. Her $m_\alpha$ onun tanım kümesinin, her $n_\alpha$ da görüntüsünün içindedir, dolayısıyla $f$, $M^*$'dan $N^*$'a bütün formülleri koruyan bir birebir örten dönüşümdür. Bu bir izomorfizmadır.
:::

Süreklilik hipotezi, elemanların $\omega_1$ uzunluğunda bir dizide listelenmesinde işe karışır. $2^{\aleph_0} > \aleph_1$ ise kendilerinden önce sayılamaz sayıda eleman bulunan $\alpha$ adımları vardır ve @thm:ulpr-countable-saturation sayılamaz sayıda koşul hakkında hiçbir şey söylemez.

::: example ex:ulpr-q-and-r (Rasyonel sayıların ve gerçek sayıların sıralaması)
$(\mathbb{Q}, <)$ ve $(\mathbb{R}, <)$ sıralamaları elemanter denktir ve izomorf değildir. Süreklilik hipotezi altında $\mathbb{N}$ üzerindeki ultrakuvvetleri izomorftur. Aynı biçimde, cebirsel sayıların $\overline{\mathbb{Q}}$ cisminin ve $\mathbb{C}$ cisminin izomorf ultrakuvvetleri vardır. Burada hipoteze ihtiyacımız yoktur: iki ultrakuvvet de karakteristiği 0 ve büyüklüğü $2^{\aleph_0}$ olan cebirsel kapalı cisimlerdir, dolayısıyla @prop:mstr-spectra uygulanır.
:::

## Hipotez olmadan

::: theorem thm:ulpr-keisler-shelah (Keisler ve Shelah) {lean="none: the theorem is stated without proof, and Mathlib does not have it"}
$\mathfrak{M}$ ve $\mathfrak{N}$, $\mathcal{L}$-yapıları olsun. O zaman $\mathfrak{M} \equiv \mathfrak{N}$, ancak ve ancak $\mathfrak{M}^I / U \cong \mathfrak{N}^I / U$ olacak biçimde bir $I$ kümesi ve $I$ üzerinde bir $U$ ultrafiltresi varsa geçerlidir.
:::

Bir yönü bu kısmın başında ispatladık, öbürünü ispatlamıyoruz. H. Jerome Keisler onu genelleştirilmiş süreklilik hipotezi altında ispatladı [@keisler1961], Saharon Shelah ise hipotez olmadan ispatladı [@shelah1971]. Sonsuz bir $\kappa$ için iki yapının da en çok $\kappa$ elemanı varsa, Shelah'ın $I$ kümesinin $2^\kappa$ elemanı vardır [@keisler2010, Teorem 10.7]. Derleme makalesi, $\mathbb{N}$ indis kümesinin her zaman yeterli olmadığını ekler: ZFC, sayılabilir ve denk iki yapının sayılabilir bir küme üzerinde izomorf ultrakuvvetleri olduğunu ispatlamaz.

Teorem elemanter denkliği formüller olmadan, bir cebirsel kuruluş ve izomorfizma ile betimler. @thm:ulpr-elementary-class ile birlikte aksiyomlaştırılabilir sınıfların cebirsel bir betimlemesini verir. Bunlar, ultraçarpımlar ve izomorfizmalar altında kapalı olan ve tümleyeni ultrakuvvetler altında kapalı olan sınıflardır.

::: check chk:ulpr-isomorphic
1. $\mathfrak{M} \equiv \mathfrak{N}$ sayılabilir olsun. Süreklilik hipotezi $\mathfrak{M} \cong \mathfrak{N}$ olmasını gerektirir mi?
2. Her $\alpha < \omega_1$ için $f_\alpha$ dönüşümlerinin tanım kümeleri neden sayılabilirdir?
3. İspat neden her adımda yalnızca $m_\alpha$'yı değil, $n_\alpha$'yı da ele alır?
:::
