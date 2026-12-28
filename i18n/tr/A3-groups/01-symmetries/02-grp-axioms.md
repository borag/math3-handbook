---
title: Aksiyomlar
source: content/A3-groups/01-symmetries/02-grp-axioms.md
source_hash: "017fb66f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üçgen tablosunun dört kuralı, iki elemanı birleştirmenin bir yolu bulunan her küme için anlamlıdır. Bu kısım onları aksiyom olarak ifade eder, ilk sonuçları verir ve çok çarpanlı bir çarpımın parantez gerektirmediğini gösterir.

## Gruplar

::: definition def:grp-binary-operation (İkili işlem)
Bir $G$ kümesi üzerinde **ikili işlem** (binary operation), $G \times G \to G$ biçiminde bir fonksiyondur. Bu fonksiyonun $(a, b)$ ikilisindeki değerini $ab$ diye yazarız. Başka bir sembol yaygınsa $a \cdot b$, $a + b$ ya da $a \circ b$ yazarız.
:::

::: lean def:grp-binary-operation
:::

İkili işlem, F1'deki Kartezyen çarpım üzerinde bir fonksiyondur. Bu yüzden her sıralı ikili için tek bir değer verir ve değer $G$ içinde yer alır. Toplama ve çarpma $\mathbb{Z}$ üzerinde ikili işlemlerdir. Bileşke de bir şeklin simetrileri üzerinde bir ikili işlemdir. Çıkarma $\mathbb{Z}$ üzerinde bir ikili işlemdir ama doğal sayılar üzerinde değildir, çünkü $2 - 3$ bir doğal sayı değildir. Bölme $\mathbb{Q}$ üzerinde bir ikili işlem değildir, çünkü $1/0$ değer almaz.

::: definition def:grp-group (Grup)
Bir ikili işlemle birlikte verilen bir $G$ kümesi aşağıdaki özellikleri sağlıyorsa $G$'ye bir **grup** (group) denir:

1. (birleşme) $G$ içindeki her $a, b, c$ için $(ab)c = a(bc)$;
2. (birim eleman) $G$ içinde, öyle bir $e$ elemanı vardır ki $G$ içindeki her $a$ için $ea = a = ae$ olur;
3. (ters elemanlar) $G$ içindeki her $a$ için, $G$ içinde $ab = e = ba$ olacak şekilde bir $b$ elemanı vardır.
:::

::: lean def:grp-group
:::

Kapalılık, ikili işlemin tanımının bir parçasıdır: $ab$ çarpımı $G$ içinde yer alır. İşlemi olan bir kümenin grup olup olmadığını test ederken önce kapalılığı test edin. $e$ elemanı grubun [birim eleman]{.idx}ıdır, üçüncü kuraldaki $b$ elemanı ise $a$'nın bir [ters]{.idx}idir.

::: definition def:grp-abelian (Değişmeli grup)
Bir $G$ grubunda, $G$ içindeki her $a$ ve $b$ için $ab = ba$ ise $G$'ye **değişmeli grup** (abelian group) denir.
:::

::: lean def:grp-abelian
:::

Değişmeli gruplar adlarını Niels Henrik Abel'den alır. Değişmeli bir grupta işlemi çoğu kez $a + b$, birim elemanı $0$, $a$'nın tersini de $-a$ diye yazarız. Toplama altında tam sayılar değişmeli bir grup oluşturur. Bir üçgenin altı simetrisi değişmeli olmayan bir grup oluşturur, çünkü $rs \neq sr$.

::: definition def:grp-group-order (Grubun mertebesi)
Bir $G$ grubunun elemanlarının sayısına $G$'nin **mertebe**si (order) denir ve bu sayı $|G|$ ile yazılır. Mertebesi sonlu olan grup sonludur, değilse sonsuzdur.
:::

::: lean def:grp-group-order
:::

Bir karenin simetrileri 8 mertebeli bir grup, bir üçgeninkiler 6 mertebeli bir grup, bir kar tanesininkiler de 12 mertebeli bir grup oluşturur. Toplama altında tam sayılar sonsuz bir grup oluşturur.

## Sonlu bir grubun tablosu

::: definition def:grp-cayley-table (Cayley tablosu)
$G$, $g_1, \dots, g_n$ elemanlarına sahip sonlu bir grup olsun. $G$'nin **Cayley tablosu** (Cayley table), $n$ satırlı ve $n$ sütunlu kare bir dizilimdir. Bu dizilimde $i$ satırı ile $j$ sütununun kesiştiği eleman $g_i g_j$ çarpımıdır.
:::

::: lean def:grp-cayley-table
:::

