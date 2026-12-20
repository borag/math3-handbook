---
title: Çarpımlar ve bağıntılar küme olarak
source: content/F3-set-theory/02-relations-naturals/02-zrel-relations.md
source_hash: "9320dae4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'de $A \times B$ Kartezyen çarpımı, $a \in A$ ve $b \in B$ olan bütün $(a, b)$ ikililerinin kümesiydi (@def:cartesian-product). Şimdi ikililer birer kümedir. Bu yüzden bu ikililerin topluluğunun bir küme olup olmadığını sormamız gerekir. Bölüm 1'in hiçbir aksiyomu onu doğrudan oluşturmaz. Bütün ikilileri içeren bir küme bulursak ayırma onu bu kümeden kesip çıkarabilir. Kuvvet kümesi aksiyomu böyle bir küme verir.

## Çarpım

::: proposition prop:zrel-product-set (Çarpım bir kümedir)
Her $A$ ve $B$ kümesi için, elemanları $a \in A$ ve $b \in B$ koşullarını sağlayan $(a, b)$ ikilileri olan tek bir küme vardır.
:::

::: proof
$a \in A$ ve $b \in B$ olsun. O zaman $\{a\}$ ve $\{a, b\}$, $A \cup B$ kümesinin alt kümeleridir. Dolayısıyla $\mathcal{P}(A \cup B)$ kümesinin elemanlarıdır. Böylece $(a, b) = \{\{a\}, \{a, b\}\}$, $\mathcal{P}(A \cup B)$ kümesinin bir alt kümesidir ve $\mathcal{P}(\mathcal{P}(A \cup B))$ kümesinin bir elemanıdır. $\exists a \in A \; \exists b \in B \; z = (a, b)$ formülüyle ayırma, bu kümeden bu türden ikili olan $z$ elemanlarını keser. Genişleme aksiyomu gereğince böyle yalnızca bir küme vardır.
:::

::: lean prop:zrel-product-set
:::

::: definition def:zrel-product (Çarpım)
$A$ ve $B$ kümelerinin *çarpımı*, @prop:zrel-product-set içindeki kümedir:
$$ A \times B = \{z \in \mathcal{P}(\mathcal{P}(A \cup B)) : \exists a \in A \; \exists b \in B \; z = (a, b)\} . $$
:::

::: lean def:zrel-product
:::

İspat beş aksiyom kullanır: $A \cup B$ için çiftleme ve birleşim, iki kez kuvvet kümesi, bir kez ayırma ve teklik için genişleme. @fig:zrel-product-inside içindeki resim küçük bir durum için büyüklükleri gösterir. $\mathcal{P}(\mathcal{P}(A \cup B))$ kümesi büyüktür ve çarpım onun küçük bir parçasıdır.

::: figure fig:zrel-product-inside {fig=f3-zrel-product-inside width=0.95}
$A = \{a, b\}$ ve $B = \{c\}$ için bir çift kuvvet kümesinin içindeki çarpım. Solda: $A \cup B = \{a, b, c\}$ kümesinin sekiz alt kümesi. Vurgu renginde olan dördü ikililerde geçer. Sağda: $\mathcal{P}(\mathcal{P}(A \cup B))$ kümesinin $2^8 = 256$ elemanı vardır. Ayırma, $(a, c)$ ve $(b, c)$ ikilisi olan iki elemanı tutar. $\{\{a\}\}$ gibi kümeleri atar. Bu küme $(a, a)$ ikilisidir ama $a \notin B$.
:::

::: example ex:zrel-product-small (Küçük bir çarpım)
$A = \{0, 1\}$ ve $B = \{0\}$ olsun; burada $0 = \emptyset$ ve $1 = \{0\}$. O zaman
$$ A \times B = \{(0, 0), (1, 0)\} = \{\{\{0\}\}, \{\{1\}, \{0, 1\}\}\} . $$
$m$ elemanlı bir küme ile $n$ elemanlı bir kümenin çarpımının $mn$ elemanı vardır, F1'deki gibi (@prop:sets-product-size). Çünkü @thm:zrel-pair gereğince $a$ ve $b$ için farklı seçimler farklı ikililer verir.
:::

## Bağıntılar

F1, $A \times B$ kümesinin bir alt kümesine $A$'dan $B$'ye bir bağıntı dedi (@def:relation). ZFC'de $A$ ve $B$'yi önceden adlandırmadan da bir bağıntıdan söz etmek istiyoruz. Bu yüzden ikililerden oluşan her kümeye bağıntı diyoruz.

Bir *bağıntı*, bütün elemanları sıralı ikili olan bir $R$ kümesidir. $(x, y) \in R$ için $x \mathrel{R} y$ yazarız. Bağıntının *tanım kümesi* ve *görüntü kümesi* şunlardır:
$$ \operatorname{dom} R = \{x : \exists y \; (x, y) \in R\}, \qquad \operatorname{ran} R = \{y : \exists x \; (x, y) \in R\} . $$

