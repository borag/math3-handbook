---
title: Denklik bağıntıları ve denklik sınıfları
source: content/F1-proofs/06-relations/03-equivalence-classes.md
source_hash: "8db165fb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dükkân çoraplarını renge göre ayırıyor. Alıcı için iki çorap, farklı nesneler olsalar bile aynı renkteyse “aynı”dır. “Aynı renkte olmak” bağıntısının üç özelliği vardır: her çorabın kendi rengi vardır, bağıntı iki yönlüdür ve $a$ çorabı $b$ ile, $b$ çorabı $c$ ile eşleşiyorsa $a$ çorabı $c$ ile de eşleşir. Bu üç özellik bir denklik bağıntısını tanımlar.

## Denklik bağıntıları

::: definition def:equivalence-relation (Denklik bağıntısı)
Bir $A$ kümesi üzerinde yansıyan, simetrik ve geçişken olan bir bağıntıya $A$ üzerinde **denklik bağıntısı** (equivalence relation) denir.
:::

::: lean def:equivalence-relation
:::

Denklik bağıntısı için çoğunlukla $a \sim b$ yazarız ve bunu “$a$, $b$'ye denktir” diye okuruz. Bağıntı, hangi elemanların “amacımız için aynı” olduğunu söyler ve öbür farkları unutur.

::: example ex:rel-equivalence-examples (Denklik bağıntıları)
1. Herhangi bir küme üzerinde eşitlik. Bu, en ince denklik bağıntısıdır: farklı hiçbir iki eleman denk değildir.
2. Bir insan kümesinde “aynı ayda doğmuş olmak”. Her insanın tek bir doğum ayı vardır ve iki insan, ayları aynıysa denktir.
3. $\mathbb{R}$ üzerinde “$\lvert x \rvert = \lvert y \rvert$”. Burada $x \sim y$, $y = x$ ya da $y = -x$ demektir.
4. Düzlemdeki doğrular kümesinde “paralel ya da aynı olmak”.
5. $a$ ve $b \neq 0$ tam sayı olmak üzere $\frac{a}{b}$ kesirlerinin kümesinde “$ad = bc$ ise $\frac{a}{b} \sim \frac{c}{d}$”. $\frac12$ ve $\frac24$ kesirleri denktir. Bunun bir denklik bağıntısı olduğu @exr:rel-rationals-quotient alıştırmasında ispatlanır.
:::

Örnek 2 ve 3 aynı biçimdedir: her elemana bir “etiket”, yani ay ya da mutlak değer verilir ve iki eleman etiketleri aynıysa denktir. Etiketlerin eşitliği yansıyan, simetrik ve geçişken olduğu için bu tür her bağıntı bir denklik bağıntısıdır. @exr:rel-kernel-equivalence alıştırması bunu fonksiyonlar hakkında bir önermeye dönüştürür.

## $n$ modülünde denklik

@fig:clock-mod-12 içindeki saat, en önemli örneği verir.

::: example ex:rel-congruence ($n$ modülünde denklik)
Bir $n$ pozitif tam sayısı sabitleyin. $a$ ve $b$ tam sayıları için, $n$ sayısı $a - b$ farkını bölüyorsa
$$ a \equiv b \pmod{n} $$
yazarız ve $a$, $n$ modülünde $b$'ye denktir deriz. Örneğin $14 - 2 = 12$ olduğu için $14 \equiv 2 \pmod{12}$, ve $-10 - 2 = -12$ olduğu için $-10 \equiv 2 \pmod{12}$. $n$ modülünde denklik, $\mathbb{Z}$ üzerinde bir denklik bağıntısıdır.

- Yansıyan: $a - a = 0 = n \cdot 0$.
- Simetrik: $a - b = nk$ ise $b - a = n(-k)$.
- Geçişken: $a - b = nk$ ve $b - c = nl$ ise $a - c = (a - b) + (b - c) = n(k + l)$.
:::

Bölüm 9 denklikleri ayrıntılı inceler. Burada yalnızca tanıma ve okuldan bir olguya ihtiyacımız var: her $a$ tam sayısının $n$'ye bölümünden kalan bir $r \in \{0, 1, \dots, n - 1\}$ vardır ve bir $q$ tam sayısı için $a = qn + r$ olur. O zaman $a - r = qn$ olduğundan $a \equiv r \pmod{n}$.

## Denklik sınıfları

