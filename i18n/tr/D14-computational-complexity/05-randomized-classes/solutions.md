---
title: Çözümler
source: content/D14-computational-complexity/05-randomized-classes/solutions.md
source_hash: "3a19d8cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bppr-opening
1. $Dr$'nin her elemanı $r_1 + r_2 + r_3$'tür. Bu yalnızca $r = (0, 0, 0)$ için $0$'dır. Demek ki bir vektör hata bulmaz.
2. Sabit bir $r \neq 0$ için $Dr = 0$ olan $D \neq 0$ matrisleri vardır. $r$'yi bilen bir rakip, böyle bir $D$ ile $C = AB - D$ alabilir.
3. $r_j$'nin on değerinden en çok biri $(Dr)_i = 0$ verir. Demek ki test hatayı en az $\frac{9}{10}$ olasılıkla bulur.
:::

::: answer chk:bppr-classes
1. Evet. Makineyi $7$ kez çalıştırın ve bir çalıştırma kabul ederse kabul edin. Bir $x \in A$ en çok $0.9^7 = 0.478\ldots < \frac12$ olasılıkla kaçırılır.
2. $\mathrm{BPP}$ ve $\mathrm{ZPP}$ için: “kabul” ve “ret” cevaplarının yerlerini değiştirin. $\mathrm{RP}$ için iki koşul farklıdır. $\mathrm{PP}$ için $\frac12$ değeri yanlış tarafa gider.
3. Markov eşitsizliği gereğince en çok $\frac{1}{10}$ olasılıkla.
:::

::: answer chk:bppr-amplify
1. Hata en çok $\exp(-2k \cdot \frac{1}{16}) = e^{-k/8}$'dir. Bu, $k = 81$ için $e^{-10}$'dan küçüktür.
2. Hoeffding eşitsizliği bağımsız değişkenler ister. Aynı paralarla bütün çalıştırmalar aynı cevabı verir ve oylama hiçbir şeyi değiştirmez.
3. $Y = A$ ve $N = \overline{A}$.
:::

::: answer chk:bppr-identity
1. $x$ kapısı, $x \times x$ kapısı, bunun karesi, yeniden karesi ve son kapı ile $x$'in toplamı $x^8 + x$ verir.
2. Sabit terimi $0$ olan, sıfırdan farklı her polinom için; örneğin $x_1$.
3. $1$ modülüne göre değer her zaman $0$'dır, dolayısıyla bu tur hiçbir şey bulmaz. Teorem bundan etkilenmez, çünkü ispat yalnızca $k$'nin $v$'yi bölmeyen bir asal olduğu turları sayar.
:::

::: answer chk:bppr-sigma-two
1. Eksik kelime $a$ ise iki kaydırmada ortak bir kelime ancak ve ancak $a \oplus u_1 = a \oplus u_2$, yani $u_1 = u_2$ ise eksiktir. Bunlar $256$ ikilinin $16$'sıdır.
2. Elemanlar için $2^m \cdot m^{-m} < 1$ sınırında. Eleman olmayanlar için $m \cdot |S_x| < 2^m$ eşitsizliğinde.
3. Teorem $\mathrm{NP} \subseteq \mathrm{BPP} \subseteq \Pi_2^p$ verir. Ama $\mathrm{NP} \subseteq \Pi_2^p$ hiçbir varsayım olmadan geçerlidir: öne, kelimesi kullanılmayan bir $\forall$ niceleyicisi koyun.
:::

::: answer chk:bppr-walks
1. Matrisin dört elemanı da $1$'dir ve özdeğerleri $2$ ile $0$'dır. Demek ki $\lambda(G) = 0$ olur.
2. Matris yalnızca yönsüz bir çizge için simetriktir. Aralığın ispatı ortonormal özvektörleri ve karelerin toplamlarını kullanır. Ayrıca yönlü bir çizgede yürüyüş, $t$'ye ulaşılabilen köşelerin dışına çıkabilir.
3. Bir blok, kendinden önceki bloğun bittiği yerde başlar ve bu, $C$'nin herhangi bir köşesi olabilir.
:::

