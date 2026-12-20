---
title: Notlar
source: content/F1-proofs/07-induction/notes.md
source_hash: "6c3f9831"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bir durumdan sonrakine tırmanan akıl yürütmeler eskidir. 1000 yılı civarında İranlı matematikçi el-Kerecî küplerin toplamını bulmak için böyle bir akıl yürütme kullandı ve binom katsayılarının üçgenini satır satır kurdu. Yang Hui üçgeni 1261'de Çin'de bastı; üçgen bundan önce Hindistan'da ve İran'da da biliniyordu. 1575'te Francesco Maurolico, ilk $n$ tek sayının toplamının $n^2$ olduğunu, @ex:ind-odd-sum örneğine çok benzeyen, her durumdan sonrakine geçen bir akıl yürütmeyle ispatladı. Blaise Pascal aritmetik üçgen üzerine incelemesini 1654'te yazdı ve orada üçgenin bir özelliğini bir başlangıç adımı ve bir tümevarım adımıyla ispatladı; bu adımları sözle, iki lemma olarak ifade etti. Anthony Edwards bu hikâyenin tamamını anlatır [@edwards2002]. “Matematiksel tümevarım” adı daha sonra geldi: Augustus De Morgan bu adı 1838 tarihli bir ansiklopedi maddesinde kullandı.

@sec:well-ordering kısmındaki en küçük karşı örnek yöntemi, Pierre de Fermat'nın on yedinci yüzyılın ortasından kalma sonsuz iniş yöntemidir. Bir problemin bir çözümünden daha küçük bir çözüm üretir; böylece hiçbir çözüm var olamaz. Richard Dedekind 1888'de, Giuseppe Peano 1889'da tümevarımı doğal sayıların bir aksiyomu yaptı. Peano'nun Latince yazılmış makalesinin çevirisi van Heijenoort'un kaynak kitabındadır [@vanheijenoort1967]. Kitabın $\mathbb{N}$'yi 0'dan başlatma tercihi yirminci yüzyılın küme teorisini ve Lean'i izler; Peano ise 1'den başlamıştı.

Pisalı Leonardo tavşan problemini 1202 tarihli *Liber Abaci* adlı kitabına koydu; Laurence Sigler kitabı İngilizceye çevirdi [@sigler2002]. “Fibonacci sayıları” adı 1870'lerde Édouard Lucas'tan gelir. Gauss ve $1 + 2 + \dots + 100$ toplamının hikâyesi, ölümünden sonra yazılmış bir biyografiden gelir ve sayıların ayrıntıları anlatımdan anlatıma değişir [@oconnor1996b]. Solomon Golomb @prop:ind-tromino için tromino ispatını 1954'te, poliominolara bu adı verdiğinde verdi [@golomb1994]. Atlar hakkındaki yanlış ispat konunun klasik bir şakasıdır ve çoğu kez George Pólya'ya atfedilir. @exr:ind-am-gm alıştırmasındaki ortalamalar eşitsizliğinin ileri ve geri tümevarımla ispatı Cauchy'nin analiz dersinden gelir [@cauchy1821].

## Buradan nereye

Tümevarım sonraki her bölümde vardır. Bölüm 8 bölme algoritmasını @thm:well-ordering ile ispatlar ve Öklid algoritması durur, çünkü kalanları azalan doğal sayılardır. Bölüm 9 asal çarpanlara ayırmanın tekliğini, yani @prop:ind-prime-product önermesinin ikinci yarısını, güçlü tümevarımla ispatlar. Bölüm 10 sonlu bir kümenin büyüklüğünü tanımlar ve $\{1, \dots, n + 1\}$ kümesinden $\{1, \dots, n\}$ kümesine birebir fonksiyon olmadığını tümevarımla ispatlar. Bölüm 11 özyineleme teoremini, yani @sec:recursive-definitions kısmındaki özyinelemeli tanımların varlık yarısını ispatlar ve $\mathbb{N}$ üzerinde toplamayı ve çarpmayı özyinelemeyle kurar.

Bu cildin dışında D1 Ayrık Matematik, $a_{n+1} = 2a_n + 1$ ve $F_{n+2} = F_{n+1} + F_n$ gibi indirgeme bağıntılarını genel olarak çözer ve binom katsayılarıyla sayar. N1 Analiz dizileri özyinelemeyle tanımlar ve limitlerini ispatlar. Kendini çağıran bir algoritmanın her çözümlemesi, sıralamadan aramaya kadar, adımlarını bir indirgeme bağıntısıyla sayar ve bu sayıyı @prop:ind-fib-calls önermesindeki gibi tümevarımla ispatlar.

## Başka kitaplar

Velleman'ın “How to Prove It” kitabında güçlü tümevarımı ve özyinelemeyi özenle ele alan bir tümevarım bölümü vardır [@velleman2019]. Hammack'ın ücretsiz “Book of Proof” kitabı tümevarımı Bölüm 10'da, birçok kısa alıştırmayla işler [@hammack2018]. Graham, Knuth ve Patashnik'in “Concrete Mathematics” kitabı bundan sonra okunacak kitaptır: @sec:recursive-definitions kısmındaki kule bulmacasıyla başlar ve toplamları, binom katsayılarını ve Fibonacci sayılarını derinlemesine öğretir [@graham1994]. Lean için @sec:induction-in-lean kısmındaki `Finset.sum_range_succ` ve `add_pow` gibi adların Mathlib belgeleri, toplamların ve binom teoreminin bulunduğu dosyalara götürür [@mathlib2026].
