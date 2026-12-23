---
title: Sonraki adım
source: content/G4-manifolds/99-back/04-g4-where-next.md
source_hash: "8a780e8b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık yalnızca haritalarıyla verilen bir manifold üzerinde çalışabilir, onun diferansiyellerini bulabilir ve bir seviye kümesinin ne zaman altmanifold olduğuna karar verebilirsiniz. Bir vektör alanının akışını izleyebilir, parantezleri ve Lie türevlerini hesaplayabilir, birimin ayrışımlarıyla metrikler kurabilirsiniz. Sınırı olan kompakt yönlendirilmiş manifoldlar için Stokes teoremini ispatladınız ve onu kürelerin, simitlerin ve projektif uzayların de Rham gruplarını ve bir dönüşümün derecesini hesaplamak için kullandınız. Bir düzlemler alanını Frobenius teoremiyle test edebilir, matris gruplarında üstel dönüşümle hesap yapabilirsiniz. Bazı sonuçlar ispatsız verildi. Bunların arasında Kısım 10.7'deki de Rham teoremi ve Poincaré dualitesi ile Kısım 10.4'teki Künneth formülü vardır. Diğerleri, Kısım 10.5'te en yüksek derecede integralin birebirliği ve Kısım 4.8'deki üçgenleme teoremidir.

## G5 Cebirsel Topoloji

De Rham teoremi, de Rham gruplarının yalnızca topolojiye bağlı olan gerçek tekil kohomoloji grupları olduğunu söyler. G5, her türlü katsayıyla tekil homolojiyi ve kohomolojiyi kurar ve tam sayı katsayıları formların görebildiğinden fazlasını görür. $H_1(\mathbb{R}P^2; \mathbb{Z})$ grubunun mertebesi $2$'dir, oysa Bölüm 10'da $H^1(\mathbb{R}P^2) = 0$ idi. G5, küreler arası bir dönüşümün derecesini homolojiden tanımlar ve bu, Kısım 10.6'daki işaretli sayımla örtüşür. G5, homoloji için Poincaré dualitesini ispatlar ve Kısım 10.7'de sınıfların kama çarpımı olarak karşılaşılan kup çarpımı halkalarını hesaplar. G5 için G1 ve A4 gerekir.

## G8 Riemann Geometrisi

Kısım 7.3'teki metrikler G8'in başlangıcıdır. G8; Levi-Civita koneksiyonunu, eğrilik tensörünü, jeodezikleri ve bir metriğin üstel dönüşümünü ekler. Kompakt bir Lie grubu üzerindeki değişmez bir metrik için bu dönüşüm, Bölüm 12'deki üstel dönüşümle örtüşür. Kısım 9.7'deki Riemann hacim formu ve Kısım 7.7'deki Killing alanları geri gelir; ikincisi eğrilik sınırları altında Bochner yönteminde kullanılır. G8 için G3, G4 ve G5 gerekir.

## G9 Diferansiyel Topoloji

Bölüm 4, Sard teoremini ve kompakt manifoldlar için Whitney gömme teoremini ispatladı ve mod $2$ dereceyi tanımlamak için regüler değerleri kullandı. G9 bu araçların ve Kısım 4.6'daki transversalliğin üzerine kurulur. Bir Morse fonksiyonu, her kritik nokta için bir kulp olacak biçimde bir manifoldu kulplardan kurar. Kobordizm, manifoldları sınır oldukları manifoldlara göre sınıflandırır ve G9'un dönüm noktası Smale'in h-kobordizm teoremidir. G9 için G4 ve G5 gerekir.

## G11 Karakteristik Sınıflar

