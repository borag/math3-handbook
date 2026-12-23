---
title: "Geriye kalanlar"
source: content/D4-probabilistic-method/12-thresholds/07-kkc-open.md
source_hash: "1588f415"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Park-Pham teoremi Kahn ve Kalai sanısını sonuca bağlar, ama bazı soruları açık bırakır. Bu kısım bunlardan bazılarını ve bölümün ispatlamadığı sonuçları anar.

## Sabitin değeri

@thm:kkc-park-pham sanıyı $K = 46.2$ ile verir ve ispat bu sabiti küçültmek için hiçbir çaba göstermez. $2 \times 2$ ızgara bir alt sınır verir. Orada $\ell = 2$'dir ve @sec:kkc-expectation kısmındaki tablo gereğince $p_c/q > 1.297$'dir; sanı ise $p_c/q \le K \ln 2$ olmasını gerektirir. Demek ki $K > 1.87$'dir.

Büyük $\ell$ için @prop:kkc-log-gap logaritmanın kaldırılamayacağını gösterir. $n \times n$ ızgaranın satırları için şunu verir:
$$ \frac{p_c(\mathcal{F}_n)}{q(\mathcal{F}_n) \ln \ell(\mathcal{F}_n)} > \frac{n L}{(n + L) \ln n} , \qquad L = \ln \frac{n}{\ln 2} , $$
ve sağ taraf $n \to \infty$ iken $1$'e yakınsar. Demek ki $g(\ell)/\ln \ell \to 0$ olan bir $g$ fonksiyonuyla $p_c \le K q \, g(\ell)$ biçiminde hiçbir sınır geçerli değildir. Bütün $\ell$ için ya da büyük $\ell$ için $K$'nin en iyi değeri, bu bölümün kaynaklarında belirlenmiş değildir.

## Talagrand'ın soruları

Talagrand, $X_p$ rastgele alt kümelerini *seçici süreçler* yoluyla inceledi [@talagrand2006]. Bir seçici süreç, bir sınıftaki her ağırlık fonksiyonu için $X_p$'nin noktalarının toplam ağırlığını alır ve bu toplamların en büyüğünü sorar. Talagrand bunlar hakkında örtülerin diliyle birkaç sanı ifade etti [@talagrand2010]. Her sanı, bir aile zayıf bir anlamda küçükse bir örtünün bunu açık bir biçimde gösterdiğini söyler. @sec:kkc-conjecture kısmının kesirli beklenen değer eşiği bu çalışmadan geldi.

Park ve Pham, seçici süreçler üzerine olan bu sanılardan birini, @sec:kkc-park-pham kısmının parçalarına yakın bir yöntemle ispatladı [@parkpham2024b]. Talagrand'ın sanılarından bir başkası, $q_f(\mathcal{F}) \le K' q(\mathcal{F})$ eşitsizliğini aşikâr olmayan her $\mathcal{F}$ yukarı kümesi için sağlayan bir $K'$ sabiti bulunduğunu söyler. OpenAI'ın 23 Eylül 2026 tarihli bir ön baskısı, Lean'de biçimsel bir ispatla birlikte, bir ispat verdiğini öne sürüyor [@openai2026]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz. Sanı doğruysa teoremin iki biçimi sabitler farkıyla aynıdır.

## Keskin eşikler

Bu bölümün eşikleri $p_c$'nin yerini sabit bir çarpan ya da bir $\ln \ell$ çarpanı farkıyla belirler. $\mu_p(\mathcal{F})$'nin $\varepsilon$'dan $1 - \varepsilon$'a çıktığı pencerenin genişliği hakkında hiçbir şey söylemezler. Bu pencere $p_c$'ye kıyasla küçük olduğunda eşik *keskindir*. $G(n, p)$ içinde Hamilton döngülerinin keskin bir eşiği vardır. Bir üçgen içerme özelliğinin yoktur.

Friedgut bunun için bir ölçüt verdi [@friedgut1999]. Kabaca söylersek, monoton bir çizge özelliğinin, yerel bir özelliğe, örneğin sabit ve küçük birkaç alt çizgeden birini içerme özelliğine yakın olmadıkça, keskin bir eşiği vardır. Teoremi, $\{0, 1\}^X$ küpü üzerinde etkileri ve Fourier analizini kullanır. Bu bölümün yöntemlerinden çıkmaz.

## Bölümün ele almadıkları

Bölüm @prop:kkc-jkv, @prop:kkc-montgomery ve @thm:kkc-alwz sonuçlarını ispatsız ifade etti; daha sonraki ayçiçeği sınırlarını ve seçici süreçler üzerine teoremi ise yalnızca andı.

D7 Ekstremal Kombinatorik cildi, ayçiçeklerinin ve yasak örüntülü küme sistemlerinin incelenmesini sürdürür. D18 Rastgele Çizgeler cildi, $G(n, p)$'nin eşiklerini, Hamilton döngülerinin keskin eşiği ve faz geçişiyle birlikte, ayrıntılı olarak ele alır.
