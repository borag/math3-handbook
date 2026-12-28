---
title: Çözümler
source: content/D14-computational-complexity/12-hardness-of-approximation/solutions.md
source_hash: "58b4d92a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:inap-opening
1. $k \leq 9$ için. Algoritma en az $\frac{9}{10} k$ ayrıt bulur ve bu, ancak ve ancak $k < 10$ ise $k - 1$'den fazladır. $k = 10$ için $9$ döndürebilir.
2. En az $\frac12$ oranı.
3. Cevabı “evet” olan en küçük $k$, en küçük uzunluktur. $0$ ile bütün uzaklıkların toplamı arasında ikiye bölerek aramayla polinom sayıda soru yeterlidir.
:::

::: answer chk:inap-ratios
1. $(1 - \varepsilon) \cdot 1013 > 1012$ olmalıdır, dolayısıyla $\varepsilon < \frac{1}{1013}$ gerekir.
2. Hata sınırının son adımı $\mathrm{opt} \geq v_{\max}$'ı kullanır. Değeri $v_{\max}$ olan öğe sığmıyorsa bu yanlış olabilir. O zaman $\varepsilon v_{\max}$ hatası en iyi değerin tamamından büyük olabilir.
3. Hayır. Hamilton döngüsü olmayan bir çizgenin uygun çözümü yoktur, oysa uygun çözümler kümesi boş olmamalıdır.
:::

::: answer chk:inap-gaps
1. $\rho \leq \frac34 : \frac23 = \frac98$ olan bütün sabit oranları.
2. $|S|$'den fazla yeni tümcenin sağlanır hâle geldiğini söyleyen cümlede. Bu sayı $3 \cdot 0.46 |S| > |S|$'den fazladır. Her çiftin yalnızca iki kopyasıyla sınır $0.92 |S|$ olurdu ve bu, $|S|$ eski tümce için yetmez.
3. Bütün dereceler $2$'dir, dolayısıyla $D = 0$'dır. $S = \{u\}$ için $2 (1 - 0) = 2$, $S = \{u, v\}$ için $2 (2 - 1) = 2$ elde ederiz. İkisi de üçgenin bir köşesindeki iki ayrıttır.
:::

::: answer chk:inap-clique
1. $t = 0$ için, ilk köşenin en çok $\mu$ olasılıkla $S$ içinde olduğunu söyler ve bu bir eşitliktir. $\lambda = d$ için sınır her $t$ için $\mu$'dür. $S$ kopyalardan biriyse, bir çizgenin iki ayrık kopyası için ona ulaşılır: $S$ içinde başlayan bir yürüyüş ondan hiç çıkmaz.
2. İki atamanın değişkenleri aynıdır. Atamalar farklıdır, dolayısıyla bütün ortak değişkenlerde uyuşmazlar. Böyle ayrıtlarla bir klik bir yürüyüşü birkaç kez sayabilirdi ve tek bir atamaya ait olmazdı.
3. $8 \cdot 7 = 56$ köşesi vardır. En büyük kliğin $7$ köşesi vardır, çünkü bir atama en çok yedi tümceyi sağlar.
:::

::: answer chk:inap-label-cover
1. Tümceyi sağlayan ve etiketlerle olabildiğince çok değişkende uyuşan bir atama. Etiketler tümceyi sağlıyorsa üç ayrıtın hepsi sağlanır. İhlal ediyorlarsa bir değişkeni değiştirin. O zaman atama tümceyi sağlar ve üç ayrıttan ikisi sağlanır.
2. @ex:inap-label-cover içindeki birinci oyundaki gibi, değer $\frac12$'dir.
3. $\Gamma^k$'nin bir etiketlemesini ve $e_2, \dots, e_k$ ayrıtlarını sabitleyin. O zaman etiketlerin ilk elemanları, yalnızca $e_1$'in uçlarına bağlı olan bir $\Gamma$ etiketlemesidir. Bu, $e_1$ seçimlerinin en çok $\mathrm{val}(\Gamma)$ oranını sağlar. $e_2, \dots, e_k$ üzerinden ortalama alın.
:::

::: answer chk:inap-set-cover
1. Üç küme, her karşıt çiftten bir tane. Böyle bir aile tam olarak bir noktayı kaçırır: noktanın her koordinatını bir küme belirler.
2. $X$'in ortalamasında. Rastgele ayrıtın ucu, $d_u$ ile orantılı bir olasılıkla $u$'dur. $d_u$ kopyayla her $A_{u,i}$ listesinin olasılığı aynı $1/|E|$'dir, dolayısıyla ortalama, küme sayısının $|E|$'ye bölümüdür.
3. Bütün dereceler $2$'dir ve dört ayrıt vardır, dolayısıyla $4 \cdot 2 \cdot 2 \cdot 2^2 = 64$ nokta vardır.
:::

