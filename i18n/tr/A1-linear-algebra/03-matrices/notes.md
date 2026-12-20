---
title: Notlar
source: content/A1-linear-algebra/03-matrices/notes.md
source_hash: "27206b91"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Uzun süre boyunca sayılardan oluşan kare bir tablo, yalnızca bir determinantı hesaplamanın bir yoluydu. James Joseph Sylvester, 1850'de bu tür bir tablo için matris sözcüğünü kullandı [@oconnor1996]. Arthur Cayley, 1858 tarihli makalesinde tabloyu kendi cebiri olan bir nesneye dönüştürdü [@cayley1858]. Matrislerin toplamını ve çarpımını, 1 gibi davranan matrisi ve bir matrisin tersini tanımladı. Çarpımın sıraya bağlı olduğunu da not etti. Çarpıma, iki doğrusal değişken değişikliğinin bileşkesinden ulaştı. Bu, @thm:product-composition ile verilen sonuçtur. Cayley çoğunlukla $2 \times 2$ ve $3 \times 3$ matrislerle çalıştı ve bazı sonuçlarını yalnızca bu boyutlar için kontrol ettiğini yazdı.

Yok etme, matrislerden çok daha eskidir ve @sec:lu bunun başka bir biçimde yazılmış bir ayrışım olduğunu gösterir. Alan Turing, 1948'de ilk bilgisayarlarda yok etme yönteminin hatalarını inceledi [@turing1948]. Yöntemi, bir matrisin alt üçgen ve üst üçgen iki matrise ayrışımı olarak tanımladı. LU adı ve bir algoritmanın bir ayrışım olduğunu söyleyen çağdaş bakış, bu çalışmadan doğdu. [@golubvanloan2013, Bölüm 3] yok etmeyi bu biçimde anlatır; pivotlamanın ve işlem sayısının ayrıntılarını da verir.

Bir yüzyıldan uzun süre herkes, iki $n \times n$ matrisin çarpımı için yaklaşık $n^3$ çarpma gerektiğini varsaydı. Volker Strassen, 1969'da $2 \times 2$ blok matrislerin çarpımı için yedi blok çarpımının yeterli olduğunu, dolayısıyla yaklaşık $n^{2.81}$ işlemin yettiğini gösterdi [@strassen1969]. @exr:strassen onun formüllerini adım adım işler. Sonraki yöntemler üssü $2.38$'in altına indirdi, ama sabitleri o kadar büyüktür ki programlar bunları kullanmaz. Hızlı kütüphanelerin kullandığı, @sec:blocks kısmındaki karolu çarpımdır; bu çarpım $n^3$ sayısını korur ve bilgisayarın belleğini iyi kullanır.

## Buradan nereye

Matrisler, bu cildin geri kalanının dilidir. Bölüm 4, bir matrisin sütun uzayını ve sıfır uzayını inceler. Bunlar, @fig:singular-collapse içindeki resmin tekil bir matris için gösterdiği iki alt uzaydır. Bölüm 6, @rem:every-linear-map içinde söz verildiği gibi, sonlu boyutlu uzaylar arasındaki her doğrusal dönüşümün bir matrisi olduğunu ve taban değiştirmenin $P^{-1}AP$ çarpımı olduğunu gösterir. Bölüm 7 determinantı tanımlar. Determinant, bir kare matrisin ne zaman tersinir olduğunu belirler ve düzlemin bir dönüşümünün alan çarpanını verir. Bölüm 8, bir matrisin yalnızca uzattığı yönleri bulur ve bunlarla $A^k$ kuvvetlerini elde eder. Bölüm 9 bu kuvvetleri çizgelerdeki yürüyüşler ve Markov zincirleri için kullanır. Bölüm 11 en küçük kareler problemlerini $A^{\mathsf T}A$ ile çözer. Bölüm 12 her simetrik matrisin, yalnızca uzattığı ve birbirine dik olan yönlerden oluşan tam bir takımı olduğunu ispatlar.

Bu cildin dışında, iki ya da üç boyutta resim çizen her program, ötelemeler için @exr:translation-trick içindeki hileyle birlikte $3 \times 3$ ve $4 \times 4$ matrisleri kullanır. Bant ve seyrek matrisler için pek çok çeşidiyle birlikte LU ayrışımı, devreler, yapılar ve hava durumu için yazılan programların çekirdeğidir. Büyük matrislerin çarpımı, sinir ağlarının ana hesaplamasıdır.

## Başka kitaplar

[@strang2023, Bölüm 2] aynı konuyu aynı sırayla işler: yok etmeden $A = LU$'ya, devriklere ve permütasyonlara kadar, birçok sayısal örnekle. [@axler2024, Bölüm 3] doğrusal dönüşümlerle başlar ve bir dönüşümün matrisini ancak tabanlardan sonra tanımlar. Onu bu cildin Bölüm 6'sından sonra okuyun. [@golubvanloan2013, Bölüm 1] matris çarpımını bir hesaplama olarak, bloklarla ve bilgisayarın belleğiyle birlikte ele alır. Aynı kitabın Bölüm 3'ü LU ayrışımını işler.
