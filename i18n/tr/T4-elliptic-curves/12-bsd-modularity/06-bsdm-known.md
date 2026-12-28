---
title: "Neler ispatlandı"
source: content/T4-elliptic-curves/12-bsd-modularity/06-bsdm-known.md
source_hash: "253c83ab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sanı genel olarak ispatlanmamıştır, ama bazı parçaları teoremdir. Bunlar modülerlik teoremini ya da, karmaşık çarpımlı eğriler için, daha eski olan Hecke karakterleri teorisini gerektirir. Bu kısım onları ispatsız listeler. OpenAI'ın 7 Ekim 2026 tarihli bir ön baskısı, bir $q$ asalı için $q$-kuvvet Selmer grubunun korankı $0$ ya da $1$ olan her eğri için güçlü biçimi öne sürüyor [@openai2026o]. Ш$(E)$ sonluysa bu korank, $E(\mathbb{Q})$ grubunun rankıdır. Ön baskı, 2 ya da daha büyük bir korank için hiçbir şey öne sürmez. OpenAI'ın daha sonraki iki ön baskısının ikisi de 19 Aralık 2026 tarihlidir. Biri, $\mathbb{Q}$ üzerindeki her eliptik eğri için zayıf biçimi öne sürüyor [@openai2026dc]. Öteki, Ш grubunun bir sayı cismi üzerindeki her eliptik eğri için sonlu olduğunu öne sürüyor [@openai2026dd]. Bu satırlar yazılırken üç ön baskının hiçbiri hakem değerlendirmesinden geçmemiştir ve bu bölüm onları kullanmaz.

## Analitik rank 0 ve 1

İlk sonuç, Bölüm 10'daki karmaşık çarpımlı eğriler için geldi. Coates ve Wiles 1977'de, $E$ karmaşık çarpımlıysa ve $L(E, 1) \ne 0$ ise $E(\mathbb{Q})$ grubunun sonlu olduğunu ispatladı [@coates1977]. $\mathbb{Z}[i]$ ile karmaşık çarpımı olan $y^2 = x^3 - x$ için program $L(E, 1) = 0.6555143886$ verir. Bu, 0'dan uzaktır ve @prop:bsdm-37-check içindeki gibi bir hata sınırı bunu kesin kılar. Demek ki rank 0'dır; Fermat bunu inişle biliyordu: 1 bir kongrüent sayı değildir (@thm:cnum-congruent-rank). Analitik rankın en çok 1 olduğu genel durum on yıl sonra geldi.

::: theorem thm:bsdm-gross-zagier-kolyvagin (Gross-Zagier ve Kolyvagin)
$E$, $\mathbb{Q}$ üzerinde $r_{\mathrm{an}} \le 1$ olan bir eliptik eğri olsun. O zaman $E(\mathbb{Q})$ grubunun rankı $r_{\mathrm{an}}$'a eşittir ve Ш$(E)$ sonludur.
:::

Bunu ispatsız ifade ediyoruz. $K$ bir sanal kuadratik cisim olsun. Gross ve Zagier, $L'(E/K, 1)$'in bir $P_K$ Heegner noktasının kanonik yüksekliğinin bir katı olduğunu ispatladı [@gross1986]. Bu yüzden $L'(E/K, 1) \ne 0$ olması $P_K$'nin sonsuz mertebeli olmasını gerektirir. Kolyvagin, Selmer gruplarını, dolayısıyla rankı ve Ш'yi sınırlamak için bir cisim kulesi üzerindeki Heegner noktalarını kullandı [@kolyvagin1988]. Modülerlik teoremi, Heegner noktalarını $X_0(N) \to E$ dönüşümü aracılığıyla sağlar. Bump, Friedberg ve Hoffstein ile Murty ve Murty, her eğri için uygun bir $K$ buldu.

Demek ki zayıf biçim, 11a3 ve 37a için olduğu gibi, $r_{\mathrm{an}} \le 1$ iken doğrudur. Daha sonra Kato ile Skinner ve Urban, analitik rankı 0 olan birçok eğri için güçlü biçimin parçalarını ispatladı.

## Analitik rank 2 ve daha yüksek

Burada genel olarak bilinen azdır. 389a için iniş rank 2 verir ve Kısım 12.3 gereğince $r_{\mathrm{an}} = 2$ olur. 5077a için iniş rank 3 verir ve Buhler, Gross ve Zagier gereğince $r_{\mathrm{an}} = 3$ olur. Demek ki zayıf biçim bu iki eğri için doğrudur. Ama Ш$(E)$'nin sonlu olduğunun, $r_{\mathrm{an}} \ge 2$ olan bir tane eğri için bile hakem değerlendirmesinden geçmiş bir ispatı yoktur. O zaman güçlü biçim, 389a ve 5077a için $m = 1$ öngören, yalnızca sayısal bir ifadedir.

