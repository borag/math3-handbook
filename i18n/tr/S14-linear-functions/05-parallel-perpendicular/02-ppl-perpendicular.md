---
title: Dik doğrular
source: content/S14-linear-functions/05-parallel-perpendicular/02-ppl-perpendicular.md
source_hash: "37e6dcc6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir inşaatçı, ızgaralı bir kat planı üzerine kare bir karo yerleştiriyor. Karonun bir kenarı $y = 2x$ doğrusu boyunca uzanıyor. Bu doğru, sağa doğru her adımda 2 yükselir. Bir sonraki kenar köşeden dik açıyla ayrılmalıdır. Bu kenarın eğimi kaçtır? Birçok öğrenci $-2$ diye tahmin eder, çünkü kenar “öbür yöne gitmelidir”. Bir çizim $-2$'nin yanlış olduğunu gösterir: $y = 2x$ ve $y = -2x$ doğruları, dik açıdan çok daha geniş bir açıyla kesişir. Bu kısımda istenen eğimi, bir eğim üçgenini döndürerek buluruz.

## Bir nokta etrafında dönme

S12'den hatırlayın: bir $P$ noktası etrafındaki dönme uzunlukları ve açıları korur. Çeyrek dönüş, bir dik açı kadar dönmedir. Her zaman saat yönünün tersine döneriz. Çeyrek dönüş ızgaranın dört yönünü değiştirir: sağa giden yukarı gider, yukarı giden sola gider, sola giden aşağı gider, aşağı giden sağa gider.

::: proposition prop:ppl-turn (Izgarada çeyrek dönüş)
$P = (p, q)$ bir nokta olsun, $u$ ve $v$ de sayılar olsun. $P$ etrafındaki çeyrek dönüş, $A = (p + u, q + v)$ noktasını $A' = (p - v, q + u)$ noktasına taşır.
:::

::: proof
$E = (p + u, q)$ olsun. $P$'den $A$'ya gitmek için önce $P$'den $E$'ye yatay olarak $u$ birim, sonra $E$'den $A$'ya düşey olarak $v$ birim ilerleyebiliriz. Dönme, $P, E, A$ yolunu aynı uzunluklara ve köşede aynı açıya sahip bir $P, E', A'$ yoluna taşır.

$P$'den $E$'ye yatay olarak, $u > 0$ ise $u$ birim sağa, $u < 0$ ise $-u$ birim sola gidilir. Dönme “sağa”yı “yukarı”ya, “sola”yı “aşağı”ya çevirir. Böylece $P$'den $E'$'ye düşey olarak $u$ birim gidilir: iki durumda da $E' = (p, q + u)$.

$E$'den $A$'ya düşey olarak, $v > 0$ ise $v$ birim yukarı, $v < 0$ ise $-v$ birim aşağı gidilir. Dönme “yukarı”yı “sola”, “aşağı”yı “sağa” çevirir. Böylece $E'$'den $A'$'ya yatay olarak $-v$ birim gidilir: iki durumda da $A' = (p - v, q + u)$. $u$ ya da $v$ sıfır olduğunda yolun bir parçası boştur ve aynı formül geçerlidir.
:::

@fig:ppl-turn, önermeyi $P = (2, 1)$, $u = 2$ ve $v = 4$ için gösteriyor. $PEA$ eğim üçgeni, kendisine eş olan $PE'A'$ üçgenine döner ve $A = (4, 5)$ noktası $A' = (-2, 3)$ noktasına taşınır.

::: figure fig:ppl-turn {fig=s14-ppl-turn width=0.6}
$P = (2, 1)$ etrafında bir çeyrek dönüş. Yatay değişimi 2, düşey değişimi 4 olan eğim üçgeni, düşey kenarı 2 ve sola doğru yatay kenarı 4 olan eş bir üçgene döner. $(4, 5)$ noktası $(-2, 3)$ noktasına taşınır ve iki uzun kenar arasındaki $P$ açısı dik açıdır.
:::

$PA$ doğrusunun eğimi $\frac{4}{2} = 2$'dir. Dönmüş $PA'$ doğrusunun eğimi $\frac{3 - 1}{-2 - 2} = \frac{2}{-4} = -\tfrac{1}{2}$'dir. Yeni eğim $-2$ değildir. $-\tfrac{1}{2}$'dir: kesir ters çevrilmiş ve işaret değiştirilmiştir.

## Çarpmaya göre tersinin ters işaretlisi

