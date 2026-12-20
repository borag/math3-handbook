---
title: Notlar
source: content/A1-linear-algebra/11-least-squares/notes.md
source_hash: "627869e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Adrien-Marie Legendre yöntemi 1805'te, kuyruklu yıldızların yörüngeleri üzerine bir kitabın ekinde yayımladı ve ona “méthode des moindres quarrés” adını verdi [@legendre1805]. Yöntemi, bilinmeyenlerden daha çok denklemi olan bir sistemi çözmek için bir kural olarak sundu, normal denklemleri yazdı ve tek bir bilinmeyen için kuralın ortalamayı verdiğini belirtti. Carl Friedrich Gauss yöntemi 1809'da, gezegenlerin hareketi üzerine kitabında yayımladı [@gauss1809]. Orada yöntemi 1795'ten beri kullandığını yazdı. Ona olasılıktan da bir gerekçe verdi: ölçüm hataları bugün normal dediğimiz yasaya uyuyorsa, en küçük kareler bilinmeyenlerin en olası değerlerini verir. Legendre öncelik iddiasına itiraz etti. Stephen Stigler [@stigler1981] kanıtları inceler ve Gauss'un yöntemi büyük olasılıkla 1805'ten önce kullandığı, ama onu ilk yayımlayan ve ne kadar yararlı olduğunu gösteren kişinin Legendre olduğu sonucuna varır.

En bilinen kullanım erken geldi. Giuseppe Piazzi cüce gezegen Ceres'i 1 Ocak 1801'de buldu ve Güneş'in ışığında kaybolana kadar yaklaşık altı hafta boyunca, yörüngesinin küçük bir yayı üzerinde izledi. Gauss bu az sayıdaki gözlemden bir yörünge hesapladı ve gökbilimciler Ceres'i 1801'in sonunda onun tahmin ettiği yerin yakınında yeniden buldu. Yörünge için kullandığı yöntem en küçük karelerden fazlasıdır, ama bir modelin bilinmeyenlerden daha çok gözleme uydurulması onun merkezindedir. @fig:orbit-fit, Piazzi'nin gözlemlerini değil, benzetimle üretilmiş gözlemleri kullanır.

Fourier serileri, Joseph Fourier'nin on dokuzuncu yüzyılın ilk on yıllarında ısı üzerine çalışmasından gelir. @sec:approximation kısmındaki ayrık biçim, integraller yerine örnekler üzerinde toplamlarla, bilgisayarların kullandığı biçimdir. Hızlı Fourier dönüşümü, $N$ örneğin bütün katsayılarını $N^2$ işlem yerine yaklaşık $N\log_2 N$ işlemle hesaplar.

Sayısal yön çok daha sonra geldi. Peter Läuchli matrisini 1961'de, normal denklemlerde doğruluk kaybını göstermek için verdi. Gene Golub 1965'te en küçük kareler problemlerinin Householder yansımalarıyla nasıl çözüleceğini gösterdi ve bu yöntem, hata analiziyle birlikte standart yöntem oldu [@bjorck1996]. Yalnızca $\mathbf{b}$'deki bir değişiklik için @prop:lsq-sensitivity içindeki sınır, teorinin basit kısmıdır. $A$'daki değişiklikleri ve $\kappa(A)^2\tan\theta$ terimini içeren tam teori [@higham2002, Bölüm 20] içindedir.

## Buradan nereye

Bölüm 12, $A^{\mathsf T}A$ matrisinin simetrik ve pozitif yarı tanımlı olduğunu, ancak ve ancak $A$'nın sütunları bağımsız ise pozitif tanımlı olduğunu gösterir. Bu bölüm ayrıca, $\kappa(A)$ küçük olduğunda normal denklemleri çözmenin hızlı yolu olan Cholesky ayrışımını verir. Bölüm 13 tekil değer ayrışımını verir. Bu ayrışımla @sec:conditioning kısmındaki koşul sayısı tanımına, $\kappa(A^{\mathsf T}A) = \kappa(A)^2$ eşitliği de ispatına kavuşur. $A$'nın sütunları @ex:lsq-normal-dependent içindeki gibi bağımlı olduğunda ise sözde ters, uzunluğu en küçük olan en küçük kareler çözümünü verir.

İstatistikte regresyon doğrusu ve polinom uydurma doğrusal regresyondur. İstatistik cildi hatalar için bir model ekler ve basit varsayımlar altında en küçük karelerin en küçük varyanslı yansız doğrusal kestirimleri verdiğini ispatlar. Sayısal analiz ve sayısal doğrusal cebir ciltleri, @sec:least-squares-qr kısmındaki algoritmaları büyük ve seyrek matrisler için inceler. Optimizasyon cildi, kısıtlı en küçük kareler problemlerini ve @sec:fitting kısmındaki bir çembere gerçek uzaklık gibi bilinmeyenlere göre doğrusal olmayan modelleri ele alır. Analiz, @sec:approximation konusunu fonksiyonların Fourier serileri ve yakınsamalarıyla sürdürür.

## Başka kitaplar

[@strang2023, Bölüm 4], en küçük kareleri bir izdüşüm olarak, regresyon doğrusu ve çok sayıda resimle ele alır. [@trefethenbau1997, Ders 11 ve 18], en küçük kareler problemlerini QR ile ve tekil değer ayrışımıyla çözer ve koşullanmalarını @sec:conditioning kısmındaki $\theta$ açısıyla analiz eder. [@bjorck1996], en küçük kareler için sayısal yöntemlerin başvuru kitabıdır; ağırlıklı, kısıtlı ve seyrek problemleri de içerir. [@huber1981], @ex:lsq-other-measures içindeki en küçük mutlak sapmalar gibi, aykırı değerlere en küçük karelerden daha az duyarlı kestirimleri inceler.
