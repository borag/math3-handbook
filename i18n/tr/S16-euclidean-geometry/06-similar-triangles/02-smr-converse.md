---
title: Karşıt ve bir doğru parçasını bölme
source: content/S16-euclidean-geometry/06-similar-triangles/02-smr-converse.md
source_hash: "d52bb0cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, her ana teoremin karşıtını söylemeyi ve doğru olup olmadığını belirtmeyi vaat etmişti. Temel orantı teoreminin karşıtı, iki kenar üzerindeki eşit oranların paralel bir doğru verdiğini söyler. Bu doğrudur ve ispatı, bir doğru parçası üzerindeki oranlar hakkında bir bilgiyi daha kullanır.

## Her oran için bir nokta

::: lemma lem:smr-one-point (Her oran için bir nokta)
$r$, $0 < r < 1$ olan bir sayı olsun. $AC$ doğru parçası üzerinde $AE / AC = r$ olan tek bir $E$ noktası vardır.
:::

::: proof
Koşul $AE = r \cdot AC$ demektir. Bu, 0 ile $AC$ arasında bir uzunluktur. Cetvel aksiyomuna (@def:prf-axiom-ruler) göre $AC$ ışını üzerinde, $A$'dan her uzaklıkta tek bir nokta vardır. $r \cdot AC < AC$ olduğu için $r \cdot AC$ uzaklığındaki nokta $A$ ile $C$ arasında yer alır.
:::

## Karşıt

::: theorem thm:smr-intercept-converse (Temel orantı teoreminin karşıtı)
$ABC$ bir üçgen, $D$ noktası $AB$ kenarının, $E$ noktası da $AC$ kenarının köşelerden farklı birer noktası olsun. Eğer
$$ \frac{AD}{AB} = \frac{AE}{AC} , $$
ise $DE$, $BC$'ye paraleldir.
:::

::: proof
$r = AD / AB$ olsun, yani $0 < r < 1$. $D$'den geçen ve $BC$'ye paralel bir doğru vardır (@cor:pll-parallel-exists). Bu doğru, $BC$'ye paralel olduğu için $B$ veya $C$'den geçmez. $A$'dan da geçmez, çünkü $A$ ile $D$'den geçen tek doğru $AB$ doğrusudur ve bu doğru $BC$'yi keser. Doğru, $AB$ kenarını $D$'de kestiği için Pasch teoremine (@exr:prf-pasch) göre $AC$ kenarını ya da $BC$ kenarını keser. $BC$'ye paralel olduğu için $BC$'yi kesemez, bu yüzden $AC$ kenarını bir $E'$ noktasında keser. Şimdi $DE'$, $BC$'ye paraleldir ve @thm:smr-intercept, $AE' / AC = AD / AB = r$ verir. Hipoteze göre $AE / AC = r$ de doğrudur. @lem:smr-one-point gereği $AC$ üzerinde böyle yalnızca bir nokta vardır, dolayısıyla $E' = E$ olur ve $DE = DE'$, $BC$'ye paraleldir.
:::

Bu ispatın, Kısım 4'te yeniden karşımıza çıkacak bir kalıbı var. Paralelliği doğrudan ispatlamayız. Var olduğunu bildiğimiz paraleli çizeriz, onun $E$ ile aynı özelliğe sahip bir noktada bittiğini gösteririz ve sonra bu özelliğe yalnızca bir noktanın sahip olduğunu gösteririz.

Karşıt, $AD / DB = AE / EC$ biçiminde de geçerlidir, çünkü her biçim, @thm:smr-intercept ispatının sonundaki cebirle diğerinden çıkar.

::: example ex:smr-converse-test
Bir $ABC$ üçgeninde $AB = 12$, $AC = 9$, $AB$ üzerinde $AD = 8$ ve $AC$ üzerinde $AE = 6$ olsun. O zaman $AD / AB = 8/12 = 2/3$ ve $AE / AC = 6/9 = 2/3$ olur, dolayısıyla @thm:smr-intercept-converse gereği $DE$, $BC$'ye paraleldir. Bunun yerine $AE = 5$ olsaydı $5/9 \ne 2/3$ olurdu ve $DE$, $BC$'ye paralel olmazdı: paralel olsaydı @thm:smr-intercept, $AE / AC = 2/3$ verirdi.
:::

