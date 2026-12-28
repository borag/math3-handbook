---
title: "Bir itfaiye istasyonunun üçte ikisi"
source: content/C7-combinatorial-optimization/10-lp-rounding/01-lpro-opening.md
source_hash: "2473d54e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yerdeki istasyon bazı mahallelere yakındır ve @fig:lpro-opening içinde önemli olan her şey bu tablodadır.

| Yer | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Mahalleler | a, b, c | a, d | b, d | c, d | e, f | f, g | e, g |

Okumayı sürdürmeden önce az istasyonlu bir plan bulun. 1, 2, 5 ve 6 numaralı yerler böyle bir plandır. Üç istasyon yeter mi?

## İstasyon parçaları

Her $i$ numaralı yere bir $x_i$ sayısı verin; istasyon varsa $x_i = 1$, yoksa $x_i = 0$ olsun. a mahallesi $x_1 + x_2 \ge 1$'i, d mahallesi $x_2 + x_3 + x_4 \ge 1$'i gerektirir ve bu böyle sürer. En küçük toplamı istiyoruz. Şimdi bütün gerçek $x_i \ge 0$ sayılarına izin verin. Bu, şu doğrusal programdır:
$$ \min \sum_{i=1}^{7} x_i \quad \text{kısıtlar:} \quad \sum_{i \text{ yakın: } p} x_i \ge 1 \ \text{ her mahalle için: } p, \qquad x \ge 0 . $$ {#eq:lpro-stations}
Her gerçek plan olurlu bir vektördür ve istasyon sayısı bu vektörün değeridir. Demek ki @eq:lpro-stations problemimizin bir gevşetmesidir (@def:gopt-relaxation) ve $L$ değeri en çok en küçük istasyon sayısıdır. Program şunu döndürür:
$$ x = \bigl( \tfrac23, \tfrac13, \tfrac13, \tfrac13, \tfrac12, \tfrac12, \tfrac12 \bigr), \qquad L = \tfrac53 + \tfrac32 = \tfrac{19}{6} . $$
İki mahalleyi kontrol edin. a için $\frac23 + \frac13 = 1$, d için $\frac13 + \frac13 + \frac13 = 1$'dir. Gerçek bir plandaki istasyon sayısı bir tam sayıdır ve en az $\frac{19}{6} > 3$'tür. Demek ki üç istasyon yetmez ve dört istasyonlu planımız bir en iyi plandır.

## Programsız bir ispat

$\frac{19}{6}$'nın minimum olduğu konusunda bilgisayara güvenmek zorunda mıyız? Hayır. Her mahalle, kendisine yakın bir istasyon için bir miktar para teklif etsin. a, b, c mahallelerinin her biri $\frac13$, d mahallesi $\frac23$, e, f, g'nin her biri $\frac12$ teklif eder. 1 numaralı yerin yakınındaki mahalleler $\frac13 + \frac13 + \frac13 = 1$, 2 numaralı yerin yakınındakiler $\frac13 + \frac23 = 1$ teklif eder. Aynı biçimde her yerin aldığı tekliflerin toplamı tam olarak 1'dir. Gerçek bir planda her mahalle bir istasyona yakındır. Teklifleri bütün istasyonlar üzerinden toplarsak her teklif en az bir kez sayılır. Demek ki
$$ \text{istasyon sayısı} \ \ge \ \tfrac13 + \tfrac13 + \tfrac13 + \tfrac23 + \tfrac12 + \tfrac12 + \tfrac12 = \tfrac{19}{6} . $$
Teklifler, dual programın olurlu bir $y$ çözümüdür: hiçbir yer 1'den fazlasını almayacak biçimde $y_p$'lerin toplamını maksimize edin. @prop:pldy-duality gereğince her olurlu $y$ bir alt sınır verir ve en iyi $y$, $L$ değerini verir. *En iyi dual çözüme ihtiyacımız yoktur.* Olurlu olan her çözüm bir şey ispatlar.

## Parçalardan bir plana

$x$'ten gerçek bir planı nasıl elde ederiz? İlk düşünce alışılmış yuvarlamadır: $x_i \ge \frac12$ ise bir istasyon kurun. Bu 1, 5, 6 ve 7 numaralı yerleri verir ve o zaman d mahallesinin yakınında istasyon yoktur. Onun üç yerinin her birinde yalnızca $\frac13$ vardır.

Eşiği nereye koyacağımızı terimlerin sayısı söyler. Her mahalle en çok üç yere yakındır. Üç sayının toplamı en az 1'dir, dolayısıyla biri en az $\frac13$'tür. $x_i \ge \frac13$ olan her yere bir istasyon kurarsak her mahalle bir istasyon alır. Her istasyonun bedelini de kendi parçası öder: $1 \le 3 x_i$. Demek ki bu planda en çok $3L$ istasyon vardır. Burada yedi yerin hepsine kurar ve $3L = 9.5$'tir.

Dördü yeterken yedi istasyon kötü bir plandır. Ama neyi ispatladığımıza bakın. Gerekçe, hiçbir mahallenin üçten çok yeri olmaması dışında, bu kasabanın hiçbir özelliğini kullanmadı. Böyle her kasaba için, binlerce mahallesi olsa da, planın istasyon sayısı en iyisininkinin en çok üç katıdır.

## Kalıp

Bu bölümün bütün ispatları üç sayıyı karşılaştırır. $L$ programın değeri, $\operatorname{opt}$ bir en iyi çözümün maliyeti, $F$ de algoritmamızın döndürdüğü çözüm olsun. $c(F) \le \rho L$ olduğunu gösterebilirsek
$$ L \le \operatorname{opt} \le c(F) \le \rho L \le \rho \cdot \operatorname{opt} . $$ {#eq:lpro-pattern}
Demek ki @def:gopt-ratio anlamında algoritmanın oranı $\rho$'dur. $c(F) \le \rho L$ eşitsizliği bu orandan fazlasını söyler. Maliyeti, hesaplayabildiğimiz bir sayıyla sınırlar. Tek bir çalışmada $c(F)/L$ oranı sık sık $\rho$'dan çok daha küçüktür ve o zaman bu çalışmanın iyi gittiğini biliriz. $L$'nin yerine, değeri $D \le L$ olan bir dual çözüm de aynı işi görür.

Kalıbın bir sınırı da vardır. $\operatorname{opt} \le c(F)$'dir, dolayısıyla bir örneğin $\operatorname{opt} / L$ oranı, bu yolla ispatlayabileceğimiz her $\rho$ için bir alt sınırdır. Kasabamız için $4 : \frac{19}{6} = \frac{24}{19} \approx 1.26$'dır. Bir problemin $\operatorname{opt}/L$'si 2'ye yakın olan örnekleri varsa $L$ ile karşılaştıran hiçbir ispat 2'nin altında bir oran vermez. Başka bir program ya da başka bir düşünce gerekir.

Maksimum arayan bir problem için bütün işaretler tersine döner. Orada $L$ bir üst sınırdır ve bir $\rho \le 1$ sayısıyla $c(F) \ge \rho L$ isteriz.

Bölümün geri kalanı, $F$'yi bulma yollarının bir listesidir. Yukarı yuvarlarız (Kısım 10.2), açgözlü seçer ve $y$'yi sonradan buluruz (Kısım 10.3), $x$'i olasılıklar olarak kullanırız (Kısım 10.4). Sonra $y$'yi büyütür ve bedeli ödenen şeyi satın alırız (Kısım 10.5-10.7). En sonda programın bir köşesinin biçimini kullanırız (Kısım 10.8).

::: check chk:lpro-opening
1. $x$ için b ve g mahallelerini, teklifler için 4 ve 7 numaralı yerleri doğrulayın.
2. Programda a, b, c, d dört mahallesi birlikte bir istasyonun $\frac53$'ünü gerektirir. Kaç gerçek istasyon gerektirirler? Öbür üçü programda ve gerçekte ne gerektirir?
3. 1 numaralı yer kapanıyor. a, b, c mahalleleri şimdi neyi zorunlu kılar ve yeni programın değeri nedir?
4. Bir planın maliyeti 12'dir ve olurlu bir dual çözümün değeri 10'dur. Bir en iyi planın maliyeti hakkında ne bilirsiniz?
:::
