---
title: Sonsuzluk ve değiştirme
source: content/F3-set-theory/01-paradoxes-axioms/05-zfc-infinity-replacement.md
source_hash: "7d1cc682"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 1.3 ve 1.4'teki aksiyomların $\emptyset$'den verdiği her küme sonludur. Çiftleme, birleşim ve kuvvet kümesi sonlu kümeleri sonlu kümelere götürür, ayırma ise kümeleri küçültür. Bu yüzden bu aksiyomların hiçbiri sonsuz bir küme vermez ve Kısım 1.7 veremeyeceklerini gösterir. Bu kısım iki aksiyom ekler. Sonsuzluk aksiyomu bir sonsuz küme verir. Değiştirme aksiyomu, bir kümenin bir formülle tanımlanan herhangi bir fonksiyon altındaki görüntüsünü verir.

## Tümevarımsal kümeler ve sonsuzluk

Bir $x$ kümesi için $S(x) = x \cup \{x\}$ olsun. Bu, $x$'in *ardılıdır*. Çiftleme ve birleşim aksiyomları gereğince bir kümedir. $\emptyset$'den başlayınca ardıl şunları verir:
$$ \emptyset, \quad S(\emptyset) = \{\emptyset\}, \quad S(\{\emptyset\}) = \{\emptyset, \{\emptyset\}\}, \quad \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}, \quad \dots $$
Bu kümelerin $0, 1, 2, 3, \dots$ elemanı vardır. Bölüm 2 bunları $n + 1 = S(n)$ olacak biçimde $0, 1, 2, 3, \dots$ doğal sayıları yapar.

::: definition def:zfc-inductive (Tümevarımsal küme)
$\emptyset \in I$ ise ve her $x \in I$ için $S(x) \in I$ ise $I$ kümesine **tümevarımsal küme** (inductive set) denir.
:::

::: lean def:zfc-inductive
:::

Tümevarımsal bir küme $\emptyset$, $S(\emptyset)$, $S(S(\emptyset))$ ve bunun gibi kümeleri içerir. Bu kümelerin hepsi birbirinden farklıdır (@exr:zfc-successors-differ), bu yüzden tümevarımsal bir küme sonsuzdur. Şimdiye kadarki aksiyomların hiçbiri böyle bir kümenin var olduğunu söylemez.

::: definition def:zfc-infinity (Sonsuzluk aksiyomu)
Aşağıdaki **sonsuzluk aksiyomu** (axiom of infinity), tümevarımsal bir kümenin var olduğunu söyler:
$$ \exists I \, \bigl( \emptyset \in I \wedge \forall x \, (x \in I \to S(x) \in I) \bigr) . $$
:::

::: lean def:zfc-infinity
:::

Formülde $\emptyset \in I$, $\exists e \, (e \in I \wedge \forall z \, \neg (z \in e))$ yerine, $S(x) \in I$ ise aynı türden bir formül yerine yazılmıştır. Tümevarımsal bir kümenin, $\emptyset, S(\emptyset), \dots$ kümelerinden başka elemanları da olabilir. En küçük tümevarımsal kümenin başka elemanı yoktur. Bu küme, bütün tümevarımsal kümelerin kesişimidir ve @prop:zfc-intersection-set gereğince bir kümedir: tümevarımsal bir $I$ kümesi seçin; o zaman $\omega$ şu kümedir:
$$ \omega = \{x \in I : x \in J \text{ şu tümevarımsal kümelerin her biri için: } J\} . $$
Bölüm 2, $\omega$'nın tümevarımsal olduğunu, her tümevarımsal kümenin içinde yer aldığını ve tümevarım ilkesiyle birlikte F1'deki $\mathbb{N}$ kümesi olduğunu ispatlar. Burada yalnızca var olması bize yeter.

## Değiştirme

$A$ bir küme olsun. $F$ de bir $\psi(x, y)$ formülüyle verilen bir sınıf fonksiyonu olsun. Bu formül için şu doğru olsun: her $x \in A$ için $\psi(x, y)$ koşulunu sağlayan tek bir $y$ vardır. Bu $y$'yi $F(x)$ ile gösteririz. $F[A] = \{F(x) : x \in A\}$ görüntüsü bir küme midir? Şimdiye kadarki aksiyomlar bunu söylemez. Ayırma, bütün $F(x)$ değerlerini içeren bir küme ister ve böyle bir küme veren hiçbir şey yoktur.

::: definition def:zfc-replacement (Değiştirme aksiyom şeması)
$B$'nin serbest olmadığı her $\psi(x, y, p_1, \dots, p_k)$ formülü için bir aksiyom içeren şemaya **değiştirme aksiyom şeması** (axiom schema of replacement) denir. Bu aksiyom şunu söyler: her $p_1, \dots, p_k$ ve $A$ için, her $x \in A$ elemanının $\psi(x, y, p_1, \dots, p_k)$ koşulunu sağlayan tek bir $y$'si varsa, her $x \in A$ için bu $y$'yi içeren bir $B$ kümesi vardır.
:::

::: lean def:zfc-replacement
:::

Ayırma ile birlikte $B$, $F[A] = \{y \in B : \exists x \in A \; \psi(x, y)\}$ görüntüsünü verir. Demek ki değiştirme şunu söyler: bir kümenin bir sınıf fonksiyonu altındaki görüntüsü bir kümedir. $A$'nın her $x$ elemanının yerine $F(x)$ koyarsınız ve sonuç yine bir kümedir. @fig:zfc-replacement içindeki resim bunu gösterir.

