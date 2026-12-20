---
title: Temel orantı teoremi
source: content/S16-euclidean-geometry/06-similar-triangles/01-smr-intercept.md
source_hash: "71a5a802"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $ABC$ üçgeni ve $BC$'ye paralel olan, $AB$ kenarını $D$'de, $AC$ kenarını $E$'de kesen bir doğru çizin (@fig:smr-intercept (a)). Dört parçayı ölçün. Cetvelinizin hata payı içinde $AD : DB$ ile $AE : EC$ oranlarının eşit olduğunu görürsünüz. Bu kısım bunu ispatlar.

::: figure fig:smr-intercept {fig=s16-smr-intercept width=0.79}
(a) $DE$ doğrusu $BC$'ye paraleldir. (b) $BDE$ ve $CDE$ üçgenlerinin tabanı aynı $DE$'dir. $B$ ve $C$ bu tabana paralel bir doğru üzerindedir, bu yüzden alanları eşittir.
:::

## Kesirler için ilk ispat

$AD : DB = 2 : 3$ olsun. $AB$'yi 5 eşit parçaya bölün, öyle ki $D$ ikinci parçanın ucu olsun. Her bölme noktasından $BC$'ye paralel bir doğru çizin. Eşit kesişim parçaları teoremine (@thm:pgm-equal-intercepts) göre bu paraleller $AC$'yi de 5 eşit parçaya böler. $D$'den geçen paralel $DE$ doğrusudur, çünkü $D$'den $BC$'ye yalnızca bir paralel vardır (@def:pll-axiom-parallel). Yani $E$, $AC$ üzerinde ikinci parçanın ucudur ve $AE : EC = 2 : 3$ olur.

Aynı düşünce, herhangi $m$ ve $n$ doğal sayıları için $AD : DB = m : n$ olduğunda da işe yarar: $AB$'yi $m + n$ eşit parçaya böleriz. Ama $AD : DB$ oranının bir kesir olması gerekmez. $AD$ bir karenin köşegeni, $DB$ de kenarı ise $AD : DB = \sqrt{2} : 1$ olur ve $\sqrt{2}$ bir kesir değildir. O zaman hem $AD$'ye hem $DB$'ye tam sayıda kez sığan bir parça yoktur ve bu yöntemde bölmek için kullanılacak bir parça kalmaz. Her oran için işe yarayan bir ispata ihtiyacımız var. Öklid alanlarla böyle bir ispat buldu.

## Üçgenlerin alanları

$ABC$ üçgeninin alanını $\operatorname{area}(ABC)$ ile gösteririz. S7, Bölüm 7'den alan hakkında iki bilgiyi kullanırız. Bir üçgenin alanı, tabanı ile yüksekliğinin çarpımının yarısıdır. İki parçaya ayrılmış bir şeklin alanı, parçaların alanlarının toplamıdır. Bölüm 10 ikinci bilgiyi alanın bir aksiyomu olarak alır ve birincisini aksiyomlardan ispatlar. O ispat bu bölümü kullanmaz, bu yüzden formülü burada döngüye düşmeden kullanabiliriz.

İlk sonuç, yüksekliği aynı olan iki üçgeni karşılaştırır.

::: lemma lem:smr-same-height (Yüksekliği aynı olan üçgenler)
$PQR$ ve $PQ'R'$ üçgenlerinin $QR$ ve $Q'R'$ tabanları bir $\ell$ doğrusu üzerindeyse ve $P$ noktası $\ell$ üzerinde değilse,
$$ \frac{\operatorname{area}(PQR)}{\operatorname{area}(PQ'R')} = \frac{QR}{Q'R'} . $$
:::

::: proof
$h$, $P$'den $\ell$'ye olan uzaklık olsun. Bu uzaklık iki üçgenin de yüksekliğidir, bu yüzden $\operatorname{area}(PQR) = \tfrac{1}{2} \cdot QR \cdot h$ ve $\operatorname{area}(PQ'R') = \tfrac{1}{2} \cdot Q'R' \cdot h$ olur. Birinci eşitliği ikinciye bölün, $\tfrac{1}{2} h$ çarpanı sadeleşir.
:::

