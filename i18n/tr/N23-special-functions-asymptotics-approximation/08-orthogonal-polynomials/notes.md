---
title: Notlar
source: content/N23-special-functions-asymptotics-approximation/08-orthogonal-polynomials/notes.md
source_hash: "164965cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Bir ölçünün tamamını ortogonal polinomlarıyla incelemek sürekli kesirlere dayanır. Thomas Joannes Stieltjes 1894'te bunlar üzerine uzun bir inceleme yazdı [@stieltjes1894]. $(0, \infty)$ yarı doğrusu üzerinde, bütün mertebelerden momentleri verilmiş olan bir pozitif kütle dağılımı arar ve bu soruya moment problemi adını verir. İki durum olduğunu bulur. Belirli durumda bir çözüm, belirsiz durumda sonsuz sayıda çözüm vardır. Hangi durumun geçerli olduğuna, sürekli kesrindeki sayılar karar verir. İncelemenin 55 ve 56 numaralı maddelerinde, serbest bir parametre içeren ve momentleri bu parametreye bağlı olmayan açık yoğunluklar verir. @prop:opol-stieltjes önermesindeki ağırlıkların kaynağı oradadır. Nokta kütlelerinin bir toplamını ve bir yoğunluğu aynı biçimde yazmak için, bugün adını taşıyan integrali ortaya koydu.

Klasik polinomların adları, ortak teorilerinden daha eskidir. Pafnuty Chebyshev, $T_n$ polinomlarını 1854'te buhar makineleri üzerine bir sorudan buldu [@chebyshev1854]. @thm:opol-mehler içindeki çift doğrusal seri, Mehler'in 1866 tarihli bir makalesindedir [@mehler1866]. @thm:opol-mehler-heine için alışılmış kaynak, onun iki küresel başlıkla sınırlanan bir cismin elektriği üzerine 1868 tarihli makalesidir [@mehler1868]. Legendre'ın, Christoffel'in ve Favard'ın bu bölümün konuları üzerine ilk makaleleri için kontrol edilmiş bir kaynak bulamadık, bu yüzden onlar için tarih vermiyoruz.

@prop:opol-golub-welsch önermesinin arkasındaki algoritmayı Gene Golub ve John Welsch 1969'da yayımladı [@golubwelsch1969].

Bu yüzyılın iki sonucu bu araçları kullanır. Doron Lubinsky 2009'da $[-1, 1]$ üzerindeki farklı ölçülerin $K_n$ çekirdeklerini karşılaştırdı [@lubinsky2009]. Yoğunluğun pozitif ve sürekli olduğu bir noktanın yakınında, geniş bir ölçü sınıfının çekirdeği, sıfırların uzaklığına göre yeniden ölçeklendiğinde, Legendre ağırlığındakiyle aynı limiti verir. Percy Deift, Alexander Its ve Igor Krasovsky 2011'de, tekil noktaları olan ağırlıklar için moment determinantlarının asimptotiğini buldu [@deiftitskrasovsky2011]. Onlar birim çember üzerindeki ortogonal polinomlarla çalışır.

## Buradan nereye

Bölüm 9 bir düzlem dalgayı Legendre polinomlarına açar ve katsayılar Bessel fonksiyonlarıdır. Bölüm 10, @lem:opol-selection lemmasını $[0, \infty)$ üzerindeki monoton fonksiyonlar için kullanır. Bölüm 12, $U_n$ Chebyshev polinomlarının sıfırlarını düğüm olarak kullanır ve Bölüm 13, bir polinomun bir aralıktaki türevini $T_n'(1)$ değeriyle sınırlar.

Üç köşegenli Jacobi matrisi, ikinci mertebeden bir diferansiyel operatörün ayrık bir biçimidir. Bütün satırları olan sonsuz matrisi bir operatör olarak alırsak ölçü onun spektral ölçüsüdür. O zaman moment problemi ancak ve ancak bu operatörün yalnızca bir öz-eşlenik genişlemesi varsa belirlidir. Barry Simon'ın makalesi bütün problemi bu yolla ele alır [@simon1998].

Rastgele matrisler, $K_n$ çekirdeğinin ortaya çıktığı ikinci bir yerdir. Köşegenindeki ve üstündeki girdileri bağımsız ve uygun varyanslı Gauss sayıları olan, köşegende gerçek ve üstünde karmaşık olan bir $n \times n$ Hermitsel matris alın. Özdeğerlerinin yoğunluğu, bir Vandermonde determinantının karesini içerir. Demek ki Hermite ağırlığının $K_n$ çekirdeği özdeğerlerin bütün korelasyonlarını verir ve Christoffel-Darboux formülü büyük $n$ için onların limitini verir.

Bu el kitabının iki bölümü bu polinomlarla başka araçlarla karşılaştı. N8, Hermite fonksiyonlarını Fourier dönüşümünün özfonksiyonları olarak kullanır ve N4, Legendre polinomlarını bir diferansiyel denklemden bulur.

## Başka kitaplar

[@szego1939] klasik kitaptır ve Bölüm 3'ten 8'e kadar olan bölümleri bu bölümün konularını, sıfırlar ve büyük dereceler üzerine çok daha fazla ayrıntıyla içerir. [@andrewsaskeyroy1999], ana araç hipergeometrik fonksiyon olmak üzere, Bölüm 5'te ortogonal polinomları ve Bölüm 6'da klasik aileleri ele alır. [@gautschi2004] hesapla ilgilidir: bir ölçüden indirgeme bağıntısının nasıl elde edildiği ve yolda ne kadar doğruluk kaybedildiği. [@golubmeurant2010], Gauss kurallarını matris fonksiyonlarının girdilerini sınırlamak için kullanır. Uygulamada yaklaşım ve kuadratür için [@trefethen2019] iyi bir sonraki kitaptır. Bütün ailelerin formülleri [@olver2026] kaynağının Bölüm 18'indedir.

Mathlib'de [@mathlib2026] `Polynomial.hermite`, baş katsayısı 1 olan ve $e^{-x^2/2}$ ağırlığına ait ailedir; `Polynomial.hermite_eq_deriv_gaussian` ise onun Rodrigues formülüdür. $[0, 1]$ üzerindeki Legendre polinomları `Polynomial.shiftedLegendre`'dır. Chebyshev polinomlarının kendi ağırlıkları için bir ortogonallik teoremi vardır: `Polynomial.Chebyshev.integral_eval_T_real_mul_eval_T_real_measureT_of_ne`. Mathlib'de genel bir ölçünün ortogonal polinomları, Gauss kuralı ve Favard teoremi yoktur. @exr:opol-lean alıştırmasının çözümü, üç terimli bir indirgeme bağıntısının doğru dereceli polinomlar verdiğini ispatlar.