::: definition def:equivalence-class (Denklik sınıfı)
$\sim$, bir $A$ kümesi üzerinde bir denklik bağıntısı ve $a \in A$ olsun. $a$'nın **denklik sınıfı** (equivalence class)
$$ [a] = \{x \in A : x \sim a\} $$
kümesidir, yani $a$'ya denk olan bütün elemanların kümesidir. $[a]$ kümesinin her elemanı bu sınıfın bir temsilcisidir.
:::

::: lean def:equivalence-class
:::

::: example ex:rel-classes-mod-3 (3 modülünde sınıflar)
$\mathbb{Z}$ üzerinde 3 modülünde denklik için üç sınıf vardır:
$$ \begin{aligned} [0] &= \{\dots, -6, -3, 0, 3, 6, \dots\}, \\ [1] &= \{\dots, -5, -2, 1, 4, 7, \dots\}, \\ [2] &= \{\dots, -4, -1, 2, 5, 8, \dots\}. \end{aligned} $$
Her tam sayı, 3'e bölümünden kalana göre bunlardan tek birinde yer alır. Bir sınıfın birçok adı vardır: 1, 4 ve $-2$ aynı sınıfın temsilcileri olduğundan $[1] = [4] = [-2]$.
:::

Örnek 2'deki insanlar için en çok on iki sınıf vardır, her ay için bir tane, ve bir sınıf yalnızca o ayda kimse doğmamışsa boştur. Ama bir denklik sınıfı hiçbir zaman boş değildir, çünkü $a \in [a]$. @fig:equivalence-classes içindeki resim, sonlu bir küme üzerindeki bir bağıntının sınıflarını gösterir.

::: figure fig:equivalence-classes {fig=f1-equivalence-classes width=0.55}
$\{1, \dots, 12\}$ kümesi ve “$a - b$, 4'ün katıdır” bağıntısı. Dört sınıf dört dilimdir. 5'in sınıfı boyalıdır: $\{1, 5, 9\}$ kümesidir ve 1 ile 9 onun başka temsilcileridir.
:::

Resim, iki sınıfın ya eşit ya da ayrık olduğunu düşündürür. Sınıflar hakkındaki ana olgu budur.

::: proposition prop:class-equal-or-disjoint (Sınıflar eşit ya da ayrıktır)
$\sim$, $A$ üzerinde bir denklik bağıntısı ve $a, b \in A$ olsun.

1. $a \in [a]$.
2. $[a] = [b]$ eşitliği ancak ve ancak $a \sim b$ ise sağlanır.
3. $[a] \cap [b] \neq \varnothing$ ise $[a] = [b]$.
:::

::: proof
1. Bağıntı yansıyan olduğundan $a \sim a$ ve $a \in [a]$.

2. $[a] = [b]$ olsun. Madde 1 gereğince $a \in [a] = [b]$, yani $a \sim b$.

Tersine, $a \sim b$ olsun. $[a] \subseteq [b]$ olduğunu ispatlayalım. $x \in [a]$ alalım. O zaman $x \sim a$ ve $a \sim b$ olur, geçişkenlikle $x \sim b$ bulunur ve $x \in [b]$ olur. Simetri gereğince $b \sim a$ olduğu için, $a$ ile $b$'nin yerleri değiştirilince aynı akıl yürütme $[b] \subseteq [a]$ verir. Dolayısıyla $[a] = [b]$.

3. $x \in [a] \cap [b]$ alalım. O zaman $x \sim a$ ve $x \sim b$ olur. Simetri gereğince $a \sim x$, geçişkenlik gereğince $a \sim b$ bulunur. Madde 2, $[a] = [b]$ sonucunu verir.
:::

::: lean prop:class-equal-or-disjoint
:::

İspat üç özelliğin her birini bir kez kullanır: yansıma madde 1'de, geçişkenlik ve simetri madde 2'de. Madde 2 en çok kullanacağınız kuraldır: iki sınıfın eşit olduğunu göstermek için iki temsilcinin denk olduğunu gösterin.

::: check chk:rel-equivalence
1. $\{-2, -1, 0, 1, 2\}$ kümesi üzerinde “$\lvert x \rvert = \lvert y \rvert$” bağıntısının sınıflarını sıralayın.
2. $17$, $-3$, $29$ ve $100$ tam sayılarından hangileri 12 modülünde $[5]$ sınıfında yer alır?
3. $\mathbb{Z}$ üzerinde $a \sim b$, “$a - b$ çifttir” anlamına gelsin. Kaç sınıf vardır ve bunlar nelerdir?
:::
