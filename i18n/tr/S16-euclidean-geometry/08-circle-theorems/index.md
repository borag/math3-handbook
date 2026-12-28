---
title: "Çemberler: kirişler, teğetler ve çevre açı"
source: content/S16-euclidean-geometry/08-circle-theorems/index.md
source_hash: "14e57466"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çember çizin ve üzerinde $A$ ile $B$ noktalarını işaretleyin. Çember üzerinde, $AB$ doğrusunun yukarısında bir $C$ noktası seçin ve $\angle ACB$ açısını ölçün. Sonra $C$'yi doğrunun yukarısında başka bir yere taşıyın ve yeniden ölçün. @fig:cir-opening üç denemeyi gösteriyor: her seferinde açı $50^\circ$'dir. Şimdi noktayı doğrunun aşağısına, $D$'ye koyun. $\angle ADB$ açısı $130^\circ$'dir ve $D$ doğrunun aşağısında yer değiştirince bu açı da değişmez. $50 + 130 = 180$ olduğuna dikkat edin.

::: figure fig:cir-opening {fig=s16-cir-opening width=0.6}
Çemberin $AB$ kirişinin yukarısındaki üç noktası $C_1$, $C_2$, $C_3$ kirişi aynı açıyla, $50^\circ$ ile görür. Kirişin aşağısındaki $D$ noktası onu $130^\circ$ ile görür.
:::

Açı neden aynı kalıyor ve iki değer neden toplamda $180^\circ$ ediyor? Cevap, @sec:cir-inscribed içindeki çevre açı teoremidir: köşesi çember üzerinde olan bir açı, aynı yayı gören merkez açının yarısıdır. Bunu ispatlamadan önce kirişler ve teğetler hakkındaki temel bilgilere ihtiyacımız var. İspattan sonra teoremi, köşeleri bir çember üzerinde olan dörtgenler için kullanırız. Benzer üçgenlerle birlikte de kesişen kirişler ve kesenler için kullanırız.

S7 bir çemberin parçalarını adlandırdı, çemberin uzunluğunu ve dairenin alanını hesapladı. Bu bölüm çemberler hakkındaki bilgileri Bölüm 1, 2 ve 3'teki aksiyomlardan ve onlara dayanan teoremlerden ispatlar. Yeni bir aksiyoma gerek yoktur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. merkezden bir kirişe indirilen dikmenin kirişi ortaladığını ispatlamak ve bir çemberin merkezini üç noktasından bulmak;
2. bir teğetin değme noktasındaki yarıçapa dik olduğunu ve çemberin dışındaki bir noktadan çizilen iki teğetin eşit olduğunu ispatlamak;
3. çevre açı teoremini bütün durumlarında ispatlamak ve açıları bulmak için kullanmak;
4. çapı gören çevre açının dik açı olduğunu ve bunun karşıtını ispatlamak;
5. kirişler dörtgeninin karşılıklı açılarının toplamının $180^\circ$ olduğunu ve karşıtını ispatlamak;
6. kesişen kirişlerin, kesenlerin ve bir teğetin parçalarının çarpımlarıyla uzunluk bulmak.

## Başlamadan önce

Bölüm 1'den cetvelin, doğrunun iki tarafının ve açıölçerin aksiyomlarına ve bir doğrudan çıkan ışının tek bir tarafta kaldığı bilgisine (@lem:prf-ray-one-side) ihtiyacınız var. Bölüm 2'den KAK eşlik kuralına ve ikizkenar üçgenin taban açılarına (@thm:cgr-base-angles) ihtiyacınız var. Bölüm 3'ten dış açı eşitsizliğine (@thm:pll-exterior-inequality), iç açılar toplamına (@thm:pll-angle-sum) ve dış açı teoremine (@cor:pll-exterior-angle) ihtiyacınız var. Bölüm 4'ten büyük kenar teoremine (@thm:iso-larger-side), en kısa doğru parçasına (@thm:iso-shortest), DHK kuralına (@thm:iso-rhs) ve orta dikmeye (@thm:iso-perp-bisector) ihtiyacınız var. Bölüm 5'ten dışbükey bir dörtgenin köşegenlerine (@lem:pgm-diagonals) ve bir dikdörtgenin köşegenlerine (@thm:pgm-rectangle-rhombus) ihtiyacınız var. @sec:cir-power, Bölüm 6'nın AA benzerlik kuralını (@thm:smr-aa) kullanır ve bazı örnekler Bölüm 7'nin Pisagor bağıntısını kullanır. S7, Bölüm 8'den merkez, yarıçap, çap ve yarım çember sözcüklerine ihtiyacınız var.

::: note {for=teachers}
Bölüm, Öklid'in *Elemanlar* adlı eserinin III. Kitabını izler [@heath1908, Cilt 2]. Konum bilgileri, Öklid'in onları şekilden aldığı yerlerde ispatlanır. Ana sonuç çevre açı teoremidir (@thm:cir-inscribed). İspatı, merkezin nerede olduğuna göre üç durumdan oluşur ve bir sınıf üçünü de görmelidir. Yalnızca merkezin açının içinde olduğu durumu kapsayan bir ispat eksiktir, nitekim @pit:cir-one-case bunu açıklar. Konuya kısa bir giriş yolu, tahtada büyük bir çember ve bir açıölçerle yapılan açılış deneyidir. Bir kirişin noktaları hakkındaki @lem:cir-inside, konum bilgilerinin çoğunu taşır. Sınıf bunu kabul edip ispatını sonra okuyabilir. Kısım 1 ve 2 iki derse, Kısım 3 iki derse, Kısım 4 bir derse, Kısım 5 bir ya da iki derse sığar. @exr:cir-all-isosceles, Bölüm 2'deki @pit:cgr-all-isosceles içindeki hatalı ispatı tamamlar.
:::