::: answer chk:inap-hastad
1. İhlal eden $xyz$ atamaları $000$, $011$, $101$ ve $110$'dır. Tümceler $x \vee y \vee z$, $x \vee \bar y \vee \bar z$, $\bar x \vee y \vee \bar z$ ve $\bar x \vee \bar y \vee z$'dir.
2. O zaman $M = 18m$ olur ve oran $\frac{17}{18}$'e yakınsar. Bu daha zayıf bir sonuçtur.
3. Köşeleri değişkenler olan ve her $x + y = 1$ denklemi için bir $xy$ ayrıtı olan çizge için. Bir ayrıt ancak ve ancak denklemi sağlanıyorsa kesilir.
:::

::: answer chk:inap-goemans-williamson
1. Bir tarafın köşeleri için bir $v$ birim vektörü, öbür taraf için $-v$ alın. Her ayrıt bütün ağırlığıyla katkı yapar, dolayısıyla hiçbir değer daha büyük değildir. Rastgele düzlem $1$ olasılıkla $v$'yi $-v$'den ayırır, dolayısıyla bütün ayrıtları içeren kesimi bulur.
2. Değer $3 \cdot \frac{1 + 1/2}{2} = \frac94$'tür. En büyük kesimin $2$ ayrıtı vardır. Ortalama $3 \cdot \frac{120}{180} = 2$'dir, dolayısıyla algoritma $1$ olasılıkla en iyi bir kesim bulur.
3. Karşılaştırmada: bir ayrıt için eşitsizlik $w_{ij}$ ile çarpılır. $w_{ij} < 0$ olsaydı eşitsizlik yön değiştirirdi. $w(E) \leq 2\, \mathrm{maxcut}(G)$ sınırı için de gerekir.
:::

::: answer chk:inap-unique-games
1. Yalnızca ikincisi. Birincisinin alfabelerinde bir ve iki etiket vardır. Sonuncularda yedi ve iki etiket vardır.
2. Teorem, tek çözümlü oyunlar sanısının doğru olduğunu varsayar. $\mathrm{P} \neq \mathrm{NP}$'den bu bölüm yalnızca $\frac{16}{17} + \varepsilon$ sınırını elde eder ve $0.9 < \frac{16}{17}$'dir.
3. Solda herhangi etiketler, sağda düzgün dağılımlı rastgele etiketler alın. Her ayrıt $\frac1k$ olasılıkla sağlanır, dolayısıyla sağlanan oranın ortalaması $\frac1k$'dir. Bir etiketleme bu ortalamaya ulaşır.
:::

::: answer chk:inap-link-semidefinite
1. $J$'nin bütün elemanları $1$ olmak üzere $L = 3I - J$'dir. $J$'nin özdeğerleri $3, 0, 0$, dolayısıyla $L$'ninkiler $0, 3, 3$'tür. Sınır $\frac{3 \cdot 3}{4} = \frac94$'tür.
2. Ayrıt $1$ ve $2$ köşelerini birleştirsin ve $y = (\frac12, \frac12, 0)$ alın. İlk iki koordinatta $\operatorname{diag}(y) - \frac14 L$'nin dört elemanının hepsi $\frac14$, geri kalanı $0$'dır. Bu, pozitif yarı tanımlıdır. $1$ toplamı en büyük kesimdir. $L$'nin en büyük özdeğeri $2$'dir ve $\frac{n \lambda}{4} = \frac32$'dir.
:::

## Alıştırmalar

::: solution exr:inap-half-cut
(a) Her ayrıt, iki ucundan sonra geleninde sayılır. Orada önceki köşelere giden ayrıtların en az yarısı kesilir. Bütün köşeler üzerinden toplam, bütün ayrıtların en az yarısıdır.

(b) $1, 2, 3, 4$ döngüsünü ve $1, 3, 2, 4$ sırasını alın. $1$'i birinci tarafa koyun. $3$ köşesinin $1$'e ayrıtı yoktur, dolayısıyla iki taraf da olabilir ve onu ikinci tarafa koyarız. Şimdi $2$ ve $4$'ün her iki tarafta birer komşusu vardır ve her biri bir ayrıt keser. Sonuç $2$'dir, oysa $\{1, 3\}$, $\{2, 4\}$ kesimi $4$ ayrıtın hepsini içerir.
:::

