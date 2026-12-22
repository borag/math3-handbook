---
title: Her uzayın bir tabanı vardır
source: content/A2-advanced-linear-algebra/01-vector-spaces/04-fld-zorn.md
source_hash: "3f906c04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu boyutlu bir uzayda A1, bir tabanı adım adım kurmuştu (@thm:basis-exists). Doğrusal bağımsız bir listeyle başlayın ve germesinin dışında bir vektör olduğu sürece onu listeye ekleyin. Değişim lemması süreci sonlu sayıda adımdan sonra durdurur. $F^{\mathbb{N}}$ içinde ya da $\mathbb{Q}$ üzerinde $\mathbb{R}$ için süreç durmayabilir ve hiçbir adım listesi, sonsuz olsa bile, bir tabana ulaşmayı garanti etmez. Bir anda sona atlayan bir ilkeye ihtiyacımız var. Bu ilke Zorn lemmasıdır.

## Zincirler ve Zorn lemması

F1, Bölüm 6'dan bir $P$ kümesi üzerinde bir [[partial-order>|kısmi sıralama]] $\le$ (@def:partial-order) ve bir alt kümenin [[upper-bound>|üst sınırı]] (@def:upper-bound) kavramlarını hatırlayın. $P$'nin bir [[maximal-element>|maksimal elemanı]], $P$ içinde $m < x$ olacak şekilde hiçbir $x$ bulunmayan bir $m$ elemanıdır (@def:maximal-element). Bizim kısmi sıralamalarımız, içerme ile sıralanmış, $V$'nin alt kümelerinin kümeleri olacak.

::: definition def:fld-chain (Zincir)
Kısmi sıralı bir $P$ kümesinde bir **zincir** (chain), herhangi iki elemanın karşılaştırılabildiği bir $C$ alt kümesidir: $C$ içindeki $x$, $y$ için $x \le y$ ya da $y \le x$ olur.
:::

::: lean def:fld-chain
:::

İçerme ile sıralanmış kümelerde zincir, herhangi ikisinin iç içe olduğu, yani birinin ötekinin içinde kaldığı bir küme ailesidir. $F[x]$ içindeki $S_n = \{1, x, \dots, x^{n - 1}\}$ kümeleri bir zincir oluşturur ve bu zincir @fig:fld-zorn-chain içindeki resimde çizilmiştir. Kümelerden oluşan bir zincirin birleşimi, her üyeyi içerdiği için zincirin bir üst sınırıdır.

::: figure fig:fld-zorn-chain {fig=a2-fld-zorn-chain width=0.95}
$F[x]$ içinde $S_1 \subseteq S_2 \subseteq S_3 \subseteq \cdots$ bağımsız kümeler zinciri ve birleşimi. Birleşimin daire içine alınmış sonlu kümesi $\{1, x^2, x^3\}$ zaten zincirin bir üyesinin, $S_4$'ün, içindedir. $S_4$ bağımsız olduğu için bu sonlu küme de bağımsızdır. Bağımsız kümelerden oluşan bir zincirin birleşiminin bağımsız olmasının nedeni budur.
:::

::: theorem thm:fld-zorn (Zorn lemması)
$P$, her zincirin $P$ içinde bir üst sınırı olduğu, boş olmayan kısmi sıralı bir küme olsun. O zaman $P$'nin bir maksimal elemanı vardır.
:::

::: lean thm:fld-zorn
:::

