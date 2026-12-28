---
title: Kısmi ve tam sıralamalar
source: content/F1-proofs/06-relations/06-orders-hasse.md
source_hash: "ffb857ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Denklik bağıntıları iki nesnenin ne zaman birbirine benzediğini söyler. Sıralama bağıntıları ise bir nesnenin ne zaman ötekinden önce geldiğini söyler. Sayılar üzerindeki $\leq$ bağıntısı, kümeler üzerindeki $\subseteq$ bağıntısı ve pozitif tam sayılar üzerindeki “böler” bağıntısı birer sıralamadır. @sec:relation-properties kısmındaki tablo bunların ortak özelliğini gösterir: hepsi yansıyan, ters simetrik ve geçişkendir.

## Kısmi sıralamalar

::: definition def:partial-order (Kısmi sıralama)
Bir $A$ kümesi üzerinde yansıyan, ters simetrik ve geçişken olan bağıntıya $A$ üzerinde **kısmi sıralama** (partial order) denir. Kısmi sıralaması olan kümeye kısmi sıralı küme ya da poset denir.
:::

::: lean def:partial-order
:::

Kısmi sıralama için çoğu zaman $a \preceq b$ yazarız ve bunu “$a$, $b$'nin altındadır” ya da “$a$, $b$'den önce gelir” diye okuruz. $a \preceq b$ ve $a \neq b$ olduğunda $a \prec b$ yazarız. Sayılar üzerindeki $\leq$ için $\prec$ işareti $<$ olur. Kümeler üzerindeki $\subseteq$ için $\prec$ işareti öz kapsama $\subsetneq$ olur.

::: example ex:rel-partial-orders (Kısmi sıralamalar)
1. $\mathbb{N}$, $\mathbb{Z}$, $\mathbb{Q}$ ya da $\mathbb{R}$ üzerindeki $\leq$ bağıntısı.
2. Bir $X$ kümesinin kuvvet kümesi $\mathcal{P}(X)$ üzerindeki $\subseteq$ kapsaması.
3. Pozitif tam sayılar üzerinde bölünebilme (@ex:rel-divides-order örneğine bakın).
4. Kelimeler üzerindeki sözlük sıralaması: “art” kelimesi “arts” kelimesinden, o da “bat” kelimesinden önce gelir. İki farklı kelime, ilk farklı oldukları harfte karşılaştırılır ve bir kelime, kendisiyle başlayan daha uzun her kelimeden önce gelir.
5. Bir soy ağacındaki kişiler kümesinde “$a = b$ ya da $a$, $b$'nin atasıdır”.
:::

## Tam sıralamalar

Bir posetin $a$ ve $b$ elemanları, $a \preceq b$ ya da $b \preceq a$ ise karşılaştırılabilirdir. $(\mathbb{R}, \leq)$ içinde herhangi iki sayı karşılaştırılabilir. $(\mathcal{P}(X), \subseteq)$ içinde böyle olmak zorunda değildir: $\{1\}$ ve $\{2\}$ kümelerinden hiçbiri ötekini kapsamaz. “Kısmi” sözcüğünün nedeni budur.

::: definition def:total-order (Tam sıralama)
$A$ üzerinde, herhangi iki elemanı karşılaştırılabilir olan kısmi sıralamaya **tam sıralama** (total order) denir: her $a, b \in A$ için $a \preceq b$ ya da $b \preceq a$. Tam sıralamaya doğrusal sıralama da denir.
:::

::: lean def:total-order
:::

Sayı sistemleri üzerindeki $\leq$ sıralamaları ve sözlük sıralaması tamdır. $X$ kümesinin en az iki elemanı varsa $\mathcal{P}(X)$ üzerindeki kapsama tam değildir. Pozitif tam sayılar üzerindeki bölünebilme tam değildir, çünkü 2 ve 3 karşılaştırılamaz. Bir soy ağacında iki kuzen karşılaştırılamaz.

## Hasse diyagramları

Bir kısmi sıralamanın yönlü çizgesinde çok ok vardır: yansıma özelliği yüzünden her elemanda bir ilmek, geçişkenlik yüzünden de her kestirme için bir ok. Bir Hasse diyagramı, okuyucunun yeniden bulabileceği her şeyi dışarıda bırakır. Yalnızca sıralamanın adımlarını tutar.

