---
title: Notlar
source: content/S23-vectors-and-complex-numbers/01-arrows-that-add/notes.md
source_hash: "59187359"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Paralelkenar kuralı, “vektör” sözcüğünden daha eskidir. Isaac Newton, 1687 tarihli *Principia* adlı kitabında bu kuralı kuvvetler için, hareket yasalarının ilk sonucu olarak ifade etti. Aynı anda iki kuvvetin ittiği bir cisim, bu iki itmenin paralelkenarının köşegeni boyunca hareket eder [@crowe1967]. Newton'dan sonraki iki yüzyıl boyunca kuvvetler, hızlar ve yer değiştirmeler bu kuralla toplandı ama kimse onları kendi başına birer nicelik olarak yazmadı.

Bu adımı 1830'larda İtalya'da Giusto Bellavitis attı. Paralel, eşit uzunlukta ve aynı yöne bakan iki doğru parçasına “eşdeğerli” dedi. Bu, @def:vector-of-segment ile verdiğimiz tanımdır. Eşdeğerlikleri de denklemlerle hesap yapar gibi kullandı [@crowe1967]. 1844'te Hermann Grassmann, yönlü doğru parçalarının toplamlarına ilişkin, istenen sayıda boyutta geçerli bir kuram yayımladı. O sırada bu kuramı çok az okur anladı [@crowe1967]. William Rowan Hamilton “vektör” sözcüğünü 1840'larda, kuaterniyonlar üzerindeki çalışmasında ilk kez kullandı [@crowe1967]. Sözcük, “taşımak” anlamındaki Latince *vehere* fiilinden gelir: bir vektör, bu bölümdeki gibi, bir noktayı bir başka noktaya taşır. Fizikte ve mühendislikte bugün kullanılan vektör cebiri, 1880'lerde Josiah Willard Gibbs ve Oliver Heaviside tarafından biçimlendirildi [@crowe1967].

Bir üçgenin kenarortaylarının tek noktada kesiştiği teoremi vektörlerden çok daha eskidir. @thm:medians-meet bunun kısa bir vektör ispatını verir. @exr:ceva-vectors, bir üçgenin köşelerinden geçen üç doğruya ilişkin Ceva teoremine götürür. Bu teoremi alanlarla yapılan bir ispatla [@coxeter1967, Kısım 1.2] içinde okuyabilirsiniz.

## Buradan nereye

Bir sonraki bölümde düzleme bir ızgara koyacağız ve her vektör bir sayı ikilisi, yani bileşenleri olacak. O zaman toplamlar ve katlar sayıların toplamları ve katları olur, bu bölümün ispatları da birer hesaba dönüşür. @thm:two-directions teoreminde iki doğrultu, paralel olmayan herhangi iki vektör olabilir. Bu serbestlik A1 Doğrusal Cebir'de geri gelir. Orada bir vektör, her doğrultu seçimi için bir tane olmak üzere birçok koordinat sisteminde yazılabilir.

@thm:addition-rules teoremindeki ve @prop:multiple-rules önermesindeki kurallar, A1 Doğrusal Cebir'in vektör uzayının tanımı olarak aldığı kurallardır. Orada sayı listeleri, polinomlar ve fonksiyonlar da vektördür, çünkü aynı kurallara uyarlar.

Bu kitabın Lean kütüphanesi, @pit:vector-has-no-place ile vurgulanan nokta ile vektör arasındaki ayrımı korur. Orada düzlem bir nokta kümesidir, vektörler bu kümeye yer değiştirmelerle etki eder ve $\overrightarrow{AB}$ iki noktanın farkı olarak yazılır. Matematikçiler, yer değiştirmeleriyle birlikte böyle bir nokta kümesine afin uzay der.

## Başka kitaplar

Strang ve Herman [@strang2016, Kısım 2.1] düzlemdeki vektörleri fizikten alınmış birçok çözümlü örnekle işler. Rusczyk [@rusczyk2009], matematik yarışmaları düzeyinde vektör problemleri içeren bir bölüm sunar. Hefferon [@hefferon2020, Bölüm 1, Kısım II] okları sayı listeleriyle ilişkilendirir ve doğrusal cebire geçiş yapar. Coxeter ve Greitzer [@coxeter1967] üçgenlere ilişkin klasik gerçekleri vektör kullanmadan ispatlar. Onların ispatlarını bizimkilerle karşılaştırmak iyi bir alıştırmadır.
