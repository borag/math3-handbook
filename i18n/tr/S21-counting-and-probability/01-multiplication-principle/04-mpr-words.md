---
title: "Dizgiler ve alt kümeler"
source: content/S21-counting-and-probability/01-multiplication-principle/04-mpr-words.md
source_hash: "d5ccbab6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir parola, bir araç plakası ve bir kapı şifresi, sıranın önemli olduğu ve bir simgenin tekrar edebildiği simge listeleridir. Bu türden bir liste, saymanın en yaygın nesnesidir. Bu yüzden ona bir ad veriyoruz.

## Dizgiler

::: definition def:mpr-string (Dizgi)
$S$ sonlu bir simge kümesi olsun. $S$'den $n$ uzunluğunda bir **dizgi**, $S$'nin $n$ simgesinden oluşan ve sıralı olan $s_1 s_2 \dots s_n$ listesidir. Bir simge birden fazla kez görünebilir. İki dizgi, her yerinde aynı simgeyi taşıyorsa eşittir.
:::

Yani ABA ve AAB, $\{\text{A}, \text{B}\}$ kümesinden 3 uzunluğunda iki farklı dizgidir. $S$ kümesine, simgeleri rakam olsa bile çoğu zaman alfabe denir.

Sonlu bir $A$ kümesinin eleman sayısını $|A|$ ile yazarız. Örneğin $|\{\text{H}, \text{T}\}| = 2$ ve $|\{0, 1, \dots, 9\}| = 10$.

::: theorem thm:mpr-strings (Dizgilerin sayısı)
$|S| = k$ olan bir $S$ kümesi ve $n \ge 1$ verilsin. $S$'den $n$ uzunluğunda $k^n$ dizgi vardır.
:::

::: proof
Dizginin simgelerini birbiri ardına seçin. $n$ yerin her biri, önceki yerler ne olursa olsun, $k$ simgenin herhangi birini alabilir. @cor:mpr-steps uyarınca $k \cdot k \cdots k = k^n$ dizgi vardır.
:::

::: example ex:mpr-passwords (8 karakterlik parolalar)
Bir web sitesi 8 karakterlik bir parola kabul ediyor. Her karakter İngiliz alfabesinin (ç, ğ, ı, ö, ş, ü olmayan) bir küçük harfi, bir büyük harfi ya da bir rakamdır. Bu yüzden alfabede $26 + 26 + 10 = 62$ simge vardır. @thm:mpr-strings uyarınca
$$ 62^8 = 218\,340\,105\,584\,896 $$
parola vardır, yani 200 trilyondan fazla. Yalnızca küçük harflerle $26^8 = 208\,827\,064\,576$ parola vardır, bu, öncekinin yaklaşık binde biridir.

Saniyede bir milyar parola deneyen bir bilgisayarın hepsini denemesi için yaklaşık $62^8 / 10^9 \approx 218\,000$ saniye gerekir, yani yaklaşık iki buçuk gün. Yalnızca küçük harflerle dört dakikadan az gerekir.
:::

## Alt kümeler

::: definition def:mpr-subset (Alt küme)
$A$ bir küme olsun. $B$ kümesinin her elemanı $A$'nın da elemanıysa $B$, $A$'nın bir **alt küme**sidir. Boş küme $\{\ \}$ ve $A$'nın kendisi, $A$'nın alt kümeleridir.
:::

Bir pizzacıda 3 malzeme var: sucuk ($s$), zeytin ($z$) ve mantar ($m$). Bir pizza, hiçbiri olmasından üçünün de olmasına kadar, malzemelerin herhangi bir seçimini taşıyabilir. Her seçim $\{s, z, m\}$ kümesinin bir alt kümesidir. Kaç tane vardır?

Malzemeleri tek tek gözden geçirin ve “pizzada var mı?” sorusunu evet için E, hayır için H ile cevaplayın. Her pizza, $\{\text{E}, \text{H}\}$ kümesinden 3 uzunluğunda bir dizgi verir: sucuklu ve mantarlı pizza EHE verir, sade pizza HHH verir. @fig:mpr-subsets hepsini gösteriyor.