::: pitfall pit:smr-converse-sides (Üçüncü kenarla kurulan bir oran yetmez)
$AD / AB = DE / BC$ olsun. $DE$, $BC$'ye paralel midir? Her zaman değil. @fig:smr-converse-fail içinde, $D$ merkezli ve $E$'den geçen çember $AC$'yi ikinci bir $E'$ noktasında keser ve $DE' = DE$ olur. Yani $AD / AB = DE' / BC$ de doğrudur ama $DE'$, $BC$'ye paralel değildir. Karşıt, doğrunun kestiği iki kenar üzerindeki oranları ister, doğrunun kendi oranını değil.
:::

::: figure fig:smr-converse-fail {fig=s16-smr-converse-fail width=0.53}
$DE$ doğru parçası $BC$'ye paraleldir ve $DE' = DE$'dir. İkisi de $AD / AB = DE / BC$ verir ve yalnızca biri $BC$'ye paraleldir.
:::

## Bir doğru parçasını verilen oranda bölme

Temel orantı teoremi, cetvel üzerinde ölçek gerektirmeyen, cetvel ve pergelle bir çizim verir. $AB$ doğru parçasını $AX : XB = 2 : 3$ olacak biçimde bir $X$ noktasında böleriz (@fig:smr-divide).

1. $A$'dan, $AB$ doğrusu üzerinde olmayan herhangi bir ışın çizin.
2. Pergelle bu ışın üzerinde $A$'dan başlayarak 5 eşit adım işaretleyin: $P_1, P_2, \dots, P_5$ noktaları.
3. $P_5 B$ doğru parçasını çizin.
4. $P_2$'den geçen ve $P_5 B$'ye paralel olan doğruyu çizin. Bu doğru $AB$'yi $X$'te keser.

::: figure fig:smr-divide {fig=s16-smr-divide width=0.64}
$A$'dan çıkan bir ışın üzerindeki beş eşit adım ve $P_5 B$'ye paraleller, $AB$'yi beş eşit parçaya böler. $X$ noktası $AB$'yi $2 : 3$ oranında böler.
:::

$X$ neden doğru noktadır? $A P_5 B$ üçgeninde $P_2 X$ doğrusu $P_5 B$ kenarına paraleldir, bu yüzden @thm:smr-intercept gereği $AX / XB = A P_2 / P_2 P_5 = 2 / 3$ olur. Bir noktadan geçen paralel, S12, Bölüm 3'teki gibi bir açıyı kopyalayarak cetvel ve pergelle çizilebilir. Bu çizimler hakkında daha fazlasını Bölüm 11 söyler.

Aynı adımlar $m + n$ eşit adımla yapılınca bir doğru parçasını doğal sayıların herhangi bir $m : n$ oranında böler. Bütün paralelleri çizin, $AB$ doğru parçası $m + n$ eşit parçaya ayrılır.

::: example ex:smr-divide-numbers
1.2 m uzunluğundaki bir tahta $3 : 5$ oranında kesilecek. Parçalar $\tfrac{3}{8} \cdot 1.2 = 0.45$ m ve $\tfrac{5}{8} \cdot 1.2 = 0.75$ m olur. Yukarıdaki çizimle 8 eşit adım işaretler ve üçüncü adımdan paralel çizersiniz, hesap yapmanız gerekmez. Uzunluk cetvelinizde yuvarlak bir sayı olmadığında bu önem kazanır.
:::

::: check chk:smr-converse
1. Bir $ABC$ üçgeninde $AB = 10$, $AD = 4$, $AC = 15$ ve $AE = 6$ olsun. $DE$, $BC$'ye paralel midir?
2. Aynı üçgende $AD = 3$ iken $AE$ kaç olursa $DE$, $BC$'ye paralel olur?
3. Bir doğru parçasını $4 : 3$ oranında bölmek için kaç eşit adım işaretlersiniz ve paraleli hangi adımdan çizersiniz?
4. @thm:smr-intercept-converse ispatının hangi adımı @lem:smr-one-point sonucunu kullanır?
:::