::: answer chk:bppr-expanders
1. Tam olarak $e(S, V) = d |S|$, çünkü birinci sınırdaki kök $0$'dır. Bu, $d$-düzenli bir çizgenin tanımıdır.
2. Hayır. İkinci özdeğer $2 \cos \frac{2 \pi}{n}$, $2$'ye yakınsar, dolayısıyla $\lambda / d$, $1$'e yakınsar.
3. $n = 3$. Dokuz köşenin numaraları $0, \dots, 8$'dir ve $s_0 = s_1 = s_2 = s_3 = 2$, $s_4 = 1$ olur.
:::

::: answer chk:bppr-gabber-galil
1. Satırda: $(0, 1)$, $(2, 1)$ ve iki kez $(1, 1)$, çünkü $2y + 1 = 3 \equiv 0$. Sütunda: $(1, 0)$, $(1, 2)$ ve iki kez $(1, 1)$.
2. $F(0, 0) = 0$ eşitliğinde. $(0, 0)$ noktasını bütün dönüşümler kendisine gönderir ve orada hiçbir ağırlık yardımcı olmaz.
3. Yalnızca son durumun 1. maddesi $3.525$'ten büyük bir değer verir. Orada $K(z) = \frac{3}{\sqrt 2} \cos \alpha + \frac{2}{\sqrt 2} \cos \beta$'dır, dolayısıyla $\alpha$ ve $\beta$, $0$'a yakındır. Bunlar, $|a|$ ve $|b|$'nin $n$'ye göre küçük olduğu noktalardır.
:::

::: answer chk:bppr-coins
1. Paraların $L$ sayısı en çok $3 \log n$'dir, dolayısıyla en çok $n^3$ çalıştırma vardır.
2. $2^{(\log n)^2} = n^{\log n}$ rastgele seçim kelimesi vardır ve zaman yaklaşık $n^{\log n + 2}$'dir. Bu, her polinomdan büyüktür.
3. Bu bölümün teoremleriyle çıkmaz. $\mathrm{PIT}$, $\mathrm{coRP}$ içindedir ama $\mathrm{BPP}$ için tam olduğu bilinmiyor.
:::

::: answer chk:bppr-link-mixing
1. $1$'dir. Bir adımdan sonra dağılım düzgündür. $0$ anında uzaklık $\frac12 > \frac14$'tür.
2. Bir ilmek olmadan $G$, bir ayrıt ya da uzunluğu çift sayı olan bir döngü gibi iki parçalı olabilir. O zaman yürüyüş her adımda yan değiştirir ve dağılımı düzgün dağılıma hiçbir zaman yaklaşmaz.
:::

## Alıştırmalar

::: solution exr:bppr-freivalds-error
1. @prop:bppr-freivalds önermesinin ispatında $r_j$ dışındaki bütün elemanları sabitleyin. $r_j$'nin $2^b$ değerinden en çok biri $(Dr)_i = 0$ yapar. Demek ki bir test hatayı en çok $2^{-b}$ olasılıkla kaçırır.
2. Bir test $3n^2$, yani $3 \cdot 10^6$ çarpma yapar, $30$ test ise $9 \cdot 10^7$ çarpma yapar. İkisinin de hatası en çok $2^{-30}$'dur. Ama $b = 30$ ile $Br$ ve $A(Br)$'deki sayılar $30$ ikili basamak daha uzundur. $64$ bitlik kelimeleri olan bir bilgisayarda, sayılar bir kelimeye sığdığı sürece büyük $b$'li tek bir test daha hızlıdır.
:::

::: solution exr:bppr-rp-closure
$M_A$ ve $M_B$ makineler olsun. Birleşim için ikisini de yeni paralarla çalıştırın ve biri kabul ederse kabul edin. Bir $x \in A \cup B$, bunlardan biri tarafından en az $\frac12$ olasılıkla kabul edilir. İkisinin de dışındaki bir $x$ hiçbir zaman kabul edilmez.

Kesişim için $M_A$'yı iki kez, $M_B$'yi iki kez çalıştırın. $M_A$'nın en az bir çalıştırması ve $M_B$'nin en az bir çalıştırması kabul ederse kabul edin. $x \in A \cap B$ için bu, en az $\frac34 \cdot \frac34 = \frac{9}{16} > \frac12$ olasılıkla olur. $x$ kümelerden birinin içinde değilse, o kümenin makinesi hiçbir zaman kabul etmez.
:::

