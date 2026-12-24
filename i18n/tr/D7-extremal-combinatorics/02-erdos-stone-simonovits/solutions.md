---
title: Çözümler
source: content/D7-extremal-combinatorics/02-erdos-stone-simonovits/solutions.md
source_hash: "0377e8cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:esst-opening
1. $3t$ köşesi, $3t^2$ ayrıtı ve $t^3$ üçgeni vardır.
2. Hayır. Bir oktahedron 7 köşenin 6'sını kullanır. Herhangi bir köşeyi çıkarın. 4-döngünün en az iki ayrıtı eksik kalır ve bunların ortak bir köşesi vardır. Dolayısıyla @ex:esst-six gereğince diğer 6 köşe bir oktahedron içermez.
3. Adım 1. $\lfloor n^2/4 \rfloor$ sayısından bir fazla ayrıtla üçgen sayısı $\lfloor n/2 \rfloor$ kadar az olabilir, örneğin $T_2(n)$ çizgesine bir ayrıt eklersek. Bu, $\binom{n}{3}$ üçlünün pozitif bir oranı değildir.
:::

::: answer chk:esst-density
1. @eq:esst-average gereğince $\operatorname{ex}(8, \mathcal{H}) \le 8 \cdot 20/5 = 32$. @prop:esst-density-exists gereğince $\pi(\mathcal{H}) \le 20/35 = 4/7$.
2. $m < v$ olan bir $m$ elemanlı küme $\mathcal{H}$'nin hiçbir kopyasını içermez. O zaman $\operatorname{ex}(m, \mathcal{H}) = \binom{m}{k}$ olur ve kopya veren zengin kümeler yoktur.
3. Bir kopya, $v(H)$ köşenin görüntüleriyle verilir, bu yüzden en çok $n^{v(H)}$ kopya vardır. Bu, $n$ köşeli her çizge için $c = 1$ ile geçerlidir. Dolayısıyla aşırı doygunluk mümkün olan en büyük mertebeyi verir.
:::

::: answer chk:esst-partite
1. $4^3 = 64$ ayrıtı vardır. Yoğunluk $64/\binom{12}{3} = 64/220 = 16/55 \approx 0.291$ olur.
2. $S$, $T$ ile bir ikilide ise her $x \in T$ için $S \cup \{x\}$, $k$ köşeli bir ayrıttır. Dolayısıyla $x \notin S$.
3. $K^{(k)}(1)$ hiperçizgesi, bir köşeli $k$ sınıfı olan bir tek ayrıttır.
:::

::: answer chk:esst-blowup
1. $4 \cdot 3 = 12$ köşesi ve $2 \cdot 3^3 = 54$ ayrıtı vardır.
2. Son adımda. $W_i$ sınıfı, $\mathcal{H}$'nin $i$ köşesinin rolünü üstlenir, bu yüzden her renk tek bir sınıfa ait olmalıdır. Bu olmasaydı $\mathcal{H}$'nin bir köşesinin hiç sınıfı olmayabilirdi.
3. Köşegen ile yüzün iki ayrıtı bir üçgen oluşturur, dolayısıyla $\chi(H) \ge 3$. Küp iki parçalıdır. Köşegenin bir ucuna üçüncü bir renk verin. Dolayısıyla $\chi(H) = 3$ ve $\pi(H) = \frac{1}{2}$.
:::

::: answer chk:esst-logarithm
1. Yeni sınıfın adımında. $u_i$ köşesi, $j \in I$ olan her $R_j$'nin her köşesine komşudur. Dolayısıyla $K_{s-1}(a)$ kopyasının bütün köşelerine komşudur ve köşeleri farklı $R_j$'lerden gelen kliklere ihtiyacımız yoktur.
2. İndis kümelerinin sayısı yaklaşık $2^{2 \log n} = n^{2 \log 2} > n$ olabilir. O zaman $L$'deki köşelerden daha çok küme vardır ve belki de hiçbir $I$ kümesi birden fazla kez ortaya çıkmaz.
3. $\varepsilon \ge \frac{1}{r}$ için koşul en az $\frac{n^2}{2}$ ayrıt ister, bu da $\binom{n}{2}$'den fazladır. Hiçbir çizgenin bu kadar çok ayrıtı yoktur.
:::

::: answer chk:esst-second-term
1. İki orta köşe arasındaki ayrıt. O zaman birinci yolun uçları, ikinci yolun uçları ve iki orta köşe, komşu olmayan üç ikilidir.
2. $36 + 7 + 3 = 46$ verir.
3. Teorem, büyük $n$ için $\frac{n^2}{4} + \varepsilon n^2$ ayrıtın yeterli olduğunu söyler. $n^{3/2} = n^{-1/2} \cdot n^2$ olduğundan ek terim büyük $n$ için $\varepsilon n^2$'nin altındadır.
:::

::: answer chk:esst-tetrahedron
1. $V_2$'den sonraki sınıf $V_0$'dır. Dolayısıyla iki köşesi $V_2$'de, bir köşesi $V_0$'da olan üçlüler ayrıttır, yani $xyz$ ve $xyw$. $xzw$ ve $yzw$ üçlüleri ayrıt değildir.
2. Bir $A$ ayrıtı ve bir $v \notin A$ köşesiyle kurulan her $A \cup \{v\}$ kümesi, ayrıt olmayan tek bir üçlü içerdiğinde. Yani bir ayrıt içeren her 4 köşeli kümenin tam olarak 3 ayrıtı olduğunda.
3. $(3, 3, 1)$ için $9 + 3 \cdot 3 + 3 \cdot 1 + 0 = 21$. $(3, 2, 2)$ için $12 + 3 \cdot 2 + 1 \cdot 2 + 1 \cdot 3 = 23$.
:::

