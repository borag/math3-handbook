---
title: Alıştırmalar
source: content/F8-model-theory/03-ultraproducts/exercises.md
source_hash: "e01b561f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ulpr-principal {level=1}
$U$, $i_0 \in I$'nın esas ultrafiltresi olsun. $[a] \mapsto a(i_0)$ dönüşümünün iyi tanımlı olduğunu ve $\prod_{i \in I} \mathfrak{M}_i / U$'dan $\mathfrak{M}_{i_0}$'a bir izomorfizma olduğunu gösterin.
:::

::: exercise exr:ulpr-characteristic {level=1}
$U$, asalların $P$ kümesi üzerinde bir ultrafiltre olsun.

1. Esas olanlar dahil her $U$ için $\prod_p \mathbb{F}_p / U$'nun karakteristiğini bulun.
2. $U$ esas olmasın. $\mathbb{K}$ içinde $[a] = 1/10$ olan bir $a$ fonksiyonu bulun ve 2, 3, 5, 7, 11 ve 13 asallarındaki değerlerini verin.
:::

::: exercise exr:ulpr-groups {level=1}
$n \geq 1$ olsun ve her $i \in I$ için $G_i$, tam olarak $n$ elemanlı bir grup olsun. $\prod_{i \in I} G_i / U$'nun tam olarak $n$ elemanlı bir grup olduğunu gösterin. Ne zaman devirlidir?
:::

::: exercise exr:ulpr-infinitely-small {level=1}
$\delta$ ve $\delta'$ sonsuz küçük olsun ve $x \in {}^*\mathbb{R}$ sonlu olsun.

1. $\delta + \delta'$, $\delta \delta'$ ve $x \delta$'nın sonsuz küçük olduğunu gösterin.
2. $x$ sonsuz küçük değilse $1/x$'in sonlu olduğunu gösterin.
3. $\delta / \delta'$'nün sonsuz küçük olabileceğini, standart kısmının $2$ olabileceğini ve sonlu olmayabileceğini üç örnekle gösterin.
:::

::: exercise exr:ulpr-few-factors {level=2}
$\mathfrak{N}_1, \dots, \mathfrak{N}_k$, her $\mathfrak{M}_i$ çarpanı bunlardan birine izomorf olacak biçimde yapılar olsun.

1. $\prod_{i \in I} \mathfrak{M}_i / U$'nun bir $\mathfrak{N}_j^I / U$ ultrakuvvetine izomorf olduğunu gösterin.
2. $\mathcal{L}$ sonlu olsun ve bütün $\mathfrak{M}_i$'lerin en çok $n$ elemanı olsun. Ultraçarpımın çarpanlarından birine izomorf olduğunu gösterin.
:::

::: exercise exr:ulpr-torsion {level=2}
Esas olmayan bir $U$ ile $H = \prod_{n \geq 1} (\mathbb{Z}/n) / U$ olsun. @ex:ulpr-no-axioms gereğince $H$'nin sonsuz mertebeli bir elemanı vardır.

1. $H$'nin mertebesi 2 olan bir elemanı ne zaman vardır?
2. $H$'nin her sonlu mertebeden bir elemanının olduğu bir $U$ ve sonlu mertebeli tek elemanın $0$ olduğu bir $U$ bulun.
:::

::: exercise exr:ulpr-natural-numbers {level=2}
$\mathfrak{M}$, $(\mathbb{N}, <)$ yapısının $\mathbb{N}$ üzerinde esas olmayan bir ultrafiltreye göre ultrakuvveti olsun.

1. $M \setminus \mathbb{N}$'nin her elemanının $\mathbb{N}$'nin tamamının üstünde olduğunu ve $M \setminus \mathbb{N}$'nin en küçük elemanı olmadığını gösterin. Demek ki $\mathfrak{M}$ iyi sıralı değildir.
2. $\mathbb{N}$'nin boş olmayan her alt kümesinin en küçük elemanı vardır. Łoś teoremi bunu neden $\mathfrak{M}$'ye taşımaz?
:::

::: exercise exr:ulpr-connected {level=2}
1. $P_n$, köşeleri $0, 1, \dots, n$ olan yol olsun. $P_n$ çizgelerinin $\mathbb{N}$ üzerinde esas olmayan bir ultrafiltreye göre bir ultraçarpımının bağlantılı olmadığını gösterin.
2. Bağlantılı olmayan çizgelerin sınıfının ultraçarpımlar altında kapalı olduğunu ve onun da aksiyomları olmadığını gösterin.
:::