::: solution exr:bppr-bpp-complement
Kabul durumu ile ret durumunun yerlerini değiştirin. $\mathrm{BPP}$ için kabul olasılığı $1 - q$ olur ve $q \geq \frac23$ ile $q \leq \frac13$ rollerini değiş tokuş eder. $\mathrm{ZPP}$ için “?” cevabı kalır ve öbür iki cevap yine hiçbir zaman yanlış değildir.

$\mathrm{RP}$ için yeni makine bir $x \notin A$ kelimesini her zaman kabul eder, ama bir $x \in A$ kelimesini de $\frac12$'ye varan bir olasılıkla kabul edebilir. $\mathrm{PP}$ için yeni makine $x \notin A$ kelimesini en az $\frac12$ olasılıkla kabul eder, ama tanım $\frac12$'den fazlasını ister.
:::

::: solution exr:bppr-runs
Hata en çok $e^{-2k/36} = e^{-k/18}$'dir. $\frac{k}{18} \geq 9 \ln 10 = 20.72\ldots$ olmalıdır, yani $k \geq 373.02$. Demek ki $374$ çalıştırma yeter.

`VoteError` fonksiyonu kesin değerler verir. Tek sayı olan $k$ için hata, $k$ büyüdükçe azalır ve hatanın en çok $10^{-9}$ olduğu ilk $k$ tek sayısı $305$'tir. `TestVote` testi bunu kontrol eder.
:::

::: solution exr:bppr-weak-rp
1. Makineyi $n$ kez çalıştırın ve bir çalıştırma kabul ederse kabul edin. $x \in A$ için bütün çalıştırmalar en çok $\bigl( 1 - \frac1n \bigr)^n \leq \frac1e < \frac12$ olasılıkla reddeder. Bir $x \notin A$ hiçbir zaman kabul edilmez.
2. $n^c$ çalıştırma alın. O zaman $\bigl( 1 - n^{-c} \bigr)^{n^c} \leq \frac1e$ olur.
3. Yaklaşık $2^n$ çalıştırma gerekir ve bu polinom değildir. Gerçekten de $\mathrm{NP}$ içindeki her kümenin, hiçbir zaman yanlış yere kabul etmeyen ve bir $q$ polinomu için her elemanı en az $2^{-q(n)}$ olasılıkla kabul eden bir makinesi vardır: paralarla bir sertifika seçin.
:::

::: solution exr:bppr-zpp-root
1. Kare olmayan $\frac{p - 1}{2}$ sayı vardır ve hepsi $p \leq 2^\tau$'dan küçüktür. $\tau$ en küçük ve $p$ tek sayı olduğundan $2^\tau < 2p$ olur. $p = 3$ için $2^\tau = 4$ ve olasılık $\frac14$'tür. $p \geq 5$ için olasılık $\frac{p - 1}{4p} \geq \frac15$'ten büyüktür. Her durumda en az $\frac16$'dır.
2. Makine önce polinom zamanda $p$'nin asal olup olmadığını [@agrawal2004] ve $a^{(p - 1)/2} \equiv 1$ ile $a$'nın sıfırdan farklı bir kare olup olmadığını test eder. Değilse reddeder. Sonra en çok $4$ kez $z$ seçer ve her $z$'yi $z^{(p - 1)/2}$ kuvvetiyle test eder. Hiçbir seçim iyi değilse “?” cevabını verir. Bunun olasılığı en çok $\bigl( \frac56 \bigr)^4 = 0.482\ldots < \frac12$'dir. İyi bir $z$ ile, Tonelli algoritmasını kullanarak bir $b$ karekökü hesaplar. İki karekök $b$ ve $p - b$'dir. Küçük olanı alır ve $i$ numaralı basamağa bakar. Bu cevap her zaman doğrudur.
3. İlk iyi $z$'ye kadarki seçimlerin sayısının ortalaması en çok $6$'dır. Demek ki beklenen zaman en çok, testiyle birlikte bir seçimin zamanının altı katı artı geri kalanın zamanıdır.
:::

::: solution exr:bppr-np-in-bpp
$\mathrm{RP} \subseteq \mathrm{NP}$ her zaman geçerlidir. $\mathrm{RP}$ polinom zamanlı indirgemeler altında kapalıdır, dolayısıyla öbür kapsama için $\mathrm{SAT} \in \mathrm{RP}$ olduğunu göstermek yeter [@ko1982].

