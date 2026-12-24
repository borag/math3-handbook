---
title: Kuazi rastgele çizgeler
source: content/D7-extremal-combinatorics/04-regularity-lemma/07-szrl-quasirandom.md
source_hash: "0fb39e5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Rastgele görünmenin beş yolu

Ayrıt olasılığı $p$ olan bir rastgele çizgenin birçok tipik özelliği vardır: büyük kümelerin arasında yaklaşık olarak beklenen sayıda ayrıt bulunur, iki köşenin yaklaşık $p^2 n$ ortak komşusu vardır ve bu böyle sürer. Şaşırtıcı olan şudur: bir sayı, 4-döngülerin sayısı, bunların hepsini denetler.

Bunlar, büyüyen çizgeler hakkında önermelerdir. Bütün bu kısım boyunca $0 \le p \le 1$ sayısını sabit tutalım, $S$ pozitif tam sayılardan oluşan sonsuz bir küme olsun ve her $n \in S$ için $G_n$, $n$ köşeli ve $e(G_n)$ ayrıtlı bir çizge olsun; burada $2 e(G_n) = p n^2 + o(n^2)$. Böylece $d(V, V)$ yoğunluğunun limiti $p$'dir. $o(f(n))$ sembolü, sabit tutulan her $\eta > 0$ ve bütün büyük $n \in S$ için $\eta f(n)$'den küçük olan bir hatanın yerine geçer.

::: definition def:szrl-quasirandom (Kuazi rastgele çizgeler)
Bütün $X, Y \subseteq V(G_n)$ kümeleri üzerinden $\big\lvert e(X, Y) - p \, \lvert X \rvert \, \lvert Y \rvert \big\rvert$ ifadesinin en büyük değeri $o(n^2)$ ise, $G_n$ çizgelerinin dizisine $p$ yoğunluğuyla *kuazi rastgele* denir ve her $G_n$ çizgesine **kuazi rastgele çizge** (quasirandom graph) denir.
:::

O zaman tek parçalı bölüntü, büyük bir $G_n$ çizgesini @thm:szrl-weak anlamında betimler.

