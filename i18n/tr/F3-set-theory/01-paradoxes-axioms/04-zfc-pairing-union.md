---
title: Çiftleme, birleşim ve kuvvet kümesi
source: content/F3-set-theory/01-paradoxes-axioms/04-zfc-pairing-union.md
source_hash: "7ad9da26"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ayırma yalnızca daha küçük kümeler yapar: verdiği her küme, elinizdeki bir kümenin alt kümesidir. $\emptyset$ üzerine uygulandığında yeni bir şey vermez, çünkü $\emptyset$'nin her alt kümesi $\emptyset$'dir. Daha büyük kümeler kurmak için, daha büyük kümelerin var olduğunu söyleyen aksiyomlara ihtiyacımız var. Bu kısım bunlardan üçünü verir. Bunlarla $\emptyset$'den başlayarak $\{\emptyset\}$ ve $\{\emptyset, \{\emptyset\}\}$ kümelerini ve süslü parantezle yazabileceğiniz bütün sonlu kümeleri kurabiliriz.

## Çiftleme

::: definition def:zfc-pairing (Çiftleme aksiyomu)
Aşağıdaki **çiftleme aksiyomu** (axiom of pairing), her $a$ ve $b$ kümesi için ikisini de içeren bir kümenin var olduğunu söyler:
$$ \forall a \, \forall b \, \exists c \, (a \in c \wedge b \in c) . $$
:::

::: lean def:zfc-pairing
:::

Aksiyom, içinde $a$ ve $b$ bulunan bir $c$ kümesi verir. Bu kümede belki başka elemanlar da vardır. Ayırma sonra $\{x \in c : x = a \vee x = b\}$ kümesini ayırır ve bu kümenin elemanları tam olarak $a$ ile $b$'dir. Genişleme aksiyomu gereğince bu küme tektir ve onu $\{a, b\}$ diye yazarız, yani $a$ ile $b$'nin *ikilisi*. $a = b$ için $\{a, a\} = \{a\}$ elde ederiz, yani $a$'nın *tek elemanlı kümesi*.

Birçok kitap aksiyomu “tam olarak” ile ifade eder: elemanları tam olarak $a$ ve $b$ olan bir küme vardır. Aksiyomun zayıf biçimini bir modelde kontrol etmek daha kolaydır ve ayırmayla birlikte güçlü biçimi verir. Aynı örüntüyü birleşim ve kuvvet kümesi için de kullanırız.

::: example ex:zfc-first-sets (İlk kümeler)
Çiftleme, $\emptyset$'den $\{\emptyset\}$ kümesini, sonra da $\{\{\emptyset\}\}$ ve $\{\emptyset, \{\emptyset\}\}$ kümelerini verir. Bu kümelerin hepsi birbirinden farklıdır. $\emptyset$ kümesinin hiç elemanı yoktur, $\{\emptyset\}$ ve $\{\{\emptyset\}\}$ kümelerinin birer elemanı vardır ve $\emptyset \ne \{\emptyset\}$ olduğu için birbirinden farklıdırlar. $\{\emptyset, \{\emptyset\}\}$ kümesinin iki elemanı vardır. Yani çiftleme sonsuz sayıda küme yapar ama her birinin en çok iki elemanı vardır.
:::

## Birleşim

::: definition def:zfc-union (Birleşim aksiyomu)
Aşağıdaki **birleşim aksiyomu** (axiom of union), her $A$ kümesi için, $A$'nın her elemanının her elemanını içeren bir kümenin var olduğunu söyler:
$$ \forall A \, \exists U \, \forall Y \, \forall x \, \bigl( (x \in Y \wedge Y \in A) \to x \in U \bigr) . $$
:::

::: lean def:zfc-union
:::

Ayırmayla $\bigcup A = \{x \in U : \exists Y \in A \; x \in Y\}$ kümesini elde ederiz, yani $A$'nın *birleşimini*. Elemanları, $A$'nın elemanlarının elemanlarıdır. İki küme için $A \cup B = \bigcup \{A, B\}$ olur. Bu, F1'deki birleşimdir ve iki aksiyom ister: $\{A, B\}$'yi kurmak için çiftleme, onu açmak için birleşim. @fig:zfc-pairing-union içindeki resim iki aksiyomu da ağaçlar üzerinde işlemler olarak gösterir.

::: figure fig:zfc-pairing-union {fig=f3-zfc-pairing-union width=0.95}
Ağaç olarak çizilmiş kümeler: bir düğümün çocukları onun elemanlarıdır. Solda: $\{a, b\}$ ikilisi, $a$ ve $b$'nin üstünde yeni bir köktür. Sağda: $\bigcup A$ birleşimi, $A$'nın en üst düzeyini kaldırır. Elemanları, $A$'nın kökünün torunlarıdır ve iki çocuğun altında geçen bir eleman bir kez sayılır.
:::