İkinci sonuç, S7'de üç eğik üçgenle gösterilen bilgidir: tabanı aynı olan ve tepeleri tabana paralel bir doğru üzerinde bulunan üçgenlerin alanları eşittir. Yükseklikler eşittir, çünkü tepelerden taban doğrusuna inen iki dikme ile iki paralel bir dikdörtgen oluşturur ve bir dikdörtgenin karşılıklı kenarları eşittir (@thm:pgm-properties).

## Teorem

::: theorem thm:smr-intercept (Temel orantı teoremi)
$ABC$ bir üçgen olsun. $D$, $AB$ kenarı üzerinde, $E$ de $AC$ kenarı üzerinde, köşelerden farklı birer nokta olsun. $DE$, $BC$'ye paralelse,
$$ \frac{AD}{AB} = \frac{AE}{AC} \quad \text{ve} \quad \frac{AD}{DB} = \frac{AE}{EC} . $$
:::

::: proof
$ADE$ ve $ABE$ üçgenlerine bakın. Tabanları $AD$ ve $AB$, $AB$ doğrusu üzerindedir ve ortak köşeleri $E$'dir, bu yüzden @lem:smr-same-height şunu verir:
$$ \frac{\operatorname{area}(ADE)}{\operatorname{area}(ABE)} = \frac{AD}{AB} . $$
Aynı biçimde $ADE$ ve $ACD$ üçgenlerinin tabanları $AE$ ve $AC$, $AC$ doğrusu üzerindedir ve ortak köşeleri $D$'dir, bu yüzden
$$ \frac{\operatorname{area}(ADE)}{\operatorname{area}(ACD)} = \frac{AE}{AC} . $$
Şimdi iki paydanın eşit olduğunu gösterelim. $DE$ doğru parçası $ABE$ üçgenini $ADE$ ve $BDE$ üçgenlerine, $ACD$ üçgenini de $ADE$ ve $CDE$ üçgenlerine ayırır. @fig:smr-intercept (b) içindeki $BDE$ ve $CDE$ üçgenlerinin tabanı aynı $DE$'dir ve tepeleri $B$ ile $C$, $DE$'ye paralel olan $BC$ doğrusu üzerindedir. Bu yüzden yükseklikleri ve alanları eşittir. O zaman
$$ \operatorname{area}(ABE) = \operatorname{area}(ADE) + \operatorname{area}(BDE) = \operatorname{area}(ADE) + \operatorname{area}(CDE) = \operatorname{area}(ACD) . $$
İki kesrin payı da paydası da aynıdır, bu yüzden $AD / AB = AE / AC$ olur.

İkinci eşitlik için $AB = AD + DB$ ve $AC = AE + EC$ yazın. Bu, $D$'nin $A$ ile $B$ arasında, $E$'nin de $A$ ile $C$ arasında olmasını kullanır. Birinci eşitliğin tersini alın: $(AD + DB)/AD = (AE + EC)/AE$, yani $1 + DB/AD = 1 + EC/AE$. 1'i çıkarın ve yine tersini alın.
:::

Bu ispatta oranın bir kesir olup olmadığı hiç sorulmaz. Alanlar sayılardır ve biz yalnızca bir sayıyı başka bir sayıya böleriz.

::: remark rem:smr-not-fractions (Kesir olmayan oranlar)
Hiçbir cetvel $\sqrt{2}$ ile $1.4142$'yi ayıramazken neden $\sqrt{2}$ gibi oranları umursuyoruz? Çünkü teorem bütün üçgenler hakkında bir ifadedir ve bir ispat hepsini kapsamalıdır. İlk ispat oranı kesir olan durumları kapsar. Onu bir sıkıştırmayla bitirebiliriz. $AD : DB$ iki kesrin arasındaysa $AE : EC$ de aynı iki kesrin arasındadır. Kesirler birbirine gittikçe yaklaştığında iki oran eşit olmak zorundadır. Yunan matematikçi Eudoksos bu düşünceyi kesin hâle getirdi ve bu, Öklid'in V. Kitabının teorisidir (@joyce1996v). Alanlarla yapılan ispat, sıkıştırmayı alan formülünün içine saklar. Kenarları bir birimin kesri olmayan bir üçgen için $\tfrac{1}{2} \cdot \text{taban} \cdot \text{yükseklik}$ formülünün kendisi gerçek sayılara ihtiyaç duyar ve Bölüm 10 bunu alan aksiyomlarından ispatlar.
:::

## Üçüncü kenar

