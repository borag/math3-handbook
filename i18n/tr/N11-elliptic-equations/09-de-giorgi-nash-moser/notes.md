---
title: "Notlar"
source: content/N11-elliptic-equations/09-de-giorgi-nash-moser/notes.md
source_hash: "56e6c35b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert'in on dokuzuncu problemi 1900'dendir [@hilbert1902b]. Bernstein 1904'te, düzlemde üç sürekli türevi olan çözümlerin analitik olduğunu ispatladı [@bernstein1904]. Sonraki elli yılda varsayım gittikçe zayıfladı. 1938'de Morrey yalnızca sonlu enerji gerektirdi, ama yalnızca düzlemde [@morrey1938].

De Giorgi boşluğu bütün boyutlarda kapattı. Makalesi 1957'de Torino akademisinin yayınlarında çıktı [@degiorgi1957] ve İtalya dışında az kişi onu hemen gördü. Nash New York'ta aynı soru üzerinde çalıştı ve o da soruyu, önce ısı denklemi için, çözdü [@nash1958]. De Giorgi'nin ispatını ancak kendisininkinden sonra duydu.

Moser kuvvetlerle olan ispatı 1960'ta verdi [@moser1960]. Bir yıl sonra Harnack eşitsizliğini ispatladı [@moser1961]. @lem:ecz-exponential lemmasının içerdiği John ve Nirenberg lemması aynı zaman ve yerdendir ve ona negatif ve pozitif kuvvetler arasındaki köprüyü verdi. Stampacchia, sınır değerleri ve Lebesgue uzaylarındaki veriler için teoriyi geliştirdi [@stampacchia1965]. Littman ve Weinberger ile birlikte Green fonksiyonu için sınırları ve düzenli sınır noktalarını buldu [@littman1963]. Grüter ve Widman bu sınırları 1982'de genişletti [@gruterwidman1982]. Aronson'un ısı çekirdeği için sınırları 1967'dendir [@aronson1967]. Piccinini ve Spagnolo düzlemdeki en iyi üsleri buldular [@piccininispagnolo1972].

Keller, düzlemdeki bir karışımın iki ortalama iletkenliği ile malzemeleri değiş tokuş edilmiş karışımınkiler arasında bir bağıntı ispatladı [@keller1964]. Dama tahtası için $\sqrt{ab}$ değeri özel bir durumdur. Salınan test fonksiyonlarıyla homojenleştirme 1970'lerde Tartar'a aittir.

## Buradan nereye

Bölüm 10, Hölder kestirimini diverjans biçiminde olmayan denklemler için ispatlar. Orada hiçbir test fonksiyonu yardım etmez ve ispat, değen paraboller ve küpler kullanır. Bölüm 11, @thm:edg-holder teoremini ve @lem:edg-caccioppoli lemmasını kuazi doğrusal denklemler için kullanır: o zaman pürüzsüz çözümler için $\nabla u$ üzerinde bir sınır yeter. Bölüm 12, tek bir denklem olmasının esas olduğunu gösterir.

N17 en küçük yapan fonksiyonlarla sürer. N22 aynı kestirimleri, Nash'in yaptığı gibi, ısı denklemi için inceler.

## Başka kitaplar

[@gilbargtrudinger2001, Bölüm 8] sınırları, zayıf Harnack eşitsizliğini ve sınırdaki kestirimi, bütün düşük mertebeli terimlerle içerir. [@hanlin2011, Bölüm 4] iki ispatı yan yana içerir. [@giaquinta1983] en küçük yapan fonksiyonları ve sistemleri ele alır. [@evans2010, Kısım 8.3] @thm:edg-smooth teoreminin ilk adımını, en küçük yapan bir fonksiyonun ikinci türevlerini içerir.

Mathlib teoremi içermez [@mathlib2026]. Armstrong ve Kempe'nin 7 Nisan 2026 tarihli bir ön baskısı, $n \ge 3$ için yerel sınırın, iki Harnack eşitsizliğinin ve bölgenin içindeki Hölder kestiriminin Lean'de bir ispatını anlatır [@armstrongkempe2026]. Yazım sırasında hakem değerlendirmesinden geçmemiştir ve kod Mathlib'in bir parçası değildir. @exr:edg-lean-sequence yalnızca diziler üzerine olan lemmayı ister.
