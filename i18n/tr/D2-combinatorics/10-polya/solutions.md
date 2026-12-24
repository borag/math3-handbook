---
title: Çözümler
source: content/D2-combinatorics/10-polya/solutions.md
source_hash: "cc08a8ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pol-groups
1. $\rho^3 \rho^3 = \rho^6 = \rho^0$, yani küme çarpıma göre kapalıdır ve her eleman kendisinin tersidir. $001001$ kelimesinin yörüngesi $\{001001, 100100, 010010\}$ kümesidir ve sabitleyeni $\{\rho^0, \rho^3\}$ kümesidir. Gerçekten de $3 \cdot 2 = 6$.
2. Yörünge $\{0110, 0011, 1001, 1100\}$ kümesidir ve sabitleyen $\{e, \tau_3\}$ kümesidir. Burada $\tau_3$, $0, 3$ yerlerini ve $1, 2$ yerlerini birbiriyle değiştirir. Gerçekten de $4 \cdot 2 = 8 = \lvert D_4 \rvert$.
3. Bir dönme bir yüzü 4 yüzün her birine götürebilir ve 3 dönme bir yüzü yerinde bırakır. Bu yüzden $4 \cdot 3 = 12$ dönme vardır.
:::

::: answer chk:pol-burnside
1. $N_3(4) = (81 + 9 + 2 \cdot 3)/4 = 24$.
2. @eq:pol-bracelets gereğince $\frac{1}{2} \cdot 8 + \frac{1}{2} \cdot 2^3 = 8$ bulunur. Bu, $N_2(5) = (32 + 4 \cdot 2)/5 = 8$ ile aynıdır.
3. Her biri 3 yerden oluşan $\gcd(8, 12) = 4$ devir vardır, bu yüzden çevirme $2^4 = 16$ kelimeyi sabitler.
:::

::: answer chk:pol-cycle-index
1. $Z(C_6) = \frac{1}{6} (p_1^6 + p_2^3 + 2 p_3^2 + 2 p_6)$ ve $Z(D_6) = \frac{1}{2} Z(C_6) + \frac{1}{4} (p_2^3 + p_1^2 p_2^2)$.
2. Devir tipi $m = (0, 1, 1, 0, 0)$ ve $z_m = 2 \cdot 3 = 6$ olur, yani böyle $120/6 = 20$ permütasyon vardır.
3. $\frac{1}{24} (3^8 + 6 \cdot 3^2 + 3 \cdot 3^4 + 8 \cdot 3^4 + 6 \cdot 3^4) = \frac{7992}{24} = 333$.
:::

::: answer chk:pol-polya
1. $\frac{1}{3} \bigl( (b + w)^3 + 2 (b^3 + w^3) \bigr) = b^3 + b^2 w + b w^2 + w^3$. $0$ beyaz ve $1$ siyah olmak üzere, terimlere $w^3$'ten $b^3$'e doğru karşılık gelen kolyeler $000$, $001$, $011$ ve $111$'dir.
2. $b^3 w^3$'ün katsayısı 2'dir. Üç siyah yüz ya bir köşede buluşur ya da ikisi karşılıklıdır ve üçüncüsü onları birleştirir; bu, küpün çevresinde bir banttır.
3. Terim terim: $70 + 6 \cdot 2 + 3 \cdot 6 + 8 \cdot 4 + 6 \cdot 6 = 168$ ve $168/24 = 7$.
:::

::: answer chk:pol-graphs
1. $\{4, 5\}$ ikilisi sabittir, $\{1, 2\}, \{2, 3\}, \{1, 3\}$ ikilileri bir 3-devir oluşturur ve her devirden birer köşe içeren 6 ikili tek bir 6-devir oluşturur.
2. $y^3$'ün katsayısı: $(1 + y)^6$ içinden $20$, $9 (1 + y)^2 (1 + y^2)^2$ içinden $9 \cdot 4$, $8 (1 + y^3)^2$ içinden $8 \cdot 2$ ve son terimden $0$. Böylece $(20 + 36 + 16)/24 = 3$ bulunur.
3. $(1 - x)^{-1} (1 - x^2)^{-1} (1 - x^3)^{-2}$ ifadesinde $x^4$ katsayısı 5'tir, bu yüzden $c_4 = 11 - 5 = 6$ olur: yol, yıldız, 4-döngü, bir sarkan ayrıtı olan üçgen, bir köşegenli 4-döngü ve $K_4$.
:::

