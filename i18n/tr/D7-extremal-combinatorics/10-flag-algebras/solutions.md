---
title: Çözümler
source: content/D7-extremal-combinatorics/10-flag-algebras/solutions.md
source_hash: "ce39d9df"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:flga-opening
1. Üç köşeli 20 küme vardır. Bunların ikisi, ayrıt içermeyen iki yandır; öbür 18 kümenin iki ayrıtı vardır. Demek ki $d_0 = \frac1{10}$, $d_2 = \frac9{10}$ ve $d_1 = d_3 = 0$. Formül $\frac13 \cdot \frac{18}{10} = \frac35$ verir ve bu $9/15$'tir.
2. @eq:flga-edge-density gereğince $\rho = \frac23$. @eq:flga-first-square eşitsizliğinin sol tarafı $\frac13$'dir, sağ tarafı ise $\frac49$'e yakınsar. $n \ge 5$ için sağ taraf şimdiden $\frac13$'den büyüktür.
3. Düzenli çizgeler için, çünkü bütün $x_v$ sayıları eşit olmalıdır.
:::

::: answer chk:flga-flags
1. Dört. Üçüncü köşe hiçbir köke komşu değildir, yalnızca 1 köküne komşudur, yalnızca 2 köküne komşudur ya da her iki köke komşudur.
2. $1 = \sum_M p(M; G)$ olduğunu söyler: aynı büyüklükteki bayrakların yoğunluklarının toplamı 1'dir.
3. Her birinde kök olmayan bir köşe bulunan iki ayrık kümeye ihtiyacımız var, $G$'nin ise kök olmayan yalnız bir köşesi vardır.
:::

::: answer chk:flga-algebra
1. $e = \frac12 \alpha_1 + \alpha_3 + \frac12 \alpha_4 + \alpha_5$, çünkü $M$'nin katsayısı $p(e; M)$'dir.
2. $\varphi(\bar e) = 1 - \frac13 = \frac23$ ve $\varphi(\alpha_3 + \alpha_5) = \varphi(e^2) = \frac19$.
3. $[2]$'nin üç elemanı $x_1, x_2, x_3$, $\frac14$ olasılıkla eşittir ve o zaman ayrıt yoktur. Değilse ikisi eşittir, üçüncüsü farklıdır ve bu, iki ayrıtlı bir yol verir. Demek ki $0, 1, 2, 3$ ayrıt için değerler $\frac14, 0, \frac34, 0$ olur.
:::

::: answer chk:flga-averaging
1. Çizge, 1 kökü ortada olan bir yoldur. 1 kökü ortadaki köşe olmalıdır, 2 kökü ise iki uçtan herhangi biri olabilir. Bunlar 6 birebir dönüşümün 2'sidir, dolayısıyla $q_\sigma(F) = \frac13$.
2. $[\![ 1_\sigma ]\!] = 1$ ve $[\![ e ]\!] = \rho$. Şimdi @eq:flga-one-square ile birlikte, $f = 1_\sigma - 2e$ ve $g = 1_\sigma$ alarak @eq:flga-cauchy-schwarz eşitsizliğini kullanın.
3. Yalnızca $K_t \cup K_t$: rastgele üç köşe, $\frac14$'e yakınsayan bir olasılıkla aynı kliktedir, aksi hâlde bir ayrıt üretir. $C_n$ için örneklemlerin hemen hemen hepsinde ayrıt yoktur, dolayısıyla limit 1'dir. $K_{t, 2t}$ için limit $\frac1{27} + \frac8{27} = \frac13$ olur.
:::

::: answer chk:flga-semidefinite
1. $Y \ge x^{\mathsf T} Q x - \dots$ eşitsizliğinden $c(G)$ için alt sınıra geçilen, $x^{\mathsf T} Q x \ge 0$ olduğunu kullanan adım.
2. Değerler $c$, $\frac13 - \frac c3$ ve $\frac23 - \frac c3$'tür. $c > \frac12$ için birincisi en büyüktür, dolayısıyla $B = c$.
3. @prop:flga-sharp gereğince bu limitteki yoğunluğu 0'dır.
:::

::: answer chk:flga-pentagons
1. Elemanlar $-636, -12, 0, 0, 3, 1, 1, 0$'dır. Demek ki toplam $-1908 - 540 + 2664 + 948 + 276 = 1440$ olur.
2. On çizgenin $C_5(t)$ limitindeki yoğunlukları pozitiftir ve orada sınıra ulaşılır. Demek ki @prop:flga-sharp gereğince $v(L)$, $B$'ye eşit olmalıdır. $L$'nin $s$ içindeki katsayısı farkın 625 katıdır, dolayısıyla 0'dır.
3. $p(C_5; G(t))$ yoğunluğu en az 5 köşe ister ve $\binom{nt}{5}$ ile böleriz.
:::

