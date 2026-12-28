---
title: "Sıralı listeler"
source: content/S20-sequences-and-series/01-number-patterns/01-npt-lists.md
source_hash: "707e535d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S8'de 5, 8, 11, 14 gibi sayı örüntülerini sürdürdünüz. Bir sonraki sayıyı bir [[step-rule]] ile, uzaktaki bir sayıyı da bir [[general-rule]] ile buldunuz. Bu kitapta bu tür listeleri kendileri için inceliyoruz. Onlara bir ad, bir gösterim ve kesin bir anlam veriyoruz.

## Diziler ve terimler

1, 4, 9, 16, 25 kare sayıları belirli bir sırayla gelir. İlki 1, ikincisi 4, beşincisi 25'tir. Belirli bir sırayla verilen, bir birinci sayısı, bir ikinci sayısı ve böyle devam eden sayı listesine **dizi** denir. Listedeki sayılar **dizinin terimi**dir.

::: definition def:npt-sequence (Dizi)
Dizi, belirli bir sırayla verilen bir sayı listesidir: bir birinci terim, bir ikinci terim, bir üçüncü terim ve böyle devam eder. Birinci terimi $a_1$, ikinci terimi $a_2$, $n$ konumundaki terimi $a_n$ ile yazarız. $n$ sayısı terimin indisidir. Dizinin tamamını $(a_n)$ ile ya da $a_1, a_2, a_3, \dots$ biçiminde yazarız.
:::

$a_n$ ifadesini “a indis n” diye okuyun. Başka diziler $b_n$ ya da $c_n$ gibi başka harfler kullanır. İndis konumu söyler, terim de o konumdaki sayıdır. Kareler için $a_5 = 25$'tir: indis 5, terim 25'tir.

Bir dizi bitebilir ya da sonsuza kadar sürebilir. 2, 4, 6, 8, 10 dizisinin beş terimi vardır ve biter. Bu, sonlu bir dizidir. Bütün çift sayıların 2, 4, 6, 8, ... dizisinin son terimi yoktur. Bu, sonsuz bir dizidir. Üç nokta “aynı biçimde böyle devam eder” demektir ve okuyucunun bu biçimi bilmesi gerekir. Sonsuz bir dizi için her terimi veren bir kurala ihtiyacımız vardır.

Terimlerin sırası dizinin bir parçasıdır. 1, 2, 3 ve 3, 2, 1 dizilerinde aynı sayılar vardır ama bunlar farklı dizilerdir, çünkü birinci terimleri farklıdır. Bir sayı geri de gelebilir. 1, 0, 1, 0, 1, 0, ... dizisinin sonsuz sayıda terimi vardır ama yalnızca iki farklı sayısı vardır.

::: example ex:npt-kinds (Çeşit çeşit diziler)
1. 1, 3, 5, 7, 9, ... tek sayıları, $a_1 = 1$ ve $a_4 = 7$ olan sonsuz bir dizidir.
2. $\frac17 = 0.142857142857\ldots$ sayısının ondalık rakamları 1, 4, 2, 8, 5, 7, 1, 4, 2, ... dizisini oluşturur. Burada $a_7 = a_1 = 1$'dir ve altı rakam tekrar tekrar geri gelir.
3. Sara, bir haftanın her gününün en yüksek sıcaklığını yazıyor: 21, 23, 22, 19, 18, 20, 24. Bu, 7 terimli sonlu bir dizidir. Bir kuralı yoktur ama yine de bir dizidir.
4. 2, 3, 5, 7, 11, 13, ... asal sayıları sonsuz bir dizi oluşturur. Terimleri için basit bir formülü kimse bilmez ama her terim belirlidir: $a_6 = 13$ ve $a_{100} = 541$.
:::

## Örüntülerden diziler

Birçok dizi bir [[growing-pattern]] ile ortaya çıkar. Örüntünün her şekli bir terim verir: şekildeki nokta, karo ya da çubuk sayısı. @fig:npt-triangles, S8'deki [[triangle-number|üçgensel sayıları]] gösteriyor. $n$. örüntüde $n$ satır vardır ve bu satırlarda 1, 2, ..., $n$ nokta bulunur. Sayımlar 1, 3, 6, 10, 15, ... dizisini oluşturur.

::: figure fig:npt-triangles {fig=s20-npt-triangles width=0.8}
Üçgensel sayılar. Her örüntünün, kendinden önceki örüntüden bir satır fazlası vardır ve yeni satır, eski alt satırdan bir nokta daha uzundur. Sayımlar 1, 3, 6, 10 ve 15'tir.
:::

Resim hemen bir adım kuralı verir. $n + 1$. örüntü, $n$. örüntüye $n + 1$ noktalık yeni bir satır eklenmiş hâlidir, yani $a_{n+1} = a_n + (n + 1)$. Bu kuralla $a_6 = 15 + 6 = 21$ ve $a_7 = 21 + 7 = 28$ olur. Bölüm 3, önceki terimlere ihtiyaç duymayan bir $a_n$ formülü bulur (@prop:gau-first-n).

## Dizi bir fonksiyondur

@fig:npt-arrows, kareleri konumlardan terimlere giden oklar olarak çiziyor. Her $n = 1, 2, 3, \dots$ konumu tek bir $a_n$ terimi alır. Bu, S17'deki [[function-machine|fonksiyon]] tanımının koşuludur (@def:dom-function): her girdi için tek bir çıktı.

::: figure fig:npt-arrows {fig=s20-npt-arrows width=0.8}
Kare sayılar dizisi bir fonksiyon olarak. Üst satırdaki her $n$ konumu, alt satırdaki $a_n = n^2$ terimine bir ok gönderir.
:::

Demek ki sonsuz bir dizi, tanım kümesi $1, 2, 3, \dots$ pozitif tam sayıları (sayma sayıları) kümesi olan bir fonksiyondur. $a_n$ terimi bu fonksiyonun $n$'deki değeridir. $a(n)$ değil $a_n$ yazarız ama anlam aynıdır. $k$ terimli sonlu bir dizi, tanım kümesi $1, 2, \dots, k$ olan bir fonksiyondur.

Bazı diziler indisi 0'dan başlayarak daha kolay yazılır. 2'nin kuvvetleri $1, 2, 4, 8, \dots$ biçimindedir ve $a_0 = 1$ ile $a_n = 2^n$ buluruz. $a_1 = 1$ ile $a_n = 2^{n-1}$ buluruz. İkisi de doğrudur. İndisin nereden başladığını her zaman söyleyin.

::: pitfall pit:npt-index (İndis ve terim)
Tom “$a_3 = 10$” ifadesini “3 terimi 10 konumundadır” diye okuyor. Bu ters okumadır. Küçük sayı konumdur, $=$ işaretinden sonraki sayı ise terimdir: üçüncü terim 10'dur. Aynı biçimde $a_{n+1}$, $a_n$'den sonraki terimdir ve $a_{2n}$, $2n$ konumundaki terimdir.
:::

::: check chk:npt-lists
1. 7'nin katları dizisinin ilk beş terimini yazın. $a_4$ kaçtır?
2. Asal sayılar dizisinde $a_n = 11$ olması için $n$ kaç olmalıdır?
3. 1, 2, 3, 4 ve 4, 3, 2, 1 aynı dizi midir? Nedenini söyleyin.
4. 3'ün kuvvetleri $1, 3, 9, 27, \dots$ biçimindedir. $n$ konumundaki terim için önce indis 0'dan, sonra indis 1'den başlayarak bir formül yazın.
:::
