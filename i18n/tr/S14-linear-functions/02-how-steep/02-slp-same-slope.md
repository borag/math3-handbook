---
title: Her yerde aynı eğim
source: content/S14-linear-functions/02-how-steep/02-slp-same-slope.md
source_hash: "fac83841"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$(0, -2)$ ve $(2, 1)$ noktalarından geçen bir doğru çizin. Cetvelle bakınca doğru $(4, 4)$ ve $(6, 7)$ noktalarından da geçer. Bu noktaların birkaç çifti arasındaki eğimi bulalım.

| Başlangıç | Bitiş | Yatay değişim | Düşey değişim | Eğim |
|---|---|---|---|---|
| $(0, -2)$ | $(2, 1)$ | 2 | 3 | $\tfrac{3}{2}$ |
| $(2, 1)$ | $(6, 7)$ | 4 | 6 | $\tfrac{6}{4} = \tfrac{3}{2}$ |
| $(0, -2)$ | $(6, 7)$ | 6 | 9 | $\tfrac{9}{6} = \tfrac{3}{2}$ |
| $(6, 7)$ | $(4, 4)$ | $-2$ | $-3$ | $\tfrac{-3}{-2} = \tfrac{3}{2}$ |

Yatay ve düşey değişimler farklıdır ama eğim her seferinde $\tfrac{3}{2}$'tür. Bu, bu dört noktaya özgü bir rastlantı mı? Hayır. Bu kısımda bir doğru üzerindeki her nokta çiftinin aynı eğimi verdiğini ispatlayacağız. Araç, S12'deki benzer üçgenlerdir.

## S12'den iki bilgi

S12'de ispatlanmış iki bilgiyi kullanıyoruz.

1. Bir doğru iki paralel doğruyu kestiğinde yöndeş açılar eşittir (S12, Bölüm 1).
2. Bir üçgenin iki açısı başka bir üçgenin iki açısına eşitse üçgenler benzerdir ve kenarları orantılıdır (S12, Bölüm 6).

İkinci bilgide “orantılı” şu demektir. Birinci üçgenin kenarları $a$, $b$ ve $c$ ise ve ikinci üçgenin eşit açıların karşısındaki kenarları $a'$, $b'$ ve $c'$ ise $\tfrac{a'}{a} = \tfrac{b'}{b} = \tfrac{c'}{c}$ olur. $\tfrac{a'}{a} = \tfrac{b'}{b}$ eşitliğinden $\tfrac{b}{a} = \tfrac{b'}{a'}$ de çıkar: bir üçgenin iki kenarının oranı, öbür üçgenin karşılıklı kenarlarının oranına eşittir.

Doğrularla ilgili bir bilgiyi de kullanıyoruz. Paralel olmayan iki farklı doğru tam olarak bir noktada kesişir. Bu yüzden düşey olmayan bir doğru, her düşey doğruyu tam olarak bir noktada keser. Özellikle, düşey olmayan bir doğrunun iki farklı noktasının birinci koordinatları farklıdır. O zaman aralarındaki yatay değişim 0 değildir ve aralarındaki eğim vardır.

## Teorem

::: theorem thm:slp-same (Her nokta çifti aynı eğimi verir)
$L$ düşey olmayan bir doğru olsun. $A$ ve $B$, $L$ üzerinde iki farklı nokta olsun; $C$ ve $D$ de $L$ üzerinde iki farklı nokta olsun. O zaman $A$'dan $B$'ye eğim, $C$'den $D$'ye eğime eşittir.
:::

::: proof
Önce $L$'nin yatay olduğunu varsayalım. O zaman bütün noktalarının ikinci koordinatı aynıdır, bu yüzden her düşey değişim 0'dır ve iki eğim de 0'dır.

Şimdi $L$'nin yatay olmadığını varsayalım. $L$ düşey olmadığı için yatay değişimler 0 değildir. @prop:slp-order gereği $A$ ile $B$'nin ve $C$ ile $D$'nin adlarını değiştirebiliriz. Bu yüzden $B$'nin $A$'nın sağında, $D$'nin $C$'nin sağında olduğunu varsayabiliriz. O zaman iki yatay değişim de pozitiftir.

