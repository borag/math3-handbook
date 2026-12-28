---
title: Çözümler
source: content/D14-computational-complexity/10-interactive-proofs/solutions.md
source_hash: "6ac0061e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ipsp-opening
1. Mesaj $G_0$'ın ya da $G_1$'in kendisidir. Çizgeler ayrıt kümeleri olarak farklıdır, dolayısıyla mesajı ikisiyle karşılaştırırım ve parayı her zaman bilirim. Yanlış bir iddiayı kabul edersiniz.
2. “Birinci çizgeden ve ikinci çizgeden aynı olasılıkla gelir” adımı. Artık her çizge yalnızca bir mesaja götürür ve iki mesaj farklıysa parayı bilirim.
3. İki. Adların her yeni sırası yine tam çizgeyi, öbür durumda da yine ayrıtsız çizgeyi verir.
:::

::: answer chk:ipsp-protocols
1. Madde 1'de tek bir $P$ fonksiyonu vardır ve bu, $x$'i bir argüman olarak alır. $P$ bir makine değil, bir fonksiyondur. Tanım yalnızca olasılıklardan söz eder ve doğrulayıcı cevapları mesaj olarak alır.
2. $i$ numaralı çalıştırma için olan sınır, önceki çalıştırmaların paralarının bütün sabit değerleri için geçerlidir. Paralar sabitken ispatlayıcı, bu paraları bilse de bilmese de, @def:ipsp-class, Madde 2'deki ispatlayıcılardan biridir.
3. $0$ sorusu yalnızca $00$'dan gelir ve $1$ verir. $2$ sorusu yalnızca $11$'den gelir ve $1$ verir. $1$ sorusu $01$ ve $10$'dan gelir ve ikisinden biri doğrudur. Değer yine $\frac34$'tür.
:::

::: answer chk:ipsp-non-isomorphism
1. $\pi$ permütasyonu iki çizgenin de köşelerine uygulanır ve sağlamlık ispatında $\pi \circ \sigma$ aynı kümenin bir permütasyonu olmalıdır.
2. Evet. İki $(b, \pi)$ ikilisi bağımsızdır. Verilen $H_1, H_2$ mesajları için iki paranın dört değerinin her birinin olasılığı hâlâ $\frac14$'tür. Demek ki ikisine birden verilen bir cevap $\frac14$ olasılıkla doğrudur.
3. $H$ hâlâ $b$'den bağımsızdır. İspatlayıcı her zaman $1$ der ve $\frac34$ olasılıkla doğru cevap verir. Başka hiçbir cevap daha iyi değildir.
:::

::: answer chk:ipsp-public-coins
1. $i$ numaralı oy ancak $r_i$ için iyi bir kelime varsa “evet” olabilir ve bu yalnızca $r_i$'ye bağlıdır. Merlin, $r_1$ için iyi bir kelime bulmakta $r_2$'yi kullanamaz.
2. Birleşim sınırı. $\frac13$ hatasıyla $\frac13 \cdot 2^q$ verir ve bu, $q \geq 2$ için $1$'den küçük değildir.
3. Boş mesajlarla sıra A MA MA M, yani AMAMAM'dir. $2$ ve $3$ numaralı mesajların yer değiştirmesi AMAM verir; burada Merlin'in birinci mesajı, oyundaki birinci mesajını ve ikinci mesajının $l$ kopyasını içerir.
:::

::: answer chk:ipsp-set-size
1. Arthur $\sigma(H)$'yi hesaplayıp $H$ ile karşılaştırabilir. $G_i$'den $H$'ye birebir örten bir eşleme bulmanın hızlı bir yolunu bilmez, bu yüzden onu Merlin gönderir.
2. $2^2 < 5 \leq 2^3$, dolayısıyla $k = 4$ ve $p = \frac{5}{16}$ olur. Sınırlar $\frac{15}{64}$ ve $\frac{5}{32}$'dir.
3. İkinci adımda. @thm:ipsp-babai-moran açık paralı protokoller hakkındadır, dolayısıyla orada $\mathrm{GNI}$ için @thm:ipsp-gni protokolüne değil, @cor:ipsp-gni-am protokolüne ihtiyaç vardır.
:::

