---
title: Notlar
source: content/S20-sequences-and-series/07-recursion-fibonacci/notes.md
source_hash: "bdeb2a59"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bugün Fibonacci olarak bilinen Pisalı Leonardo, Liber Abaci'yi 1202'de bitirdi ve 1228'de ikinci bir baskı yapıldı [@oconnor1998fi]. Tavşan problemi kitabın üçüncü kısmında yer alır [@oconnor1998fi]. Laurence Sigler'in İngilizce çevirisi, problemi ve Leonardo'nun kenar boşluğundaki sayı listesini verir [@sigler2002, s. 404 ve 405]. Édouard Lucas, 1878'de bu diziyi ve onun yakını olan 1, 3, 4, 7, 11 dizisini ayrıntılı biçimde inceledi [@lucas1878].

Bu sayılar tavşanlardan daha eskidir. Parmanand Singh, Hintli ölçü bilginlerinin kısa ve uzun hecelerin ritimlerini bu sayılarla saydığını gösterir. 600 ile 800 arasında Virahanka, 1135'ten önce Gopala ve yaklaşık 1150'de Hemacandra, her sayının kendinden önceki iki sayının toplamı olduğu kuralını verdi [@singh1985].

Öklid, bir doğru parçasının “uç ve orta oran”la bölünmesini tanımladı. Bu, bizim altın oranımızdır. Kepler, 1609 tarihli bir mektupta bunu Fibonacci sayılarının oranlarıyla ilişkilendirdi. “Altın kesit” adı ise basılı olarak 1835'te görünür [@oconnor2001gr]. @thm:rcs-binet teoremindeki açık formül, onu 1843'te doğrusal fark denklemleri üzerine bir makalede yayımlayan Jacques Binet'nin adını taşır [@binet1843]. De Moivre onu 1718'de bulmuştu [@oconnor2015bi].

## Başka kitaplar

Graham, Knuth ve Patashnik, Fibonacci sayılarına tam bir kısım ayırır. Bu kısımda Cassini özdeşliği, @sec:rcs-counting kısmındaki kesim özdeşliği ve daha birçok özdeşlik vardır [@graham1994, Kısım 6.6]. Ücretsiz OpenStax kitabı, indirgeme bağıntılarını ve Fibonacci sayılarını çözümlü örneklerle işler [@abramson2021, Kısım 11.1]. Gelfand ve Shen [@gelfand1993] ile Rusczyk ve Crawford [@rusczyk2008], bu kitabın düzeyinde diziler ve indirgeme bağıntıları üzerine problemler verir. Lean ispat yardımcısında Mathlib kütüphanesi, Fibonacci sayılarını $F_0 = 0$ olacak biçimde `Nat.fib` olarak tanımlar. Cassini özdeşliğini, @sec:rcs-counting kısmındaki kesim özdeşliğini, Binet formülünü ve oranların limitini ispatlar. Altın oran `Real.goldenRatio` adıyla yer alır [@mathlib2026].

## Buradan nereye

Bölüm 8, @prop:rcs-same-start önermesindeki domino akıl yürütmesini tümevarımla ispat ilkesine dönüştürür ve Cassini özdeşliği ile Binet formülünü bu biçimde ispatlar. Bölüm 10 ve 11, $F_{n+1} / F_n$ oranlarının $\phi$'ye yaklaşmasının ne anlama geldiğini kesin biçimde ortaya koyar. D1 Ayrık Matematik, sabit katsayılı her doğrusal indirgeme bağıntısını @thm:rcs-binet teoremindeki yöntemle çözer. F1 İspatlar ise kümeler ve fonksiyonlar için indirgeme bağıntısıyla yapılan tanımlar kullanır. N1 Analiz'de $a_{n+1} = f(a_n)$ kuralı, bir denklemin kökleri için Newton yönteminde yeniden karşımıza çıkar. A1 Doğrusal Cebir, $(F_n, F_{n+1}) \mapsto (F_{n+1}, F_{n+1} + F_n)$ adımını bir matris olarak yazar ve bu matrisin kuvvetleri Fibonacci sayılarını verir.
