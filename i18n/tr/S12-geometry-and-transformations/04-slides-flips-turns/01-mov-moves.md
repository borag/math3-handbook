---
title: Düzlemin hareketleri
source: content/S12-geometry-and-transformations/04-slides-flips-turns/01-mov-moves.md
source_hash: "2df0fbf4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S7, Bölüm 4'te bir resmi bir doğru boyunca katladınız ve bir şeklin aydınger kâğıdına çizilmiş kopyasını bir nokta etrafında döndürdünüz. Her seferinde yalnızca şekle baktınız. Şimdi bütün sayfaya bakıyoruz. Bir aydınger kâğıdına bir $ABC$ üçgeni ve üçgenin dışında bir $P$ noktası çizin, sonra kâğıdı bir $O$ noktasından bir iğneyle sayfaya tutturun. Kâğıdı @fig:mov-tracing içindeki gibi iğnenin etrafında döndürün. Kopyanın her noktası hareket eder, yalnızca üçgenin köşeleri değil. $P$ noktası da hareket eder, $O$ iğnesi ise olduğu yerde kalır.

::: figure fig:mov-tracing {fig=s12-mov-tracing width=0.9}
Bütün sayfanın hareketi. (a)'da bir $ABC$ üçgeni ve bir $P$ noktası, $O$ noktasında bir iğneyle tutulan bir kâğıda çizilmiştir. (b)'de kâğıt iğnenin etrafında döndürülmüştür. Kopyanın her noktası sayfanın yeni bir noktasına gelir ve $O$ hareket etmez.
:::

## Her nokta için bir kural

Aydınger kâğıdının bir hareketi bir kural verir: sayfanın her $P$ noktası için, $P$'nin kopyasının nereye geldiğini söyler.

::: definition def:mov-transformation (Dönüşüm, görüntü)
Düzlemin bir **dönüşüm**ü, düzlemin her $P$ noktası için düzlemin tam olarak bir $P'$ noktasını veren bir kuraldır. $P'$ noktası $P$'nin görüntüsüdür: bir **noktanın görüntüsü**, kuralın o nokta için verdiği noktadır. $P \mapsto P'$ yazarız ve “$P$, $P'$ noktasına gider” deriz. Bir şeklin görüntüsü, o şeklin bütün noktalarının görüntülerinden oluşan şekildir.
:::

Bir dönüşüme hareket de deriz. $P'$ içindeki küçük işaret “$P$ üssü” diye okunur. $P$'nin görüntüsünü adlandırır: $A'$, $A$'nın görüntüsü, $B'$ ise $B$'nin görüntüsüdür. Bir hareket bir noktayı olduğu yerde bırakabilir. O zaman $P' = P$ olur ve $P$ sabit bir noktadır deriz. @fig:mov-tracing içinde $O$ iğnesi sabittir.

Koordinatlarla verilen bir hareket, koordinatlar için bir kuraldır. Örneğin $(x, y) \mapsto (x + 3, y)$ kuralı her noktayı 3 birim sağa götürür. $(1, 2)$ noktası $(4, 2)$ noktasına, $(-5, 0)$ noktası $(-2, 0)$ noktasına gider.

## İzometriler

Aydınger kâğıdı gerilmez. Kopyanın iki noktası birbirinden 3 cm uzaktaysa görüntüleri de birbirinden 3 cm uzaktadır.

::: definition def:mov-rigid (İzometri)
Bir hareket, herhangi iki nokta arasındaki uzaklığı koruyorsa bir **izometri**dir. Yani her $P$ ve $Q$ noktası için $P'$ ile $Q'$ arasındaki uzaklık, $P$ ile $Q$ arasındaki uzaklığa eşittir. Kısaca $P'Q' = PQ$.
:::

