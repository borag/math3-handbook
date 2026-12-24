---
title: Kritik bir ayrıt
source: content/D7-extremal-combinatorics/05-counting-removal/07-rmvl-critical.md
source_hash: "739c459b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi $H$ çizgeleri için Turán çizgesi bütün büyük $n$ değerlerinde ekstremaldir? $T_r(n)$ çizgesinin bir parçasının içine bir ayrıt ekleyin. Bu, $H$'nin bir kopyasını oluşturmuyorsa $T_r(n)$ ekstremal değildir. Bir kopya ancak $H$'nin özel bir ayrıtı varsa oluşur.

::: definition def:rmvl-critical (Kritik ayrıt)
$H$, bir $e$ ayrıtı olan bir çizge olsun ve $H - e$ bu ayrıtın çıkarıldığı çizge olsun. $\chi(H - e) < \chi(H)$ ise $e$ ayrıtına *kritik* denir. Kritik bir ayrıtı olan bir çizgeye **renk kritik çizge** (color-critical graph) denir.
:::

$e = uv$ kritik ise $\chi(H - e) = \chi(H) - 1$ olur, çünkü $u$ için yeni bir renk her zaman yeterlidir. $H - e$ çizgesinin $\chi(H) - 1$ renkle yapılan her boyamasında $u$ ve $v$ köşeleri aynı renktedir.

::: example ex:rmvl-critical-list (Kritik ayrıtı olan ve olmayan çizgeler)
- Tek uzunluklu bir döngüde her ayrıt kritiktir: o ayrıt olmadan döngü bir yoldur. Kromatik sayı 3'ten 2'ye iner.
- $K_{r+1}$ çizgesinde her ayrıt kritiktir.
- Bir tekerleğin, çember denen bir döngünün bütün köşelerine komşu olan ve göbek denen bir köşesi vardır. Çember tek uzunlukluysa kromatik sayı 4'tür. Çemberin bir ayrıtının silinmesi, kromatik sayısı 3 olan bir çizge verir. Demek ki böyle bir ayrıt kritiktir.
- Çemberinin köşe sayısı çift bir $k \ge 4$ sayısı olan bir tekerleğin kromatik sayısı 3'tür ve $k$ üçgeni vardır. Her ayrıt bunların en çok ikisindedir, bu yüzden her silmeden sonra bir üçgen kalır. Kritik ayrıt yoktur.
- Sekizyüzlünün kromatik sayısı 3'tür ve 8 üçgeni vardır; her ayrıt bunların ikisindedir. Kritik ayrıtı yoktur.
:::

::: theorem thm:rmvl-critical (Simonovits)
$H$, $\chi(H) = r + 1 \ge 2$ olan bir çizge olsun.

1. $H$'nin kritik bir ayrıtı varsa öyle bir $n_0$ vardır ki $\operatorname{ex}(n, H) = t_r(n)$ eşitliği bütün $n \ge n_0$ için sağlanır ve $T_r(n)$, $n$ köşeli ve $t_r(n)$ ayrıtlı, $H$ içermeyen biricik çizgedir.
2. $H$'nin kritik ayrıtı yoksa $\operatorname{ex}(n, H) \ge t_r(n) + 1$ eşitsizliği bütün $n > r$ için sağlanır.
:::

Demek ki tek uzunluklu döngüler için maksimum, büyük $n$ değerlerinde üçgendekiyle aynıdır: $\lfloor \frac{n^2}{4} \rfloor$. Çemberi tek uzunluklu olan tekerlekler için maksimum $t_3(n)$'dir, yani $K_4$ için olanla aynıdır.

$t \ge 2$ olmak üzere, tam $r$-parçalı $K_r(t)$ çizgesinin bir parçasının içine bir ayrıt ekleyerek elde ettiğimiz çizge $K_r^+(t)$ olsun. @fig:rmvl-critical bu çizgenin neden önemli olduğunu gösteriyor.

::: figure fig:rmvl-critical {fig=d7-rmvl-critical width=0.62}
Üst parçasının içinde fazladan bir $uv$ ayrıtı olan $T_2(10)$ Turán çizgesi ve bu ayrıttan geçen, kalın çizilmiş bir beşgen. $uv$ çıkarılınca beşgen, uçları aynı parçada olan 5 köşeli bir yoldur.
:::

::: lemma lem:rmvl-plus (Hepsi için bir çizge)
$H$'nin $h$ köşesi ve kritik bir ayrıtı olsun ve $\chi(H) = r + 1 \ge 2$ olsun. O zaman $K_r^+(h)$, $H$'yi içerir.
:::