::: answer chk:esst-jumps
1. 0'dan $\frac{5!}{5^5} = \frac{120}{3125} = 0.0384$ sayısına kadar olan açık aralıktır.
2. $0.09$ için hayır: @prop:esst-jump-zero gereğince 0 sayısı, $k = 4$ için $c = \frac{3}{32} = 0.09375$ ile bir sıçramadır ve @prop:esst-jump-gap, 0 ile $c$ arasındaki bütün Turán yoğunluklarını dışlar. $0.1$ sayısı $\frac{3}{32}$'ün üstündedir ve bu kısmın sonuçları soruyu karara bağlamaz.
3. O zaman tanım her $\alpha$ için sağlanır. @eq:esst-mean gereğince $m$ köşeli bir kümenin yoğunluğu en az $\alpha + \varepsilon > \alpha$ olur. Ayrıt sayısı bir tam sayıdır, bu yüzden yoğunluk, $\alpha$'nın üstündeki sonlu sayıda sayıdan biridir. Bunların en küçüğü bu $m$ için bir $c$ verir.
:::

::: answer chk:esst-computing
1. Zincir şöyledir: $2$, $\lfloor \frac{4 \cdot 2}{2} \rfloor = 4$, $\lfloor \frac{5 \cdot 4}{3} \rfloor = 6$, $\lfloor \frac{6 \cdot 6}{4} \rfloor = 9$, $\lfloor \frac{7 \cdot 9}{5} \rfloor = 12$. Bunlar $\lfloor n^2/4 \rfloor$ sayılarıdır, dolayısıyla zincir bu $n$ değerleri için Mantel teoremini ispatlar.
2. Hiperçizgedeki bir $\mathcal{H}$ kopyası, tam hiperçizgede hiçbir ayrıtı eksik olmayan bir kopya olurdu.
3. Bir kopya, üç karşılıklı ikilisiyle belirlenir, bu yüzden $5 \cdot 3 \cdot 1 = 15$ kopya vardır. @ex:esst-six gereğince en küçük eksik ayrıt kümesinin $\tau = 15 - 13 = 2$ ayrıtı vardır.
:::

## Alıştırmalar

::: solution exr:esst-three-densities
Petersen çizgesinin kromatik sayısı 3'tür: bir 5-döngü içerir, ayrıca dış 5-döngü ile iç 5-döngünün 3 renkle ortak bir uygun boyaması vardır. Örneğin dış köşeleri sırayla $1, 2, 1, 2, 3$ ile, aynı yerlerdeki iç köşeleri $2, 1, 3, 3, 2$ ile boyayın. $i$ yerindeki iç köşe $i + 2$ ve $i - 2$ yerlerine komşudur ve beş iç ayrıt $2,3$ ve $1,3$ ve $3,2$ ve $3,2$ ve $2,1$ renklerini birleştirir. Dolayısıyla Turán yoğunluğu $\frac{1}{2}$'dir. Küp iki parçalıdır, bu yüzden Turán yoğunluğu 0'dır. $K_7$ çizgesinin Turán yoğunluğu $1 - \frac{1}{6} = \frac{5}{6}$'tir.

Her $\varepsilon > 0$ ve bütün büyük $n$ değerleri için, $n$ köşeli ve yoğunluğu en az $\frac{1}{2} + \varepsilon$, $\varepsilon$ ya da $\frac{5}{6} + \varepsilon$ olan bir çizge, sırasıyla Petersen çizgesini, küpü ya da $K_7$'yi içerir.
:::

::: solution exr:esst-five
1. Bir üçlü, 4 köşeli beş kümenin tam olarak 2'sinde bulunur. Beş kümenin her birine eksik bir üçlü gerekir. En çok 2 eksik üçlüyle en çok 4 kümeye ulaşırız, dolayısıyla en az 3 üçlü eksiktir.
2. Bir üçlünün yerine diğer iki köşenin ikilisini, 4 köşeli bir kümenin yerine de dışarıda kalan tek köşeyi koyun. Üçlü, 4 köşeli kümede ancak ve ancak bu kümenin dışındaki köşe ikilide ise bulunur. Dolayısıyla 5 köşenin tümünü örten 3 ikili arıyoruz. 5 köşe üzerinde, yalıtılmış köşe bırakmayan üç ayrıt, 3 köşeli bir yol ile ayrı bir ayrıt oluşturur. Gerçekten de 5 köşeli ve 3 ayrıtlı bir çizgenin en az 2 bileşeni vardır ve yalıtılmış köşe olmadan tek olanak 2 ve 3 büyüklükleridir. Yeniden adlandırma farkıyla böyle bir tek küme vardır ve toplam sayı $\binom{5}{2} \cdot 3 = 30$ olur.
:::

::: solution exr:esst-turan-ten
Sayı $4 \cdot 3 \cdot 3 + \binom{4}{2} \cdot 3 + \binom{3}{2} \cdot 3 + \binom{3}{2} \cdot 4 = 36 + 18 + 9 + 12 = 75$'tir. Yoğunluk $75/120 = 0.625$'tir. $\operatorname{ex}(n, K_4^{(3)})/\binom{n}{3}$ oranı limitine yukarıdan iner (@pit:esst-below-limit). Dolayısıyla sonlu $n$ için değerler en az $\pi(K_4^{(3)}) \ge \frac{5}{9}$ olur ve sanı limit hakkındadır.
:::

