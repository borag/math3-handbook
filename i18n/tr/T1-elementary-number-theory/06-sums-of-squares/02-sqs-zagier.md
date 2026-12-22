---
title: Zagier'in tek cümlelik ispatı
source: content/T1-elementary-number-theory/06-sums-of-squares/02-sqs-zagier.md
source_hash: "d76b526c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1990'da Don Zagier, iki kare teoreminin tek cümlelik bir ispatını yayımladı [@zagier1990]. İspat $-1$'in karekökünü gerektirmez. Bir denklemin çözümlerini 2 modülünde sayar ve mertebesi iki olan dönüşümler hakkındaki basit bir olguya dayanır.

## İnvolüsyonlar ve sabit noktalar

Sonlu bir $S$ kümesinden kendisine giden bir $f$ dönüşümü, her $s$ için $f(f(s)) = s$ ise bu dönüşüme involüsyon denir. $f(s) = s$ olan bir nokta sabit noktadır. Diğer noktalar, $f(s) \neq s$ olan $\{s, f(s)\}$ çiftlerine ayrılır. Bu yüzden sabit noktaların sayısı $|S|$ ile aynı paritededir. Özellikle $|S|$ tek sayı ise $S$'nin her involüsyonunun bir sabit noktası vardır.

## Yel değirmeni kümesi

$p \equiv 1 \pmod 4$ olan bir asal $p$ sabitleyin ve şu kümeyi tanımlayın:
$$
S = \{ (x, y, z) : x, y, z \text{ pozitif tam sayılar}, \ x^2 + 4 y z = p \} .
$$
$x, y, z < p$ olduğundan $S$ kümesi sonludur. $(1, 1, (p - 1)/4)$ noktasını içerdiğinden boş değildir. $(x, y, z) \mapsto (x, z, y)$ yer değiştirmesi $S$'nin bir involüsyonudur ve sabit noktalarında $y = z$ olur, yani $p = x^2 + (2y)^2$ elde edilir. Bu yüzden $|S|$'nin tek sayı olduğunu göstermek yeterlidir. Bunun için Zagier ikinci bir involüsyon kullanır.

::: proposition prop:sqs-zagier-involution (Zagier'in involüsyonu)
Şu dönüşüm $S$'nin bir involüsyonudur ve tek bir sabit noktası, $(1, 1, (p - 1)/4)$ noktası vardır:
$$
\iota(x, y, z) = \begin{cases} (x + 2z, \ z, \ y - x - z) & \text{eğer } x < y - z, \\ (2y - x, \ y, \ x - y + z) & \text{eğer } y - z < x < 2y, \\ (x - 2y, \ x - y + z, \ y) & \text{eğer } x > 2y \end{cases}
$$
:::

::: proof
Önce üç durumun $S$'yi kapsadığını görelim. $x = y - z$ ise $p = (y - z)^2 + 4yz = (y + z)^2$ bir kare olur. $x = 2y$ ise $p = 4y(y + z)$ çift olur. $p \equiv 1 \pmod 4$ olan bir asal için bunların hiçbiri olamaz.

Sonra $\iota$'nın $S$'yi $S$'ye götürdüğünü gösterelim. Birinci durumda $(x + 2z)^2 + 4z(y - x - z) = x^2 + 4yz$ olur ve $y - x - z > 0$ olduğundan yeni koordinatlar pozitiftir. Diğer iki durum aynı türden birer kontroldür. Üç durumun doğrudan kontrolü $\iota(\iota(s)) = s$ olduğunu gösterir (@exr:sqs-zagier).

Son olarak sabit noktalara bakalım. Birinci durumda yeni $x$ daha büyüktür, üçüncü durumda daha küçüktür. Bu yüzden bir sabit nokta ikinci durumdadır ve orada $2y - x = x$ demek $x = y$ demektir. O zaman $p = x^2 + 4xz = x(x + 4z)$ olur. $p$ asal ve $x < x + 4z$ olduğundan $x = 1$ bulunur, dolayısıyla $y = 1$ ve $z = (p - 1)/4$ olur.
:::

Şimdi @thm:sqs-two-squares-prime teoreminin tek satırlık ispatı gelir. $\iota$ involüsyonunun yalnızca bir sabit noktası vardır, bu yüzden $|S|$ tek sayıdır. O zaman yer değiştirmenin de bir sabit noktası vardır ve bu, $p = x^2 + (2y)^2$ verir.

@fig:sqs-zagier-windmill içindeki resim, $S$'ye neden yel değirmeni kümesi dendiğini gösterir. $x^2 + 4yz$ sayısı, kenarı $x$ olan bir karenin ve onu bir yel değirmeninin kanatları gibi çevreleyen dört $y \times z$ dikdörtgenin alanıdır. $\iota$ dönüşümü yel değirmeninin dış çizgisini korur ve merkezdeki kareyi onun içinde yeniden çizer. Zagier, ispatın Heath-Brown'un bir argümanının sadeleştirilmiş hâli olduğunu belirtir [@zagier1990].

::: figure fig:sqs-zagier-windmill {fig=t1-sqs-zagier-windmill width=0.95}
$p = 13$ için $S$'nin üç noktası. Her biri kenarı $x$ olan bir kare (turuncu) ve dört $y \times z$ dikdörtgen (mavi) olarak çizilmiştir. (a) $(1, 1, 3)$ sabit noktası. (b) ve (c) $(1, 3, 1)$ ve $(3, 1, 1)$ noktalarının dış çizgisi aynıdır ve $\iota$ onları birbiriyle değiştirir. Yer değiştirme $(3, 1, 1)$ noktasını sabit tutar ve bu, $13 = 3^2 + 2^2$ verir.
:::

İspat bir çözümün var olduğunu gösterir ama onu hızlı bulmaz. İki involüsyon sırayla yinelenirse yer değiştirmenin sabit noktasına gerçekten ulaşılır, hem de en çok $|S|$ adımda.
