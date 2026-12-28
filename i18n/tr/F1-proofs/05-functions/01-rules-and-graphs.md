---
title: Fonksiyonlar kural olarak ve grafik olarak
source: content/F1-proofs/05-functions/01-rules-and-graphs.md
source_hash: "c3e87f66"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir otomat B4 gibi bir kod alır ve tek bir ürün verir. Her kod tek bir ürün verir ve aynı kod her zaman aynı ürünü verir. İki kod aynı ürünü verebilir, bazı ürünler de otomatta hiç bulunmayabilir. Fonksiyon fikri budur. Bu kısımda bu fikri iki yolla kesinleştiriyoruz: bir kural olarak ve bir ikili kümesi olarak.

## Tanım

::: definition def:function (Fonksiyon)
$A$ ve $B$ iki küme olsun. $A$'nın her $a$ elemanına $B$'nin tek bir $f(a)$ elemanını karşılık getiren bir $f$ kuralına $A$'dan $B$'ye bir **fonksiyon** (function) denir. Bunu $f \colon A \to B$ diye yazarız. $A$ kümesine $f$'nin **tanım kümesi** (domain), $B$ kümesine $f$'nin **değer kümesi** (codomain) denir. $f(a)$ elemanı $f$'nin $a$ noktasındaki değeridir ya da $a$'nın görüntüsüdür.
:::

::: lean def:function
:::

“Her elemana tek bir” sözlerinde iki koşul saklıdır. $A$'nın her elemanı bir değer almalıdır: hiçbir girdi dışarıda kalmaz. Ayrıca $A$'nın her elemanı yalnızca bir değer alır: kural hiçbir zaman bir seçenek sunmaz. $f$'nin $a$'yı $f(a)$'ya gönderdiğini de söyleriz ve $a \mapsto f(a)$ yazarız. Böylece @fig:arrow-diagram içindeki kare alma kuralı şu fonksiyondur:
$$ f \colon \{-2, -1, 0, 1, 2\} \to \{0, 1, 2, 3, 4\}, \qquad x \mapsto x^2 . $$
Bu kitapta “dönüşüm” ve “gönderim” sözcükleri de “fonksiyon” ile aynı anlama gelir.

::: example ex:fun-first-functions (Çeşit çeşit fonksiyonlar)
1. $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = 2x + 1$. Her gerçek sayı $x$, tek bir gerçek sayı verir: $2x + 1$.
2. $g \colon \mathbb{Z} \to \{0, 1\}$; burada çift $n$ için $g(n) = 0$, tek $n$ için $g(n) = 1$'dir. Kural iki durumda verilir ve durumlar çakışmaz.
3. $L \colon W \to \mathbb{N}$; burada $W$ İngilizce sözcüklerin kümesidir ve $L(w)$, $w$'nin harf sayısıdır. Yani $L(\text{set}) = 3$.
4. $s \colon \mathcal{P}(\{1, 2, 3\}) \to \{0, 1, 2, 3\}$, $s(S) = \lvert S \rvert$. Girdiler kümedir, çıktılar sayıdır.
5. $p \colon \mathbb{R}^2 \to \mathbb{R}$, $p(x, y) = x$. Girdiler düzlemin noktalarıdır. $p((x, y))$ yerine $p(x, y)$ yazarız.
:::

## Bir kural fonksiyon olmadığında

Bir formül, tanım kümesini ve değer kümesini belirlemedikçe fonksiyon olmaz. Aynı formül bu iki yoldan biriyle fonksiyon olmayabilir.

::: example ex:fun-not-functions (Fonksiyon olmayan kurallar)
1. $\mathbb{R}$'den $\mathbb{R}$'ye giden $x \mapsto 1/x$ kuralı $x = 0$ için değer vermez. Bu kural, $\mathbb{R} \setminus \{0\}$'dan $\mathbb{R}$'ye bir fonksiyondur.
2. $\mathbb{R}$'den $\mathbb{R}$'ye giden $x \mapsto \sqrt{x}$ kuralı $x = -1$ için değer vermez. Bu kural, $[0, \infty)$'dan $\mathbb{R}$'ye bir fonksiyondur.
3. $\mathbb{N}$'den $\mathbb{N}$'ye giden $x \mapsto x - 5$ kuralı $x = 2$ için $-3 \notin \mathbb{N}$ verir. Değer, değer kümesinin içinde olmalıdır, bu yüzden bu kural $\mathbb{N}$'den $\mathbb{N}$'ye bir fonksiyon değildir. $\mathbb{N}$'den $\mathbb{Z}$'ye bir fonksiyondur.
4. $[0, \infty)$'dan $\mathbb{R}$'ye giden “$y$'yi, $x^2 = y$ olan bir $x$ sayısına gönderin” kuralı $y = 4$ için iki seçenek verir: $2$ ve $-2$. Bu kural hangisinin alınacağını söylemez. “$x^2 = y$ olan $x \geq 0$ sayısı” dersek $y \mapsto \sqrt{y}$ fonksiyonunu elde ederiz.
:::