$v(H)$ ve $e(H)$, bir $H$ çizgesinin köşe ve ayrıt sayıları olsun. $\hom(H, G)$, $H$'nin köşelerinden $G$'nin köşelerine giden ve $H$'nin her ayrıtını $G$'nin bir ayrıtına götüren dönüşümlerin sayısı olsun. Komşu olmayan iki köşenin görüntüleri eşit olabilir. Örneğin $\hom(C_4, G)$, uzunluğu 4 olan $u, x, v, y, u$ kapalı yürüyüşlerini sayar. Sabit tutulan $u$ ve $v$ için $\lvert N(u) \cap N(v) \rvert$ seçenek vardır; bu, $x$ ve $y$'nin her biri için geçerlidir. Dolayısıyla
$$ \hom(C_4, G) = \sum_{u, v \in V} \lvert N(u) \cap N(v) \rvert^2 = \lambda_1^4 + \dots + \lambda_n^4 , $$ {#eq:szrl-hom-c4}
burada $\lambda_1 \ge \dots \ge \lambda_n$, komşuluk matrisinin özdeğerleridir. İkinci eşitlik geçerlidir, çünkü her iki taraf da bu matrisin dördüncü kuvvetinin izidir (@thm:walks, @thm:trace-det-eigenvalues).

En çok $\binom{v(H)}{2} n^{v(H) - 1} = o(n^{v(H)})$ dönüşüm birebir değildir. Bu yüzden aşağıda bütün dönüşümleri mi yoksa yalnızca birebir olanları, yani $H$'nin etiketli kopyalarını mı saydığımız önemli değildir.

::: theorem thm:szrl-quasirandom (Chung, Graham ve Wilson)
Yukarıdaki gibi $2e(G_n) = p n^2 + o(n^2)$ olan $G_n$ çizgeleri için aşağıdaki özellikler denktir.

(a) Dizi, $p$ yoğunluğuyla kuazi rastgeledir.

(b) $\hom(H, G_n) = p^{e(H)} n^{v(H)} + o(n^{v(H)})$; bu, sabit tutulan her $H$ çizgesi için geçerlidir.

(c) $\hom(C_4, G_n) \le p^4 n^4 + o(n^4)$.

(d) $\displaystyle \sum_{u, v \in V(G_n)} \big\lvert \lvert N(u) \cap N(v) \rvert - p^2 n \big\rvert = o(n^3)$.

(e) $\lambda_1 = pn + o(n)$ ve $\lvert \lambda_i \rvert$ değerlerinin $i \ge 2$ olanlar arasında en büyüğü $o(n)$'dir.
:::

@fig:szrl-quasirandom, ispatladığımız gerektirmeleri gösteriyor. (c) özelliği (b)'den çok daha zayıf görünür, ama oklar çemberi dolanır.

::: figure fig:szrl-quasirandom {fig=d7-szrl-quasirandom width=0.8}
Beş özellik ve ispattaki gerektirmeler. (a)'dan (b)'ye giden adım, $H$'nin ayrıtlarını birbiri ardına değiştirir. (c)'den (d) üzerinden (a)'ya giden adımlar Cauchy ve Schwarz eşitsizliğini, (c) ile (e) arasındakiler ise izleri kullanır.
:::

::: proof
Plan: çember boyunca (a)'dan (b)'ye, (c)'ye, (d)'ye ve yeniden (a)'ya gideriz, sonra (e)'yi (c)'ye bağlarız.

*(a), (b)'yi gerektirir.* $\delta_n n^2$, @def:szrl-quasirandom içindeki en büyük değer olsun; böylece $\delta_n \to 0$. $e_1, \dots, e_r$, $H$'nin ayrıtları ve $h = v(H)$ olsun. Her $\varphi \colon V(H) \to V(G_n)$ dönüşümü için, her $e_i = xy$ ayrıtına bir çarpan düşecek şekilde $r$ çarpanlı bir çarpım alın. Çarpan, $i \le j$ için $p$'dir. $i > j$ için ise $\varphi(x)\varphi(y)$ bir ayrıtsa 1, değilse 0'dır. $S_j$, bu çarpımların bütün $\varphi$ dönüşümleri üzerinden toplamı olsun; burada $0 \le j \le r$. O zaman $S_0 = \hom(H, G_n)$ ve $S_r = p^r n^h$ olur. $S_{j-1}$ ile $S_j$'yi karşılaştırırız. $e_j = xy$ olsun ve $H$'nin diğer bütün köşelerinin görüntülerini sabit tutalım. Başka hiçbir çarpan hem $\varphi(x)$'e hem $\varphi(y)$'ye bağlı değildir. Bu yüzden diğer çarpanların çarpımı, $\varphi(x)$ belli bir $X$ kümesinde ve $\varphi(y)$ belli bir $Y$ kümesinde ise $p^{j-1}$, aksi hâlde 0'dır. $\varphi(x)$ ve $\varphi(y)$ üzerinden toplam, $p^{j-1} \big( e(X, Y) - p \lvert X \rvert \lvert Y \rvert \big)$ katkısını $S_{j-1} - S_j$ farkına verir; bu katkı mutlak değerce en çok $\delta_n n^2$'dir ve diğer görüntüler için $n^{h-2}$ seçenek vardır. Dolayısıyla $\lvert S_{j-1} - S_j \rvert \le \delta_n n^h$ ve $\big\lvert \hom(H, G_n) - p^r n^h \big\rvert \le r \, \delta_n n^h = o(n^h)$.

*(b), (c)'yi gerektirir.* $H = C_4$ alın.

*(c), (d)'yi gerektirir.* $c(u, v) = \lvert N(u) \cap N(v) \rvert$ olsun. Derecesi $d(w)$ olan her $w$ köşesi, $d(w)^2$ sıralı ikilinin ortak komşusudur. Cauchy ve Schwarz eşitsizliğiyle
$$ \sum_{u, v} c(u, v) = \sum_w d(w)^2 \ge \frac{1}{n} \Big( \sum_w d(w) \Big)^2 = p^2 n^3 + o(n^3) . $$ {#eq:szrl-codegree-sum}
(c) ve @eq:szrl-hom-c4 gereğince bütün $c(u, v)^2$ değerlerinin toplamı en çok $p^4 n^4 + o(n^4)$'tür. Dolayısıyla
$$ \sum_{u, v} \big( c(u, v) - p^2 n \big)^2 = \sum_{u, v} c(u, v)^2 - 2 p^2 n \sum_{u, v} c(u, v) + p^4 n^4 \le o(n^4) . $$
$n^2$ ikili vardır. Cauchy ve Schwarz gereğince (d)'deki toplam en çok $\big( n^2 \cdot o(n^4) \big)^{1/2} = o(n^3)$ olur.

*(d), (a)'yı gerektirir.* Önce hemen hemen bütün derecelerin $pn$'ye yakın olduğunu gösterelim. (d) ve @eq:szrl-codegree-sum içindeki ilk eşitlik gereğince $\sum_w d(w)^2 = p^2 n^3 + o(n^3)$, ayrıca $\sum_w d(w) = p n^2 + o(n^2)$. Dolayısıyla
$$ \sum_w \big( d(w) - pn \big)^2 = p^2 n^3 - 2pn \cdot p n^2 + p^2 n^3 + o(n^3) = o(n^3) , $$
ve Cauchy ve Schwarz gereğince $\sum_w \lvert d(w) - pn \rvert = o(n^2)$. Şimdi $X, Y \subseteq V(G_n)$ olsun ve her $y$ köşesi için $f(y) = \lvert N(y) \cap X \rvert - p \lvert X \rvert$ olsun. O zaman
$$ \sum_{y \in V} f(y)^2 = \sum_{u, v \in X} c(u, v) - 2p \lvert X \rvert \sum_{u \in X} d(u) + p^2 \lvert X \rvert^2 n . $$
Birinci toplam (d) gereğince $p^2 n \lvert X \rvert^2 + o(n^3)$, ikincisi ise $pn \lvert X \rvert + o(n^2)$'dir. Bu yüzden sağ taraf, $X$'e bağlı olmayan bir hatayla $o(n^3)$'tür. Dolayısıyla
$$ \big\lvert e(X, Y) - p \lvert X \rvert \lvert Y \rvert \big\rvert = \Big\lvert \sum_{y \in Y} f(y) \Big\rvert \le \Big( \lvert Y \rvert \sum_{y \in V} f(y)^2 \Big)^{1/2} = o(n^2) . $$

*(c), (e)'yi gerektirir.* En büyük özdeğer en az ortalama derece kadardır (@thm:gmx-degree-bounds), dolayısıyla $\lambda_1 \ge pn + o(n)$. (c) ve @eq:szrl-hom-c4 gereğince $\lambda_1^4 \le p^4 n^4 + o(n^4)$, dolayısıyla $\lambda_1 = pn + o(n)$. O zaman $\sum_{i \ge 2} \lambda_i^4 \le p^4 n^4 + o(n^4) - \lambda_1^4 = o(n^4)$ olur ve her $\lvert \lambda_i \rvert$, $i \ge 2$ için, $o(n)$'dir.

*(e), (c)'yi gerektirir.* Bütün $\lambda_i^2$ değerlerinin toplamı, komşuluk matrisinin karesinin izidir: $2e(G_n) \le n^2$. $\lvert \lambda_i \rvert \le \mu$ eşitsizliği bütün $i \ge 2$ için geçerliyse, $\hom(C_4, G_n) = \lambda_1^4 + \sum_{i \ge 2} \lambda_i^4 \le \lambda_1^4 + \mu^2 n^2$ olur. $\lambda_1 = pn + o(n)$ ve $\mu = o(n)$ ile bu, $p^4 n^4 + o(n^4)$ olur.
:::

$2e(G) = d n^2$ olan bir çizge her zaman $\hom(C_4, G) \ge \lambda_1^4 \ge d^4 n^4$ eşitsizliğini sağlar. Demek ki kuazi rastgele dizilerde 4-döngülerin sayısı, küçük bir hata farkıyla, yoğunluklarına göre olabilecek en küçük sayıdır.

::: example ex:szrl-random-graph (Rastgele çizgeler kuazi rastgeledir)
$n$ köşenin her ikilisi $p$ olasılıkla bir ayrıt olsun ve bütün seçimler bağımsız olsun. Sabit tutulan $X$ ve $Y$ için $e(X, Y)$ sayısı, $\binom{n}{2}$ tane $\{u, v\}$ ikilisi üzerinden bir toplamdır. Her ayrıt 0, 1 ya da 2 kez sayılır. @thm:hoeffding gereğince $e(X, Y)$ sayısının beklenen değerinden en az $\eta n^2$ kadar farklı olma olasılığı en çok $2 \exp \Big( - \frac{2 \eta^2 n^4}{4 \binom{n}{2}} \Big) \le 2 e^{-\eta^2 n^2}$'dir. Beklenen değer $p \, \lvert X \rvert \, \lvert Y \rvert - p \, \lvert X \cap Y \rvert$'dir, çünkü bir köşe kendisine komşu değildir. Son terim en çok $n$'dir. $4^n$ tane $(X, Y)$ ikilisi vardır ve $4^n \cdot 2 e^{-\eta^2 n^2} \to 0$; bu, sabit tutulan her $\eta > 0$ için geçerlidir. Dolayısıyla 1'e yakınsayan bir olasılıkla bütün hatalar en çok $(\eta + \frac{1}{n}) n^2$ olur.
:::

## Paley çizgeleri

Bir $n \equiv 1 \pmod 4$ asalı için $P(n)$ Paley çizgesinin köşeleri $n$ modülüne göre kalanlardır ve $x$ ile $y$, $x - y$ sıfırdan farklı bir kare ise komşudur (@def:srg-paley-graph).

::: proposition prop:szrl-paley (Paley çizgeleri kuazi rastgeledir)
$P(n)$ Paley çizgeleri, $n \equiv 1 \pmod 4$ asalları için, $\frac{1}{2}$ yoğunluğuyla kuazi rastgeledir.
:::

::: proof
@thm:srg-paley gereğince her köşenin derecesi $\frac{n-1}{2}$'dir, komşu iki köşenin $\frac{n - 5}{4}$ ortak komşusu vardır ve komşu olmayan iki farklı köşenin $\frac{n-1}{4}$ ortak komşusu vardır. Dolayısıyla $2e = \frac{n(n-1)}{2} = \frac{1}{2} n^2 + o(n^2)$. (d)'deki toplamda $p = \frac{1}{2}$ alınınca $u \ne v$ olan terimler en çok $\frac{5}{4}$, diğer $n$ terim ise en çok $\frac{n}{4}$'tür. Toplam en çok $\frac{5}{4} n^2 + \frac{1}{4} n^2 = o(n^3)$ olur.
:::

Demek ki beş özelliğin hepsi Paley çizgeleri için geçerlidir. Örneğin üçgen için (b), $P(n)$'nin yaklaşık $\frac{1}{6} \cdot \frac{n^3}{8}$ üçgeni olduğunu söyler. (a) ise sayılar hakkında bir önermedir: $X$ ve $Y$ kalanlardan oluşan büyük kümelerse, $x - y$ farklarının yaklaşık yarısı karedir.

::: example ex:szrl-paley-13 (13 köşeli Paley çizgesi)
13 modülüne göre sıfırdan farklı kareler $1, 3, 4, 9, 10, 12$'dir. Her köşenin 6 komşusu vardır, komşu köşelerin 2 ortak komşusu, diğer ikililerin ise 3 ortak komşusu vardır. Sabit tutulan $u$ için 6 ortak komşulu bir köşe, yani $v = u$, 2 ortak komşulu altı köşe ve 3 ortak komşulu altı köşe vardır. Dolayısıyla @eq:szrl-hom-c4 gereğince
$$ \hom(C_4, P(13)) = 13 \cdot (6^2 + 6 \cdot 2^2 + 6 \cdot 3^2) = 13 \cdot 114 = 1482 . $$
Özdeğerler aynı sayıyı verir. Bunlar bir kez $6$ ve her biri altı kez olmak üzere $\frac{-1 + \sqrt{13}}{2} \approx 1.303$ ve $\frac{-1 - \sqrt{13}}{2} \approx -2.303$'tür (@thm:srg-multiplicities). Son ikisinin kareleri $\frac{7 \mp \sqrt{13}}{2}$'dir ve dördüncü kuvvetlerinin toplamı $\frac{2 (49 + 13)}{4} = 31$'dir. Dolayısıyla bütün dördüncü kuvvetlerin toplamı $6^4 + 6 \cdot 31 = 1296 + 186 = 1482$'dir.

Bu yoğunluk için $d^4 n^4$ alt sınırı $6^4 = 1296$'dır.
:::

Genel $n$ için aynı hesap $\frac{n-1}{2}$ ve $\frac{-1 \pm \sqrt{n}}{2}$ özdeğerlerini verir. İkinci türdekiler $\sqrt{n}$ mertebesindedir ve bu, (e)'deki $o(n)$ sınırından çok daha küçüktür.

::: pitfall pit:szrl-edges-needed (Ayrıt sayısı teoremin bir parçasıdır)
$2 e(G_n) = p n^2 + o(n^2)$ varsayımı teoremin bir parçasıdır. $p = \frac{1}{2}$ ile (c) özelliği hiç ayrıtı olmayan çizgeler için doğrudur, ama bunlar $\frac{1}{2}$ yoğunluğuyla kuazi rastgele değildir. $o(n^2)$ ayrıtlı çizgeler için teorem $p = 0$ ile geçerlidir ve hiçbir şey söylemez: o zaman beş özelliğin hepsi aşikâr nedenlerle doğrudur.
:::

$\varepsilon > 0$ sayısını sabit tutalım. $G_n$ çizgeleri kuazi rastgeleyse, büyük $n$ için $(V, V)$ ikilisi $\varepsilon$-düzenlidir: $\lvert X \rvert, \lvert Y \rvert \ge \varepsilon n$ için $e(X, Y)$ sayısındaki $o(n^2)$ hatası, yoğunlukta bir $o(1)$ hatasıdır.

::: check chk:szrl-quasirandom
1. $m$ ayrıtlı ve $t$ üçgenli bir $G$ çizgesi için $\hom(K_2, G)$ ve $\hom(K_3, G)$ sayılarını bulun.
2. $2n$ köşeli $K_{n,n}$ tam iki parçalı çizgelerinin yoğunluğu $d(V, V) = \frac{1}{2}$'dir. (a), (c) ve (e) özelliklerinden hangileri sağlanmaz? Her birini doğrudan kontrol edin.
3. (d)'nin (a)'yı gerektirdiğinin ispatı ayrıt sayısını nerede kullanır?
:::