$r_{\mathrm{an}} \ge 2$ olmasının rankın en az 2 olmasını gerektirdiğinin de genel olarak hakem değerlendirmesinden geçmiş bir ispatı yoktur. $L'(E/K, 1) = 0$ iken Heegner noktalarının yüksekliği 0'dır ve nokta kurmanın başka hiçbir genel yolunun hakem değerlendirmesinden geçmiş bir ispatı yoktur. @fig:bsdm-known ispatlanmış olanları özetler.

::: figure fig:bsdm-known {fig=t4-bsdm-known width=0.95}
Analitik ranka göre, sanı hakkında ispatlanmış olanlar. $r_{\mathrm{an}} = 0$ için: rank 0 (karmaşık çarpımlı eğriler için Coates-Wiles 1977) ve genel olarak rank 0 ve Ш sonlu (Gross-Zagier ve Kolyvagin). $r_{\mathrm{an}} = 1$ için: rank 1 ve Ш sonlu (Gross-Zagier ve Kolyvagin). $r_{\mathrm{an}} \ge 2$ için: zayıf biçim, 389a ve 5077a gibi tek tek eğriler için kontrol edilmiştir; Ш'nin sonlu olup olmadığı hiçbir eğri için bilinmemektedir.
:::

2000'de Clay Matematik Enstitüsü sanıyı yedi Milenyum Probleminden biri olarak belirledi.

## Ortalama rank

Her durum ne sıklıkta ortaya çıkar? $y^2 = x^3 + Ax + B$ eğrilerini $\max(4|A|^3, 27B^2)$ büyüklüğüne göre sıralayın. Bhargava ve Shankar, 2-Selmer grubunun ortalama büyüklüğünün 3 olduğunu ispatladı [@bhargava2015]. Bu grubun, Bölüm 5'teki gibi, en az $2^r$ elemanı vardır. Her $r \ge 0$ için $2r \le 2^r$ olduğundan $2r$'nin ortalaması en çok 3, ortalama rank ise en çok $1.5$'tir. Bütün eğrilerin yarısının rankının 0, yarısının rankının 1 olduğu yönünde bir sanı vardır.

@fig:bsdm-ranks, `examples/T4/lseries` paketinin `Survey` fonksiyonuyla yapılan küçük bir sayımı gösterir. Arama birçok sınıfı kaçırır. Rankı 2 olanların kondüktörleri 389, 433, 563, 571, 643, 655, 707, 709, 817, 997 ve 997'dir. Rankı 3 olan eğrilerin en küçük kondüktörü 5077'dir [@cremona1997]. Örneklem yanlıdır, bu yüzden içindeki rank 1 fazlalığı yukarıdaki ortalamalar hakkında hiçbir şey söylemez.

::: figure fig:bsdm-ranks {fig=t4-bsdm-ranks width=0.8}
Kondüktörü 1000'in altında olan 192 izojeni sınıfının analitik rankları; sınıflar, $a_1, a_3 \in \{0, 1\}$, $a_2 \in \{-1, 0, 1\}$, $|a_4|, |a_6| \le 100$ ve diskriminantı 6 ile aralarında asal olan denklemler üzerinde bir aramayla bulunmuştur. Rankı 0 olan 75, rankı 1 olan 106 ve rankı 2 olan 11 sınıf vardır. Ranklar sayısaldır: $10^{-6}$'nın altındaki bir baş değer 0 sayılır.
:::

## Konu nereye gider

T16, Selmer gruplarını ve Ш'yi sayı cisimleri üzerinde, Tate algoritmasıyla birlikte kurar. T7, her ağırlıktan modüler formları ve Hecke operatörlerini ele alır. T12, $E[p]$ ve Tate modülü (@def:isog-tate-module) üzerindeki Galois etkisini, yani Ribet ve Wiles'ın dilini inceler. T10, sanıyı değişmeli varyetelere taşır.

::: check chk:bsdm-known
1. 37a'nın rankının tam olarak 1 olduğunu hangi teorem ispatlar?
2. Bir eğri için $w(E) = 1$ ve $L(E, 1) = 0$ olsun. @thm:bsdm-gross-zagier-kolyvagin bu eğri hakkında ne söyler?
3. Güçlü biçim 389a için neden yalnızca sayısal bir ifadedir?
:::