@fig:grp-triangle-table içindeki tablo, bir üçgenin altı simetrisinin Cayley tablosudur. Bir Cayley tablosu grubun tamamını içerir: her çarpım tablodan okunabilir. Aşağıda her elemanın her satırda yalnızca bir kez, her sütunda da yalnızca bir kez göründüğünü ispatlayacağız. Bu özelliğe sahip kare dizilime [Latin karesi]{.idx} denir. Birleşme özelliğini tabloda görmek daha zordur, çünkü her seferinde üç elemanı ilişkilendirir.

## İlk sonuçlar

::: proposition prop:grp-unique-identity (Birim eleman ve ters elemanlar tektir)
Bir grubun tek bir birim elemanı vardır. Bir grubun her $a$ elemanının tek bir tersi vardır ve bu $a^{-1}$ ile yazılır.
:::

::: proof
$e$ ve $e'$ ikisi de birim eleman olsun. O zaman $e'$ birim eleman olduğu için $e = ee'$ olur ve $e$ birim eleman olduğu için $ee' = e'$ olur. Yani $e = e'$.

$b$ ve $c$ ikisi de $a$'nın tersi olsun. O zaman şunu buluruz:
$$ b = be = b(ac) = (ba)c = ec = c , $$
burada üçüncü adım birleşme özelliğidir.
:::

::: lean prop:grp-unique-identity
:::

$+$ ile yazılan değişmeli bir grupta $a$'nın tersi $-a$'dır ve $a + (-b)$ yerine $a - b$ yazarız.

::: proposition prop:grp-cancellation (Sadeleştirme)
$a$, $b$, $c$ bir grubun elemanları olsun. $ab = ac$ ise $b = c$ olur. $ba = ca$ ise $b = c$ olur. Her $a$ ve $b$ için $ax = b$ denkleminin tek bir çözümü vardır: $x = a^{-1}b$. $ya = b$ denkleminin de tek bir çözümü vardır: $y = ba^{-1}$.
:::

::: proof
$ab = ac$ eşitliğini soldan $a^{-1}$ ile çarpalım. O zaman $a^{-1}(ab) = a^{-1}(ac)$ olur, birleşme özelliğiyle $(a^{-1}a)b = (a^{-1}a)c$ olur ve $b = c$ bulunur. Sağdan sadeleştirme de aynıdır, yalnızca $a^{-1}$ sağdan çarpılır. $x = a^{-1}b$ elemanı $ax = b$ denklemini çözer, çünkü $a(a^{-1}b) = (aa^{-1})b = b$. $x'$ başka bir çözüm ise $ax = ax'$ olur ve sadeleştirmeyle $x = x'$ bulunur. $ya = b$ denklemi de tarafları değiştirerek aynı biçimde çözülür.
:::

::: lean prop:grp-cancellation
:::

Bu önerme Latin karesini açıklar. Cayley tablosunda $a$'nın satırı, her $g$ için $ag$ çarpımlarını sıralar. Bunlardan ikisi eşit olsaydı, sadeleştirme o iki $g$'yi eşit yapardı. Böylece satırdaki $n$ eleman birbirinden farklıdır ve her eleman bir kez görünür. Aynısı sütunlar için de geçerlidir.

::: pitfall pit:grp-no-division
Değişmeli olmayan bir grupta $b/a$ yazmayın. $ax = b$ denkleminin çözümü $a^{-1}b$, $ya = b$ denkleminin çözümü $ba^{-1}$'dir ve bu ikisi farklı olabilir. Üçgen grubunda $a = r$ ve $b = s$ alın. O zaman $r^{-1}s = r^2 s$ olur, oysa $sr^{-1} = sr^2 = rs$ olur.
:::

::: proposition prop:grp-inverse-of-product (Bir çarpımın tersi)
Bir grubun $a$ ve $b$ elemanları için $(ab)^{-1} = b^{-1}a^{-1}$ ve $(a^{-1})^{-1} = a$.
:::

::: proof
$b^{-1}a^{-1}$ elemanının $ab$'nin tersi olduğunu kontrol edelim:
$$ (ab)(b^{-1}a^{-1}) = a(bb^{-1})a^{-1} = aea^{-1} = e , $$
ve aynı biçimde $(b^{-1}a^{-1})(ab) = e$ olur. @prop:grp-unique-identity gereğince bu eleman tersidir. $a^{-1}a = e = aa^{-1}$ eşitlikleri $a$'nın $a^{-1}$'in bir tersi olduğunu söyler, yani $(a^{-1})^{-1} = a$.
:::

::: lean prop:grp-inverse-of-product
:::