@fig:not-a-function içindeki resim bu iki kusuru gösteriyor. Bir ok diyagramında bir fonksiyonun, tanım kümesinin her elemanından çıkan tek bir oku vardır. Bir elemandan çıkan iki ok kuralı bozar, hiç oku olmayan bir eleman da bozar.

::: figure fig:not-a-function {fig=f1-not-a-function width=0.95}
Fonksiyon olmayan üç resim. (a) 2 elemanından iki ok çıkıyor. (b) 3 elemanından hiç ok çıkmıyor. (c) $x^2 + y^2 = 1$ çemberi, $x$'in bir fonksiyonunun grafiği değildir: kesikli düşey $x = \tfrac12$ doğrusu onunla iki noktada kesişir.
:::

## Bir fonksiyonun grafiği

Okulda bir fonksiyonu düzlemde bir eğri olarak çizdiniz. Eğri, $(x, f(x))$ noktalarının kümesidir. Bu kümeyi fonksiyonun ikinci bir tanımı olarak alırız.

::: definition def:graph-of-function (Grafik)
Bir $f \colon A \to B$ fonksiyonu için şu ikililer kümesine $f$ fonksiyonunun **grafik** (graph) kümesi denir:
$$ \Gamma_f = \{(a, f(a)) \mid a \in A\} , $$
Bu küme, $A \times B$ Kartezyen çarpımının bir alt kümesidir.
:::

::: lean def:graph-of-function
:::

$A \times B$'nin bir $G$ alt kümesi, ancak ve ancak her $a \in A$ elemanı $G$'deki tek bir ikilinin birinci bileşeni ise $A$'dan $B$'ye bir fonksiyonun grafiğidir. $A = B = \mathbb{R}$ için bu, okuldaki düşey doğru testidir: her $x = a$ düşey doğrusu eğriyle tek bir noktada kesişir. @fig:function-graph içindeki resim testi $f(x) = x^2 - 1$ için gösteriyor, @fig:not-a-function içindeki (c) parçası ise testi geçemeyen bir eğriyi gösteriyor.

::: figure fig:function-graph {fig=f1-function-graph width=0.48}
$f(x) = x^2 - 1$ fonksiyonunun $[-2, 2]$ üzerindeki grafiği. Kesikli düşey $x = 1.5$ doğrusu grafikle tek bir noktada, $(1.5, 1.25)$ noktasında kesişir. Tanım kümesi üzerindeki her düşey doğru aynısını yapar.
:::

Grafik, fonksiyonun bütün bilgisini taşır. $\Gamma_f$'yi ve bir $a$ elemanını biliyorsanız $f(a)$, $\Gamma_f$ içinde $a$ ile başlayan tek ikilinin ikinci bileşenidir. Bu nedenle birçok kitap, $A$'dan $B$'ye bir fonksiyonu, $A$'nın her elemanı için tek bir ikili içeren bir $A \times B$ alt kümesi olarak tanımlar. Bu tanım yalnızca küme ve ikili kullanır ve “kural nedir?” sorusunu yeni sözcükler getirmeden yanıtlar. Bu kitapta iki bakıştan birini kullanabilirsiniz: hesap yaparken bir kural, ispat yaparken bir ikili kümesi.

## Eşit fonksiyonlar

İki fonksiyon ne zaman aynıdır? Bir fonksiyon, tanım kümesinden, değer kümesinden ve değerlerinden oluşur. Bu yüzden şu kuralda anlaşırız.

::: proposition prop:fun-equal-functions (Eşit fonksiyonlar)
Aynı tanım kümesine ve aynı değer kümesine sahip $f \colon A \to B$ ve $g \colon A \to B$ fonksiyonları, ancak ve ancak her $a \in A$ için $f(a) = g(a)$ ise eşittir.
:::

