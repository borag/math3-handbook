---
title: Koordinatsız rank
source: content/A2-advanced-linear-algebra/03-duality/06-dual-rank.md
source_hash: "eff90837"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, bir matrisin satır uzayı ile sütun uzayının boyutlarının aynı olduğunu ispatladı (@thm:row-rank-column-rank). İspat, indirgenmiş basamak biçimindeki pivotları saydı. Bu teorem $A$ ve $A^{\mathsf T}$ hakkındadır ve @thm:dual-map-matrix, $A^{\mathsf T}$'nin dual dönüşümün matrisi olduğunu söyler. O hâlde teorem $T$ ve $T'$ hakkında bir önerme olmalıdır. Bu kısım teoremi o biçimde, satır indirgeme kullanmadan ispatlar.

## Dual dönüşümün rankı

::: theorem thm:dual-map-rank (Bir dönüşüm ile dualinin rankı aynıdır)
$V$ ve $W$ sonlu boyutlu olsun ve $T \colon V \to W$ doğrusal olsun. O zaman
$$ \operatorname{im} T' = (\ker T)^0 \qquad \text{ve} \qquad \operatorname{rank} T' = \operatorname{rank} T . $$ {#eq:dual-rank}
:::

::: proof
@prop:dual-map-kernel gereğince $\ker T' = (\operatorname{im} T)^0$. $T'$ için rank-sıfırlık teoremini ve $W$ içindeki $\operatorname{im} T$ için @thm:dual-annihilator-dimension teoremini uygularsak
$$ \operatorname{rank} T' = \dim W^{*} - \dim (\operatorname{im} T)^0 = \dim W - (\dim W - \operatorname{rank} T) = \operatorname{rank} T . $$
Görüntü için: $\psi$, $W^{*}$ içinde ve $v$, $\ker T$ içinde ise $T'(\psi)(v) = \psi(Tv) = 0$ olur. Yani $\operatorname{im} T' \subseteq (\ker T)^0$. $T$ için rank-sıfırlık teoremi ve @eq:dual-annihilator-dimension eşitliği gereğince $\dim (\ker T)^0 = \dim V - \dim \ker T = \operatorname{rank} T$. Bu, $\operatorname{rank} T'$ ile eşittir, dolayısıyla iki alt uzay eşittir.
:::

::: lean thm:dual-map-rank
:::

Şimdi bunu bir matrise uygulayalım. $A$, bir $F$ cismi üzerinde $m \times n$ bir matris olsun ve $T \colon F^n \to F^m$, $Tx = Ax$ olsun. $T$'nin rankı, $A$'nın sütun uzayının boyutudur. @thm:dual-map-matrix gereğince $T'$'nin dual standart tabanlardaki matrisi $A^{\mathsf T}$'dir. Bu yüzden $T'$'nin rankı, $A^{\mathsf T}$'nin sütun uzayının boyutudur ve bu uzay $A$'nın satır uzayıdır.

::: corollary cor:dual-row-rank (Satır rankı sütun rankına eşittir)
Bir cisim üzerindeki her matris için satır uzayı ile sütun uzayının boyutları aynıdır.
:::

::: lean cor:dual-row-rank
:::

İspat basamak biçimi ve pivot kullanmaz. Bir alt uzayın ve sıfırlayanının boyutlarının birbirini tamamladığını ve $T'$'nin tam olarak $T$'nin görüntüsü üzerinde sıfır olan fonksiyonelleri sıfırladığını kullanır. Geri kalanı rank-sıfırlık teoremidir.

## Satırlar birer fonksiyoneldir

@eq:dual-rank ayrıca hangi fonksiyonellerin satırların bileşimi olduğunu söyler. $A$'nın $i$. satırı, $x \mapsto (Ax)_i$ fonksiyonelidir ve bu, $F^m$ üzerindeki $i$. koordinat fonksiyoneli $e_i^{*}$ için $T'(e_i^{*})$'dir. Yani $A$'nın satır uzayı, fonksiyoneller uzayı olarak okunursa $T'$'nin görüntüsüdür. Teorem bunun $(\ker A)^0$ olduğunu söyler: bir fonksiyonel, ancak ve ancak sıfır uzayı üzerinde sıfır ise satırların bir bileşimidir.

::: example ex:dual-rank-example (Rankı 1 olan bir matris)
Şu matris verilsin:
$$ A = \begin{pmatrix} 1 & 2 & 1 \\ 2 & 4 & 2 \end{pmatrix} . $$
Sıfır uzayı, $\mathbb{R}^3$ içinde $x + 2y + z = 0$ düzlemidir ve boyutu 2'dir. Sıfırlayanının boyutu $3 - 2 = 1$'dir ve $x + 2y + z$ fonksiyoneli tarafından gerilir. $(1, 2, 1)$ ve $(2, 4, 2)$ satırları aynı doğruyu gerer. İki rank da 1'dir.
:::

A1, Bölüm 10'da $\mathbb{R}^n$ için bu olguyu “satır uzayı ile sıfır uzayı birbirinin ortogonal tümleyenidir” diye ifade etti. Buradaki sürüm standart iç çarpım gerektirmez, bu yüzden her cisimde geçerlidir. $\mathbb{F}_2$ üzerinde ortogonal tümleyen, @pit:dual-annihilator-not-complement içindeki gibi uzayın kendisiyle kesişebilir, ama sıfırlayan önermesi doğru kalır.

::: remark rem:dual-rank-infinite (Sonsuz boyut)
@prop:dual-map-kernel her boyutta geçerlidir. Tabanların varlığıyla birlikte $\operatorname{im} T' = (\ker T)^0$ eşitliği de geçerlidir: $\ker T$ üzerinde sıfır olan bir fonksiyonel $V/\ker T \cong \operatorname{im} T$ üzerinden çarpanlara ayrılır ve $\operatorname{im} T$ alt uzayı üzerindeki bir fonksiyonel, bir taban genişletilerek $W$'ye genişletilir. Bir kardinal olan rank daha fazla özen ister ve biz onu kullanmıyoruz.
:::

::: check chk:dual-rank
1. $4 \times 6$ boyutlu bir matrisin sıfır uzayının boyutu 3'tür. Satır uzayının boyutu ve $A^{\mathsf T}$'nin sıfır uzayının boyutu kaçtır?
2. $x - y$ fonksiyoneli, $\begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}$ matrisinin satırlarının bir bileşimi midir? Karar vermek için sıfır uzayını kullanın.
3. $V$ ve $W$ sonlu boyutlu olsun ve $T \colon V \to W$ örten olsun. $\ker T'$ nedir?
:::
