---
title: Notlar
source: content/D1-discrete-mathematics/16-asymptotics/notes.md
source_hash: "649cf20b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

P. Bachmann, $O$ sembolünü 1894'te sayılar kuramı üzerine yazdığı bir kitapta ortaya koydu. E. Landau bu sembolü o kadar yaygın kullandı ki sembol çoğu zaman Landau sembolü diye anılır. G. H. Hardy ve J. E. Littlewood, 1914'te $\Omega$ sembolünü daha zayıf bir anlamda, yani “$o$ değil” anlamında kullandı. D. E. Knuth, 1976'da bilgisayar biliminin bugün kullandığı $\Omega$ ve $\Theta$ anlamlarını önerdi [@knuth1976]. J. Hartmanis ve R. E. Stearns, bir hesabın maliyetini girdinin büyüklüğünün bir fonksiyonu olarak adım sayısıyla ölçtü [@hartmanis1965] ve bu, karmaşıklık kuramının standart ölçüsü oldu.

Birleştirmeli sıralama, saklı programlı bir bilgisayar için yazılan ilk programlar arasındadır: J. von Neumann bunu 1945'te yazdı. İkili arama ve eklemeli sıralama, bilgisayarla sıralama üzerine yayımlanmış ilk tartışma olan, J. Mauchly'nin 1946 tarihli derslerinde yer alır. Knuth'un üçüncü cildi bu tarihi anlatır ve yöntemleri ayrıntılı biçimde çözümler [@knuth1998]. J. Bloch, 2006'da @pit:asy-mid-overflow içindeki hatanın yıllarca Java kütüphanesinde kaldığını bildirdi.

A. N. Kolmogorov, 1960'ta bir seminerde $n$ basamaklı iki sayıyı çarpmak için yaklaşık $n^2$ işlem gerektiğini sanı olarak ortaya attı. Bir hafta içinde seminerin öğrencisi A. Karatsuba, Kısım 5'teki yöntemi buldu [@karatsuba1962]. V. Strassen aynı şeyi 1969'da matrisler için yaptı [@strassen1969]. J. L. Bentley, D. Haken ve J. B. Saxe ana teoremi 1980'de ifade etti [@bentley1980]. M. Akra ve L. Bazzi ise 1998'de farklı büyüklükte parçalar içeren indirgeme bağıntılarını çözdü [@akra1998].

E. W. Dijkstra, algoritmasını 1956'da, yeni bir bilgisayarın gücünü göstermek için, Amsterdam'da bir kafede yaklaşık yirmi dakikada, kalem ve kâğıt kullanmadan tasarladı. Algoritmayı 1959'da yayımladı [@dijkstra1959]. M. L. Fredman ve R. E. Tarjan, Fibonacci yığınlarıyla algoritmayı $O(m + n \log n)$ adımda çalışır hâle getirdi [@fredman1987]. Dijkstra algoritması köşeleri uzaklıklarına göre de sıraladığı için bunun uzun süre sınır olduğu sanıldı; ta ki R. Duan, J. Mao, X. Mao, X. Shu ve L. Yin 2025'te seyrek yönlü çizgeler için daha hızlı bir yöntem bulana kadar [@duan2025].

S. Cook, NP-tamlığı 1971'de tanımladı [@cook1971], L. Levin ise aynı fikri bağımsız olarak buldu. R. Karp'ın 1972 tarihli 21 NP-tam problemlik listesi [@karp1972], bu olgunun ne kadar yaygın olduğunu gösterdi. 2000'den beri P'nin NP'ye eşit olup olmadığı sorusu, Clay Matematik Enstitüsü'nün yedi Milenyum Ödülü Problemi'nden biridir.

## Buradan nereye

C2 Algoritmalar bu bölümün devamıdır. Daha fazla sıralama yöntemini, yığınları ve başka veri yapılarını, en küçük kapsayan ağaçlar ve akışlar gibi çizge algoritmalarını, dinamik programlamayı, P ve NP sınıflarını ve problemler arasındaki indirgemeleri ele alır. N1 Analiz, limitleri genel olarak tanımlar, bir nokta yakınında $o$ ve $O$ sembollerini inceler ve Stirling formülünü ispatlar.

## Başka kitaplar

T. H. Cormen, C. E. Leiserson, R. L. Rivest ve C. Stein [@cormen2022, Bölüm 2 ile 4 arası, 8 ve 22], algoritmalar üzerine standart ders kitabıdır; bu bölümün her konusunu, genel ana teorem de dâhil, daha ayrıntılı işler. Knuth'un üçüncü cildi [@knuth1998, Kısım 5.2 ve 5.3], eklemeli sıralamayı, birleştirmeli sıralamayı ve en az karşılaştırma sayısını büyük bir kesinlikle çözümler. R. L. Graham, D. E. Knuth ve O. Patashnik [@graham1994, Bölüm 9], toplamlar, harmonik sayılar ve Stirling formülüyle birlikte $O$ gösterimini kapsamlı biçimde işler.
