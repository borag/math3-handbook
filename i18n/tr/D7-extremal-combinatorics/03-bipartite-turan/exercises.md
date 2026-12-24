---
title: Alıştırmalar
source: content/D7-extremal-combinatorics/03-bipartite-turan/exercises.md
source_hash: "7b77fa23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:zara-four {level=1}
1. 4 satırı, 4 sütunu ve 9 tane 1'i olan, dikdörtgen içermeyen bir matris yazın.
2. Böyle her matrisin sütunlarında, bir sırayla, 3, 2, 2, 2 tane 1 bulunduğunu gösterin.
3. Böyle bütün matrislerin, satırların ve sütunların sırası farkıyla eşit olduğunu gösterin.
:::

::: exercise exr:zara-thirteen {level=1}
1. @thm:zara-kst-matrix, $z(13, 13; 2, 2)$ için hangi üst sınırı verir? Bunu @thm:zara-reiman ile elde edilen sınırla karşılaştırın.
2. @thm:zara-kst-matrix, $z(13, 13; 3, 3)$ için hangi üst sınırı verir?
:::

::: exercise exr:zara-squares-seven {level=1}
1. 7 modunda sıfırdan farklı kareleri ve karesel kalan olmayanları listeleyin.
2. 49 elemanlı $\mathbb{F}_7[\sqrt 3]$ cisminde $(2 + \sqrt 3)(1 + 2 \sqrt 3)$ çarpımını ve $2 + \sqrt 3$ elemanının tersini hesaplayın. Çarpımı norm ile kontrol edin.
3. @sec:zara-norm-graph kısmındaki inşada $d = 2$ değerini $p = 7$ için aldığımızı varsayalım. Sıfır olmayan ve çarpımları sıfır olan iki eleman bulun.
:::

::: exercise exr:zara-norm-nine {level=1}
$\mathbb{F}_3[\sqrt 2]$ içinde çalışın.

1. $1 + 2 \sqrt 2$ elemanının normunu ve tersini hesaplayın.
2. $1 + \sqrt 2$ elemanının sekizinciye kadar kuvvetlerini hesaplayın. Hangi elemanlar ortaya çıkar?
:::

::: exercise exr:zara-six {level=2}
$z(6, 6; 2, 2) = 16$ olduğunu ispatlayın. Alt sınır için Fano düzleminden bir nokta ve bir doğru silin.
:::

::: exercise exr:zara-order-three {level=2}
1. Mertebesi $q$ olan bir projektif düzlemde her noktanın tam $q + 1$ doğru üzerinde olduğunu ve farklı iki doğrunun tek bir noktada kesiştiğini ispatlayın.
2. $0, 1, \dots, 12$ noktalarını ve her $i$ için, sayılar 13 modunda olmak üzere, $\{i, i + 1, i + 3, i + 9\}$ kümesini alın. Bu 13 kümenin, mertebesi 3 olan bir projektif düzlemin doğruları olduğunu ispatlayın. Geliş matrisinde kaç tane 1 vardır?
3. Buradan $z(12, 12; 2, 2) \ge 45$ olduğunu çıkarın.
:::

::: exercise exr:zara-k23 {level=2}
1. $G$, $n \ge 1$ köşeli ve $K_{2,3}$ içermeyen bir çizge olsun. Her köşenin komşu ikililerini sayın ve $e(G) \le \frac{n}{4} \left( 1 + \sqrt{8n - 7} \right)$ olduğunu ispatlayın.
2. Kale çizgesinin köşeleri, 4'e 4'lük bir tahtanın 16 hücresidir. İki hücre aynı satırda ya da aynı sütundaysa komşudur. Bu çizgenin ve $K_4$ çizgesinin sınıra ulaştığını gösterin.
:::

::: exercise exr:zara-paths {level=2}
$k \ge 1$ olsun. $n$ köşeli ve $k$ ayrıtlı yol içermeyen bir çizgenin en çok $\frac{(k - 1) n}{2}$ ayrıtı olduğunu ispatlayın. $k$, $n$'yi bölüyorsa eşitliğin en az bir çizge için sağlandığını gösterin. $n$ üzerinde tümevarım kullanın ve dereceleri büyük olan bağlantılı bir çizgede bir en uzun yolu bir döngüye kapatın.
:::

::: exercise exr:zara-trees {level=2}
$T$, $k \ge 2$ ayrıtlı bir ağaç olsun.

1. Her köşesinin derecesi en az $k$ olan her çizgenin $T$'yi içerdiğini ispatlayın.
2. Buradan her $n \ge 1$ için $\operatorname{ex}(n, T) < (k - 1) n$ olduğunu çıkarın.
3. Madde 1'de derecenin en az $k - 1$ olmasının yetmediğini gösterin.
:::

