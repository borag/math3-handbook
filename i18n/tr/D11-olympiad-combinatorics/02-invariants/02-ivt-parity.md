---
title: Eşlik
source: content/D11-olympiad-combinatorics/02-invariants/02-ivt-parity.md
source_hash: "38a24877"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En basit değişmez bir paritedir: bir sayımın ya da bir toplamın 2 modülünde alınmış hâli. Bir sayıyı çift miktarda değiştiren bir hamle onun paritesini korur ve birçok hamle, bunun için tasarlanmadan da böyle davranır.

## Masadaki bardaklar

Bir masanın üzerinde yedi bardak ters duruyor. Bir hamle tam olarak iki bardağı çevirir. Birkaç hamleden sonra yedi bardağın hepsi dik durabilir mi?

Dik duran bardakların sayısına $u$ deyin. Bir hamle iki bardağı çevirir. İkisi de dik idiyse $u$ 2 azalır, ikisi de ters idiyse $u$ 2 artar, biri dik biri ters idiyse $u$ aynı kalır. Böylece $u$'nun 2 modülündeki değeri bir değişmezdir. Başlangıçta $u = 0$ ve hedefte $u = 7$ olur, bu da tek sayıdır. @prop:ivt-unreachable gereğince hedefe ulaşılamaz.

Hamleyi değiştirin: şimdi hamle tam olarak üç bardağı çeviriyor. O zaman $u$, $-3$, $-1$, $1$ ya da $3$ kadar değişir ve paritesi her hamlede değişir, yani parite artık bir değişmez değildir. Nitekim hedefe artık ulaşılabilir. Bardakları 1'den 7'ye kadar numaralandırın ve önce $\{1, 2, 3\}$, sonra $\{1, 4, 5\}$, sonra $\{1, 6, 7\}$ bardaklarını çevirin. 1 numaralı bardak üç kez, diğer her bardak bir kez çevrilir. Böylece her bardak tek sayıda çevrilir ve dik biter.

Bölümün örüntüsü budur. Uygun bir değişmez, bir hedefe ulaşılamayacağını ispatlar. Hiçbir değişmez hedefi yasaklamıyorsa hamleleri ararız.

## Değişmez olarak el sıkışma lemması

D1'deki el sıkışma lemması, @thm:handshake, bir çizgenin derecelerinin toplamının ayrıt sayısının iki katı olduğunu söyler. Sonuçlarından biri olan @thm:odd-degree-even, her çizgede [[vertex-degree|derecesi]] tek sayı olan köşelerin sayısının çift olduğunu söyler. İşte bir değişmezle yapılan bir ispat.

Çizgeyi hiç ayrıtı olmayan köşelerinden kurun ve ayrıtları birer birer ekleyin. Derecesi tek sayı olan köşelerin sayısına $q$ deyin. Başlangıçta $q = 0$. $uv$ ayrıtını eklemek $u$ ve $v$'nin derecelerini 1 artırır ve diğer dereceleri değiştirmez. $u$ ve $v$'nin her biri tekten çifte ya da çiftten teke geçer, bu yüzden $q$, $-2$, $0$ ya da $+2$ kadar değişir. $q$'nun paritesi “ayrıt ekleme” sürecinin bir değişmezidir, dolayısıyla $q$ her çizge için çifttir.

İspat, bir sayımın yerine, nesneyi adım adım kuran bir süreç koyar. Aynı hile sonlu nesneler hakkındaki birçok önerme için işe yarar: nesneyi kurun ve kurarken bir niceliği izleyin.

## Sıradaki lambalar

On lamba bir sırada duruyor, 1'den 10'a kadar numaralanmış ve hepsi sönük. Bir hamle yan yana üç lamba seçer, $k$, $k + 1$ ve $k + 2$, ve her birinin durumunu değiştirir: yanık olan söner, sönük olan yanar. 1 numaralı lambanın yanık, diğerlerinin sönük olduğu duruma ulaşabilir miyiz?

Yanık lambaların sayısı her hamlede tek sayı kadar değişir, bu yüzden paritesi bir değişmez değildir. Bir hamlenin üç lambasına daha yakından bakın. $k$, $k + 1$, $k + 2$ numaralarının 3'e bölümünden kalanlar 0, 1 ve 2'dir, her biri bir kez. O hâlde lambaları, @fig:ivt-lamps içindeki tonların yaptığı gibi, 3 modülünde üç [[residue-class|kalan sınıfına]] ayırın. Üç sınıftaki yanık lamba sayılarına $c_0$, $c_1$ ve $c_2$ deyin.

::: figure fig:ivt-lamps {fig=d11-ivt-lamps}
Numaralarının 3'e bölümünden kalana göre tonlanmış on lamba. Dolu daire yanık bir lambadır. Hamle 4, 5 ve 6 numaralı lambaların durumunu değiştirir, her tondan bir lamba, bu yüzden yanık lamba sayılarının üçü de 1 değişir.
:::

Bir hamle her sınıftan bir lambanın durumunu değiştirir, bu yüzden $c_0$, $c_1$, $c_2$'nin her biri $\pm 1$ değişir. Üç parite birlikte değişir ve $c_0 + c_1$ ile $c_1 + c_2$'nin pariteleri değişmez.

::: proposition prop:ivt-lamps (Üçer üçer değiştirilen lambalar)
1'den $n$'ye kadar numaralanmış $n \ge 3$ lambalık bir sırada, bir hamle yan yana üç lambanın durumunu değiştirsin. O zaman $c_0 + c_1$ ve $c_1 + c_2$'nin 2 modülündeki değerleri değişmezdir. Özellikle, başlangıçta bütün lambalar sönükse, hiçbir hamle dizisi tam olarak bir lambanın yanık olduğu durumda bitmez.
:::

::: proof
İlk iddia yukarıda gösterildi. Başlangıçta üç sayı da 0'dır. Tam olarak bir lamba yanıksa bir sayı 1, diğerleri 0'dır ve o zaman, yanık lambanın sınıfını hangi ikili içeriyorsa, $c_0 + c_1$ ya da $c_1 + c_2$ tek sayıdır. @prop:ivt-unreachable gereğince bu duruma ulaşılamaz.
:::

::: lean prop:ivt-lamps
:::

Değişmez tek bir sayı değil, iki paritedir. Bu sık görülür: bir parite işe yaramadığında, durumun parçalarının birkaç paritesi birlikte işe yarayabilir. Kısım 6, bu iki paritenin bütün hikâyeyi anlattığını gösterir: sıranın, iki toplamı da çift olan her durumuna ulaşılabilir.

::: check chk:ivt-parity
1. Bir at, satranç tahtasında bir kareden başlayıp 25 hamle yapıyor. İlk karesine geri dönmüş olabilir mi?
2. Sekiz bardak ters duruyorsa ve bir hamle üç bardağı çeviriyorsa, bütün bardakları dik yapmak için gereken hamle sayısının çift olması gerektiğini gösterin. Sonra bunu yapan dört hamle bulun.
3. 5 lambalık, hepsi sönük bir sırada, @prop:ivt-lamps içindeki hamlelerle 1 ve 5 numaralı lambaların yanık, diğerlerinin sönük olduğu duruma ulaşabilir misiniz?
:::