Burada **Zorn lemması**nı (Zorn's lemma) ispatlamıyoruz. Bu lemma, F1, Kısım 10.8'de ifade edilen seçim aksiyomuna denktir (@rem:card-axiom-of-choice) ve matematiğin çoğunda olduğu gibi biz de onu bir aksiyom olarak kabul ederiz. Sonlu bir $P$ için lemma kolaydır: herhangi bir yerden başlayın ve çıkabildiğiniz sürece çıkın. Sonsuz bir $P$ için tırmanış sonsuza dek sürebilir ve lemma, yine de bir elemanın başka hiçbir elemanın altında olmadığını söyler. Onu bulmak için bir yöntem vermez.

## Her uzayın bir tabanı vardır

Taban, maksimal bir bağımsız kümedir. Bağımsız bir $S$ kümesi $V$'yi germezse, germesinin dışındaki bir $v$ vektörü eklenebilir ve $S \cup \{v\}$ hâlâ bağımsızdır (A1, @prop:add-vector; ispatı her seferinde tek bir sonlu bileşim kullanır). Demek ki kendisinden daha büyük hiçbir bağımsız kümenin içermediği bir bağımsız küme germelidir. Zorn lemması böyle bir maksimal küme verir.

::: theorem thm:fld-basis-exists (Tabanlar vardır)
$V$ bir vektör uzayı olsun.

1. $V$ içindeki her bağımsız $S$ kümesi $V$'nin bir tabanının parçasıdır.
2. $V$'yi geren her $T$ kümesi $V$'nin bir tabanını içerir.
3. Özel olarak $V$'nin bir tabanı vardır.
:::

::: proof
Madde 1 için $P$, $S$'yi içeren ve $V$'nin bağımsız alt kümeleri olan kümelerin kümesi olsun ve içerme ile sıralansın. $S$ onun içinde olduğundan $P$ boş değildir. $C$, $P$ içinde bir zincir olsun ve $U$ üyelerinin birleşimi olsun ($C$ boşsa $U = S$ alın). $U$'nun bağımsız olduğunu gösterelim. $U$'nun farklı vektörlerinden oluşan sonlu bir $u_1, \dots, u_k$ kümesi ve bir $\sum c_j u_j = 0$ bileşimi alın. Her $u_j$, $C$'nin bir $A_j$ üyesinin içindedir. Sonlu sayıdaki $A_1, \dots, A_k$ kümeleri iç içedir, bu yüzden bunların en büyüğü bütün $u_j$ vektörlerini içerir. Bu küme bağımsızdır, dolayısıyla bütün $c_j$ sıfırdır. Böylece $U$, $P$ içindedir ve $C$'nin bir üst sınırıdır. Zorn lemması gereğince $P$'nin bir $B$ maksimal elemanı vardır. $B$ uzayı germeseydi, germesinin dışındaki bir $v$ vektörü $P$ içinde daha büyük $B \cup \{v\}$ bağımsız kümesini verirdi. Yani $B$ uzayı gerer ve $S$'yi içeren bir tabandır.

Madde 2 için aynı ispatı $S$ boş alarak ve $P$ olarak $T$'nin bağımsız alt kümelerini alarak yürütün. Bu $P$ içindeki maksimal bir $B$ için $T$'nin her $t$ elemanı $B$'nin germesindedir, çünkü aksi hâlde $B \cup \{t\}$ daha büyük olurdu. O zaman $B$'nin germesi $T$'yi içerir ve dolayısıyla $V$'ye eşittir. Madde 3, madde 1'in $S = \emptyset$ için yazılmış hâlidir.
:::

::: lean thm:fld-basis-exists
:::

::: example ex:fld-basis-r-over-q (Gerçek sayıların rasyonel sayılar üzerindeki bir tabanı)
@thm:fld-basis-exists gereğince $\mathbb{R}$, $\mathbb{Q}$ üzerinde bir uzay olarak bir $(h_i)_{i \in I}$ tabanı vardır ve $1$ ile $\sqrt{2}$, $\mathbb{Q}$ üzerinde bağımsız olduğu için $h_1 = 1$ ve $h_2 = \sqrt{2}$ alabiliriz. O zaman her gerçek sayı, $q_j$ katsayıları rasyonel olan bir $q_1h_{i_1} + \dots + q_kh_{i_k}$ sonlu bileşimi olarak tek bir biçimde yazılır. Böyle bir tabana **Hamel tabanı** (Hamel basis) denir; adını, 1905'te bir tane kuran Georg Hamel'den alır [@hamel1905]. Kimse bir tanesini yazamaz. Varlığı seçim aksiyomuna dayanır: küme teorisyenleri, bu aksiyom olmadan $\mathbb{R}$'nin $\mathbb{Q}$ üzerinde hiç tabanı olmamasının tutarlı olduğunu göstermiştir [@moore1982].
:::

::: remark rem:fld-hamel-additive (f(x + y) = f(x) + f(y) denkleminin garip çözümleri)
Bir Hamel tabanının ünlü bir kullanımı vardır. Taban üzerindeki değerleriyle bir $\mathbb{Q}$-doğrusal $f \colon \mathbb{R} \to \mathbb{R}$ dönüşümü tanımlayın: $f(h_1) = 1$ ve $i \neq 1$ için $f(h_i) = 0$ (@thm:fld-free-on-basis bunu kesinleştirir). O zaman bütün gerçek $x$, $y$ için $f(x + y) = f(x) + f(y)$ olur. Ama $f$, $f(x) = cx$ biçiminde değildir, çünkü $f(1) = 1$ ve $f(\sqrt{2}) = 0$'dır ve @exr:fld-hamel-cauchy alıştırmasında $f$'nin hiçbir noktada sürekli olmadığı gösterilir.
:::

## Tümleyenler

$V$'nin bir $U$ alt uzayının tümleyeni, A1, Kısım 4.6'daki gibi $V = U \oplus W$ direkt toplamını veren bir $W$ alt uzayıdır. Sonlu boyutta tümleyen vardır ve aynısı her uzayda geçerlidir. $U$'nun bir $(u_j)$ tabanını alın, onu @thm:fld-basis-exists teoreminin 1. maddesiyle $V$'nin bir tabanına genişletin ve $W$ yeni vektörlerin germesi olsun. Ayrıntılar @exr:fld-complements alıştırmasında kontrol edilir. Tümleyen tek değildir: $\mathbb{R}^2$ içinde, $U$'nun kendisi dışındaki her doğru, $U$ doğrusunun bir tümleyenidir. Bölüm 2'de onun yerini tutan ve tek olan bir uzay bulunur: $V/U$ bölüm uzayı.

::: pitfall pit:fld-zorn-not-algorithm (Zorn lemması bir algoritma değildir)
@thm:fld-basis-exists teoreminin ispatı bir taban kurmaz. $F[x]$ için bir tanesini adıyla söyleyebiliriz: tek terimliler. $F^{\mathbb{N}}$ için, $\mathbb{Q}$ üzerinde $\mathbb{R}$ için ve $[0, 1]$ üzerindeki sürekli fonksiyonlar için kimse bir tanesini adıyla söyleyemez. Orada sonraki ciltlerin analizi başka araçlar kullanır: bileşimlerin limitleri, ortonormal tabanlar ve Fourier serileri.
:::

::: check chk:fld-zorn
1. $\{1, 2, 3\}$ kümesinin içerme ile sıralanmış alt kümeleri kümesinde $\{\{1\}, \{1, 2\}, \{1, 2, 3\}\}$ bir zincir midir? $\{\{1\}, \{2\}, \{1, 2\}\}$ bir zincir midir?
2. $\{(1, 1, 0)\}$ bağımsız kümesini $\mathbb{R}^3$'ün bir tabanına genişletin.
3. @thm:fld-basis-exists teoreminin ispatı, bir zincirin kümelerinin neden iç içe olmasını gerektirir? $\mathbb{R}^2$ içinde birleşimi bağımlı olan iki bağımsız küme bulun.
:::