::: definition def:hasse-diagram (Hasse diyagramı)
$\preceq$, sonlu bir $A$ kümesi üzerinde bir kısmi sıralama olsun. $a \prec b$ ise ve $a \prec c \prec b$ olacak biçimde bir $c$ yoksa $b$, $a$'yı örter. $\preceq$ sıralamasının **Hasse diyagramı** (Hasse diagram) her elemanı bir nokta olarak çizer, $a \prec b$ olduğunda $b$'yi $a$'dan daha yukarıya koyar ve $b$, $a$'yı örttüğünde $a$ ile $b$'yi bir doğru parçasıyla birleştirir.
:::

::: lean def:hasse-diagram
:::

Bir Hasse diyagramını okumak için şu kuralı kullanın: $a \preceq b$ ancak ve ancak $a$'dan $b$'ye hep yukarı giden doğru parçaları boyunca gidilebiliyorsa sağlanır. Uzunluğu sıfır olan yola izin verilir, bu da $a \preceq a$ verir. Sıralama ters simetriktir, bu yüzden hiçbir yol yukarı çıkıp geri dönmez ve resimde ok yoktur: yön “yukarı”dır.

::: example ex:rel-hasse-divisors (12'nin bölenleri)
12'nin $1, 2, 3, 4, 6, 12$ bölenlerini bölünebilmeye göre sıralayın. $2 \mid 4$ olduğundan ve aralarında ikisinden de farklı bir bölen bulunmadığından 4, 2'yi örter. $1 \mid 2 \mid 4$ olduğundan 4, 1'i örtmez. $b$'nin $a$'yı örttüğü $(a, b)$ ikilileri $(1, 2)$, $(1, 3)$, $(2, 4)$, $(2, 6)$, $(3, 6)$, $(4, 12)$ ve $(6, 12)$'dir. @fig:hasse-divisors-12 içindeki resim Hasse diyagramını gösterir. $3 \mid 12$ olduğunu $3, 6, 12$ yolundan, 4 ile 6'nın karşılaştırılamadığını da onları birleştiren yukarı giden hiçbir yol olmamasından okursunuz.
:::

::: figure fig:hasse-divisors-12 {fig=f1-hasse-divisors-12 width=0.3}
12'nin bölenlerinin bölünebilmeye göre Hasse diyagramı. $b$, $a$'yı örttüğünde, aşağıdaki $a$ ile yukarıdaki $b$ bir doğru parçasıyla birleştirilir. Her düzeyde aynı sayıda asal çarpanı olan bölenler yer alır.
:::

::: example ex:rel-hasse-subsets (Üç elemanlı bir kümenin alt kümeleri)
$\{1, 2, 3\}$ kümesinin sekiz alt kümesini kapsamaya göre sıralayın. Bir $T$ alt kümesi $S$'yi ancak ve ancak $T$, $S$'ye yalnız bir eleman eklenerek elde ediliyorsa örter. @fig:hasse-subsets içindeki resim Hasse diyagramını gösterir. Bu, @fig:power-set-cube içindeki küptür ve boş küme en altta olacak biçimde çizilmiştir. $\varnothing$'dan $\{1, 2, 3\}$'e giden her yol üç elemanı bir sırayla ekler, bu yüzden böyle $3! = 6$ yol vardır.
:::

::: figure fig:hasse-subsets {fig=f1-hasse-subsets width=0.45}
$\{1, 2, 3\}$ kümesinin alt kümelerinin kapsamaya göre Hasse diyagramı. Renkli yol önce 1'i, sonra 2'yi, sonra 3'ü ekler.
:::

Sonlu bir küme üzerindeki bir tam sıralamanın Hasse diyagramı tek bir düşey zincirdir. Böylece resimler, bir sıralamanın tam olmaktan ne kadar uzak olduğunu hemen gösterir.

::: check chk:rel-orders
1. $\mathbb{Z}$ üzerindeki “$a = b$ ya da $a < b - 1$” bağıntısı bir kısmi sıralama mıdır? Tam mıdır?
2. 18'in bölenlerinin bölünebilmeye göre Hasse diyagramını çizin.
3. @fig:hasse-subsets içindeki resimde hangi alt kümeler $\{1\}$ ile karşılaştırılabilir?
:::
