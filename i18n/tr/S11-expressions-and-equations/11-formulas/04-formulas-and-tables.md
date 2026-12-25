---
title: Formüller ve tablolar
source: content/S11-expressions-and-equations/11-formulas/04-formulas-and-tables.md
source_hash: "c5c31a3e"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bazı insanlar santigrat dereceyi zihinden Fahrenheit'a çevirmek için yaklaşık bir kural kullanır: iki katını alın, sonra $30$ ekleyin. Kural ne kadar iyi? @fig:for-temp-table, gerçek $1.8C + 32$ formülü ile yaklaşık $2C + 30$ kuralı için bir [[table-of-values|değer tablosu]] oluşturuyor.

::: figure fig:for-temp-table {fig=s11-for-temp-table width=0.9}
Sekiz $C$ sıcaklığı için $1.8C + 32$ ve $2C + 30$ ifadelerinin değerleri. İki satır yalnızca işaretli sütunda, $C = 10$ için aynı değeri verir. $10$'dan uzakta aralarındaki fark büyüktür.
:::

$C = 10$ yakınında yaklaşık kuralın sonucu yakındır: $C = 20$ için $68$ yerine $70$ verir. $37$ derece ateş için $98.6$ yerine $104$, kaynayan su için de $212$ yerine $230$ verir. $C$'de atılan her $10$ birimlik adım, gerçek satırı $18$, yaklaşık satırı $20$ artırır. Böylece $C = 10$ değerinden uzaklaşılan her $10$ birimlik adımda aradaki fark $2$ artar.

::: pitfall pit:for-rough-rule (Bir değere uyan kural başka değerlerde işe yaramayabilir)
Yaklaşık kural ve formül $C = 10$ için aynı değeri verir. Bu, kuralın doğru olduğunu göstermez. Bir formül, aralığındaki her sayı için doğru değeri vermelidir. Bir kuralı birden fazla değerle ve ilk değerden uzaktaki değerlerle deneyin.
:::

## Tabloyu tersten okumak

$F = 1.8C + 32$ formülünün değer tablosu, üst satırdaki her $C$ için $F$ değerini verir. Onu tersten de okuyabilirsiniz. İkinci satırda $F = 86$ değerini bulun ve üstündeki $C$ değerini okuyun: $C = 30$. Tersten okumak, öteki harfi yalnız bırakmaktır. $C = \frac{F - 32}{1.8}$ formülü aynı cevabı verir: $\frac{86 - 32}{1.8} = \frac{54}{1.8} = 30$.

::: remark rem:for-same-table (Bir tablo, iki formül)
$F = 1.8C + 32$ ve $C = \frac{F - 32}{1.8}$ formülleri aynı tabloyu verir. İlk formül tabloyu $C$'den $F$'ye, ikinci formül $F$'den $C$'ye okur. @prop:for-linear-subject ile söylenen budur: iki denklem de aynı sıralı ikililer için doğrudur.
:::

## Grafiği tersten okumak

Tablonun her sütunu $C$ ve $F$ sayılarından oluşan bir sıralı ikilidir. Her sıralı ikiliyi, $C$ sağa ve $F$ yukarı doğru olacak şekilde bir nokta olarak çizin. Noktalar bir doğru üzerinde durur. Bu doğru, @fig:for-temp-graph içindeki formülün grafiğidir.

::: figure fig:for-temp-graph {fig=s11-for-temp-graph width=0.7}
$F = 1.8C + 32$ formülünün grafiği. $F = 86$ değerinden tersten okumak için önce doğruya kadar yatay ilerleyin, sonra $C$ eksenine doğru aşağı inin. $C = 30$ değerine ulaşırsınız.
:::

Grafik, tablonun sütunları arasındaki bütün değerleri de gösterir. Verilen bir $F$ için $C$'yi bulmak istediğinizde $F$'den doğruya kadar yatay ilerler, sonra aşağı inersiniz. Bu, aynı işlemin, yani öteki harfi yalnız bırakmanın cetvelle yapılmasıdır.

::: example ex:for-taxi-backward (19 liraya kaç kilometre)
Bir taksi yolculuğunun tutarı $C = 3 + 2k$ formülüne göre $19$ lira. Yolculuk kaç kilometreydi?

Grafikten. @fig:for-taxi-graph içinde $19$'dan bir noktaya kadar yatay ilerleyin, sonra aşağı inin. Nokta $k = 8$ değerinin üzerindedir.

Formülden. $k$ değişkenini yalnız bırakın: $C - 3 = 2k$, yani $k = \frac{C - 3}{2}$. Sonra $k = \frac{19 - 3}{2} = 8$.

Kontrol: $3 + 2 \cdot 8 = 19$. Yolculuk $8$ km'ydi.
:::

::: figure fig:for-taxi-graph {fig=s11-for-taxi-graph width=0.6}
$k = 0$ ile $10$ km arasındaki yolculuklar için $C = 3 + 2k$ tutarı. $C = 19$ değerinden tersten okuyun: noktaya kadar yatay ilerleyin, sonra $k = 8$ değerine doğru aşağı inin.
:::

Bir grafik yaklaşık bir cevap verir: cevabı bir çizginin kalınlığıyla okursunuz. Formül kesin cevabı verir. Cevabı görmek ve formülü kontrol etmek için grafiği, hesap yapmak için formülü kullanın.

::: check chk:for-tables
1. @fig:for-temp-table içindeki tabloyu kullanın. Hangi $C$ değeri $F = 68$ verir?
2. $k = 0$ ile $4$ arasında $C = 3 + 2k$ için bir tablo yapın. Hangi $k$ değeri $C = 9$ verir?
3. Yaklaşık $2C + 30$ kuralıyla $C = 0$ için Fahrenheit değeri nedir? Gerçek değerden ne kadar uzaktadır?
:::
