---
title: "Notlar"
source: content/S22-statistics/06-correlation/notes.md
source_hash: "1b266607"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Korelasyon fikri, kalıtımın incelenmesinden doğdu. 1875 civarında Francis Galton, yedi farklı büyüklükteki tohumdan tatlı bezelye yetiştirdi. Büyük tohumlardan gelen yeni tohumların büyük olduğunu, ama ortalamada ana tohumlarından daha az büyük olduğunu buldu: büyüklükleri ortalamaya doğru geri dönüyordu [@oconnor2003ga]. Daha sonra yetişkin çocukların boylarını anne babalarının boylarına karşı çizdi ve ortalamaya doğru aynı çekimi buldu [@galton1886]. Bölüm 7 bu etkiye geri döner.

1888'de Galton, aynı bedenin iki parçasının uzunluklarının, örneğin ön kolun ve boyun, birbiriyle nasıl ilişkili olduğunu sordu [@galton1888]. Her uzunluğu ortancasından başlayarak, kendi yayılımının birimiyle ölçtü. Bu, bizim z puanlarımıza çok benzer. Sonra bu birimlerde eğilim doğrusunun eğimini buldu ve ona “index of co-relation” (ortak ilişki göstergesi) adını verdi. Bu, iki ölçüm arasındaki ilişkinin gücünün ilk ölçüsüdür [@stigler1986; @oconnor2003ga].

Karl Pearson, Galton'ın 1889 tarihli Natural Inheritance kitabını okudu ve çalışmayı daha ileri götürdü [@oconnor2003pe]. 1896 tarihli bir makalede, normal bir yasaya uyan iki ölçüm için korelasyonun en iyi değerini buldu [@pearson1896; @stigler1986]. Bu değer, sapmaların çarpımlarının ortalamasının standart sapmaların çarpımına bölünmesidir. Bu, @prop:crr-formula ile verilen formüldür ve $r$ hâlâ sık sık Pearson korelasyon katsayısı diye anılır. 1901'de Pearson, Galton ve zoolog Walter Weldon, canlıların istatistiği için Biometrika dergisini kurdular [@oconnor2003pe].

Bu bölümdeki uyarılar daha yenidir. 1950'de William Robinson, nüfus sayımı verileriyle grupların korelasyonlarının kişiler hakkında yanıltabileceğini gösterdi [@robinson1950]. 1973'te Frank Anscombe, bir hesabın yanında bir grafiğin de gerektiğini göstermek için dört veri kümesini yayımladı [@anscombe1973].

## Buradan nereye

Bölüm 7, bir serpilme grafiğinden geçen en iyi doğruyu bulur. Bu doğrunun eğimi $r \frac{\sigma_y}{\sigma_x}$'tir ve $r^2$, doğrunun $y$'nin yayılımının ne kadarını açıkladığını ölçer. P1'de iki rastgele değişkenin korelasyonu, ortalamaların yerine beklenen değerler konularak aynı biçimde tanımlanır ve @thm:crr-range teoreminin ispatı Cauchy-Schwarz eşitsizliğine dönüşür. Doğrusal cebirde $r$, vektör olarak görülen iki sapma listesi arasındaki açının kosinüsüdür.

## Başka kitaplar

Freedman, Pisani ve Purves [@freedman2007] korelasyona iki bölüm ayırır. Bu bölümlerde babaların ve oğulların boyları gibi gerçek verilerle çok sayıda serpilme grafiği ve ekolojik korelasyonların özenli bir tartışması bulunur. Diez, Çetinkaya-Rundel ve Barr [@diez2019] korelasyonu Bölüm 8'de, gerçek verilerle ve yazılımla yapılan alıştırmalarla ele alır. Stigler [@stigler1986] Galton ile Pearson'ın hikâyesini ayrıntılı biçimde anlatır.
