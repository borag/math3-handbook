---
title: Homoklinik noktalar at nalı oluşturur
source: content/N10-dynamical-systems/09-horseshoe/06-hors-smale-birkhoff.md
source_hash: "2f40206c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3, zorlanmış Duffing denkleminin Poincaré dönüşümünde transversal homoklinik noktalar buldu (@ex:stm-duffing) ve böyle bir noktanın yörüngesinin kararsız manifoldu bir yumağa kıvırdığını gösterdi (@prop:stm-homoclinic-accumulates). Bu kısım, böyle her yumağın içinde bir at nalı gizlendiğini gösteriyor. Araç, kararlı bir manifoldu kesen eğriler hakkında bir lemmadır.

## Lambda lemması

@fig:hors-lambda, bir eyerin kararlı manifoldunu kesen bir $\Delta$ eğrisine ne olduğunu gösteriyor. Eğrinin görüntüleri $W^s$ boyunca eyere doğru çekilir ve $W^u$ boyunca uzatılır. Görüntülerin kararsız manifoldla hem konum hem de yön bakımından hizalandığını söyleyen sonuca **lambda lemması** (lambda lemma) denir.

::: figure fig:hors-lambda {fig=n10-hors-lambda panels=1 width=0.8}
$f(x, y) = (2x, \frac12 y)$ için lambda lemması. $\Delta$ doğru parçası, kararlı manifold $W^s$'yi, yani $y$ eksenini, $(0, 1)$ noktasında keser. Görüntüsü $f^n(\Delta)$ bu ekseni $(0, 2^{-n})$ noktasında $-4^{-n}$ eğimiyle keser. Böylece görüntüler, kararsız manifold $W^u$'ya, yani $x$ eksenine, konum ve eğim bakımından yaklaşır.
:::

::: theorem thm:hors-lambda-lemma (Lambda lemması)
$p$, düzlemin bir $C^1$ difeomorfizması olan $f$'nin hiperbolik eyer sabit noktası olsun. $\Delta$, $W^s(p)$'yi bir noktada transversal olarak kesen bir $C^1$ eğrisi olsun. $B$, $W^u(p)$'nın $p$'yi içeren kompakt bir yayı olsun. Her $\varepsilon > 0$ için ve yeterince büyük her $n$ için $f^n(\Delta)$ eğrisi, $C^1$ anlamında $B$'ye $\varepsilon$-yakın bir yay içerir. Yani iki yayın, farkı $\varepsilon$'dan küçük olan ve türevlerinin farkı da $\varepsilon$'dan küçük olan parametrizasyonları vardır.
:::

Bu teorem ispatsız verilmiştir; bkz. [@palis1982, Bölüm 2] ve [@katok1995, Bölüm 6]. @fig:hors-lambda içindeki doğrusal dönüşüm için bu bir hesaptır. $(-\frac12, \frac32)$ noktasından $(\frac12, \frac12)$ noktasına giden $\Delta$ doğru parçasının eğimi $-1$'dir. Dönüşüm eğimleri $\frac14$ ile, yükseklikleri $\frac12$ ile çarpar. Bu yüzden $f^n(\Delta)$, $(0, 2^{-n})$ noktasından geçen, eğimi $-4^{-n}$ olan ve $x = -2^{n-1}$ ile $x = 2^{n-1}$ arasında uzanan doğru parçasıdır. Her $\lvert x \rvert \le r$ aralığında eğimiyle birlikte $x$ eksenine yakınsar. Genel durumda dönüşüm doğrusal değildir ve ispat, @prop:hors-cones içindeki gibi, eğimleri değişmez konilerle kontrol eder.

## Smale ve Birkhoff teoremi

