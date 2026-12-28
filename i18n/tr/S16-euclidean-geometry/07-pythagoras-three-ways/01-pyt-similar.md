---
title: Benzer üçgenlerle ispat
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/01-pyt-similar.md
source_hash: "384c6e78"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün tamamında $ABC$, $C$ köşesinde dik açısı olan bir üçgendir. Dik kenarları $a = BC$ ve $b = CA$, hipotenüsü $c = AB$'dir. Her kenarın harfi, karşısındaki köşenin küçük harfidir.

::: theorem thm:pyt-similar (Pisagor bağıntısı)
$C$ köşesinde dik açısı olan bir $ABC$ üçgeninde
$$ a^2 + b^2 = c^2 . $$ {#eq:pyt-main}
:::

İlk ispat, dik açının köşesinden yüksekliği çizer. Yükseklik üçgeni iki küçük üçgene böler ve ikisi de bütün üçgene benzerdir. Bunu kullanmadan önce yüksekliğin ayağının nerede olduğunu bilmeliyiz.

::: lemma lem:pyt-foot-between (Yüksekliğin ayağı hipotenüs üzerindedir)
$H$, $C$ noktasından $AB$ doğrusuna indirilen dikmenin ayağı olsun. O zaman $H$, $A$ ile $B$ arasındadır, yani $AH + HB = AB$.
:::

::: proof
$A$ ve $B$ köşelerindeki açılar dardır, çünkü toplamları $90^\circ$'dir (@cor:pll-angle-facts). Önce $H \ne A$ olduğunu görelim: $H = A$ olsaydı $ABC$ üçgeninin $A$ ve $C$ köşelerinde dik açıları olurdu ve bunların toplamı zaten $180^\circ$ eder. Aynı biçimde $H \ne B$. Şimdi $A$'nın $H$ ile $B$ arasında olduğunu varsayalım. O zaman $\angle CAH$ ile $\angle CAB$ bir komşu bütünler açı çifti oluşturur, yani $\angle CAH = 180^\circ - \angle CAB$ geniş açıdır. Ama $CAH$ üçgeninin $H$ köşesinde dik açısı vardır ve açılarının toplamı $180^\circ$'den büyük olurdu. Demek ki $A$, $H$ ile $B$ arasında değildir. Aynı biçimde $B$ de $H$ ile $A$ arasında değildir. Öyleyse $H$, $A$ ile $B$ arasındadır (@cor:prf-one-between).
:::

@fig:pyt-similar (a) içinde yükseklik için $h = CH$, hipotenüsün iki parçası için $p = BH$ ve $q = AH$ yazıyoruz. @lem:pyt-foot-between gereğince $p + q = c$.

::: figure fig:pyt-similar {fig=s16-pyt-similar width=0.95}
(a) $CH$ yüksekliği, $ABC$ dik üçgenini $ACH$ ve $CBH$ üçgenlerine böler. Hipotenüsün parçaları $q = AH$ ve $p = BH$'dir. (b) $ACH$ ve $CBH$ üçgenleri ayrı çizilmiştir. Aynı renkteki işaretler eşit açıları gösterir: her küçük üçgende $ABC$'nin iki dar açısı da vardır.
:::

::: proof (of @thm:pyt-similar)
$ACH$ ve $ABC$ üçgenlerinin $H$ ve $C$ köşelerinde dik açıları vardır ve $A$ köşesindeki açıyı paylaşırlar. AA benzerlik kuralına göre (@thm:smr-aa) bu üçgenler, $A \to A$, $H \to C$, $C \to B$ eşlemesiyle benzerdir. Karşılıklı kenarların oranı aynıdır (@def:smr-similar), dolayısıyla
$$ \frac{AH}{AC} = \frac{AC}{AB}, \quad\text{yani}\quad b^2 = q \cdot c . $$
Aynı biçimde $BCH$ ve $BAC$ üçgenlerinin $H$ ve $C$ köşelerinde dik açıları vardır ve $B$ köşesindeki açıyı paylaşırlar. Bu üçgenler $B \to B$, $H \to C$, $C \to A$ eşlemesiyle benzerdir, bu yüzden $BH / BC = BC / BA$, yani $a^2 = p \cdot c$. İki eşitliği toplarız ve $p + q = c$ eşitliğini kullanırız:
$$ a^2 + b^2 = p \cdot c + q \cdot c = (p + q) \cdot c = c \cdot c = c^2 . $$
:::

@ex:smr-altitude örneğinin hazırladığı ispat budur. İspat kısadır, çünkü zor işi Bölüm 6 yaptı: AA benzerlik kuralı, temel orantı teoremine dayanır. İspat, teoremden fazlasını da verir. $a^2 = pc$ ve $b^2 = qc$ eşitliklerini de verir ve iki küçük üçgenden üçüncü bir eşitlik çıkar.

::: theorem thm:pyt-altitude (Hipotenüse inen yükseklik: Öklid teoremi)
$CH$, $ABC$ dik üçgeninin hipotenüse inen yüksekliği olsun ve $h = CH$, $p = BH$, $q = AH$ olsun. O zaman
$$ h^2 = p \cdot q, \qquad a^2 = p \cdot c, \qquad b^2 = q \cdot c . $$
:::

::: proof
Son iki eşitlik @thm:pyt-similar teoreminin ispatında vardır. İlki için $AHC$ ve $CHB$ küçük üçgenlerini karşılaştırın. İkisinin de $H$ köşesinde dik açısı vardır. $AHC$ dik üçgeninde $\angle ACH = 90^\circ - \angle A$ olur (@cor:pll-angle-facts). $ABC$ dik üçgeninde de $\angle B = 90^\circ - \angle A$ olur. Yani $\angle ACH = \angle CBH$ ve AA kuralına göre üçgenler $A \to C$, $H \to H$, $C \to B$ eşlemesiyle benzerdir. O zaman $AH / CH = CH / BH$, yani $h^2 = q \cdot p$.
:::

$h^2 = pq$ eşitliği, $h$'nin $p$ ile $q$'nun geometrik ortalaması olduğunu söyler. Aynı biçimde $a$, $p$ ile $c$'nin; $b$ de $q$ ile $c$'nin geometrik ortalamasıdır. Öklid, verilen iki $p$ ve $q$ uzunluğunun geometrik ortalamasını çizmek için birinci eşitliği *Elemanlar*'ın VI. Kitabında kullanır [@heath1908]. Bu uzunlukları aynı doğru üzerinde arka arkaya koyun ve $H$ noktasındaki dikme üzerinde, $AB$'yi dik açıyla gören $C$ noktasını bulun. Bölüm 8, $C$'nin çapı $AB$ olan çember üzerinde olduğunu gösterir.

::: example ex:pyt-numbers (İki uzunluktan bütün uzunluklar)
Bir dik üçgenin dik kenarları santimetre cinsinden $a = 15$ ve $b = 20$'dir. @thm:pyt-similar teoremine göre $c^2 = 225 + 400 = 625$, yani $c = 25$. @thm:pyt-altitude teoremine göre $p = a^2 / c = 225 / 25 = 9$ ve $q = b^2 / c = 400 / 25 = 16$. O zaman $h^2 = pq = 144$, yani $h = 12$. Alanlarla kontrol edin: dik kenarların çarpımının yarısı $\tfrac12 \cdot 15 \cdot 20 = 150$, hipotenüs çarpı yüksekliğin yarısı $\tfrac12 \cdot 25 \cdot 12 = 150$ eder. Genel olarak $ab = ch$ olur, çünkü ikisi de üçgenin alanının iki katıdır.
:::

::: example ex:pyt-leg (Eksik bir dik kenar)
Bir dik üçgenin hipotenüsü 13 cm, bir dik kenarı 5 cm'dir. Öbür dik kenar $x$ için $5^2 + x^2 = 13^2$ olur, yani $x^2 = 169 - 25 = 144$ ve $x = 12$ cm. Uzunluklar pozitiftir, bu yüzden pozitif kökü alırız.
:::

::: pitfall pit:pyt-which-side (Yanlış kenarın karesi)
$a^2 + b^2 = c^2$ eşitliği, $c$ hipotenüs, yani dik açının karşısındaki kenar olduğunda geçerlidir. @ex:pyt-leg örneğini “kenarlar 5 ve 13, öyleyse üçüncü kenar $\sqrt{5^2 + 13^2} = \sqrt{194}$” diye okuyan bir öğrenci, 13'ü dik kenar olarak kullanmıştır. Teoremi kullanmadan önce dik açıyı bulun ve karşısındaki kenarı adlandırın. Hipotenüs en uzun kenardır (@cor:iso-longest-side), bu yüzden eksik bir dik kenar için cevap her zaman hipotenüsten kısadır.
:::

::: remark rem:pyt-parallel (Paralellik aksiyomu nerede devreye girer)
Lisede Pisagor teoremi de denen Pisagor bağıntısının her ispatı paralellik aksiyomuna (@def:pll-axiom-parallel) ihtiyaç duyar. Yukarıdaki ispat onu, iç açılar toplamına ihtiyaç duyan AA kuralı üzerinden ve temel orantı teoremi üzerinden kullanır. Bu aksiyomun geçerli olmadığı hiperbolik geometride teorem yanlıştır. Küre üzerinde de yanlıştır, ama orada Aksiyom 1 de geçerli değildir (Bölüm 3). Bir kürenin yüzeyinde, büyük çemberleri doğru sayarak kuzey kutbunu ve ekvator üzerinde birbirinden ekvatorun dörtte biri kadar uzakta iki nokta alın. Bunların oluşturduğu üçgenin üç dik açısı ve üç eşit kenarı vardır, bu yüzden $a^2 + b^2 = 2c^2$ olur, $c^2$ değil. Bölüm 3, 1'den 5'e kadar aksiyomların iç açılar toplamını ispatlayamadığını gösterdi. Pisagor bağıntısını da ispatlayamazlar.
:::

::: check chk:pyt-similar
1. Bir dik üçgenin dik kenarları 6 cm ve 8 cm'dir. Hipotenüsü, hipotenüse inen yüksekliği ve hipotenüsün iki parçasını bulun.
2. Bir dik üçgende hipotenüse inen yükseklik, hipotenüsü 1 cm ve 4 cm'lik parçalara böler. Yüksekliği bulun.
3. Dik açının köşesinden inen yüksekliğin ayağı neden hipotenüsün dışında olamaz?
:::
