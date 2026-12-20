---
title: Sembolik dinamik
source: content/N10-dynamical-systems/08-symbolic-dynamics/index.md
source_hash: "e8580b90"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lojistik dönüşümü $f(x) = 4.5\, x (1 - x)$ alın. Tepe noktası $1.125$ yüksekliğindedir ve birim karenin üstünde kalır. Bu yüzden $[0, 1]$ aralığının ortasındaki noktalar bir adım sonra aralığı terk eder ve bir daha geri dönmez. Hangi noktalar sonsuza kadar $[0, 1]$ içinde kalır? @fig:symb-opening içindeki resim bir, iki ve üç adım boyunca kalan noktaları gösterir. Bunlar $2$, $4$ ve $8$ aralık oluşturur ve üstteki satırın her aralığı alttaki satırda ikiye ayrılır. Her aralığa $0$ ve $1$ ile yazılmış bir kelimeyle ad verin. $k$-inci harf, yörüngenin $k$-inci noktasının ilk satırın soldaki aralığında mı yoksa sağdaki aralığında mı olduğunu söyler. Sonsuza kadar kalan noktalar bir Cantor kümesi oluşturur ve her biri $0$ ve $1$'lerden oluşan sonsuz bir dizi ile adlandırılır.

::: figure fig:symb-opening {fig=n10-symb-opening panels=1 width=0.8}
$f(x) = 4.5\, x (1 - x)$ lojistik dönüşümü ve yörüngeleri bir, iki ve üç adım boyunca $[0, 1]$ içinde kalan noktalar. İlk satırda $I_0 = [0, \frac13]$ ve $I_1 = [\frac23, 1]$ aralıkları vardır. Üçüncü satırda sekiz aralık vardır ve her biri güzergâhının ilk üç sembolüyle etiketlenmiştir. $000, 001, 011, 010, 110, 111, 101, 100$ sırası ikili sayıların sırası değildir, çünkü $f$, $I_1$ üzerinde yönelimi tersine çevirir.
:::

Bir noktanın adı, dönüşümü diziler üzerinde bir kurala çevirir: $f(x)$ noktasının adı, $x$ noktasının adından ilk harfin silinmesiyle elde edilir. Kaydırma denen bu kural, bölümün konusudur. Periyodik noktaları sayılabilir ve yörüngeleri yazılabilir. Yukarıdaki lojistik dönüşümü, Bölüm 1'deki ikiye katlama ve çadır dönüşümlerini ve Bölüm 4'teki kedi dönüşümünü betimler. Dizileri izin verilen harf çiftlerinden oluşan bir listeyle kısıtlamak, $0$ ve $1$'lerden oluşan bir matrisle ve onun çizgesiyle betimlenen bir sonlu tipte alt kaydırma verir. Periyodik noktaları, matrisin kuvvetlerinin izleriyle sayılır. Kelimelerinin sayısı Perron kökünün kuvvetleri gibi büyür (A2, @thm:man-perron-frobenius) ve zeta fonksiyonu bir determinantın tersidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- diziler metrik uzayıyla, onun silindir kümeleriyle ve Cantor kümesiyle arasındaki homeomorfizmayla çalışmak;
- kaydırmanın sürekli olduğunu ispatlamak, periyodik noktalarını saymak ve yoğun bir yörünge yazmak;
- bir sonlu tipte alt kaydırmayı bir matris ve bir çizge ile betimlemek, kelimelerini ve periyodik noktalarını matrisin kuvvetleriyle saymak;
- kelimelerin büyüme hızını Perron kökünden bulmak, geçişlilik ve karıştırıcılık hakkında matristen karar vermek;
- $\mu > 4$ için lojistik dönüşümü güzergâhlarla kodlamak ve $\mu > 2 + \sqrt5$ olduğunda kodlamanın bir eşleniklik olduğunu ispatlamak;
- parçalı monoton dönüşümlerin Markov bölüntülerini ve bir alt kaydırmadan gelen yarı eşlenikliği kurmak;
- bir sonlu tipte alt kaydırmanın zeta fonksiyonunu $1/\det(I - tA)$ olarak hesaplamak.

## Ön koşullar

Bölüm 1'den periyodik noktalar ve sayıları (@def:orb-periodic-point, @lem:orb-prime-period, @eq:orb-divisor-sum), ikiye katlama dönüşümü ve çadır dönüşümü (@eq:orb-doubling-binary, @prop:orb-doubling-periodic, @prop:orb-tent-logistic) ve eşleniklik (@def:orb-conjugacy) gerekir. N3'ten Cantor kümesi (@def:cpt-cantor-set, @prop:cpt-cantor-digits, @thm:cpt-cantor-set) ve kompakt uzayların sayılabilir çarpımları (@thm:cpt-countable-product) gerekir. G1'den Cantor küpü (@def:tych-cantor-cube, @thm:tych-cantor-cube), A2'den Perron ve Frobenius teoremi (@def:man-irreducible, @def:man-primitive, @thm:man-perron-frobenius) gerekir.