::: answer chk:ipsp-sum-check
1. $2 + x - x^2 = 53$ olan noktalarda. $101$ modülüne göre bunlar $46$ ve $56$'dır. Sabit polinomun değerleri için $53 + 53 = 106 = 5$ olur, dolayısıyla ilk denetlemeyi geçer.
2. Daha çok katsayılı bir polinom gerçek polinomla daha çok noktada aynı değeri alabilir. Derecesi $p - 1$ olan bir polinom, $\mathbb{F}_p$'nin bütün noktalarında verilen herhangi değerleri alabilir.
3. Birincisi, çünkü $105 > 2^3$'tür. Bu adım olmasaydı $4 + 101$ iddiası $101$ modülüne göre geçerdi, ama başka bir asal modülüne göre geçmezdi.
:::

::: answer chk:ipsp-shamir
1. Satırın değeri tam sayılarda ve her $\mathbb{F}_p$ cisminde $0$ ya da $1$'dir. Yanlış bir iddia $0$ yerine $1$ der ve bunlar her asal modülüne göre farklıdır. Yanlış bir sayım bazı asallar modülüne göre doğru olabilir.
2. $0$ ve $1$'deki değerler $1$ ve $1$'dir, dolayısıyla $\Lambda_x$, $1$ sabitini verir. $x = 2$'de değer $1 - 2 + 4 = 3$'tü, şimdi ise $1$'dir.
3. Satır $\forall_x \Lambda_x \exists_y \Lambda_x \Lambda_y$'dir. $x$ için olan nokta 1 numaralı turda seçilir ve 2 ile 4 numaralı turlarda değişir.
:::

::: answer chk:ipsp-consequences
1. Merlin paraları görürse her rastgele seçim kelimesi için $V$'nin kabul etmesini sağlayan bir devre seçebilir. O zaman farklı paralar için olan devreler farklı ispatlayıcılardır ve bir ispatlayıcı için olan sınır uygulanmaz.
2. Son adımda. İki kâhinle yapılan konuşmalar, ispatlayıcının aynı cevapları için karşılaştırılır. İspatlayıcı değişseydi sorular da değişebilirdi.
3. Evet. $\overline{L_A} \in \mathrm{NP}^A$ olur ($1^n$ biçiminde olmayan kelimeleri ekleyin) ve @prop:ipsp-deterministic bir kâhinle geçerlidir.
:::

::: answer chk:ipsp-many-provers
1. Doğrulayıcı biri dışında bütün ispatlayıcıları yok sayabilir.
2. En az birinin bu soru için ortak fonksiyona uymadığını. Demek ki o zaman bir doğrulayıcı reddeder.
3. $12 + 4 = 16$; yolun her kopyası için bir ve yıldızın her kopyası için bir satır.
:::

::: answer chk:ipsp-link-zero-knowledge
1. $b$ ve $\pi$'yi seçer ve $H = \pi(G_b)$'yi hesaplar. Bir eleman için dürüst ispatlayıcının cevabı $b$'dir, dolayısıyla cevap olarak $b$ yazar.
2. İspatlayıcı $H$'yi, paranın seçtiği çizgeden, bildiği rastgele bir permütasyonla yapar. O zaman, izomorf olmayan iki çizge için bile, birebir örten eşlemeyi her zaman gösterebilir.
:::

## Alıştırmalar

::: solution exr:ipsp-three-graphs
@thm:ipsp-gni içindeki gibi, izomorf çizgelerin indisleri için $H$'nin dağılımı aynıdır.

Tam olarak iki çizge izomorfsa ispatlayıcı $H$'nin üçüncüye ait olup olmadığını görür. Bu $\frac13$ olasılıkla olur ve cevap doğrudur. Aksi hâlde öbür iki indis eşit olasılıklıdır ve cevap $\frac12$ olasılıkla doğrudur. Birlikte $\frac13 + \frac23 \cdot \frac12 = \frac23$ olur. Üçü de izomorfsa şans $\frac13$'tür.

Demek ki bir çalıştırmanın hatası $\frac23$'tür. Her çalıştırmada yeni paralarla $t$ çalıştırmanın hatası $\bigl( \frac23 \bigr)^t$'dir. Bu, $t = 2$ için $\frac49$ ve $t = 3$ için $\frac{8}{27} < \frac13$'tür. Üç çalıştırma yeterlidir.
:::

