---
title: Notlar
source: content/P1-probability/12-markov/notes.md
source_hash: "150b3395"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Andrei Markov zincirlerini 1906'da ortaya koydu [@markov1906]. Pavel Nekrasov, büyük sayılar yasasının bağımsızlık gerektirdiğini ileri sürmüştü. Markov, yasanın yine de geçerli olduğu bağımlı değişkenlerden oluşan bir dizi vererek ona karşılık verdi. 1913'te zincirlerini metne uyguladı: Puşkin'in Yevgeni Onegin şiirinin ilk 20 000 harfindeki ünlüleri ve ünsüzleri saydı ve bir ünlünün ardından bir ünlünün gelme olasılığını kestirdi. Bu, bir Markov zincirinin gerçek veriler üzerinde ilk kullanımıydı.

Paul ve Tatiana Ehrenfest torba modellerini 1907'de önerdi [@ehrenfest1907]. O dönemin fizikçileri şunu soruyordu: zamanda geriye doğru işleyebilen mekanik yasaları, geriye işlemeyen termodinamiğin ikinci yasasını nasıl verir? Torba modeli, bir zincirin her duruma geri döndüğünü, ama dengeden uzak bir duruma ortalama dönüş süresinin o kadar büyük olduğunu ki hiç kimsenin onu görmediğini gösterir. Mark Kac bunu 1947'de ortalama dönüş süresi formülüyle kesin hâle getirdi [@kac1947].

George Pólya rastgele yürüyüşler üzerine teoremini 1921'de ispatladı [@polya1921]. Sorunun aklına Zürih yakınlarındaki bir parkta yürürken geldiğini anlattı. Orada aynı genç çifte tekrar tekrar rastlıyordu. Üç boyutta dönüş olasılığı için $0.3405$ sabiti, George Neville Watson'ın 1939'da hesapladığı kafes integrallerinden gelir [@watson1939]. Sydney Chapman, @thm:chapman-kolmogorov teoremindeki denklemleri 1928'de parçacıkların hareketi için yazdı. Andrey Kolmogorov da 1931'de bunların üzerine Markov süreçlerinin genel teorisini kurdu.

Wolfgang Doeblin, @sec:markov-convergence kısmındaki bağlaşım argümanını 1938'de, 23 yaşındayken buldu [@doeblin1938]. 1940'ta Fransız askeri olarak öldü. Ölmeden önce, difüzyon üzerine yeni sonuçlar içeren mühürlü bir mektubu Paris Bilimler Akademisi'ne gönderdi ve mektup ancak 2000'de açıldı. Sergey Brin ve Lawrence Page, 1998'de PageRank'i rastgele gezen bir kullanıcının durağan dağılımı olarak tanımladı [@brin1998].

## Buradan nereye

Bölüm 13 ergodik teoremi tersine çevirir. Doğrudan örneklemesi zor bir $\pi$ dağılımından örneklemek için durağan dağılımı $\pi$ olan bir zincir kurun, onu uzun süre çalıştırın ve durumlarını kullanın. Metropolis algoritması böyle bir zinciri ayrıntılı dengeden kurar (@prop:detailed-balance-stationary). Bu, Markov zinciri Monte Carlo yöntemidir ve Bayesçi istatistiğin ve istatistiksel fiziğin başlıca aracıdır. Yakınsama hızı simülasyonun maliyetini belirler ve karışma sürelerinin incelenmesi buradan başlar [@levin2017].

@sec:markov-ergodic kısmında ifade edilen, zincirler için merkezî limit teoremi bu tür simülasyonların hata çubuklarını verir. Genel durum uzayları üzerindeki zincirler için bir ispat Sean Meyn ve Richard Tweedie'de (2009) bulunur [@meyn2009]. Poisson süreci ve kuyruklar gibi sürekli zamanlı zincirler bir sonraki adımdır ve P3 bunları ele alır.

## Başka kitaplar

James Norris (1997) kısa ve özenli bir ilk kitaptır. Birinci adım analizini, kalıcılığı ve ergodik teoremi eksiksiz işler [@norris1997]. David Levin, Yuval Peres ve Elizabeth Wilmer (2017) karışma süreleri üzerine standart kitaptır. Bağlaşım, toplam varyasyon ve birçok örnek içerir [@levin2017]. Geoffrey Grimmett ve David Stirzaker (2020) kesikli ve sürekli zamanlı zincirleri ele alır [@grimmett2020]. William Feller (1968) klasik anlatıma sahiptir. Rastgele yürüyüşleri ve birçok problemi içerir [@feller1968]. Charles Grinstead ve Laurie Snell (1997) yutucu ve ergodik zincirleri programlarla anlatır. Kitap ücretsizdir [@grinstead1997].

## Lean

Mathlib'de `Matrix.rowStochastic R n`, elemanları negatif olmayan ve satır toplamları 1 olan kare matrislerin alt monoididir. Bunlar, sonlu bir küme üzerinde @def:transition-matrix tanımındaki geçiş matrisleridir ve @exr:markov-lean alıştırması bunları kullanır. İndirgenemez ve ilkel negatif olmayan matrisler `Matrix.IsIrreducible` ve `Matrix.IsPrimitive` ile gösterilir. İkincisi, @prop:markov-positive-power önermesindeki durumdur. Genel durum uzayları için Mathlib'de Markov çekirdekleri vardır: `ProbabilityTheory.IsMarkovKernel`. Mathlib'de Markov zincirleri için bir yakınsama teoremi ve Pólya'nın bir teoremi yoktur. Durağan dağılımın varlığı (@thm:stationary-exists-unique) ve yakınsama teoremi (@thm:markov-convergence), kitabın Lean modülünün hedefleridir.