Her hareket izometri değildir. $(x, y) \mapsto (2x, y)$ kuralı düzlemi yatayda iki katına uzatır. @fig:mov-not-rigid içinde bu kural kenarları 2 olan bir kareyi, kenarları 4 ve 2 olan bir dikdörtgene götürür. $AB$ kenarı iki katına çıkar, $AD$ kenarı ise uzunluğunu korur. $AC$ köşegeni $AB$ ile $45^\circ$'lik bir açı yapar, ama görüntüsü $A'C'$, $A'B'$ ile daha küçük bir açı yapar. Bu hareket uzunlukları ve açıları değiştirir, bu yüzden izometri değildir.

::: figure fig:mov-not-rigid {fig=s12-mov-not-rigid width=0.8}
$(x, y) \mapsto (2x, y)$ kuralı bir izometri değildir. (a)'da kenarları 2 olan bir $ABCD$ karesi. (b)'de onun görüntüsü, kenarları 4 ve 2 olan bir dikdörtgen. $AB$ kenarı ve $AC$ köşegeni uzunluklarını değiştirir.
:::

Bu bölüm üç tür izometriyi inceler: ötelemeler, yansımalar ve dönmeler. Kâğıt üzerinde bunları aydınger kâğıdındaki bir kopyayla yaparsınız. Öteleme, kopyayı döndürmeden sayfa boyunca kaydırır. Yansıma, kopyayı yüzü aşağı gelecek biçimde çevirir. Dönme, bir noktayı bir iğneyle tutar ve kopyayı onun etrafında döndürür. Bunlar hakkında bir bilgiyi başlangıç noktası olarak alırız.

::: proposition prop:mov-basic (Hareketlerin temel bilgisi)
Bir öteleme, bir yansıma ve bir dönme izometridir. Ayrıca her açının ölçüsünü korurlar: bir hareket $A$, $B$, $C$ noktalarını $A'$, $B'$, $C'$ noktalarına götürürse, $A'B'C'$ açısı $ABC$ açısıyla aynı ölçüdedir.
:::

Bu bilgiyi ispatlamayız. Aydınger kâğıdındaki bir kopyanın gösterdiği şey budur: kopya, nereye koyarsak koyalım, altındaki sayfayla aynı uzunluklara ve açılara sahiptir. S16'da geometriyi kısa bir aksiyom listesinden kurarsınız. Orada bu bilginin yerini üçgenlerle ilgili bir aksiyom, KAK kuralı alır. Bu bölümde onu başka bilgileri ispatlamak için kullanırız.

::: example ex:mov-fixed (Hangi noktalar yerinde kalır?)
$(x, y) \mapsto (x, -y)$ hareketinin sabit noktalarını bulun.

Adım 1. $(x, y)$ noktası, $(x, -y) = (x, y)$ olduğunda, yani $-y = y$ olduğunda sabittir.

Adım 2. $-y = y$ denklemi $2y = 0$ verir, yani $y = 0$. $x$ sayısı herhangi bir sayı olabilir.

Adım 3. Sabit noktalar $(x, 0)$ noktalarıdır: $x$ ekseninin bütün noktaları, başka hiçbir nokta değil.
:::

::: pitfall pit:mov-whole-plane (Bir hareket bütün düzlemi hareket ettirir)
Bir öğrenci şöyle der: “Dönme üçgeni hareket ettiriyor, bu yüzden üçgenin dışındaki $P$ noktası olduğu yerde kalır.” Bu doğru değildir. @fig:mov-tracing içinde bütün kopyanın hareket etmesi gibi, bir hareket düzlemin her noktası için bir kuraldır. Yalnızca kuralın sabit bıraktığı noktalar olduğu yerde kalır.
:::

::: check chk:mov-moves
1. Bir hareket $A$ noktasını $A'$ noktasına götürüyor. $A'$ içindeki işaret size ne söylüyor?
2. $(x, y) \mapsto (x - 2, y + 1)$ hareketi $(3, 3)$ noktasını hangi noktaya götürür? Hangi nokta $(0, 0)$ noktasına gider?
3. $(x, y) \mapsto (x, 3y)$ hareketi bir izometri midir? $(0, 0)$ ve $(0, 1)$ noktalarıyla deneyin.
4. $(x, y) \mapsto (-x, y)$ hareketinin sabit noktalarını bulun.
:::