::: theorem thm:hors-smale-birkhoff (Homoklinik noktalar at nalı oluşturur)
$q$, düzlemin bir $C^1$ difeomorfizması olan $f$'nin hiperbolik eyer sabit noktası $p$'nin bir transversal homoklinik noktası olsun (@def:stm-homoclinic-point, @def:stm-transverse). O zaman $\{ p \} \cup \{ f^k(q) : k \in \mathbb{Z} \}$ kümesinin her $V$ komşuluğu için bir $M \ge 1$ ve $f^M(\Lambda) = \Lambda$ olacak şekilde $V$ içinde kompakt bir $\Lambda$ kümesi vardır. $\Lambda$ kümesi $f^M$'nin hiperbolik bir kümesidir ve $\Lambda$ üzerinde $f^M$, iki sembol üzerindeki iki yönlü kaydırmaya eşleniktir.
:::

Birkhoff, bir transversal homoklinik noktaya yığılan periyodik yörüngeler bulmuştu. Smale bunların ardındaki at nalını gördü ve teoremi ispatladı [@smale1965]. Moser'in ders notları dizilerle bir ispat verir [@moser1973], bir başkası da [@katok1995, Bölüm 6] içindedir. Teoremi bir modelde ispatlıyoruz. Bu modelde $f$, $p$ yakınında doğrusaldır ve $q$'nun $p$'den uzaklaşan gezintisi bir ötelemedir. Genel ispat aynı resmi izler, yalnızca kesin formüllerin yerini lambda lemması ve koniler alır.

