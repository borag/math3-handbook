---
title: Cohen teoremi
source: content/F9-forcing/06-independence-of-ch/04-cnch-theorem.md
source_hash: "fc386955"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bütün parçalar elimizde. $\operatorname{Fn}(\omega_2^M \times \omega, 2)$ kısmi sıralı kümesi, $\omega_2^M$ genişlemenin ikinci sayılamaz kardinali ise, $\aleph_2$ tane farklı gerçek sayı verir. Gerçekten de öyledir, çünkü bu kısmi sıralı küme $M$'de ccc'yi sağlar.

## CH genişlemede yanlıştır

::: theorem thm:cnch-not-ch (Cohen: CH bir genişlemede yanlıştır)
$M$, ZFC'nin sayılabilir geçişken bir modeli olsun. $\kappa$, $M$'nin sonsuz bir kardinali olsun, $\mathbb{P} = \operatorname{Fn}(\kappa \times \omega, 2)$ olsun ve $G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerik olsun. O zaman:

1. $M[G]$, ZFC'nin $M$ ile aynı kardinallere ve kofinalitelere sahip sayılabilir geçişken bir modelidir;
2. $2^{\aleph_0} \ge \kappa$ önermesi $M[G]$'de doğrudur.

Özel olarak, $\kappa = \omega_2^M$ için $2^{\aleph_0} \ge \aleph_2$ önermesi $M[G]$'de doğrudur ve CH, $M[G]$'de yanlıştır.
:::

::: proof
*Madde 1.* @thm:fnam-zfc gereğince $M[G]$, ZFC'nin sayılabilir geçişken bir modelidir. $\{0, 1\}$ kümesi sayılabilirdir, bu yüzden @prop:cnch-ccc gereğince $\mathbb{P}$, $M$'de ccc'yi sağlar. Şimdi @thm:cnch-ccc-cardinals teoremini kullanın.

*Madde 2.* @lem:cnch-rows gereğince $M[G]$'de $\kappa$'dan $2^\omega$'ya birebir bir dönüşüm vardır. Madde 1 gereğince $\kappa$, $M[G]$'de bir kardinaldir. Bu yüzden orada $2^{\aleph_0} \ge \kappa$ olur.

$\kappa = \omega_2^M$ olsun. O zaman madde 1 gereğince $\kappa = \omega_2^{M[G]}$ olur. Bu yüzden $2^{\aleph_0} \ge \aleph_2 > \aleph_1$ önermesi $M[G]$'de doğrudur.
:::

Kimin ne yaptığına bakın. $M$'deki kişi kısmi sıralı kümeyi kurar ve ccc'yi ispatlar. $G$ filtresi dışarıdan gelir ve $M$ sayılabilir olduğu için vardır. Sonuç $M[G]$ hakkındadır. Hiçbir adım CH'nin $M$'de doğru olup olmadığına karar vermez ve adımların hiçbiri $\mathbf{V}$'de CH hakkında bir şey söylemez.

$M[G]$'nin sürekliliğinin *ne kadar büyük* olduğunu henüz bilmiyoruz. En az $\aleph_2$'dir. Kısım 6.5 kesin değeri bulur.

## CH'nin bağımsızlığı

Bir $M[G]$ modeli elimizdeki bir kümedir. Cohen'in teoremi ise ispatlar hakkındadır ve Kısım 5.8 birinden öbürüne götürür.

::: theorem thm:cnch-independence (Gödel ve Cohen: CH bağımsızdır)
1. ZFC tutarlıysa, $\neg$CH ile birlikte ZFC tutarlıdır.
2. ZF tutarlıysa, ZFC ne CH'yi ne de $\neg$CH'yi ispatlar.
:::

::: proof
*Madde 1.* @thm:fnam-consistency teoremini $\psi = \neg$CH cümlesiyle kullanırız. @thm:cnch-not-ch için verilen ispat sonlu bir metindir. Bu ispat $M$'de ZFC'nin sonlu sayıda aksiyomunu kullanır. Bunların bazıları, geçen sonlu sayıda formül için zorlama teoremine hizmet eder. Öbürleri $\omega_1^M$ ve $\omega_2^M$ kardinallerine, Δ-sistemi lemmasına, birleşim sınırına ve $M$'deki yaklaştırmaya hizmet eder. İspat $M[G]$'de de sonlu sayıda aksiyom kullanır ve @thm:fnam-zfc içindeki madde 2 gereğince $M$'de bunları veren sonlu bir aksiyom listesi vardır. $\Lambda_0$, bütün bu aksiyomların sonlu listesi olsun. O zaman ZFC şunu ispatlar: $\Lambda_0$'ın her sayılabilir geçişken modeli $M$ için öyle $\mathbb{P} \in M$ ve $G$ vardır ki $\neg$CH, $M[G]$'de doğrudur. Bu, @thm:fnam-consistency teoreminin varsayımıdır.

*Madde 2.* ZF tutarlı olsun. @thm:gchl-consistency gereğince GCH ile birlikte ZFC tutarlıdır. CH, GCH'nin bir parçasıdır, bu yüzden ZFC $\neg$CH'yi ispatlamaz. Ayrıca ZFC tutarlıdır ve madde 1 gereğince $\neg$CH ile birlikte ZFC tutarlıdır. Bu yüzden ZFC, CH'yi ispatlamaz.
:::

