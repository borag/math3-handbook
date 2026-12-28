---
title: "Neler biliniyor"
source: content/T4-elliptic-curves/11-congruent-numbers/06-cnum-known.md
source_hash: "57c2a07f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölümde iki tür sonuç vardır. Bazıları tek tek sayılara bir noktayla ya da bir sayımla karar verir. Ötekiler $n$ sayılarının bütün bir ailesi hakkındadır. Bu kısım ikinci türü bir araya getirir ve hangilerinin teorem olduğunu, hangilerinin bir sanıya dayandığını belirtir.

## 5, 6 ve 7 için öngörü

$n \equiv 5, 6$ ya da $7 \pmod 8$ olsun. $m$ karesiz olmak üzere $n = mk^2$ ise $n \not\equiv 0, 4 \pmod 8$ olduğundan $k$ tek sayıdır. Bu yüzden $k^2 \equiv 1 \pmod 8$ ve $m \equiv n \pmod 8$ olur. @thm:cnum-parity gereğince $E_m$ eğrisinin kök numarası $-1$'dir. O zaman L-fonksiyonunun fonksiyonel denklemi, $L(E_m, s)$ fonksiyonunun $s = 1$ noktasında, mertebesi bir tek sayı olan bir sıfırının olmasını gerektirir. Birch ve Swinnerton-Dyer sanısı rankın bu mertebeye eşit olduğunu söyler, bu yüzden rankın en az 1 olduğunu öngörür.

::: remark rem:cnum-five-six-seven (5, 6 ve 7 için sanı)
Sanı: $n \equiv 5, 6$ ya da $7 \pmod 8$ olan her $n \geq 1$ tam sayısı bir kongrüent sayıdır.
:::

Yukarıdaki akıl yürütme gereğince bu, Birch ve Swinnerton-Dyer sanısının bir sonucudur. Sanının tamamı gerekmez: parite ifadesi, yani rank ile sıfır olma mertebesinin paritesinin aynı olması yeter. @thm:cnum-parity teoreminin 3. maddesi, Ш sonlu olduğunda rankın paritesini ispatlar. Demek ki sanı, bu $n$'ler için Ш$(E_n)$ grubunun sonlu olmasından da çıkar. OpenAI'ın ikisi de 19 Aralık 2026 tarihli olan iki ön baskısı, bu ifadeler hakkında iddialar öne sürüyor. Biri, $\mathbb{Q}$ üzerindeki her eliptik eğri için rank ile analitik rankın eşit olduğunu öne sürüyor [@openai2026dc]. Öteki, Ш grubunun bir sayı cismi üzerindeki her eliptik eğri için sonlu olduğunu öne sürüyor [@openai2026dd]. Bu satırlar yazılırken ikisi de hakem değerlendirmesinden geçmemiştir ve bu bölüm onları kullanmaz.

@fig:cnum-table, 100'e kadar verileri gösterir. 5, 6 ve 7 satırlarındaki her sayı kongrüenttir; bunlar toplam 36 sayıdır. 1, 2 ve 3 satırlarında yalnızca 41, 65 ve 34 kongrüenttir. 0 ve 4 satırlarında $4m$ ve $8m$ sayıları vardır; bunlar, @sec:cnum-problem kısmındaki indirgeme gereğince, ancak ve ancak sırasıyla $m$ ya da $2m$ kongrüentse kongrüenttir.

::: figure fig:cnum-table {fig=t4-cnum-table width=0.95}
1'den 100'e kadar olan sayılar, 8 modülündeki kalanlarına göre sekiz satırda; 50 kongrüent sayı dolu gösterilmiştir. 5, 6 ve 7 satırları, her birinde 12 sayı olmak üzere, tamamen doludur. 1 satırında 41 ve 65, 2 satırında 34 vardır, 3 satırında hiç yoktur. 0 ve 4 satırlarında 5 ve 6 sayı vardır.
:::

## Heegner'in asalları

Bu sınıflardaki en küçük $n$'ler için sanı bir teoremdir.

::: proposition prop:cnum-heegner (Heegner ve Monsky, ispatsız)
$p$ tek sayı olan bir asal olsun.

1. $p \equiv 5$ ya da $7 \pmod 8$ ise $p$ bir kongrüent sayıdır.
2. $p \equiv 3 \pmod 4$ ise $2p$ bir kongrüent sayıdır.
:::

Bunlar, 5, 6 ve 7 sınıflarında tek sayı olan bir tane asal çarpanı olan $n$'lerdir, çünkü $2p \equiv 6 \pmod 8$ ancak ve ancak $p \equiv 3 \pmod 4$ ise sağlanır. Heegner bu durumların bazılarını 1952'de ispatladı [@heegner1952], Birch ve Stephens bunları genişletti. Monsky ispatı tamamladı [@tian2014, Açıklama 1.2].