Bunlar sınıf olarak yazılmıştır. Küme midirler? Ayırma, onları içeren bir küme ister ve birleşim aksiyomu böyle bir küme verir. $(x, y) \in R$ ise $\{x, y\} \in (x, y)$ olur. Dolayısıyla $\{x, y\} \in \bigcup R$ ve sonra $x, y \in \bigcup \bigcup R$ olur. Böylece
$$ \operatorname{dom} R = \{x \in \textstyle\bigcup \bigcup R : \exists y \; (x, y) \in R\}, $$
ve $\operatorname{ran} R$ için de aynısı geçerlidir. İkisi de ayırmayla birer kümedir ve $R \subseteq \operatorname{dom} R \times \operatorname{ran} R$ olur.

::: example ex:zrel-union-union (Bir bağıntının birleşimleri)
$R = \{(0, 1), (1, 2)\}$ olsun; burada $2 = \{0, 1\}$. İkililerin elemanları $\{0\}$, $\{0, 1\}$, $\{1\}$ ve $\{1, 2\}$'dir. Dolayısıyla
$$ \textstyle\bigcup R = \{\{0\}, \{0, 1\}, \{1\}, \{1, 2\}\}, \qquad \bigcup \bigcup R = \{0, 1, 2\} . $$
Burada $\operatorname{dom} R = \{0, 1\}$ ve $\operatorname{ran} R = \{1, 2\}$ olur, $\bigcup \bigcup R$ de bunların birleşimidir. Bu her bağıntı için geçerlidir: birinci birleşim ikilileri açar, ikinci birleşim $\{x\}$ ve $\{x, y\}$ kümelerini açar.
:::

## Bağıntılar üzerindeki işlemler

F1'in bağıntılar üzerindeki işlemleri aynı biçimde kümeler verir. Her yeni bağıntı, elimizde zaten olan bir çarpımdan ayırmayla kesilir.

- $R$'nin *tersi* $R^{-1} = \{(y, x) : (x, y) \in R\}$ kümesidir ve $\operatorname{ran} R \times \operatorname{dom} R$ kümesinin bir alt kümesidir.
- $R$ ve $S$'nin *bileşkesi* $S \circ R = \{(x, z) : \exists y \; ((x, y) \in R \wedge (y, z) \in S)\}$ kümesidir ve $\operatorname{dom} R \times \operatorname{ran} S$ kümesinin bir alt kümesidir.
- $R$'nin bir $C$ kümesine *kısıtlaması* $R \restriction C = \{(x, y) \in R : x \in C\}$ kümesidir ve $R$'nin bir alt kümesidir.
- $C$'nin $R$ altındaki *görüntüsü* $R[C] = \{y : \exists x \in C \; (x, y) \in R\}$ kümesidir ve $\operatorname{ran} R$ kümesinin bir alt kümesidir.

Her satırda süslü parantez içindeki küme bir sınıf olarak yazılmıştır ve ondan sonraki sözler onu içeren bir kümeyi adlandırır. O kümeden yapılan ayırma, yeni bağıntıyı bir küme olarak verir. Bölümün bütününün kalıbı budur: bir topluluğun küme olduğunu göstermek için onu içeren bir küme bulun ve onu o kümeden kesip çıkarın.

## Denklik bağıntıları ve bölüm kümeleri

$A$ üzerinde bir denklik bağıntısı, F1, Bölüm 6'daki gibi yansıyan, simetrik ve geçişken olan bir $E \subseteq A \times A$ bağıntısıdır. $a \in A$ elemanının sınıfı $[a] = \{x \in A : x \mathrel{E} a\}$ kümesidir ve ayırmayla $A$'nın bir alt kümesidir. Bölüm kümesi, sınıfların kümesidir:
$$ A/E = \{X \in \mathcal{P}(A) : \exists a \in A \; X = [a]\} . $$
Her sınıf $A$'nın bir alt kümesidir, bu yüzden bölüm kümesi $\mathcal{P}(A)$ kümesinden kesilir. Bu, Kısım 2.7'de $\mathbb{Z}$ ve $\mathbb{Q}$'yu kuran adımdır. Böylece F1'in bölüm kümeleri (@def:quotient-set) ZF'nin kümeleridir.

::: check chk:zrel-relations
1. $\{0, 1\} \times \{1\}$ kümesinin elemanlarını Kuratowski ikilileri olarak listeleyin.
2. $R = \{(0, 1), (1, 1)\}$ için $\bigcup R$, $\bigcup \bigcup R$, $\operatorname{dom} R$ ve $R^{-1}$ kümelerini hesaplayın.
3. Bir $R$ bağıntısı için ayırma, $R \circ R$ bağıntısını hangi kümede bulur?
:::
