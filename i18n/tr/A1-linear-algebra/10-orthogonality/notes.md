---
title: Notlar
source: content/A1-linear-algebra/10-orthogonality/notes.md
source_hash: "1b7cb046"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

@sec:gram-schmidt kısmındaki yöntem, adından daha eskidir. Pierre-Simon Laplace, 1820'de bir olasılık incelemesinde, bir en küçük kareler probleminde birkaç bilinmeyenin etkilerini ayırmak için bu yöntemin bir biçimini kullandı. Bugünkü terimlerle adımları, değiştirilmiş sürecin adımlarına yakındır [@leon2013]. Danimarkalı bir aktüer olan Jørgen Pedersen Gram, problemle serilerin verilere uydurulması sırasında karşılaştı. 1879 tarihli ve 1883'te Almanca basılan bir tezde [@gram1883], bir toplam ya da bir integral için ortogonal olan fonksiyonları birer birer kurdu ve bir fonksiyonu bunlarla açtı. Erhard Schmidt, süreci 1907'de [@schmidt1907], $\int f g$ iç çarpımıyla fonksiyonlar için, integral denklemleri üzerindeki çalışmasının bir adımı olarak bugünkü biçimine getirdi. Schmidt'in kendisi, işlemin özünde Gram'ın işlemi olduğunu yazdı. “Gram-Schmidt” adı daha sonra geldi, $A = QR$ matris biçimi ise bilgisayarlarla birlikte geldi.

Soyut iç çarpım uzayı, fonksiyonların incelenmesinden doğdu. David Hilbert, kareleri sonlu bir toplam veren sonsuz dizilerle çalıştı. Schmidt ve Frigyes Riesz bu dizilerin uzayını uzunluklar, açılar ve izdüşümlerle, geometri diliyle anlattı. @def:inner-product içindeki aksiyomlar, 1920'lerde ve 1930'larda, aralarında John von Neumann'ın da bulunduğu matematikçilerce her boyuttaki uzay için ortaya konuldu.

Alston Householder, yansımalarını matrislerin ayrışımı için 1958'de ortaya koydu [@householder1958]. Bir yansıma dizisinin bir matrisi üçgen biçime indirdiğini gösterdi ve maliyeti ile doğruluğu başka yöntemlerle karşılaştırdı. Wallace Givens, aynı amaçla düzlem dönmelerini birkaç yıl önce kullanmıştı. Gene Golub, 1965'te Householder yöntemini bu amaçla kullandıktan sonra, bu yöntem $A = QR$ hesaplamanın ve bunun aracılığıyla en küçük kareler problemlerini çözmenin standart yolu oldu. Değiştirilmiş Gram-Schmidt yönteminin $Q$'su son basamaklara kadar ortogonal olmasa da en küçük kareler için yeterince doğru olduğunu Åke Björck 1967'de ispatladı [@leon2013].

## Buradan nereye

Bölüm 11, $C(A)$ içinde olmayan bir $\mathbf{b}$ vektörünü $C(A)$ üzerine izdüşürür ve böylece çözümü olmayan bir $A\mathbf{x} = \mathbf{b}$ sisteminin en iyi çözümünü bulur. Bu bölümdeki normal denklemler ve $A = QR$ ayrışımı, bunu hesaplamanın iki yoludur. @fig:loss-of-orthogonality içindeki doğruluk kaybı orada, ikisi arasındaki fark olarak geri döner. Bölüm 11 ayrıca fonksiyonları polinomlar ve trigonometrik toplamlar üzerine, @ex:orth-orthonormal-lists içindeki ortogonal fonksiyonlarla izdüşürür.

Bölüm 12, her simetrik $S$ matrisinin özvektörlerden oluşan bir ortonormal tabana sahip olduğunu, yani ortogonal bir $Q$ ile $S = Q\Lambda Q^{\mathsf T}$ yazılabileceğini ispatlar. İspat ortogonal tümleyenleri kullanır. Bölüm 13, her $A$ matrisi için, satır uzayının ve sütun uzayının, $A$'nın birbirine eşlediği ortonormal tabanlarını bulur. Bu, tekil değer ayrışımıdır. Sayısal doğrusal cebirde, özdeğerler için QR algoritması, $A = QR$ ayrışımını ve $RQ$ çarpımını birçok kez yineler. A2, karmaşık sayılar üzerindeki iç çarpımları inceler; orada $\langle \mathbf{u}, \mathbf{v} \rangle$ ile $\langle \mathbf{v}, \mathbf{u} \rangle$ birbirinin eşleniğidir. Karesi integrallenebilen fonksiyonların uzayı gibi sonsuz boyutlu uzaylarda, kapalı bir alt uzay üzerine izdüşüm, Fourier analizinin ve kuantum mekaniğinin temelidir.

## Başka kitaplar

[@axler2024, Bölüm 6], iç çarpım uzaylarını, ortonormal tabanları, Gram-Schmidt yöntemini, ortogonal tümleyenleri ve minimizasyon problemini bu bölümün soyut çerçevesinde, baştan karmaşık skalerlerle işler. [@strang2023, Bölüm 4], dört alt uzayın ortogonalliğini, izdüşümleri, en küçük kareleri ve Gram-Schmidt yöntemini $\mathbb{R}^n$ içinde birçok resim ve örnekle ele alır. [@trefethenbau1997, Ders 7-10], QR ayrışımını, Gram-Schmidt yöntemini, onun değiştirilmiş biçimini ve Householder üçgenleştirmesini hesaplama açısından, işlem sayılarıyla verir. [@higham2002, Bölüm 19], Householder QR ve değiştirilmiş Gram-Schmidt için hata sınırlarını ispatlar. [@gallier2011, Bölüm 8], her ortogonal dönüşümün yansımaların bir çarpımı olduğunu ispatlar. Bu, @exr:orth-cartan-dieudonne içindeki teoremdir.
