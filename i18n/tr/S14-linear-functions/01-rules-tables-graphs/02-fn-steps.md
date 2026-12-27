---
title: Eşit adımlı kurallar
source: content/S14-linear-functions/01-rules-tables-graphs/02-fn-steps.md
source_hash: "703a789a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S11'de kibritleri yan yana karelerden oluşan bir sıra hâlinde dizmiştik. Bir kare için 4 kibrit gerekiyordu ve her yeni kare için 3 kibrit daha gerekiyordu. $x$ kare için kibrit sayısı $3x + 1$'dir. @fig:fn-steps, bunun $x = 0$ ile 5 arasındaki [[table-of-values|değer tablosunu]] gösteriyor. Girdi 1 arttığında çıktı 3 artar. Çıktının adımı tablonun her yerinde aynıdır.

::: figure fig:fn-steps {fig=s14-fn-steps width=0.75}
$y = 3x + 1$ tablosu. Üst satırdaki her $+1$ adımına, alt satırda bir $+3$ adımı karşılık gelir.
:::

Bisiklet kiralamada da bu özellik vardır ve adım 4'tür: fazladan her saat 4 lira daha tutar. Mumda da vardır ve adım $-2$'dir: her saat boydan 2 cm eksilir. Karenin alanında bu özellik yoktur. Kenarları 0, 1, 2, 3 ve 4 olan karelerin alanları 0, 1, 4, 9 ve 16'dır ve adımlar 1, 3, 5 ve 7'dir. Adımlar büyür.

## Doğrusal fonksiyonlar

Eşit adımlı kurallar bu kitabın ana konusudur. Bunların formülleri S11'deki [[linear-expression|birinci dereceden ifadelerdir]].

::: definition def:fn-linear (Doğrusal fonksiyon) {lean="none: the school name for a rule x to m times x plus b; in Mathlib such a map of the real line is an affine map, fixed by the two numbers m and b"}
$m$ ve $b$ iki sabit sayı olsun. $x$ girdisi için $y = mx + b$ çıktısını veren kurala **doğrusal fonksiyon** denir. $m$ sayısı girdiyi çarpar, $b$ sayısı da sonda eklenir.
:::

$m$ ve $b$ herhangi birer sayı olabilir: pozitif, negatif, 0, kesir ya da ondalık gösterim. Karşılaştığımız bazı doğrusal fonksiyonlar şunlardır.

1. Bisiklet kiralama $c = 4h + 6$: burada $m = 4$ ve $b = 6$.
2. Kibritler $y = 3x + 1$: burada $m = 3$ ve $b = 1$.
3. Mum $y = 20 - 2t$. Bunu $y = -2t + 20$ diye yazarız, yani $m = -2$ ve $b = 20$.
4. S9'dan $y = kx$ biçiminde bir [[proportional-relationship|doğru orantı]], örneğin kilogramı 3 lira olan elmanın $x$ kilogramının fiyatı. Burada $m = k$ ve $b = 0$.
5. Sabit bir fiyat: bir sinema bileti 12 ile 60 yaş arasındaki herkes için 9 liradır. Kural $y = 9$'dur, yani $m = 0$ ve $b = 9$.

Türkiye'deki okul kitaplarında aynı kural $y = mx + n$ diye yazılır. Harf önemli değildir. Önemli olan görevdir: bir sayı girdiyi çarpar, bir sayı da eklenir.

## Adımlar neden eşit

Aşağıdaki önerme, her doğrusal fonksiyondaki eşit adımları açıklar. Girdi 1'den başka bir adımla arttığında ne olduğunu da söyler.

::: proposition prop:fn-equal-steps (Doğrusal fonksiyonun eşit adımları)
$y = mx + b$ bir doğrusal fonksiyon olsun. Girdi $x$'ten $x + h$'ye arttığında çıktı $m \times h$ kadar artar. Özel olarak, girdi 1 arttığında çıktı $m$ kadar artar.
:::

::: proof
$x$ girdisi için çıktı $mx + b$'dir. $x + h$ girdisi için çıktı $m(x + h) + b$'dir. Dağılma özelliğiyle bu, $mx + mh + b$ olur. Çıktının değişimi iki çıktının farkıdır: $(mx + mh + b) - (mx + b) = mh$. Değişim $x$'e bağlı değildir. Tablonun her yerinde $m \times h$'dir. $h = 1$ için değişim $m$'dir.
:::

Demek ki doğrusal bir fonksiyonda çıktı, sabit bir [[rate|değişim oranıyla]] değişir: girdinin her birimi için $m$. Bisiklet kiralamada bu oran saat başına 4 liradır. Mumda saat başına $-2$ cm'dir, yani 2 cm kayıp. Bölüm 2'de bu orana kendi adı, eğim verilir.

::: example ex:fn-steps (Farklı büyüklükte adımlar)
$y = 5x - 2$ için $m = 5$'tir.

1. $x = 3$'ten $x = 4$'e çıktı 5 artar: 13'ten 18'e.
2. $x = 3$'ten $x = 7$'ye girdi 4 artar, bu yüzden çıktı $5 \times 4 = 20$ artar: 13'ten 33'e.
3. $x = 3$'ten $x = 1$'e girdi $-2$ değişir, bu yüzden çıktı $5 \times (-2) = -10$ değişir: 13'ten 3'e.
4. $x = 0$'dan $x = \tfrac{1}{2}$'e çıktı $5 \times \tfrac{1}{2} = \tfrac{5}{2}$ artar: $-2$'den $\tfrac{1}{2}$'e.
:::