::: answer chk:flga-triangle-density
1. $t = 3$ ve $w = 0$. O zaman $g(\frac34) = \frac{2 \cdot 3 \cdot 9}{9 \cdot 16} = \frac38$. $t = 4$ ve $w = 1$ ile sonuç aynıdır.
2. $n$ köşenin $\lfloor n / \sqrt2 \rfloor$ tanesi üzerinde bir klik alın ve öbürlerini yalıtılmış bırakın. O zaman $\rho \to \frac12$ ve $\tau \to 2^{-3/2} \approx 0.354$ olur, bu da üst sınır eğrisi üzerindedir.
3. Hiçbir çizge limiti bu yoğunluk ikilisine sahip değildir.
:::

::: answer chk:flga-hypergraphs
1. Beş tane vardır: 0'dan 4'e kadar her ayrıt sayısı için bir tane. Dört noktalı bir kümedeki bir üçlü, bir noktanın tümleyenidir. Demek ki dört nokta üzerindeki bir 3-çizge, noktalardan bazılarının seçimidir ve yalnızca bunların sayısı önemlidir.
2. Sınıfın bir üyesinin 4 köşe üzerinde en çok 2 ayrıtı vardır. Demek ki sınır $\frac12$'dir.
3. Yalnızca 1983 satırı, @thm:esst-decaen içinde ve yeniden @ex:flga-first-bounds içinde.
:::

::: answer chk:flga-computing
1. Köklerin numaraları vardır ve bayrakların bir izomorfizması $i$ kökünü $i$ köküne gönderir.
2. Hayır yanıtını verir. İlk köşegen elemanı 0'dır, yanındaki eleman ise 1'dir. $(-3, 1)$ vektörü $2 \cdot (-3) + 5 = -1 < 0$ verir.
3. Kökün her seçimi için dört kez, çünkü iki kümenin her biri 2 sırada gelebilir.
:::

## Alıştırmalar

::: solution exr:flga-cycle-samples
$C_5$ içinde 10 küme vardır. Art arda gelen üç köşe bir yol üretir ve böyle 5 küme vardır. Öbür 5 kümenin tek bir ayrıtı vardır. Demek ki $d_1 = d_2 = \frac12$, $d_0 = d_3 = 0$ ve $\frac13(\frac12 + 1) = \frac12 = \frac5{10}$.

$C_6$ içinde 20 küme vardır. Bunların altısı art arda gelen üç köşedir, ikisinin ise ayrıtı yoktur. Öbür 12 kümenin bir ayrıtı vardır. Demek ki $d_0 = \frac1{10}$, $d_1 = \frac35$, $d_2 = \frac3{10}$, $d_3 = 0$ ve $\frac13 (\frac35 + \frac35) = \frac25 = \frac6{15}$.
:::

::: solution exr:flga-marked-three
1. Tümleyen, ayrıtlar ile eksik ayrıtların yerini değiştirir. Demek ki $\alpha_0 \leftrightarrow \alpha_5$ ve $\alpha_1 \leftrightarrow \alpha_4$, çünkü $rx$ ayrıtının tümleyeni $ry, xy$'dir. Ayrıca $\alpha_2 \leftrightarrow \alpha_3$.
2. Çizgenin kendisine bir izomorfizması işaretlerden birini öbürüne gönderiyorsa, iki işaret aynı bayrağı verir.

| Çizge | Bayraklar | Çizge | Bayraklar |
|---|---|---|---|
| ayrıtsız | 1 | 3 ayrıtlı yol | 2 |
| bir ayrıt | 2 | üçgen ve bir köşe | 2 |
| iki ayrık ayrıt | 1 | 4-döngü | 1 |
| 2 ayrıtlı yol ve bir köşe | 3 | bir ayrıt eklenmiş üçgen | 3 |
| $K_{1,3}$ | 2 | bir ayrıtı eksik $K_4$ | 2 |
| | | $K_4$ | 1 |

Toplam 20'dir.
:::

::: solution exr:flga-edge-four
$M$, dört köşeli 11 çizge üzerinde değişsin ve $e(M)$ ayrıt sayısı olsun. $M$ içindeki rastgele bir ikili $\frac{e(M)}{6}$ olasılıkla ayrıttır. Demek ki $K_2 = \sum_M \frac{e(M)}{6} M$. $C_5$'in bir köşesini silersek her seferinde 3 ayrıtlı bir yol elde ederiz. Demek ki ayrıt yoğunluğu $\frac36 = \frac12$'dir.
:::

