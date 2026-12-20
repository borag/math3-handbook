---
title: Yükseklikler ve Mordell teoremi
source: content/T4-elliptic-curves/04-mordell/index.md
source_hash: "552bf38f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kondüktörü 37 olan $y^2 + y = x^3 - x$ eğrisinde $P = (0, 0)$ noktasının katları $2P = (1, 0)$, $3P = (-1, -1)$ ve $4P = (2, -3)$ olur. Bunlar @ex:glaw-37a-multiples örneğinden ve @exr:glaw-37a-multiples alıştırmasından gelir. Katlar sonsuza kadar sürer: $5P = (\tfrac14, -\tfrac58)$, $6P = (6, 14)$, $7P = (-\tfrac59, \tfrac{8}{27})$. Noktalar eğrinin iki gerçek parçası arasında sıçrar (@fig:mord-opening).

::: figure fig:mord-opening {fig=t4-mord-opening width=0.95}
$y^2 + y = x^3 - x$ eğrisinde $P = (0, 0)$ noktasının $n \le 12$ için $nP$ katları, gerçek eğri üzerinde numaralanmış olarak. Solda: başlangıç noktası yakınındaki noktalar, oval ve dal üzerinde. Sağda: $6P = (6, 14)$ ve $10P = (\tfrac{161}{16}, -\tfrac{2065}{64})$ noktalarını gösteren daha geniş bir görünüm.
:::

Koordinatlar hızla büyür: $x(100P)$ değerinin kesir çizgisinin üstünde 222, altında 221 basamağı vardır. Bu sayıların büyüklüğü, bir noktanın *yüksekliği*dir; bu bölümün aracı budur.

Henri Poincaré 1901'de bir kübiğin sonlu sayıda rasyonel noktasının, kiriş ve teğetlerle diğer bütün noktaları verip vermediğini sordu. Louis Mordell 1922'de bunun doğru olduğunu ispatladı. Bölüm 2'nin diliyle, $E(\mathbb{Q})$ grubu sonlu üreteçlidir.

İspatın iki yarısı vardır: yüksekliklerle bir iniş ve $E(\mathbb{Q})/2E(\mathbb{Q})$ grubunun sonluluğu. İkinci yarı burada, mertebesi 2 olan rasyonel bir noktası bulunan eğriler için ispatlanır. Öbür eğriler için bir adım kaynak gösterilerek verilir.

Son kısım naif yüksekliği kanonik yüksekliğe çevirir. Kanonik yükseklik $E(\mathbb{Q})$ üzerinde bir kuadratik formdur. Kondüktörü 37 olan eğride $P = (0, 0)$ için değeri yaklaşık $0.0511$'dir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Mordell teoremini ifade etmek ve rankı ile burulma alt grubunu okumak;
- bir rasyonel sayının yüksekliğini ve bir noktanın naif yüksekliğini hesaplamak;
- iniş teoremini üç yükseklik özelliğinden ve $E(\mathbb{Q})/2E(\mathbb{Q})$ grubunun sonluluğundan ispatlamak;
- $y^2 = x^3 + ax^2 + bx$ eğrisinin 2-izojenisini ve $\alpha$ dönüşümünü kurmak ve rankı onunla sınırlamak;
- genel zayıf teoremin 2-burulma noktalarının cismi üzerinden nasıl ispatlandığını açıklamak;
- kanonik yüksekliği $h(2^nP)/4^n$ dizisinin limiti olarak hesaplamak.

## Ön koşullar

Bölüm 2'den grup işlemini (@thm:glaw-group-law), toplama formüllerini (@prop:glaw-formulas), bir doğru üzerindeki üç noktanın toplamının $O$ olduğunu (@exr:glaw-collinear-sum) ve izin verilebilir değişken dönüşümlerini (@def:glaw-change) bilmeniz gerekir. Bölüm 3'ten Nagell-Lutz teoremini (@thm:tors-nagell-lutz) ve paydaların biçimini (@lem:tors-denominators) bilmeniz gerekir. A3'ten sonlu üreteçli değişmeli grupları (@thm:fab-structure) bilmeniz gerekir. A5'ten iki polinomun resültantını (@def:splf-resultant) ve saf denklemleri (@thm:kumm-pure) bilmeniz gerekir. T1'den iniş ilkesini (@prop:dio-descent) bilmeniz gerekir.