*Model.* $\kappa \ge 2$ ve $0 < \delta < \frac13$ olsun. $f$, düzlemin bir difeomorfizması olsun ve $\{ \lvert x \rvert \le (1 + \delta)/\kappa, \ \lvert y \rvert \le 1 + \delta \}$ şeridinde $f(x, y) = (\kappa x, y / \kappa)$ olsun. Böylece $p = 0$ bir eyerdir ve eksenler yerel manifoldlardır. Bir $N \ge 1$ için şunu varsayın:
$$ f^N(x, y) = (x - 1, \ y + 1) \qquad \text{şu küme üzerinde: } B_u = [1 - \delta, 1 + \delta] \times [-\delta, \delta] . $$ {#eq:hors-excursion}
O zaman $q_u = (1, 0) \in W^u(p)$ noktası $f^N$ ile $q_s = (0, 1) \in W^s(p)$ noktasına gider, yani $q_s$ bir homoklinik noktadır. Yatay eksenin $q_u$ yakınındaki parçasının görüntüsü $q_s$ yakınında yataydır ve orada düşey eksen $W^s$'yi transversal olarak keser. @fig:hors-homoclinic (a), $\kappa = 3$, $\delta = 0.2$ ve $N = 1$ için resmi gösteriyor.

::: figure fig:hors-homoclinic {fig=n10-hors-homoclinic panels=2 width=1.0}
Smale ve Birkhoff teoreminin modeli; $\kappa = 3$, $\delta = 0.2$, $n = 2$ ve $N = 1$. (a) $U = [-\delta, 1 + \delta]^2$ kutusu, kararsız ve kararlı eksenleriyle $0$ eyeri, $q_u$ ve $q_s$ homoklinik noktaları, $B_u$ kutusu ve görüntüsü $B_s = f^N(B_u)$, ve $D$ şeridi. (b) Büyütülmüş $D$ şeridi, ince $D_0$ ve $D_1$ şeritleri ve bunların $F = f^3$ altındaki görüntüleri; görüntüler $D$'yi ters yönde keser.
:::

$\kappa^{-n} (1 + \delta) \le \delta$ olacak şekilde bir $n \ge 1$ seçin, $M = n + N$ olsun ve $D = [-\delta, \delta] \times [-\delta, 1 + \delta]$ olsun; bu, $q_s$'yi içeren, kararlı eksen boyunca uzanan bir şerittir. Şunları tanımlayın:
$$ D_0 = \{ (x, y) \in D : \lvert x \rvert \le \delta \kappa^{-M} \} , \qquad D_1 = \{ (x, y) \in D : x \in \kappa^{-n} [1 - \delta, 1 + \delta] \} . $$
İki şerit ayrıktır ve $\kappa^{-n}(1 + \delta) \le \delta$ olduğu için $D_1$, $D$ içinde yer alır. $D_0$'ın bir noktası $M$ adım boyunca doğrusal şeritte kalır, bu yüzden $D_0$ üzerinde $f^M(x, y) = (\kappa^M x, \kappa^{-M} y)$ olur. $D_1$'in bir noktası $n$ adım boyunca doğrusal şeritte kalır ve $\kappa^{-n}(1 + \delta) \le \delta$ olduğundan $B_u$ içine düşer. Sonra gezinti onu $q_s$ yakınına geri götürür. Böylece
$$ F = f^M = \begin{cases} (\kappa^M x, \ \kappa^{-M} y) & \text{şu küme üzerinde: } D_0 , \\ (\kappa^n x - 1, \ \kappa^{-n} y + 1) & \text{şu küme üzerinde: } D_1 . \end{cases} $$ {#eq:hors-model-map}
Her kol afindir, $x$'i uzatır, $y$'yi büzer ve şeridini $D$'nin bir yatay şeridi üzerine gönderir:
$$ F(D_0) = [-\delta, \delta] \times \kappa^{-M} [-\delta, 1 + \delta] , \qquad F(D_1) = [-\delta, \delta] \times \big( 1 + \kappa^{-n} [-\delta, 1 + \delta] \big) . $$
@fig:hors-homoclinic (b), $D_0 \cup D_1$ ile $F(D_0) \cup F(D_1)$'in buluştuğu dört dikdörtgeni gösteriyor. Bu, Kısım 9.1'deki at nalıdır, yalnızca oranlar farklıdır.

*@thm:hors-smale-birkhoff teoreminin modelde ispatı.* $F$ altında birinci koordinat, $x \mapsto \kappa^M x$ ve $x \mapsto \kappa^n x - 1$ kollarına sahip $X$ dönüşümüdür. Bu kollar, $I = [-\delta, \delta]$ aralığının iki ayrık alt aralığında tanımlıdır ve her biri aralığını $I$ üzerine genişleten bir afin dönüşümle gönderir. $F^{-1}$ altında ikinci koordinat, $J = [-\delta, 1 + \delta]$ aralığının iki ayrık alt aralığında $y \mapsto \kappa^M y$ ve $y \mapsto \kappa^n (y - 1)$ kollarına sahip $Y$ dönüşümüdür; her kol aralığını $J$ üzerine gönderir. @lem:hors-tent-itinerary ispatı, $T$'nin yalnızca bu özelliklerini kullanır. Bu yüzden $I$'nın, $X$-yörüngeleri tanım kümesinde kalan noktaları bir $C_X$ Cantor kümesi oluşturur ve güzergâh, $C_X$'ten $\Sigma_2$ üzerine bir homeomorfizmadır. Aynısı $Y$ ve bir $C_Y$ Cantor kümesi için de geçerlidir. @prop:hors-product-cantor ve @thm:hors-horseshoe-conjugacy içindeki gibi, $F$-yörüngeleri $D_0 \cup D_1$ içinde kalan noktalar $\Lambda = C_X \times C_Y$ kümesini oluşturur ve kod, $\Lambda$ üzerinde $F$'den iki yönlü kaydırmaya bir eşlenikliktir. $F$'nin türevi köşegendir; elemanları $D_0$ üzerinde $\kappa^M$ ve $\kappa^{-M}$, $D_1$ üzerinde $\kappa^n$ ve $\kappa^{-n}$'dir. Bu yüzden $\Lambda$, $F$ için hiperboliktir. Geriye, $\Lambda$'nın $f$ altındaki yörüngesinin halkanın yakınında kaldığını görmek kalır. $0 < j < N$ için $f^j(B_u)$ kutuları $\delta \to 0$ iken $f^j(q_u)$ noktalarına büzülür. Bu kutuların dışında, bu yörüngenin bir noktası $(x_0, y_0) \in \Lambda$ ve $0 \le k \le M$ için $(\kappa^k x_0, \kappa^{-k} y_0)$ biçimindedir. Burada $y_0$'ın $0$'a ya da $1$'e uzaklığı en çok $\delta$'dır. Durumlar tek tek kontrol edilince, maksimum normunda böyle bir noktanın $p$'ye, bir $f^{k-n}(q_u) = (\kappa^{k-n}, 0)$ noktasına ya da bir $f^k(q_s) = (0, \kappa^{-k})$ noktasına uzaklığının en çok $\delta + 2\kappa^{-n/2}$ olduğu görülür. Küçük $\delta$ ve büyük $n$ için yörünge $V$ içinde kalır. $\square$

$\kappa = 3$, $\delta = 0.2$, $n = 2$ ve $N = 1$ için $F$'nin $D_1$ içindeki sabit noktası $9x - 1 = x$ ve $\frac19 y + 1 = y$ denklemlerini çözer, yani $(\frac18, \frac98)$'dir. $f$ altındaki yörüngesi şudur:
$$ \big( \tfrac18, \tfrac98 \big) \mapsto \big( \tfrac38, \tfrac38 \big) \mapsto \big( \tfrac98, \tfrac18 \big) \mapsto \big( \tfrac18, \tfrac98 \big) , $$
Bu, homoklinik halka boyunca bir kez dolaşan, $f$'nin periyodu $3$ olan bir periyodik yörüngesidir. $0^k 1$ kodu, halkadaki her turdan önce eyerin yakınında $kM$ adım bekleyen yörüngeler verir. Bunlar, Birkhoff'un bir homoklinik yörünge yakınında bulduğu periyodik yörüngelerdir.

## Duffing denklemi

@ex:stm-duffing içindeki zorlanmış, sönümlü Duffing denklemi için, $\omega = 1$ iken Melnikov teoremi (@thm:stm-melnikov), @eq:stm-duffing-threshold gereğince $\gamma / \delta > 0.7530$ olduğunda yeterince küçük her $\varepsilon \ne 0$ için Poincaré dönüşümünün transversal homoklinik noktalarını verir. O zaman @thm:hors-smale-birkhoff gereğince Poincaré dönüşümünün bir yinelemesinin bir at nalı vardır. Böylece osilatörün, hepsi zorlayıcı kuvvetin periyodunun katları olan, sonsuz sayıda farklı periyotlu periyodik çözümleri vardır. Sıfırlar ve birlerden oluşan her iki yönlü dizi için, dizinin öngördüğü sırayla eyerin yakınında bekleyen ya da homoklinik halka boyunca bir tur atan bir çözümü vardır. At nalı bir çekici değildir, bu yüzden tipik bir çözüm, uzun ve düzensiz bir geçici rejimden sonra yine de bir periyodik harekete oturabilir.

Böyle bir davranışla ilk kez zorlanmış van der Pol denkleminde karşılaşıldı. Cartwright ve Littlewood, yan yana duran ve birbirinden çok farklı iki periyotlu periyodik çözümler buldu [@cartwright1945]. Levinson denklemi parçalı doğrusal bir denkleme sadeleştirdi ve sembol dizileriyle kodlanan sonsuz çoklukta periyodik çözüm buldu [@levinson1949]. At nalı, Smale'in onun makalesini okumasından doğdu.

::: check chk:hors-smale-birkhoff
1. $\kappa = 3$, $\delta = 0.2$, $n = 2$ ve $N = 1$ olan modelde $D_0$, $D_1$, $F(D_0)$ ve $F(D_1)$ kümelerini hesaplayın.
2. $F$'nin $D_0$ içindeki sabit noktasını bulun. Bu, $f$'nin hangi yörüngesidir?
3. $\kappa = 2$ ve $\delta = 0.2$ için $\kappa^{-n}(1 + \delta) \le \delta$ koşulunu sağlayan en küçük $n$ kaçtır?
:::