::: solution exr:ipsp-few-coins
Merlin, bir $q(n)$ uzunluğuna kadar doldurulmuş bir $y$ sertifikası gönderir; Arthur onu denetler ve $r$'yi yok sayar. $x \in A$ için doğru $y$, $1$ olasılıkla, $x \notin A$ için her $y$, $0$ olasılıkla kabul edilir.

İkinci parça için $k = \lfloor c \log n \rfloor$ olsun. $2^k \leq n^c$ tane $u \in \{0, 1\}^k$ kelimesi vardır. Verilen $y$ için deterministik bir makine testi, ardına sıfırlar eklenmiş bütün $u$'lar için çalıştırır ve kaçının kabul edildiğini sayar. Bu $u$'ların oranı tam olarak $r$ üzerinden olasılıktır. Demek ki $y$ bir sertifikadır: oran en az $\frac23$ ise kabul edin. Bu, polinom zamanlı $n^c$ çalıştırma alır.
:::

::: solution exr:ipsp-product
@prop:ipsp-repeat gereğince hatası en çok $\frac18$ olan $V_A$ ve $V_B$ doğrulayıcıları vardır. Yeni doğrulayıcı yeni paralarla önce $V_A$'yı, sonra $V_B$'yi çalıştırır ve her sorunun önüne doğrulayıcının adını yazar. Dürüst ispatlayıcı iki dürüst ispatlayıcıyı art arda oynar.

*Kesişim.* İkisi de kabul ederse kabul edin. $x \in A \cap B$ için ikisinden biri en çok $\frac18 + \frac18 = \frac14$ olasılıkla reddeder. $x \notin A$ için $V_A$'nın çalışması en çok $\frac18$ olasılıkla kabul eder. $x \notin B$ için $V_A$'nın paralarını sabitleyin. O zaman ikinci çalıştırmadaki ispatlayıcı sabit bir fonksiyondur ve $V_B$ en çok $\frac18$ olasılıkla kabul eder.

*Birleşim.* En az biri kabul ederse kabul edin. $x \in A \cup B$ için çalıştırmalardan biri en az $\frac78$ olasılıkla kabul eder. $x \notin A \cup B$ için her çalıştırma, önceden ne olmuş olursa olsun, en çok $\frac18$ olasılıkla kabul eder. Demek ki en az biri en çok $\frac14$ olasılıkla kabul eder.
:::

::: solution exr:ipsp-clause
$\lor$ kuralının ikinci biçimi gereğince tümce ancak bütün literalleri yanlışsa yanlıştır:
$$ 1 - (1 - x_1) \, x_2 \, (1 - x_3) = 1 - x_2 + x_1 x_2 + x_2 x_3 - x_1 x_2 x_3 . $$
Küp üzerinden toplam $8 - 1 = 7$'dir: yalnızca $(0, 1, 0)$ noktası tümceyi yanlış yapar. $x_1 \lor x_1$ için kural $2x_1 - x_1^2$ verir. Bunun $0$ ve $1$'deki değerleri doğrudur, ama derecesi $2$'dir. Bu yüzden önce tekrarlanan literalleri çıkarırız.
:::

::: solution exr:ipsp-colours
Arkadaşınız her elinde bir top tutar ve onları size gösterir. Arkasında bir para atar, topların yerlerini değiştirir ya da değiştirmez ve onları yeniden gösterir. Siz yer değiştirip değiştirmediklerini söylersiniz. Yeni paralarla $20$ turdan sonra bütün cevaplar doğruysa size inanır. Toplar aynı olsaydı gördüğünüz görüntü paraya bağlı olmazdı, dolayısıyla her cevap $\frac12$ olasılıkla doğru olurdu ve $2^{-20} < 10^{-6}$'dır.

İki top iki çizgedir ve para paradır. Permütasyona, ellerin yer değiştirmenin başka hiçbir izini göstermemesi karşılık gelir. Sonunda arkadaşınız topların farklı olduğunu bilir. Hangisinin kırmızı olduğunu bilmez ve üçüncü bir kişiyi ikna edemez.
:::

::: solution exr:ipsp-one-sided
(a) @prop:ipsp-in-pspace gereğince küme $\mathrm{PSPACE}$ içindedir ve @thm:ipsp-shamir gereğince tamlığı $1$ olan bir protokolü vardır.

