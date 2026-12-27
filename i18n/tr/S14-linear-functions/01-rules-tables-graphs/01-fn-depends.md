---
title: Bir nicelik başka bir niceliğe bağlıdır
source: content/S14-linear-functions/01-rules-tables-graphs/01-fn-depends.md
source_hash: "1385e8f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Günlük hayattaki pek çok nicelik başka niceliklere bağlıdır. Bisiklet gezisinin ücreti saat sayısına bağlıdır. Yanan bir mumun boyu, onu yaktığınızdan beri geçen süreye bağlıdır. Bir karenin alanı kenarının uzunluğuna bağlıdır. Dışarıdaki sıcaklık günün saatine bağlıdır. Her durumda birinci niceliği bildiğinizde ikinci niceliği de bilirsiniz.

## Girdi ve çıktı

Her örnekte görevleri farklı iki nicelik vardır. Birincisini serbestçe seçeriz: saat sayısını, süreyi, kenarı. İkincisi, birinciden bir kuralla bulunur. Bu iki niceliğe ad veririz.

::: definition def:fn-input (Girdi ve çıktı) {lean="none: school names for the two quantities of a rule; in Mathlib a function f has an argument x and a value f x"}
Bir kural bir sayı alır ve bir sayı verir. Kurala giren sayıya **girdi** denir. Kuraldan çıkan sayıya **çıktı** denir. Girdiye bağımsız değişken, çıktıya bağımlı değişken de denir. Bir kural, kabul ettiği her girdi için tam olarak bir çıktı vermelidir.
:::

Bu özelliğe sahip bir kural bir [[function-machine>|fonksiyondur]]. S17, her türlü girdi ve çıktı kümesiyle tam tanımı verir. Bu kitapta girdiler ve çıktılar sayılardır ve “kural” ile “fonksiyon” sözcüklerini aynı şey için kullanırız.

Bisiklet kiralamada girdi saat sayısı, çıktı ücrettir. Mumda girdi süre, çıktı boydur. Karede girdi kenar, çıktı alandır. Çıktı girdiye bağlıdır. Girdi çıktıya bağlı değildir: onu biz seçeriz.

## Bir kuralın dört görünümü

Bir kuralı dört biçimde anlatabiliriz. @fig:fn-three-views bunlardan üçünü bisiklet kiralama için gösteriyor.

1. Sözle: “Ücret, başlangıçta 6 lira ve her saat için 4 liradır.”
2. Harflerle bir formül olarak: $c = 4h + 6$. Burada $h$ saat sayısı, $c$ ücrettir.
3. Tablo olarak: bir girdi satırı ve her girdinin altında çıktısı.
4. Grafik olarak: her girdi ve çıktısı, koordinat düzleminde bir $(h, c)$ noktası oluşturur.

::: figure fig:fn-three-views {fig=s14-fn-three-views width=1}
Bisiklet kiralama üç görünümde. Solda: sözle kural. Ortada: $h$ saatlerinin ve $c$ ücretlerinin tablosu. Sağda: tablonun her sütunu için bir $(h, c)$ noktası olan grafik.
:::

Her görünümün bir üstünlüğü vardır. Sözcükler hikâyeyi anlatır. Formül kısadır ve her girdi için çıktıyı verir. Tablo bazı çıktıları hesap yapmadan bir arada verir. Grafik kuralın biçimini bir bakışta gösterir: burada noktalar soldan sağa yükselir, yani uzun gezi daha pahalıdır.

Formüldeki harfler, S11'deki gibi birer [[variable|değişkendir]]. Girdinin harfi çoğunlukla $x$, çıktının harfi çoğunlukla $y$ olur. Hikâyelerde nicelikleri hatırlatan harfler seçeriz: saat için $h$, ücret için $c$ gibi. $c = 4h + 6$ formülü iki değişkenli bir denklemdir. Her $h$ değeri için tam olarak bir $c$ değeri verir.

::: example ex:fn-four-views (Mumun dört görünümü)
Bir mum yakıldığında 20 cm boyundadır. Her saat 2 cm kısalır.

1. Sözle: “Boy, 20 cm eksi her saat için 2 cm'dir.”
2. Formül: $y = 20 - 2t$. Burada $t$ saat cinsinden süre, $y$ santimetre cinsinden boydur.
3. Tablo: $t = 0, 1, 2, 3, 4$ için boylar 20, 18, 16, 14 ve 12 cm'dir.
4. Grafik: $(0, 20)$, $(1, 18)$, $(2, 16)$, $(3, 14)$ ve $(4, 12)$ noktaları. Mum kısaldığı için noktalar soldan sağa alçalır.

10 saat sonra boy $20 - 2 \times 10 = 0$ olur. Mum tamamen yanmıştır. Bu yüzden kural 0 ile 10 saat arasındaki süreleri kabul eder, başka süreleri kabul etmez.
:::

Örneğin son satırı önemlidir. Bir hikâyeden gelen kural çoğunlukla yalnızca bazı girdileri kabul eder. Bisiklet dükkânı $-3$ saatliğine kiralama yapmaz ve 10 saat sonra biten bir mum 12 saat yanmaz.

## Her girdi için bir çıktı

“Her girdi için tam olarak bir çıktı” koşulu, kuralın özüdür. Bir ok şeması bunu iyi gösterir. Girdileri bir ovale, çıktıları başka bir ovale koyun ve her girdiden çıktısına bir ok çizin. @fig:fn-arrows iki ok şeması gösteriyor.

::: figure fig:fn-arrows {fig=s14-fn-arrows width=0.9}
İki ok şeması. (a) “Girdinin karesini alın” kuralı: her girdiden tam olarak bir ok çıkar. $-2$ ve 2 girdileri 4 çıktısını paylaşır. (b) “Karesi girdi olan bir sayı”: 4 girdisinden iki ok çıkar, biri 2'ye, biri $-2$'ye (kesikli). Bu, her girdi için bir çıktı veren bir kural değildir.
:::

