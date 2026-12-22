---
title: Genişleme, ayırma ve boş küme
source: content/F3-set-theory/01-paradoxes-axioms/03-zfc-separation.md
source_hash: "69c4e06e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\{1, 2\}$ ile $\{2, 1, 1\}$ aynı küme midir? F1'de cevap evetti, çünkü bir küme elemanlarıyla belirlenir (@prop:extensionality). ZFC'de bu ilk aksiyomdur. İkinci aksiyom, Kısım 1.1'deki kavrama kuralının güvenli biçimidir. Bu iki aksiyomla boş kümeyi, kesişimleri ve farkları elde ederiz. Küme teorisinin ilk teoremini de elde ederiz: bütün kümelerin kümesi yoktur.

## Genişleme

::: definition def:zfc-extensionality (Genişleme aksiyomu)
Aşağıdaki **genişleme aksiyomu** (axiom of extensionality), aynı elemanlara sahip iki kümenin eşit olduğunu söyler:
$$ \forall a \, \forall b \, \bigl( \forall x \, (x \in a \leftrightarrow x \in b) \to a = b \bigr) . $$
:::

::: lean def:zfc-extensionality
:::

Bunun karşıtı, yani eşit kümelerin aynı elemanlara sahip olduğu, bir mantık yasasıdır: eşit nesneler aynı özelliklere sahiptir. Demek ki bir küme elemanlarıyla belirlenir ve kümeyle ilgili başka hiçbir şey önem taşımaz: elemanları hangi sırayla yazdığımız da, kaç kez yazdığımız da. $\{1, 2\}$ ve $\{2, 1, 1\}$ kümelerinin elemanları aynıdır, bu yüzden bu kümeler eşittir.

Genişleme, iki kümenin eşit olduğunu ispatlamak için kullanılan araçtır. $a = b$ olduğunu göstermek için $a \subseteq b$ ve $b \subseteq a$ olduğunu gösterirsiniz. Bu, F1, Kısım 4.2'deki yöntemdir ve artık bir aksiyoma dayanır.

## Ayırma

::: definition def:zfc-separation (Ayırma aksiyom şeması)
$b$'nin serbest olmadığı her $\varphi(x, p_1, \dots, p_k)$ formülü için **ayırma aksiyom şeması** (axiom schema of separation) şu aksiyomu verir:
$$ \forall p_1 \dots \forall p_k \, \forall A \, \exists b \, \forall x \, \bigl( x \in b \leftrightarrow (x \in A \wedge \varphi(x, p_1, \dots, p_k)) \bigr) . $$
:::

::: lean def:zfc-separation
:::

$\varphi$ için aksiyom şunu söyler: her $A$ kümesi ve parametrelerin her seçimi için $\{x \in A : \varphi(x)\}$ sınıfı bir kümedir. Genişleme aksiyomu gereğince bu küme tektir ve onu $\{x \in A : \varphi(x)\}$ diye yazarız. Naif kavramadan farkı $A$ kümesidir. Ayırma, bir özelliğe sahip bütün kümelerin topluluğunu oluşturmaz. Özelliğe sahip kümeleri, elinizde zaten bulunan bir kümenin içinden ayırır. @fig:zfc-separation içindeki resim farkı gösterir.

::: figure fig:zfc-separation {fig=f3-zfc-separation width=0.9}
Solda: ayırma. Verilen bir $A$ kümesinin içinde, $\varphi$'yi sağlayan elemanlar, boyalı çizilen $\{x \in A : \varphi(x)\}$ kümesini oluşturur. Sağda: naif kavrama, $\varphi$ özelliğine sahip kümeleri, sınırı olmayan ve bütün kümelerin sınıfı olan $\mathbf{V}$'den alır ve sonuç bir küme olmak zorunda değildir.
:::

Ayırma bir şemadır: her $\varphi$ formülü için bir aksiyom. Sonsuz sayıda aksiyomu olan bir teori sorun çıkarmaz. Bir ispat sonludur, bu yüzden bu aksiyomların yalnızca sonlu sayıda tanesini kullanır.

## Boş küme

Ayırmanın başlayabilmesi için bir küme gerekir. Bu kitabın mantığı en az bir nesne bulunduğunu varsayar ve Kısım 1.5'teki sonsuzluk aksiyomu da bir küme verir. Yani bir $A$ kümesi vardır.

::: proposition prop:zfc-empty-unique (Boş küme)
Hiç elemanı olmayan tek bir küme vardır.
:::

::: proof
$A$ bir küme olsun. $x \ne x$ formülüyle ayırma aksiyomu gereğince $e = \{x \in A : x \ne x\}$ kümesi vardır. Her $x$ için $x = x$ olduğundan $e$'nin hiç elemanı yoktur. $e'$ de hiç elemanı olmayan başka bir küme ise $e$ ile $e'$ aynı elemanlara sahiptir ve genişleme aksiyomu gereğince $e = e'$ olur.
:::