$M$, $\mathrm{SAT} \in \mathrm{BPP}$ için bir makine olsun. $\varphi$'nin $m \geq 1$ değişkeni olsun. Yeterince çok, yani $m$'ye göre polinom sayıda çalıştırmayla bir oylama yaparak, aşağıdaki her soruda hatası en çok $\frac{1}{2m}$ olan bir $M'$ makinesi elde ederiz.

Yeni makine değişkenlere birbiri ardına değer verir. $x_1, \dots, x_{i - 1}$ değerlerini aldığında $M'$'ye, bu değerlerle ve $x_i = 1$ ile formülün sağlanabilir olup olmadığını sorar. Cevap evetse $x_i = 1$, aksi hâlde $x_i = 0$ koyar. Sonunda $\varphi$'nin bu atamadaki değerini hesaplar ve ancak ve ancak bu doğruysa kabul eder.

$\varphi$ sağlanamazsa makine hiçbir zaman kabul etmez. $\varphi$ sağlanabilir olsun. $M'$'nin $m$ cevabının hepsi doğruysa her adımda formül sağlanabilir kalır ve sondaki atama iyidir. Yanlış cevap alan ilk soruyu ele alalım. Oraya kadarki sorular hatasız çalışmanın sorularıdır; bunlar $m$ sabit formüldür. Demek ki birleşim sınırı gereğince yanlış bir cevabın olasılığı en çok $m \cdot \frac{1}{2m} = \frac12$'dir.
:::

::: solution exr:bppr-pp-complement
1. $2^m$ rastgele seçim kelimesinden $N$ tanesi $M$'yi kabule götürsün. Yeni makine $q' = \frac{N}{2^m} \bigl( 1 - 2^{-m} \bigr)$ olasılıkla kabul eder. $x \in A$ ise $N \geq 2^{m - 1} + 1$ ve
$$ q' \geq \Bigl( \frac12 + 2^{-m} \Bigr) \bigl( 1 - 2^{-m} \bigr) = \frac12 + 2^{-m - 1} - 2^{-2m} > \frac12 , $$
çünkü $m + 1 < 2m$'dir. $x \notin A$ ise $N \leq 2^{m - 1}$ ve $q' \leq \frac12 (1 - 2^{-m}) < \frac12$ olur.
2. Yeni makinenin iki cevabının yerlerini değiştirin. Makine $x$'i $1 - q'$ olasılıkla kabul eder. Bu, tam olarak $x \notin A$ için $\frac12$'den büyüktür. İkiden az para kullanan bir makine, kullanmadığı iki para daha atabilir.
:::

::: solution exr:bppr-promise
1. *$\mathrm{prBPP}$ içinde.* Para atan bir makine $M$'yi $x$ üzerinde en çok $t$ adım simüle eder ve $M$'nin paralarını kendi paralarından alır. $M$'nin durumunu, kafalarını ve ziyaret edilen hücrelerini tek bir kelime olarak tutar. $M$, $t$ adımda her şeridin en çok $t$ hücresini ziyaret eder, dolayısıyla bu kelimenin uzunluğu $|\langle M, x, 1^t \rangle|$'ye göre polinomdur. Her adım için makine $M$'nin tablosunda arama yapar ve kelimeyi yeniden yazar; bunun zamanı bu uzunluğa göre polinomdur. $M$ bu süre içinde kabul ederse kabul eder, bütün öbür durumlarda reddeder. Olasılık, $Y$ ve $N$'nin tanımındaki olasılıktır ve zaman $\langle M, x, 1^t \rangle$'nin uzunluğuna göre polinomdur.

*Bir indirgeme.* $(Y', N')$, $p(n)$ adım içinde duran bir $M$ makinesiyle $\mathrm{prBPP}$ içinde olsun. $x \mapsto \langle M, x, 1^{p(|x|)} \rangle$ fonksiyonu polinom zamanda hesaplanabilir, çünkü $M$ sabittir ve $p$ bir polinomdur. $Y'$'yi $Y$'nin içine, $N'$'yi $N$'nin içine gönderir.

2. $Y$ kümesi için bir makine, *bütün* öbür kelimeleri en az $\frac23$ olasılıkla reddetmelidir; $M$'nin $\frac12$ ya da $0.6$ olasılıkla kabul ettiği bir $\langle M, x, 1^t \rangle$ kelimesini de. Simülasyon böyle kelimeleri $\frac12$ ya da $0.6$ olasılıkla kabul eder.
:::