Bunu ispatlamıyoruz, ama fikir şudur. $E_n$ eğrisi, bir modüler eğrinin $\mathbb{Q}$ üzerinde tanımlı bir dönüşüm altındaki görüntüsüdür. Modüler eğrinin, sanal kuadratik bir düzenle karmaşık çarpımı olan özel noktaları, $E_n$ eğrisinin daha büyük bir sayı cismi üzerindeki noktalarına gider. Böyle bir noktanın $\mathbb{Q}$'ya inen izi bir rasyonel nokta, bir Heegner noktası verir. Zor olan, bunun $O$, $(0, 0)$, $(\pm n, 0)$ noktalarından biri olmadığını göstermektir. O zaman @thm:cnum-torsion gereğince bu, sonsuz mertebeli bir noktadır ve $n$ kongrüenttir.

Yöntem bir nokta verir, ama küçük bir nokta vermez. $n = 157$ için @sec:cnum-torsion kısmındaki üçgenin hipotenüsünün payı 48 basamaklıdır. $53 \equiv 5$ ve $79 \equiv 7 \pmod 8$ asalları için, $H = 200$ ile çalıştırılan @alg:cnum-search hiçbir nokta bulmaz. İkisi de @prop:cnum-heegner gereğince kongrüenttir ve üçgenler vardır ama daha büyüktür. Demek ki önerme, sabit bir yüksekliğe kadar yapılan bir aramanın görebileceğinden fazlasını söyler.

$p \equiv 1 \pmod 8$ olan asallar için iki durum da ortaya çıkar: 17 kongrüent değildir, 41 ise kongrüenttir. 100'ün altında 1, 2 ve 3 sınıflarındaki üç kongrüent sayının küçük noktaları vardır ve @alg:cnum-search bunları hemen bulur:

| $n$ | $n \bmod 8$ | $E_n$ eğrisinin noktası | Üçgen |
| --- | --- | --- | --- |
| 34 | 2 | $(-2, 48)$ | $24$, $17/6$, $145/6$ |
| 41 | 1 | $(-9, 120)$ | $40/3$, $123/20$, $881/60$ |
| 65 | 1 | $(-260/9, 8450/27)$ | $65/6$, $12$, $97/6$ |

Bu $n$'ler için kök numarası $+1$'dir, bu yüzden Ш sonluysa rank çifttir ve o zaman en az 2'dir. Bu durumda her eğrinin, tablonun göstermediği ikinci bir bağımsız noktası vardır.

## Tian teoremi

Tian 2014'te sanıyı, asal çarpan sayısı istenildiği gibi seçilebilen sonsuz çoklukta $n$ için ispatladı.

::: proposition prop:cnum-tian (Tian, ispatsız)
Her $k \geq 0$ tam sayısı ve 8 modülündeki 5, 6 ve 7 kalan sınıflarının her biri için, o sınıfta tek sayı olan tam $k + 1$ tane asal çarpanı olan sonsuz çoklukta karesiz kongrüent sayı vardır.
:::

Bu, [@tian2014, Teorem 1.1] sonucudur. $k = 0$ durumu @prop:cnum-heegner önermesidir, $k = 1$ durumu ise Monsky ve Gross'a aittir. Tian'ın ispatı da Heegner noktalarını kullanır. Bunları asalların çarpımları için kurar ve $k$ üzerine tümevarımla sonsuz mertebeli olduklarını gösterir. Bu, sanıyı bütün $n$'ler için ispatlamaz: teorem her sınıfta sonsuz çoklukta $n$ verir, hepsini vermez.

## Kongrüent olmayan sayılar

$n \equiv 1, 2, 3 \pmod 8$ için kök numarası $+1$'dir ve Ш sonluysa rank çifttir. O zaman $n$ ancak ve ancak rank en az 2 ise kongrüenttir. Goldfeld sanısı, karesiz $n \equiv 1, 2, 3 \pmod 8$ sayıları arasında yoğunluğu 1 olan bir küme için $L(E_n, 1) \neq 0$ olduğunu öngörür. O zaman Coates ve Wiles teoremi gereğince rank 0'dır, dolayısıyla bu $n$'ler kongrüent değildir. Smith, kongrüent sayılar hakkındaki ifadeyi doğrudan ispatladı. Yoğunluğu 1 olan bir küme için, 2'nin kuvvetlerine ait Selmer grupları rankı 0 olmaya zorlar [@smith2026, Teorem 1.2; @burungaletian2026, Teorem 3.3]. İspatı ikinci bir makalede tamamlanır [@smith2026b]. Burungale ve Tian 2026'da, Smith'in teoreminden yola çıkarak, yoğunluğu 1 olan bir küme için $L(E_n, 1) \neq 0$ olduğunu ispatladı [@burungaletian2026, Teorem 1.2]. Yoğunluğu 1 olan bir küme sonsuz sayıda $n$'yi dışarıda bırakabilir, dolayısıyla bu teoremler verilen bir $n$ için karar vermez.

