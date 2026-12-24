---
title: Kararlılık
source: content/D7-extremal-combinatorics/01-turan-stability/05-tstb-stability.md
source_hash: "60e1335b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:tstb-furedi kısmındaki silmelerden sonra çizge $r$-parçalıdır ve hâlâ neredeyse $t_r(n)$ ayrıtı vardır. O hâlde parçaların büyüklükleri neredeyse eşit olmalı ve parçalar arasındaki ayrıtların neredeyse hepsi bulunmalıdır. Bu kısımda bunu, $T_r(n)$ çizgesine olan uzaklık hakkında bir önermeye dönüştürüyoruz.

## İki çizge arasındaki uzaklık

::: definition def:tstb-edit-distance (Düzenleme uzaklığı)
$G$ ve $H$, aynı $V$ köşe kümesi üzerinde çizgeler olsun. $G$ ile $H$ için **çizgelerin düzenleme uzaklığı** (edit distance of graphs) şudur:
$$ \lvert E(G) \mathbin{\triangle} E(H) \rvert , $$
yani iki çizgenin yalnız birinde ayrıt olan köşe ikililerinin sayısıdır. $n$ köşeli bir $G$ çizgesi için $G$'den $T_r(n)$ çizgesine uzaklık, $G$ ile $V$ üzerinde $T_r(n)$ çizgesine izomorf olan bir çizgenin düzenleme uzaklıklarının en küçüğüdür.
:::

Demek ki düzenleme uzaklığı, bir çizgeden öbürüne geçmek için eklememiz ya da silmemiz gereken ayrıtları sayar. Üçgen eşitsizliğini sağlar, çünkü $G$ ile $H$ arasında farklı olan bir ikili, $G$ ile $F$ arasında ya da $F$ ile $H$ arasında farklıdır. En çok $\binom{n}{2}$ olur ve onu $n^2$ ile karşılaştırırız.

::: example ex:tstb-edit ($K_{4,6}$ ve $K_{5,5}$)
Her iki çizgenin de 10 köşesi vardır. $K_{4,6}$ çizgesinin tarafları 4 köşeli $A$ ve 6 köşeli $B$ olsun. Bir $b$ köşesini $B$'den $A$'ya taşırsak $K_{5,5}$ çizgesinin bir kopyasını elde ederiz. Bunun için $b$'deki 4 ayrıtı siler ve $b$'den $B$'nin geri kalanına giden 5 ayrıtı ekleriz. Bu iki çizgenin düzenleme uzaklığı 9'dur. $K_{5,5}$ çizgesinin hiçbir kopyası daha yakın değildir. Bir kopyanın bir tarafında $A$'nın $a$ köşesi ve $B$'nin $5 - a$ köşesi bulunsun. $K_{4,6}$ ile ortak ayrıtlarının sayısı, $0 \le a \le 4$ olmak üzere, $a(a + 1) + (4 - a)(5 - a) = 2a^2 - 8a + 20 \le 20$ olur. O hâlde uzaklık en az $24 + 25 - 2 \cdot 20 = 9$'dur.
:::

Demek ki $T_2(n)$ çizgesinden yalnızca bir ayrıtı eksik olan bir çizgenin uzaklığı yaklaşık $n$ olabilir. Ayrıt sayısı uzaklığın yalnızca kaba bir ölçüsüdür ve sonraki teorem ne kadar kaba olduğunu söyler.

## Kararlılık teoremi

::: theorem thm:tstb-stability (Kararlılık, Erdős ve Simonovits)
$r \ge 1$ olsun. Her $\varepsilon > 0$ için, yalnızca $r$ ve $\varepsilon$ sayılarına bağlı olan ve şu özelliği taşıyan bir $\delta > 0$ vardır. Bütün $n \ge 1$ için, $K_{r+1}$ içermeyen ve en az $t_r(n) - \delta n^2$ ayrıtı olan $n$ köşeli her çizgenin $T_r(n)$ çizgesine uzaklığı en çok $\varepsilon n^2$ olur. $\delta = \min\left( \frac{\varepsilon}{6}, \frac{\varepsilon^2}{2r} \right)$ alınabilir.
:::

Bu, tam çizgeler için **kararlılık teoremi**dir (stability theorem). @fig:tstb-stability, teoremin $r = 3$ için ne söylediğini gösteriyor.

::: figure fig:tstb-stability {fig=d7-tstb-stability width=0.6}
$T_3(12)$ çizgesine yakın bir çizge: 12 köşesi ve 42 ayrıtı vardır, $K_4$ içermez; Turán çizgesinin 48 ayrıtı vardır. Üç parça boyalıdır ve 5, 4 ve 3 köşelidir. İki kalın ayrıt bir parçanın içindedir, yedi kesikli çizgi ise farklı parçalarda olup ayrıt olmayan ikililerdir. Öbür ayrıtlar ince çizilmiştir.
:::