Kısım 6.7'deki, $TS^2$'nin yapıştırma fonksiyonu iki kez döner ve $\chi(S^2) = 2$'dir. G11 bu uyumu açıklar. Bir vektör demeti üzerine bir koneksiyon koyar, bu koneksiyonun eğriliğinin polinomlarını alır ve de Rham sınıfları koneksiyona bağlı olmayan kapalı formlar elde eder. Bunlar Euler, Chern ve Pontryagin sınıflarıdır ve Chern-Gauss-Bonnet teoremi Euler sınıfını $\chi$'ye bağlar. G11 için G5 ve G8 gerekir.

## G12 Lie Grupları

Bölüm 12, bir Lie grubunun Lie cebirini, üstel dönüşümü, kapalı alt grupları ve $SU(2) \to SO(3)$ çift örtüsünü buldu. G12 kompakt Lie gruplarını, onların maksimal torlarını ve köklerini, ayrıca temsillerini inceler. G12 için G4, G5, A9 Lie Cebirleri ve N7 Fonksiyonel Analiz gerekir.

## G16 Simplektik Geometri

Kısım 2.7'deki kotanjant demet, Kısım 8.8'deki kanonik formları taşır ve $\omega = -d\lambda$ 2-formu kapalı ve dejenere olmayandır. G16 böyle bir forma sahip manifoldları inceler. Darboux teoremi, $\omega$'nın standart form olduğu yerel koordinatlar verir, yani bir simplektik manifoldun yerel değişmezi yoktur. Cartan formülünün gösterdiği gibi, Hamilton akışları $\omega$'yı korur. Kısım 11.2'deki, $\theta \wedge d\theta$'nın hiç sıfır olmadığı kontak düzlemleri, bu teorinin, boyutun tek sayı olduğu durumdaki karşılığıdır. G16'da kontak manifoldlar üzerine bir bölüm vardır ve bu el kitabında onlar için ayrı bir cilt yoktur. G16 için G4 ve G5 gerekir.

## C8 Klasik Mekanik

Bir mekanik sistemin konfigürasyonları bir $Q$ manifoldu oluşturur. Sabit bir nokta etrafında dönen katı bir cisim için $Q = SO(3)$'tür. Hızlar $TQ$'yu, momentumlar $T^*Q$'yu oluşturur ve hareket denklemleri bir Hamilton vektör alanının akışıdır. Kısım 12.6'daki simetriler, Noether teoremiyle korunan nicelikler verir. C8 için N4 ve G4 gerekir.

## Fizik ciltleri

Kısım 8.7, Maxwell denklemlerini uzay-zaman üzerindeki bir 2-form için $dF = 0$ ve $d{\star}F = j$ olarak yazdı. C15 Genel Görelilik, uzay-zamanın düz metriğinin yerine eğriliği olan bir Lorentz metriği koyar. G21 Ayar Teorisi, $F$'nin yerine, $SU(2)$ gibi bir Lie grubuna sahip bir demet üzerindeki bir koneksiyonun eğriliğini koyar. C14 Kuantum Mekaniği, elektronun spini için Kısım 12.7'deki çift örtüyü kullanır. C16 Kuantum Alan Teorisi, G11 ve G12 üzerine kurulur.

## Diğer ciltler

G6 Riemann Yüzeyleri, karmaşık yapılı yüzeyleri inceler. N27 Pürüzsüz Dinamik Sistemler, Bölüm 5'teki akışları uzun zamanlar boyunca izler. N20 Geometrik Ölçü Teorisi, Bölüm 8'deki formların dualleri olan akımları inceler. N15 Çok Değişkenli Karmaşık Analiz de G4 üzerine kurulur. C25 Sonlu Eleman Dış Analizi, de Rham kompleksini taklit eden ayrık formlarla denklemleri çözer.

## Nereden başlamalı

De Rham gruplarını sevdiyseniz G5'i, sonra G9'u ya da G11'i okuyun. Eğrilik istiyorsanız G8'i, sonra G11'i okuyun. Bölüm 12'yi sevdiyseniz G5'i, A9'u ve N7'yi, sonra G12'yi okuyun. Akışları ve kanonik formları sevdiyseniz C8'i, sonra G16'yı okuyun.