::: example ex:zfc-union-small (Bir birleşim)
$A = \{\{1, 2\}, \{2, 3\}, \{4\}\}$ olsun. O zaman $\bigcup A = \{1, 2, 3, 4\}$ olur. $B = \{\emptyset, \{\emptyset\}\}$ olsun. Elemanları, hiç elemanı olmayan $\emptyset$ ve tek elemanı $\emptyset$ olan $\{\emptyset\}$'dir. Yani $\bigcup B = \{\emptyset\}$ olur. Ayrıca $\bigcup \emptyset = \emptyset$ olur ve her $a$ kümesi için $\bigcup \{a\} = a$ olur.
:::

Çiftleme ve birleşimle, listeleyebildiğimiz her sonlu kümeyi elde ederiz. $\{a, b, c\}$ kümesi $\{a, b\} \cup \{c\}$ kümesidir ve $\{a_1, \dots, a_n\}$ kümesi $\{a_1, \dots, a_{n-1}\} \cup \{a_n\}$ kümesidir. Bu, üst dilde bir özyinelemedir: yazdığınız her liste için aksiyomlar kümeyi verir. Bölüm 2 doğal sayıları küme yapar ve o zaman “her $n$ için” ifadesi teorinin içinde bir önermeye dönüşür.

## Kuvvet kümesi

::: definition def:zfc-power-set (Kuvvet kümesi aksiyomu)
Aşağıdaki **kuvvet kümesi aksiyomu** (axiom of power set), her $A$ kümesi için, $A$'nın her alt kümesini içeren bir kümenin var olduğunu söyler:
$$ \forall A \, \exists P \, \forall x \, (x \subseteq A \to x \in P) . $$
:::

::: lean def:zfc-power-set
:::

Ayırmayla $\mathcal{P}(A) = \{x \in P : x \subseteq A\}$ kümesini elde ederiz, yani $A$'nın *kuvvet kümesini*. Elemanları tam olarak $A$'nın alt kümeleridir. @thm:cantor-power-set gereğince bu küme $A$'dan daha büyüktür: $A$'dan $\mathcal{P}(A)$ üzerine bir örten fonksiyon yoktur. Yani kuvvet kümesi aksiyomu, kümeleri yalnızca sayıca değil, büyüklükçe de büyüten ilk aksiyomdur.

::: example ex:zfc-power-small (Küçük kümelerin kuvvet kümeleri)
$\mathcal{P}(\emptyset) = \{\emptyset\}$, çünkü $\emptyset$'nin tek alt kümesi $\emptyset$'dir. Sonra $\mathcal{P}(\{\emptyset\}) = \{\emptyset, \{\emptyset\}\}$ ve
$$ \mathcal{P}(\{\emptyset, \{\emptyset\}\}) = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\} . $$
$A$'dan $\mathcal{P}(A)$'ya her adım, $n$ elemanlı bir kümeyi $2^n$ elemanlı bir kümeye götürür. Bu yüzden büyüklükler $0, 1, 2, 4, 16, 65\,536$ diye gider. Kısım 1.7 bu kümeleri bir programla sayar.
:::

Kuvvet kümesi aksiyomu göründüğü kadar masum değildir. $A$'nın bütün alt kümelerinin bir küme oluşturduğunu söyler ama hangi alt kümelerin olduğunu söylemez. Sonlu bir $A$ için onları listeleyebiliriz. Kısım 1.5'teki doğal sayılar kümesi $A = \omega$ için, $\omega$'nın alt kümeleri tanımlayabildiğimiz bütün kümeleri ve tanımlayamadığımız birçok kümeyi içerir. Bölüm 8'deki süreklilik hipotezi gibi $\mathcal{P}(\omega)$ hakkındaki sorular aksiyomlarla karara bağlanmaz.

## Çarpımlar bu aksiyomları ister

F1'deki $A \times B$ çarpımı, sıralı ikililerin bir kümesidir. Bölüm 2, $(a, b)$ ikilisini $\{\{a\}, \{a, b\}\}$ kümesi olarak tanımlar. $a \in A$ ve $b \in B$ ise $\{a\}$ ve $\{a, b\}$ kümeleri $A \cup B$'nin alt kümeleridir, dolayısıyla $(a, b)$, $\mathcal{P}(A \cup B)$'nin bir alt kümesidir. Yani $A \times B$, ayırmayla $\mathcal{P}(\mathcal{P}(A \cup B))$ kümesinden ayrılır. Bu kısmın ve Kısım 1.3'ün dört aksiyomunun hepsi işe katılır.

::: check chk:zfc-pairing-union
1. $\bigcup \{\{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$ ve $\bigcup \bigcup \{\{\{\emptyset\}\}\}$ kümelerini hesaplayın.
2. Her $A$ kümesi için $\bigcup \mathcal{P}(A) = A$ olduğunu gösterin.
3. $\{a, b, c\}$ kümesinin varlığı hangi aksiyomları kullanır?
:::