Teorem, paralelin kestiği iki kenar hakkında konuşur. Paralel $DE$'nin kendisi de üçüncü kenarla aynı orandadır.

::: corollary cor:smr-intercept-third (Üçüncü kenar)
@thm:smr-intercept teoreminin koşulları altında şu da doğrudur:
$$ \frac{DE}{BC} = \frac{AD}{AB} . $$
:::

::: proof
$E$'den $AB$'ye paralel bir doğru çizin ve bu doğru $BC$'yi $F$'de kessin (@fig:smr-third-ratio). $BDEF$ dörtgeninin her iki karşılıklı kenar çifti paraleldir, bu yüzden paralelkenardır ve @thm:pgm-properties gereği $BF = DE$ olur. $CAB$ üçgeninde $EF$ doğrusu $AB$ kenarına paraleldir, bu yüzden ortak köşesi $C$ olan @thm:smr-intercept şunu verir: $CE / CA = CF / CB$. İki tarafı da 1'den çıkarın: $(CA - CE)/CA = (CB - CF)/CB$, yani $AE / AC = BF / BC$. Şimdi @thm:smr-intercept gereği $AE / AC = AD / AB$ ve $BF = DE$ olduğundan $DE / BC = AD / AB$ olur.
:::

::: figure fig:smr-third-ratio {fig=s16-smr-third-ratio width=0.49}
$EF$ doğrusu $AB$'ye paraleldir. O zaman $BDEF$ bir paralelkenardır ve $BF = DE$ olur.
:::

::: example ex:smr-intercept-lengths
@fig:smr-intercept (a) içinde $AD = 4$ cm, $DB = 6$ cm, $AE = 5$ cm ve $BC = 15$ cm olsun. @thm:smr-intercept gereği $AE / EC = AD / DB = 4/6$, yani $EC = 5 \cdot 6 / 4 = 7.5$ cm olur. @cor:smr-intercept-third gereği $DE / 15 = AD / AB = 4 / 10$, yani $DE = 6$ cm olur.
:::

::: example ex:smr-intercept-equation
$DE$, $BC$'ye paralel olan bir $ABC$ üçgeninde parçalar santimetre cinsinden $AD = x$, $DB = 3$, $AE = x + 2$ ve $EC = 5$'tir. O zaman $x / 3 = (x + 2)/5$, yani $5x = 3x + 6$ ve $x = 3$ olur. Kontrol edin: $AD : DB = 3 : 3$ ve $AE : EC = 5 : 5$, ikisi de $1 : 1$. Aslında $D$ ve $E$ orta noktalardır ve $DE$, Bölüm 5'teki orta tabandır.
:::

::: pitfall pit:smr-wrong-ratio (Üçüncü kenar için yanlış oran)
$AD = 4$, $DB = 6$ ve $BC = 15$ iken sık yapılan hata $DE / BC = AD / DB$ yazmaktır ve bu $DE = 10$ verir. Üçüncü kenar bütün kenarla gider: $DE / BC = AD / AB = 4 / 10$, yani $DE = 6$. $AD$ ve $DB$ parçaları yalnızca $AE$ ve $EC$ parçalarıyla bir oran verir. Hızlı bir kontrol: $DE$, $BC$'den kısa olmalıdır, çünkü küçük üçgen büyük üçgenin içindedir.
:::

Paralel doğru $AB$ ve $AC$ doğrularını $B$ ile $C$'nin ötesinde kestiğinde de teorem geçerlidir. O zaman $BC$, $ADE$ üçgeninin $DE$ kenarına paraleldir ve teoremi bu üçgene uygularız. @exr:smr-x-shape, paralelin $A$'nın öbür tarafında olduğu durumu ele alır.

::: check chk:smr-intercept
1. Bir $ABC$ üçgeninde $DE$, $BC$'ye paraleldir; $D$ noktası $AB$ üzerinde, $E$ noktası $AC$ üzerindedir. $AD = 2$, $AB = 8$ ve $AC = 12$ ise $AE$ ve $EC$'yi bulun.
2. Aynı üçgende $BC = 10$ ise $DE$'yi bulun.
3. @thm:smr-intercept ispatının hangi adımı $DE$'nin $BC$'ye paralel olduğunu kullanır?
4. $AD : DB = \sqrt{2} : 1$ olduğunda $AB$'yi eşit parçalara bölmek teoremi neden ispatlamaz?
:::