::: proof
$e = uv$ kritik ayrıt olmak üzere, $H - e$ çizgesini $r$ renkle boyayın. O zaman $u$ ve $v$ aynı renktedir. Her renk sınıfında en çok $h$ köşe vardır. Her sınıfı $K_r^+(h)$ çizgesinin kendine ait bir parçasına gönderin. $u$ ve $v$'nin sınıfı, $u$ ve $v$ fazladan ayrıtın uçlarına gelecek biçimde, bu ayrıtın bulunduğu parçaya gider.
:::

Az sayıda ayrıtın eksik olduğu yerde $K_r(t)$ bulan kısa bir lemmaya da ihtiyacımız var.

::: lemma lem:rmvl-rich (Az sayıda eksik ikili)
$c > 0$, $\beta > 0$ ve $t \ge 1$ sayıları $t^2 \beta < c^2$ koşulunu sağlasın. $N_1, \dots, N_r$, $n$ köşeli bir çizgede her birinin en az $cn$ ve en az $t$ köşesi olan ayrık köşe kümeleri olsun. İki farklı kümeden alınan köşe ikililerinden en çok $\beta n^2$ tanesinin komşu olmadığını varsayalım. O zaman $t$ köşeli öyle $P_i \subseteq N_i$ kümeleri vardır ki $P_i$ ve $P_j$'nin bütün köşeleri $i \ne j$ için birbirine komşudur.
:::

::: proof
Her $i$ için, $N_i$'nin $t$ köşeli bütün alt kümeleri arasından rastgele bir $P_i$ kümesini bağımsız olarak seçin. Bir $x \in N_i$, $y \in N_j$ ikilisi $\frac{t}{\lvert N_i \rvert} \cdot \frac{t}{\lvert N_j \rvert} \le \frac{t^2}{c^2 n^2}$ olasılıkla seçilir. Demek ki seçilen ve komşu olmayan ikililerin sayısının beklenen değeri en çok $\frac{t^2}{c^2 n^2} \cdot \beta n^2 < 1$ olur. Demek ki en az bir seçim için böyle bir ikili yoktur.
:::

## En küçük derece büyükken ispat

Ana adım, hiçbir köşesinin derecesi küçük olmayan çizgeleri ele alır. $T_r(n)$ çizgesinin en küçük derecesi $n - \lceil \frac{n}{r} \rceil$'dir.

::: lemma lem:rmvl-critical-degree (Büyük dereceler durumu)
$H$'nin kritik bir ayrıtı olsun ve $\chi(H) = r + 1 \ge 3$ olsun. Öyle bir $n_1$ vardır ki bütün $n \ge n_1$ için şu geçerlidir. $G$, $n$ köşeli, $H$ içermeyen, $e(G) \ge t_r(n)$ ve $\delta(G) \ge n - \lceil \frac{n}{r} \rceil$ olan bir çizge ise $G = T_r(n)$ olur.
:::

Planın üç adımı var. Kararlılık gereğince $G$, $T_r(n)$'ye çok yakındır. Kendi parçasında çok sayıda komşusu olan bir köşe $K_r^+(h)$ çizgesinin bir kopyasını verirdi. Bir parçanın içindeki bir ayrıt da öyle.

::: proof
$h = v(H) \ge 3$, $c = \frac{1}{4r}$ ve $\varepsilon = \frac{1}{(48 r h)^2}$ olsun. O zaman $h^2 \cdot 2 \varepsilon < c^2$ ve $6 \sqrt{\varepsilon} \le \frac{1}{8r}$ olur. @lem:rmvl-plus gereğince $G$ çizgesi $K_r^+(h)$ çizgesini içermez. $n$'yi her adımın gerektirdiği kadar büyük alırız.

*Adım 1: bölüntü.* @thm:rmvl-stability gereğince $G$ çizgesinin $T_r(n)$'ye uzaklığı en çok $\varepsilon n^2$'dir. Demek ki köşelerin $r$ parçaya, parçaların içinde en çok $\varepsilon n^2$ ayrıt olan bir bölüntüsü vardır. $V_1, \dots, V_r$, parçaların içindeki ayrıtların $i$ sayısı en küçük olan bir bölüntü olsun; böylece $i \le \varepsilon n^2$ olur. O zaman her $v \in V_j$ köşesinin diğer her parçada en az $V_j$'deki kadar komşusu vardır, çünkü aksi hâlde $v$'yi taşımak $i$'yi küçültür.