::: solution exr:bppr-bpp-bpp
$\mathrm{BPP} \subseteq \mathrm{BPP}^A$ kapsaması geçerlidir, çünkü bir makinenin soru sorması gerekmez. $M$, $B$'ye $A$ kâhiniyle $p(n)$ zamanda karar veren kâhinli bir makine olsun. Bir çoğunluk oyu, hatasını en çok $\frac16$'ya indirir; @thm:bppr-amplification teoreminin ispatı bir kâhinle değişmez. Öyleyse $M$'nin hatası bu olsun ve zaman için yine $p(n)$ yazalım.

$M_A$, $A \in \mathrm{BPP}$ için bir makine olsun. Polinom sayıda çalıştırmalı bir oylamayla, uzunluğu en çok $p(n)$ olan her soruda en çok $\frac{1}{6 p(n)}$'lik bir hata elde ederiz. Yeni makine $M$'yi $x$ üzerinde simüle eder. Kâhine bir soru sormak yerine bu oylamayı kullanır.

$M$'nin paralarını sabitleyin. Doğru cevaplarla $M$ en çok $p(n)$ soru sorar ve bunlar sabit kelimelerdir. Oylamanın bir cevabı yanlışsa, ilk yanlış cevap bu sorulardan birine verilmiştir. Birleşim sınırı gereğince bunun olasılığı en çok $p(n) \cdot \frac{1}{6 p(n)} = \frac16$'dır. Demek ki yeni makine en çok $\frac16 + \frac16 = \frac13$ olasılıkla yanılır ve $B \in \mathrm{BPP}$ olur.
:::

::: solution exr:bppr-mixing-same
1. Ortalama $\frac{e(S, S)}{|S|}$'dir. $T = S$ ile @lem:bppr-mixing gereğince
$$ e(S, S) \leq \frac{d |S|^2}{n} + \lambda |S| \Bigl( 1 - \frac{|S|}{n} \Bigr) . $$
$|S|$'ye bölün: ortalama en çok $\lambda + (d - \lambda) \frac{|S|}{n}$'dir.
2. Sayım, her köşede $\frac{24}{5} = 4.8$ ayrıttır. Sınır $5.325 + \frac{8 - 5.325}{5} = 5.86$'dır.
3. $S$, bir tam alt çizgenin $m$ köşesinin kümesi olsun. Ortalama $m - 1$'dir. Böylece $m \bigl( 1 - \frac{d - \lambda}{n} \bigr) \leq \lambda + 1$ ve
$$ m \leq \frac{(\lambda + 1) \, n}{n - d + \lambda} . $$
Büyük $n$ için bu yaklaşık $\lambda + 1$'dir.
:::

::: solution exr:bppr-diameter
1. @lem:bppr-converge gereğince $u$'dan $t$ adımdan sonra $v$'de olma olasılığı en az $\frac1n - \sigma^t > 0$'dır. Demek ki $t$ adımlık bir yürüyüş vardır.
2. $t$, $t > \frac{\ln n}{\ln(1/\sigma)}$ olan en küçük tam sayı olsun. O zaman $\sigma^t < \frac1n$ ve $t \leq \frac{\ln n}{\ln(1/\sigma)} + 1$ olur. Uzaklık en çok bir yürüyüşün uzunluğu kadardır.
3. @thm:bppr-gabber-galil ve @lem:bppr-converge gereğince $\sigma = \frac{5 \sqrt 2}{8} = 0.88388$ kullanabiliriz. $\ln 10^6 = 13.816$ ve $\ln \frac1\sigma = 0.12343$ ile oran $111.9$'dur. Demek ki bir milyon köşenin herhangi ikisi arasındaki uzaklık en çok $112$'dir.
:::

::: solution exr:bppr-independent
1. $T = S$ ve $e(S, S) = 0$ ile @lem:bppr-mixing içindeki birinci sınır $\frac{d |S|^2}{n} \leq \lambda |S| \bigl( 1 - \frac{|S|}{n} \bigr)$ verir. $S \neq \emptyset$ için $|S|$'ye bölün: $(d + \lambda) \frac{|S|}{n} \leq \lambda$.
2. $\lambda = 5.3254$ ile sınır $25 \cdot \frac{5.3254}{13.3254} = 9.99$'dur, dolayısıyla $|S| \leq 9$ olur. $G_5$'in bir $(x, y)$ köşesinde ancak ve ancak $2y$, $2y + 1$, $2x$ ya da $2x + 1$ sayılarından biri $5$ modülüne göre $0$ ise, yani $x$ ya da $y$, $0$ ya da $2$ ise bir ilmek vardır. Demek ki yalnızca $x, y \in \{1, 3, 4\}$ olan dokuz köşe $S$'de olabilir. Bu dokuz köşenin alt kümeleri arasında yapılan bir arama, en büyük değerin $4$ olduğunu gösterir; örneğin $(1, 3)$, $(1, 4)$, $(3, 1)$, $(4, 1)$.
:::