::: solution exr:esst-partite-density
Yoğunluk $a^3/\binom{3a}{3}$'tür. Değerleri $1$, $\frac{8}{20} = 0.4$, $\frac{27}{84} \approx 0.321$ ve $\frac{1000}{4060} \approx 0.246$'dır. $\binom{3a}{3} = \frac{27}{6} a^3 + O(a^2)$ olduğundan limit $\frac{6}{27} = \frac{2}{9}$'dir.

$K^{(3)}(a)$'nın Turán yoğunluğu @cor:esst-partite-zero gereğince 0'dır. İki sayı farklı soruları yanıtlar. Birincisi hiperçizgenin kendi yoğunluğudur. İkincisi, büyük bir ev sahibi hiperçizgenin bu sabitlenmiş hiperçizgenin bir kopyasını içermek zorunda kalması için gereken yoğunluktur.
:::

::: solution exr:esst-c4-quotient
1. Oranlar $\frac{4}{6} \approx 0.667$, $\frac{6}{10} = 0.6$, $\frac{7}{15} \approx 0.467$, $\frac{9}{21} \approx 0.429$ ve $\frac{11}{28} \approx 0.393$'tür. Azalırlar.
2. Sınır $\lfloor \frac{(n+1) \operatorname{ex}(n, C_4)}{n - 1} \rfloor$'dir. $n = 4$'ten: $\lfloor 20/3 \rfloor = 6$, buna ulaşılır. $n = 5$'ten: $\lfloor 36/4 \rfloor = 9$, doğru değer ise 7'dir. $n = 6$'dan: $\lfloor 49/5 \rfloor = 9$, buna ulaşılır. $n = 7$'den: $\lfloor 72/6 \rfloor = 12$, doğru değer ise 11'dir.
3. $\operatorname{ex}(9, C_4) \le \lfloor 99/7 \rfloor = 14$ ve $\pi(C_4) \le \frac{11}{28}$. $C_4$ iki parçalı olduğundan gerçek Turán yoğunluğu 0'dır. Bir küçük durumdan alınan ortalamalar bunu göstermez.
:::

::: solution exr:esst-bipartite
1. $H$'nin tarafları $X$ ve $Y$ olsun, $t = \max(\lvert X \rvert, \lvert Y \rvert, 1)$ olsun. O zaman $H$, $K_{t,t}$'nin içinde bulunur. @thm:tur-kst gereğince $K_{t,t}$ içermeyen bir çizgenin en çok $\frac{1}{2} (t-1)^{1/t} n^{2 - 1/t} + \frac{1}{2}(t-1) n$ ayrıtı vardır. Bu, $n^2$'ye bölününce 0'a yakınsar. Dolayısıyla her $n \ge n_0$ için $\delta$'dan küçüktür ve $\delta n^2$ ayrıtlı bir çizge $K_{t,t}$'yi ve $H$'yi içerir.
2. 6-döngü $K_{3,3}$'ün içinde bulunur. $t = 3$ için sınırın $n^2$'ye bölümü $\frac{1}{2} \cdot 2^{1/3} n^{-1/3} + \frac{1}{n}$'dir. Bu, $n$ büyüdükçe azalır. $n = 300$ için $6.69^3 < 299.5$ olduğundan $n^{1/3} > 6.69$ olur, dolayısıyla bu değer $0.63/6.69 + 0.0034 < 0.0976 < \frac{1}{10}$ sayısından küçüktür.
:::

::: solution exr:esst-delta-triangle
1. $\lfloor m^2/4 \rfloor \le 0.55 \binom{m}{2}$ gerekir. $m = 3, \dots, 10$ için sol taraflar $2, 4, 6, 9, 12, 16, 20, 25$, sağ taraflar $1.65, 3.3, 5.5, 8.25, 11.55, 15.4, 19.8, 24.75$'tir. Dolayısıyla koşul sağlanmaz. $m = 11$ için koşul $30 \le 30.25$ olur. Dolayısıyla $m = 11$.
2. 11 köşeli kümelerin en az $\frac{\varepsilon}{2} = \frac{1}{20}$ kadarı zengindir ve her birinde bir üçgen vardır. Bir üçgen, 11 köşeli kümelerin $\binom{n-3}{8}$ tanesinde bulunur. Dolayısıyla üçgen sayısı en az $\frac{1}{20} \binom{n}{11}/\binom{n-3}{8} = \frac{1}{20} \binom{n}{3}/\binom{11}{3} = \binom{n}{3}/3300$ olur.
3. Ayrıt sayısı $e \ge \frac{3}{10} n(n-1)$ koşulunu sağlar. $\frac{e(4e - n^2)}{3n}$ sınırı $e \ge n^2/4$ için $e$ ile birlikte artar ve bu koşul burada $n \ge 6$ için sağlanır. Dolayısıyla en az
$$ \frac{\frac{3}{10} n (n-1) \cdot \left( \frac{6}{5} n(n-1) - n^2 \right)}{3n} = \frac{n(n-1)(n-6)}{50} = \frac{3}{25} \cdot \frac{n-6}{n-2} \binom{n}{3} $$
üçgen vardır. Büyük $n$ için bu, madde 2'deki sınırın yaklaşık 396 katıdır.
:::