::: answer chk:pol-trees
1. $1 + p_1 t + \frac{1}{2} (p_1^2 + p_2) t^2 + \frac{1}{6} (p_1^3 + 3 p_1 p_2 + 2 p_3) t^3 + \dots$ ve son katsayı $Z(S_3)$'tür.
2. $R = 1 + x + x^2 + 2 x^3 + \dots$ için $R^3$, $R(x) R(x^2)$ ve $R(x^3)$ ifadelerinde $x^3$ katsayıları $13$, $3$ ve $1$'dir. Böylece $r_4 = (13 + 9 + 2)/6 = 4$ olur. Bunlar dört bütil radikalidir. Serbest bağ, 4 atomlu bir zincirin ucunda ya da ikinci atomunda, ya da dallanmış bir zincirin ucunda ya da merkezindedir.
3. İşaretli alkanlar 4, radikal çiftleri 3 ve eşit çiftler 1 verir, bu yüzden $a_4 = 4 - (3 - 1) = 2$.
:::

## Alıştırmalar

::: solution exr:pol-fixed-points
1. $\rho^r$'nin uzunluğu $8/\gcd(r, 8)$ olan $\gcd(r, 8)$ devri vardır. Bu yüzden $\rho^0$ 256 kelimeyi, $\rho^4$ 16 kelimeyi, $\rho^2$ ile $\rho^6$'nın her biri 4 kelimeyi, $r$'si tek sayı olan dört çevirmenin her biri de 2 kelimeyi sabitler.
2. $(256 + 16 + 2 \cdot 4 + 4 \cdot 2)/8 = 288/8 = 36$. @eq:pol-necklaces da $(256 + 2^4 + 2 \cdot 2^2 + 4 \cdot 2)/8 = 36$ verir.
3. Çift indisli $\rho^0, \rho^2, \rho^4, \rho^6$ çevirmeleri. Yörünge $\{01010101, 10101010\}$ kümesidir ve $2 \cdot 4 = 8$.
:::

::: solution exr:pol-necklaces-five
1. $(3^5 + 4 \cdot 3)/5 = 51$.
2. $\frac{1}{5} (p_1^5 + 4 p_5)$ içinde $r^2 b^2 g$ katsayısı $\frac{1}{5} \cdot \frac{5!}{2! \, 2! \, 1!} = 6$'dır. Doğrudan: $e$ dışındaki bir çevirmenin 5 yerlik tek bir devri vardır, bu yüzden yalnızca tek renkli kelimeleri sabitler. Böylece 30 kelimenin her biri 5 elemanlı bir yörüngede yer alır ve $30/5 = 6$ yörünge vardır.
3. İkisi de $3, 6, 11, 24, 51, 130, 315$ verir.
:::

::: solution exr:pol-bracelets-four
1. Bilezikler: $Z(D_4)$'ün $k = 3$ için değeri $(81 + 6 + 27 + 54)/8 = 21$'dir. Kolyeler: $(81 + 9 + 2 \cdot 3)/4 = 24$.
2. Her $a$ rengi ve diğer iki $c, c'$ rengi için $a a c c'$ ve $a a c' c$ kolyeleri birbirinin ayna görüntüsüdür ve biri ötekinin bir çevirmesi değildir. Bunlar 3 çifttir.
3. @eq:pol-necklaces ve @eq:pol-bracelets gereğince $n = 1, \dots, 5$ için iki sayım da $2, 3, 4, 6, 8$ olur. Bir bilezik ya bir kolyedir ya da iki kolyenin birleşimidir; sayımlar eşit olduğuna göre bilezik her zaman tek bir kolyedir.
:::

::: solution exr:pol-tetrahedron
1. Bir yüzün yörüngesi 4 yüzden oluşur ve 3 dönme bir yüzü yerinde bırakır, bu yüzden 12 dönme vardır. Listede $1 + 8 + 3 = 12$ dönme vardır, yani liste tamdır.
2. Köşelerde: $\frac{1}{12} (p_1^4 + 8 p_1 p_3 + 3 p_2^2)$. Ayrıtlarda: üçte bir dönme ayrıtları iki 3-devir hâlinde hareket ettirir; yarım dönme eksenindeki iki ayrıtı sabitler ve diğer dördünün yerlerini çiftler hâlinde değiştirir. Böylece $\frac{1}{12} (p_1^6 + 8 p_3^2 + 3 p_1^2 p_2^2)$ bulunur.
3. Köşeler: $(16 + 32 + 12)/12 = 5$, envanter $b^4 + b^3 w + b^2 w^2 + b w^3 + w^4$. Ayrıtlar: $(64 + 32 + 48)/12 = 12$.
:::