OpenAI'ın 7 Ekim 2026 tarihli bir ön baskısı, $\mathbb{Q}$ üzerindeki her eliptik eğri için, analitik rankın 0 ve 1 olduğu durumların her birinin, eğrinin kuadratik burguları arasında $\frac12$ yoğunluğuna sahip olduğunu öne sürüyor [@openai2026p]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz.

Daha eski ve daha zayıf bir sonucun, bir ortalamadan çıkan kısa bir ispatı vardır. Heath-Brown, Bölüm 5'teki $s$ Selmer rankını karesiz $n$'ler üzerinden ortalama olarak inceledi [@heathbrown1993; @heathbrown1994]. $n \equiv 1 \pmod 8$ olan karesiz $n \leq X$ sayıları üzerinden $2^s$ ortalamasının, $X$ büyürken 3'e yakınsadığını, $n \equiv 3 \pmod 8$ için de aynısının geçerli olduğunu ispatladı. Bunu kaynaktan alıyoruz.

::: proposition prop:cnum-third (Üçte biri kongrüent değildir)
$\varepsilon > 0$ olsun. Yeterince büyük her $X$ için, $n \equiv 1 \pmod 8$ olan karesiz $n \leq X$ tek sayılarının en az $1/3 - \varepsilon$ oranındaki kısmı kongrüent değildir. Aynısı $n \equiv 3 \pmod 8$ için de geçerlidir.
:::

::: proof
1 ya da 3 sınıfını sabitleyin ve $f$, bu sınıftaki $n \leq X$ sayıları içinde $s = 0$ olanların oranı olsun. @thm:cnum-parity teoreminin 2. maddesi gereğince $s$ çifttir. Bu yüzden $s = 0$ iken $2^s = 1$, aksi hâlde $2^s \geq 4$ olur. O zaman $2^s$ ortalaması en az $f + 4(1 - f) = 4 - 3f$ olur. Heath-Brown teoremi gereğince bu ortalama büyük $X$ için en çok $3 + 3\varepsilon$ olur, bu yüzden $f \geq 1/3 - \varepsilon$ olur. $s = 0$ için @sec:tdsc-selmer kısmındaki $r \leq s$ sınırı gereğince rank 0'dır, bu yüzden @thm:cnum-congruent-rank gereğince $n$ kongrüent değildir.
:::

1000'in altındaki veriler daha ileri gider. $n \equiv 1$ ya da $3 \pmod 8$ olan 199 karesiz $n < 1000$ tek sayısından yalnızca 34'ü Tunnell testini geçer, öteki 165'i ise @thm:cnum-tunnell gereğince kongrüent değildir. Tablo, karesiz bir $n$'nin durumunu sınıfına göre özetler.

| $n \bmod 8$ | Kök numarası | İspatlanan | Öngörülen |
| --- | --- | --- | --- |
| 1, 2, 3 | $+1$ | yoğunluğu 1 olan bir $n$ kümesi için kongrüent değil; Tunnell ölçütü sağlanmıyorsa kongrüent değil (@thm:cnum-tunnell); bir nokta bulunduğunda kongrüent | ancak ve ancak ölçüt sağlanıyorsa kongrüent |
| 5, 6, 7 | $-1$ | $p$ ve $2p$ için (@prop:cnum-heegner) ve Tian'ın aileleri için (@prop:cnum-tian) kongrüent; bir nokta bulunduğunda kongrüent | her zaman kongrüent |

@fig:cnum-history bu bölümün sonuçlarını sıraya koyar.

::: figure fig:cnum-history {fig=t4-cnum-history width=0.95}
Kongrüent sayı probleminin, olayları eşit aralıklarla yerleştirilmiş bir zaman çizgisi. Fibonacci'nin 5 için bulduğu karelerden oluşan diziden (1225) ve Fermat'nın 1 için ispatından (1670'te basıldı) Heegner'in asallarına (1952) uzanır. Sonra Tunnell ölçütü (1983), Monsky'nin asal durumlarını tamamlaması (1990), Heath-Brown'ın ortalamaları (1993 ve 1994) ve Tian teoremi (2014) gelir.
:::

::: check chk:cnum-known
1. 101 bir kongrüent sayı mıdır? 38?
2. @rem:cnum-five-six-seven için verilen akıl yürütmenin hangi parçası ispatlanmamıştır?
3. 41 sayısı kongrüenttir ve $41 \equiv 1 \pmod 8$ olur. Ш$(E_{41})$ sonluysa bu, $E_{41}$ eğrisinin rankı hakkında ne söyler?
:::