## Tablodan formüle

Önerme tersine de işler. Bir tablo eşit adımlıysa, onu veren bir doğrusal fonksiyon bulabiliriz.

::: proposition prop:fn-step-test (Eşit adımlı bir tablo)
Bir tablonun girdileri $0, 1, 2, 3, \dots$ olsun, 0 girdisi için çıktısı $b$ olsun ve her çıktı kendinden öncekinden $m$ fazla olsun. O zaman girdisi $x$ olan her çıktı $mx + b$'dir, yani $y = mx + b$ doğrusal fonksiyonu tabloyu verir.
:::

::: proof
0 için çıktı $b = m \times 0 + b$'dir. 0 girdisinden $x$ girdisine gitmek için 1'lik $x$ adım atarız. Her adım çıktıya $m$ ekler, bu yüzden $x$ adım $m \times x$ ekler. Böylece $x$ için çıktı $b + mx$ olur, bu da $mx + b$'dir.
:::

$b$ sayısı 0 girdisi için çıktıdır, yani başlangıç değeridir. $m$ sayısı, girdideki her 1'lik adım için çıktının adımıdır. Böylece iki sayıyı da tablodan okuyabiliriz.

::: example ex:fn-method-formula (Bir tablonun formülünü bulmak)
Bu tablo için bir formül bulun.

| $x$ | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| $y$ | 7 | 4 | 1 | $-2$ | $-5$ |

Adım 1. Çıktının adımlarını bulun: $4 - 7 = -3$, $1 - 4 = -3$, $-2 - 1 = -3$ ve $-5 - (-2) = -3$. Bütün adımlar $-3$'tür, yani $m = -3$.

Adım 2. 0 girdisi için çıktıyı okuyun: $b = 7$.

Adım 3. Formülü yazın: $y = -3x + 7$.

Adım 4. Bir sütunu daha kontrol edin. $x = 4$ için $-3 \times 4 + 7 = -12 + 7 = -5$. Tabloyla uyuşuyor.
:::

Tablo 0'dan başlamayabilir. O zaman $b$'yi bulmak için bir adım geriye gidebiliriz. Bir tablonun girdileri 1, 2, 3 ve çıktıları 11, 15, 19 ise adım 4'tür ve 0 için çıktı $11 - 4 = 7$'dir. Yani formül $y = 4x + 7$'dir.

::: example ex:fn-not-linear (Örnek olmayan bir durum)
Karenin alanı tablosunun girdileri 0, 1, 2, 3, 4 ve çıktıları 0, 1, 4, 9, 16'dır. Adımlar 1, 3, 5 ve 7'dir. Eşit değildir. @prop:fn-equal-steps gereği her doğrusal fonksiyonun adımları eşittir. Bu yüzden hiçbir doğrusal fonksiyon bu tabloyu vermez. Karenin alanı bir kuraldır ama doğrusal bir fonksiyon değildir. S15 bu türden kuralları inceler.
:::

## Birer birer artmayan girdiler

Birçok tabloda girdiler ikişer, beşer ya da düzensiz miktarlarda artar. O zaman çıktının her adımını, girdinin kendi adımıyla karşılaştırırız.

::: example ex:fn-uneven (Düzensiz girdili bir tablo)
Bir tablonun girdileri 1, 2, 4 ve 5, çıktıları 5, 8, 14 ve 17'dir. Bu bir doğrusal fonksiyon mudur?

Adım 1. Girdilerin adımlarını yazın: $+1$, $+2$ ve $+1$.

Adım 2. Çıktıların adımlarını yazın: $+3$, $+6$ ve $+3$.

Adım 3. Çıktının her adımını girdinin adımına bölün: $3 \div 1 = 3$, $6 \div 2 = 3$ ve $3 \div 1 = 3$. Değişim oranı her yerde 3'tür.

Adım 4. $b$'yi bulun. 1 girdisinden 0'a dönünce çıktı 3 azalır, 5'ten 2'ye. Yani $y = 3x + 2$. Kontrol: $3 \times 4 + 2 = 14$.
:::

::: pitfall pit:fn-uneven-steps (Girdiye bakmadan çıktının adımları)
Leo, @ex:fn-uneven içindeki 5, 8, 14 ve 17 çıktılarına bakar. 3, 6 ve 3 adımlarını görür ve kuralın doğrusal olmadığını söyler. Girdileri unutmuştur. Girdi ortada 1 değil, 2 arttı, bu yüzden çıktı da değişim oranının iki katı kadar arttı. Çıktının bir adımını her zaman girdinin kendi adımıyla karşılaştırın. İki adımın bölümü her sütun çifti için aynıysa kural doğrusaldır.
:::

::: check chk:fn-steps
1. Bunlardan hangileri doğrusal fonksiyondur? Her biri için $m$ ve $b$ değerlerini verin: $y = 2x - 9$, $y = 7 - x$, $y = x^{2} + 1$, $y = \tfrac{1}{2}x$.
2. $y = -4x + 3$ için girdi 2'den 6'ya arttığında çıktı ne kadar değişir?
3. Girdileri 0, 1, 2, 3 ve çıktıları $-5$, $-3$, $-1$, 1 olan tablo için bir formül bulun.
4. Bir tablonun girdileri 0, 2, 4, 6 ve çıktıları 1, 7, 13, 19'dur. Formülü bulun.
:::