Cildin kilometre taşı budur: **süreklilik hipotezinin bağımsızlığı** (independence of the continuum hypothesis). Varsayım atılamaz. ZF tutarsızsa her cümleyi ispatlar, CH'yi ve $\neg$CH'yi de ispatlar.

@fig:cnch-milestone hikâyenin üç modelini gösteriyor. $\mathbf{L}$'de süreklilik $\aleph_1$'dir, çünkü $\mathbf{L}$'nin her gerçek sayısı sayılabilir bir aşamada ortaya çıkar. $M$'den yukarıya, $M[G]$'ye çıkarız ve $M$'de olmayan gerçek sayılar ekleriz.

::: figure fig:cnch-milestone {fig=f9-cnch-milestone width=0.95}
Aynı ordinallere sahip üç geçişken model: $M$ içinde okunan $\mathbf{L}$, $M$ modeli ve onun $\operatorname{Fn}(\omega_2^M \times \omega, 2)$ ile elde edilen $M[G]$ genişlemesi. CH en küçüğünde doğru, en büyüğünde yanlıştır. $M$'de doğru da yanlış da olabilir. İki ok, Bölüm 3'ün ve bu bölümün inşalarıdır.
:::

## İspatın gerektirdikleri

Cildin başından teoreme kadar zincirin tamamı şöyledir. Bir bölümün neden orada olduğunu görmek istiyorsanız listeyi sondan okuyun.

1. Sonlu bir aksiyom listesinin sayılabilir geçişken bir modeli vardır (Kısım 1.7). Bu yüzden ZFC'nin tamamının bir modeline ihtiyacımız yoktur.
2. $\mathbf{L}$, ZFC'nin ve GCH'nin bir modelidir (Bölüm 2 ve 3). Bu, teoremin bir yarısını verir.
3. Sayılabilir bir modelin jenerik filtreleri vardır (Kısım 4.3).
4. $M[G]$, ZFC'nin bir modelidir ve onda doğru olan her şey bir koşul tarafından zorlanır (Bölüm 5).
5. $\operatorname{Fn}(\omega_2 \times \omega, 2)$ kümesinin antizincirleri, Δ-sistemi lemması gereğince sayılabilirdir (Kısım 6.2).
6. Bu yüzden kardinaller kardinal kalır (Kısım 6.3) ve $\aleph_2$ tane farklı gerçek sayı, $\aleph_2$ tane farklı gerçek sayıdır.

Madde 1, 3 ve 4 genel yöntemdir. Madde 5 ve 6 bu kısmi sıralı kümeye aittir. Başka bir önerme için başka bir kısmi sıralı kümeye ve bu noktada yeni bir çalışmaya ihtiyacımız vardır.

## Bağımsızlığın söylemedikleri

Teoremi yanlış okumak kolaydır, bu yüzden *söylemediklerini* sıralıyoruz.

- CH'nin “ne doğru ne yanlış” olduğunu söylemez. Belirli ispatların var olmadığını söyler. ZFC'nin her modelinde bu önerme ya doğrudur ya yanlıştır.
- CH'ye *yeni* aksiyomlarla karar verilemeyeceğini söylemez. ZFC'ye $\mathbf{V} = \mathbf{L}$ eklerseniz CH bir teorem olur. Başka aksiyomlar onu çürütür ve Kısım 9.8 bunlardan ikisinin adını verir.
- ZFC'nin tutarlı olduğunu söylemez. Bu bir varsayımdır.
- Matematiğin her çözülmemiş probleminin bu yolla bağımsız olabileceğini söylemez. Bütün niceleyicileri doğal sayılar üzerinde gezen bir önermenin doğruluk değeri $M$'de ve $M[G]$'de aynıdır. Bu yüzden bizim türümüzden hiçbir zorlama argümanı Goldbach sanısının bağımsız olduğunu gösteremez.

::: pitfall
“CH bağımsızdır” iki yarısı olan bir önermedir ve bu yarıların iki farklı ispatı vardır. $M[G]$ modeli, “ZFC $\neg$CH'yi ispatlamaz” yarısı için hiçbir şey vermez. Buna karşılık Bölüm 2'nin yöntemi de öbür yarıyı veremez. Orada model olan bir sınıf tanımladık. $\mathbf{V} = \mathbf{L}$ ise, bütün ordinalleri içeren ve ZFC'nin bir modeli olan geçişken sınıf yalnız $\mathbf{L}$'dir ve CH onda doğrudur.
:::

::: check chk:cnch-theorem
1. @thm:cnch-not-ch içinde $M$, $2^{\aleph_0} = \aleph_7$ eşitliğinin doğru olduğu bir model olsun. Teorem, $\kappa = \omega_2^M$ için $M[G]$ hakkında ne söyler?
2. @thm:cnch-independence içindeki madde 1 bu cildin hangi kısımlarını gerektirir, hangilerini gerektirmez?
3. Bir öğrenci şöyle diyor: “$M[G]$'nin yalnızca sayılabilir sayıda gerçek sayısı var, bu yüzden $2^{\aleph_0} \ge \aleph_2$ onda doğru olamaz.” İki cümleyle cevap verin.
4. “ZFC CH'yi ispatlar ya da ZFC $\neg$CH'yi ispatlar” cümlesi, “ZFC (CH ya da $\neg$CH) önermesini ispatlar” cümlesiyle aynı mıdır? İkisinden hangisi doğrudur?
:::