::: exercise exr:zara-loops {level=2}
$p$, tek sayı olan bir asal olsun. Norm çizgesinin bir $(A, a)$ köşesi için $N(A + A) = a^2$ ise bu köşenin bir ilmeği vardır deriz.

1. Tam $p^2 - 1$ köşenin ilmeği olduğunu gösterin.
2. Buradan norm çizgesinin $\frac{1}{2} (p^2 - 1)(p^3 - p^2 - 1)$ ayrıtı olduğunu çıkarın. @ex:zara-norm-three içindeki sayıları $p = 3$ ve $p = 7$ için kontrol edin.
:::

::: exercise exr:zara-eight-cycle {level=2}
$k \ge 2$ olsun ve $p$ bir asal olsun.

1. $z \ne w$, $\mathbb{F}_p$ içinde olsun ve $s, t \in \mathbb{F}_p$ 0'dan farklı olsun. $0$, $t \, \gamma(z)$, $t \, \gamma(z) + s \, \gamma(w)$ ve $s \, \gamma(w)$ noktalarının, $W_k(p)$ içindeki bir $C_8$ döngüsünün noktaları olduğunu gösterin.
2. $k \ge 4$ olsun. $W_k(p)$ içindeki her $C_8$ döngüsünün, 0 yerine herhangi bir $x$ noktasında bir köşesi olan böyle bir paralelkenardan geldiğini gösterin. Buradan $W_k(p)$ içinde uzunluğu 8 olan tam $\frac{1}{8} p^{k+1} (p - 1)^3$ döngü olduğunu çıkarın.
:::

::: exercise exr:zara-rhombus {level=2}
1. Bir birim uzaklık çizgesindeki bir 4-döngünün her zaman bir eşkenar dörtgen olduğunu gösterin: bu sırayla alınan dört noktası $a, b, c, d$, $a + c = b + d$ eşitliğini sağlar.
2. $v_1, \dots, v_k$, düzlemde uzunluğu 1 olan vektörler olsun ve $2^k$ tane $\sum_{i \in S} v_i$ toplamı, $S \subseteq \{1, \dots, k\}$ olmak üzere, birbirinden farklı olsun. Böyle vektörler neden vardır? Bu $n = 2^k$ toplam arasında uzaklığı 1 olan en az $\frac{1}{2} n \log_2 n$ ikili bulunduğunu gösterin.
:::

::: exercise exr:zara-forest {level=3}
$H$, $h$ köşeli ve en az iki ayrıtlı bir orman olsun.

1. Her $n \ge 1$ için $\lfloor n/2 \rfloor \le \operatorname{ex}(n, H) < (h - 2) n$ olduğunu ispatlayın.
2. $s \ge 2$ olsun ve $H$, $s$ ayrık ayrıttan oluşsun. $n \to \infty$ iken $\operatorname{ex}(n, H)/n \to s - 1$ olduğunu ispatlayın.
3. $H$, $s \ge 2$ ayrıtlı bir yıldız olsun. $\operatorname{ex}(n, H)/n$ oranının limitini bulun ve onu madde 2 ile karşılaştırın.
:::

::: exercise exr:zara-unit-four-thirds {level=3}
1. $P$, düzlemde uzaklığı 1 olan $U$ ikilisi bulunan $n$ noktalı bir küme olsun. $P$'nin her noktasının çevresine yarıçapı 1 olan çemberi çizin. @exr:altr-unit-circles alıştırmasını izleyin ama bütün sabitleri koruyun. $n$ köşeli, en az $U - n$ ayrıtlı ve kesişme sayısı en çok $n^2$ olan bir çizgenin var olduğunu gösterin.
2. @thm:altr-crossing-lemma yardımıyla $U \le 5 n^{4/3}$ olduğunu çıkarın.
3. $\mathbb{R}^4$ içinde $\frac{1}{\sqrt 2} (\cos \alpha, \sin \alpha, 0, 0)$ ve $\frac{1}{\sqrt 2} (0, 0, \cos \beta, \sin \beta)$ noktalarını alın. Her $n \ge 1$ için $\mathbb{R}^4$ içinde, uzaklığı 1 olan en az $\lfloor n^2/4 \rfloor$ ikilisi bulunan $n$ nokta olduğunu gösterin.
:::

::: exercise exr:zara-theta {level=3}
Her $n \ge 1$ için $\operatorname{ex}(n, \theta_{3,3}) < 30 \, n^{4/3}$ olduğunu ispatlayın. @thm:zara-bondy-simonovits için verilen ispatı, $V_0 = \{x\}$, $V_1$, $V_2$, $V_3$ düzeyleriyle, $\theta_{3,3}$ içermeyen ve bütün dereceleri $\delta = 15 \, n^{1/3}$ sayısından büyük olan iki parçalı bir $G'$ çizgesinde izleyin.

