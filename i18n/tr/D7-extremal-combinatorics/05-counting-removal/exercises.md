---
title: Alıştırmalar
source: content/D7-extremal-combinatorics/05-counting-removal/exercises.md
source_hash: "5ab36289"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rmvl-half {level=1}
$X$, $Y$, $Z$ kümelerinin oluşturduğu üç ikili, yoğunlukları $\frac{1}{2}$ olan $\frac{1}{10}$-düzenli ikililerdir.

1. @lem:rmvl-triangle-counting gereğince bütün $(x, y, z)$ üçlülerinin en az ne kadarlık bir kısmı üçgendir? Bunu rastgele bir çizgedeki kısımla karşılaştırın.
2. @thm:rmvl-counting burada ne söyler? Bu yoğunluklar için, verdiği alt sınır hangi $\varepsilon$ değerlerinde pozitiftir?
:::

::: exercise exr:rmvl-five-nine {level=1}
$\{1, \dots, 9\}$ içinde, aritmetik dizi oluşturan üç terim içermeyen ve $\{1, 2, 6, 8, 9\}$ kümesinden farklı olan 5 sayılık bir küme bulun. Sonra $\{1, \dots, 8\}$ içinde böyle bir küme olmadığını elle gösterin. 5 sayıdan kaçı $\{1, 2, 3, 4\}$ içinde ya da $\{5, 6, 7, 8\}$ içinde bulunmak zorundadır?
:::

::: exercise exr:rmvl-small-corners {level=1}
$[2]^2$ ve $[3]^2$ kümelerinin köşe içermeyen en çok kaç noktası olabileceğini bulun. Üst sınırları, @ex:rmvl-grid-four örneğindeki gibi ayrık köşelerle ispatlayın.
:::

::: exercise exr:rmvl-which-critical {level=1}
$K_4$, $C_6$, $C_7$ çizgelerinden ve çemberinde 4, 5 ve 6 köşe olan tekerleklerden hangilerinin kritik bir ayrıtı vardır? Kritik ayrıtı olan her çizge için, büyük $n$ değerlerinde $\operatorname{ex}(n, H)$ sayısını verin. Çemberi tek sayıda köşeli bir tekerlekte göbekteki ayrıtlar kritik midir?
:::

::: exercise exr:rmvl-fano {level=2}
Fano düzleminin 7 noktası ve her birinde 3 nokta bulunan 7 doğrusu vardır. Her nokta 3 doğrunun üzerindedir ve herhangi iki doğrunun tek bir ortak noktası vardır.

1. Ortak noktası olmayan üç doğrunun tam 6 nokta örttüğünü gösterin.
2. Fano düzleminin altı nokta koşulunu sağlayan en çok kaç doğrusu seçilebilir?
3. 7 doğru, 7 nokta üzerindeki en büyük doğrusal sistemdir. Bunu @sec:rmvl-computing kısmındaki $f(7; 6, 3)$ ile karşılaştırın.
:::

::: exercise exr:rmvl-one-triangle {level=2}
$g(n)$, $n$ köşeli olan ve her ayrıtı tek bir üçgende bulunan bir çizgenin en büyük ayrıt sayısı olsun.

1. $g(n) = o(n^2)$ olduğunu gösterin.
2. $f(n; 6, 3) \le \frac{g(n)}{3} + \frac{n}{4}$ ve $g(n) \le 3 f(n; 6, 3)$ olduğunu gösterin. Demek ki iki soru, küçük bir terim farkıyla aynıdır.
:::

::: exercise exr:rmvl-easy-few {level=2}
1. $C > 0$ olsun. $n \ge \frac{C}{\varepsilon}$ köşeli ve en çok $Cn$ üçgenli bir çizgenin en çok $\varepsilon n^2$ ayrıt silme işleminden sonra üçgen içermeyen bir çizge hâline geldiğini, çıkarma lemmasını kullanmadan gösterin. Bu argüman hangi üçgen sayıları için işe yarar?
2. $k = \lceil n^{0.9} \rceil$ olsun ve $G$, $K_k$ ile $n - k$ yalıtılmış köşeden oluşsun. Bir sabit çarpan farkıyla $G$'nin kaç üçgeni vardır? Bir sabit çarpan farkıyla kaç ayrıt silinmelidir? Az sayıda silme yeterli olduğu hâlde, Madde 1'deki argüman $G$ için neden başarısız olur?
:::

