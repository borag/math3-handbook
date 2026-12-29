---
title: Toplamlar için sekiz kural
source: content/F13-proof-theory/01-hilberts-program/01-hilp-opening.md
source_hash: "bab60f21"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2 + 2 = 4$ eşitliğini ispatlamak için ne gerekir? Sembol dizgileriyle bir oyun kuruyoruz ve bu eşitlik, oyunda ulaşılabilen bir dizgidir. Oyun o kadar küçüktür ki tamamını görebilirsiniz. Bu bölümün sorusunu soracak kadar da büyüktür: Oyun yanlış bir eşitliğe ulaşabilir mi?

## Terimler ve kurallar

Bir *kapalı terim*, $0$ sembolünden başlanarak kurulur. $t$ bir terimse $S(t)$ bir terimdir. $t$ ve $u$ terimse $(t + u)$ bir terimdir. Kuşkuya yer kalmadığında parantezleri yazmayız ve $S(S(0))$ için $SS0$ yazarız. $S$ sembolü “sonraki sayı” demektir, yani $SS0$, 2'nin bir adıdır. Eşitlik, $t$ ve $u$ gibi iki terimle kurulan bir $t = u$ dizgisidir.

Sekiz kural vardır. Bunların üçünde çizginin üstünde eşitlik yoktur, bu yüzden bir türetim bunlarla başlayabilir. $t$, $u$, $v$ harfleri herhangi terimlerin yerine geçer.