::: definition def:ppl-neg-recip (Çarpmaya göre tersinin ters işaretlisi) {lean="none: the school name for the number minus one over a, for a number a that is not zero"}
$a$, $a \neq 0$ olan bir sayı olsun. $a$ sayısının **çarpmaya göre tersinin ters işaretlisi** $-\tfrac{1}{a}$ sayısıdır.
:::

Bulmak için sayıyı çarpmaya göre tersini alır gibi ters çevirin ve işaretini değiştirin. Birkaç örnek:

1. 2'nin çarpmaya göre tersinin ters işaretlisi $-\tfrac{1}{2}$'dir.
2. $-\tfrac{3}{4}$'ün çarpmaya göre tersinin ters işaretlisi $\tfrac{4}{3}$'tür.
3. 1'in çarpmaya göre tersinin ters işaretlisi $-1$'dir, $-1$'inki ise 1'dir.
4. 0 sayısının çarpmaya göre tersinin ters işaretlisi yoktur, çünkü $\tfrac{1}{0}$ bir sayı değildir.

Bir sayının, çarpmaya göre tersinin ters işaretlisiyle çarpımı her zaman $-1$'dir, çünkü $a \times (-\tfrac{1}{a}) = -1$. Ayrıca $-\tfrac{1}{a}$ sayısının çarpmaya göre tersinin ters işaretlisi yine $a$'dır: kesri geri çeviririz ve işareti geri değiştiririz.

## Teorem

::: theorem thm:ppl-perp (Dik doğrular ve eğimler)
$L_1$ eğimi $m_1$ olan bir doğru, $L_2$ de eğimi $m_2$ olan bir doğru olsun. O zaman $L_1$ ve $L_2$ doğruları, ancak ve ancak şu eşitlik sağlanırsa diktir:
$$m_1 \times m_2 = -1.$$
Başka bir deyişle, $m_1 \neq 0$ iken doğrular ancak ve ancak $m_2$, $m_1$'in çarpmaya göre tersinin ters işaretlisi olduğunda diktir.
:::

::: proof
Önce iki yönde de doğruların kesiştiğini gösterelim. Dik doğrular, tanımları gereği kesişir. $m_1 \times m_2 = -1$ ise $m_1 \neq m_2$ olur, çünkü $m_1 \times m_1$ hiçbir zaman negatif değildir. Böylece doğrular @thm:ppl-parallel gereği kesişir. Kesiştikleri nokta $P = (p, q)$ olsun.

$A = (p + 1, q + m_1)$ noktası $L_1$ üzerindedir, çünkü $P$'den $A$'ya eğim $\frac{m_1}{1} = m_1$'dir. @prop:ppl-turn gereği $P$ etrafındaki çeyrek dönüş $A$'yı $A' = (p - m_1, q + 1)$ noktasına taşır. Dönme, $P$'den çıkıp $A$'dan geçen ışını $P$'den çıkıp $A'$'dan geçen ışına taşır, bu yüzden $APA'$ açısı dik açıdır. $K$, $P$ ve $A'$ noktalarından geçen doğru olsun. O zaman $K$, $L_1$'e $P$ noktasında diktir. S12 gereği $P$'den geçen ve $L_1$'e dik olan tam olarak bir doğru vardır. Yani $L_2$ ancak ve ancak $L_2 = K$ olduğunda $L_1$'e diktir.

Durum $m_1 = 0$. O zaman $A' = (p, q + 1)$ olur ve $K$, $P$'den geçen düşey doğrudur. $L_2$ doğrusunun eğimi vardır, yani düşey değildir ve $L_2 \neq K$. Böylece $L_2$, $L_1$'e dik değildir. Ayrıca $m_1 \times m_2 = 0 \neq -1$. Teoremin iki tarafı da yanlıştır.

Durum $m_1 \neq 0$. $K$'nin $P$'den $A'$'ya eğimi $\frac{(q + 1) - q}{(p - m_1) - p} = \frac{1}{-m_1} = -\tfrac{1}{m_1}$'dir. $L_2$ ve $K$ doğrularının ikisi de $P$'den geçer. Bölüm 4 gereği, ancak ve ancak eğimleri eşitse, yani $m_2 = -\tfrac{1}{m_1}$ ise aynı doğrudurlar. $m_1$ ile çarpın: bu, $m_1 \times m_2 = -1$ demektir. Böylece $L_2$ ancak ve ancak $m_1 \times m_2 = -1$ olduğunda $L_1$'e diktir.
:::