::: solution exr:esst-finite-family
1. $\mathcal{F}$'nin hiçbir üyesini içermeyen bir çizge, her $H \in \mathcal{F}$ için $H$ içermez. Dolayısıyla her $H$ için $\pi(\mathcal{F}) \le \pi(H)$. Diğer eşitsizlik için $r + 1 \ge 2$, $\mathcal{F}$'deki en küçük kromatik sayı olsun. $T_r(n)$ Turán çizgesi $\mathcal{F}$'nin hiçbir üyesini içermez. Dolayısıyla $\pi(\mathcal{F}) \ge 1 - \frac{1}{r}$ ve bu, @eq:esst-chromatic gereğince en küçük $\pi(H)$'dir.
2. Evet. Kromatik sayılar pozitif tam sayılardır, bu yüzden sonsuz bir ailede de en küçük bir kromatik sayı vardır ve ispat aynıdır.
3. $\pi(\mathcal{F}) \le \min \pi(H)$ eşitsizliği her $k$ için geçerlidir. İkinci kısım, bir çizge dizisinin, yani $T_r(n)$ çizgelerinin, hem üyelerin hiçbirini içermediğini hem de aynı anda en büyük yoğunluğa sahip olduğunu kullanır. $k \ge 3$ için tek tek üyelere uygun ev sahipleri farklı hiperçizgeler olabilir.
:::

::: solution exr:esst-unequal-parts
$\beta < 1$ olsun ve $0 < \eta < 1 - \beta$ ile $\eta \le \frac{1}{3}$ koşullarını sağlayan bir $\eta$ seçin. @thm:esst-supersaturation gereğince çizgede $r + 1$ köşeli en az $\alpha n^{r+1}$ klik vardır, burada $0 < \alpha \le 1$ sayısı $r$'ye ve $\varepsilon$'a bağlıdır. $\mathcal{M}$ bu kliklerin kümesi olsun ve @lem:esst-covered ispatındaki tümevarım adımını $s = r + 1$ ve $c' \le \eta$ ile izleyin.

İspat, $j \in I$ için $r$ köşeli ayrık $R_j$ kliklerini verir; burada $\lvert I \rvert = a \ge \frac{\alpha}{4} c' \log n$ olur ve bu klikler $K_r(a)$'nın bir kopyasını oluşturur. İspat ayrıca öyle bir $W$ köşe kümesi verir ki her $v \in W$ ve $j \in I$ için $R_j \cup \{v\}$ bir kliktir. Dolayısıyla her $v \in W$, $R_j$'lerin dışındadır ve onların bütün köşelerine komşudur. En çok $2^m \le 2 n^{c' \log 2} \le 2 n^{\eta}$ indis kümesi vardır, dolayısıyla büyük $n$ için şu sağlanır:
$$ \lvert W \rvert \ge \frac{\alpha n/4}{2 n^{\eta}} = \frac{\alpha}{8} n^{1 - \eta} \ge n^{\beta} $$
Parçalar, $K_r(a)$'nın $r$ sınıfı ile $W$ kümesidir. $\beta = \frac{1}{2}$ için, @eq:esst-last-part eşitsizliğindeki gibi $\eta = \frac{1}{3}$ alabiliriz. $W$'nin içinde ayrıt olmadığını söylemedik ve buna ihtiyacımız da yoktur.
:::

::: solution exr:esst-inside-edges
1. $G$, köşe kümesi $X$ olan bir oktahedron içersin. $\lvert X \cap A \rvert \ge 4$ ise @thm:esst-octahedron ispatındaki gibi $G_A$, $C_4$ içerir. Aynısı $B$ için de geçerlidir. Son durumda $\lvert X \cap A \rvert = \lvert X \cap B \rvert = 3$ olur. Oktahedronun üç köşesi arasında en çok bir ikili komşu değildir. Dolayısıyla iki kümenin her biri 3 köşeli bir yol içerir. Şimdi $G_A$ bir $x y x' z$ 4-döngüsü içersin ve $b, b' \in B$ olsun. $\{x, x'\}$, $\{y, z\}$ ve $\{b, b'\}$ ikilileri bir oktahedronun karşılıklı ikilileridir. Her iki çizge de 3 köşeli bir yol içeriyorsa @pit:esst-both-parts içindeki gözlemi kullanın.
2. Parçaların en az 4 köşesi vardır. Madde 1 gereğince 4 ayrıt ya bir parçanın içinde bir 4-döngüdür ya da her parçada 3 köşeli bir yoldur.
:::

::: solution exr:esst-decaen-five
1. $Q$ bir kopya ve $v \notin Q$ olsun. $Q \cup \{v\}$ kümesinin beş köşesi bir $K_5^{(3)}$ oluşturmaz, dolayısıyla $x, y \in Q$ olan bir $\{v, x, y\}$ üçlüsü ayrıt değildir. $Q \cup \{v\}$ içindeki 4 köşeli kümelerden ikisi bu üçlüyü içerir. Bunlar kopya değildir ve her biri $Q$ ile 3 köşede kesişir. Farklı $v$'ler farklı $Q'$ kümeleri verir. Dolayısıyla en az $2 (n - 4) q$ ikili vardır. Bir $T$ ayrıtı için $c(T)$, $K_4^{(3)}$'ün $T$'yi içeren kopyalarının sayısı olsun. O zaman $\sum_T c(T) = 4q$. Bir ikilinin ortak üçlüsü $T = Q \cap Q'$ bir ayrıttır ve 4 köşeli $n - 3$ küme onu içerir. Dolayısıyla ikili sayısı için şu geçerlidir:
$$ \sum_T c(T) (n - 3 - c(T)) \le 4 (n - 3) q - \frac{16 q^2}{e} . $$
$q > 0$ ise $q$'ya böler ve $\frac{16 q}{e} \le 4(n - 3) - 2(n - 4) = 2(n - 2)$ buluruz.
2. Bir $A$ ayrıtı ile bir $v \notin A$ köşesinden oluşan ikililere bakın. Bunlardan $(n - 3) e$ tane vardır. Bunların $4q$ tanesinde $A \cup \{v\}$, $K_4^{(3)}$'ün bir kopyasıdır. Diğer her ikili, @thm:esst-decaen ispatındaki gibi, ayrıt olmayan bir $B$ üçlüsü verir.
3. O ispattaki $\lvert P \rvert$ üst sınırıyla şunu buluruz:
$$ (n - 3) e - \frac{n - 2}{2} e \le (n - 3) e - 4q \le 3(n-2) e - \frac{9 e^2}{\binom{n}{2}} . $$
Dolayısıyla $9e \le \left( 3(n - 2) - (n - 3) + \frac{n-2}{2} \right) \binom{n}{2} = \frac{5n - 8}{2} \binom{n}{2}$. $\binom{n}{2} = \frac{3}{n-2} \binom{n}{3}$ olduğundan $e \le \frac{5n - 8}{6(n - 2)} \binom{n}{3}$ elde ederiz ve $1 - \frac{n-4}{6(n-2)} = \frac{5n - 8}{6(n-2)}$. Çarpan $\frac{5}{6}$'e yakınsar.
:::

