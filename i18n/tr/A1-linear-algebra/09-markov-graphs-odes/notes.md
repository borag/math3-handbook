---
title: Notlar
source: content/A1-linear-algebra/09-markov-graphs-odes/notes.md
source_hash: "cd6adbc2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Andrei Markov, adını taşıyan zincirleri 1906'da ortaya koydu [@markov1906]. Büyük sayılar yasasının yalnızca bağımsız büyüklükler için değil, birbirine bağlı büyüklükler için de geçerli olduğunu göstermek istiyordu. İki durumlu bir zincirin ortalamalarının, @ex:mk-city içindeki paylar gibi, durulduğunu ispatladı. 1913 tarihli sonraki bir yazısında Puşkin'in Yevgeni Onegin şiirinin ilk 20 000 harfindeki ünlüleri ve ünsüzleri saydı ve metni iki durumlu bir zincir olarak ele aldı. Bu sayım, bir metin üzerine yapılan ilk istatistiksel çalışmalardan biriydi.

Oskar Perron 1907'de, pozitif elemanlı bir matrisin, büyüklükçe diğerlerinin hepsinden büyük pozitif bir özdeğeri olduğunu ve bu özdeğere pozitif elemanlı bir özvektör karşılık geldiğini ispatladı [@perron1907]. Bir stokastik matris için bu özdeğer 1'dir ve özvektör, @thm:perron-positive içindeki durağan durumdur. Georg Frobenius, teoremi 1908 ile 1912 arasında, bir webin bağlantı matrisi gibi elemanları en az 0 olan matrislere genişletti. Cilt A2, Perron ve Frobenius teoremini ispatlar.

Gustav Kirchhoff 1847'de, öğrenciyken, bir tel ağındaki akımları inceledi [@kirchhoff1847]. Akımların ve voltajların yasalarını bugün geliş matrisi dediğimiz matrisle yazdı ve denklemleri ağın kapsayan ağaçlarını sayarak çözdü. Bu, @exr:lap-matrix-tree ile gösterilen sonuçtur. Bir çizgenin Laplace matrisi, onun denklemlerinin matrisidir. Çok sonra, 1973'te Miroslav Fiedler, Laplace matrisinin ikinci en küçük özdeğerine çizgenin cebirsel bağlantılılığı adını verdi ve bu özdeğerin ancak ve ancak çizge bağlantılı olduğunda pozitif olduğunu ispatladı [@fiedler1973]. Bu özdeğerin özvektörü, bugün Fiedler vektörü olarak anılır ve çizgeleri parçalara ayırmak için standart bir araç oldu.

1998'de, o sırada Stanford'da öğrenci olan Sergey Brin ve Lawrence Page, Google arama motorunu anlattılar [@brin1998]. Sayfaların sıralaması, sönümlemeli bir Markov zincirinin durağan durumudur. Zincirin matrisi @eq:mk-google içindeki $G$ matrisidir ve durağan durum, milyonlarca sayfalık bir webde kuvvet yöntemiyle hesaplanır. Bir düğümün önemi komşularının önemine bağlıdır. Bu fikir daha eskidir ve atıfların ve sosyal ağların incelenmesinde ortaya çıkmıştı.

Sabit katsayılı doğrusal diferansiyel denklem sistemleri on sekizinci yüzyıla, Leonhard Euler ile Joseph-Louis Lagrange'a ve onların titreşimler ile gezegen yörüngeleri üzerine çalışmalarına uzanır. Aleksandr Lyapunov 1892'de hareketin kararlılığı üzerine tezini yazdı. Bir denge noktası yakınındaki sistem için testi, @prop:stability içindeki özdeğerlerin gerçek kısımlarını kullanır. Morris Hirsch ile Stephen Smale'in, sonradan Robert Devaney'in de katıldığı ders kitabı [@hirsch2013], faz portreleri ve iz-determinant düzlemi dilini öğretimde standart hâle getirdi. Cleve Moler ile Charles Van Loan, $e^A$ hesaplayan yöntemleri 1978'de ve yirmi beş yıl sonra yeniden karşılaştırdılar [@molervanloan2003]. @alg:expm içindeki yöntem olan ölçekleme ve kare alma, en iyi yöntemlerden biri çıktı.

## Buradan nereye

Bölüm 12, simetrik matrisler için spektral teoremi ispatlar. Bu teorem Laplace matrisine dik özvektörlerden oluşan tabanını ve gerçek özdeğerlerini verir. Bölüm 13, aynı fikirleri tekil değer ayrışımı için kullanır. Cilt A2, Perron ve Frobenius teoremini tam olarak ispatlar ve $A$ köşegenleştirilebilir olmadığında da her matris için $e^{tA}$ değerini hesaplayan Jordan biçimini verir.

Markov zincirleri olasılık teorisinin büyük bir bölümünü oluşturur. Durağan durumu belirli bir dağılım olan bir zinciri çalıştırarak o dağılımdan örnek çeken Markov zinciri Monte Carlo yönteminin ve konuşma tanımanın saklı Markov modellerinin temelidir. Laplace matrisi, spektral çizge teorisinin ve spektral kümelemenin başlangıç noktasıdır. Spektral kümeleme, benzer noktaları birleştiren bir çizgenin özvektörleriyle veri noktalarını gruplar. $\mathbf{x}' = A\mathbf{x}$ denklemi, bir denge noktası yakınında her diferansiyel denklem sisteminin doğrusal kısmıdır ve doğrusal olmayan bir sistemin denge noktası yakınındaki kararlılığı çoğu zaman bu doğrusal kısmın özdeğerlerinden çıkar. Katı sistemlerin incelenmesi, büyük adımlarda da kararlı kalan, sayısal analizin kapalı yöntemlerine götürür.

## Başka kitaplar

[@strang2023, Bölüm 6], diferansiyel denklemleri ve matris üstelini bu bölümün düzeyinde, geldikleri özdeğerlerin yanında ve çok sayıda örnekle ele alır. [@hirsch2013, Bölüm 2-6], doğrusal diferansiyel denklem sistemlerini faz portreleriyle ve matris üstelini çok sayıda resimle geliştirir. Markov zincirleri için olasılığa giriş kitaplarının hepsinde onlara ayrılmış bir bölüm vardır. PageRank için [@brin1998] makalesi kısa ve okunaklıdır.
