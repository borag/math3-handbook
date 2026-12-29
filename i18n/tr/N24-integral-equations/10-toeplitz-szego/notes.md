---
title: Notlar
source: content/N24-integral-equations/10-toeplitz-szego/notes.md
source_hash: "fade739e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Otto Toeplitz, $\sum_{j, k} a_{j-k} x_j y_k$ formlarını Göttingen'de, 1907'deki çalışmasında incelemeye başladı. David Hilbert'in sonsuz çoklukta değişkenli formlar teorisi için somut örnekler istiyordu. Onlara L-formları dedi, çünkü katsayıları bir Laurent serisinden gelir [@deiftitskrasovsky2013]. 1911'de daha uzun bir makale geldi [@toeplitz1911a].

Szegő birinci limit teoremini sürekli pozitif semboller için 1915'te ispatladı [@szego1915]. George Pólya onu sanı olarak ortaya atmıştı. Szegő 1920'de özdeğerlerin dağılımını buldu. [@grenanderszego1958] kitabı bu teoriyi istatistikteki kullanımlarıyla birlikte toplar.

Güçlü teoremin kökeni mıknatıslar teorisindedir (@sec:tplz-link-magnet). Lars Onsager ve Bruria Kaufman, mıknatıslanma için bir Toeplitz determinantının limitine ihtiyaç duyuyordu. Soru, Shizuo Kakutani aracılığıyla Szegő'ye ulaştı; o da soruyu, türevi bir Hölder koşulunu sağlayan pozitif semboller için cevapladı [@szego1952]. Mark Kac 1954'te karmaşık semboller için de işleyen bir ispat verdi [@kac1954]. Sonra birçok yazar, sembol üzerindeki koşulu zayıflattı. [@deiftitskrasovsky2013] derlemesi bu tarihçeyi ayrıntılı anlatır.

Operatörler konuya daha sonra girdi. Philip Hartman ve Aurel Wintner, operatör olarak Toeplitz matrislerinin spektrumunu 1950'de inceledi ve 1954'te gerçek değerli semboller için tümüyle buldu [@hartmanwintner1950; @hartmanwintner1954]. İkinci makalelerinde, yalnızca sınırlı sembollerin sınırlı operatörler verdiğinin bir ispatı da vardır [@axler2010]. Arlen Brown ve Paul Halmos, bu operatörlerin cebirinin incelenmesini başlatan makaleyi yazdı [@brownhalmos1964]. $S^* A S = A$ denklemi ve çarpımlar üzerine teorem oradandır. Hankel operatörleri üzerine teoremler 1957 ve 1958'dendir [@nehari1957; @hartman1958].

Harold Widom güçlü limit teoremini 1976'da operatörlerle, değerleri matris olan semboller için de, ispatladı [@widom1976]. Bir komütatörün izi ve dört üstelin determinantı Helton ile Howe'un çalışmasındandır [@heltonhowe1973]. Borodin ve Okounkov formüllerini 2000'de, Alexander Its ile Percy Deift'in bir sorusuna cevap olarak buldu [@borodinokounkov2000]. Geronimo ile Case'in onu 1979'da bulmuş olduğu ortaya çıktı [@geronimocase1979].

## Buradan nereye

Bölüm 9, doğru üzerindeki bir sembolü, @eq:tplz-factors eşitliğinin çember üzerinde yaptığı gibi çarpanlarına ayırır ve onunla yarı doğru üzerindeki integral denklemlerini çözer. Bölüm 11, hangi sürekli semboller için $T(a)$'nın sonlu bir boyut dışında tersinir olduğunu sorar. Cevap şudur: ancak ve ancak $a$'nın çember üzerinde sıfırı yoksa. O zaman indeks, $a(\mathbb{T})$ eğrisinin 0 çevresindeki dolanım sayısının ters işaretlisidir. Böyle bir teoremin olanaklı olmasının nedeni, @cor:tplz-product-error içindeki kompakt $H(a) H(\tilde b)$ operatörüdür.

$D_{n+1}/D_n$ oranları ve en iyi polinomları, çember üzerindeki ortogonal polinomlar teorisinin başlangıcıdır. [@simon2005b] kitabı oradan başlar ve güçlü limit teoreminin altı ispatını içerir. Toeplitz determinantları, rastgele üniter matrislerin özdeğerlerini de betimler: $D_n(a)$, böyle bir matrisin $z_1, \dots, z_n$ özdeğerleri üzerinden $\prod_j a(z_j)$'nin ortalama değeridir.

## Başka kitaplar

[@bottchersilbermann2006], Toeplitz operatörleri ve determinantları üzerine standart kitaptır. Bu bölümün, yalnızca ifade ettiklerimiz de içinde olmak üzere, bütün teoremlerini ve pürüzsüz olmayan semboller için daha pek çoğunu içerir. [@douglas1998], son iki bölümü Hardy uzayları ve Toeplitz operatörleri üzerine olan, Hilbert uzaylarındaki operatörler üzerine bir derstir. [@grenanderszego1958] daha eskidir ve yalnızca klasik analiz kullanır. [@mccoywu1973] düzlemdeki mıknatıs için determinantları türetir.

Mathlib'de [@mathlib2026] çember üzerindeki Fourier katsayıları `fourierCoeff`'tir. Parseval eşitliği `tsum_sq_fourierCoeff`'tir, yakınsama için de `hasSum_sq_fourierCoeff` vardır. Bir operatörün eşleniği `ContinuousLinearMap.adjoint`'tir. Matrisler için $\det(I + UV) = \det(I + VU)$ kuralı `Matrix.det_one_add_mul_comm`'dur. Mathlib'de çember üzerinde Hardy uzayı, Toeplitz ve Hankel operatörleri ve birim operatör ile iz sınıfı bir operatörün toplamının determinantı yoktur.