$A$ ve $B$ için eğim üçgenini @fig:slp-similar içindeki gibi çizin. Üçüncü köşesi $E$'dir: $A$ ile aynı yükseklikte olan ve $B$'nin tam yukarısında ya da aşağısında bulunan noktadır. $AE$ kenarı yataydır ve uzunluğu $A$'dan $B$'ye yatay değişimdir. $EB$ kenarı düşeydir ve uzunluğu işareti olmadan düşey değişimdir. $E$'deki açı diktir. Aynı biçimde $C$ ve $D$ için $C F D$ eğim üçgenini çizin.

$AE$ ve $CF$ kenarları iki yatay doğru üzerindedir ve iki yatay doğru paraleldir. $L$ doğrusu ikisini de keser. $A$'da, sağa giden yatay ışın ile $L$ boyunca sağa, $B$'ye doğru giden ışın arasındaki açı, $C$'deki açının yöndeşidir. 1. bilgiye göre bu iki açı eşittir. Böylece $AEB$ ve $CFD$ üçgenlerinin iki açısı eşittir: $E$ ve $F$'deki dik açılar ile $A$ ve $C$'deki açılar. 2. bilgiye göre üçgenler benzerdir ve
$$\frac{EB}{AE} = \frac{FD}{CF}.$$
Sol taraf, $A$'dan $B$'ye düşey değişimin işaretsiz hâlinin yatay değişime bölümüdür. Sağ taraf $C$ ve $D$ için aynıdır.

İşaretleri kontrol etmek kalıyor. $B$ ve $D$ noktaları $L$ üzerinde $A$ ve $C$'nin sağındadır. $L$ sağa doğru yükseliyorsa iki düşey değişim de pozitiftir. $L$ sağa doğru alçalıyorsa iki düşey değişim de negatiftir. Her iki durumda da iki eğimin işareti ve mutlak değeri aynıdır. Yani eşittirler.
:::

::: figure fig:slp-similar {fig=s14-slp-similar width=0.6}
Aynı doğru üzerinde iki eğim üçgeni. $A$'dan $B$'ye giden küçük üçgenin yatay değişimi 2, düşey değişimi 1'dir. $C$'den $D$'ye giden büyük üçgenin yatay değişimi 6, düşey değişimi 3'tür. $A$ ve $C$'deki işaretli açılar eşittir, bu yüzden üçgenler benzerdir ve $\tfrac{1}{2} = \tfrac{3}{6}$.
:::

Teorem, yalnızca iki nokta arasındaki eğimden değil, bir doğrunun eğiminden söz etmemizi sağlar. Bulmak için doğrunun herhangi iki noktasını alabiliriz. Yatay bir doğrunun eğimi 0'dır. Düşey bir doğrunun eğimi tanımsızdır, çünkü üzerindeki her yatay değişim 0'dır.

Teorem, S12'nin geometrisinin bu kitaba girdiği yerdir. Bu teorem olmasa bir doğru, ilke olarak bir noktanın yakınında hızla yükselip başka bir noktanın yakınında yavaş yükselebilirdi. Benzer üçgenler bunu dışarıda bırakır. Bir doğrunun dikliği her yerde aynıdır.

::: example ex:slp-line (Herhangi iki nokta olur)
Bir doğru $(-1, 4)$ ve $(3, -4)$ noktalarından geçiyor. Eğimi $\frac{(-4) - 4}{3 - (-1)} = \frac{-8}{4} = -2$'dir. $(1, 0)$ noktası da bu doğru üzerindedir. Onunla da aynı cevabı buluruz: $(-1, 4)$'ten $(1, 0)$'a eğim $\frac{0 - 4}{1 - (-1)} = \frac{-4}{2} = -2$'dir.
:::

## Üç nokta için bir test

Teorem bir test de verir. Üç nokta ne zaman bir doğru üzerindedir?

::: proposition prop:slp-test (Bir doğru üzerindeki nokta)
$L$, eğimi $m$ olan düşey olmayan bir doğru olsun ve $A$, $L$ üzerinde bir nokta olsun. $C$, birinci koordinatı $A$'nın birinci koordinatından farklı olan bir nokta olsun. O zaman $C$, ancak ve ancak $A$'dan $C$'ye eğim $m$ ise $L$ üzerindedir.
:::

::: proof
$C$, $L$ üzerindeyse @thm:slp-same gereği $A$'dan $C$'ye eğim $m$'dir.