::: lean prop:zfc-empty-unique
:::

Bu kümeyi $\emptyset$ ile yazarız. İspat, sık görülen bir örüntüyü gösterir. Bir aksiyom, bir özelliğe sahip bir küme verir; genişleme de bu kümenin tek olmasını sağlar, böylece ona bir ad verebiliriz.

## Kesişimler ve farklar

$A$ ve $B$ kümeleri için ayırma şunları verir:
$$ A \cap B = \{x \in A : x \in B\}, \qquad A \setminus B = \{x \in A : x \notin B\} . $$
İkisi de $A$'nın alt kümesidir. $A \cup B$ birleşimi bu biçimde değildir, çünkü elemanlarının hepsi verilen aynı kümede bulunmak zorunda değildir. Kısım 1.4 onu birleşim aksiyomundan elde eder.

Ayırma, boş olmayan bir kümeler kümesinin kesişimini de verir. $\mathcal{F}$ bir küme ve $\mathcal{F} \ne \emptyset$ ise kesişimi, $\mathcal{F}$'nin her elemanında bulunan kümelerin sınıfıdır.

::: proposition prop:zfc-intersection-set (Bir kümeler kümesinin kesişimi)
$\mathcal{F}$ boş olmayan bir küme olsun. O zaman $\bigcap \mathcal{F} = \{x : \forall F \in \mathcal{F} \; x \in F\}$ sınıfı bir kümedir.
:::

::: proof
$A \in \mathcal{F}$ seçin. Sınıftaki her $x$, $A$'dadır. Yani sınıf, $\{x \in A : \forall F \in \mathcal{F} \; x \in F\}$ kümesine eşittir. Bu da $\mathcal{F}$ parametresiyle ayırma aksiyomu gereğince bir kümedir.
:::

::: lean prop:zfc-intersection-set
:::

İspat $\mathcal{F} = \emptyset$ için işlemez. Her $x$ kümesi “her $F \in \emptyset$ için $x \in F$” koşulunu sağlar, bu yüzden $\bigcap \emptyset$ bütün kümelerin sınıfı olurdu. Bir sonraki teoreme göre bu sınıf bir küme değildir.

## Bütün kümelerin kümesi yoktur

::: theorem thm:zfc-no-universal-set (Bütün kümelerin kümesi yoktur)
Her $A$ kümesi için $\{x \in A : x \notin x\}$ kümesi $A$'nın elemanı değildir. Yani her kümeyi içeren bir küme yoktur ve bütün kümelerin sınıfı olan $\mathbf{V}$ bir öz sınıftır.
:::

::: proof
$r = \{x \in A : x \notin x\}$ olsun; bu, ayırma aksiyomu gereğince bir kümedir. $r \in A$ olduğunu varsayalım. $r \in r$ ise $r$, $A$'dadır ve $x \notin x$ koşulunu sağlar, bu yüzden $r \notin r$ olur. $r \notin r$ ise $r$, $A$'dadır ve $x \notin x$ koşulunu sağlar, bu yüzden $r \in r$ olur. İki durum da yanlıştır, bu yüzden $r \notin A$. Bir $U$ kümesi her kümeyi içerseydi $r = \{x \in U : x \notin x\}$, $U$'nun elemanı olurdu; ispatın ilk kısmı bunu dışlar.
:::

::: lean thm:zfc-no-universal-set
:::

Bu, Russell'ın argümanıdır; şimdi içinde bir $A$ kümesi var. Naif kavramayla bu argüman bir çelişkiydi. Ayırmayla bir teoremdir: her kümenin dışında kalan bir küme vardır. Aksiyomlar böylece Kısım 1.1'deki her paradoksu, bir sınıfın öz sınıf olduğunun ispatına çevirir.

::: example ex:zfc-separation-small (Küçük bir durum)
$A = \{\emptyset, \{\emptyset\}\}$ olsun. İki eleman da kendisinin elemanı değildir, bu yüzden $r = \{x \in A : x \notin x\} = A$. Gerçekten $A \notin A$, çünkü $A$'nın iki elemanı vardır ve hiçbiri $A$ değildir. Teorem her küme için aynı şeyi söyler: bir küme, burada $A$'nın kendisi, $A$'da değildir.
:::

::: check chk:zfc-separation
1. $\{a, a\} = \{a\}$ olduğunu göstermek için genişlemeyi kullanın. Burada $\{a\}$, tek elemanı $a$ olan kümedir.
2. $A \setminus (A \setminus B)$ kümesini, $A$'dan ayırmayla verilen bir küme olarak yazın ve $A \cap B$'ye eşit olduğunu gösterin.
3. $\mathcal{F} = \{\{1, 2, 3\}, \{2, 3, 4\}, \{3, 4, 5\}\}$ olsun. $\bigcap \mathcal{F}$ kümesini hesaplayın.
:::