::: solution exr:pol-square-edges
1. Birim eleman $p_1^4$, çeyrek dönmeler $p_4$ ve yarım dönme $p_2^2$ verir. Bir köşegene göre yansıma kenarların yerlerini iki çift hâlinde değiştirir: $p_2^2$. İki karşılıklı kenarın orta noktalarından geçen doğruya göre yansıma bu iki kenarı sabitler ve diğer ikisinin yerini değiştirir: $p_1^2 p_2$.
2. Toplam $p_1^4 + 2 p_4 + 3 p_2^2 + 2 p_1^2 p_2$ olur ve 8'e bölünür. Köşelerde köşegen yansımaları $p_1^2 p_2$, diğerleri $p_2^2$ vermişti.
3. İki sayım, $p_j = k$ yazıldığında aynı polinomdur.
:::

::: solution exr:pol-graphs-four
1. Bir transpozisyon kendi içindeki ikiliyi ve iki sabit noktasının ikilisini sabitler, diğer 4 ikiliyi iki 2-devir hâlinde hareket ettirir. İki ayrık transpozisyon kendi içlerindeki ikilileri sabitler ve aralarında $2 \binom{2}{2} = 2$ tane uzunluğu 2 olan devir verir. Bir 3-devir, içinde bir 3-devir ve sabit noktayla uzunluğu 3 olan bir devir verir. Bir 4-devir bir 4-devir ve bir 2-devir verir. Devir tiplerindeki permütasyon sayıları $1, 6, 3, 8, 6$ ile @eq:pol-pairs-4 eşitliği elde edilir.
2. $\frac{1}{24} \bigl( (1 + y)^6 + 9 (1 + y)^2 (1 + y^2)^2 + 8 (1 + y^3)^2 + 6 (1 + y^2)(1 + y^4) \bigr) = 1 + y + 2 y^2 + 3 y^3 + 2 y^4 + y^5 + y^6$.
3. $S_6$ 6 ikiliyi $720$ biçimde permüte eder, oysa ikili grubun yalnızca $24$ elemanı vardır. $S_6$ altında iki ikili kümesi aynı büyüklükteyse denktir; bu yüzden sınıflar 7 olası büyüklüğe karşılık gelir.
:::

::: solution exr:pol-congruences
1. Toplam $n N_k(n)$'dir ve $N_k(n)$ bir tam sayıdır.
2. Toplam $n M_k(n)$'dir ve $M_k(n)$, @thm:mob-lyndon-count gereğince Lyndon kelimelerini sayar.
3. $p^2$'nin $\mu(d) \ne 0$ olan bölenleri $1$ ve $p$'dir, bu yüzden toplam $k^{p^2} - k^p$ olur.
4. $\varphi(1), \varphi(2), \varphi(3), \varphi(6) = 1, 1, 2, 2$ ile madde 1'deki toplam $k^6 + k^3 + 2 k^2 + 2 k$ olur.
:::

::: solution exr:pol-graph-counts
1. Oran $n = 10$ için yaklaşık $1.238$, $n = 11$ için $1.129$ ve $n = 12$ için $1.072$'dir.
2. İkisi de $0, \dots, 10$ ayrıt için $1, 1, 2, 4, 6, 6, 6, 4, 2, 1, 1$ verir.
3. $c_1, \dots, c_4 = 1, 1, 2, 6$ ile $\prod_{n \le 4} (1 - x^n)^{-c_n}$ ifadesinde $x^5$ katsayısı 13'tür. $(1 - x^5)^{-c_5}$ çarpanı $c_5$ ekler, bu yüzden $c_5 = 34 - 13 = 21$.
:::

::: hint exr:pol-polya-second-proof
Noktaların bir permütasyonu her rengin nokta sayısını korur. Madde 2'de, $g$ ile sabit kalan bir boyama her devre bir renk verir ve açılmış çarpımda seçimin tek terimlisi onun ağırlığıdır. Madde 3'te $Y_a$ için sayımı $y_1^{a_1} \cdots y_k^{a_k}$ ile çarpın ve $a$ üzerinden toplayın.
:::

::: hint exr:pol-pairs-five
$S_5$'in devir tipleri şu terimleri verir. $1^5$, $p_1^{10}$ verir (1 permütasyon); $2\,1^3$, $p_1^4 p_2^3$ verir (10); $2^2\,1$, $p_1^2 p_2^4$ verir (15); $3\,1^2$, $p_1 p_3^3$ verir (20); $3\,2$, $p_1 p_3 p_6$ verir (20); $4\,1$, $p_2 p_4^2$ verir (30); $5$, $p_5^2$ verir (24). $p_k = 2$ için toplam $4080/120 = 34$ olur.
:::