Teorem, eğimi olan doğruları ele alır. Yatay bir $y = k$ doğrusu ile düşey bir $x = h$ doğrusu da, iki eksen gibi, diktir. Teorem bunu söyleyemez, çünkü düşey doğrunun eğimi tanımsızdır.

## Teoremi kullanmak

::: example ex:ppl-perp (Doğrular dik mi?)
$y = 2x - 1$ ve $x + 2y = 8$ doğrularının dik olup olmadığına karar verin. @fig:ppl-perp iki doğruyu gösteriyor.

Adım 1. Birinci doğrunun eğimi 2'dir.

Adım 2. İkinci denklemi $y$ için çözün: $2y = -x + 8$, yani $y = -\tfrac{1}{2}x + 4$. Eğimi $-\tfrac{1}{2}$'dir.

Adım 3. Eğimleri çarpın: $2 \times (-\tfrac{1}{2}) = -1$.

Adım 4. @thm:ppl-perp gereği doğrular diktir. $2x - 1 = -\tfrac{1}{2}x + 4$ olduğunda kesişirler, yani $\tfrac{5}{2}x = 5$, buradan $x = 2$ ve $y = 3$.
:::

::: figure fig:ppl-perp {fig=s14-ppl-perp width=0.55}
$y = 2x - 1$ ve $y = -\tfrac{1}{2}x + 4$ doğruları $(2, 3)$ noktasında dik açıyla kesişir. 2 ve $-\tfrac{1}{2}$ olan eğimlerinin çarpımı $-1$'dir.
:::

Dik açıyı, S12'deki Pisagor bağıntısının karşıtıyla da kontrol edebiliriz. Kesişme noktası $P = (2, 3)$, birinci doğru üzerindeki $A = (3, 5)$ noktası ve ikinci doğru üzerindeki $B = (4, 2)$ noktasını alın. S12'deki koordinat düzleminde uzaklıkla $PA^{2} = 1^{2} + 2^{2} = 5$, $PB^{2} = 2^{2} + 1^{2} = 5$ ve $AB^{2} = 1^{2} + 3^{2} = 10$ bulunur. $5 + 5 = 10$ olduğundan $P$ açısı dik açıdır. İki farklı ispat aynı cevabı verir.

::: example ex:ppl-not-perp (Örnek olmayan bir durum)
$y = 2x$ ve $y = \tfrac{1}{2}x$ doğrularının ikisi de orijinden geçer. Eğimler birbirinin çarpmaya göre tersidir ama aynı işaretlidir ve çarpımları $2 \times \tfrac{1}{2} = 1$'dir, $-1$ değil. Yani doğrular dik değildir. İkisi de sağa doğru yükselir, bu yüzden aralarındaki açı dik açıdan küçüktür. $y = 2x$ ve $y = -2x$ doğruları da dik değildir: eğimlerinin çarpımı $-4$'tür.
:::

::: pitfall pit:ppl-half-rule (Kuralın yarısı)
Eğimi 3 olan bir doğruya dik bir doğru için Mai eğimi $-3$, Nam ise $\tfrac{1}{3}$ yazıyor. Her biri işin yarısını yaptı. Mai işareti değiştirdi ama sayıyı ters çevirmedi, Nam ters çevirdi ama işareti değiştirmedi. Doğru eğim $-\tfrac{1}{3}$'dir. Çarpımla kontrol edin: $3 \times (-3) = -9$ ve $3 \times \tfrac{1}{3} = 1$, ama $3 \times (-\tfrac{1}{3}) = -1$.
:::

::: check chk:ppl-perp
1. 5, $-\tfrac{2}{7}$, $\tfrac{1}{4}$ ve $-1$ sayılarının çarpmaya göre tersinin ters işaretlisini yazın.
2. $(1, 2)$ etrafındaki çeyrek dönüş $(4, 3)$ noktasını nereye taşır?
3. Şu doğrulardan hangileri $y = \tfrac{2}{3}x + 1$ doğrusuna diktir: $y = -\tfrac{2}{3}x$, $y = -\tfrac{3}{2}x + 5$, $y = \tfrac{3}{2}x - 1$, $3x + 2y = 4$?
4. “Eğimlerin çarpımı $-1$'dir” kuralı $y = 4$ ve $x = -1$ doğrularına neden uygulanmaz? Bu doğrular dik midir?
:::