$$ \frac{}{t = t} \qquad \frac{t = u}{u = t} \qquad \frac{t = u \quad u = v}{t = v} \qquad \frac{t = u}{St = Su} $$ {#eq:hilp-rules-equality}

$$ \frac{t = u}{t + v = u + v} \qquad \frac{t = u}{v + t = v + u} \qquad \frac{}{t + 0 = t} \qquad \frac{}{t + Su = S(t + u)} $$ {#eq:hilp-rules-sum}

İlk altı kural eşitliğin nasıl işlediğini söyler. Toplamlar hakkında bir şey bilen kurallar yalnızca son ikisidir: 0'ın ve sonraki sayının nasıl ekleneceğini söylerler. *Türetim*, her eşitliğin kendinden önceki eşitliklerden bir kuralla çıktığı bir eşitlikler listesidir.

::: example ex:hilp-two-plus-two ($2 + 2 = 4$)
Bu listenin yedi satırı vardır. Sağdaki sütun, kuralı ve kullandığı satırları söyler.

| Satır | Eşitlik | Gerekçe |
| --- | --- | --- |
| 1 | $SS0 + SS0 = S(SS0 + S0)$ | $S$ ile toplam |
| 2 | $SS0 + S0 = S(SS0 + 0)$ | $S$ ile toplam |
| 3 | $SS0 + 0 = SS0$ | $0$ ile toplam |
| 4 | $S(SS0 + 0) = SSS0$ | 3'ün iki yanına $S$ |
| 5 | $SS0 + S0 = SSS0$ | 2 ve 4'ün zinciri |
| 6 | $S(SS0 + S0) = SSSS0$ | 5'in iki yanına $S$ |
| 7 | $SS0 + SS0 = SSSS0$ | 1 ve 6'nın zinciri |
:::

Bu listeyi kontrol etmek için sayının ne olduğunu bilmeniz gerekmez. Dizgileri karşılaştırırsınız. Bölümün başındaki @fig:hilp-opening aynı türetimi ağaç olarak çizer. Burada her satır bir kez kullanılır. İki kez kullanılan bir satır, ağaçta iki kez yer alırdı.

## Oyun $0 = S0$ eşitliğine ulaşabilir mi?

$0 = S0$ türetilebilseydi oyunun hiçbir değeri kalmazdı. Uzun süre deneyip başaramayabiliriz, ama bu bir ispat değildir, çünkü sonsuz sayıda türetim vardır. Bütün türetilebilir eşitliklerin taşıdığı, $0 = S0$ eşitliğinin ise taşımadığı bir özelliğe ihtiyacımız var.

Listeye yeniden bakın. Yedi eşitliğin her birinde iki yandaki $S$ sembollerinin sayısı aynıdır: dört, üç, iki, üç, üç, dört, dört. Aradığımız özellik budur.

::: proposition prop:hilp-toy-consistent (Toplam kuralları tutarlıdır) {lean="none: a formal proof of this statement in Lean is an exercise of this chapter, and the library has no version of it yet"}
$t = u$ eşitliğinin sekiz kuraldan bir türetimi varsa, $t$ ve $u$ içindeki $S$ sembollerinin sayısı aynıdır. Özel olarak, $0 = S0$ eşitliğinin hiçbir türetimi yoktur.
:::

::: proof
$|t|_S$, $t$ içindeki $S$ sembollerinin sayısı olsun. Türetimi satır satır izleriz ve her kuralın özelliği koruduğunu kontrol ederiz.

$t = t$ eşitliği bu özelliği taşır. $|t|_S = |u|_S$ ise $|u|_S = |t|_S$. Buna ek olarak $|u|_S = |v|_S$ ise $|t|_S = |v|_S$. Diğer kurallar $|St|_S = |t|_S + 1$ ve $|t + v|_S = |t|_S + |v|_S$ eşitliklerini kullanır. $|t|_S = |u|_S$ ise $|St|_S = |Su|_S$ olur ve $t$ ile $u$'nun aynı yanına eklenen bir $v$ terimi ikisine de aynı sayıda sembol ekler. $0$ sembolünde $S$ yoktur, bu yüzden $|t + 0|_S = |t|_S$. $t + Su$ ve $S(t + u)$ içinde, $t$'deki ve $u$'daki $S$ sembolleriyle birlikte bir $S$ daha vardır.

Demek ki bir türetimin her satırı bu özelliği taşır. $0 = S0$ eşitliğinin sol yanında hiç $S$ yoktur, sağ yanında bir tane vardır.
:::

Bu ispatın neleri kullandığına bakın. Hepsi sonlu olan sembol dizgilerinden söz eder. Sembolleri sayar. Bir satırlar listesi boyunca, her durumda kontrol edilebilen “iki sayı eşittir” önermesi için tümevarım kullanır. Bütün sayıların kümesinden hiç söz etmez ve eşitliklerin doğru olduğunu hiçbir yerde söylemez. Sonsuz kümelere inanmayan biri de onu kabul edebilir.

Bu özellik, türetilebilir eşitlikleri eksiksiz biçimde de betimler. $\bar{n}$, $n$ tane $S$ sembolü içeren $S \cdots S0$ terimi, yani $n$'nin *sayı terimi* olsun. $t$ içinde $n$ tane $S$ sembolü varsa $t = \bar{n}$ eşitliğinin bir türetimi vardır. Bu, $t$ üzerinde tümevarımla görülür. $0$ için ilk kuralı kullanın, $St$ için iki yana $S$ koyun. $t = \bar{m}$ ve $u = \bar{n}$ olmak üzere $t + u$ için, bir toplamın yanlarına ilişkin iki kuraldan $t + u = \bar{m} + \bar{n}$ elde ederiz. Sonra @ex:hilp-two-plus-two içindeki gibi $n$ adım, $m + n$'nin sayı terimine ulaşır. Dolayısıyla $t$ ve $u$'nun ikisinde de $n$ tane $S$ sembolü varsa $t = \bar{n}$ ve $\bar{n} = u$ eşitliklerinin, böylece $t = u$ eşitliğinin de türetimleri vardır.

## Belli bir büyüklüğe kadar bütün eşitlikler

Kaç eşitlik türetilebilir? Bir terimi, parantezleri saymadan, içindeki $0$, $S$ ve $+$ sembollerinin sayısıyla ölçün. 1, 2, 3, 4 ve 5 sembollü 1, 1, 2, 4 ve 9 kapalı terim vardır, yani en çok beş sembollü 17 terim. Bunlar $17 \cdot 17 = 289$ eşitlik verir. İspatladığımıza göre bir eşitlik, iki yanındaki $S$ sembollerinin sayısı aynı olduğunda türetilebilir ve sayınca bunlardan 83 tane buluruz. @fig:hilp-equations hepsini gösterir.

::: figure fig:hilp-equations {fig=f13-hilp-equations width=0.8}
En çok beş sembollü 17 kapalı terim, $S$ sembollerinin sayısına göre sıralanmış olarak bir karenin iki kenarında. Koyu bir hücre, türetimi olan bir eşitliktir ve bunlardan 83 tane vardır. Koyu hücreler beş kare blok oluşturur, 0'dan 4'e kadar her sayı için bir tane. Boş hücreler, türetimi olmayan 206 eşitliktir ve $0 = S0$ bunlardan biridir.
:::

Kuralları bilen, ama saymak hakkında hiçbir şey bilmeyen bir makineye de sorulabilir. Makine, öncülü olmayan üç kuralın örnekleriyle başlar ve yeni bir şey çıkmayana kadar öbür beş kuralı uygular. Bütün satırlardaki bütün terimlerin en çok beş sembolü varsa 83 eşitlikle durur. Program @sec:hilp-computing kısmındadır.

Bu küçük oyun, bütün bölüm için bir modeldir. Toplamların yerine aritmetiği, analizi ya da kümeler teorisini ele almak isteriz. Sekiz kuralın yerinde mantığın kuralları ve bir aksiyom listesi olacaktır. Soru aynı kalır: Oyunun hiçbir zaman $0 = 1$'e ulaşmadığı böyle basit araçlarla görülebilir mi?

::: check chk:hilp-opening

1. $2 + 2 = 4$ türetimi, toplamlar için son kuralın sonlu sayıda kullanımından sonra neden biter?
2. $(S0 + 0) + S0 = SS0$ eşitliğinin bir türetimi var mıdır? Bir türetim yazmadan cevaplayın.
3. $t + u = t$ kuralını ekleseydik @prop:hilp-toy-consistent ispatının hangi parçası geçersiz olurdu?
:::