::: figure fig:zfc-replacement {fig=f3-zfc-replacement width=0.9}
Değiştirme. Bir formülle verilen $F$ sınıf fonksiyonu, soldaki $A$ kümesinin her elemanını sağdaki $\mathbf{V}$ sınıfında bir kümeye gönderir. Değerler, bir sınırla çizilen $F[A]$ kümesini oluşturur. $A$'nın iki elemanı aynı değere sahip olabilir, bu yüzden $F[A]$'nın eleman sayısı $A$'dan az olabilir ama hiçbir zaman fazla olmaz.
:::

::: example ex:zfc-replacement-tower (Değiştirmeye ihtiyaç duyan bir küme)
$F(0) = \omega$ ve her $n \in \omega$ için $F(n + 1) = \mathcal{P}(F(n))$ olsun. Değiştirme aksiyomu gereğince $\{\omega, \mathcal{P}(\omega), \mathcal{P}(\mathcal{P}(\omega)), \dots\}$ görüntüsü bir kümedir ve onun birleşimi, her $\mathcal{P}^n(\omega)$'dan daha büyük bir kümedir. Değiştirmeyi kullanmak için “$y = F(n)$” diyen bir $\psi(n, y)$ formülüne ihtiyacımız var. Bölüm 2 bunu özyineleme teoremiyle yazar: tanım kümesi $S(n)$ olan, $f(0) = \omega$ olan, her $k < n$ için $f(k + 1) = \mathcal{P}(f(k))$ olan ve $f(n) = y$ olan bir $f$ fonksiyonu varsa $y = F(n)$ olur. Değiştirme olmadan Zermelo'nun aksiyomları bu kümenin var olduğunu ispatlamaz (@exr:zfc-fraenkel).
:::

Değiştirme, ZFC içindeki F harfinin temsil ettiği aksiyomdur. Ayrıca daha önceki iki aksiyomu da içerir.

::: proposition prop:zfc-replacement-separation (Değiştirmeden ayırma)
Her ayırma aksiyomu, değiştirme aksiyomlarından ve $\emptyset$'nin varlığından çıkar.
:::

::: proof
$A$ bir küme, $\varphi(x)$ de bir formül olsun. Hiçbir $x \in A$ elemanı $\varphi$'yi sağlamıyorsa $\{x \in A : \varphi(x)\} = \emptyset$ olur. Aksi hâlde $\varphi(a)$ koşulunu sağlayan bir $a \in A$ seçin ve $\psi$ şu formül olsun:
$$ \psi(x, y) \;=\; (\varphi(x) \wedge y = x) \vee (\neg \varphi(x) \wedge y = a) . $$
Her $x \in A$ için böyle tek bir $y$ vardır: $\varphi(x)$ ise kümenin kendisi olan $x$, değilse $a$. Yani $\psi$, $A$ üzerinde bir $F$ sınıf fonksiyonu tanımlar. Görüntüsü $F[A]$, $\varphi(x)$ olan her $x \in A$ elemanını ve yine $\varphi$'yi sağlayan $a$ değerini içerir. Başka hiçbir şey içermez. Dolayısıyla $F[A] = \{x \in A : \varphi(x)\}$ olur ve bu, değiştirme aksiyomu gereğince bir kümedir.
:::

::: lean prop:zfc-replacement-separation
:::

::: proposition prop:zfc-pairing-from-replacement (Değiştirmeden çiftleme)
Çiftleme aksiyomu, değiştirme ve kuvvet kümesi aksiyomlarından ve $\emptyset$'nin varlığından çıkar.
:::

::: proof
$\mathcal{P}(\mathcal{P}(\emptyset)) = \{\emptyset, \{\emptyset\}\}$ kümesinin iki elemanı vardır. $a$ ve $b$ iki küme olsun ve $\psi(x, y)$, $(x = \emptyset \wedge y = a) \vee (x \ne \emptyset \wedge y = b)$ olsun. Bu formül, $\{\emptyset, \{\emptyset\}\}$ üzerinde $a$ ve $b$ değerlerini alan bir sınıf fonksiyonu tanımlar, bu yüzden değiştirme aksiyomu gereğince $\{a, b\}$ bir kümedir.
:::

::: lean prop:zfc-pairing-from-replacement
:::

Demek ki değiştirmeye sahip olduktan sonra ayırma ve çiftlemeyi aksiyom olarak almaya gerek yoktur. Çoğu kitap bunları korur, çünkü kullanımları kolaydır ve teorinin her parçasının ne yaptığını gösterirler. @fig:zfc-axiom-map içindeki resim, hangi aksiyomların hangilerini ispatladığını gösterir.

::: figure fig:zfc-axiom-map {fig=f3-zfc-axiom-map width=0.9}
Hangi aksiyomlar hangilerini ispatlar. Bir aksiyom grubundan bir aksiyoma giden ok, grubun o aksiyomu ispatladığını söyler. Boş küme ile değiştirme ayırmayı, kuvvet kümesi ile değiştirme çiftlemeyi ispatlar. Herhangi bir küme ile ayırma boş kümeyi ispatlar. Sonsuzluk ve birleşim, diğerlerinden çıkmaz.
:::

::: check chk:zfc-infinity-replacement
1. $S(S(S(\emptyset)))$ kümesini açık biçimde yazın ve elemanlarını sayın.
2. $\{\emptyset, \{\emptyset\}\}$ kümesi tümevarımsal mıdır? Bir gerekçe verin.
3. $F(x) = \{x\}$ olsun. $F[\{\emptyset, \{\emptyset\}\}]$ nedir? Bunun için değiştirme gerekir mi, yoksa çiftleme ve birleşim yeter mi?
:::
