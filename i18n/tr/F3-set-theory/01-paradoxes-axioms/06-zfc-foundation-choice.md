---
title: Temel aksiyomu ve seçim
source: content/F3-set-theory/01-paradoxes-axioms/06-zfc-foundation-choice.md
source_hash: "8c47770a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki aksiyom kaldı. Temel aksiyomu, elemanlık bağıntısının sonsuz azalan zincirleri olmadığını, tek bir formülün ifade edebileceği bir biçimde söyler. Seçim aksiyomu, boş olmayan kümelerden oluşan bir ailenin, her kümeden bir eleman seçen bir fonksiyonu olduğunu söyler. Bunlarla ZFC aksiyomlarının listesi tamamlanır.

## Temel aksiyomu

$x$ boş olmayan bir küme olsun. $y \in x$ elemanı, $x$'in hiçbir elemanı $y$'nin elemanı değilse, yani $y \cap x = \emptyset$ ise $x$ içinde *$\in$-minimal* elemandır. Örneğin $\emptyset$, onu içeren her kümede $\in$-minimaldir. $\{\emptyset\}$ ise $\{\{\emptyset\}, \{\{\emptyset\}\}\}$ içinde $\in$-minimaldir.

::: definition def:zfc-foundation (Temel aksiyomu)
Aşağıdaki **temel aksiyomu** (axiom of foundation), boş olmayan her kümenin bir $\in$-minimal elemanı olduğunu söyler:
$$ \forall x \, \bigl( x \ne \emptyset \to \exists y \, (y \in x \wedge y \cap x = \emptyset) \bigr) . $$
Buna düzenlilik aksiyomu da denir.
:::

::: lean def:zfc-foundation
:::

Bu, F1'deki iyi sıralama ilkesiyle (@thm:well-ordering) aynıdır; yalnızca $<$ yerine $\in$ vardır: boş olmayan her kümenin, küme içinde altında hiçbir şey bulunmayan bir elemanı vardır. @fig:zfc-foundation içindeki resim bir kümeyi ve onun $\in$-minimal elemanlarını gösterir. Temel aksiyomu, $\in$-minimal elemanın tek olduğunu söylemez. Bir kümenin birkaç $\in$-minimal elemanı olabilir.

::: figure fig:zfc-foundation {fig=f3-zfc-foundation width=0.9}
Temel aksiyomu. Solda, $a \in b$ olduğunda $a$'dan $b$'ye bir ok çizilen $x = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$ kümesi var. $\emptyset$ elemanına $x$'ten giren bir ok yoktur, bu yüzden $\in$-minimaldir. Sağda $a \in b \in a$ döngüsü var. Temel aksiyomu bunu yasaklar: $\{a, b\}$ kümesinin $\in$-minimal elemanı yoktur.
:::

::: theorem thm:zfc-no-self-member (Hiçbir küme kendisinin elemanı değildir)
Temel aksiyomunu kabul edin. O zaman:

1. $a \in a$ koşulunu sağlayan bir $a$ kümesi yoktur;
2. $a \in b$ ve $b \in a$ koşullarını sağlayan $a, b$ kümeleri yoktur.
:::

::: proof
1. $a \in a$ olan bir $a$ kümesi alalım. $\{a\}$ kümesi boş değildir, bu yüzden temel aksiyomu gereğince $y \cap \{a\} = \emptyset$ olan bir $y$ elemanı vardır. Tek eleman $y = a$'dır. Ama $a \in a \cap \{a\}$ olduğundan $a \cap \{a\} \ne \emptyset$ olur ve bu bir çelişkidir.
2. $a \in b$ ve $b \in a$ olsun. Temel aksiyomunu $\{a, b\}$ kümesine uygulayalım ve $y$ bir $\in$-minimal eleman olsun. $y = a$ ise $b \in a \cap \{a, b\}$ olur. $y = b$ ise $a \in b \cap \{a, b\}$ olur. İkisi de çelişkidir.
:::

::: lean thm:zfc-no-self-member
:::

Aynı argüman her sonlu $a_1 \in a_2 \in \dots \in a_n \in a_1$ döngüsünü de yasaklar (@exr:zfc-no-loops). Sonsuz azalan $\dots \in a_2 \in a_1 \in a_0$ zincirini de yasaklar: $\{a_0, a_1, a_2, \dots\}$, $\omega$ üzerinde değiştirme aksiyomu gereğince bir kümedir ve $\in$-minimal elemanı yoktur. Ters yönde, seçim aksiyomuyla, sonsuz azalan zinciri olmayan bir kümenin bir $\in$-minimal elemanı vardır. Yani temel aksiyomu, $\in$ boyunca her inişin sonlu sayıda adımdan sonra bittiğini söyler. Bölüm 4 bunu iyi temelli bağıntılar hakkında bir teorem olarak kesinleştirir. Bölüm 10 ise her kümenin kümülatif hiyerarşinin bir $V_\alpha$ düzeyinde olduğunu ispatlar.

