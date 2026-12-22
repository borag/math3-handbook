---
title: İyi sıralamalar
source: content/F3-set-theory/03-well-orders-ordinals/01-wo-well-orders.md
source_hash: "102bc993"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğal sayıları bir sıra halinde yazın: $0, 1, 2, 3$ ve böyle devam eder. Şimdi sıranın sonuna, hepsinden sonra gelecek şekilde yeni bir $\infty$ noktası koyun. Yeni sıralamanın yine bir ilk elemanı vardır ve sonuncu hariç her elemanın bir sonraki elemanı vardır. Boş olmayan her parçasının, $\mathbb{N}$'deki gibi bir en küçük elemanı vardır. Yani bu sıralama $\mathbb{N}$ gibi davranır ama ondan daha uzundur. Bu kısım, bu özelliğe sahip sıralamaları, yani iyi sıralamaları tanımlar ve ilk örnekleri verir.

## Kesin doğrusal sıralamalar

F1, Kısım 6.6'da kısmi sıralama (@def:partial-order), yansıyan, ters simetrik ve geçişken olan bir $\le$ bağıntısıdır. Bu bölümde kesin $<$ bağıntısıyla çalışmak daha kolaydır.

Bir $W$ kümesi üzerinde, her $x, y, z \in W$ için şu üç özelliği olan bir $<$ bağıntısına *kesin doğrusal sıralama* denir:

1. yansımasızdır: $x \not< x$;
2. geçişkendir: $x < y$ ve $y < z$ ise $x < z$;
3. herhangi iki eleman karşılaştırılabilir: $x < y$ ya da $x = y$ ya da $y < x$.

F1'deki bir tam sıralama $\le$ (@def:total-order) kesin bir doğrusal sıralama verir: $x \le y$ ve $x \ne y$ olduğunda $x < y$ deriz. Diğer yönde, $x < y$ ya da $x = y$ olduğunda $x \le y$ deriz. Yani iki biçim aynı bilgiyi taşır ve ikisini de kullanırız. Yansımasızlık ve geçişkenlik sayesinde, 3. özelliğin üç durumundan en çok biri doğrudur.

## İyi sıralamalar

::: definition def:wo-well-order (İyi sıralama)
$W$'nin boş olmayan her alt kümesinin bir en küçük elemanı olacak biçimde $W$ üzerindeki kesin bir doğrusal $<$ sıralamasına $W$ üzerinde bir **iyi sıralama** (well-order) denir. Bu durumda $(W, <)$ ikilisine *iyi sıralı küme* denir.
:::

::: lean def:wo-well-order
:::

Bir $S$ alt kümesinin en küçük elemanı, her $s \in S$ için $m \le s$ olan bir $m \in S$ elemanıdır (@def:least-element). Karşılaştırılabilirlik sayesinde bu, $S$ içinde kendisinden küçük hiçbir $s \in S$ olmayan bir $m \in S$ elemanıyla aynıdır. $S$'nin en küçük elemanı tektir.

::: example ex:wo-first-examples (İyi sıralamalar)
1. Sonlu bir küme üzerindeki her kesin doğrusal sıralama bir iyi sıralamadır. Boş olmayan sonlu bir alt kümenin en küçük elemanı vardır: elemanlarını birer birer karşılaştırın.
2. Olağan sıralamasıyla $\mathbb{N}$ kümesi bir iyi sıralamadır. Bu, F1'deki iyi sıralama ilkesidir (@thm:well-ordering).
3. $W = \mathbb{N} \cup \{\infty\}$ olsun ve her $n \in \mathbb{N}$ için $n < \infty$ olsun. $W$'nin boş olmayan bir $S$ alt kümesi ya bir doğal sayı içerir, ki bu durumda en küçük doğal sayısı onun en küçük elemanıdır, ya da $S = \{\infty\}$'dur. Yani $W$ bir iyi sıralamadır.
4. $W = \{0, 1\} \times \mathbb{N}$ olsun ve $i < j$ olduğunda ya da $i = j$ ve $m < n$ olduğunda $(i, m) < (j, n)$ olsun. Bu, $\mathbb{N}$'nin biri ötekinden sonra gelen iki kopyasıdır. Boş olmayan bir $S$ alt kümesinin en küçük elemanı vardır: $S$ birinci kopyayla kesişiyorsa oradaki en küçük elemanı alın, kesişmiyorsa $S$'nin ikinci kopyadaki en küçük elemanını alın.
:::