Şimdi $A$'dan $C$'ye eğimin $m$ olduğunu varsayalım. $C = (x, y)$ ve $A = (x_1, y_1)$ olsun. $L$ düşey olmadığı için $C$'den geçen düşey doğruyu tek bir $C' = (x, y')$ noktasında keser. $C'$ noktası $L$ üzerindedir, bu yüzden $A$'dan $C'$'ye eğim $m$'dir. Öyleyse
$$y - y_1 = m \times (x - x_1) \quad \text{ve} \quad y' - y_1 = m \times (x - x_1).$$
Sağ taraflar eşittir, bu yüzden $y - y_1 = y' - y_1$ ve $y = y'$ olur. Yani $C = C'$ ve $C$, $L$ üzerindedir.
:::

::: example ex:slp-three (Üç nokta)
1. $A = (1, 1)$, $B = (3, 5)$ ve $C = (6, 11)$ bir doğru üzerinde mi? $A$'dan $B$'ye eğim $\tfrac{4}{2} = 2$'dir. $A$'dan $C$'ye eğim $\tfrac{10}{5} = 2$'dir. Eğimler eşittir, bu yüzden @prop:slp-test ile $C$, $AB$ doğrusu üzerindedir.
2. $A = (0, 0)$, $B = (2, 2)$ ve $C = (5, 6)$ bir doğru üzerinde mi? $A$'dan $B$'ye eğim 1, $A$'dan $C$'ye eğim $\tfrac{6}{5}$'dır. Eğimler farklıdır, bu yüzden üç nokta bir doğru üzerinde değildir. Kareli kâğıtta fark küçüktür ve hızlı bir çizim bizi yanıltabilir. Karar veren eğimlerdir.
:::

İkinci durum, neden yalnızca bir çizime güvenmeyip ispat yaptığımızı gösterir. Cetvelin ve kalemin bir kalınlığı vardır. $x = 5$ için $AB$ doğrusu $(5, 5)$ noktasından geçer, yani $C$ doğrunun yalnızca bir kare yukarısındadır. Beş kare uzunluğundaki bir doğrunun yanında bunu gözle kaçırmak kolaydır.

::: example ex:slp-find-point (Testi kullanmak)
$A = (2, -1)$ noktasından geçen ve eğimi $\tfrac{2}{3}$ olan doğru, birinci koordinatı 8 olan bir noktadan geçer. Bu noktanın ikinci koordinatı $y$'yi bulun.

Adım 1. $A$'dan yeni noktaya yatay değişim $8 - 2 = 6$'dır.

Adım 2. Eğim $\tfrac{2}{3}$ olduğu için düşey değişim $\tfrac{2}{3} \times 6 = 4$'tür.

Adım 3. İkinci koordinat $(-1) + 4 = 3$'tür. Nokta $(8, 3)$'tür.

Adım 4. Kontrol edin: $(2, -1)$'den $(8, 3)$'e eğim $\tfrac{4}{6} = \tfrac{2}{3}$'dir.
:::

::: pitfall pit:slp-longer (Daha uzun bir doğru daha dik değildir)
Leo, $(0, 0)$ ve $(2, 3)$ noktalarından geçen doğruyu ve $(0, 0)$ ve $(8, 12)$ noktalarından geçen doğruyu çiziyor. İkinci doğrunun daha dik olduğunu söylüyor, çünkü ikincisi 12 yükseliyor, birincisi yalnızca 3. Oysa eğimler $\tfrac{3}{2}$ ve $\tfrac{12}{8} = \tfrac{3}{2}$'tür. Birinci doğrunun iki noktası ikinci doğru üzerinde de bulunur, yani bu aynı doğrudur. Düşey değişimin büyüklüğü tek başına dikliği söylemez. Bunu yalnızca düşey değişimin yatay değişime bölümü söyler.
:::

::: check chk:slp-same
1. Bir doğru $(1, 2)$ ve $(4, 11)$ noktalarından geçiyor. Eğimini bulun. Sonra $(2, 5)$ noktasının $(1, 2)$ ile aynı eğimi verdiğini kontrol edin.
2. $(0, 5)$, $(2, 1)$ ve $(5, -5)$ bir doğru üzerinde mi?
3. $(-2, 3)$ noktasından geçen ve eğimi $-\tfrac{1}{2}$ olan doğru, birinci koordinatı 4 olan bir noktadan geçer. Noktayı bulun.
4. @thm:slp-same ispatında iki yatay değişimin de pozitif olduğunu neden varsayabiliriz?
:::
