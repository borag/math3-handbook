---
title: İki kural, KAK ve AKA
source: content/S12-geometry-and-transformations/05-congruent-shapes/02-cng-sas-asa.md
source_hash: "88886762"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3'te iki kenar ve aralarındaki açı bir üçgen verdi. Bir kenar ve uçlarındaki açılar da öyle. Şimdi bu elemanları aynı olan bütün üçgenlerin birbirine eş olduğunu ispatlayacağız.

## İki kenar ve aralarındaki açı

::: theorem thm:cng-sas (KAK eşlik kuralı)
$ABC$ ve $DEF$ üçgenleri için şunlar doğru olsun:
$$
AB = DE, \qquad AC = DF, \qquad \angle A = \angle D.
$$
O zaman $ABC \cong DEF$ olur.
:::

KAK adı “kenar, açı, kenar” demektir: açı iki kenarın arasındadır. @thm:cng-sas ile verilen önerme **KAK eşlik kuralı**dır. @fig:cng-sas-proof ispatın hareketlerini gösteriyor.

::: figure fig:cng-sas-proof {fig=s12-cng-sas-proof width=0.85}
İşaretler $DEF$ üzerinde verilen elemanları gösterir. (a) Bir öteleme ve bir dönme $A$'yı $D$'ye, $B$'yi $E$'ye götürür ve $C$ noktası $C'$ olur. (b) $C'$ noktası $DE$ doğrusunun öbür tarafındaysa, $DE$ doğrusuna göre yansıma onu $F$'ye götürür.
:::

::: proof
$ABC$ üçgenini üç adımda hareket ettiririz.

Adım 1. $A$'yı $D$'ye götüren öteleme vardır: koordinatlarının farkı kadar öteleyin.

Adım 2. $D$ etrafında, $AB$ ışınının görüntüsü $DE$ ışını üzerine gelinceye kadar döndürün. $B$'nin görüntüsü bu ışın üzerindedir ve $D$'ye uzaklığı $AB$'dir, çünkü hareketler uzunlukları korur. $AB = DE$ olduğundan $B$'nin görüntüsü $E$'dir.

Adım 3. $C'$, $C$'nin şimdiki görüntüsü olsun. $ABC$ bir üçgen olduğundan $C'$ noktası $DE$ doğrusu üzerinde değildir. $C'$ noktası $DE$ doğrusunun $F$'ye göre öbür tarafındaysa $DE$ doğrusuna göre yansıtın. Bu yansıma $D$ ve $E$'yi yerinde bırakır ve $C'$'yi $F$'nin tarafına götürür.

Artık $C'$ ve $F$, $DE$ doğrusunun aynı tarafındadır. $EDC'$ açısı $\angle A$'ya eşittir, çünkü hareketler açıları korur ve $\angle A = \angle D$'dir. @sec:apl-crossing içindeki açıölçer bilgisine göre, $D$'den çıkan ve $DE$ doğrusunun bu tarafında bu açıyı yapan tek bir ışın vardır. Yani $C'$ noktası $DF$ ışını üzerindedir. Ayrıca $DC' = AC = DF$'dir. Bu yüzden $C' = F$ olur.

Hareketler $A$, $B$, $C$ noktalarını $D$, $E$, $F$ noktalarına götürür. @thm:mov-line gereği her kenarı karşılık gelen kenara götürürler. Yani $ABC \cong DEF$.
:::

Adım 3, bu kitapta yansımaların hareket sayılmasının nedenidir. Yansıma olmasaydı bir üçgen ile yansıma altındaki görüntüsü aynı kenarlara ve aynı açılara sahip olurdu ama eş sayılmazdı. Yansımayla ispat iki durumda da işler. Bir üçgenin aydınger kopyası, öbür üçgenin üzerine konmadan önce ters çevrilebilir.

İspat ayrıca iki kenar arasındaki açının nerede kullanıldığını gösterir. Açı $DF$ ışınını belirler, ikinci kenar da bu ışın üzerindeki $F$ noktasını belirler. Eşit açı başka bir köşede olsaydı $DF$ ışınını belirlemezdi ve ispat çökerdi. @sec:cng-sss, KKA'nın aslında bir kural olmadığını gösterir.

Bir dik üçgenin dik açısı, iki kısa kenarı olan dik kenarlarının arasındadır. Bu yüzden KAK eşlik kuralı kısa bir kural verir.

::: proposition prop:cng-legs (Dik kenarları aynı olan dik üçgenler)
İki dik üçgenden birinin iki dik kenarı, ötekinin iki dik kenarına eşitse bu üçgenler eştir.
:::

::: proof
Dik açılar dik kenarların arasındadır ve eşittir. Yani iki üçgenin iki kenarı ve aralarındaki açı eşittir ve @thm:cng-sas uygulanır.
:::