Bir iyi sıralamayı soldan sağa giden bir nokta dizisi olarak çizeriz. $\mathbb{N}$'nin bir kopyası, $n$ noktası uzunluğu 1 olan bir aralığın $1 - 2^{-n}$ yerinde olacak şekilde çizilir. O zaman noktalar aralığın sağ ucuna doğru yığılır ve her noktanın bir sonraki noktası vardır. Bölüm girişindeki @fig:wo-opening dört iyi sıralamayı bu biçimde çizer. Bunlar sırasıyla $\mathbb{N}$, sonunda bir nokta daha olan $\mathbb{N}$, art arda iki $\mathbb{N}$ kopyası ve son olarak her doğal sayı için birer $\mathbb{N}$ kopyasının art arda dizilmesidir.

## İyi sıralama olmayan sıralamalar

::: example ex:wo-not-well (İyi sıralama olmayan sıralamalar)
1. Olağan sıralamasıyla $\mathbb{Z}$ tam sayıları. Negatif tam sayılar kümesinin en küçük elemanı yoktur: $-n$'nin altında $-n - 1$ vardır.
2. Olağan sıralamasıyla $[0, 1]$ içindeki rasyonel sayılar. $\{1, \tfrac{1}{2}, \tfrac{1}{4}, \tfrac{1}{8}, \dots\}$ kümesinin en küçük elemanı yoktur. Burada bütün kümenin bir en küçük elemanı, yani 0 vardır, ama bir alt kümenin yoktur.
3. Ters sıralamalı $\mathbb{N}$ kümesi; burada $m > n$ olduğunda $m$, $n$'den önce gelir. Bu sıralamada bütün kümenin en küçük elemanı yoktur.
:::

@fig:wo-not-well ilk iki örneği çizer.

::: figure fig:wo-not-well {fig=f3-wo-not-well width=0.95}
İyi sıralama olmayan iki doğrusal sıralama. Üstte: $\mathbb{Z}$ içinde renkli gösterilen negatif tam sayıların en küçük elemanı yoktur. Altta: $[0, 1]$ içindeki rasyonel sayılarda renkli gösterilen $1, \tfrac{1}{2}, \tfrac{1}{4}$ ve devamındaki noktalar 0'a doğru yığılır ve en küçük elemanları yoktur, oysa 0 bütün kümenin en küçük elemanıdır.
:::

İkinci örnek, bütün kümeyi kontrol etmenin yetmediğini gösterir: tanım, boş olmayan her alt kümenin bir en küçük elemanı olmasını ister.

::: pitfall
İyi sıralama, her elemanın altında yalnızca sonlu sayıda eleman bulunan bir sıralamayla aynı şey değildir. $\mathbb{N} \cup \{\infty\}$ içinde $\infty$ elemanının altında sonsuz sayıda eleman vardır ve sıralama yine de bir iyi sıralamadır. İyi sıralamanın yasakladığı şey sonsuz bir yukarı çıkış değil, sonsuz bir aşağı iniştir.
:::

## İyi sıralamalar hakkında olgular

::: proposition prop:wo-basic-facts (İyi sıralamalar hakkında olgular)
$(W, <)$ iyi sıralı bir küme olsun.