Çarpanların sırası, çorap ve ayakkabıda olduğu gibi tersine döner: önce çorabı, sonra ayakkabıyı giyersiniz ve önce ayakkabıyı çıkarırsınız. Fonksiyonlar için bu, F1'deki bileşkenin tersi kuralıdır (@prop:fun-inverse-composite).

## Çok çarpanlı çarpımlar

Birleşme özelliği üç çarpandan söz eder. Dört çarpanla parantezleri yerleştirmenin beş yolu vardır:
$$ ((ab)c)d, \quad (a(bc))d, \quad (ab)(cd), \quad a((bc)d), \quad a(b(cd)) . $$
Birleşme özelliğinin iki kez kullanılması bunların her birini herhangi bir ötekine çevirir. $n$ çarpan için, her durumu ayrı ayrı kontrol etmeden aynı sonucu istiyoruz. $a_1, \dots, a_n$ elemanlarının [standart çarpım]{.idx}ını şöyle tanımlayalım:
$$ [a_1] = a_1, \qquad [a_1 a_2 \cdots a_n] = a_1 [a_2 \cdots a_n] \quad (n \geq 2) , $$
böylece $[abcd] = a(b(cd))$ olur.

::: proposition prop:grp-general-associativity (Genel birleşme)
Birleşme özelliği olan bir ikili işleme sahip bir kümede, $a_1 a_2 \cdots a_n$ çarpımına parantez yerleştirmenin her yolu $[a_1 a_2 \cdots a_n]$ standart çarpımını verir.
:::

::: proof
Önce $k \geq 1$ üzerinde tümevarımla şunu ispatlayalım:
$$ [a_1 \cdots a_k][a_{k+1} \cdots a_n] = [a_1 \cdots a_n] \quad \text{şu değerler için: } n > k \text{ ve her } a_i . $$ {#eq:grp-split}
$k = 1$ için bu tanımın kendisidir. $k \geq 2$ için tanım ve birleşme özelliğiyle şunu buluruz:
$$ [a_1 \cdots a_k][a_{k+1} \cdots a_n] = (a_1 [a_2 \cdots a_k])[a_{k+1} \cdots a_n] = a_1 ([a_2 \cdots a_k][a_{k+1} \cdots a_n]) , $$
$k - 1$ durumu, $a_2, \dots, a_n$ olan $n - 1$ çarpana uygulanınca son parantez $[a_2 \cdots a_n]$ olur ve $a_1 [a_2 \cdots a_n] = [a_1 \cdots a_n]$.

Şimdi önermeyi $n$ üzerinde güçlü tümevarımla ispatlayalım (@thm:strong-induction). $n \leq 2$ için parantez yerleştirmenin tek bir yolu vardır. $n \geq 3$ için parantezli bir çarpımın en dıştaki bir çarpması vardır, yani çarpım $XY$ biçimindedir. Burada $1 \leq k < n$ olan bir $k$ için $X$, $a_1, \dots, a_k$ elemanlarının parantezli bir çarpımı, $Y$ ise $a_{k+1}, \dots, a_n$ elemanlarının parantezli bir çarpımıdır. İkisinin de $n$'den az çarpanı vardır, bu yüzden tümevarım hipotezine göre $X = [a_1 \cdots a_k]$ ve $Y = [a_{k+1} \cdots a_n]$ olur. @eq:grp-split eşitliğinden $XY = [a_1 \cdots a_n]$.
:::

::: lean prop:grp-general-associativity
:::

Bundan sonra çok çarpanlı çarpımları parantezsiz yazacağız. Grup değişmeli değilse çarpanların sırası yine de önemlidir. Değişmeli bir grupta $n$ çarpanlı bir çarpım, çarpanların sırasına da bağlı değildir: her sıraya komşu çarpanların yerini değiştirerek ulaşılabilir ve her yer değiştirme çarpımı aynı bırakır.

::: example ex:grp-not-a-group (Grup olmayan kümeler)
Toplama altında doğal sayıların birim elemanı $0$'dır ama $1$'in tersi yoktur. Çıkarma altında tam sayılar birleşme özelliğini sağlamaz: $(1 - 1) - 1 = -1$, oysa $1 - (1 - 1) = 1$. Çarpma altında tam sayıların birim elemanı $1$'dir ama $2$'nin $\mathbb{Z}$ içinde tersi yoktur. Toplama altında tek sayılar kapalılığı sağlamaz, çünkü $1 + 1 = 2$.
:::

::: check chk:grp-axioms
1. Çarpma altında $\{1, -1\}$ kümesi bir grup mudur? Cayley tablosunu yazın.
2. Çarpma altında gerçek sayılar için dört kuraldan (kapalılık, birleşme, birim eleman, ters elemanlar) hangisi sağlanmaz?
3. Bir grupta $axb = c$ denklemini $x$ için çözün.
:::