(b) $x$ için bir sertifika, bir $r$ rastgele seçim kelimesi ile $V$'nin bu paralar ve cevaplarla kabul ettiği bir cevap listesidir. Deterministik bir makine onu polinom zamanda denetler. $x \in A$ için böyle bir sertifika vardır, çünkü $\frac23$ olasılığı $0$ değildir. $x \notin A$ için yoktur. $r$ ve $a_1, \dots, a_j$'nin bir sertifika olduğunu varsayalım. $i$ numaralı cevabı olarak her zaman $a_i$'yi veren ispatlayıcı, $r$ rastgele seçim kelimesi için, dolayısıyla pozitif bir olasılıkla $V$'nin kabul etmesini sağlardı.
:::

::: solution exr:ipsp-gap
$\mathrm{MA}$ içindeki her küme $a = \frac13$ ve $s = 3$ ile yeni sınıftadır. Tersi için Merlin bir $y$ gönderir. Arthur onu $t = 4 s(n)^2$ bağımsız $r_1, \dots, r_t$ kelimesiyle test eder ve kabul eden testlerin oranı en az $a(n) + \frac{1}{2s(n)}$ ise kabul eder. Oranın ortalaması bir testin ortalamasıdır. Sonuç yanlışsa oran, ortalamasının yanlış tarafında ve ondan en az $\frac{1}{2s(n)}$ uzaktadır. @thm:hoeffding gereğince bunun olasılığı en çok şudur:
$$ e^{-2t / (4 s(n)^2)} = e^{-2} = 0.135\ldots < \frac13 . $$
$t$ sayısı bir polinomdur ve $a(n)$ polinom zamanda hesaplanır.
:::

::: solution exr:ipsp-conp-am
$k = 100$ ile @thm:ipsp-babai-moran gereğince bu küme $\mathrm{AM}$ içindedir. Bu küme $\mathrm{coNP}$ için tamdır: $B \in \mathrm{coNP}$ için $\overline{B}$'nin $\mathrm{3SAT}$'a bir indirgemesi, $B$'nin kelimelerini sağlayan ataması olmayan formüllere götürür. Arthur önce indirgemeyi hesaplayabilir, dolayısıyla $\mathrm{coNP} \subseteq \mathrm{AM}$ olur. @thm:ipsp-gi-not-complete ispatının ikinci ve üçüncü adımı yalnızca bunu kullanır. Bunlar $\Sigma_2^p \subseteq \mathrm{AM} \subseteq \Pi_2^p$ ve $\mathrm{PH} = \Sigma_2^p$ verir.

$n$ değişkenli bir formül için toplam denetimi protokolünün $n$ turu vardır. $n > 50$ için $100$'den fazla mesajı vardır ve hiçbir sabit bunları sınırlamaz.
:::

::: solution exr:ipsp-triangles
$l$ uzunluğundaki $u, v$ kelimeleri için $a(u, v)$, $uv$ bir ayrıtsa $1$, aksi hâlde $0$ olsun. $u \in \{0, 1\}^l$ için $\chi_u(x) = \prod_{i} \bigl( u_i x_i + (1 - u_i)(1 - x_i) \bigr)$ olsun. Bunun değeri $x = u$'da $1$, öbür kelimelerde $0$'dır. Şu polinomun
$$ f(x, y) = \sum_{u, v} a(u, v) \, \chi_u(x) \, \chi_v(y) $$
her değişkene göre derecesi en çok $1$'dir ve kelimelerde $f = a$ olur. $g(x, y, z) = f(x, y) f(y, z) f(x, z)$ koyun. Her değişken çarpanlardan ikisinde geçer, dolayısıyla derece en çok $2$'dir. $\{0, 1\}^{3l}$ üzerinden toplam, bir üçgen oluşturan üç köşenin $(x, y, z)$ listelerini sayar. Her üçgen $6$ kez sayılır.

Toplam en çok $n^3$'tür. En küçük $p > \max(n^3, 36l)$ asalını alın. İspatlayıcı $c$ toplamını gönderir; $c > n^3$ ise ya da $6$, $c$'yi bölmüyorsa doğrulayıcı reddeder. Demek ki yanlış bir iddia $p$ modülüne göre de yanlıştır. @thm:ipsp-sum-check gereğince hata, paralardan elde edilen noktalar için $2$ çarpanıyla, en çok $2 \cdot \frac{3l \cdot 2}{p} \leq \frac13$'tür.