::: solution exr:inap-vertex-cover-two
Sonunda her ayrıtın, seçilen bir ayrıtla ortak bir ucu vardır, dolayısıyla çıktı bir köşe örtüsüdür. $r$ ayrıt seçilmiş olsun. Bunların ortak ucu yoktur, dolayısıyla her köşe örtüsüne onlar için en az $r$ köşe gerekir. Çıktının $2r$ köşesi vardır. $r \geq 1$ ayrık ayrıtı olan ve başka hiçbir şeyi olmayan bir çizgede en küçük örtünün $r$ köşesi vardır ve çarpan $2$'dir.
:::

::: solution exr:inap-random-assignment
(a) Farklı değişkenler üzerinde üç literalli bir tümce, bu değişkenlerin sekiz atamasından tam olarak biri için yanlıştır. Demek ki $\frac78$ olasılıkla sağlanır. Ortalamaları toplayın.

(b) Değişkenleri birbiri ardına sabitleyin. Her kısmi atama için, geri kalan rastgele seçilirse sağlanan tümcelerin ortalama sayısı, hesaplanması kolay $m$ sayının toplamıdır. Doğru bir literali olan bir tümce $1$ verir. Doğru literali olmayan ve $r$ serbest literali olan bir tümce $1 - 2^{-r}$ verir. Bu ortalama, sonraki değişkenin iki değeri için olan ortalamaların ortalamasıdır. Ortalaması daha büyük olan değeri seçin. Ortalama hiç azalmaz ve sonunda sağlanan tümcelerin sayısıdır. Bu, @def:drnd-conditional-method içindeki yöntemdir.

(c) $m < 8$ ise en az $\frac78 m > m - 1$ tümce sağlanır. Bu sayı bir tam sayıdır, dolayısıyla $m$'dir.
:::

::: solution exr:inap-subset-sum
(a) Bu, ağırlıkları ve değerleri $w_i = v_i = a_i$, kapasitesi $B$ olan sırt çantası problemidir. @prop:inap-knapsack önermesini kullanın.

(b) $\varepsilon < \frac1B$ ise hata $\varepsilon \cdot \mathrm{opt} \leq \varepsilon B < 1$'den küçüktür, dolayısıyla cevap kesindir. Süre $\frac1\varepsilon > B$'ye göre polinomdur. Ama $B$'nin yalnızca yaklaşık $\log_2 B$ basamağı vardır, dolayısıyla bu, girdinin uzunluğuna göre polinom değildir.
:::

::: solution exr:inap-metric-tsp
$T$ en küçük kapsayan bir ağaç ve $\ell(T)$ uzunluğu olsun. En iyi bir turun bir ayrıtını çıkarın. Geri kalan bir kapsayan ağaçtır, dolayısıyla $\ell(T) \leq \mathrm{opt}$ olur.

(a) $T$'nin her ayrıtını iki kez alın. Çizge bağlantılıdır ve her derece çift sayıdır, dolayısıyla her ayrıtı bir kez kullanan kapalı bir yürüyüşü vardır (@thm:euler-trail). Uzunluğu $2 \ell(T) \leq 2\, \mathrm{opt}$'tur. Şehirleri bu yürüyüşteki ilk yerlerinin sırasıyla ziyaret edin ve başlangıca dönün. Bu turun her adımı, yürüyüşün bir parçasının yerine doğrudan yolu koyar. Üçgen eşitsizliği gereğince tur yürüyüşten uzun değildir.

(b) $D$ içindeki şehirlerin sayısı çift sayıdır (@thm:handshake). En iyi bir tur boyunca gidin ve $D$ içinde olmayan bütün şehirleri atlayın. Bu, $D$ içinden geçen kapalı bir yol verir ve uzunluğu en çok $\mathrm{opt}$'tur. Ayrıtları, birer atlayarak alındığında, $D$'nin iki mükemmel eşlemesidir ($|D| = 2$ için bu, bir ayrıtın gidişi ve dönüşüdür). Daha kısa olanın uzunluğu en çok $\frac12 \mathrm{opt}$'tur. Demek ki $D$ üzerinde en küçük uzunluklu bir mükemmel $M$ eşlemesi $\ell(M) \leq \frac12 \mathrm{opt}$ koşulunu sağlar. $T$ ve $M$'nin ayrıtlarını içeren, paralel ayrıtlara izin verilen çizgede her derece çift sayıdır. (a) maddesindeki gibi, uzunluğu en çok $\ell(T) + \ell(M) \leq \frac32 \mathrm{opt}$ olan bir tur elde ederiz. Bu, Christofides'in algoritmasıdır [@vazirani2001, Bölüm 3].
:::