::: solution exr:flga-marked-edge
$e = \frac12 \alpha_1 + \alpha_3 + \frac12 \alpha_4 + \alpha_5$ olduğunu biliyoruz. @ex:flga-average-table gereğince ortalama şudur:
$$ \tfrac12 \cdot \tfrac23 D_1 + \tfrac13 D_2 + \tfrac12 \cdot \tfrac23 D_2 + D_3 = \tfrac13 D_1 + \tfrac23 D_2 + D_3 . $$
Bu, @eq:flga-edge-density eşitliğindeki gibi, $\rho = K_2$ için zincir kuralıdır.
:::

::: solution exr:flga-edge-square
1. Çarpım, hepsi köke komşu olan, kök olmayan üç farklı köşeyi sayar. Bunların arasındaki ayrıtlar serbesttir. Demek ki $e^3$, kökün bütün öbür köşelere komşu olduğu 4 büyüklüğündeki dört bayrağın, her biri 1 katsayısıyla alınan toplamıdır. Kök olmayan köşeler $D_0$, $D_1$, $D_2$ ya da $D_3$ üretir.
2. $[\![ e^2 ]\!] = \frac13 D_2 + D_3$. $e^3$ için dört çizge şunlardır: $K_{1,3}$, bir ayrıt eklenmiş üçgen, bir ayrıtı eksik $K_4$ ve $K_4$. Bunların bütün öbür köşelere komşu olan köşelerinin sayısı sırasıyla 1, 1, 2 ve 4'tür. Demek ki
$$ [\![ e^3 ]\!] = \tfrac14 K_{1,3} + \tfrac14 P + \tfrac12 K_4^- + K_4 , $$
burada $P$, bir ayrıt eklenmiş üçgendir. $K_{t,t}$ limitinde $e$'nin değeri her kök için $\frac12$'dir. Demek ki ortalamalar $\frac14$ ve $\frac18$'dir. İkinci yol şudur: $D_2$'nin yoğunluğu $\frac34$'tür ve $\frac13 \cdot \frac34 = \frac14$. Rastgele dört köşe $\frac{8}{16}$ olasılıkla 3'e 1 bölünür, dolayısıyla $K_{1,3}$'ün yoğunluğu $\frac12$'dir ve $\frac14 \cdot \frac12 = \frac18$. Öbür çizgeler üçgen içerir.
:::

::: solution exr:flga-many-triangles
1. $\sigma = 1$ için, $f = e$ ve $g = 1_\sigma$ alınarak @eq:flga-cauchy-schwarz eşitsizliği $\rho^2 \le \varphi([\![ e^2 ]\!])$ verir ve $[\![ e^2 ]\!] = \frac13 D_2 + D_3$ olur. İkinci eşitsizlik, $\rho = \varphi(\frac13 D_1 + \frac23 D_2 + D_3)$ ve $\varphi(D_1) \ge 0$ olduğu için geçerlidir. Demek ki $2\rho^2 \le \varphi(\frac23 D_2 + 2 D_3) \le \rho + \tau$.
2. Böyle olmadığını varsayalım. O zaman her $i \ge 1$ için, en az $i$ köşeli, ayrıt yoğunluğu en az $\rho_0$ olan ve üçgen sayısı $\frac1i n^3$'ten az olan bir $G_i$ çizgesi vardır; burada $n$ onun köşe sayısıdır. @prop:flga-limit-homomorphism gereğince bir alt dizinin bir $\varphi$ limiti vardır. Bu limit için $\rho \ge \rho_0 > \frac12$ ve $\tau = 0$ olur. Bu, $\tau \ge \rho(2\rho - 1) > 0$ ile çelişir.
:::