\(a) resminde her girdiden tam olarak bir ok çıkar, bu yüzden “girdinin karesini alın” bir kuraldır. İki ok 4 çıktısında biter, çünkü $(-2)^{2} = 4$ ve $2^{2} = 4$. Buna izin vardır. Koşul girdilerle ilgilidir: hiçbir girdinin iki çıktısı olamaz. Bir çıktı birçok girdiden gelebilir.

\(b) resminde karesi girdi olan bir sayı istiyoruz. 4 girdisi için hem 2'nin hem $-2$'nin karesi 4'tür. Yani 4 girdisinden iki ok çıkar. Bu anlatım hangi çıktıyı alacağımızı söylemez. Bu kitaptaki anlamıyla bir kural değildir.

::: proposition prop:fn-two-outputs (Bir girdinin iki çıktısı olan tablo)
Bir tabloda aynı girdiye ve farklı çıktılara sahip iki sütun olsun. O zaman her girdi için bir çıktı veren hiçbir kural bu tabloyu vermez.
:::

::: proof
Bir kuralın tabloyu verdiğini varsayalım. Kural, iki sütunun girdisi için tam olarak bir çıktı verir. İki sütun da kuralın o girdi için çıktısını gösterir, bu yüzden iki çıktı aynı sayıdır. Ama iki çıktı farklıdır. Bu olanaksızdır, bu yüzden hiçbir kural tabloyu vermez.
:::

::: example ex:fn-tables (Kural mı, değil mi?)
1. Bisiklet kiralama tablosu, 1, 2, 3, 4 ve 5 girdileri ile 10, 14, 18, 22 ve 26 çıktılarıyla $c = 4h + 6$ kuralından gelir.
2. Bir sınıf her öğrencinin doğum ayını listeler. Girdi bir öğrenci, çıktı bir aydır. Her öğrencinin tek bir doğum ayı vardır, bu yüzden bu bir kuraldır. Birçok öğrenci aynı ayı paylaşır ve buna izin vardır.
3. Beş günün öğle sıcaklığı tablosunun çıktıları 21, 23, 23, 19 ve 22 °C'dir. İki günün sıcaklığı aynıdır. Buna da izin vardır.
:::

::: example ex:fn-not-rule (Örnek olmayan bir durum)
Leo sınıfındaki öğrencilerin boyunu santimetre cinsinden ölçüyor ve girdisi boy, çıktısı yaş olan bir tablo yazıyor. İki öğrenci 152 cm boyunda. Biri 13 yaşında, öbürü 14. Yani 152 girdisinin 13 ve 14 çıktıları var. @prop:fn-two-outputs gereği yaş, boya bağlı bir kural değildir. Boy yaşı belirlemez.
:::

## Bir kuralı kontrol etme yöntemi

::: example ex:fn-method-check (Tablo bir kural mı?)
Mai'nin tablosunda 2, 5, 2, 7 ve 5 girdileri ile 9, 18, 9, 24 ve 17 çıktıları var. Her girdi için bir çıktı veren ve bu tabloyu veren bir kural var mı?

Adım 1. Birden fazla görünen girdileri bulun. 2 girdisi iki kez, 5 girdisi de iki kez görünür.

Adım 2. Tekrarlanan her girdinin çıktılarını karşılaştırın. 2 girdisi için çıktılar 9 ve 9'dur. Eşittirler, sorun yok.

Adım 3. 5 girdisi için çıktılar 18 ve 17'dir. Farklıdırlar.

Adım 4. @prop:fn-two-outputs gereği hiçbir kural bu tabloyu vermez. Mai, 5 girdisi için ölçümlerini kontrol etmelidir.
:::

Hiçbir girdi tekrarlanmıyorsa ya da tekrarlanan her girdinin çıktısı her seferinde aynıysa tablo koşulu bozmaz. Tabloyu veren bir kural vardır: tablonun kendisi, sütun sütun okunur. Bütün girdileri farklı olan bir tablo her zaman bir kuraldır. Sonraki kısımlardaki soru, kuralın kısa bir formülü olup olmadığıdır.

::: pitfall pit:fn-same-output (İki girdinin tek çıktısı olabilir)
Bazı öğrenciler bir kuralın iki girdi için aynı çıktıyı veremeyeceğini düşünür. “Girdinin karesini alın” bir kural değildir derler, çünkü $-3$ de 3 de 9 verir. Bu yanlıştır. Koşul her girdi için bir çıktıdır. Birçok öğrencinin doğum ayı aynı olabildiği gibi iki girdi bir çıktıyı paylaşabilir. Her girdiden çıkan okları kontrol edin. Bir çıktıda biten okları saymayın.
:::

::: check chk:fn-depends
1. Bir tesisatçı bir ziyaret için 30 lira, her çalışma saati için 20 lira alıyor. Girdiyi ve çıktıyı adlandırın ve kuralı bir formül olarak yazın.
2. Bir tabloda 1, 2, 3, 1 girdileri ve 5, 7, 9, 6 çıktıları var. Bir kural bu tabloyu verebilir mi? Nedenini söyleyin.
3. Bir ailenin beş kişisi tek bir ev telefonunu paylaşıyor. “Bir kişinin ev telefonu numarası” her girdi için bir çıktı veren bir kural mıdır? “Bu ev telefonu numarasına sahip kişi” böyle bir kural mıdır?
4. $y = 20 - 2t$ mum kuralını sözle yazın ve $t = 5$ ile $t = 7.5$ için çıktıları verin.
:::