::: solution exr:inap-small-values
Şemayı $\varepsilon = \frac{1}{p(|x|) + 1}$ ile çalıştırın. Süre $|x|$ ve $p(|x|) + 1$'e göre polinomdur, dolayısıyla $|x|$'e göre polinomdur. Değer en az $\mathrm{opt} - \varepsilon\, \mathrm{opt} > \mathrm{opt} - 1$'dir. Bir tam sayıdır, dolayısıyla en iyi değerdir.

Bağımsız bir kümenin büyüklüğü en çok, köşelerin $n$ sayısıdır. En büyüğünü bulmak $\mathrm{NP}$-zordur, dolayısıyla $\mathrm{P} \neq \mathrm{NP}$ ise bu türden bir şema yoktur. Bu, PCP teoremi olmadan, $\mathrm{NP}$-tamlıktan çıkar. $n^{1/\varepsilon}$ gibi bir süreyi dışlamaz. Sırt çantası için en iyi değer, üsteki bir sabit farkıyla, $2^{|x|}$ kadar büyük olabilir, çünkü değerler ikili sistemde yazılır. Demek ki böyle bir $p$ polinomu yoktur.
:::

::: solution exr:inap-compose
Fonksiyonlar $(f_1, g_1)$ ve $(f_2, g_2)$ olsun. $f = f_2 \circ f_1$ ve $g(x, y) = g_1(x, g_2(f_1(x), y))$ koyun. Bunlar polinom zamanda hesaplanır. En iyi değerler için
$$
\mathrm{opt}_R(f(x)) \leq \alpha_2\, \mathrm{opt}_Q(f_1(x)) \leq \alpha_1 \alpha_2\, \mathrm{opt}_P(x) .
$$
olur. $y$, $f(x)$'in, en iyi değere uzaklığı $r$ olan uygun bir çözümü olsun. O zaman $g_2(f_1(x), y)$, $f_1(x)$'in uzaklığı en çok $\beta_2 r$ olan uygun bir çözümüdür ve $g(x, y)$, $x$'in uzaklığı en çok $\beta_1 \beta_2 r$ olan uygun bir çözümüdür.
:::

::: solution exr:inap-clique-product
(a) $C$, $G$'nin bir kliğiyse elemanları $C$ içinde olan bütün listeler bir kliktir. Demek ki $\omega(G^{(k)}) \geq \omega(G)^k$ olur. Tersine, $K$, $G^{(k)}$'nin bir kliği olsun ve $K_i$, $i$ yerindeki elemanların kümesi olsun. $K_i$'nin iki farklı elemanı, birleştirilmiş iki listeden gelir, dolayısıyla $G$ içinde birleştirilmiştir. Buna göre $K_i$ bir kliktir ve $|K| \leq |K_1| \cdots |K_k| \leq \omega(G)^k$ olur.

(b) $\varepsilon \in (0, 1)$ verilsin ve $k$'yi $\rho^{1/k} \geq 1 - \varepsilon$ olacak şekilde seçin. Sabit $\varepsilon$ için bu bir sabittir. $G^{(k)}$ çizgesinin $n^k$ köşesi vardır ve polinom zamanda hesaplanır. Algoritma onda $|K| \geq \rho\, \omega(G)^k$ olan bir $K$ kliği bulur. $k$ tane $K_i$ kliğinden birinin en az $|K|^{1/k} \geq \rho^{1/k} \omega(G) \geq (1 - \varepsilon) \omega(G)$ köşesi vardır. Onu çıktı olarak verin. Bir çizgenin bağımsız kümesi, tümleyeninin bir kliğidir, dolayısıyla sabit bir oran bağımsız kümeler için bir şema verirdi. $\mathrm{P} \neq \mathrm{NP}$ ise @thm:inap-apx-hard ve @lem:inap-l-reduction bunu dışlar.
:::

::: solution exr:inap-sqrt-colours
$s = \lceil \sqrt n \, \rceil$ olsun. Bir $u$ köşesinin renksiz en az $s$ komşusu olduğu sürece iki yeni renk alın ve bu komşuları onlarla boyayın. Bu olanaklıdır: üç renkli uygun bir boyamada $u$'nun komşularında $u$'nun rengi yoktur, dolayısıyla onların üzerindeki çizge iki parçalıdır. Her bağlantılı parçada bir arama iki yanı bulur. Her turda en az $s$ köşe renk alır, dolayısıyla en çok $n/s \leq s$ tur ve en çok $2s$ renk vardır.

Şimdi her köşenin en çok $s - 1$ renksiz komşusu vardır. Geri kalanı, $s$ yeni renkle, köşe köşe boyayın. Her köşede bunlardan biri boştadır. Hepsi birlikte en çok $3s$ renktir.
:::

