---
title: Notlar
source: content/N24-integral-equations/12-numerical-methods/notes.md
source_hash: "769feda4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Evert Nyström yöntemini 1930'da, “integral denklemlerin pratik çözümü” üzerine Almanca bir makalede yayımladı [@nystrom1930]. Yöntemde @alg:nyst-solve algoritmasının üç adımı vardır: integralin yerine bir kural, düğümlerdeki değerler için bir doğrusal sistem ve bütün öteki noktalar için formül olarak denklemin kendisi. Makale, yöntemi sınır değer problemlerine uygular.

Topluca kompakt operatör kümeleri, Philip Anselone ile Ramon Moore'un integral denklemlerin yaklaşık çözümleri üzerine çalışmasından gelir [@anselonemoore1964]. Anselone ile Theodore Palmer'ın 1968 tarihli makalesi kaynak olarak o çalışmayı gösterir ve spektrumları inceler [@anselonepalmer1968]. $T_n$ operatörlerinin topluca kompakt olduğunu ve her $u$ için $T_n u \to Tu$ olduğunu varsayın. O zaman $T_n$'nin spektrumu, bir $n$'den başlayarak, $T$'nin spektrumunun verilen herhangi bir komşuluğundadır. Basit bir özdeğer için @exr:nyst-eigenvalue bir hız verir.

Logaritma için özel ağırlıklar, çoğu zaman adıyla anıldıkları Kress'ten daha eskidir. [@hao2014] derlemesi, yöntemin Martensen'e [@martensen1963] ve Kussmaul'a [@kussmaul1969] ait olduğunu söyler. Rainer Kress 1990'da, bir köşenin yakınına çok düğüm koyan bir değişken değiştirme ekledi [@kress1990]. Aynı derleme, logaritmik çekirdekler için dört kuralı karşılaştırır. Bu bölümün yöntemi en hızlı yakınsar, ama çekirdeğin bir formülle ayrılmasını gerektirir ve hızlı çokkutup yöntemiyle doğrudan birleşmez. Yalnızca birkaç ağırlığı değiştiren kurallar arasında Alpert'inki [@alpert1999], aynı sayıda düğümle, Kapur ile Rokhlin'inkinden [@kapurrokhlin1997] 2 ile 8 basamak fazlasını verdi.

Vladimir Rokhlin 1985'te, potansiyel teorisinin integral denklemleri için hızlı bir çözücü yayımladı [@rokhlin1985]. Leslie Greengard ile yazdığı 1987 tarihli makale, birçok parçacık arasındaki kuvvetler üzerinedir [@greengardrokhlin1987]. Düzgün dağılmayan noktalar için, noktaların sık olduğu yerde daha ince olan bir ağaçlı biçimi 1988'de geldi [@carrier1988].

Açılımla kuadratür 2013 tarihlidir [@klockner2013]. Makalede iki hatanın toplamı üzerine bir teorem vardır: biri yerel açılımın kesilmesinden, öteki katsayıları için kullanılan kuraldan gelir. Barnett'in 2014 tarihli makalesi, analitik bir eğrinin yakınında düz toplamın hatasını açıklar ve bir onarım olarak yerel açılımları inceler [@barnett2014].

## Buradan nereye

Hızlı yöntemin sınırlarını düzgün dağılmış noktalarla ispatladık. Düzgün dağılmayan noktalar için @sec:nyst-multipole yalnızca sonucu anar; uzaklık için kuralıyla birlikte açılımla kuadratür için ise kaynağı verdik. Uzayda $z$'nin kuvvetlerinin yerini küresel harmonikler alır ve ağaçta karelerin yerinde küpler vardır.

C1 ve C3 ciltleri doğrusal sistemleri genel olarak ele alır. Rastgeleleştirilmiş doğrusal cebir üzerine planlanan C26 cildi, düşük rankları çekirdek için bir formül olmadan bulur.

Pürüzsüz çekirdekli bir birinci tür denklem bu bölümün dışındadır. Daha çok düğüm, matrisinin koşulunu kötüleştirir; çare @sec:hske-tikhonov kısmındadır.

## Başka kitaplar

[@atkinson1997], bu bölümün konusu üzerine bütün bir kitaptır. İçinde dejenere çekirdekler, izdüşüm yöntemleri, Nyström yöntemi, yineleme ve düzlemde ve uzayda sınır integral denklemleri vardır. [@kress2014], @sec:nyst-logarithm kısmının logaritmik çekirdekleriyle birlikte teoriyi ve sayısal yöntemleri tek bir kitapta verir. [@trefethen2014] makalesi, periyodik fonksiyonlar için yamuk kuralının uzun ve kolay okunan bir anlatımıdır. Determinantlar için [@bornemann2010] içinde hata sınırları, kısa programlar ve tarihin bir derlemesi vardır.

Mathlib'de [@mathlib2026] yamuk kuralı `trapezoidal_integral`'dır. `trapezoidal_error_le_of_c2` teoremi, onun iki sürekli türevi olan bir fonksiyon için hata sınırıdır; `trapezoidal_error_le`'nin varsayımları daha zayıftır. `isUnit_one_sub_of_norm_lt_one` lemması, @thm:nyst-anselone teoreminin ispatındaki gibi, $\lVert B \rVert < 1$ için $I - B$'nin tersini verir. `isCompactOperator_of_tendsto` teoremi, kompakt operatörlerin normda bir limitinin kompakt olduğunu söyler. @prop:nyst-no-norm gereğince bu teorem bir kuralın $K_n$ operatörlerine uygulanamaz. Mathlib'de topluca kompakt operatör kümeleri, Nyström yöntemi ve hızlı çokkutup yöntemi yoktur.
