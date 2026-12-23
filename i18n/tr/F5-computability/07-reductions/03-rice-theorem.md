---
title: Rice teoremi
source: content/F5-computability/07-reductions/03-rice-theorem.md
source_hash: "c32262af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:rice-programs içindeki kümeler, bir programın metnini değil, hesapladığı fonksiyonu sorar. Bu tür kümelerin bir adı vardır ve **Rice teoremi** (Rice's theorem), iki aşikâr küme dışında hiçbirinin karar verilebilir olmadığını söyler.

::: definition def:rice-index-set (İndis kümesi)
Her $a$ ve $b$ için $a \in A$ ve $\varphi_a = \varphi_b$ ise $b \in A$ oluyorsa, $A \subseteq \mathbb{N}$ kümesine **indis kümesi** (index set) denir. Buna denk olarak, tek argümanlı kısmi hesaplanabilir fonksiyonlardan oluşan bir $\mathcal{C}$ kümesi için $A = \{ e : \varphi_e \in \mathcal{C} \}$ olur. İndis kümesi $\emptyset$ ya da $\mathbb{N}$ ise *aşikârdır*.
:::

::: lean def:rice-index-set
:::

$\mathrm{Tot}$, $E$ ve $\{ e : \varphi_e(0) \downarrow \}$ birer indis kümesidir. En çok $10$ komutu olan programların kümesi indis kümesi değildir: dolgu lemması (@prop:halt-padding) gereğince, $10$ komutlu bir programla aynı fonksiyonu hesaplayan $11$ komutlu bir program vardır.

::: theorem thm:rice-rice (Rice teoremi)
Karar verilebilir bir indis kümesi aşikârdır. Daha kesin söylersek, $A$ bir indis kümesi ve $\emptyset \ne A \ne \mathbb{N}$ ise $K \le_1 A$ ya da $K \le_1 \mathbb{N} \setminus A$ olur.
:::

::: proof
$u$, hiçbir yerde tanımlı olmayan fonksiyonun bir indisi olsun; örneğin $\mathrm{dec}(0, 1)$ programının numarası olan $u = 22$. Önce $u \notin A$ olduğunu varsayalım. $A \neq \emptyset$ olduğundan bir $a \in A$ vardır. $P_c$, $(x, y)$ girdisinde önce $\Phi(x, x)$'i çalıştıran, sonra $\Phi(a, y)$'yi döndüren iki girdili program olsun ve $h(x) = s^1_1(c, x)$ alalım. Her $y$ için şu geçerlidir:
$$ \varphi_{h(x)}(y) \simeq \begin{cases} \varphi_a(y) & \text{eğer } x \in K, \\ \text{tanımsız} & \text{eğer } x \notin K. \end{cases} $$
Böylece $x \in K$ ise $\varphi_{h(x)} = \varphi_a$, $x \notin K$ ise $\varphi_{h(x)} = \varphi_u$ olur. $A$ bir indis kümesi, $a \in A$ ve $u \notin A$ olduğundan $x \in K \iff h(x) \in A$ elde ederiz. $h$ fonksiyonu, $g$ gibi, tam, hesaplanabilir ve birebir olduğundan $K \le_1 A$ olur.

$u \in A$ ise $u \notin \mathbb{N} \setminus A$ olur. Tümleyen de bir indis kümesidir ve $A \neq \mathbb{N}$ olduğundan boş değildir. İlk durumu ona uygularsak $K \le_1 \mathbb{N} \setminus A$ buluruz.

Her iki durumda da $K$ karar verilebilir olmadığından, @prop:rice-transitive ve @prop:rice-down gereğince $A$ karar verilebilir değildir.
:::

::: lean thm:rice-rice
:::

@fig:rice-rice iki programı çizer. İspat, $A$ hakkında içeride bir indis ve dışarıda bir indisten başka hiçbir şey kullanmaz, bu yüzden fonksiyon hakkındaki her soruyu bir kerede çözer. $\varphi_e$ tam mı, sabit mi, tanım kümesi sonlu mu, $7$ değerini alıyor mu, bir polinom mu, verilen bir fonksiyona eşit mi: bunların hiçbirine $e$'den karar verilemez.

::: figure fig:rice-rice {fig=f5-rice-rice width=0.9}
Rice teoreminin ispatındaki $P_{h(x)}$ programı; $u \notin A$ ve $a \in A$. Önce $P_x$'i $x$ girdisiyle çalıştırır. Bu çalışma durursa $P_{h(x)}$, $A$'nın bir elemanı olan $\varphi_a$'yı hesaplamaya geçer; durmazsa $P_u$ gibi hiçbir şey hesaplamaz. $A$ için bir karar verici, bu iki durumu ayırt ederdi.
:::

## Teorem neyi söylemez

Rice teoremi yalnızca indis kümelerinden söz eder. Bir programın metni ya da çalışma süresi hakkındaki sorulara çoğu zaman karar verilebilir. $P_e$'nin en çok $10$ komutu olup olmadığına, $R_5$ yazmacını kullanıp kullanmadığına ve $0$ girdisinde $100$ adım içinde durup durmadığına karar verilebilir. İlk ikisi programı okur, üçüncüsü onu $100$ adım çalıştırır.

Teorem ayrıca aşikâr olmayan her indis kümesinin tam $K$ kadar zor olduğunu, yani daha zor olmadığını da söylemez. $\mathrm{Tot}$ daha zordur, Bölüm 8 bunu gösterir ve Bölüm 10 bu tür kümeleri bir hiyerarşiye yerleştirir. Teorem tek bir programa da uygulanmaz: her sabit $e$ için $e \in A$ sorusunun bir cevabı vardır ve $\{ e \}$ kümesi karar verilebilirdir. Karar verilemezlik, bir soru ailesi hakkında bir gerçektir.

Mathlib, teoremi kendi kodları için `ComputablePred.rice` adıyla ispatlar. `ComputablePred.rice₂` biçimi şöyle okunur: hesaplanan fonksiyonların eşitliğine saygı gösteren, karar verilebilir bir $C$ kod kümesi ya her kodu içerir ya da hiçbirini içermez. @exr:rice-lean bunu Lean'de kullanır.

::: check chk:rice-theorem
1. $\{ e : \varphi_e(3) = 3 \}$ karar verilebilir mi? $\{ e : P_e \text{ programı } 3 \text{ girdisinde } 3 \text{ adım içinde durur} \}$ karar verilebilir mi?
2. İspatta, $x \in K$ ve $a = 0$ iken $P_{h(x)}$ ne hesaplar?
3. $A = \{ e : W_e \text{ sonludur} \}$ olsun. İspatın iki durumundan hangisi uygulanır?
:::