::: solution exr:inap-greedy-cover
İki satır her şeyi örter. $2^j$ sütunlu bir bloğun $2^{j+1}$ noktası vardır. $i = 1, \dots, k$ olmak üzere, $i$ numaralı turdan önce $2^{k-1}, \dots, 2^{k-i+1}$ sütunlu bloklar alınmış olsun. O zaman her satırda $1 + 2 + \dots + 2^{k-i} = 2^{k-i+1} - 1$ nokta kalmıştır ve kalan en büyük bloğun $2^{k-i+1}$ noktası vardır. Demek ki açgözlü kural bu bloğu alır. $k$ turdan sonra her şey örtülmüştür.

Noktaların sayısı $n = 2(2^k - 1) < 2^{k+1}$'dir, dolayısıyla $k > \log_2 n - 1$ olur. Oran $\frac k2 > \frac{\log_2 n - 1}{2} = \frac{\ln n}{2 \ln 2} - \frac12$'dir ve $\frac{1}{2 \ln 2} = 0.721\dots$ olur.
:::

::: solution exr:inap-label-trivial
Her sol köşeye aynı $a$ harfini verin. Şimdi $v$ sağ köşesindeki bir $e$ ayrıtı $\pi_e(a)$ etiketini ister. $v$'ye, ayrıtlarının en çok istediği etiketi verin. Ayrıtlarının en az $1/|\Sigma_V|$ oranı onu ister. Bütün $v$'ler üzerinden toplayın.

Demek ki her zaman $\mathrm{val}(\Gamma) \geq 1/|\Sigma_V|$ olur. @cor:inap-label-cover içinde $\mathrm{val}(\Gamma) \leq \eta$ durumu yalnızca $|\Sigma_V| \geq 1/\eta$ ise olanaklıdır. Daha küçük bir $\eta$ daha büyük bir alfabe ister.
:::

::: solution exr:inap-full-program
(a) Bir kesim bütün ayrıtları içeriyorsa $v$ ve $-v$ vektörleri $w(E)$ değerini verir ve hiçbir ayrıt ağırlığından fazla katkı yapamaz. Tersine, vektörlerin değeri $w(E)$ olsun. Birim vektörler kompakt bir küme olduğundan en iyi değere ulaşılır. Bütün ağırlıklar pozitiftir, dolayısıyla her ayrıt için $\langle v_i, v_j \rangle = -1$ ve buna göre $v_j = -v_i$ olur. Çizgenin her bağlantılı parçasında bütün vektörler, bir $v$ vektörü için $v$ ya da $-v$'dir. $v$'li köşeleri bir tarafa, $-v$'li köşeleri öbür tarafa koyun. Bütün ayrıtlar kesilir.

(b) Açısı $\theta$ olan $ij$ ayrıtı için $r_{ij} = \frac{1 + \cos\theta}{2} = \cos^2 \frac\theta2 = \sin^2 \frac{\pi - \theta}{2}$, ağırlığının programda eksik kalan oranı olsun. İpucu gereğince $r_{ij} \geq \bigl( \frac{\pi - \theta}{\pi} \bigr)^2$ olur. Demek ki ayrıt $1 - \frac\theta\pi \leq \sqrt{r_{ij}}$ olasılıkla kesilmez. $\sum w_{ij} r_{ij} \leq \varepsilon w(E)$ olduğunu biliyoruz. @thm:orth-cauchy-schwarz gereğince
$$
\sum_{ij} w_{ij} \sqrt{r_{ij}} \leq \sqrt{w(E)} \cdot \sqrt{\textstyle\sum_{ij} w_{ij} r_{ij}} \leq \sqrt\varepsilon\, w(E) .
$$
olur. Bu, kesilmeyen ayrıtların ortalama ağırlığını sınırlar.
:::

::: solution exr:inap-unique-perfect
Çizgenin bağlantılı bir parçasını ve onda bir $u$ köşesini alın. $u$'nun her $a$ etiketi için şunu yapın. $u$'dan başlayarak parçayı dolaşın. Bir köşenin etiketi varsa ve bir ayrıt yeni bir köşeye götürüyorsa, ayrıtın birebir örten fonksiyonu ya da onun tersi, yeni köşenin ayrıtı sağlayan tek etiketini verir. Bütün köşelerin etiketi olunca parçanın bütün ayrıtlarını kontrol edin. Hepsi sağlanıyorsa bu etiketlemeyi saklayın. Bir etiketleme bütün ayrıtları sağlıyorsa, $a$ onun $u$'daki etiketi olduğunda bulunur, çünkü bütün öbür etiketler zorunludur.