İspatlayıcı her polinomu üç noktadaki değerleriyle gönderir ve bunun için her mesajda $g$'nin en çok $\frac32 n^3$ değerini toplar. Doğrulayıcının $g$'ye bir $(r, r', r'')$ noktasında ihtiyacı vardır. $3n$ tane $\chi_u(r)$, $\chi_u(r')$, $\chi_u(r'')$ sayısını $O(nl)$ işlemle, sonra da $n^2$ tane $u, v$ ikilisi üzerinden üç toplamı hesaplar.
:::

::: solution exr:ipsp-three-values
$i$ numaralı turda doğrulayıcı $\tilde{s}_i(0) + \tilde{s}_i(1) + \tilde{s}_i(2) = c_{i-1}$ olduğunu denetler. Gerisi aynıdır. Sağlamlık ispatı yalnızca iki olgu kullanır: denetlemeyi geçen yanlış bir iddia için $\tilde{s}_i \neq s_i$ olur ve böyle polinomlar en çok $d$ noktada aynı değeri alır. Demek ki hata yine en çok $\frac{nd}{p}$'dir.

$g(x) = 1$ olan noktaların sayısı, tam sayılarda alınan toplamdır ve en çok $3^n$'dir. $p > 3^n$ için, bir $c \leq 3^n$ iddiası $p$ modülüne göre doğruysa doğrudur. Daha küçük bir $p$ için, @thm:ipsp-sharp-sat içindeki gibi, çarpımları $3^n$'den büyük olan birkaç asal kullanılır.
:::