::: solution exr:flga-random-limit
1. $R$, $[m]$ üzerindeki rastgele çizge olsun. $\ell$ köşeli bir $S$ kümesini sabit tutalım; $R[S]$ çizgesi $\varphi_p(F)$ olasılıkla $F$'ye izomorftur. Demek ki her $m \ge \ell$ için $p(F; R)$'nin beklenen değeri $\varphi_p(F)$'dir. Sonuçları $R$'nin $M$ izomorfizma sınıfına göre ayırın. O zaman $\varphi_p(F) = \sum_M p(F; M)\, \varphi_p(M)$ olur ve $\varphi_p$, $\mathcal{K}^\emptyset$ üzerinde 0'dır. Aynı biçimde $p(F_1, F_2; R)$'nin beklenen değeri $\varphi_p(F_1 \cdot F_2)$'dir. Ayrık $S_1, S_2$ kümelerini sabit tutalım; $R[S_1]$ ve $R[S_2]$ çizgeleri bağımsızdır, dolayısıyla bu beklenen değer $\varphi_p(F_1)\, \varphi_p(F_2)$'dir. Birim, köşesi olmayan çizgedir ve değeri 1'dir; bütün değerler en az 0'dır.
2. $\varphi_p(D_0 + D_3) = (1-p)^3 + p^3 = 1 - 3p + 3p^2 = \frac14 + 3 (p - \frac12)^2$. Demek ki yalnızca $p = \frac12$ için. Rastgele bir boyama, limitte $K_{t,t}$ kadar iyidir.
:::

::: solution exr:flga-induced-path
@thm:flga-goodman gereğince $\varphi(D_1 + D_2) \le \frac34$, dolayısıyla $\varphi(D_2) \le \frac34$. $K_{t,t}$ limitinde $D_2$'nin yoğunluğu $\frac34$'tür. Demek ki en büyük değer $\frac34$'tür: büyük bir çizgenin bütün üçlülerinin en çok yaklaşık dörtte üçü iki ayrıtlı bir yol üretir.
:::

::: solution exr:flga-rank-one
Üçgen yokken $[\![ e^2 ]\!] = \frac13 D_2$, $[\![ e \bar e ]\!] = \frac13 (D_1 + D_2)$ ve $[\![ \bar e^2 ]\!] = D_0 + \frac13 D_1$ olur. Demek ki
$$ v(D_0) = c , \qquad v(D_1) = \tfrac13 (1 + c + 2b) , \qquad v(D_2) = \tfrac13 (2 + a + 2b) . $$
Üçünün de en çok $\frac12$ olduğunu varsayalım. O zaman $c \le \frac12$ ve $a + 2b \le -\frac12$. Matris pozitif yarı tanımlı olduğu için $a, c \ge 0$ ve $b^2 \le ac \le \frac a2$, dolayısıyla $b \ge -\sqrt{a/2}$. O zaman
$$ a + 2b \ge a - \sqrt{2a} = \Bigl( \sqrt a - \tfrac{1}{\sqrt2} \Bigr)^2 - \tfrac12 \ge -\tfrac12 . $$
Demek ki her yerde eşitlik vardır: $a = \frac12$, $b = -\frac12$ ve $b^2 = ac$ eşitliği $c = \frac12$ verir. Bu, @ex:flga-mantel-matrix içindeki matristir. Satırları $\frac12(1, -1)$ ve onun ters işaretlisidir, dolayısıyla rank 1'dir.
:::