Her parçanın bütün ayrıtlarını sağlayan bir etiketlemesi varsa bunlar birlikte $\Gamma$'nın bütün ayrıtlarını sağlar. Bir parçanın böyle bir etiketlemesi yoksa $\mathrm{val}(\Gamma) < 1$ olur. Her parça için $k$ etiket denenir, dolayısıyla süre polinomdur. Parçalar birbirinden bağımsızdır. $k$ etiket ve $r$ parça için $k^r$ değil, $rk$ seçim deneriz.
:::

::: solution exr:inap-max-two-sat
*Gadget.* $a, b, c$'nin değerlerini sabitleyin ve bunların $j$ tanesi doğru olsun. İlk üç tümce $j$ verir. $\bar a \vee \bar b$, $\bar b \vee \bar c$, $\bar c \vee \bar a$ tümceleri $3 - \binom j2$ verir. $w$'li dört tümce $w = 1$ için $1 + j$, $w = 0$ için $3$ verir. Demek ki sağlanan tümcelerin en iyi sayısı $j + 3 - \binom j2 + \max(1 + j, 3)$'tür.

| $j$ | $0$ | $1$ | $2$ | $3$ |
|---|---|---|---|---|
| ilk altı tümce | $3$ | $4$ | $4$ | $3$ |
| $w$'li tümceler | $3$ | $3$ | $3$ | $4$ |
| toplam | $6$ | $7$ | $7$ | $7$ |

