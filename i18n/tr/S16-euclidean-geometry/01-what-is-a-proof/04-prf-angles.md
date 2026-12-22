---
title: Açılar ve açıölçer
source: content/S16-euclidean-geometry/01-what-is-a-proof/04-prf-angles.md
source_hash: "06bb84e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S7'de açıları açıölçerle, 0 ile 180 arasında derece cinsinden ölçtünüz. Dördüncü aksiyom, Aksiyom 2'nin cetveli bir geometri kuralı yaptığı gibi, açıölçeri de bir geometri kuralı yapar. Önce açıyı tanımlayalım.

::: definition def:prf-angle (Açı ve iç bölgesi)
$A$, $O$ ve $B$ doğrusal olmayan üç nokta olsun. $\angle AOB$ açısı, $OA$ ve $OB$ ışınlarından oluşan şekildir. $O$ noktası açının köşesi, ışınlar da kollarıdır. Bir $D$ noktası, $OA$ doğrusuna göre $B$ ile aynı tarafta ve $OB$ doğrusuna göre $A$ ile aynı tarafta ise $\angle AOB$ açısının iç bölgesindedir.
:::

Yani bu kitapta bir açı her zaman doğru açıdan küçüktür: kolları aynı doğru üzerinde değildir. İç bölge, kollar arasındaki bölgedir ve @fig:prf-angle (a) içinde taralıdır. $\angle AOB$ yazısını hem açı için hem de derece cinsinden ölçüsü için kullanırız, örneğin $\angle AOB = 62^\circ$.

::: figure fig:prf-angle {fig=s16-prf-angle width=0.95}
(a) $\angle AOB$ açısının iç bölgesi taralıdır; $D$ bu bölgededir, bu yüzden $\angle AOD + \angle DOB = \angle AOB$. (b) $OA$ ve $OB$ zıt ışınlardır, bu yüzden $\angle AOC$ ve $\angle COB$ komşu bütünler açılardır ve $x + y = 180^\circ$.
:::

::: definition def:prf-axiom-protractor (Aksiyom 4: açıölçer)
(a) Her $\angle AOB$ açısına 0 ile 180 arasında bir sayı karşılık gelir: derece cinsinden ölçüsü.

(b) $OA$, bir $\ell$ doğrusu üzerinde bir ışın olsun ve $\ell$'nin bir tarafını seçin. $0 < x < 180$ olan her $x$ sayısı için, $B$ seçilen tarafta olmak üzere, $\angle AOB = x^\circ$ olan tek bir $OB$ ışını vardır.

(c) $D$ noktası $\angle AOB$ açısının iç bölgesindeyse $\angle AOD + \angle DOB = \angle AOB$ olur.

(d) $OA$ ve $OB$ zıt ışınlarsa ve $C$ noktası $AB$ doğrusu üzerinde değilse $\angle AOC + \angle COB = 180^\circ$ olur.
:::

\(b) kısmı açıölçerin ta kendisidir: açıölçeri $OA$ boyunca, doğrunun bir tarafına yerleştirirseniz ölçeğin her sayısı bir ışın verir. (c) kısmı açıların toplanmasıdır. (d) kısmı, bir doğru üzerindeki açıların toplamının $180^\circ$ olduğunu söyler; bu açı çiftine bir ad verelim.

::: definition def:prf-linear-pair (Komşu bütünler açılar)
$OA$ ve $OB$ zıt ışınlarsa ve $C$ noktası $AB$ doğrusu üzerinde değilse, $\angle AOC$ ve $\angle COB$ açıları **komşu bütünler açılar**dır.
:::

Aksiyom 4 (d)'ye göre, komşu bütünler açıların toplamı $180^\circ$'dir. S7'deki gibi, $90^\circ$'lik açı bir dik açıdır iki doğru kesişiyorsa ve kesiştikleri noktadaki açılardan biri dik açıysa bu doğrular birbirine diktir. Sonraki tanım, @sec:prf-first-theorems kısmındaki ilk teoremi hazırlar.

::: definition def:prf-vertical (Ters açılar)
İki doğru bir $O$ noktasında kesişsin. $O$ noktasındaki iki açıdan birinin kolları, ötekinin kollarının zıt ışınlarıysa bu iki açı *ters açılar*dır.
:::

@fig:prf-vertical içinde (sonraki kısımda) 1 numaralı açının $OA$ kolu 3 numaralı açının $OB$ koluna zıttır ve $OC$, $OD$'ye zıttır. Yani 1 ve 3 numaralı açılar ters açılardır. S12, Bölüm 1'de kullanılan ad budur. İngilizce kitapların çoğu bunlara kısaca “vertical angles” der.

::: example ex:prf-linear-pair-algebra (Komşu bütünler açılardan bir denklem)
$\angle AOC = (3x + 10)^\circ$ ve $\angle COB = (2x - 5)^\circ$ açıları komşu bütünler açılardır. Bu açıları bulun.

Aksiyom 4 (d)'ye göre $(3x + 10) + (2x - 5) = 180$ olur, yani $5x + 5 = 180$ ve $x = 35$. Açılar $3 \cdot 35 + 10 = 115^\circ$ ve $2 \cdot 35 - 5 = 65^\circ$'dir. Kontrol edin: $115 + 65 = 180$.
:::

::: example ex:prf-angle-addition (Açıların toplanması)
@fig:prf-angle (a) içinde $\angle AOB = 62^\circ$ ve $D$ iç bölgededir, $\angle AOD = 30^\circ$. Aksiyom 4 (c)'ye göre $\angle DOB = 62^\circ - 30^\circ = 32^\circ$ olur. Bunun yerine $\angle AOD = 70^\circ$ deseydik, $D$ noktası $\angle AOB$ açısının iç bölgesinde olamazdı: Aksiyom 4 (c)'ye göre $\angle DOB$, $62^\circ - 70^\circ < 0$ olurdu ve Aksiyom 4 (a) buna izin vermez.
:::

::: check chk:prf-angles
1. $O$ noktası $A$ ile $B$ arasındayken $OA$ ve $OB$ ışınlarından oluşan şekil bu kitapta bir açı mıdır?
2. Komşu bütünler açılardan biri $47^\circ$. Diğerini bulun.
3. $D$ noktası $\angle AOB$ açısının iç bölgesinde, $\angle AOD = 2\angle DOB$ ve $\angle AOB = 81^\circ$. $\angle DOB$ açısını bulun.
4. İki doğru $O$ noktasında kesişiyor. Kaç çift ters açı oluştururlar?
:::