::: solution exr:bppr-matching
1. $x_1, \dots, x_m$ özdeğerler ve $E(t) = \prod_j (1 + x_j t) = \sum_k e_k t^k$ olsun. $t$'nin biçimsel kuvvet serileri olarak
$$ \frac{E'(t)}{E(t)} = \sum_j \frac{x_j}{1 + x_j t} = \sum_{i \geq 1} (-1)^{i - 1} p_i \, t^{i - 1} , \qquad p_i = \sum_j x_j^i , $$
ve $\sum_j x_j^i$, $X^i$'nin izidir. $E'(t) = E(t) \cdot \sum_i (-1)^{i-1} p_i t^{i-1}$ içinde $t^{k - 1}$'in katsayılarını karşılaştırın.
2. $E_k = k! \, e_k$ koyun. Özdeşliği $(k - 1)!$ ile çarpın:
$$ E_k = \sum_{i = 1}^k (-1)^{i - 1} \frac{(k - 1)!}{(k - i)!} \, E_{k - i} \, p_i , \qquad E_0 = 1 . $$
Bütün çarpanlar tam sayıdır. Devre $O(m^4)$ kapıyla $X^2, \dots, X^m$ kuvvetlerini, sonra $p_i$ izlerini ve sonra $O(m^2)$ çarpımla $E_1, \dots, E_m$'yi hesaplar. Tam sayı çarpanlar en çok $m^m$'dir ve $O(m \log m)$ ikili basamakları vardır. Her biri $1$ sabitinden, iki katını alma ve toplamayla, $O(m \log m)$ kapıyla hesaplanır. Demek ki büyüklük $m$'ye göre polinomdur ve $E_m = m! \, e_m = m! \det X$ olur.
3. $G$'nin $m$ köşesi olsun. Tutte matrisinin elemanlarını, yani $0$ ya da $\pm x_{ij}$'yi, devreye koyun. Sonuç $m! \det T(G)$'dir. @thm:gmx-tutte-matrix gereğince bu, ancak ve ancak $G$'nin bir mükemmel eşlemesi varsa sıfırdan farklı bir polinomdur. Demek ki $G \mapsto C_G$, mükemmel eşlemesi olmayan çizgelerin $\mathrm{PIT}$'e polinom zamanda hesaplanabilen bir indirgemesidir. @thm:bppr-pit gereğince bu çizgelerin kümesi $\mathrm{coRP}$ içindedir ve mükemmel eşlemesi olan çizgelerin kümesi $\mathrm{RP}$ içindedir.

@alg:gmx-tutte-test, rankı bölme yapabildiği bir yerde, bir asal modülüne göre eleme yaparak hesaplar. Bu çok daha hızlıdır. Özdeşlik testi ne bölmeye ne de bilinen bir asala ihtiyaç duyar ve determinantlar hakkında küçük devre dışında hiçbir şey kullanmaz.
:::

::: solution exr:bppr-gap-diameter
1. @lem:bppr-walk-gap lemmasının ispatının üst uç kısmında, $a$'dan $b$'ye en kısa bir yol alın. Bu yolun $l \leq \Delta$ ayrıtı vardır ve $\frac1n \leq l (d - \mu)$ olur. Demek ki $d - \mu \geq \frac{1}{n \Delta}$ olur. Bu madde için ilmek gerekmez.
2. Bir $f$ birim özvektörü için alt uçtaki formül $d + \mu \geq 2 \sum_v \ell_v f_v^2 \geq 2$ verir. Böylece
$$ \lambda(G) \leq d - \min \Bigl( 2, \frac{1}{n \Delta} \Bigr) = d - \frac{1}{n \Delta} . $$
3. Çizge $2m$ köşeli ve $(m - 1)$-düzenlidir. *Uzaklıklar.* $w$ ve $w'$, iki parçanın öbür köşeleri olsun. Bir parçada aralarında ayrıt olmayan tek ikili $u, v$ ya da $u', v'$'dir ve uzaklığı $2$'dir. $w, u, u', w'$ yolunun uzunluğu $3$'tür; $u, u', w', v'$ ve $v, v', w', u'$ yollarınınki de öyle. Öbür ikililer daha yakındır. $w$'den $w'$'ye uzaklık $3$'tür, çünkü her yol $uu'$ ya da $vv'$ ayrıtını kullanmak zorundadır. Demek ki $\Delta = 3$ olur.

*Aralık.* Birinci parçada $f = 1$, ikinci parçada $f = -1$ olsun. Bu, $\mathbf{1}$'e ortogonaldir ve $\|f\|^2 = 2m$ olur. @eq:bppr-dirichlet içinde yalnızca $uu'$ ve $vv'$ ayrıtları, her biri $4$ ile, sayılır. Böylece $\langle (d I - A) f, f \rangle = 8$ olur. $f$'yi birinci dışındaki özvektörlerin tabanında yazın. O zaman $\frac{8}{2m}$, $d - \mu$ sayılarının ağırlıklı bir ortalamasıdır, dolayısıyla en az bir $d - \mu$ en çok $\frac4m$'dir.
:::

::: solution exr:bppr-lower-bound
A. Nilli [@nilli1991], ikinci en büyük özdeğer için daha keskin bir sınır ispatlar. Mutlak değerlerin en büyüğü olan $\lambda$ için aşağıdaki sayım yeter.

*Kapalı yürüyüşler.* Bir $v$ köşesini ve $k \geq 1$ sayısını sabitleyin. $A^{2k}$'nin $(v, v)$'deki elemanı, $v$'den $v$'ye $2k$ uzunluğundaki yürüyüşlerin sayısıdır; burada bir yürüyüş bir ayrıt dizisidir. Bunlardan birçoğunu buluruz. $k$ tanesi “ileri” ve $k$ tanesi “geri” olan, hiçbir başlangıç parçasında “geri” sayısı “ileri” sayısından fazla olmayan bir $2k$ işaret dizisi alın. Bu dizilerin sayısı $C_k = \frac{1}{k + 1} \binom{2k}{k}$ Catalan sayısıdır. Yürüyüş, ileri kullandığı ve henüz geri kullanmadığı ayrıtların bir yığınını tutar. “Geri”de yığının en üstteki ayrıtını yeniden kullanır ve onu yığından çıkarır. “İleri”de, bulunduğu köşede yığının en üstteki ayrıtı olmayan bir ayrıtı kullanır ve onu yığına koyar. En az $d - 1$ seçim vardır. Sonunda yığın boştur ve yürüyüş $v$'dedir. Bu, ilmekler ve paralel ayrıtlar için de işler.

Ayrıt dizisinden işaretleri bulabiliriz: bir adım, ancak ve ancak yığının en üstteki ayrıtını kullanıyorsa “geri”dir. Demek ki farklı seçimler farklı yürüyüşler verir ve eleman en az $C_k (d - 1)^k$'dir.

*İz.* $A^{2k}$'nin izi, bütün özdeğerler üzerinden $\mu^{2k}$ sayılarının toplamıdır. Böylece
$$ d^{2k} + (n - 1) \lambda^{2k} \geq n \, C_k (d - 1)^k . $$
$k$, $d^{2k} \leq n$ olan en büyük tam sayı olsun. $n \geq d^2$ için $k \geq 1$ olur. O zaman $d \geq 3$ olduğundan $C_k (d - 1)^k \geq 2$ olur ve
$$ \lambda^{2k} \geq C_k (d - 1)^k - \frac{d^{2k}}{n} \geq C_k (d - 1)^k - 1 \geq \frac12 C_k (d - 1)^k . $$
$\binom{2k}{k}$ sayısı, toplamı $4^k$ olan $2k + 1$ tane $\binom{2k}{i}$ sayısının en büyüğüdür. Böylece $C_k \geq \frac{4^k}{(k + 1)(2k + 1)}$ ve
$$ \lambda \geq 2 \sqrt{d - 1} \; \bigl( 2 (k + 1)(2k + 1) \bigr)^{-1/(2k)} . $$
$n$ büyürken $k$ sınırsız büyür ve son çarpan $1$'e yakınsar. Bu çarpan yalnızca $n$ ve $d$'ye bağlıdır ve ona $1 - \varepsilon_n$ deriz. $n < d^2$ için $\varepsilon_n = 1$ koyun.
:::

::: solution exr:bppr-eigenvalues
`examples/D14/random` içindeki `OtherEigenvalue` fonksiyonu @fig:bppr-eigenvalues içindeki değerleri verir. Bunlardan bazıları şunlardır:

| $n$ | $2$ | $4$ | $6$ | $7$ | $8$ | $9$ | $10$ | $16$ | $20$ | $40$ |
|---|---|---|---|---|---|---|---|---|---|---|
| $\lambda(G_n)$ | $4$ | $4.828$ | $5.545$ | $5.777$ | $5.623$ | $5.850$ | $5.894$ | $6.054$ | $6.145$ | $6.356$ |

Değerler her zaman artmaz: $n = 8$ için değer, $n = 7$ için olandan küçüktür. $40$'a kadar en büyük değer, $n = 39$ için $6.358$'dir ve $5 \sqrt 2$ sınırı $7.071$'dir.
:::

::: solution exr:bppr-lean
$X_i - \mathbb{E}[X_i]$ değişkenleri bağımsızdır. Her biri $1$ uzunluğunda bir aralıktadır, dolayısıyla Hoeffding lemması $\frac14$ sabitiyle uygulanır. $X_i$'lerin toplamı en az $\frac k2$ ise yeni değişkenlerin toplamı en az $k(\frac12 - p)$ olur.

```lean
import Mathlib.Probability.Moments.SubGaussian

open MeasureTheory ProbabilityTheory

theorem vote_error {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) [IsProbabilityMeasure μ]
    (X : ℕ → Ω → ℝ) (hind : iIndepFun X μ) (hm : ∀ i, Measurable (X i))
    (h01 : ∀ i ω, X i ω ∈ Set.Icc (0 : ℝ) 1) (p : ℝ) (hp : p ≤ 1 / 2)
    (hX : ∀ i, μ[X i] ≤ p) (k : ℕ) :
    μ.real {ω | (k : ℝ) / 2 ≤ ∑ i ∈ Finset.range k, X i ω} ≤
      Real.exp (-2 * k * (1 / 2 - p) ^ 2) := by
  have hshift (c : ℕ → ℝ) : iIndepFun (fun i ω => X i ω - c i) μ :=
    hind.comp (fun i x => x - c i) (fun i => measurable_id.sub_const (c i))
  have hind' : iIndepFun (fun i ω => X i ω - μ[X i]) μ := hshift fun i => μ[X i]
  have hsub : ∀ i < k,
      HasSubgaussianMGF (fun ω => X i ω - μ[X i]) ((‖(1 : ℝ) - 0‖₊ / 2) ^ 2) μ :=
    fun i _ => hasSubgaussianMGF_of_mem_Icc (hm i).aemeasurable (.of_forall (h01 i))
  have hε : 0 ≤ (k : ℝ) * (1 / 2 - p) := mul_nonneg k.cast_nonneg (by linarith)
  have key := HasSubgaussianMGF.measure_sum_range_ge_le_of_iIndepFun hind' hsub hε
  have hc : (((‖(1 : ℝ) - 0‖₊ / 2) ^ 2 : NNReal) : ℝ) = 1 / 4 := by
    push_cast
    norm_num
  rw [hc] at key
  have hset : {ω | (k : ℝ) / 2 ≤ ∑ i ∈ Finset.range k, X i ω} ⊆
      {ω | (k : ℝ) * (1 / 2 - p) ≤ ∑ i ∈ Finset.range k, (X i ω - μ[X i])} := by
    intro ω hω
    have hsum : ∑ i ∈ Finset.range k, μ[X i] ≤ k * p := by
      simpa using Finset.sum_le_card_nsmul (Finset.range k) (fun i => μ[X i]) p (fun i _ => hX i)
    simp only [Set.mem_ofPred_eq, Finset.sum_sub_distrib] at hω ⊢
    linarith
  refine (measureReal_mono hset).trans (key.trans (le_of_eq ?_))
  congr 1
  rcases Nat.eq_zero_or_pos k with rfl | hk
  · simp
  · have hk' : (0 : ℝ) < k := Nat.cast_pos.mpr hk
    rw [div_eq_iff (by positivity)]
    ring
```
:::