::: figure fig:mpr-subsets {fig=s21-mpr-subsets width=1}
$\{s, z, m\}$ kümesinin 8 alt kümesi, her biri kendi E ve H dizgisinin üstünde. Dizginin ilk harfi “$s$ alt kümede mi?” sorusunu cevaplar, ikincisi $z$'yi, üçüncüsü $m$'yi sorar.
:::

Her alt küme tek bir dizgi verir. Her dizgi de tek bir alt küme geri verir: E olan malzemeleri alın. Böylece alt kümeler ve dizgiler birebir eşleşir ve alt küme sayısı dizgi sayısına eşittir: $2^3 = 8$.

::: theorem thm:mpr-subsets (Alt kümelerin sayısı)
$n$ elemanlı bir kümenin $2^n$ alt kümesi vardır.
:::

::: proof
Elemanları $a_1, a_2, \dots, a_n$ diye sabit bir sırayla yazın. Her $B$ alt kümesine, $a_j$ elemanı $B$'de ise $j$. yerinde E, değilse H olan, $\{\text{E}, \text{H}\}$ kümesinden $n$ uzunluğunda dizgiyi verin. Farklı alt kümeler bir $a_j$ elemanında ayrılır, bu yüzden dizgileri $j$. yerde ayrılır. Her dizgi bir alt kümeden gelir: $j$. yerinde E olan $a_j$ elemanlarının kümesinden. Demek ki bu kural alt kümeleri dizgilerle birebir eşleştirir ve @thm:mpr-strings uyarınca $2^n$ dizgi vardır.
:::

Bu ispat alt kümeleri doğrudan saymaz. Onları, sayması kolay olan dizgilerle eşleştirir. Bu kitaptaki sayımların çoğu böyle çalışır: aynı büyüklükte ve sayması daha kolay bir küme bulun.

::: example ex:mpr-toppings (8 malzemeli bir pizza)
Bir dükkân 8 malzeme sunuyor. Bir pizza bunların herhangi bir alt kümesini taşıyabilir, bu yüzden $2^8 = 256$ pizza vardır. Her pizzada en az bir malzeme olmak zorundaysa boş kümeyi çıkarırız ve 255 pizza kalır.
:::

::: example ex:mpr-divisors (72'nin bölenleri)
$72 = 2^3 \cdot 3^2$ sayısının kaç pozitif böleni vardır? Bir bölen, $a$ 0'dan 3'e ve $b$ 0'dan 2'ye kadar olmak üzere $2^a \cdot 3^b$ biçimindedir. S10'daki asal çarpanlara ayırmanın tekliği uyarınca farklı ikililer farklı bölenler verir. Böylece $4 \cdot 3 = 12$ bölen vardır.
:::

::: pitfall pit:mpr-power-order (Hangi sayı üs olur?)
“8 malzemeyle $8^2 = 64$ farklı pizza yapılır.” Bu, iki sayıyı birbirine karıştırır. 8 malzemenin her birinin 2 seçeneği vardır: içinde ya da dışında. Bu yüzden sayım $2 \cdot 2 \cdots 2 = 2^8$ olur. $k^n$ ifadesinde yerlerin sayısı olan $n$ üs, her yerdeki seçeneklerin sayısı olan $k$ ise tabandır.
:::

::: check chk:mpr-words
1. A, B ve C harflerinden 5 uzunluğunda kaç dizgi yapabilirsiniz?
2. 10 rakamdan 6 karakterlik kaç parola vardır? İngiliz alfabesinin 26 küçük harfinden kaç parola vardır?
3. $\{1, 2\}$ kümesinin alt kümelerini listeleyin ve her birinin dizgisini yazın.
4. Bir kümenin 1024 alt kümesi var. Kaç elemanı vardır?
:::
