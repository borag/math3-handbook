---
title: "Bağlantı: tomografi"
source: content/N24-integral-equations/04-abel-radon/10-abeq-link-c6.md
source_hash: "b3fb9f19"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bölümü C6'daki resimlere bağlar. Sonraki hiçbir şey buna bağlı değildir.

## Filtrelenmiş geri izdüşüm {#sec:abeq-link-back-projection link=C6}

C6, Kısım 8.8'de aynı dönüşüm, @def:imgp-radon, bizim $p$'mizin yerinde $s$ ile vardır. $\varphi$ açısı ve Fourier dönüşümü aynıdır. Oradaki @thm:imgp-fourier-slice, @eq:abeq-slice eşitliğidir ve $|\sigma|$'lı @eq:imgp-polar formülü @eq:abeq-stability eşitliğine giden adımdır.

C6, $Rf$'den $f$'yi [[filtered-back-projection|filtrelenmiş geri izdüşümle]] hesaplar (@thm:imgp-filtered-back-projection): $\hat g(\varphi, \sigma)$'yı $|\sigma|$ ile çarpın, geri dönüştürün ve $x$'ten geçen bütün doğrular üzerinden integral alın. @eq:abeq-radon Radon formülü iki adımı öteki sırayla yapar. Önce $x$'ten her uzaklıktaki doğrular üzerinden ortalamayı alır, sonra $-\frac{1}{\pi q} \frac{d}{dq}$ ile filtreler. Bir $x$ noktası için ikinci sıra $q$ üzerinden bir toplam gerektirir. Bütün bir resim için birinci sıra daha hızlıdır, çünkü filtre her açıda yalnızca bir kez etki eder.

$|\sigma|$ çarpanı, @thm:abeq-stability teoreminin $|\sigma|^{1/2}$ çarpanıyla çelişmez. $x$'ten geçen doğrular üzerinden integralin kendisi pürüzsüzleştirir ve öteki yarıyı geri verir.

## Kaç doğru? {#sec:abeq-link-sampling link=C6}

$|x| > b$ için $f$ 0 olsun ve $|\xi| > N$ için $\hat f$ küçük olsun. Her açıda, frekansları $N$'ye kadar olan bir fonksiyon $d \le \frac{1}{2N}$ aralıklı örnekler gerektirir. @eq:abeq-slice gereğince $\varphi_k = \frac{\pi k}{M}$ açıları $\hat f$'yi 0'dan geçen $M$ doğru üzerinde verir. $|\xi| = N$ çemberi üzerinde iki komşu arasındaki uzaklık yaklaşık $\frac{\pi N}{M}$'dir. $f$, çapı $2b$ olan bir dairenin dışında 0 olduğundan $\hat f$'nin örnekleri arasındaki uzaklık en çok $\frac{1}{2b}$ olmalıdır. Bu, şu kuralı verir:
$$ M \ge 2\pi b N . $$ {#eq:abeq-angles}
C6'daki resim için $b = 1$ ve $d = \frac{1}{64}$'tür, dolayısıyla $N = 32$ ve $2\pi b N \approx 201$'dir. C6 180 açı alır; bu biraz daha azdır. Kural bir teorem değil, büyüklük için bir yol göstericidir.

## Eksik bir açı dilimi {#sec:abeq-link-missing-sector link=C6}

Tarayıcının $|\varphi| < \delta$ olan açılara ulaşamadığını varsayın. O zaman @eq:abeq-slice gereğince $\hat f$'yi, birinci eksenin çevresindeki bir çift dilimde bilmeyiz. $f$'nin kompakt desteği varsa $\hat f$, iki karmaşık değişkenli bir tam fonksiyondur ve dilimin dışındaki değerleri onu yine belirler. Demek ki yalnızca bir $f$ vardır.

Ama çözüm kararlı değildir. @ex:abeq-wave içindeki dalgayı $N = 16$ ve $\delta = 10^\circ$ ile alın. @eq:abeq-wave gereğince bilinen bütün doğru integrallerinin büyüklüğü en çok $e^{-\pi N^2 \sin^2 \delta} \approx 3 \cdot 10^{-11}$'dir, dalganın yüksekliği ise 1'dir. Hiçbir ölçü aleti bunu görmez. Böyle bir veriden elde edilen bir resimde, normali eksik dilimde olan kenarlar bulanıktır. Planlanan Ters Problemler cildi böyle soruları genel olarak ele alır: neyin kararlı bir biçimde bulunabileceğini ve bir yöntemin verinin dışından ne eklediğini.