::: exercise exr:rmvl-both-signs {level=2}
$c(n)$, $[n]^2$ içinde köşe içermeyen bir kümenin en büyük eleman sayısı olsun. $c^*(n)$ ise $d \ne 0$ olmak üzere hiçbir $(x, y), (x + d, y), (x, y + d)$ içermeyen bir kümenin en büyük eleman sayısı olsun.

1. $c^*(n) \le c(n) \le (2n - 1) \sqrt{c^*(n)}$ olduğunu gösterin.
2. Buradan, $c(n) = o(n^2)$ sonucunun $c^*(n) = o(n^2)$ kestiriminden elde edildiğini çıkarın.
3. $c^*(2)$ sayısını bulun ve $c^*(3) = 6$ ile $c(3) = 7$ değerlerini karşılaştırın.
:::

::: exercise exr:rmvl-roth-modulo {level=2}
Bir $m$ tek sayısı için $\varrho(m)$, modulo $m$ kalanlardan oluşan ve $x + y \equiv 2z$ denkliğinin $x, y, z \in A$ için yalnızca $x = y = z$ olduğunda sağlandığı en büyük $A$ kümesinin eleman sayısı olsun.

1. $r_3\left(\frac{m+1}{2}\right) \le \varrho(m) \le r_3(m)$ olduğunu gösterin. Buradan modulo $m$ Roth teoremini çıkarın: $\varrho(m) = o(m)$.
2. $\varrho(7) = 3$ olduğunu bilgisayar kullanmadan gösterin. ($A$'nın 4 kalanı olduğunu varsayın. Her $z \notin A$ kalanı için öbür altı kalan üç $\{z - d, z + d\}$ ikilisi oluşturur. Bu ikililerden kaçı $A$ içinde olabilir?)
:::

::: exercise exr:rmvl-pentagon-five {level=2}
1. $\operatorname{ex}(5, C_5) = 7$ olduğunu gösterin. Üst sınır için, $K_5$'in verilen iki ayrıtı içeren 5-döngülerini sayın.
2. $n = 3b + 1$ olsun ve $G$, bir köşesi ortak olan ve başka ortak köşesi olmayan $b$ tane $K_4$ kopyasından oluşsun. $G$'nin $C_5$ içermediğini gösterin. Hangi $b$ değerleri için $G$'nin ayrıt sayısı $T_2(n)$ çizgesininkinden fazladır, hangi $b$ değerleri için ona eşittir?
:::

::: exercise exr:rmvl-edge-test {level=2}
$\mathcal{P}$, $n$ köşeli bir çizgenin en az $\frac{n^2}{8}$ ayrıtı olması özelliği olsun. $0 < \varepsilon < \frac{1}{8}$ olsun.

1. @prop:rmvl-sample yardımıyla, $\mathcal{P}$ için $q = \lceil 5 / \varepsilon^2 \rceil$ rastgele köşeye bakan bir test bulun. Bu test $n \ge \frac{1}{\varepsilon}$ için, hem $\mathcal{P}$ içindeki çizgelerde hem de $\mathcal{P}$'ye $\varepsilon$-uzak olan çizgelerde en az $\frac{2}{3}$ olasılıkla doğru cevabı vermelidir.
2. $q$ sayısı ne olursa olsun, $\mathcal{P}$ için hiçbir testin tek yanlı hatalı olmadığını gösterin.
:::

::: exercise exr:rmvl-corner-search {level=2 compute=true}
@exr:rmvl-both-signs alıştırmasındaki $c(n)$ ve $c^*(n)$ sayılarını $n \le 6$ için hesaplayın. $n \le 4$ için bunları bütün alt kümeleri tarayan bir aramayla kontrol edin. $c(n)/n^2$ bu $n$ değerleri için azalan mıdır? $n = 4$ için bulduğunuz en iyi kümeyi @fig:rmvl-corners ile karşılaştırın.
:::

::: exercise exr:rmvl-lean-five {level=2 lean=true}
$\{1, \dots, 8\}$ kümesinin 5 elemanlı her alt kümesinin, $d > 0$ olan bir aritmetik dizinin $a$, $a + d$, $a + 2d$ üç terimini içerdiğini Lean'de ispatlayın. Yalnızca $\binom{8}{5} = 56$ küme vardır, bu yüzden Lean hepsine bakabilir.
:::

::: exercise exr:rmvl-diameter-two {level=3}
$G$, herhangi iki farklı köşesi komşu olan ya da ortak bir komşusu bulunan $n$ köşeli bir çizge olsun. Herhangi bir ayrıt silindiğinde $G$'nin bu özelliği kaybettiğini varsayın. İki tarafı neredeyse eşit olan tam iki parçalı çizge, yaklaşık $\frac{n^2}{4}$ ayrıtlı bir örnektir. Bu alıştırma, $G$'nin en çok $\left( \frac{1}{4} + o(1) \right) n^2$ ayrıtı olduğunu gösterir.

1. $E_1$, $G$'nin hiçbir üçgende bulunmayan ayrıtlarının kümesi olsun. Öbür her $e$ ayrıtı için, komşu olmayan ve tek bir ortak $y$ komşusu bulunan köşelerden oluşan öyle bir $\varphi(e) = \{x, v\}$ ikilisi olduğunu gösterin ki $e$, $xy$ ya da $yv$ olsun.
2. $Q$ bütün $\varphi(e)$ ikililerinin kümesi, $D$ ise iki $e$ ayrıtı için $\varphi(e)$ olan ikililerin sayısı olsun. $e(G) = \lvert E_1 \rvert + \lvert Q \rvert + D$ olduğunu gösterin.
3. $D = o(n^2)$ olduğunu gösterin. ($D$'de sayılan her ikili bir $\{x, y, v\}$ üçlüsü verir. Her köşeyi rastgele olarak üç sınıftan birine koyun ve $y$'nin ikinci sınıfta, $x$ ile $v$'nin birinci ve üçüncü sınıflarda olduğu üçlüleri tutun.)
4. $F$, ayrıt kümesi $E_1 \cup Q$ olan çizge olsun. $b$, $G$'de $a$'nın bir komşusu olsun ve $q_b(a)$, $Q$ içindeki, ortak komşusu $b$ olan $\{a, c\}$ ikililerinin sayısı olsun. $d_F(a) \le n - d(b) + q_b(a)$ olduğunu gösterin.
5. Önce bütün $b \in N(a)$ üzerinden ortalamayı, sonra $d(a) \ge \sqrt{n}$ olan bütün $a$'lar üzerinden toplamı alın. $2 \lvert F \rvert \le n^2 - 2 e(G) + 3 n^{3/2}$ olduğunu gösterin ve ispatı bitirin.
:::

::: exercise exr:rmvl-two-graphs {level=3}
1. $H_1$ ve $H_2$, $h_1$ ve $h_2$ köşeli, her birinin en az bir ayrıtı olan çizgeler olsun ve $\varepsilon > 0$ olsun. Öyle bir $\delta > 0$ olduğunu gösterin ki, $i = 1, 2$ için en çok $\delta n^{h_i}$ tane $H_i$ kopyası içeren $n$ köşeli her çizge, en çok $\varepsilon n^2$ ayrıtın silinmesinden sonra ne $H_1$ ne de $H_2$ içersin.
2. Şimdi bütün tek döngüleri birlikte alın. Her $\varepsilon > 0$ için şu özelliği olan $k$ ve $\delta > 0$ bulunduğunu gösterin. $n$ köşeli bir çizgede $j = 1, \dots, k$ için $C_{2j+1}$ çizgesinin en çok $\delta n^{2j+1}$ kopyası varsa, bu çizge en çok $\varepsilon n^2$ ayrıtın silinmesinden sonra iki parçalı olur. (Kısa döngüler için Madde 1'i kullandıktan sonra, küçük dereceli köşelerdeki ayrıtları silin. Bir köşenin en kısa bir tek döngü üzerinde kaç komşusu olabilir?)
:::

::: exercise exr:rmvl-seven-four {level=3}
$f(n; 7, 4)$, $n$ nokta üzerinde, en çok 7 noktalı hiçbir küme üçlülerden 4'ünü içermeyecek şekilde seçilen üçlülerin en büyük sayısı olsun.

1. $S$, altı nokta koşulunu sağlayan doğrusal bir üçlüler kümesi olsun. Hiçbir 7 noktanın $S$'nin 4 üçlüsünü içermediğini gösterin. (4 üçlünün 7 nokta üzerinde bulunduğunu varsayın. Bu üçlülerin oluşturduğu 6 ikiliden en az kaçının ortak bir noktası vardır?)
2. Buradan $n \ge 3$ için $f(n; 7, 4) \ge \frac{n \, r_3(n)}{64}$ olduğunu, dolayısıyla her $\gamma > 0$ ve bütün büyük $n$ değerleri için $f(n; 7, 4) \ge n^{2 - \gamma}$ olduğunu çıkarın.
3. $n \ge 7$ için $f(n; 7, 4) \le \binom{n}{2}$ olduğunu gösterin. $f(n; 7, 4) = o(n^2)$ olup olmadığı çözülmemiş bir sorudur.
:::

::: exercise exr:rmvl-pentagon-stability {level=3}
@thm:rmvl-stability sonucunu $H = C_5$ için çıkarma lemmasını kullanmadan ispatlayın.

1. $G$, en küçük derecesi $\frac{n + 5}{3}$ sayısından büyük olan $n$ köşeli bir çizge olsun. $G$ bir üçgen içeriyorsa $C_5$ içerdiğini gösterin. (Önce ortak bir ayrıtı olan iki üçgen bulun.)
2. @thm:tstb-aes yardımıyla, $n \ge 15$ köşeli, $C_5$ içermeyen ve $\delta(G) > \frac{9n}{20}$ olan bir çizgenin iki parçalı olduğunu çıkarın.
3. $0 < \gamma \le \frac{1}{2}$ olsun. $G$, $n$ köşeli, $C_5$ içermeyen ve en az $\frac{n^2}{4} - \frac{\gamma}{160} n^2$ ayrıtı olan bir çizge olsun. Derecesi o andaki köşe sayısının en çok $\frac{9}{20}$ katı olan bir köşe bulunduğu sürece, böyle köşeleri birbiri ardına silin. @thm:esst-erdos-stone yardımıyla, büyük $n$ için $\gamma n$'den az köşe silindiğini gösterin.
4. İspatı @thm:tstb-stability ile $r = 2$ için bitirin.
:::

::: exercise exr:rmvl-group-corners {level=3}
$\Gamma$ sonlu bir değişmeli grup olsun.

1. Her $\varepsilon > 0$ için şu özelliği olan bir $N_0$ bulunduğunu gösterin. $\lvert \Gamma \rvert \ge N_0$ ise, en az $\varepsilon \lvert \Gamma \rvert^2$ elemanlı her $A \subseteq \Gamma \times \Gamma$ kümesi, $d \ne 0$ olmak üzere $(x, y)$, $(x + d, y)$, $(x, y + d)$ elemanlarını içerir.
2. Buradan $[n]^2$ ızgarası için, @exr:rmvl-both-signs alıştırmasının gösterimiyle, $c^*(n) = o(n^2)$ olduğunu çıkarın. $\Gamma = \mathbb{Z}/(2n-1)$ alın. $\mathbb{Z}/n$ neden yeterince iyi değildir?
3. @thm:rmvl-corners sonucunu Madde 2'den çıkarın.
:::

::: exercise exr:rmvl-fox {level=4 source=fox2011}
Bu alıştırma, Fox'un üçgenler için verdiği sınırı ispatlar: @thm:rmvl-triangle-removal içinde $\frac{1}{\delta}$, bir $K$ sabiti ve bütün $\varepsilon \le \frac{1}{4}$ değerleri için, yüksekliği en çok $K \log \frac{1}{\varepsilon}$ olan bir ikiler kulesi olarak alınabilir.

$A$, $B$ köşe kümeleri ve $0 < \alpha \le 1$ olsun. $A$'nın bir bölüntüsünü ve $B$'nin bir bölüntüsünü, her biri en çok $2^{32/\alpha^2}$ parçalı olacak şekilde alın. Yoğunluğu $\alpha$'dan küçük olan parça ikilileri $A \times B$'nin en az $\frac{1}{8}$ kadarını örtüyorsa, bu bölüntüler $(A, B)$ ikilisini *parçalar* deriz. Böyle bölüntüler varsa ikili *$\alpha$-parçalanmış* olur.

1. *Ana lemma.* $A$, $B$, $C$ boş olmayan köşe kümeleri olsun ve en çok $\frac{\alpha^3}{2048} \lvert A \rvert \lvert B \rvert \lvert C \rvert$ tane $(a, b, c) \in A \times B \times C$ üçlüsünün üçgen oluşturduğunu varsayın. $(B, C)$, $(A, C)$, $(A, B)$ ikililerinden birinin $\alpha$-parçalanmış olduğunu şu adımlarla gösterin. $a \in A$ için $B_a = N(a) \cap B$ ve $C_a = N(a) \cap C$ olsun. $B_a$ ile $C_a$ arasında en çok $\frac{\alpha^3}{256} \lvert B \rvert \lvert C \rvert$ ayrıt varsa $a$'ya *ince* deyin.
   - $A$'nın en az $\frac{7}{8} \lvert A \rvert$ köşesi incedir.
   - Yeni köşe $U = \bigcup_i B_{a_i} \times C_{a_i}$ kümesine en az $\frac{\alpha^2}{32} \lvert B \rvert \lvert C \rvert$ ikili eklediği sürece $a_1, a_2, \dots$ ince köşelerini seçin. Sonunda $\lvert U \rvert \ge \frac{1}{4} \lvert B \rvert \lvert C \rvert$ ise $(B, C)$ $\alpha$-parçalanmıştır.
   - Değilse, $U(c)$, $(b, c) \in U$ olan bütün $b$'lerin kümesi, $C'$ de $\lvert U(c) \rvert \le \frac{1}{2} \lvert B \rvert$ olan bütün $c \in C$ köşelerinin kümesi olsun. O zaman $\lvert C' \rvert \ge \frac{1}{2} \lvert C \rvert$ olur. $A$'nın en az $\frac{1}{4} \lvert A \rvert$ köşesinin $C'$ içinde $\alpha \lvert C' \rvert$ sayısından az komşusu varsa $(A, C)$ $\alpha$-parçalanmıştır.
   - Değilse, $\lceil \frac{8}{\alpha} \rceil$ tane rastgele $c \in C'$ köşesi seçin. Pozitif olasılıkla, bütün $a \in A$ köşelerinin en az yarısı için bunlardan birinin $\lvert B_a \setminus U(c) \rvert \le \frac{\alpha}{8} \lvert B \rvert$ eşitsizliğini sağladığını gösterin. O zaman $(A, B)$ $\alpha$-parçalanmıştır.
2. *Kazanç.* $f(x) = x \log x$ ve $f(0) = 0$ olsun. Bir çizgenin köşelerinin $V_1, \dots, V_k$ parçalarına bir bölüntüsü için $\Phi = \sum_{i,j} \frac{\lvert V_i \rvert \lvert V_j \rvert}{n^2} f(d(V_i, V_j))$ olsun; burada toplam, $i = j$ olanlar da içinde olmak üzere bütün sıralı ikililer üzerindendir. Bir inceltmenin $\Phi$'yi küçültmediğini gösterin. $(V_i, V_j)$ ikilisinin yoğunluğu $d \ge 2 \alpha$ olsun ve ikili $\alpha$-parçalanmış olsun. Bölüntülerinin $(i, j)$ terimini en az $\frac{d}{60} \cdot \frac{\lvert V_i \rvert \lvert V_j \rvert}{n^2}$ kadar artırdığını gösterin.
3. *Son.* Bir çizgeyi üçgen içermeyen bir çizge yapmak için $\varepsilon n^2$'den fazla silme gereksin. $t \ge \frac{\varepsilon}{3} n^2$ tane ayrıtça ayrık üçgen alın, $G_0$ bunların birleşimi olsun ve $p = \frac{6t}{n^2}$ ile $\alpha = \frac{p}{24}$ olsun. $k$ parçalı bir bölüntü için, üçgenlerin en az $\frac{t}{2}$ tanesinde üç ikilinin hepsinin yoğunluğunun en az $2 \alpha$ ve üç parçanın hepsinin büyüklüğünün en az $\frac{pn}{24k}$ olduğunu gösterin. $G_0$'ın üçgenleri çok azsa, bir inceltmenin $\Phi$'yi en az $\frac{p}{360}$ kadar artırdığını çıkarın. Bu kaç kez mümkündür?
:::

## Konuşalım

1. Yalnızca 6 nokta üzerine bir koşulu olan bir üçlüler sisteminin, büyük $n$ için neden $\frac{n^2}{1000}$ sayısından az üçlüsü olması gerektiğini bir arkadaşınıza açıklayın. Hangi adım küçük örneklerde görülemez?
2. *Öğretin.* Köşelerden Roth teoremine giden yol üzerine on dakikalık bir ders hazırlayın. Izgarayı ve $x - y = s$ köşegenlerini çizin ve aritmetik dizinin nerede olduğunu dinleyenlerin bulmasını sağlayın.
3. Bir test, büyük bir sosyal ağın 27 rastgele kullanıcısına bakıyor ve birbirini tanıyan üç kullanıcı görmüyor. Bundan ne sonuç çıkarabilirsiniz, ne çıkaramazsınız?
4. Proje: @sec:rmvl-computing kısmındaki programı, $\{1, \dots, n\}$ içinde aritmetik dizi oluşturan dört terim içermeyen en büyük kümeleri bulacak şekilde değiştirin. Nereye kadar gidebiliyorsunuz ve aramadaki hangi test değişmelidir?
