---
title: "Notlar ve tarihçe"
source: content/N16-ergodic-theory/01-measure-preserving/notes.md
source_hash: "01e7fb26"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Koopman 1931'de Hamilton mekaniğinin bir akışını bir üniter operatörler ailesi olarak yazdı [@koopman1931]. Ertesi yıl von Neumann bu yöntemi bir teoriye dönüştürdü [@vonneumann1932b]. $U_T$ operatörü adını Koopman'dan alır.

Halmos ve von Neumann 1942'de, Lebesgue ölçüsüyle bir aralığa izomorf olan olasılık uzaylarını betimledi [@halmosvonneumann1942]. Rokhlin 1949'da kütlesi pozitif olan en çok sayılabilir çoklukta noktaya da izin verdi [@rokhlin1949]. Halmos'un derlemesi teorinin 1949'daki durumunu gösterir [@halmos1949].

Rényi gerçek sayıların, ikili basamakları, sürekli kesirleri ve tam sayı olmayan bir $\beta$ tabanındaki basamakları içeren açılımlarını inceledi [@renyi1957]. Parry, $x \mapsto \beta x \bmod 1$ dönüşümünün değişmez yoğunluğu için formülü buldu [@parry1960].

Ulam yöntemi, onun problemler kitabındaki bir öneridir [@ulam1960]. Li 1976'da yöntemin $\lvert T' \rvert > 2$ olan ve tek bir değişmez yoğunluğu olan parça parça pürüzsüz dönüşümler için yakınsadığını ispatladı [@li1976].

Boole 1857'de $x \mapsto x - \frac1x$ dönüşümünün doğru üzerindeki integrali değiştirmediğini buldu [@boole1857]. Adler ve Weiss 1973'te Boole dönüşümünün doğru üzerindeki Lebesgue ölçüsü için ergodik olduğunu ispatladı [@adlerweiss1973]. @exr:mps-boole-ergodic için verdiğimiz çözüm onların ispatı değildir.

## Buradan nereye

Bölüm 2 bir noktanın bir kümeye ne sıklıkta geri geldiğini sorar, Bölüm 3 ise bir yörünge boyunca alınan ortalamaların yakınsadığını ispatlar. Bölüm 4 kedi dönüşümünün ergodik olduğunu ve karıştırdığını gösterir. Gauss dönüşümü ve aktarma operatörü Bölüm 6'da, $U_T$ operatörü Bölüm 7'de geri gelir. Bölüm 9 iki sistemin ne zaman izomorf olduğunu tanımlar.

## Başka kitaplar

Einsiedler ve Ward ölçü koruyan dönüşümleri, ergodikliği ve $U_T$ operatörünü kitaplarının Kısım 2.1, 2.3 ve 2.4'ünde ele alır [@einsiedler2011]. Walters ölçü koruyan dönüşümleri ve ergodikliği Bölüm 1'de ele alır [@walters1982], Petersen ise Bölüm 1 ve 2'de [@petersen1983]. Viana ve Oliveira'da Kısım 1.3'te birçok örnek, Kısım 2.4'te doğal genişlemeler ve Kısım 7.3'te aralık değiş tokuşları vardır [@viana2016].

Mathlib'de `MeasureTheory.MeasurePreserving`, @def:mps-system içindeki ölçü koruyan dönüşümler kavramıdır ve `Ergodic`, @def:mps-ergodic içindeki kavramdır. `AddCircle.ergodic_add_left` ve `AddCircle.ergodic_nsmul` teoremleri, irrasyonel dönmeler ve ikiye katlama dönüşümü üzerine sonuçlarımızı içerir [@mathlib2026].