::: solution exr:ipsp-prover-power
Birinci cevap sağlayan atamaların sayısıdır, yani $\mathrm{\#P}$ içindeki bir fonksiyonun bir değeridir. Öbür cevaplar, bir $p \leq 128 N^3$ asalı modülüne göre, $X = 0, \dots, d$ noktalarındaki $d + 1$ değerle verilen $s_i$ polinomlarıdır ($d < p$ olmak üzere). Bir makine bu değerlerden katsayıları polinom zamanda hesaplar.

Demek ki sabit $p$, $r_1, \dots, r_{i-1}$ ve $X$ için $s_i(X)$'i ele alın. $x_{i+1}, \dots, x_n$ için değerlerin bir $w$ kelimesi ve $j$ numaralı tümce için $v_j(w) \in \{0, \dots, p - 1\}$, $j$ numaralı tümcenin polinomunun $(r_1, \dots, r_{i-1}, X, w)$ noktasındaki kalanı olsun. Şu tam sayının
$$ T = \sum_{w} \prod_{j=1}^{m} v_j(w) $$
$p$ modülüne göre kalanı $s_i(X)$'tir. Bu sayı, bütün $j$'ler için $0 \leq e_j < v_j(w)$ olan bütün $(w, e_1, \dots, e_m)$ tam sayı listelerini sayar. Böyle bir listenin uzunluğu polinomdur ve liste polinom zamanda denetlenir. Demek ki $T$, girdisi $\varphi$'yi, $p$'yi, $X$'i ve noktaları içeren, $\mathrm{\#P}$ içindeki bir fonksiyonun bir değeridir. Makine $T$'yi sorar ve onu $p$ modülüne göre indirger. Toplamda $\mathrm{\#P}$ içindeki iki fonksiyonu sorar. Girdisinde bunlardan birini seçen ek bir bit bulunan tek bir fonksiyon da $\mathrm{\#P}$ içindedir.
:::

::: solution exr:ipsp-degree
(a) $x_1$ polinomu $x_n$'yi içermez, dolayısıyla $\forall_n x_1 = x_1 \cdot x_1 = x_1^2$ olur. Her operatör yeniden kare alır. $n - 1$ operatörden sonra sonuç $x_1^{2^{n-1}}$'dir.

(b) $\forall_n x_1 = x_1^2$ ve $\Lambda_1 x_1^2 = (1 - x_1) \cdot 0 + x_1 \cdot 1 = x_1$ olur. Demek ki her $\Lambda_1 \forall_i$ ikilisinden sonra sonuç yine $x_1$'dir.

(c) $x_1$ için olan turda polinomun derecesi $2^{n-1} \geq p$ olabilir. O zaman farklı iki polinomun rastgele bir noktada aynı değeri alması olasılığı için olan sınır $\frac{2^{n-1}}{p} \geq 1$'dir. Gerçekten de $x^p$ ve $x$ gibi farklı iki polinom $\mathbb{F}_p$'nin bütün noktalarında aynı değeri alabilir. Ayrıca ispatlayıcının $2^{n-1} + 1$ katsayı göndermesi gerekirdi.
:::

::: solution exr:ipsp-np-bpp
$B \in \mathrm{BPP}$ kâhinli, nondeterministik bir $N$ makinesi $A$'ya $t = t(n)$ zamanda karar versin; burada $t(n) \geq 1$ bir polinomdur. Demek ki $N$ en çok $t$ seçim yapar ve her birinin en çok $t$ harfi olan en çok $t$ soru sorar. $M$, $B$ için hatası en çok $\frac13$ olan, rastgele seçimli bir makine olsun.

Merlin $N$'nin $y$ seçimlerini gönderir. Arthur $N$'yi $x$ üzerinde bu yol boyunca izler. $B$'ye sorulan her soruyu kendisi cevaplar: $M$'yi yeni paralarla $18 \, (1 + \lceil \log 3t \rceil)$ kez çalıştırır ve çoğunluğu alır. $\frac16$ avantajıyla @thm:hoeffding gereğince bir cevap en çok $e^{-\lceil \log 3t \rceil - 1} \leq \frac{1}{3t}$ olasılıkla yanlıştır. Bu yol kabul ederse kabul eder.

Sabit $y$ için $N$'nin $y$ boyunca, $B$'nin gerçek cevaplarıyla çalışmasını ele alın. Bunun soruları sabittir. Arthur'un en çok $t$ tane olan bu sorulara cevaplarının hepsi doğruysa Arthur bu çalışmayı izler. Demek ki ondan en çok $\frac13$ olasılıkla ayrılır. $x \in A$ için en az bir $y$, $B$ kâhiniyle kabule götürür ve Arthur onu en az $\frac23$ olasılıkla kabul eder. $x \notin A$ için hiçbir $y$ kabule götürmez ve Arthur her $y$'yi en çok $\frac13$ olasılıkla kabul eder. Bütün paralar Merlin'in mesajından sonra atılabilir.
:::

::: solution exr:ipsp-perfect
$A \in \mathrm{MA}$ kümesinin protokolü $p = p(n) \geq 1$ para kullansın. Aynı $y$ için $120p$ oy alın. Bu $m = 120p^2$ para gerektirir ve @lem:ipsp-votes içindeki gibi hata en çok $e^{-2 \cdot 120p / 36} = e^{-20p/3}$'tür. Şunu iddia ediyoruz:
$$ e^{-20p/3} \leq \frac{1}{360 p^2} = \frac{1}{3m} . $$
$p = 1$ için bu $0.0012\ldots \leq 0.0027\ldots$'dir. $p$'den $p + 1$'e geçerken $360 p^2 e^{-20p/3}$ çarpımı en çok $4 e^{-20/3} < 1$ çarpanıyla değişir.

Verilen $x$ ve $y$ için $S_y \subseteq \{0, 1\}^m$, $y$'nin kabul edildiği rastgele seçim kelimelerinin kümesi olsun. Yeni protokolde Merlin $y$'yi ve $m$ uzunluğunda $u_1, \dots, u_m$ kelimelerini gönderir. Arthur $r \in \{0, 1\}^m$'yi seçer ve en az bir $i$ için $r \oplus u_i \in S_y$ ise kabul eder.

*Elemanlar.* En iyi $y$'yi alın. Bir rastgele seçim kelimesi en çok $\frac{1}{3m} < \frac1m$ olasılıkla $S_y$ dışındadır. @thm:bppr-sigma-two ispatındaki ilk hesap gereğince öyle $u_1, \dots, u_m$ vardır ki her $r$ için $r \oplus u_i \in S_y$ olan bir $i$ bulunur. Demek ki Arthur $1$ olasılıkla kabul eder.

*Eleman olmayanlar.* Her $y$ ve bütün $u_1, \dots, u_m$ için her $r \oplus u_i$ kelimesi düzgün dağılır ve en çok $\frac{1}{3m}$ olasılıkla $S_y$ içindedir. Birleşim sınırı en çok $m \cdot \frac{1}{3m} = \frac13$ verir.

*Düzey.* Şimdi $x \in A$ olması, ancak ve ancak Arthur'un bütün $r$'ler için kabul ettiği $y, u_1, \dots, u_m$ varsa doğrudur. Eleman olmayanlar için $r$'lerin en az üçte ikisi karşı örnektir. Denetleme polinom zamandadır. Bütün bloklar aynı uzunluğa getirildikten sonra bu, @def:phie-hierarchy içindeki $\Sigma_2^p$ biçimidir.
:::

::: solution exr:ipsp-no-toda
$\mathrm{PH}$ içindeki her küme, bir $k \geq 1$ için $\Sigma_k^p$ içindedir.

(a) @thm:phie-sigma-sat gereğince bir indirgeme $x$'i, ancak ve ancak $x \in A$ ise doğru olan, $k$ bloklu, niceleyicili bir $\Phi$ formülüne götürür. Onun $\varphi$ matrisi, tümcelerin bir tümel evetlemesi ya da terimlerin bir tikel evetlemesidir. Tekrarlanan literalleri, her zaman doğru olan tümceleri ve hiçbir zaman doğru olmayan terimleri çıkarın. $\varphi$, $m$ tümcenin bir tümel evetlemesiyse $\hat\varphi$'nin her değişkene göre derecesi en çok $m$'dir. Polinomları $t_1, \dots, t_m$ olan $m$ terimin bir tikel evetlemesiyse $\hat\varphi = 1 - (1 - t_1) \cdots (1 - t_m)$ koyun; derecesi yine en çok $m$'dir. Doğrulayıcı $\hat\varphi$'yi bir noktada hesaplayabilir. @thm:ipsp-shamir içindeki asalla, @lem:ipsp-shen protokolü $\Phi$'nin doğru olduğunu ispatlar. İspat $k$'nin bir sabit olduğunu hiçbir yerde kullanmaz, ama bize gereken yalnızca sabit bir $k$'dir. Ne polinom alanda bir makine ne de onun konfigürasyonları ortaya çıkar.

(b) @thm:shrp-ph-parity teoremini $a = 3$ ile kullanın. Teorem bir $B \in \mathrm{\oplus P}$ ve bir $r$ polinomu verir. @def:shrp-parity gereğince, $z \in B$ olması ancak ve ancak $f(z)$ tek sayıysa doğru olacak şekilde bir $f \in \mathrm{\#P}$ fonksiyonu vardır. Doğrulayıcı $w \in \{0, 1\}^{r(|x|)}$'yi rastgele seçer, gönderir ve tam olarak $f(\langle x, w \rangle)$ sağlayan ataması olan bir $\varphi$ 3-CNF'si hesaplar (@thm:shrp-sharp-sat). İspatlayıcı bu sayıyı gönderir ve @thm:ipsp-sharp-sat protokolüyle, art arda iki kez ispatlar. İki ispat da kabul edilirse ve sayı tek sayıysa doğrulayıcı kabul eder.

$w$ kelimesi en çok $\frac18$ olasılıkla kötüdür; bu, $x \in A \iff \langle x, w \rangle \in B$ önermesinin yanlış olması demektir. $x \in A$ için dürüst ispatlayıcı her iyi $w$ için, dolayısıyla en az $\frac78$ olasılıkla başarılı olur. $x \notin A$ ve iyi bir $w$ için gerçek sayı çift sayıdır. Demek ki ispatlayıcı yanlış bir sayıyı ispatlamak zorundadır ve bunda en çok $\frac19$ olasılıkla başarılı olur. Birlikte hata en çok $\frac18 + \frac19 < \frac13$'tür.
:::

::: solution exr:ipsp-upper
*Madde 1.* İspatlayıcı, $h(y) = h(r)$ olan bir $y \in S$ elemanıyla cevap verir. Böyle tek eleman $r$ ise cevap doğrudur. $y \neq r$ için $h(y) = h(r)$ denklemi, bütün $i \leq k$ için $a_i \cdot (y + r) = 0$ der. $y + r$ kelimesinin bir $1$ harfi vardır, dolayısıyla her $a_i$ bunu $\frac12$ olasılıkla sağlar ve bu, birlikte $2^{-k}$ verir. $h$ dönüşümü $r$'den bağımsızdır. Birleşim sınırı gereğince böyle başka bir $y$ en çok $\frac{|S| - 1}{2^k} < \frac{K}{4K} = \frac14$ olasılıkla vardır.

*Madde 2.* $h$'yi sabitleyin. İspatlayıcının cevabı $h$ ve $z = h(r)$'nin bir fonksiyonudur. En çok $2^k$ tane $z$ değeri vardır, dolayısıyla en çok $2^k$ farklı cevap vardır. Doğrulayıcı ancak $r$ bunlardan biriyse kabul eder. $r$, $S$ içinde düzgün dağıldığından ve $h$'den bağımsız olduğundan, bunun olasılığı her $h$ için en çok $\frac{2^k}{|S|}$'dir. $k$'nin seçimi gereğince $2^k < 8K$ olur. $|S| \geq 32K$ için olasılık $\frac{8K}{32K} = \frac14$'ten küçüktür. Demek ki protokol $|S| \leq K$ ile $|S| \geq 32K$'yi, en çok $\frac14$ olan hatalarla ayırt eder.

*Madde 3.* $r$ cevabını verir ve her $S$ için her zaman doğru cevap vermiş olur. Demek ki burada sır, ispat için gereklidir. Ayrıca doğrulayıcı $r$'yi ispatlayıcıdan almamalıdır.
:::

::: solution exr:ipsp-liar
(a) Yalancı $3889$ kez kazanır. `examples/D14/interactive` içindeki `TestLiar` testi bunu tekrarlar.

(b) Derecesi $d$ olan bir turdan önceki iddia yanlış olsun. Bu iddia, @thm:ipsp-sum-check ispatındaki gibi, en çok $\frac{d}{101}$ olasılıkla doğru olur. Demek ki üç turun hepsi onu en az $\frac{99}{101} \cdot \frac{100}{101} \cdot \frac{100}{101}$ olasılıkla yanlış bırakır. Bir yalancı bu sınırlara ulaşabilir. Her turda gerçek polinoma, $z_i$'ler farklı ve $e(0) + e(1) \neq 0$ olmak üzere $e(X) = (X - z_1) \cdots (X - z_d)$'nin, denetlemeyi düzelten çarpanla bir katını ekler. $d = 2$ için $z = 0$ ve $2$, $d = 1$ için $z = 0$ alın. Doğru bir iddiadan sonra dürüsttür. Demek ki en büyük olasılık şudur:
$$ 1 - \frac{99 \cdot 100 \cdot 100}{101^3} = \frac{40\,301}{1\,030\,301} = 0.0391\ldots . $$
Program $0.0389$ bulur. Sıfırlarını rastgele seçer ve bazen bunlardan ikisi eşittir.

(c) $p \geq 4000$ gerekir. $4000$ sayısı asal değildir, $4001$ ise asaldır: $61$'e kadar hiçbir asal böleni yoktur ve $67^2 > 4001$'dir. Demek ki $p = 4001$'dir.
:::

::: solution exr:ipsp-lean
$t - s$ farkı sıfır değildir, çünkü eşit polinomların toplamları eşittir. Aynı değeri aldıkları her nokta $t - s$'nin bir köküdür ve sıfırdan farklı bir polinomun kökleri derecesinden çok değildir.

```lean
import Mathlib.Algebra.Polynomial.Roots

open Polynomial

theorem one_round {F : Type*} [Field F] [Fintype F] [DecidableEq F] (s t : F[X]) (d : ℕ)
    (hs : s.natDegree ≤ d) (ht : t.natDegree ≤ d)
    (h : t.eval 0 + t.eval 1 ≠ s.eval 0 + s.eval 1) :
    (Finset.univ.filter fun r => t.eval r = s.eval r).card ≤ d := by
  have hne : t - s ≠ 0 := fun h0 => h (by rw [sub_eq_zero.1 h0])
  calc (Finset.univ.filter fun r => t.eval r = s.eval r).card
      ≤ (t - s).roots.toFinset.card := Finset.card_le_card fun r hr => by
        simpa [hne, sub_eq_zero] using hr
    _ ≤ (t - s).roots.card := Multiset.toFinset_card_le _
    _ ≤ (t - s).natDegree := card_roots' _
    _ ≤ d := (natDegree_sub_le t s).trans (max_le ht hs)
```
:::