$a_j = \lvert V_j \rvert$ olsun. Farklı parçalarda bulunan $\frac{1}{2}(n^2 - \sum_j a_j^2)$ köşe ikilisi vardır. Bunların $m$ tanesi komşu olmasın. O zaman şu sağlanır:
$$ t_r(n) \le e(G) = i + \frac{1}{2} \Bigl( n^2 - \sum_j a_j^2 \Bigr) - m . $$ {#eq:rmvl-critical-count}
$T_r(n)$ çizgesinin parça büyüklüklerinin $\frac{n}{r}$'den farkı 1'den küçüktür, bu yüzden $t_r(n) \ge \left(1 - \frac{1}{r}\right) \frac{n^2}{2} - \frac{r}{2}$ olur. $\sum_j a_j^2 - \frac{n^2}{r} = \sum_j (a_j - \frac{n}{r})^2$ olduğundan, @eq:rmvl-critical-count eşitsizliği büyük $n$ için şunu verir:
$$ m + \frac{1}{2} \sum_j \Bigl( a_j - \frac{n}{r} \Bigr)^2 \le i + \frac{r}{2} \le 2 \varepsilon n^2 $$
Demek ki farklı parçalardaki ikililerden en çok $2 \varepsilon n^2$ tanesi komşu değildir ve $\lvert a_j - \frac{n}{r} \rvert \le 2 \sqrt{\varepsilon} \, n$ eşitsizliği her $j$ için sağlanır.

*Adım 2: kendi parçasında az komşu.* Bir $v \in V_1$ köşesinin $V_1$'de en az $cn$ komşusu olduğunu varsayalım. O zaman her parçada en az $cn$ komşusu vardır. @lem:rmvl-rich lemmasını $N_j = N(v) \cap V_j$ kümelerine $\beta = 2 \varepsilon$ ve $t = h$ ile uygulayın. Lemma, $h$ köşeli olan ve $K_r(h)$ oluşturan $P_1, \dots, P_r$ kümelerini verir ve $v$ bunların bütün köşelerine komşudur. Bir $p \in P_1$ köşesi alın ve $P_1$'in başka bir köşesinin yerine $v$'yi koyun. Bu, birinci parçasında fazladan $vp$ ayrıtı olan bir $K_r(h)$ verir, bu yüzden $G$, $K_r^+(h)$ çizgesini içerir; bu bir çelişkidir. Aynısı diğer parçalar için de geçerlidir. Demek ki her köşenin kendi parçasında $cn$'den az komşusu vardır.

*Adım 3: parçaların içinde ayrıt yok.* $uv$'nin, $u, v \in V_1$ olan bir ayrıt olduğunu varsayalım. $u$ köşesinin en az $n - \frac{n}{r} - 1$ komşusu vardır ve bunların $cn$'den azı $V_1$'dedir. $V_1$'in dışında en çok $n - \frac{n}{r} + 2 \sqrt{\varepsilon} \, n$ köşe vardır. Demek ki bunların en çok $(c + 2\sqrt{\varepsilon}) n + 1$ tanesi $u$'ya komşu değildir. Aynısı $v$ için de geçerlidir. $N_j$, $u$ ve $v$'nin $V_j$'deki ortak komşularının kümesi olsun ($j \ge 2$) ve $N_1 = V_1 \setminus \{u, v\}$ olsun. O zaman her $j$ için, $n$ büyükken şu sağlanır:
$$ \lvert N_j \rvert \ge \frac{n}{r} - 2 \sqrt{\varepsilon} \, n - 2 (c + 2 \sqrt{\varepsilon}) n - 2 = \frac{n}{2r} - 6 \sqrt{\varepsilon} \, n - 2 \ge \frac{3n}{8r} - 2 \ge cn $$
@lem:rmvl-rich gereğince $h$ köşeli olan ve $K_r(h)$ oluşturan $P_j \subseteq N_j$ kümeleri vardır. $P_1$'in iki köşesinin yerine $u$ ve $v$'yi koyun. Her ikisi de $P_2, \dots, P_r$ kümelerinin bütün köşelerine komşudur, bu yüzden bu, fazladan ayrıtı $uv$ olan $K_r^+(h)$ çizgesidir; bu bir çelişkidir.

Demek ki $G$, $r$-parçalıdır ve parçaları $V_j$ olan tam $r$-parçalı çizgenin bir alt çizgesidir. @prop:tur-edge-count gereğince bu çizgenin en çok $t_r(n)$ ayrıtı vardır ve eşitlik yalnızca $T_r(n)$ için sağlanır. $e(G) \ge t_r(n)$ olduğundan $G = T_r(n)$ elde ederiz.
:::

## İspatın sonu

::: proof (@thm:rmvl-critical için ispat)
*Madde 2.* $n > r$ olsun. O zaman $T_r(n)$ çizgesinin bir parçasında iki köşe vardır ve bunların arasına bir $f$ ayrıtı ekleriz. Yeni çizgenin $H$'nin bir kopyasını içerdiğini varsayalım. Kopyanın $f$ çıkarılmış hâli $T_r(n)$'nin içindedir, bu yüzden $r$ renkle bir boyaması vardır. $\chi(H) = r + 1$ olduğundan kopya $f$'yi içermek zorundadır ve $f$ kopyanın kritik bir ayrıtıdır. Demek ki $H$'nin kritik ayrıtı yoksa yeni çizge $H$ içermez ve $t_r(n) + 1$ ayrıtı vardır.

*Madde 1, $r = 1$ için.* Burada $H - e$ çizgesinin kromatik sayısı 1'dir, bu yüzden $H$'nin tek bir ayrıtı vardır. $n \ge v(H)$ için $H$ içermeyen bir çizgenin hiç ayrıtı yoktur ve $T_1(n)$ çizgesinin de hiç ayrıtı yoktur.

*Madde 1, $r \ge 2$ için.* $T_r(n)$ çizgesi $H$ içermez, çünkü $r$ renkle bir boyaması vardır. $n_1 \ge 2$, @lem:rmvl-critical-degree ile verilen sayı olsun ve $n \ge n_0 = n_1^2$ olsun. $G$, $n$ köşeli, $H$ içermeyen ve $e(G) \ge t_r(n)$ olan bir çizge olsun. $G = T_r(n)$ olduğunu göstermeliyiz.

$T_r(m)$ çizgesinin en küçük derecesi için $\delta_m = m - \lceil \frac{m}{r} \rceil$ yazalım. $T_r(m)$'den bu derecede bir köşe silersek $T_r(m - 1)$ elde ederiz. Demek ki $t_r(m - 1) = t_r(m) - \delta_m$ olur. $G_n = G$ ile başlayın. $m > n_1$ olduğu ve $G_m$'nin derecesi en çok $\delta_m - 1$ olan bir köşesi bulunduğu sürece, $G_{m-1}$'i elde etmek için bu köşeyi silin. O zaman şu sağlanır:
$$ e(G_{m-1}) - t_r(m-1) \ge e(G_m) - (\delta_m - 1) - t_r(m) + \delta_m = e(G_m) - t_r(m) + 1 . $$
Demek ki dizideki her çizge için $e(G_m) \ge t_r(m) + (n - m)$ olur. Dizi $m = n_1$'e ulaşsaydı $G_{n_1}$ çizgesinin en az $n - n_1 \ge n_1^2 - n_1 > \binom{n_1}{2}$ ayrıtı olurdu ve bu olanaksızdır. Demek ki dizi, $\delta(G_m) \ge \delta_m$ olan bir $m > n_1$ değerinde durur. @lem:rmvl-critical-degree gereğince $G_m = T_r(m)$, dolayısıyla $e(G_m) = t_r(m)$ olur. Bu, $n - m \le 0$ verir. Demek ki $m = n$ ve $G = T_r(n)$ olur.
:::

::: example ex:rmvl-pentagon (Beşgen)
$C_5$ döngüsünün kritik bir ayrıtı vardır ve $r = 2$'dir, bu yüzden $\operatorname{ex}(n, C_5) = \lfloor \frac{n^2}{4} \rfloor$ eşitliği bütün büyük $n$ için sağlanır. Küçük $n$ için bu yanlıştır. 4 köşeli hiçbir çizge $C_5$ içermez, bu yüzden $\operatorname{ex}(4, C_5) = 6 > 4$ olur. 5 köşede, $K_4$ ile ona bir ayrıtla bağlanan bir köşenin birlikte 7 ayrıtı vardır, oysa $\lfloor \frac{25}{4} \rfloor = 6$'dır. 7 köşede, bir ortak köşesi olan iki $K_4$ kopyasının $12 = \lfloor \frac{49}{4} \rfloor$ ayrıtı vardır. Demek ki $T_2(7)$, bu sayıda ayrıtı olan ve $C_5$ içermeyen biricik çizge değildir.
:::

::: pitfall pit:rmvl-large-n ($n$ üzerindeki koşul)
İspattaki $n_0$ düzenlilik lemmasından gelir, bu yüzden devasa büyüklüktedir. Verilen bir $H$ çizgesi için doğrudan bir ispat çok daha küçük bir sayı verebilir. Teorem yalnızca istisnaların bir yerde bittiğini söyler.
:::

::: check chk:rmvl-critical
1. Çemberi 5 köşeli olan bir tekerleğin hangi ayrıtları kritiktir?
2. Petersen çizgesinin kromatik sayısı 3'tür ve birçok tek uzunluklu döngüsü vardır. Kritik bir ayrıtı var mıdır? Bundan $\operatorname{ex}(n, H)$ için ne çıkar?
3. @lem:rmvl-critical-degree için verilen ispatın 3. adımı $G$'nin en küçük derecesini nerede kullanır?
:::