@fig:cng-legs bir kareli zeminde böyle iki üçgeni gösteriyor. Her birinin dik kenarları 3 ve 2'dir, bu yüzden üçgenler farklı yönlere bakıyor olsa da uzun kenarları da eşittir.

::: figure fig:cng-legs {fig=s12-cng-legs width=0.5}
Dik kenarları 3 ve 2 olan iki dik üçgen. Bir çeyrek dönüş ve bir öteleme birincisini ikincisinin üzerine götürür.
:::

## Bir kenar ve uçlarındaki iki açı

::: theorem thm:cng-asa (AKA eşlik kuralı)
$ABC$ ve $DEF$ üçgenleri için şunlar doğru olsun:
$$
AB = DE, \qquad \angle A = \angle D, \qquad \angle B = \angle E.
$$
O zaman $ABC \cong DEF$ olur.
:::

AKA adı “açı, kenar, açı” demektir: kenar iki açının arasındadır. @thm:cng-asa ile verilen önerme **AKA eşlik kuralı**dır.

::: proof
@thm:cng-sas ispatının 1. adımından 3. adımına kadar olanları yapın. Bunlar yalnızca $AB = DE$ eşitliğini kullanır. Şimdi $A$ noktası $D$ üzerinde, $B$ noktası $E$ üzerindedir ve $C'$ noktası $DE$ doğrusunun $F$ ile aynı tarafındadır.

$EDC'$ açısı $\angle A$'ya, dolayısıyla $\angle D$'ye eşittir. Açıölçer bilgisine göre $C'$ noktası $DF$ ışını üzerindedir. Aynı biçimde $DEC'$ açısı $\angle B$'ye, dolayısıyla $\angle E$'ye eşittir ve $C'$ noktası $EF$ ışını üzerindedir. İki ışın farklı doğrular üzerindedir ve iki farklı doğru en çok bir noktada kesişir. $C'$ ve $F$ noktalarının ikisi de iki ışının üzerindedir, bu yüzden @fig:cng-asa-proof içindeki gibi $C' = F$ olur.
:::

::: figure fig:cng-asa-proof {fig=s12-cng-asa-proof width=0.45}
$D$'den $A$ açısıyla çıkan kol ve $E$'den $B$ açısıyla çıkan kol yalnızca $F$'de kesişir. Bu yüzden hareket ettirilen üçgenin üçüncü köşesi $F$ olmak zorundadır.
:::

## Eş üçgenlerle ölçmek

Bir eşlik, ulaşamayacağınız bir uzunluğu ölçmenizi sağlar. Kendi tarafınızda bir üçgenin eş kopyasını kurarsınız ve kopyayı ölçersiniz. @fig:cng-river bir nehrin genişliği için eski bir yöntemi gösteriyor.

::: figure fig:cng-river {fig=s12-cng-river width=0.5}
Haritacı, $A$ ile $C$ arasının ortasına $M$ direğini koyar ve $M$ ile $T$ ağacı aynı doğru üzerinde olacak şekilde $D$'de durur. $MAT$ ve $MCD$ üçgenleri eştir, bu yüzden $CD$ nehrin genişliğidir.
:::

::: example ex:cng-river (Bir nehrin genişliği)
Bir haritacı, bir nehrin bir kıyısında, karşı kıyıdaki $T$ ağacının tam karşısında $A$ noktasında duruyor. Kıyı boyunca $AT$'ye dik doğrultuda 40 m yürüyor ve oraya bir $M$ direği dikiyor. Sonra 40 m daha giderek $C$'ye varıyor, nehirden uzağa doğru dik açıyla dönüyor ve $M$ ile $T$ aynı doğru üzerinde olana kadar yürüyor. $D$'de duruyor ve $CD = 35$ m buluyor. Nehir kaç metre genişliğindedir?

Adım 1. $MAT$ ve $MCD$ üçgenlerini karşılaştırın. $MA$ ve $MC$ kenarlarının ikisi de 40 m'dir.

Adım 2. $A$ ve $C$ noktalarındaki açılar dik açıdır. $M$ noktasındaki açılar ters açılardır, bu yüzden @thm:apl-vertically-opposite gereği eşittir.

Adım 3. @thm:cng-asa gereği $MAT \cong MCD$ olur. Yani $AT = CD = 35$ m. Nehir 35 m genişliğindedir.
:::

::: check chk:cng-sas-asa
1. $PQR$ ve $XYZ$ üçgenlerinde $PQ = XY$, $QR = YZ$ ve $\angle Q = \angle Y$ olsun. Hangi kural bu üçgenlerin eş olduğunu gösterir?
2. İki dik üçgenin dik kenarları 5 ve 12'dir. Bu üçgenler eş midir? Neden?
3. @thm:cng-asa ispatında iki ışın neden yalnızca bir noktada kesişir?
:::