1. $V_1$ ile $V_2$ arasında $3 (\lvert V_1 \rvert + \lvert V_2 \rvert)$ sayısından az ayrıt olduğunu gösterin. Bir ucu $x$ olan bir teta çizgesi arayın.
2. $V_2$'nin her köşesine, $V_1$ içindeki bir komşusunu ebeveyn olarak verin. $V_3$'ün bir köşesinin $V_2$ içindeki komşularının en çok iki farklı ebeveyni olduğunu gösterin.
3. $V_2$ ile $V_3$ arasında $6 (\lvert V_2 \rvert + \lvert V_3 \rvert)$ sayısından az ayrıt olduğunu gösterin.
4. İspatı tamamlayın.
:::

::: exercise exr:zara-girth-deletion {level=3}
$k \ge 2$ olsun.

1. $0 < b < 1$ ve $p = n^{b - 1}$ olsun. $G(n, p)$ çizgesinin ayrıt sayısının beklenen değerini, uzunluğu $2k$ olan döngülerinin sayısının beklenen değeriyle $n \to \infty$ iken karşılaştırın. Hangi $b$ değerleri için ikinci sayı, büyük $n$ için birincisinden küçüktür? @eq:zara-deletion sonucunu veren yöntemin, çevresi $2k$'den büyük olan ve ayrıt sayısı $n^{1 + 1/k}$'nin bir sabit katı olan bir çizgeyi neden veremeyeceğini açıklayın.
2. $n \ge 1$ köşeli ve çevresi $2k$'den büyük olan bir çizgenin $n^{1 + 1/k} + n$ sayısından az ayrıtı olduğunu ispatlayın.
:::

::: exercise exr:zara-equality-graph {level=4 source=furedi1996a}
$n$ köşeli ve $C_4$ içermeyen bir $G$ çizgesi için Reiman sınırı $e(G) \le \frac{n}{4} (1 + \sqrt{4n - 3})$ biçimindedir.

1. Eşitliğin sağlandığını varsayın. $G$'nin herhangi iki köşesinin tek bir ortak komşusu olduğunu ve bütün derecelerin eşit olduğunu gösterin.
2. @thm:srg-friendship yardımıyla $n = 3$ ve $G = K_3$ olduğunu çıkarın.
3. $q \ge 2$, kare olmayan bir doğal sayı olsun ve $M$, mertebesi $q$ olan bir projektif düzlemin simetrik bir geliş matrisi olsun. $M^2$ matrisini hesaplayın ve izi kullanarak $M$'nin köşegeninde tam $q + 1$ tane 1 olduğunu gösterin.
4. $M$, $q^2 + q + 1$ köşeli ve $C_4$ içermeyen hangi çizgeyi verir ve bu çizgenin kaç ayrıtı vardır?
:::

::: exercise exr:zara-triples {level=2 compute=true}
$p = 5$ için norm çizgesini kuran bir program yazın ve çizgenin köşe üçlülerini ortak komşularının sayısına göre sayın. Sonucu, bir köşe ile onun üç komşusundan oluşan ikilileri sayarak kontrol edin. Sonra $N(A + B) = ab$ koşulunun yerine $N(A - B) = ab$ koşulunu koyun. Hangi sayılar değişir?
:::

::: exercise exr:zara-lean {level=2 lean=true}
1. Elemanları 0 ve 1 olan ve dikdörtgen içermeyen 3'e 3'lük bir matriste en çok 6 tane 1 olduğunu Lean'de ispatlayın. 6'nın mümkün olduğunu gösterin.
2. Kâğıt üzerinde: madde 1'in ispatı, koşulu bütün dikdörtgenler üzerinden toplar. Aynı toplam, $n$ satırlı ve $n$ sütunlu matrisler için ne verir? Bu iyi bir sınır mıdır?
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “7'ye 7'lik tablo için sınır ikilileri sayar, bu yüzden en iyi tablo bir geometri olmak zorundadır.” Bunun hangi kısmı $n = 7$ için doğrudur ve $n = 8$ için ne ters gider?
2. Norm çizgesi de $W_k(p)$ çizgesi de bir $p$ asalı kullanır. İki ispatın her birinde, $p$ modunda sıfırdan farklı her sayının bir tersi olduğunu nerede kullanırız?
3. Çift döngüler için sınırın ispatı, bir köşeden başlayan düzeylere bakar. Kısa döngülerin neden zorluk oluşturduğunu ve kirişi olan bir uzun döngünün bu zorluğu nasıl giderdiğini bir çizimle açıklayın.
4. Eski sanılar hakkındaki iddialar artık bazen, bir hakem onları okumadan önce ön baskı olarak ortaya çıkıyor. Böyle bir iddiayı kendi çalışmanızda nasıl kullanırdınız?