1. $W$'nin her $A$ alt kümesi, $<$ sıralamasının $A$'ya kısıtlamasıyla iyi sıralıdır.
2. $W$ boş değilse en küçük elemanı vardır.
3. $W$'nin en büyük elemanı olmayan her $x$ elemanının hemen sonraki bir elemanı vardır: $x' > x$ olan ve $x$ ile $x'$ arasında hiçbir eleman bulunmayan bir $x'$ elemanı.
4. $W$ içinde $x_0 > x_1 > x_2 > \dots$ biçiminde bir dizi yoktur.
:::

::: proof
1. Kısıtlama kesin bir doğrusal sıralamadır ve $A$'nın boş olmayan bir alt kümesi $W$'nin boş olmayan bir alt kümesidir, dolayısıyla en küçük elemanı vardır.
2. Tanımda $S = W$ alın.
3. $x$ en büyük eleman olmadığı için $\{y \in W : y > x\}$ kümesi boş değildir. Bu kümenin en küçük elemanı $x'$, $x$'ten büyüktür. $x < y < x'$ olan bir $y$ elemanı kümede olurdu ve en küçük elemanının altında kalırdı.
4. $\{x_0, x_1, x_2, \dots\}$ kümesinin bir en küçük elemanı $x_k$ olurdu ve $x_{k+1} < x_k$ de kümede olurdu.
:::

::: lean prop:wo-basic-facts
:::

Madde 3'ün öncüller için bir eşi yoktur. $\mathbb{N} \cup \{\infty\}$ içinde $\infty$ elemanının hemen önceki elemanı yoktur: altında doğal sayılar vardır ve bunların en büyüğü yoktur. Bu türden noktalar, @sec:wo-burali-forti kısmındaki limitlerdir.

Madde 4'ün karşıtı da doğrudur: sonsuz azalan dizisi olmayan bir doğrusal sıralama bir iyi sıralamadır. İspatı, azalan bir dizinin terimlerini birbiri ardına seçer ve Bölüm 7'nin ifade ettiği seçim aksiyomunun zayıf bir biçimini kullanır (@exr:wo-descending).

## Sözlük sıralı çarpımlar

Yukarıdaki örnekte madde 4, genel bir kuralın bir durumudur. $(A, <_A)$ ve $(B, <_B)$ kesin doğrusal sıralamalar olsun. $A \times B$ üzerindeki *sözlük sıralaması* şöyle tanımlanır:
$$ (a, b) < (a', b') \iff a <_A a', \text{ ya da } a = a' \text{ ve } b <_B b' . $$ {#eq:wo-lex}
Bu sıralama önce birinci koordinatları karşılaştırır, ikinci koordinatlara yalnızca birinciler eşit olduğunda bakar; bir sözlüğün iki kelimenin harflerinde yaptığı gibi.

::: proposition prop:wo-lex-product (İyi sıralamaların çarpımları)
$A$ ve $B$ iyi sıralıysa, sözlük sıralamasıyla $A \times B$ iyi sıralıdır.
:::

::: proof
Bu sıralama kesin bir doğrusal sıralamadır: her özellik, $<_A$ ve $<_B$ sıralamalarının aynı özelliğinden çıkar. $S \subseteq A \times B$ boş olmayan bir küme olsun. $\{a : (a, b) \in S \text{ olan bir } b \text{ var}\}$ birinci koordinatlar kümesinin en küçük elemanı $a_0$ olsun. $\{b : (a_0, b) \in S\}$ kümesi boş değildir; onun en küçük elemanı $b_0$ olsun. O zaman $(a_0, b_0) \in S$ olur. Her $(a, b) \in S$ için $a_0 \le a$ olur ve $a = a_0$ ise $b_0 \le b$ olur. Yani $(a_0, b_0)$, $S$'nin en küçük elemanıdır.
:::

::: lean prop:wo-lex-product
:::

$\mathbb{N} \times \mathbb{N}$ için sıralama, @fig:wo-lex-plane içinde görüldüğü gibi, $(1, 0)$'a ulaşmadan önce $(0, n)$ satırının tamamından geçer. $(1, 0)$ noktasının altında sonsuz sayıda nokta vardır ve $m \ge 1$ olan her $(m, 0)$ noktasının hemen önceki elemanı yoktur. Bu, @fig:wo-opening içindeki dördüncü satırdır.