::: solution exr:flga-mix-certificates
1. Her iki sertifikanın bütün tiplerini alın. Birincinin matrislerini $\lambda$ ile, ikincinin matrislerini $1 - \lambda$ ile çarpın. Matrisler pozitif yarı tanımlı kalır. Eski değerler $v_1(L)$ ve $v_2(L)$ ise yeni değer $v(L) = \lambda v_1(L) + (1 - \lambda) v_2(L)$ olur, çünkü $p(T; L)$'nin katsayılarının toplamı 1'dir. Demek ki bütün $L$'ler için $v(L) \le \lambda B_1 + (1 - \lambda) B_2$.
2. $v(L) \le B$ olur; eşitlik ancak ve ancak $v_1(L) = B$ ve $v_2(L) = B$ ise vardır. Demek ki bunlar iki sertifikanın ortak çizgeleridir. (Yeni sınır yine $B$'dir, çünkü hiçbir sertifika gerçek maksimumdan daha azını veremez.)
:::

::: solution exr:flga-four-cycles
1. Dört köşeli bir çizgede rastgele $u, v$ köklerini seçin ve $x, y$ öbür iki köşe olsun. $[\![ N^2 ]\!] + [\![ N'^2 ]\!]$ içinde çizgenin katsayısı, hem $x$'in hem $y$'nin hem $u$'ya hem $v$'ye komşu olması olasılığıdır. O zaman $u, x, v, y$ dört uzunluğunda bir döngüdür; $uv$ ve $xy$ ikilileri ise ayrıt olabilir de olmayabilir de. $C_4$'te kökler, 6 ikili arasından karşılıklı köşelerin 2 ikilisinden biri olmalıdır. $K_4^-$ içinde kökler, ayrıtı olmayan ikili ya da onun karşısındaki ikilidir; bu da yine 6'da 2'dir. $K_4$'te her ikili uygundur. Dört köşeli öbür çizgelerde dört uzunluğunda döngü yoktur.
2. $\sigma, \sigma'$ iki tip ve $\varphi$ limit olsun. $x = \varphi([\![ N ]\!])$, $x' = \varphi([\![ N' ]\!])$, $y = \varphi([\![ N^2 ]\!])$, $y' = \varphi([\![ N'^2 ]\!])$ diyelim. Birimlerin ortalamaları $1 - \rho$ ve $\rho$'dur. Demek ki $g = 1$ alınarak @eq:flga-cauchy-schwarz eşitsizliği $x^2 \le (1 - \rho) y$ ve $x'^2 \le \rho y'$ verir. O zaman @thm:cauchy-schwarz gereğince
$$ (x + x')^2 \le \bigl( \sqrt{1 - \rho} \sqrt{y} + \sqrt{\rho} \sqrt{y'} \bigr)^2 \le y + y' . $$
Ayrıca $x + x'$, rastgele bir köşenin rastgele iki başka köşeye komşu olması olasılığıdır, dolayısıyla @exr:flga-many-triangles gereğince $x + x' = \varphi(\frac13 D_2 + D_3) \ge \rho^2$. Demek ki $y + y' \ge \rho^4$.
:::

::: solution exr:flga-ten-of-fourteen
Bir şişirmenin aynı parçasındaki iki köşenin komşuları aynıdır. Beşgenin bir şişirmesinin dört köşesinin iki ayrık $ab$ ve $cd$ ayrıtını ürettiğini, başka hiçbir ayrıt üretmediğini varsayalım. Bu dört köşeden hiçbir ikisinin bu köşeler arasındaki komşuları aynı değildir, dolayısıyla dört farklı parçada bulunurlar. Ama beşgenin herhangi dört parçası üç ayrıtlı bir yol üretir. Demek ki bu olanaksızdır. Şimdi $L_4$ ve $L_7$, aralarında ayrıt olmayan $01$ ve $23$ ayrıtlarını ya da $01$ ve $34$ ayrıtlarını içerir. $L_{11}$, $4, 2, 0, 1, 3$ yoludur ve $42$ ile $13$'ü bu biçimde içerir.

$L_6$ çizgesi, $2, 0, 1, 3$ yolu ile komşusu olmayan 4 köşesinden oluşur. Yolun dört köşesinin komşuları farklıdır, dolayısıyla bunlar dört farklı parçada bulunur. 4 köşesi bu parçalardan birinde ya da beşinci parçadadır. Birinci durumda bir yol köşesinin komşularına sahiptir. İkinci durumda yolun her iki ucuna komşudur. Her iki durum da yanlıştır.

Öbür on çizge için $0, 1, 2, 3, 4$ köşelerinin her birinin $\{0, \dots, 4\}$ içindeki parçasını veriyoruz. $i$ ve $i + 1$ parçaları, 5 modülüne göre, birleştirilmiştir.

| Çizge | Parçalar | Çizge | Parçalar |
|---|---|---|---|
| $L_1$ | 0, 0, 0, 0, 0 | $L_9$ | 0, 1, 4, 4, 2 |
| $L_2$ | 0, 1, 3, 3, 3 | $L_{10}$ | 0, 1, 1, 0, 3 |
| $L_3$ | 0, 1, 1, 3, 3 | $L_{12}$ | 0, 1, 1, 4, 2 |
| $L_5$ | 0, 1, 1, 1, 3 | $L_{13}$ | 0, 1, 4, 2, 3 |
| $L_8$ | 0, 1, 1, 1, 1 | $L_{14}$ | 0, 1, 1, 1, 0 |
:::

::: solution exr:flga-blowup-trick
1. $G$, $K_r$ içermeyen, $n$ köşeli ve $T$'ye izomorf $c$ üretilmiş alt çizgesi olan bir çizge olsun. $G(t)$ şişirmesi $K_r$ içermez, çünkü bir kliğin köşeleri farklı parçalarda bulunur ve bu parçalar $G$'nin bir kliğinden gelir. Bu şişirmede $T$'nin en az $c\, t^h$ üretilmiş kopyası vardır. Demek ki $nt \ge h$ için
$$ p(T; G(t)) \ge \frac{c\, t^h}{\binom{nt}{h}} \ge \frac{h!\, c}{n^h} . $$
Bir alt dizinin bir $\varphi$ limiti vardır ve $\varphi(T) \le B$ eşitsizliği $c \le B n^h / h!$ verir. $T = K_2$, $r = 3$ ve $B = \frac12$ için bu $c \le \frac{n^2}{4}$ olur, yani Mantel'in kesin teoremidir.
2. Sonuç, $C_5$ içermeyen bir çizgenin en çok $\frac{n^2}{4}$ ayrıtı olduğu olurdu. Ama $K_4$'ün yalnızca dört köşesi vardır, dolayısıyla $C_5$ içermez ve $6 > 4$ ayrıtı vardır. Başarısız olan adım şişirmedir: $K_4(2)$ bir beşgen içerir. Örneğin bir parçadan iki köşe, öbür parçaların her birinden bir köşe alın ve eş olan iki köşeyi yan yana kullanmadan dolaşın.
:::

::: solution exr:flga-goodman-small
$d(v)$'ler birinci renkteki dereceler olsun. @thm:flga-goodman teoreminin ispatı gereğince tek renkli üçgenlerin sayısı $\binom n3 - \frac12 \sum_v d(v)(n - 1 - d(v))$'dir.

1. $n = 2k$ için, tam sayıların $d(2k - 1 - d)$ çarpımı en çok $k(k-1)$'dir. Demek ki sayı en az şudur:
$$ \binom{2k}{3} - k \cdot k (k-1) = k(k-1) \Bigl( \frac{4k - 2}{3} - k \Bigr) = \frac{k(k-1)(k-2)}{3} = 2 \binom k3 . $$
$k$ köşeli iki küme arasındaki ayrıtlara birinci rengi, bütün öbür ayrıtlara ikinci rengi verin. O zaman tek renkli üçgenler iki kümenin içindeki üçgenlerdir ve bunların sayısı $2 \binom k3$'tür.
2. $n = 7$ için $d(6 - d) \le 9$ olur ve eşitlik yalnızca $d = 3$ için vardır. Yedi derecenin hepsi birden 3 olamaz, çünkü derecelerin toplamı çifttir. Demek ki $\sum_v d(v)(6 - d(v)) \le 6 \cdot 9 + 8 = 62$ ve sayı en az $35 - 31 = 4$'tür. Eşitlik için birinci renkte derecesi 3 olan altı köşeye ve derecesi 2 ya da 4 olan bir köşeye ihtiyacımız var. $K_{3,3}$'ü alın, bir $ab$ ayrıtını silin ve komşuları $a$ ve $b$ olan yeni bir köşe ekleyin. Bu çizgenin dereceleri $3, 3, 3, 3, 3, 3, 2$'dir.
:::

::: solution exr:flga-two-thirds
1. @exr:flga-many-triangles gereğince $\tau \ge \frac23 (\frac43 - 1) = \frac29$. $K_{t,t,t}$ limitinde ayrıt yoğunluğu $\frac23$'dir ve rastgele üç köşe $\frac{3!}{27} = \frac29$ olasılıkla üç farklı parçadadır.
2. $w$'nin bir fonksiyonu olarak eğri $\frac{(t-1)(t - 2w)(t+w)^2}{t^2(t+1)^2}$'dir. $(t - 2w)(t+w)^2$ ifadesinin türevi şudur:
$$ -2(t+w)^2 + 2(t - 2w)(t+w) = -6w(t+w) . $$
$w^2 = t(t - \rho(t+1))$ eşitliğinden $w > 0$ için $\frac{dw}{d\rho} = -\frac{t(t+1)}{2w}$ elde ederiz. İki türevin çarpımı şudur:
$$ g'(\rho) = \frac{t-1}{t^2(t+1)^2} \cdot 6w(t+w) \cdot \frac{t(t+1)}{2w} = \frac{3(t-1)(t+w)}{t(t+1)} . $$
$\rho$ büyürken $w$ azalır, dolayısıyla $g'$ büyümez. Demek ki $g$ bu aralıkta içbükeydir.
3. Solda $t = 2$ ve $w \to 0$ olur ve eğim $\frac{3 \cdot 2}{6} = 1$'e yakınsar. Sağda $t = 3$ ve $w \to 1$ olur ve eğim $\frac{3 \cdot 2 \cdot 4}{12} = 2$'ye yakınsar. $\rho(2\rho - 1)$ parabolünün eğimi $4\rho - 1 = \frac53$'tir. $1 < \frac53 < 2$ olduğu için eğri, ortak noktanın yakınında her iki yanda da parabolün üstündedir. Orada bir köşesi vardır.
:::

::: solution exr:flga-no-finite-graph
$\varphi(G) = p(G; G) = 1$ olur. $\varphi$'nin $n$ köşeli çizgeler üzerindeki değerlerinin toplamı 1'dir ve bu değerler en az 0'dır. Demek ki $n$ köşeli olup $G$'ye izomorf olmayan her $F$ çizgesi için $\varphi(F) = 0$.

@thm:ramsey-finite gereğince öyle bir $m \ge n$ vardır ki $m$ köşeli her çizge, bir $K$ tam çizgesi ya da ayrıtsız bir $E$ çizgesi üreten $n$ köşe içerir. Demek ki her $M \in \mathcal{F}^\emptyset_m$ için $p(K; M) + p(E; M) > 0$. $\varphi(M)$ değerlerinin toplamı 1'dir, dolayısıyla en az bir $\varphi(M)$ pozitiftir. Zincir kuralı gereğince $\varphi(K) + \varphi(E) \ge \varphi(M) \bigl( p(K; M) + p(E; M) \bigr) > 0$. Demek ki $K$ ya da $E$, $G$'ye izomorftur.

$\varphi_{1/2}$ için bütün çizgelerin değerleri pozitiftir. Demek ki $n \ge 2$ köşeli her $G$ için $\varphi_{1/2}(G) < 1$ olur ve böyle hiçbir $G$ aynı yoğunluklara sahip değildir.
:::

::: solution exr:flga-complete-four
1. Bir parçadaki bir kök için rastgele bir köşe $\frac23$ olasılıkla ona komşudur. Demek ki $e$ ve $\bar e$'nin değerleri $\frac23$ ve $\frac13$'dir. Komşu iki kök iki parçada bulunur; üçüncü köşe ise 1'in parçasında, 2'nin parçasında ya da üçüncü parçada bulunur. Demek ki $N_2, N_1, N_{12}$'nin her birinin değeri $\frac13$, $N_\emptyset$'nin değeri 0'dır. @prop:flga-sharp gereğince $a e + b \bar e$'nin değeri 0 olmalıdır, dolayısıyla $2a + b = 0$ olur ve bu ifade $e - 2 \bar e$'nin bir katıdır. Aynı biçimde $N_1 + N_2 - 2N_{12}$ de mümkündür.
2. Tablonun elemanları $s_1 = [\![ (e - 2\bar e)^2 ]\!]$ ve $s_2 = [\![ (N_1 + N_2 - 2N_{12})^2 ]\!]$ ortalamalarıdır. $s_1$ için bir kök ve öbür köşelerden ikisi üzerinden ortalama alın. $s_2$ için köklerin sıralı ikilileri üzerinden, komşu olmayan ikililer için 0 alarak ortalama alın.

| $L$ | $\rho$ | $s_1$ | $s_2$ | $v(L)$ |
|---|---|---|---|---|
| ayrıtsız | 0 | 4 | 0 | $\frac23$ |
| bir ayrıt | $\frac16$ | 2 | 0 | $\frac12$ |
| 2 ayrıtlı yol ve bir köşe | $\frac13$ | $\frac34$ | 0 | $\frac{11}{24}$ |
| iki ayrık ayrıt | $\frac13$ | 0 | 0 | $\frac13$ |
| $K_{1,3}$ | $\frac12$ | $\frac14$ | $\frac12$ | $\frac23$ |
| üçgen ve bir köşe | $\frac12$ | $\frac14$ | 0 | $\frac{13}{24}$ |
| 3 ayrıtlı yol | $\frac12$ | $-\frac12$ | $\frac16$ | $\frac{11}{24}$ |
| bir ayrıt eklenmiş üçgen | $\frac23$ | $-\frac14$ | $-\frac12$ | $\frac12$ |
| $C_4$ | $\frac23$ | $-1$ | $\frac23$ | $\frac23$ |
| bir ayrıtı eksik $K_4$ | $\frac56$ | 0 | $-\frac23$ | $\frac23$ |

3. $K_{t,t,t}$ içindeki çizgeler şunlardır: ayrıtsız çizge, $K_{1,3}$, $C_4$ ve bir ayrıtı eksik $K_4$. $v = \rho + c_1 s_1 + c_2 s_2$ olsun. Ayrıtsız çizge $4 c_1 = \frac23$ verir, dolayısıyla $c_1 = \frac16$. Son satır $\frac56 - \frac23 c_2 = \frac23$ verir, dolayısıyla $c_2 = \frac14$. Bu sayılarla $K_{1,3}$ için $\frac12 + \frac1{24} + \frac18 = \frac23$, $C_4$ için $\frac23 - \frac16 + \frac16 = \frac23$ buluruz. Tablodaki öbür değerler daha küçüktür. Demek ki $K_4$ içermeyen çizgelerin her limitinde $\rho \le \frac23$.
4. @exr:flga-blowup-trick sonucunu $r = 4$, $T = K_2$ ve $B = \frac23$ ile kullanın. Sınır $\frac23 \cdot \frac{n^2}{2} = \frac{n^2}{3}$'tür.
5. Kaynak, bayrakları, bağıntılarının listesi herhangi bir sonlu liste olan ve sınıfı alt yapı almaya göre kapalı olan yapılar için tanımlar. Zincir kuralını ve çarpımı arayın. Sözcükler daha geneldir ama ispatlar bu bölümdeki gibi rastgele kümeleri sayar.
:::

::: solution exr:flga-list-fourteen
Parçalardan oluşan $5^5 = 3125$ tane $x_1 \dots x_5$ kelimesi vardır. Her kelime için, $x_i - x_j \equiv \pm 1 \pmod 5$ ise $i$ ile $j$'yi birleştirin, izomorfizma sınıfını bulun ve sayın. `flags` paketinin `Limit` fonksiyonu bunu yapar. Yoğunlukların 625 katı şunlardır.

| $L_1$ | $L_2$ | $L_3$ | $L_4$ | $L_5$ | $L_6$ | $L_7$ | $L_8$ | $L_9$ | $L_{10}$ | $L_{11}$ | $L_{12}$ | $L_{13}$ | $L_{14}$ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 31 | 20 | 60 | 0 | 40 | 0 | 0 | 80 | 120 | 30 | 0 | 120 | 24 | 100 |

Toplam 625'tir.
:::

::: solution exr:flga-lean
Renkleri $x, y, z \in \{0, 1\}$ olan bir üçgen için $xyz + (1-x)(1-y)(1-z)$ sayısı, bütün renkler eşitse 1, değilse 0'dır. $T$, 20 üçgen üzerinden toplam olsun ve $d_v$, $v$ köşesindeki renklerin toplamı olsun. Çarpımları açıp $x^2 = x$ eşitliğini kullanınca $2T - 4 = \sum_v (d_v - 2)(d_v - 3)$ elde ederiz. Sağdaki her terim en az 0'dır. Lean'de $i < j$ olan $x_{ij}$ sayıları renklerdir.

```lean
import Mathlib.Algebra.BigOperators.Fin
import Mathlib.Tactic

theorem deg_ineq (d : ℤ) : 0 ≤ (d - 2) * (d - 3) := by
  rcases le_or_gt d 2 with h | h
  · exact mul_nonneg_of_nonpos_of_nonpos (by omega) (by omega)
  · exact mul_nonneg (by omega) (by omega)

theorem goodman_six (x : Fin 6 → Fin 6 → ℤ)
    (col : ∀ i j, x i j = 0 ∨ x i j = 1) :
    2 ≤ ∑ i, ∑ j, ∑ k, if i < j ∧ j < k then
      x i j * x j k * x i k
        + (1 - x i j) * (1 - x j k) * (1 - x i k) else 0 := by
  have sq : ∀ i j, x i j * x i j = x i j := by
    intro i j
    rcases col i j with h | h <;> simp [h]
  have h0 := deg_ineq (x 0 1 + x 0 2 + x 0 3 + x 0 4 + x 0 5)
  have h1 := deg_ineq (x 0 1 + x 1 2 + x 1 3 + x 1 4 + x 1 5)
  have h2 := deg_ineq (x 0 2 + x 1 2 + x 2 3 + x 2 4 + x 2 5)
  have h3 := deg_ineq (x 0 3 + x 1 3 + x 2 3 + x 3 4 + x 3 5)
  have h4 := deg_ineq (x 0 4 + x 1 4 + x 2 4 + x 3 4 + x 4 5)
  have h5 := deg_ineq (x 0 5 + x 1 5 + x 2 5 + x 3 5 + x 4 5)
  simp only [Fin.sum_univ_six, Fin.isValue, Fin.reduceLT, and_true,
    and_false, ite_true, ite_false, add_zero, zero_add]
  linarith [sq 0 1, sq 0 2, sq 0 3, sq 0 4, sq 0 5, sq 1 2, sq 1 3,
    sq 1 4, sq 1 5, sq 2 3, sq 2 4, sq 2 5, sq 3 4, sq 3 5, sq 4 5]
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edilmiştir.
:::
