---
title: 25 nokta üzerinde iki grup
source: content/A15-finite-group-theory/10-onan-scott/01-onan-opening.md
source_hash: "0abc2b81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısmın noktaları, $i, j \in \{0, 1, 2, 3, 4\}$ olmak üzere kare bir tahtanın 25 $(i, j)$ hücresidir. @fig:onan-opening içindeki iki grupla tanışıyor ve bu kadar farklı olmalarının nedenini arıyoruz.

## Satırların ve sütunların grubu

Bir $(a, b) \in S_5 \times S_5$ ikilisi $(i, j)$ hücresini $(a(i), b(j))$'ye gönderir. $s$ yansıması $(i, j)$'yi $(j, i)$'ye gönderir. Bu permütasyonlar birlikte bir $G_1$ grubu oluşturur. Bu, @def:sdp-wreath tanımındaki $S_5 \wr S_2$ [[wreath-product|çelenk çarpımıdır]] ve $2 \cdot 120^2 = 28\,800$ elemanı vardır.

*$G_1$ ilkeldir.* Geçişlidir. $B$, $(0, 0)$'ı ve başka bir $(i, j)$ hücresini içeren bir blok olsun. $s$ yansıması $(0, 0)$'ı sabit bırakır, bu yüzden $sB = B$'dir ve $i \ne 0$ olduğunu varsayabiliriz. $i' \notin \{0, i\}$ alın ve $a$, $(0\ i')$ transpozisyonu olsun. O zaman $(a, 1)$, $(i, j) \in B$'yi sabit bırakır, bu yüzden $B$'yi $B$'ye gönderir ve $(i', 0) \in B$ olur. $S_5 \times 1$'in $(0, 0)$'ı sabit bırakan elemanları $(i', 0)$'ı $r \ne 0$ olan her $(r, 0)$'a götürür. Demek ki $B$ bütün $r$'ler için $(r, 0)$ hücrelerini, yansıma sayesinde de bütün $(0, r)$ hücrelerini içerir. Şimdi $a \in S_5$ herhangi bir eleman olsun. $(0, 0)$ ve $(a(0), 0)$ $B$'de olduğundan $(a, 1)$ elemanı $B$'yi $B$'ye gönderir. $(0, r)$'yi $(a(0), r)$'ye gönderir. Demek ki $B$ bütün tahtadır.

## Afin dönüşümlerin grubu

Şimdi $(i, j)$'yi $V = \mathbb{F}_5^2$'nin bir vektörü olarak okuyun. $A \in \mathrm{GL}_2(5)$ ve $b \in V$ olan $v \mapsto Av + b$ dönüşümleri $G_2 = \mathrm{AGL}_2(5)$ grubunu oluşturur. $(25 - 1)(25 - 5) = 480$ matris vardır, bu yüzden $G_2$'nin $25 \cdot 480 = 12\,000$ elemanı vardır. Boyutu 1 olan hiçbir alt uzayı $\mathrm{GL}_2(5)$'in tamamı kendisine göndermez. Demek ki $G_2$, @thm:prim-affine gereğince ilkeldir.

İki gruptan hiçbiri gizli bir biçimde öbürünün bir parçası değildir. 12 000 mertebesi 28 800'ü bölmez, bu yüzden $G_2$, $G_1$'in bir alt grubuna izomorf değildir. Öbür yön olanaksızdır, çünkü $G_1$ daha büyüktür.

## İki kaide

Bölüm 1 bize minimal normal alt gruplara bakmamızı söyler. $G_2$'de ötelemeler, mertebesi 25 olan değişmeli bir $V$ normal alt grubu oluşturur. Bu düzenlidir ve @thm:prim-two-minimal gereğince tek minimal normal alt gruptur.

$G_1$'de $N = A_5 \times A_5$ grubu normaldir. İki çarpanı basittir ve $s$ bunların yerlerini değiştirir. $G_1$'in $N$ içindeki bir normal alt grubu $N$'nin de bir normal alt grubudur, bu yüzden $1$, bir çarpan ya da $N$'dir ve $s$ çarpanları dışlar. Demek ki $N$, mertebesi 3600 olan bir minimal normal alt gruptur. Düzenli değildir ve @thm:prim-two-minimal gereğince tek minimal normal alt gruptur. $(0, 0)$'ın $N$ içindeki sabitleyeni, 144 elemanlı $A_4 \times A_4$'tür.

| | $G_1$ | $G_2$ |
| --- | --- | --- |
| mertebe | 28 800 | 12 000 |
| kaide | $A_5 \times A_5$, değişmeli değil | $(\mathbb{Z}/5)^2$, değişmeli |
| kaidenin mertebesi | 3600 | 25 |
| bir noktanın kaidedeki sabitleyeni | $A_4 \times A_4$ | $1$ |
| rank | 3 | 2 |

Rank, bir nokta sabitleyeninin yörüngelerinin sayısıdır. $(0, 0)$'ın $G_1$ içindeki sabitleyeninin yörüngeleri $\{(0, 0)\}$, 0. satırdaki ya da 0. sütundaki öbür 8 hücre ve geriye kalan 16 hücredir. $G_2$ içindeki sabitleyen, $0$'dan farklı her vektörü $0$'dan farklı her vektöre götürür.

## Derecesi 25 olan bütün ilkel gruplar

Derecesi 25 olan 28 ilkel grup vardır [@coutts2011; @oeisa000019]. Burada ve bütün bölümde iki permütasyon grubunu, yalnızca noktaların adları farklıysa, bir kez sayarız. Bunu tam olarak söylemek için $G \le \operatorname{Sym}(X)$ ve $H \le \operatorname{Sym}(Y)$ olsun. $fGf^{-1} = H$ olan birebir örten bir $f \colon X \to Y$ dönüşümü varsa iki grup *permütasyon izomorftur*. $X = Y$ için bu, $G$ ile $H$'nin $\operatorname{Sym}(X)$'te eşlenik olduğu anlamına gelir.

Bu bölümün programlarının `TestPlane` testi, $\mathrm{GL}_2(5)$'in alt gruplarını eşlenik olma farkıyla listeler. 22 indirgenemez alt grup bulur, dolayısıyla 22 ilkel grubun kaidesi $(\mathbb{Z}/5)^2$'dir. Dört ilkel grubun kaidesi, $G_1$'in etkisindeki $A_5 \times A_5$'tir, bkz. @exr:onan-socle-five. Öbür ikisi $A_{25}$ ve $S_{25}$'tir. Bu $22 + 4 + 2 = 28$ verir ve yayımlanmış sayıyla aynıdır.

Demek ki 25 derecesi üç tür ilkel grup gösterir:

1. $G_2$'deki gibi kaide değişmeli ve düzenlidir.
2. $A_{25}$ ve $S_{25}$'teki gibi kaide, değişmeli olmayan bir basit gruptur.
3. $G_1$'deki gibi kaide, değişmeli olmayan birkaç basit grubun çarpımıdır. Noktalar bir kare ya da daha yüksek boyutlu bir küp oluşturur ve kaide her koordinat üzerinde etki eder.

Hepsi bu mu? Hayır. $A_5 \times A_5$ grubu, @ex:prim-two-minimal gereğince, $A_5$'in 60 elemanı üzerinde $(a, b)x = axb^{-1}$ ile ilkel olarak etki eder. Noktalar bir kare oluşturmaz, çünkü 60 bir tam kare değildir. Demek ki değişmeli olmayan birkaç çarpanı olan bir kaide farklı biçimlerde etki edebilir. Fark, bir noktanın kaidedeki $N_x$ sabitleyeninde olmalıdır. Bu, birinci örnekte $A_4 \times A_4$'tür, ikincisinde ise $A_5$'in, iki çarpan boyunca çapraz duran bir kopyasıdır. Sonraki kısımlarda $N_x$ için bütün olanakları buluyoruz.

::: check chk:onan-opening
1. Yansıma olmadan $S_5 \times S_5$ grubu 25 hücre üzerinde ilkel midir? Değilse bir blok verin.
2. Derecesi 25 olan ilkel bir grubun mertebesi 1200'dür. Kaidesi $A_5 \times A_5$ olabilir mi?
3. Hangi $n \le 30$ sayıları, kaidesi değişmeli olan ilkel bir grubun derecesidir?
:::