::: figure fig:wo-lex-plane {fig=f3-wo-lex-plane width=0.8}
Sözlük sıralamasıyla $\mathbb{N} \times \mathbb{N}$ kümesi. $(m, n)$ ikilisi, $m$ satırının $n$ sütunundadır. Sıralama, 0 satırı boyunca sonsuz sayıda noktadan geçer ve ancak ondan sonra kesikli oku izleyerek 1 satırına gider. Her satır $\mathbb{N}$'nin bir kopyasıdır ve satırlar birbiri ardına gelir.
:::

## Sonlu bir iyi sıralamayı kontrol etmek

Sonlu bir küme üzerindeki bir bağıntı için tanım bir test verir. Sonlu bir kümedeki kesin doğrusal sıralama elemanlarını artan sırayla dizer, iyi sıralama da aynısını yapar. Bu yüzden bir en küçük eleman arar, onu çıkarır ve işlemi yineleriz.

::: algorithm alg:wo-check (Sonlu bir bağıntı iyi sıralama mıdır?)
1. $R$, sonlu $W$ kümesi üzerinde bir bağıntı olsun ve $L$ boş bir liste olsun
2. $W$ boş değilken
3. | $x \ne y$ olan her $y \in W$ için $x \mathrel{R} y$ olan ve $y \mathrel{R} x$ olmayan, ayrıca $x \mathrel{R} x$ olmayan bir $x \in W$ bulun
4. | böyle bir $x$ yoksa: “iyi sıralama değil” döndürün
5. | $x$'i $L$'ye ekleyin ve $x$'i $W$'den çıkarın
6. $L$'yi, yani artan sıradaki elemanları döndürün
:::

Algoritma bir liste döndürürse, $R$ tam olarak listenin her elemanıyla ondan sonra gelen her eleman arasında sağlanır: $R$, listenin sıralamasıdır ve bu bir iyi sıralamadır. $R$ bir iyi sıralama ise, 3. adım geriye kalanın en küçük elemanını bulur, dolayısıyla algoritma bir liste döndürür. Her tur en çok $n^2$ ikiliyi kontrol eder, bu yüzden $n$ eleman için süre en çok $n^3$ adımdır. `examples/F3/wellorder` paketi, $\{0, 1, \dots, N - 1\}$ üzerindeki bir bağıntıyı mantıksal değerlerden oluşan `Less` tablosu olarak tutar. Döngü şöyledir:

```go file=examples/F3/wellorder/wellorder.go region=check
rest := make([]int, r.N)
for i := range rest {
    rest[i] = i
}
var list []int
for len(rest) > 0 {
    x, ok := r.least(rest)
    if !ok {
        return nil, false // this nonempty set has no least element
    }
    list = append(list, x)
    next := rest[:0]
    for _, y := range rest {
        if y != x {
            next = append(next, y)
        }
    }
    rest = next
}
```

Bir elemanın $L$ listesindeki konumu, altındaki eleman sayısıdır. @sec:wo-order-types bu sayıya, elemanın altındaki dilimin sıra tipi der.

::: check chk:wo-well-orders
1. $\mathbb{Q}$'nun olağan sıralamasıyla $\{1 - \tfrac{1}{n} : n \ge 1\}$ kümesi bir iyi sıralama mıdır? $\{\tfrac{1}{n} : n \ge 1\}$ kümesi bir iyi sıralama mıdır?
2. Sözlük sıralamasıyla $\{0, 1\} \times \mathbb{N}$ kümesinde $(0, 5)$ elemanının hemen sonraki elemanı hangisidir? Hangi elemanların hemen önceki elemanı yoktur?
3. $\{0, 1, 2\}$ üzerinde $2 \mathrel{R} 0$, $2 \mathrel{R} 1$, $0 \mathrel{R} 1$ bağıntısı için @alg:wo-check algoritmasını elle çalıştırın.
:::
