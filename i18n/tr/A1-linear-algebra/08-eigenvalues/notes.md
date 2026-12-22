---
title: Notlar
source: content/A1-linear-algebra/08-eigenvalues/notes.md
source_hash: "9c8be7b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Özdeğerler, matrislerden çok önce mekanikten doğdu. On sekizinci yüzyılda Leonhard Euler, katı bir cismin sallanmadan etrafında döndüğü eksenleri inceledi. Joseph-Louis Lagrange ve Pierre-Simon Laplace, sistemlerin küçük salınımlarını ve gezegen yörüngelerinin yavaş değişimlerini inceledi. Her problem, bugün simetrik bir $A$ matrisi için $\det(\lambda I - A) = 0$ diye yazdığımız bir denkleme götürdü. Gökbilimciler ona seküler denklem dedi, çünkü denklem yörüngelerin yüzyıllar boyunca nasıl değiştiğini belirliyordu. Lagrange ve Laplace denklemin köklerinin gerçek olmasına ihtiyaç duyuyordu, çünkü karmaşık kökler yörüngeleri kararsız yapardı. Ancak bunun için verdikleri gerekçelerde boşluklar vardı [@hawkins1975].

Augustin-Louis Cauchy bu boşlukları 1829'da kapattı. Simetrik bir matrisin denkleminin köklerinin gerçek olduğunu her $n$ boyutu için ispatladı. “Karakteristik denklem” adı onun sonraki makalelerinden gelir. Ayrıca bir değişken değişiminin, simetrik bir matrisin kuadratik formunu bir kareler toplamı yaptığını gösterdi. Bu, Bölüm 12'deki simetrik bir matrisin köşegenleştirilmesidir. Thomas Hawkins, determinantlar ve formlar diliyle yazılan bu çalışmanın matrislerin spektral teorisine nasıl dönüştüğünü izledi [@hawkins1975].

Arthur Cayley 1858'de matrisler hakkında, başlı başına birer nesne olarak yazdı [@cayley1858]. Bu makalesinde her kare matrisin kendi karakteristik polinomunun bir kökü olduğunu, yani $p_A(A) = 0$ olduğunu belirtti. Bunu @exr:eig-cayley-hamilton ile yapılanlar gibi $2 \times 2$ matrisler için ve $3 \times 3$ matrisler için kontrol etti. Genel durumda ispatlamayı gerekli görmediğini yazdı. William Rowan Hamilton bunun kuaterniyonlar için bir durumunu bulmuştu, bu yüzden teoreme Cayley-Hamilton teoremi denir. Almanca “kendi” anlamına gelen “eigen” ile kurulan sözcükler, David Hilbert'in 1904 dolaylarında integral denklemler üzerindeki çalışmasıyla geldi. İngilizce, daha eski “characteristic root” ve “latent root” sözcüklerinin yanında yarı Almanca “eigenvalue” sözcüğünü benimsedi.

Fibonacci sayıları 1202 tarihli Liber Abaci kitabına dayanır. @eq:eig-binet formülü, onu 1843'te yayımlayan Jacques Binet'in adını taşır, ama Abraham de Moivre onu bir yüzyıldan fazla önce biliyordu. Kuvvet yöntemi eski ve doğal bir yöntemdir. Richard von Mises ve Hilda Pollaczek-Geiringer onu 1929'da denklemler için başka pratik yöntemlerle birlikte anlattı [@misespollaczek1929] ve yöntem sık sık von Mises yöntemi diye anılır. Ters yineleme ise 1940'larda geldi. Semyon Gershgorin, @exr:eig-gershgorin içindeki disk teoremini 1931'de yayımladı [@gershgorin1931].

## Buradan nereye

Bölüm 9 bu bölümü üç tür sisteme uygular. Bir Markov matrisinin özdeğerlerinden biri 1'dir ve bu özdeğere ait özvektör, rastgele bir sürecin uzun dönemli dağılımıdır. Kuvvet yöntemi bu dağılımı web matrisi için bulur. Bir çizgenin Laplace matrisinin özdeğerleri, çizgenin parçalarını sayar ve çizgenin ne kadar bütün olduğunu ölçer. $\mathbf{u}' = A\mathbf{u}$ diferansiyel denklem sisteminin çözümleri $e^{\lambda t}\mathbf{v}$ biçimindedir ve özdeğerlerin gerçek kısımlarının işaretleri, çözümlerin büyüyüp büyümediğini ya da sönüp sönmediğini belirler.

Bölüm 12, gerçek simetrik bir matrisin gerçek özdeğerlere ve birbirine dik özvektörlerden oluşan bir tabana sahip olduğunu ispatlar. Bu, Cauchy'nin teoremidir. Bölüm 13 bunu tekil değer ayrışımı için, yani $A^{\mathsf T}A$ matrisinin özdeğerleri için kullanır. Doğrusal cebirin ikinci cildi @rem:eig-jordan içindeki Jordan biçimini, her matris için Cayley-Hamilton teoremini ve programların bir matrisin bütün özdeğerlerini bulma yolu olan QR algoritmasını ele alır [@trefethenbau1997, Ders 25-28]. Kuantum mekaniğinde bir operatörün özdeğerleri bir ölçümün verebileceği değerlerdir. Titreşimlerin incelenmesinde ise özdeğerler doğal frekansların kareleridir.

## Başka kitaplar

[@axler2024, Bölüm 5], karmaşık bir uzaydaki her operatörün bir özdeğeri olduğunu determinant kullanmadan, polinomlara dayanan kısa bir akıl yürütmeyle ispatlar ve köşegenleştirme koşullarını operatörler diliyle verir. [@strang2023, Bölüm 6], bu bölüme ve sonrakine yakın olarak özdeğerlerden, matris kuvvetlerinden ve diferansiyel denklemlerden pek çok örnek içerir. [@hornjohnson2013, Bölüm 1], özdeğerler, karakteristik polinom ve benzerlik hakkındaki bilgileri daha yüksek bir düzeyde ve çok sayıda alıştırmayla bir araya getirir. [@trefethenbau1997, Ders 24-28], bilgisayarların özdeğerleri kuvvet yönteminden QR algoritmasına kadar nasıl bulduğunu açıklar.