::: pitfall
Temel aksiyomu kümelerin var olduğunu ispatlamaya yardım etmez. Kullanımı tersinedir: $a = \{a\}$ gibi kümeleri dışarıda bırakır. Küme teorisi dışındaki sıradan matematiğin hiçbir teoremi ona ihtiyaç duymaz. Onu tutarız, çünkü kümeler evrenini tarif etmeyi kolaylaştırır: her küme, $\emptyset$'den başlayarak aşamalar hâlinde kurulur. Temel aksiyomu olmadan da diğer aksiyomlar $a = \{a\}$ gibi kümelerle tutarlıdır. Bu tür kümelerin incelenmesi küme teorisinin ayrı bir dalıdır.
:::

## Seçim

::: definition def:zfc-choice (Seçim aksiyomu)
Şu aksiyoma **seçim aksiyomu** (axiom of choice) denir: boş olmayan kümelerden oluşan her $\mathcal{F}$ kümesi için, tanım kümesi $\mathcal{F}$ olan ve her $X \in \mathcal{F}$ için $f(X) \in X$ koşulunu sağlayan bir $f$ fonksiyonu vardır. Böyle bir $f$'ye $\mathcal{F}$ için bir *seçim fonksiyonu* denir.
:::

::: lean def:zfc-choice
:::

$\mathcal{F}$ sonluysa aksiyoma ihtiyacımız yoktur: kümelerin sayısı üzerinde tümevarımla her küme için bir seçim yapmak fonksiyonu verir. $\mathcal{F}$ içindeki her küme doğal sayılardan oluşan bir kümeyse yine aksiyoma ihtiyacımız yoktur: $f(X)$ olarak $X$'in en küçük elemanını alın. Aksiyom, bir eleman seçmek için kuralı olmayan sonsuz aileler için gereklidir. Standart bir örnek, sonsuz sayıda çorap çiftinden her çiftten bir çorap seçmektir; burada bir çiftin iki çorabı birbirinin aynıdır.

Seçim, diğer aksiyomlardan bir bakımdan farklıdır. Küme veren diğer aksiyomlar kümenin ne olduğunu söyler: ayırma $\{x \in A : \varphi(x)\}$ kümesini, birleşim $\bigcup A$ kümesini verir ve böyle devam eder. Seçim bir fonksiyonun var olduğunu söyler ama hangisi olduğunu söylemez. Zermelo 1904'te her kümenin iyi sıralanabileceğini ispatlamak için bu aksiyomu kullandıktan sonra aksiyom bir tartışma konusu oldu [@zermelo1904]. Bölüm 7, seçimin iyi sıralama teoremine ve Zorn lemmasına denk olduğunu ispatlar ve ona bağlı olan cebir ve analiz sonuçlarını verir.

## ZFC aksiyomları

::: definition def:zfc-zfc (ZFC)
$\{\in\}$ dilinde şu aksiyomları olan teoriye **ZFC** denir: genişleme, ayırma (bir şema), çiftleme, birleşim, kuvvet kümesi, sonsuzluk, değiştirme (bir şema), temel ve seçim. ZF teorisi, seçim aksiyomu çıkarılmış ZFC'dir.
:::

::: lean def:zfc-zfc
:::

Harfler Zermelo, Fraenkel ve seçim (choice) içindir. Tablo aksiyomları ve her birinin ne verdiğini listeler.

| Aksiyom | Verdiği |
| --- | --- |
| Genişleme | Aynı elemanlara sahip kümeler eşittir |
| Ayırma | $\{x \in A : \varphi(x)\}$ |
| Çiftleme | $\{a, b\}$ |
| Birleşim | $\bigcup A$ |
| Kuvvet kümesi | $\mathcal{P}(A)$ |
| Sonsuzluk | Bir tümevarımsal küme ve dolayısıyla $\omega$ |
| Değiştirme | Bir sınıf fonksiyonu $F$ için $F[A]$ |
| Temel | Boş olmayan her kümenin bir $\in$-minimal elemanı vardır |
| Seçim | Boş olmayan kümelerden oluşan her küme için bir seçim fonksiyonu |

ZFC, matematiğin olağan temelidir. Bu cildin geri kalanı sayı sistemlerini, ordinalleri ve kardinalleri onun içinde kurar. Gödel'in ikinci eksiklik teoremine göre ZFC tutarlıysa, ZFC kendisinin tutarlı olduğunu ispatlayamaz. Yani ZFC'nin çelişkisiz olduğunu ZFC içinde ispatlayamayız. Yapabileceğimiz şey, Kısım 1.1'deki paradoksların onda ortaya çıkmadığını ve parçalarının birbirine göre tutarlı olduğunu göstermektir. Kısım 1.7 bir örnek verir: sonsuzluk dışındaki aksiyomların, sonlu kümelerden oluşan bir modeli vardır.

::: check chk:zfc-foundation-choice
1. $\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\}$ kümesinin bütün $\in$-minimal elemanlarını bulun.
2. Temel aksiyomu altında $\{a, \{a\}\}$ neden hiçbir zaman $a$'ya eşit olmaz?
3. $\omega$'nın boş olmayan bütün alt kümelerinin kümesi için, seçim aksiyomunu kullanmayan bir seçim fonksiyonu verin.
:::