::: exercise exr:ulpr-squares {level=2}
$U$ esas olmasın. Sıfırdan farklı karelerin $\mathbb{K}^\times$ içinde indeksi 2 olan bir alt grup oluşturduğunu gösterin. $-1$, $2$ ve $-2$ elemanlarından ya tam olarak birinin ya da üçünün de $\mathbb{K}$ içinde kare olduğu sonucunu çıkarın.
:::

::: exercise exr:ulpr-cubes {level=2}
$S$, $2$'nin $\mathbb{F}_p$ içinde bir küp olduğu $p$ asallarının kümesi olsun.

1. $2$'nin $\mathbb{K}$ içinde ancak ve ancak $S \in U$ ise bir küp olduğunu gösterin. 3, 5, 7 ve 31 asallarından hangileri $S$ içindedir?
2. $\mathbb{K}$'nin her elemanının bir küp olduğu, esas olmayan bir $U$ bulun.
:::

::: exercise exr:ulpr-limits {level=2}
$a \colon \mathbb{N} \to \mathbb{R}$ bir dizi ve $L \in \mathbb{R}$ olsun. Bir $N \in {}^*\mathbb{N}$ elemanına, $N \notin \mathbb{N}$ ise *sonsuz* denir.

1. $a_n \to L$ olmasının, ancak ve ancak her sonsuz $N$ için ${}^*a(N) \approx L$ ise geçerli olduğunu gösterin.
2. $a_n \to L$ ve $b_n \to M$ olsun. $a_n b_n \to LM$ olduğunu 1. maddeyle ispatlayın.
:::

::: exercise exr:ulpr-countably-incomplete {level=2}
1. Sayılabilir bir küme üzerinde esas olmayan her ultrafiltrenin sayılabilir tam olmayan olduğunu gösterin.
2. $U$, herhangi bir $I$ kümesi üzerinde bir ultrafiltre olsun. $U$'nun, ancak ve ancak her $n$ için $h^{-1}(n) \notin U$ olacak biçimde bir $h \colon I \to \mathbb{N}$ dönüşümü varsa sayılabilir tam olmayan olduğunu gösterin.
:::

::: exercise exr:ulpr-finite-order {level=2}
$A$, ilk ve son elemanı olan sonsuz bir doğrusal sıralama olsun. Son eleman dışındaki her elemanın bir sonraki elemanı ve ilk eleman dışındaki her elemanın bir önceki elemanı olduğunu varsayın. Örneğin $A$, $\mathbb{N}$'nin bir kopyası ile onun üstünde $\mathbb{N}$'nin ters çevrilmiş bir kopyası olsun.

1. $m \geq 2^n + 1$ olsun. $A$ ve $L_m$ üzerindeki $n$ turluk oyunu Kopyalayan'ın kazanmasını sağlayan bir strateji bulun (@thm:dfn-ef).
2. $A$'nın sözde sonlu olduğu sonucunu çıkarın ve $(\mathbb{N}, <)$ ile $(\mathbb{Q}, <)$ yapılarının ikisinin de sözde sonlu olmadığını gösterin.
:::

::: exercise exr:ulpr-no-countable-ultrapower {level=2}
$\mathfrak{M}$, sayılabilir bir dilde sayılabilir sonsuz bir yapı ve $U$, $\mathbb{N}$ üzerinde bir ultrafiltre olsun. Köşegen dönüşümünün örten olduğunu ya da $\mathfrak{M}^{\mathbb{N}} / U$'nun sayılamaz olduğunu gösterin. Sonra $\mathfrak{M}$'nin, sayılabilir ve $\mathfrak{M}$'den farklı olan bir elemanter genişlemesini bulun.
:::

::: exercise exr:ulpr-not-aleph-zero {level=3}
Sembolsüz dilde $\mathcal{C}$, boş olmayan ve $\lvert X \rvert \neq \aleph_0$ olan $X$ kümelerinin sınıfı olsun. $\mathcal{C}$'nin ultraçarpımlar ve izomorfizmalar altında kapalı olduğunu, elemanter denklik altında ise kapalı olmadığını gösterin. Bütün indis kümelerini ve bütün ultrafiltreleri ele alın.
:::

::: exercise exr:ulpr-frobenius {level=3}
Esas olmayan bir $U$ ile $L = \prod_p \overline{\mathbb{F}_p} / U$ olsun.

1. $\overline{\mathbb{F}_p}$ üzerindeki $x \mapsto x^p$ dönüşümlerinin, $L$'nin birim dönüşüm olmayan bir $\Phi$ otomorfizmasını verdiğini gösterin.
2. $\sigma$, $L$ cisminin, grafiği parametrelerle tanımlanabilir olan bir otomorfizması olsun. $\sigma$'nın birim dönüşüm olduğunu gösterin. Demek ki $x \mapsto x^p$ her çarpanda tanımlanabilir olduğu hâlde $\Phi$, $L$ cisminde tanımlanabilir değildir.