::: hint exr:pol-cube-colours
Madde 1, 57 ve 240 verir. Madde 2'de bir çeyrek dönme de bir ayrıt ekseni etrafındaki yarım dönme de $k^3$ verir ve sonucun tam sayı olması sayımdan çıkar. Madde 3'te $y_1 \cdots y_6$'nın katsayısı yalnızca $p_1^6$'dan gelir ve $6!/24 = 30$'dur. Madde 4, $168/24 = 7$ verir.
:::

::: hint exr:pol-necklaces-ones
@prop:pol-cyclic-cycle-index içinde $p_d = 1 + y^d$ yazın. $(1 + y^d)^{n/d}$ içinde $y^j$ katsayısı, $d \mid j$ ise $\binom{n/d}{j/d}$, değilse 0'dır. $n = 6$ ve $j = 3$ için toplam $(20 + 2 \cdot 2)/6 = 4$ olur: $000111$, $001011$, $001101$ ve $010101$. $\gcd(n, j) = 1$ ise $e$ dışındaki hiçbir çevirme, $j$ siyah boncuklu bir kelimeyi sabitlemez. $n = 2j + 1$ için sayı $C_j$ Catalan sayısıdır.
:::

::: hint exr:pol-alcohols
Kökün üç serbest bağı, $\mathcal{R}$ nesnelerinden oluşan 3 elemanlı bir çoklu kümedir ve hidrojen atomu büyüklüğü 0 olan nesnedir. Değerler $1, 1, 2, 4, 8, 17$'dir. 8 pentil radikali: 5'lik zincirden 3, 2-metilbütandan 4 ve neopentandan 1. Madde 4'te karbon atomları bir zincir oluşturur ve serbest bağ atomlarından birindedir, bu yüzden böyle $\lceil n/2 \rceil$ radikal vardır.
:::

::: hint exr:pol-frobenius
Madde 1'de $(g, g)$, $(x, x')$ ikilisini ancak ve ancak $g$ ikisini de sabitliyorsa sabitler, bu yüzden $g$, $\operatorname{fix}(g)^2$ ikiliyi sabitler. $(x, x)$ köşegen ikilileri en az bir yörünge oluşturur ve farklı noktaların ikilileri en az bir yörünge daha oluşturur. $C_n$ için yalnızca $e$'nin sabit noktaları vardır ve $\operatorname{fix}(g)^2$ ortalaması $n^2/n = n$'dir. Madde 4'te $\operatorname{fix}(g)$'nin ortalaması @thm:pol-burnside gereğince 1'dir.
:::

::: hint exr:pol-redfield
$h f = f g$ olan bir eşleme, $g$'nin her devrini $h$'nin aynı uzunluktaki bir devirine götürür. Eşleme, görüntü devri ve her devrin bir noktasının görüntüsüyle belirlenir. @thm:pol-burnside teoremini $\lvert G \rvert \lvert H \rvert$ elemanlı $G \times H$ grubuna uygulayın. $C_3$ için formül $6 \cdot \frac{1}{9} + 3 \cdot \frac{4}{9} = 2$ verir: $\{0, 1, 2\}$ kümesinin çevirmeleri ve yansımaları.
:::

::: hint exr:pol-polya-trees
$n$ köşeli bir düzlem ağacı sırasını unutunca köklü bir ağaç verir ve her köklü ağaç bu yolla elde edilir. Madde 2 için $h_n \ge n^{n-1}/n!$ ve Stirling formülüyle $n^{n-1}/n!$, $e^n$ gibi büyür. $h_{n+1}/h_n$ oranları $1/\rho$ değerine aşağıdan, $1/n$ mertebesinde bir hatayla yaklaşır ve $n^{-3/2}$ ile oran $\rho^{-1} (1 - 3/(2n) + \dots)$ olur.
:::

::: hint exr:pol-cayley-isomers
En az 3 köşeli bir ağacın bütün yapraklarını silmek her en büyük uzaklığı 1 azaltır ve merkezi korur. Merkezi bir köşe olan ağaç, en az ikisi en büyük yüksekliğe ulaşan radikallerin bir çoklu kümesidir; merkezi bir ayrıt olan ağaç ise eşit yükseklikte bir radikal çiftidir. $\mathrm{C}_8 \mathrm{H}_{18}$ için 18 izomer vardır ve derecesi en çok 3 olan 8 köşeli 11 ağaç vardır, bu yüzden 7 tanesinde 4 karbon komşusu olan bir karbon atomu bulunur.
:::