::: solution exr:esst-linear
1. Her ayrıt 3 ikili içerir ve hiçbir ikili iki kez sayılmaz. Dolayısıyla $3 e(\mathcal{G}) \le \binom{n}{2}$. Fano düzleminde herhangi iki nokta tek bir doğru üzerindedir, bu yüzden eşitlik sağlanır: $7 = \frac{7 \cdot 6}{6}$.
2. @cor:esst-jump gereğince Fano düzleminin 3-parçalı olmadığını göstermek yeterlidir. $V_1$'in, her doğrunun her sınıfta bir noktası olacak şekilde alınmış üç sınıftan biri olduğunu varsayalım. Her nokta 3 doğru üzerindedir ve her doğrunun $V_1$'de tek bir noktası vardır. Dolayısıyla doğru sayısı $3 \lvert V_1 \rvert$'dir. Ama 7, 3'ün katı değildir. Dolayısıyla Turán yoğunluğu en az $\frac{2}{9}$'dir. $\mathcal{H}$'deki ayrıt sayısının az olması $\pi(\mathcal{H})$'yi küçük yapmaz. Önemli olan $\mathcal{H}$'nin nasıl parçalara ayrılabildiğidir.
:::

::: solution exr:esst-search-six
Program, 4 köşeli 15 kümenin hepsiyle kesişen en küçük üçlü kümesini arar. 4 ya da 5 üçlüden oluşan kümeler hiçbir zaman işe yaramaz, 6 üçlü ise işe yarar, dolayısıyla $\operatorname{ex}(6, K_4^{(3)}) = 20 - 6 = 14$. 6 üçlüden oluşan $\binom{20}{6} = 38\,760$ kümenin tam olarak 30'u işe yarar. Bunlardan biri şudur:
$$ 012, \; 123, \; 034, \; 035, \; 145, \; 245 . $$
Köşelerin 720 permütasyonunun hepsini ona uygular ve 30 kümenin hepsini buluruz, dolayısıyla yeniden adlandırma farkıyla bir tek çözüm vardır. Bu çözüm, sınıfları $\{0, 3\}$, $\{1, 2\}$, $\{4, 5\}$ olan Turán inşasının eksik üçlülerinin kümesidir. Sayı da uyar: büyüklüğü 2 olan üç sınıflı inşanın $3 \cdot 2^3 = 24$ simetrisi vardır ve $720/24 = 30$.
:::

::: solution exr:esst-lean-density
Madde 1 için, 3 renkli bir uygun boyama $H$'yi, her parçasında $\lvert V(H) \rvert$ köşe bulunan tam 3-parçalı çizgenin içine yerleştirir. Mathlib'deki teorem $r = 2$ ile bu çizgeyi verir. Madde 2 için, `turanGraph n 2` Turán çizgesinin 2 renkli bir uygun boyaması vardır, bu yüzden $H$'yi içermez. Dolayısıyla $\operatorname{ex}(n, H) \ge \lfloor n^2/4 \rfloor$ olur, bu da $n \ge 3$ için en az $\frac{1}{2} \binom{n}{2}$'dir ve limit en az $\frac{1}{2}$'dir.