*İpucu.* $k$, parametrelerin ürettiği cismin $L$ içindeki cebirsel kapanışı olsun. $t \in L \setminus k$ için, $k$ üzerinde bir $r$ rasyonel fonksiyonuyla $\sigma(t) = r(t)$ olduğunu göstermek üzere $L$'nin $k(t)$ üzerindeki otomorfizmalarını kullanın. Sonra aynı $r$'nin bütün $t \in L \setminus k$ için işe yaradığını ve $r(X) = X$ olduğunu gösterin.
:::

::: exercise exr:ulpr-ax-isomorphic {level=4}
Karakteristiği 0 olan bir $K$ cismi için $\operatorname{Abs}(K)$, $K$'nin $\mathbb{Q}$ üzerinde cebirsel olan elemanlarının cismi olsun. Ax teoreminin şu biçimini ispatsız kullanın [@chatzidakis2009, (4.5)]: *karakteristiği 0 olan sözde sonlu $K$ ve $K'$ cisimleri, $\operatorname{Abs}(K) \cong \operatorname{Abs}(K')$ ise elemanter denktir.* $2^{\aleph_0} = \aleph_1$ olduğunu varsayın. $U$ ve $V$, $P$ üzerinde esas olmayan ultrafiltreler olsun; $\mathbb{K}_U = \prod_p \mathbb{F}_p / U$ ve $\mathbb{K}_V = \prod_p \mathbb{F}_p / V$ alın.

1. $\mathbb{K}_U \cong \mathbb{K}_V$ olmasının, ancak ve ancak $\operatorname{Abs}(\mathbb{K}_U) \cong \operatorname{Abs}(\mathbb{K}_V)$ ise geçerli olduğunu gösterin. @thm:ulpr-isomorphic-ch teoreminin ispatı, yapıların ultrakuvvet olduğunu nerede kullanır?
2. $f \in \mathbb{Z}[x]$ için $S_f$, $f$'nin $\mathbb{F}_p$ içinde bir kökü olan $p$ asallarının kümesi olsun. $\mathbb{K}_U \cong \mathbb{K}_V$ olmasının, ancak ve ancak her $f \in \mathbb{Z}[x]$ için $S_f \in U \iff S_f \in V$ ise geçerli olduğunu gösterin.

*İpucu.* 2. madde için $A$ ve $B$, $\mathbb{Q}$'nun cebirsel genişlemeleri olsun ve $A$ içinde kökü olan polinomlar, $B$ içinde kökü olan polinomlarla aynı olsun. Önce $\mathbb{Q}$'nun $A$ içindeki her sonlu genişlemesini, sonra $A$'nın tamamını $B$'ye gömün. $A$'nın kendisine bir gömmesi neden örtendir?
:::

::: exercise exr:ulpr-lean-infinite {level=2 lean=true}
Büyüklükleri artan sonlu kümelerin bir ultraçarpımının sonsuz olduğunu Lean'de ispatlayın. Şu ifadeden başlayın.

```lean
theorem ultraproduct_infinite {ι : Type*} (U : Ultrafilter ι) (M : ι → Type*)
    [∀ i, Finite (M i)] [∀ i, Nonempty (M i)]
    (h : ∀ n : ℕ, ∀ᶠ i in (U : Filter ι), n ≤ Nat.card (M i)) :
    Infinite ((U : Filter ι).Product M)
```

*İpucu.* Her $M_i$'yi `Language.empty` için bir yapı olarak görün. Mathlib'de cümleler için Łoś teoremi `Ultraproduct.sentence_realize`'dır ve `Sentence.realize_cardGe`, “en az $n$ eleman vardır” cümlesini ele alır.
:::

## Konuşalım

- İki öğrenci asallar üzerinde farklı $U$ ultrafiltreleri alıyor. $\mathbb{K}$ hakkındaki hangi cümlelerde uyuşurlar?
- Gittikçe uzayan döngülerin hiç döngüsü olmayan bir çizgeye nasıl götürdüğünü bir arkadaşınıza açıklayın.
- *Öğretin.* İki sayı listesinin bir ultraçarpımda eşit, tabloda ise farklı olabileceğini beş satırlık bir tabloyla gösterin.
- Proje: Sonlu çizgeler ya da sonlu gruplar hakkında bir teorem seçin. Onun hangi parçası bir ultraçarpımda ayakta kalır ve önermenin sonsuz biçimi ne söyler?