*İndirgeme.* $\varphi$, $m$ tümceli bir MAX-3SAT örneği olsun ve bunların $m_3$ tanesinin üç literali olsun. Bunların her birinin yerine, her seferinde yeni bir $w$ ile, on tümcesini koyun. Öbürlerini olduğu gibi bırakın. $c(y)$, $\varphi$'nin sağlanan tümcelerinin sayısı olmak üzere, eski değişkenlerin bir $y$ ataması için yeni değişkenlerin en iyi seçimi $6 m_3 + c(y)$ tümceyi sağlar. Demek ki $\mathrm{opt}' = 6 m_3 + \mathrm{opt}$ olur. $m_3 \leq m \leq 2\, \mathrm{opt}$ olduğundan $\mathrm{opt}' \leq 13\, \mathrm{opt}$ elde ederiz ve $\alpha = 13$ olur. Geri dönüş için bir $y'$ atamasını eski değişkenlere kısıtlayın. O zaman $c'(y') \leq 6 m_3 + c(y)$, dolayısıyla $\mathrm{opt} - c(y) \leq \mathrm{opt}' - c'(y')$ ve $\beta = 1$ olur.
:::

::: solution exr:inap-steiner
Dereceleri $d = 194$ ile sınırlı olan, @thm:inap-apx-hard içindeki köşe örtüsü probleminden bir L-indirgeme veriyoruz. @exr:inap-compose gereğince bu yeterlidir. $G = (V, E)$ çizgesinin $m$ ayrıtı olsun ve $\tau$ bir köşe örtüsünün en küçük büyüklüğü olsun.

$m \leq 1$ ise, tek köşesi bir terminal olan, en iyi değeri $0$ olan bir çizgeyi çıktı olarak verin ve $g$, $G$'nin en iyi bir örtüsünü döndürsün: boş küme ya da ayrıtın bir ucu. Şimdi $m \geq 2$ olsun. Yeni çizgenin köşeleri $V \cup E$'dir. $V$'nin bütün köşe çiftleri birleştirilir ve her $e \in E$ iki ucuyla birleştirilir. Bütün uzunluklar $1$'dir ve terminaller $E$'nin elemanlarıdır.

*Bir örtüden bir ağaca.* $C$ bir köşe örtüsü olsun. Köşelerini $|C| - 1$ ayrıtlı bir yolla ve her $e \in E$'yi $C$ içindeki uçlarından biriyle birleştirin. Ağacın $m + |C| - 1$ ayrıtı vardır.

*Bir ağaçtan bir örtüye.* $T$ bütün terminalleri içeren bir ağaç olsun ve $C$, onun $V$ içindeki köşelerinin kümesi olsun. $m \geq 2$ olduğundan her $e$ terminalinin $T$ içinde bir komşusu vardır. Olanaklı komşuları yalnızca iki ucudur, dolayısıyla $C$, $e$'nin bir ucunu içerir. Buna göre $C$ bir köşe örtüsüdür. Ağacın $m + |C|$ köşesi, dolayısıyla tam olarak $m + |C| - 1$ ayrıtı vardır.

Demek ki en küçük uzunluk $m + \tau - 1$'dir ve $|C| - \tau$, $T$'nin en iyi değere uzaklığıdır, dolayısıyla $\beta = 1$ olur. Bir köşe en çok $d$ ayrıt örter, dolayısıyla $m \leq d \tau$ olur. En iyi değer $(d + 1) \tau$'dan küçüktür ve $\alpha = d + 1 = 195$ olur.
:::

::: solution exr:inap-two-sat-vectors
*Program.* $x_0, x_1, \dots, x_n$ işaretlerini yazın; burada $i$ değişkeni $x_i = x_0$ ise doğrudur. Bir $a$ literalinin işareti $x_a = x_i$ ya da $x_a = -x_i$'dir ve literal $x_0 x_a = 1$ ise doğrudur. Bir literalli bir tümcenin değeri $\frac{1 + x_0 x_a}{2}$'dir. $a \vee b$ tümcesi yalnızca $x_0 x_a = x_0 x_b = -1$ ise yanlıştır. Değeri
$$
1 - \frac{(1 - x_0 x_a)(1 - x_0 x_b)}{4} = \frac12 \Bigl( \frac{1 + x_0 x_a}{2} + \frac{1 + x_0 x_b}{2} + \frac{1 - x_a x_b}{2} \Bigr) ,
$$
olur, çünkü $x_0^2 = 1$'dir. Bütün çarpanlar pozitiftir. İşaretlerin yerine, $v_a = \pm v_i$ olmak üzere $v_0, \dots, v_n$ birim vektörlerini koyun. Bütün tümceler üzerinden toplamın en büyük $\mathrm{sdp}$ değeri en az $\mathrm{opt}$'tur. Toplam iç çarpımlara göre doğrusaldır, dolayısıyla bu, yarı tanımlı bir programdır.

*Doğruluk.* @thm:inap-goemans-williamson ispatındaki gibi, hatası en çok $\eta m$ olan bir $X'$ matrisi buluruz ve $X = (X' + 2\eta I)/(1 + 2\eta)$ kullanırız. Bir $\frac{1 \pm X'_{ij}}{2}$ terimi, eski değerinin en az $\frac{1}{1 + 2\eta}$ katı olur. Bir atama ya da onun karşıtı tümcelerin yarısını sağlar, dolayısıyla $m \leq 2\, \mathrm{opt} \leq 2\, \mathrm{sdp}$ olur. $\eta = \varepsilon/4$ ile vektörlerin değeri en az $(1 - \varepsilon)\, \mathrm{sdp}$'dir.

*Yuvarlama.* Başlangıç noktasından geçen rastgele bir düzlem alın. $v_i$ ve $v_0$ aynı taraftaysa $i$ değişkeni doğrudur. $\theta$, $v_0, v_a, v_b$ vektörlerinden ikisinin arasındaki açı olsun. Bunlar $\frac\theta\pi \geq \alpha \frac{1 - \cos\theta}{2}$ olasılıkla ayrılır. $1 - \frac\theta\pi$ olasılıkla aynı taraftadırlar. Eşitsizliği $\pi - \theta$ açısı için kullanın:
$$
1 - \frac\theta\pi = \frac{\pi - \theta}{\pi} \geq \alpha \frac{1 - \cos(\pi - \theta)}{2} = \alpha \frac{1 + \cos\theta}{2} .
$$
Yuvarlamadan sonra işaretler yine $1$ ve $-1$'dir, dolayısıyla bir tümcenin değeri için formül onlar için geçerlidir. Bunun ortalaması, pozitif çarpanlarla olasılıkların bir toplamıdır. Her biri, programdaki teriminin en az $\alpha$ katıdır. Demek ki sağlanan tümcelerin ortalama sayısı en az $\alpha (1 - \varepsilon)\, \mathrm{sdp} \geq (\alpha - \varepsilon)\, \mathrm{opt}$'tur. $\varepsilon = 0.0005$ ile bu, $0.878\, \mathrm{opt}$'tan fazladır. Basamak sayısının sonlu olması, teoremdeki gibi, küçük bir orana mal olur ve bunun için yer vardır.
:::

::: solution exr:inap-descent
`examples/D14/approx` içindeki `TestVectors` testi $\mathbb{R}^n$ içindeki vektörlerle başlar, $5000$ tur yapar ve tohumu $(12, 8)$ olan PCG üretecini kullanır. Sekiz durumun hepsinde vektörlerin değeri $\frac{n\lambda}{4}$ ile $10^{-6}$ farkıyla uyuşur. $n$ tek sayı olmak üzere, $n$ köşeli döngü için bu $\frac n2 (1 + \cos\frac\pi n)$'dir.

| Çizge | Vektörler | En büyük kesim | Oran | Düzlemlerin ortalaması |
|---|---|---|---|---|
| döngü, $3$ | $2.2500$ | $2$ | $0.8889$ | $2.000$ |
| döngü, $5$ | $4.5225$ | $4$ | $0.8845$ | $4.000$ |
| döngü, $7$ | $6.6534$ | $6$ | $0.9018$ | $6.000$ |
| döngü, $9$ | $8.7286$ | $8$ | $0.9165$ | $8.000$ |
| tam, $4$ | $4.0000$ | $4$ | $1$ | $3.903$ |
| tam, $5$ | $6.2500$ | $6$ | $0.9600$ | $5.870$ |
| tam, $6$ | $9.0000$ | $9$ | $1$ | $8.555$ |
| Petersen | $12.5000$ | $12$ | $0.9600$ | $10.971$ |

Tek sayıda köşeli döngülerde komşuların açısı $\pi - \frac\pi n$'dir, dolayısıyla ortalama tam olarak $n - 1$'dir. $4$ ve $6$ köşeli tam çizgelerde vektörlerin değeri en büyük kesime eşittir, ama ortalama daha küçüktür. Toplamı $0$ olan bütün vektörler en iyidir ve iniş işaretleri bulmaz. Petersen çizgesinde ortalamanın vektörlerin değerine bölümü örneklemde $0.8777$'dir. Açılardan hesaplanan ortalama $10.984$'tür ve $10.984/12.5 = 0.8787$, $0.878567$ sabitinin üzerindedir.
:::

::: solution exr:inap-lean-cut
$u \neq v$ olan sabit bir $uv$ ayrıtı için, bütün $s$ fonksiyonlarının tam yarısı $u$'yu $v$'den ayırır: $s(u)$'yu değiştirmek iki yarı arasında birebir örten bir fonksiyondur. Her kesim ayrıtların yarısından azını içerseydi bütün $s$'ler üzerinden toplam fazla küçük olurdu.

```lean
import Mathlib.Algebra.BigOperators.Fin
import Mathlib.Data.Fintype.Pi
import Mathlib.Tactic

open Finset

/-- For two different vertices, exactly half of the choices separate them. -/
theorem separated {n : ℕ} {u v : Fin n} (huv : u ≠ v) :
    2 * (univ.filter fun s : Fin n → Bool => s u ≠ s v).card = 2 ^ n := by
  have flip : (univ.filter fun s : Fin n → Bool => s u ≠ s v).card
      = (univ.filter fun s : Fin n → Bool => ¬ s u ≠ s v).card := by
    refine card_bij' (fun s _ => Function.update s u (!s u))
      (fun s _ => Function.update s u (!s u)) ?_ ?_ ?_ ?_
    · intro s hs
      simp only [mem_filter, mem_univ, true_and] at hs ⊢
      rw [Function.update_self, Function.update_of_ne huv.symm]
      revert hs
      cases s u <;> cases s v <;> simp
    · intro s hs
      simp only [mem_filter, mem_univ, true_and] at hs ⊢
      rw [Function.update_self, Function.update_of_ne huv.symm]
      revert hs
      cases s u <;> cases s v <;> simp
    · intro s _
      simp
    · intro s _
      simp
  have all := card_filter_add_card_filter_not (s := (univ : Finset (Fin n → Bool)))
    (fun s => s u ≠ s v)
  have total : (univ : Finset (Fin n → Bool)).card = 2 ^ n := by simp
  omega

theorem exists_large_cut {n : ℕ} (E : Finset (Fin n × Fin n)) (h : ∀ e ∈ E, e.1 ≠ e.2) :
    ∃ s : Fin n → Bool, E.card ≤ 2 * (E.filter fun e => s e.1 ≠ s e.2).card := by
  by_contra none
  push Not at none
  have small : ∑ s : Fin n → Bool, 2 * (E.filter fun e => s e.1 ≠ s e.2).card
      < ∑ _s : Fin n → Bool, E.card :=
    sum_lt_sum_of_nonempty univ_nonempty fun s _ => none s
  have swap : ∑ s : Fin n → Bool, 2 * (E.filter fun e => s e.1 ≠ s e.2).card
      = ∑ e ∈ E, 2 * (univ.filter fun s : Fin n → Bool => s e.1 ≠ s e.2).card := by
    simp only [card_filter, mul_sum]
    exact sum_comm
  rw [swap, sum_congr rfl fun e he => separated (h e he)] at small
  simp [mul_comm] at small
```
:::