::: proof
$f = g$ ise $f$ ve $g$ her $a$ için aynı değeri verir. Tersine, her $a \in A$ için $f(a) = g(a)$ olsun. O zaman her $a$ için $(a, f(a))$ ve $(a, g(a))$ ikilileri eşittir, yani $\Gamma_f = \Gamma_g$ olur ve iki fonksiyonun grafiği aynıdır. Tanım kümeleri ve değer kümeleri de aynıdır, bu yüzden iki fonksiyon aynı fonksiyondur.
:::

::: lean prop:fun-equal-functions
:::

Demek ki bir kuralı nasıl yazdığımız önemli değildir. $\mathbb{R}$'den $\mathbb{R}$'ye giden $f(x) = (x + 1)^2$ ve $g(x) = x^2 + 2x + 1$ fonksiyonları eşittir, çünkü iki formül her $x$ için aynı değeri verir. İki fonksiyonun eşit olmadığını ispatlamak için $f(a) \neq g(a)$ olan tek bir $a$ bulmak yeter. Bu, Bölüm 3'teki gibi bir karşı örnektir.

## Görüntü kümesi

Değer kümesinin her elemanının bir değer olması gerekmez. @fig:arrow-diagram içindeki kare alma fonksiyonu 2 ve 3 değerlerini hiç almaz.

::: definition def:fun-range (Görüntü kümesi)
$f \colon A \to B$ fonksiyonunun **görüntü kümesi** (range), değerlerinin kümesidir:
$$ f(A) = \{f(a) \mid a \in A\} = \{b \in B \mid b = f(a) \text{, şu elemanlardan biri için: } a \in A\} . $$
Bu, değer kümesi $B$'nin bir alt kümesidir.
:::

::: lean def:fun-range
:::

Bir $b$ elemanının görüntü kümesinde olduğunu göstermek için $f(a) = b$ olan bir $a$ bulursunuz. $b$'nin görüntü kümesinde olmadığını göstermek için hiçbir $a$'nın işe yaramadığını ispatlarsınız.

::: example ex:fun-range-examples (Görüntü kümeleri)
1. $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = x^2 - 1$ için görüntü kümesi $[-1, \infty)$'dur. $x^2 \geq 0$ olduğundan her değer $x^2 - 1 \geq -1$ koşulunu sağlar. Tersine, $y \geq -1$ için $x = \sqrt{y + 1}$ sayısı $f(x) = y$ verir.
2. $g \colon \mathbb{Z} \to \mathbb{Z}$, $g(n) = 2n$ için görüntü kümesi çift tam sayıların kümesidir. 3 sayısı görüntü kümesinde değildir: $2n = 3$ olsaydı $n = \tfrac32 \notin \mathbb{Z}$ çıkardı.
3. $\mathcal{P}(\{1, 2, 3\})$ üzerinde $s(S) = \lvert S \rvert$ için görüntü kümesi $\{0, 1, 2, 3\}$'ün tamamıdır.
:::

Değer kümesi fonksiyonun bir parçasıdır, görüntü kümesi ise ondan hesaplanır. Aynı kurala ve aynı tanım kümesine sahip ama değer kümeleri farklı iki fonksiyon, anlaşmamıza göre farklı fonksiyonlardır. Bu fark @sec:injective-surjective kısmında önem kazanır; orada görüntü kümesinin değer kümesini doldurup doldurmadığını sorarız.

::: check chk:fun-rules
1. $x \mapsto x^2$, $\{-1, 0, 1\}$'den $\{0, 1\}$'e bir fonksiyon mudur? $x \mapsto x + 1$, $\{0, 1, 2\}$'den $\{0, 1, 2\}$'ye bir fonksiyon mudur?
2. $\{1, 2\} \times \{a, b\}$'nin şu alt kümelerinden hangisi $\{1, 2\}$'den $\{a, b\}$'ye bir fonksiyonun grafiğidir: $\{(1, a), (2, a)\}$, $\{(1, a), (1, b)\}$, $\{(1, b)\}$?
3. $h \colon \mathbb{R} \to \mathbb{R}$, $h(x) = 3 - x^2$ fonksiyonunun görüntü kümesini bulun.
:::
