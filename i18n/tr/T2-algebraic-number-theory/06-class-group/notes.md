---
title: "Notlar"
source: content/T2-algebraic-number-theory/06-class-group/notes.md
source_hash: "1765357a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Sınıf fikri idealden daha eskidir. Bölüm 8'in anlattığı gibi Gauss, bir diskriminantın ikili kuadratik formlarını sonlu sayıda sınıfa ayırdı. Kummer 1847'de, mertebesi asal olan bir birim kökten kurulan tam sayılar için ideal asal çarpanları ortaya koydu [@kummer1847]. İki ideal sayıya, aynı ideal sayıyla çarpıldıktan sonra asıl sayılar olduklarında denk dedi [@kummer1847, s. 353] ve sınıfların sayısı onun Fermat'nın son teoremi üzerine çalışmasına girdi. Dedekind 1871'de ideal sayıların yerine idealleri koydu ve böylece sınıflar her sayı cismi için tanımlanmış oldu [@dedekind1871].

$\frac{n!}{n^n}(\frac4\pi)^{r_2}$ çarpanlı sınır sayılar geometrisinden gelir. Minkowski 1891'de, bir kuadratik formun en küçük değeri için bulduğu sınırı ideallere uyguladı [@minkowski1891]. Hurwitz 1895'te, ideal teorisinin yeni bir temellendirilmesinin ilk adımı olarak, sonluluğu @lem:fcls-hurwitz gibi bir lemmadan çıkardı [@hurwitz1895a]. 1919'da lemmaya geri döndü [@hurwitz1919]. Doğrusal formlar üzerine Minkowski teoremiyle, $n > 1$ için $t < \sqrt{\lvert d_K\rvert}$ katlarının yettiğini gösterdi.

Hilbert, bir sayı cisminin Galois grubu değişmeli olan dallanmamış genişlemelerini inceledi. 1900 dolaylarında, bunlar için genel olarak beklediği teoremleri ifade etti. Bunlar, göreli Abel cisimleri üzerine makalesinin 1902 tarihli biçiminin son kısmındadır [@hilbert1898]. Daha sonra başkaları tarafından ispatlandılar ve @sec:fcls-s-integers kısmındaki cisim onun adını taşır.

$x^2 + d = y^3$ denklemine çoğu zaman Mordell denklemi denir, çünkü Mordell onu 1914 tarihli uzun bir makalede inceledi [@mordell1914]. @thm:fcls-cubes teoreminin yöntemi, Euler'in $d = 2$ için yaptığının bir çeşididir. Mordell daha sonra, her $d \neq 0$ tam sayısı için denklemin yalnızca sonlu sayıda tam sayı çözümü olduğunu gösterdi [@mordell1923]; T4 ise böyle denklemlere eliptik eğriler olarak bakar.

@exr:fcls-nagell alıştırması Nagell'in bir teoremine yakındır. Her pozitif $n$ tam sayısı için, sınıf sayısı $n$'ye bölünen sonsuz sayıda sanal kuadratik cisim vardır [@nagell1922]. @exr:fcls-cohen-lenstra alıştırmasının sanısı 1984'tendir [@cohenlenstra1984]. Cohen ve Lenstra basit bir kuraldan başlar: mertebesi tek sayı olan sonlu bir değişmeli $G$ grubu, sınıf grubunun tek sayı mertebeli kısmı olarak, $1/\lvert\operatorname{Aut}(G)\rvert$ ile orantılı bir sıklıkla ortaya çıkmalıdır. Bu kuraldan $c_p$ payını ve daha birçok sayıyı türetirler.

## Buradan nereye

Bölüm 7 ikinci sonluluk teoremini, birimler üzerine olanı ispatlar. Onunla @lem:fcls-real-generator bütün sayı cisimlerine genişler, dolayısıyla bir program bir idealin esas olup olmadığına karar verebilir. Bölüm 8, kuadratik cisimlerin sınıflarını indirgenmiş formlarla yeniden sayar ve onun sınıf sayısı algoritması bizimkinden çok daha hızlıdır. Bölüm 9 yalnızca, $p$ asalının $\mathbb{Q}(\zeta_p)$'nin sınıf sayısını bölüp bölmediği sorusunu gerektirir. @thm:fcls-cubes teoremindeki küpköklü argüman orada bir $p$-inci kökle geri gelir. Bölüm 10, $h_K$ için $K$'nin zeta fonksiyonunun rezidüsünü içeren bir formül ispatlar. Bu formül, @fig:fcls-growth içinde sanal kuadratik cisimler için $h_K$'nin neden kabaca $\sqrt{\lvert d_K\rvert}$ gibi büyüdüğünü açıklar. Hilbert sınıf cismi T6'nın bir konusudur.

Mathlib'de [@mathlib2026] sınıf sayısı `NumberField.classNumber`'dır ve `NumberField.classNumber_eq_one_iff`, bunun ancak ve ancak tam sayılar halkası bir esas ideal halkası ise $1$ olduğunu söyler. @thm:fcls-finite teoreminin birinci iddiası `NumberField.exists_ideal_in_class_of_norm_le`'dir. Sonluluğun kendisi orada ikinci yolla, `ClassGroup.fintypeOfAdmissibleOfFinite` ile ispatlanır. *Admissible* sözcüğü, @lem:fcls-hurwitz lemmasının, sayı cisimlerini ve fonksiyon cisimlerini birlikte kapsayan bir biçimde ifade edilen güvercin yuvası adımını anlatır. $\mathcal{O}_{K,S}$ halkası `Set.integer`'dır ve kütüphane bunun bir yerelleştirme ve bir Dedekind bölgesi olduğunu da gösterir. @thm:fcls-cubes teoreminin orada bir biçimini bulamadık.

## Başka kitaplar

[@marcus2018, Bölüm 5] sonluluğu önce kaba bir sabitle, sonra Minkowski sınırıyla ispatlar ve alıştırma olarak birçok sınıf grubu içerir. [@stewarttall2015], kuadratik ve siklotomik cisimlerin sınıf gruplarını elle hesaplar. [@irelandrosen1990, Bölüm 12], Hurwitz lemmasıyla yapılan ispatı kullanır, dolayısıyla sayılar geometrisini gerektirmez. [@cohen1993, Bölüm 5 ve Kısım 6.5], büyük diskriminantlar için algoritmaları verir.