::: proof
Plan: Füredi'nin teoremi $G$'ye yakın bir $r$-parçalı çizge verir. $G$'nin, aynı parçalar üzerindeki tam $r$-parçalı $H$ çizgesinden farklı olduğu az sayıdaki ikiliyi sayarız. Sonra parçaların büyüklüklerinin neredeyse eşit olduğunu gösteririz; böylece az sayıda köşeyi başka parçalara taşıyınca $H$'den $T_r(n)$ çizgesinin bir kopyasını elde ederiz.

$G$'nin $n$ köşesi ve $0 \le t \le \delta n^2$ olmak üzere $t_r(n) - t$ ayrıtı olsun, $G$ çizgesi $K_{r+1}$ içermesin. @eq:tstb-parts ile verilen parçaları alın, parça sayısı $r$ olana kadar boş parçalar ekleyin ve $H$, bu parçalarla kurulan tam $r$-parçalı çizge olsun. $e(H) = t_r(n) - s$ olsun ve $G$'nin parçaların içindeki ayrıtlarının sayısı $i$ olsun. @prop:tur-edge-count gereğince $s \ge 0$ olur ve @eq:tstb-inner, $e(G) + i \le e(H)$ olduğunu söyler. Bu şu demektir:
$$ i + s \le t . $$ {#eq:tstb-i-plus-s}

*Adım 1: $G$'den $H$'ye.* Parçaların içindeki $i$ ayrıtı sileriz. Geriye kalan çizge, $H$'nin $e(G) - i$ ayrıtlı bir alt çizgesidir, bu yüzden $e(H) - e(G) + i = t - s + i$ ayrıt eksiktir. O hâlde $G$ ile $H$'nin düzenleme uzaklığı $i + (t - s + i) \le t + 2i \le 3t$ olur.

*Adım 2: parçaların büyüklükleri.* $H$'nin parçalarının büyüklükleri $a_1 \ge a_2 \ge \dots \ge a_r$, $T_r(n)$ için büyüklükler $b_1 \ge \dots \ge b_r$ olsun. $n = qr + p$ ve $0 \le p < r$ ile, $j \le p$ için $b_j = q + 1$ ve $j > p$ için $b_j = q$ olur. $d_j = a_j - b_j$ olsun; o hâlde $\sum_j d_j = 0$ olur. Parça büyüklükleri $a_j$ olan bir tam $r$-parçalı çizgenin $\frac{1}{2}(n^2 - \sum_j a_j^2)$ ayrıtı vardır. Bu yüzden şunu elde ederiz:
$$ 2s = \sum_j a_j^2 - \sum_j b_j^2 = \sum_j d_j^2 + 2 \sum_j b_j d_j = \sum_j d_j^2 + 2 \sum_{j \le p} d_j , $$
burada son adım $\sum_j q\, d_j = 0$ eşitliğini kullanır. Son toplam negatif değildir. $a_1 + \dots + a_p < p(q + 1)$ olsaydı $a_p \le q$ olurdu; o zaman sonraki bütün büyüklükler en çok $q$ olurdu ve bütün büyüklüklerin toplamı $p(q + 1) + (r - p) q = n$ sayısından küçük olurdu, bu bir çelişkidir. O hâlde $\sum_j d_j^2 \le 2s$ olur.

*Adım 3: $H$'den $T_r(n)$ çizgesine.* Bütün büyüklükler doğru olana kadar, $d_j > 0$ olan parçalardan $d_j < 0$ olan parçalara köşe taşırız. Taşınan köşelerin sayısı şunu sağlar:
$$ M = \frac{1}{2} \sum_j \lvert d_j \rvert \le \frac{1}{2} \sqrt{r \sum_j d_j^2} \le \sqrt{\frac{rs}{2}} , $$
burada Cauchy ve Schwarz eşitsizliği kullanılmıştır. Bir köşe ikilisinin durumu ancak iki köşeden biri taşınırsa değişebilir. O hâlde en çok $M(n - 1)$ ikili değişir ve $H$ ile $T_r(n)$ çizgesinin yeni kopyasının düzenleme uzaklığı $Mn$'den küçüktür ya da 0'dır.

*Son.* $s \le t \le \delta n^2$ olduğundan, $G$'den $T_r(n)$ çizgesine uzaklık en çok şudur:
$$ 3t + n \sqrt{\frac{rs}{2}} \le \left( 3 \delta + \sqrt{\frac{r \delta}{2}} \right) n^2 . $$ {#eq:tstb-explicit}
$\delta \le \frac{\varepsilon}{6}$ ile birinci terim en çok $\frac{\varepsilon}{2}$, $\delta \le \frac{\varepsilon^2}{2r}$ ile ikinci terim en çok $\frac{\varepsilon}{2}$ olur.
:::

$\delta$ içinde $\varepsilon$'un karesinin bulunması $r \geq 2$ için gereklidir: $n = 2k$ olmak üzere $K_{k + c,\, k - c}$ çizgesinde yalnızca $c^2$ ayrıt eksiktir, ama $K_{k,k}$ çizgesine uzaklık yaklaşık $cn$ olur. @exr:tstb-stability-k4 bunu üç parça için ele alır.

Erdős ve Simonovits teoremi, kromatik sayısı $r + 1$ olan her yasak $F$ çizgesi için ve $\varepsilon n^2$ yerine $o(n^2)$ ile ispatladı [@simonovits1968]. Bölüm 5, genel durumu @thm:tstb-stability teoreminden çıkarır.

## İki parçalı olmayan üçgensiz çizgeler

Üçgenler için kesin sonuç verebiliriz. Aşağıdaki sınır, üçgen içermeyen bir çizgenin ne zaman iki parçalı olması gerektiğini söyler.

::: proposition prop:tstb-nonbipartite (İki parçalı olmayan en iyi çizge)
$G$, $n$ köşeli, üçgen içermeyen ve iki parçalı olmayan bir çizge olsun. O zaman $n \ge 5$ olur ve $G$'nin en çok $\left\lfloor \frac{(n-1)^2}{4} \right\rfloor + 1$ ayrıtı vardır.
:::

::: proof
Plan: tek uzunluklu en kısa bir döngü $C$, $C$ dışındaki her köşeyle en çok iki ayrıtla bağlıdır ve çizgenin geri kalanı Mantel'in sınırını sağlar.

@thm:bipartite-odd-cycle gereğince tek uzunluklu bir döngü vardır. $C$, bunların en kısalarından biri ve uzunluğu $\ell$ olsun. $G$ üçgen içermediğinden $n \ge \ell \ge 5$ olur. $C$ döngüsünün kirişi yoktur ve $C$ dışındaki her köşenin $C$ üzerinde en çok iki komşusu vardır; her iki olgu da @thm:tur-andrasfai ispatında gösterilmiştir. $p = n - \ell$ olsun. $C$ dışındaki $p$ köşenin arasında @thm:tur-mantel gereğince en çok $p^2/4$ ayrıt vardır. O hâlde şu geçerlidir:
$$ e(G) \le \ell + 2p + \frac{p^2}{4} = \frac{(p + 4)^2}{4} + \ell - 4 = \frac{(n - \ell + 4)^2}{4} + \ell - 4 . $$
Sağ tarafa $f(\ell)$ diyelim. $5 \le \ell \le n - 1$ için şunu buluruz:
$$ f(\ell) - f(\ell + 1) = \frac{2(n - \ell + 4) - 1}{4} - 1 \ge \frac{9}{4} - 1 > 0 , $$
o hâlde $f(\ell) \le f(5) = \frac{(n-1)^2}{4} + 1$ olur. Ayrıt sayısı bir doğal sayıdır ve bu, aşağı yuvarlamayı verir.
:::

@sec:tstb-opening kısmındaki 21 ayrıtlı çizge, $n = 10$ için sınıra ulaşıldığını gösterir. @exr:tstb-best-nonbipartite bunu her $n \ge 5$ için yapar. $\lfloor \frac{n^2}{4} \rfloor - \lfloor \frac{(n-1)^2}{4} \rfloor = \lfloor \frac{n}{2} \rfloor$ olduğundan, üçgen içermeyen bir çizge, ayrıt sayısı maksimumdan en çok $\lfloor \frac{n}{2} \rfloor - 2$ eksikse iki parçalıdır.

Brouwer aynı sayıyı bütün $r$ değerleri için buldu. Teoremini ispatsız veriyoruz [@brouwer1981; @kangpikhurko2005]. $r \ge 2$ ve $n \ge 2r + 1$ olsun. $K_{r+1}$ içermeyen ve $r$-parçalı olmayan $n$ köşeli bir çizgenin en çok $t_r(n) - \lfloor \frac{n}{r} \rfloor + 1$ ayrıtı vardır ve bu sınıra ulaşılır. $r = 2$ için bu, @prop:tstb-nonbipartite önermesidir.

## İki parçalı olmaktan uzak bir çizgede üçgenler

Sonraki lemma öbür yönde çalışır. Bir çizge çok sayıda silme gerektiriyorsa, ayrıt sayısı $n^2/4$ değerinin biraz altında olduğunda da çok sayıda üçgeni vardır. İspat, her köşede ayrıtları @sec:tstb-majorization kısmındaki kurulumla aynı biçimde siler. Bölüm 12, üçgen içermeyen çizgelerin neredeyse hepsinin iki parçalı olmaya yakın olduğunu göstermek için bu lemmayı kullanır.

::: lemma lem:tstb-far (İki parçalı olmaktan uzaklık üçgen verir)
$G$, $n \ge 1$ köşeli ve $m$ ayrıtlı bir çizge olsun; $D \ge 0$ da öyle bir sayı olsun ki $G$'yi iki parçalı yapmak için en az $D$ ayrıtın silinmesi gereksin. $t(v)$, $v$ köşesini içeren üçgenlerin sayısı olsun. O zaman her $v$ köşesi için şu geçerlidir:
$$ 2 t(v) \ge D - m + \sum_{u \in N(v)} d(u) , $$ {#eq:tstb-far-vertex}
ve $G$'nin en az $\dfrac{n}{6} \left( m + D - \dfrac{n^2}{4} \right)$ üçgeni vardır.
:::

::: proof
Plan: her $v$ köşesi için köşe kümesini $N(v)$ ve geri kalanı olarak ikiye ayırırız. İki tarafın içindeki ayrıtların sayısı en az $D$'dir ve $v$ çok sayıda üçgende bulunmadıkça bunların büyük bölümü geri kalanın içindedir. Sonra bütün $v$ köşeleri üzerinden toplam alırız.

$v$'yi sabit tutalım ve $R = V \setminus N(v)$ olsun. $N(v)$ içindeki bütün ayrıtları ve $R$ içindeki bütün ayrıtları silersek geriye iki parçalı bir çizge kalır. O hâlde $D \le e(N(v)) + e(R)$ olur. $N(v)$ içindeki bir ayrıt $v$ ile bir üçgen oluşturur, bu yüzden $e(N(v)) = t(v)$ olur. $\sum_{u \in N(v)} d(u)$ toplamında $N(v)$ ile $R$ arasındaki her ayrıt bir kez, $N(v)$ içindeki her ayrıt iki kez sayılır. O hâlde bir ucu $N(v)$ içinde olan ayrıtların sayısı $\sum_{u \in N(v)} d(u) - t(v)$ olur ve şunu elde ederiz:
$$ e(R) = m - \sum_{u \in N(v)} d(u) + t(v) . $$ {#eq:tstb-rest}
Bu iki değer $D \le 2t(v) + m - \sum_{u \in N(v)} d(u)$ eşitsizliğini verir, bu da @eq:tstb-far-vertex eşitsizliğidir.

Şimdi $T$ üçgenlerin sayısı olsun; o hâlde $\sum_v t(v) = 3T$ olur. $\sum_v \sum_{u \in N(v)} d(u)$ çift toplamında $d(u)$ terimi, $u$'nun her $v$ komşusu için bir kez geçer, bu yüzden toplam $\sum_u d(u)^2$ olur. Cauchy ve Schwarz eşitsizliği ve @thm:handshake gereğince bu en az $(2m)^2/n$ olur. @eq:tstb-far-vertex eşitsizliğini bütün $v$ köşeleri üzerinden toplarız:
$$ 6T \ge n(D - m) + \frac{4m^2}{n} . $$
$\left( \frac{2m}{n} - \frac{n}{2} \right)^2 \ge 0$ eşitsizliğinden $\frac{4m^2}{n^2} \ge 2m - \frac{n^2}{4}$ elde ederiz. O hâlde $6T \ge n \left( D - m + 2m - \frac{n^2}{4} \right) = n \left( m + D - \frac{n^2}{4} \right)$ olur.
:::

::: example ex:tstb-far (10 köşeli iki çizge)
Bir ayrıt eklenmiş $K_{5,5}$ için $m = 26$ ve $D = 1$ olur. Lemma en az $\frac{10}{6}(26 + 1 - 25) = 3.33\ldots$ üçgen, yani en az 4 üçgen verir; gerçek sayı 5'tir. Beşgenin şişirilmesi için $m = 20$ ve $D = 4$ olur. Sınır $\frac{10}{6}(24 - 25) < 0$ olur; üçgen içermeyen bir çizge için böyle olması gerekir.
:::

Üçgen içermeyen bir çizgede lemma $D \le \frac{n^2}{4} - m$ olduğunu söyler. $D$ ve $m$ doğal sayı olduğundan $D \le \lfloor \frac{n^2}{4} \rfloor - m$ olur. Bu, Füredi'nin teoreminin $r = 2$ durumudur.

::: check chk:tstb-stability
1. $K_{1,3}$ çizgesinden $T_2(4)$ çizgesine uzaklığı bulun.
2. $r = 2$ ve $\varepsilon = 0.02$ olsun. @thm:tstb-stability hangi $\delta$ değerini verir? $n = 1000$ için kaç ayrıt eksik olabilir?
3. Bir çizgenin 100 köşesi ve 2450 ayrıtı var ve 100 silme onu iki parçalı yapmıyor. En az 850 üçgeni olduğunu gösterin.
:::