```lean
import Mathlib.Combinatorics.SimpleGraph.Coloring.Constructions
import Mathlib.Combinatorics.SimpleGraph.Extremal.ErdosStoneSimonovits
import Mathlib.Combinatorics.SimpleGraph.Extremal.Turan
import Mathlib.Combinatorics.SimpleGraph.Extremal.TuranDensity

open Filter Finset SimpleGraph

variable {W : Type*} [Fintype W] {H : SimpleGraph W}

/-- A large smallest degree gives a copy of a graph with a proper 3-coloring. -/
example (hH : H.Colorable 3) {ε : ℝ} (hε : 0 < ε) :
    ∀ᶠ n in atTop, ∀ {G : SimpleGraph (Fin n)} [DecidableRel G.Adj],
      G.minDegree ≥ (1 / 2 + ε) * n → H ⊑ G := by
  obtain ⟨C⟩ := hH
  have hC : H ⊑ completeEquipartiteGraph 3 (Fintype.card W) :=
    isContained_completeEquipartiteGraph_of_colorable C _ fun _ ↦ Fintype.card_subtype_le _
  filter_upwards [eventually_completeEquipartiteGraph_isContained_of_minDegree hε 2
    (Fintype.card W)] with n hn G _ hG
  refine hC.trans (hn ?_)
  norm_num at hG ⊢
  linarith

/-- Without a proper 2-coloring the density is at least 1/2. -/
example (hH : ¬ H.Colorable 2) : 1 / 2 ≤ turanDensity H := by
  refine ge_of_tendsto (tendsto_turanDensity H) ?_
  filter_upwards [eventually_ge_atTop 3] with n hn
  have hfree : H.Free (turanGraph n 2) := fun h ↦
    hH ((Colorable.turanGraph n 2).of_hom h.some.toHom)
  have hle : turanNumber n 2 ≤ extremalNumber n H := by
    simpa using card_edgeFinset_le_extremalNumber hfree
  rw [turanNumber_two] at hle
  have h4 : n ^ 2 ≤ 4 * extremalNumber n H + 3 := by lia
  have h4' : (n : ℝ) ^ 2 ≤ 4 * extremalNumber n H + 3 := by exact_mod_cast h4
  have hn' : (3 : ℝ) ≤ n := by exact_mod_cast hn
  rw [Nat.cast_choose_two, le_div_iff₀ (by nlinarith)]
  linarith
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.

Madde 3 için $0 < \varepsilon \le \frac{1}{2}$ ve $\gamma = \frac{1}{2} + \frac{\varepsilon}{4}$ olsun. Geriye kalan $j$ köşeli çizgenin, derecesi $\gamma j$'den küçük olan bir köşesi bulunduğu sürece o köşeyi çıkarın. Bu işlem durduğundaki köşe sayısı $n'$ olsun, bütün köşeler çıkarılmışsa $n' = 0$ olsun. En çok $\gamma \sum_{j \le n} j = \gamma \binom{n+1}{2} = \gamma \binom{n}{2} + \gamma n$ ayrıt çıkardık ve geriye en çok $\frac{n'^2}{2}$ ayrıt kaldı. Dolayısıyla
$$ \frac{n'^2}{2} \ge \left( \frac{1}{2} + \varepsilon - \gamma \right) \binom{n}{2} - \gamma n = \frac{3 \varepsilon}{4} \binom{n}{2} - \gamma n \ge \frac{\varepsilon}{8} n^2 $$
eşitsizliği büyük $n$ için geçerlidir, çünkü $\frac{3\varepsilon}{8} > \frac{\varepsilon}{8}$. Dolayısıyla $n' \ge \frac{\sqrt{\varepsilon}}{2} n$. Geriye kalan çizgenin en küçük derecesi en az $\gamma n'$'dür ve $n'$, $n$ ile birlikte sonsuza ıraksar. $\frac{\varepsilon}{4}$ ile uygulanan madde 1 gereğince bu çizge büyük $n$ için $H$'yi içerir. Dolayısıyla böyle her $\varepsilon$ için $\pi(H) \le \frac{1}{2} + \varepsilon$ olur ve madde 2 ile birlikte $\pi(H) = \frac{1}{2}$ elde ederiz.
:::

::: solution exr:esst-random-partite
$N = \binom{n}{k}$ olsun. $N$ olası ayrıtın her birini bağımsız olarak $p = a \, n^{-\beta}$ olasılığıyla alın, burada $a = (2 k^k)^{-1/(t^k - 1)} < 1$. $X$ ayrıt sayısı, $Y$ de $K^{(k)}(t)$ kopyalarının sayısı olsun. En çok $n^{kt}$ olası kopya vardır ve her birinin $t^k$ ayrıtı vardır. $\beta (t^k - 1) = k(t-1)$ olduğundan şu geçerlidir:
$$ \mathbb{E}[Y] \le n^{kt} p^{t^k} = p \cdot n^{kt} a^{t^k - 1} n^{-k(t-1)} = \frac{p \, n^k}{2 k^k} \le \frac{pN}{2} = \frac{\mathbb{E}[X]}{2} , $$
çünkü $n \ge k$ için $N \ge (n/k)^k$. Dolayısıyla $X - Y \ge \frac{pN}{2}$ olan bir sonuç vardır. Her kopyadan bir ayrıt çıkarın. Elde edilen hiperçizge $K^{(k)}(t)$ içermez ve en az
$$ \frac{pN}{2} \ge \frac{a}{2 k^k} \, n^{k - \beta} $$
ayrıtı vardır. Dolayısıyla $c = \frac{a}{2 k^k}$ işe yarar. $k = 3$ ve $t = 2$ için $\beta = \frac{3}{7}$ olur ve üs $\frac{18}{7} \approx 2.571$'dir. @thm:esst-erdos-partite içindeki üs $2.75$'tir.
:::

::: solution exr:esst-minus-edge
1. $\infty$ içermeyen bir küme, $\{0, \dots, 4\}$ kümesinden bir $j$ sayısının çıkarılmış hâlidir. Her sayı, 5 tane $\{i, i+1, i+3\}$ üçlüsünün 3'ünde bulunur, dolayısıyla bunların 2'si $j$'yi içermez. $\infty$ içeren bir kümede üç sayı vardır. Bunlar, modülo 5 bir kaydırma farkıyla $\{0, 1, 2\}$ ya da $\{0, 1, 3\}$ olur. Birinci durumda iki ikili ardışıktır, $01$ ve $12$, ve $012$, $\{i, i+1, i+3\}$ üçlülerinden biri değildir. İkinci durumda bir ikili ardışıktır, $01$, ve $013$ bu üçlülerden biridir. Dolayısıyla her iki küme de tam olarak 2 üçlü içerir.
2. $j$ üzerinde tümevarım kullanırız. $j = 0$ için bir köşe vardır. $j \ge 1$ için 4 köşe alın. Bunlar 4 sınıfta bulunuyorsa madde 1 gereğince 2 ayrıt içerirler. Tam olarak ikisi aynı sınıfta, diğerleri de iki başka sınıfta bulunuyorsa, bir ayrıt bu ikisinden birini almak zorundadır, dolayısıyla en çok 2 ayrıt vardır. Sınıflarda $2 + 2$ köşe varsa hiç ayrıt yoktur. $3 + 1$ köşe varsa yalnızca bir sınıfın içindeki üçlü ayrıt olabilir. 4 köşenin hepsi bir sınıfta bulunuyorsa tümevarım hipotezini kullanın. Dolayısıyla hiçbir 4 köşe 3 ayrıt içermez.
3. $f_j$, $n = 6^j$ köşe üzerindeki ayrıt sayısı olsun. O zaman $f_0 = 0$ ve $f_j = 10 \cdot 6^{3(j-1)} + 6 f_{j-1}$. $g_j = f_j/6^{3j}$ olsun. O zaman $g_j = \frac{10}{216} + \frac{g_{j-1}}{36}$ olur, dolayısıyla $g_j$, $g = \frac{10}{216} + \frac{g}{36}$ denkleminin $g$ çözümüne yakınsar. Bu çözüm $g = \frac{10}{216} \cdot \frac{36}{35} = \frac{1}{21}$'dir. Yoğunluk $6g = \frac{2}{7}$'ye yakınsar. İlk değerler, $n = 6$ için 20 üçlünün 10'u ve $n = 36$ için 7140 üçlünün 2220'sidir. İnşa Frankl ve Füredi'ye aittir [@franklfuredi1984].
:::

::: solution exr:esst-graph-jumps
1. $r \ge 1$, $1 - \frac{1}{r} \le \alpha < 1 - \frac{1}{r+1}$ koşulunu sağlayan tam sayı olsun ve $c = 1 - \frac{1}{r+1} - \alpha > 0$ olsun. $\varepsilon > 0$ ve $m \ge 2$ olsun. $n$ köşeli ve yoğunluğu en az $\alpha + \varepsilon$ olan bir çizgenin büyük $n$ için en az $(1 - \frac{1}{r} + \varepsilon) \binom{n}{2} \ge (1 - \frac{1}{r} + \frac{\varepsilon}{2}) \frac{n^2}{2}$ ayrıtı vardır. @thm:esst-erdos-stone gereğince bu çizge $K_{r+1}(m)$'yi içerir, bu da $T_{r+1}(m)$'yi içerir. $T_{r+1}(m)$'nin $m$ köşesi arasında en az $t_{r+1}(m) = \operatorname{ex}(m, K_{r+2})$ ayrıt vardır. @prop:esst-density-exists gereğince bu sayı en az $\pi(K_{r+2}) \binom{m}{2} = (1 - \frac{1}{r+1}) \binom{m}{2}$ olur. Dolayısıyla bu köşeler üzerindeki yoğunluk en az $\alpha + c$'dir.
2. $H \in \mathcal{F}$'nin $v$ köşesi olsun. O zaman $\pi(\mathcal{F}) \le \pi(H) \le \pi(K_v) = 1 - \frac{1}{v-1} < 1$. Dolayısıyla $1 - \frac{1}{r} \le \pi(\mathcal{F}) < 1 - \frac{1}{r+1}$ olan bir $r \ge 1$ vardır. Madde 1 gereğince $\alpha = 1 - \frac{1}{r}$, $c = \frac{1}{r} - \frac{1}{r+1}$ ile bir sıçramadır. @prop:esst-jump-gap gereğince yoğunluk $\alpha$ ile $\alpha + c$ arasında değildir. Dolayısıyla $1 - \frac{1}{r}$'dir.
:::

::: solution exr:esst-larger-tripartite
1. $G$'nin, sınıfları $X_1, X_2, X_3$ olan $K_3(t)$'yi içerdiğini varsayalım. Bu sınıfların $B$'deki köşelerinin $B$'de en çok bir komşusu vardır. Üç sınıfın hepsinden köşeler $B$'de bulunuyorsa bunlardan birinin $B$'de iki komşusu olur, bu da olanaksızdır. Dolayısıyla bir sınıf, diyelim ki $X_3$, $A$'nın içindedir. $X_1$ ve $X_2$'den yalnızca biri $B$ ile kesişiyorsa öbürü $A$'nın içindedir. Bu sınıf $X_3$ ile birlikte $A$'da bir $K_{t,t}$ verir, bu bir çelişkidir. Her ikisi de $B$ ile kesişiyorsa her birinin $B$'de tek bir köşesi vardır, çünkü $X_1$'in $B$'deki iki köşesi, $X_2$'nin $B$'deki bir köşesinin komşuları olurdu. Dolayısıyla $X_1 \cup X_2$'nin $A$'da $2t - 2 \ge t$ köşesi vardır ve hepsi $X_3$'ün $t$ köşesine komşudur. Yine $A$, $K_{t,t}$ içerir. İki sınıftan hiçbirinin $B$ ile kesişmediği durum da aynıdır.
2. $\lvert A \rvert = \lceil n/2 \rceil$ ve $\lvert B \rvert = \lfloor n/2 \rfloor$ olsun. $k = 2$ ile @exr:esst-random-partite alıştırmasında $\beta = \frac{2(t-1)}{t^2 - 1} = \frac{2}{t+1}$ olur. Dolayısıyla $A$ üzerinde, $K_{t,t}$ içermeyen ve en az $c' (n/2)^{2 - 2/(t+1)}$ ayrıtı olan bir çizge vardır. Boş bir eşlemeyle birleştirmenin en az
$$ \left\lfloor \frac{n^2}{4} \right\rfloor + c' \left( \frac{n}{2} \right)^{2 - 2/(t+1)} \ge \frac{n^2}{4} - \frac{1}{4} + c' \left( \frac{n}{2} \right)^{2 - 2/(t+1)} $$
ayrıtı vardır. Üs pozitiftir, dolayısıyla büyük $n$ için bu sayı, $c = c'/8$ olmak üzere, en az $\frac{n^2}{4} + c \, n^{2 - 2/(t+1)}$'dir.
:::

::: solution exr:esst-second-construction
1. Bütün $x + y$ toplamları negatiftir. Dolayısıyla bütün oklar $V_i$'den $V_{i+1}$'e gider. Her sınıfta bir köşesi olan bir üçlünün okları yönlü bir döngü oluşturur ve her köşeden bir ok çıkar. $V_i$'deki iki köşe ile $V_{i+1}$'deki bir köşe arasında, farklı köşelerden çıkan iki ok vardır. $V_i$'deki iki köşe ile $V_{i-1}$'deki bir köşe arasında aynı köşeden çıkan iki ok vardır, dolayısıyla bunlar bir ayrıt değildir. Bir sınıftaki üç köşe arasında ok yoktur. Bu, Turán inşasıdır.
2. $Q$, dört üçlüsünün hepsi ayrıt olan dört köşe olsun. Hiçbir üçü aynı sınıfta değildir. $u, u'$ köşelerinin aynı sınıfta, $v$ ve $w$ köşelerinin de diğer iki sınıfta olduğunu varsayalım. $\{u, v, w\}$ üçlüsünde üç ok vardır ve hiçbir köşeden bunların ikisi çıkmaz, dolayısıyla üçlü yönlü bir döngüdür. Aynısı $\{u', v, w\}$ için de geçerlidir. Simetri gereğince $v \to w$ olsun. O zaman $w \to u$ ve $w \to u'$ olur, dolayısıyla $\{u, u', w\}$ bir ayrıt değildir, bu bir çelişkidir. Dolayısıyla en az bir $i$ için $Q$'nun iki köşesi $u, u' \in V_i$, iki köşesi $w, w' \in V_{i+1}$ olur. Dört ok vardır. $\{u, u', w\}$ üçlüsü bir ayrıttır, bu yüzden $w$'den en çok bir ok çıkar. Aynısı dört köşenin her biri için geçerlidir, dolayısıyla her birinden tek bir ok çıkar ve her birine tek bir ok gelir. Köşeleri $u \to w$ olacak şekilde adlandırın. O zaman $w \to u'$, $u' \to w'$ ve $w' \to u$ olur. $x, x'$, $u, u'$ köşelerinin sayıları, $y, y'$ de $w, w'$ köşelerinin sayıları olsun. $V_i$'den $V_{i+1}$'e giden oklar $x + y < 0$ ve $x' + y' < 0$ verir. Diğer ikisi $x' + y > 0$ ve $x + y' > 0$ verir. Dolayısıyla $x + x' + y + y'$ hem negatif hem pozitiftir, bu bir çelişkidir.
3. $u \in V_i$ köşesinin sayısı $x$ olsun. Bu köşeden, $V_{i+1}$'in $y$ sayısı $x + y < 0$ koşulunu sağlayan her köşesine ve $V_{i-1}$'in $y$ sayısı $x + y > 0$ koşulunu sağlayan her köşesine bir ok çıkar. Her iki sınıfın da listesi aynı $S$'dir ve $x + y \ne 0$. Dolayısıyla $u$'dan tam olarak $m$ ok çıkar. En az iki ikilisinde ok olan üçlüler, üç sınıflı $m^3$ üçlü ile iki sınıflı $3 \cdot 2 \cdot \binom{m}{2} m$ üçlüdür. Böyle bir üçlü, ancak ve ancak köşelerinden birinden üçlünün içinde iki ok çıkıyorsa ayrıt değildir ve o zaman bu köşe biriciktir. Dolayısıyla $3m$ köşenin her biri için $\binom{m}{2}$ çıkarırız:
$$ m^3 + 6m \binom{m}{2} - 3m \binom{m}{2} = m^3 + \frac{3}{2} m^2 (m - 1) = \frac{1}{2} (5m^3 - 3m^2) . $$
4. Sınıflarının büyüklüğü $m$ olan Turán inşasında, aynı sınıftaki iki köşe tam olarak $m$ ayrıtta bulunur. $u \in V_i$ ve $w \in V_{i+1}$ köşeleri, üçüncü köşesi $V_{i+2}$'de olan $m$ ayrıtta ve üçüncü köşesi $V_i$'de olan $m - 1$ ayrıtta, yani $2m - 1$ ayrıtta bulunur. Şimdi yeni hiperçizgede $V_0$'daki, sayıları $1$ ve $-2$ olan $u$ ve $u'$ köşelerini alın. $V_1$'de sayısı $y$ olan bir köşeden, $1 + y > 0$ ise $u$'ya, $-2 + y > 0$ ise $u'$'ye bir ok çıkar. İkincisi hiçbir zaman sağlanmaz, dolayısıyla $V_1$'in $m$ köşesinin hepsi bir ayrıt verir. $V_2$'de sayısı $y$ olan bir köşeden, $1 + y < 0$ ise $u$'ya, $-2 + y < 0$ ise $u'$'ye bir ok çıkar. İkincisi her zaman sağlanır, birincisi ise $y = -2$ için sağlanır. Dolayısıyla yalnızca $y = 1$ olan köşe bir ayrıt verir. $u, u'$ ikilisi $m + 1$ ayrıtta bulunur ve $m \ge 3$ için $m < m + 1 < 2m - 1$. Dolayısıyla iki hiperçizge izomorf değildir. $m = 3$ için her ikisinin de 54 ayrıtı vardır.
:::
