---
title: Alıştırmalar
source: content/D7-extremal-combinatorics/02-erdos-stone-simonovits/exercises.md
source_hash: "7761fff1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:esst-three-densities {level=1}
Petersen çizgesinin, küpün çizgesinin ve $K_7$ çizgesinin Turán yoğunluğunu bulun. Üçünün her biri için, yoğunluğu bu sayının üzerinde olan hangi çizgelerde Erdős-Stone teoreminin bir kopya vadettiğini söyleyin.
:::

::: exercise exr:esst-five {level=1}
$\operatorname{ex}(5, K_4^{(3)}) = 7$ değeri, en az 3 üçlünün eksik olması gerektiğini söyler.

1. Bunu yalnızca eksik üçlülere bakarak yeniden gösterin: 4 köşeli beş kümenin her biri bir eksik üçlü içermelidir. Verilen bir üçlüyü bu kümelerin kaçı içerir?
2. İşe yarayan, 3 eksik üçlüden oluşan bütün kümeleri bulun. Köşelerin yeniden adlandırılması farkıyla kaç tane vardır?
:::

::: exercise exr:esst-turan-ten {level=1}
Turán'ın kuruluşunun, $n = 10$ için, büyüklükleri 4, 3, 3 olan sınıflarla kaç ayrıtı vardır? Yoğunluğu hesaplayın ve $\frac{5}{9}$'in üzerindeki bir yoğunluğun Turán'ın sanısıyla neden çelişmediğini açıklayın.
:::

::: exercise exr:esst-partite-density {level=1}
$3a$ köşeli bir hiperçizge olarak $K^{(3)}(a)$ hiperçizgesinin yoğunluğunu $a = 1, 2, 3, 10$ için ve $a \to \infty$ için limitini hesaplayın. $a$'yı sabit tutarak limiti $\pi(K^{(3)}(a))$ Turán yoğunluğuyla karşılaştırın ve farkı açıklayın.
:::

::: exercise exr:esst-c4-quotient {level=2}
$\operatorname{ex}(n, C_4)$ sayısının $n = 4, \dots, 8$ için değerleri $4, 6, 7, 9, 11$'dir.

1. @prop:esst-density-exists içindeki oranları hesaplayın ve artmadıklarını kontrol edin.
2. $n$'den $n + 1$'e giden, $4 \le n \le 7$ koşulunu sağlayan her adım için gerçek değeri, @eq:esst-average ile elde edilip aşağı yuvarlanan sınırla karşılaştırın. Hangi adımlarda sınıra ulaşılır?
3. $\operatorname{ex}(9, C_4)$ için hangi sınırı, $\pi(C_4)$ için hangi sınırı elde edersiniz? $\pi(C_4)$ kaçtır?
:::

::: exercise exr:esst-bipartite {level=2}
$H$ iki parçalı bir çizge ve $\delta > 0$ olsun.

1. @thm:tur-kst teoreminden şunu çıkarın: öyle bir $n_0$ vardır ki $n \ge n_0$ köşeli ve en az $\delta n^2$ ayrıtlı her çizge $H$'yi içerir.
2. $H = C_6$ ve $\delta = \frac{1}{10}$ olsun. $n_0 = 300$ değerinin işe yaradığını gösterin.
:::

::: exercise exr:esst-delta-triangle {level=2}
@thm:esst-supersaturation içinde $H = K_3$ ve $\varepsilon = \frac{1}{10}$ olsun.

1. $\operatorname{ex}(m, K_3) \le (\frac{1}{2} + \frac{\varepsilon}{2}) \binom{m}{2}$ eşitsizliğini sağlayan en küçük $m \ge 3$ sayısını bulun.
2. $n \ge m$ köşeli ve en az $\frac{3}{5} \binom{n}{2}$ ayrıtlı bir çizgenin en az $\binom{n}{3}/3300$ üçgeni olduğunu teoremin ispatıyla gösterin.
3. Aynı çizgeler için @prop:tur-triangle-count hangi sınırı verir?
:::

::: exercise exr:esst-finite-family {level=2}
$\mathcal{F}$, her biri en az bir ayrıtlı çizgelerden oluşan, sonlu ve boş olmayan bir aile olsun.

1. $\pi(\mathcal{F}) = \min_{H \in \mathcal{F}} \pi(H)$ olduğunu ispatlayın.
2. Aynısı sonsuz bir çizge ailesi için de doğru mudur?
3. $k \ge 3$ olmak üzere $k$-düzgün hiperçizge aileleri için hangi eşitsizlik geçerlidir ve ispatınızın hangi adımı çizgeleri kullanır?
:::

::: exercise exr:esst-unequal-parts {level=2}
$r \ge 1$ ve $\varepsilon > 0$ olsun. Şu özelliği taşıyan $c > 0$ ve $n_0$ sayılarının var olduğunu ispatlayın. $n \ge n_0$ köşeli ve en az $(1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$ ayrıtlı her çizge, $r + 1$ parçalı bir tam çok parçalı çizge içerir; burada $r$ parçanın büyüklüğü en az $c \log n$, son parçanın büyüklüğü en az $n^{1/2}$'dir. Sonra $\frac{1}{2}$ üssünün yerine herhangi bir sabit $\beta < 1$ koyun; burada $c$, $\beta$'ya bağlı olabilir.
:::

::: exercise exr:esst-inside-edges {level=2}
$G$, $A$ üzerindeki bir $G_A$ çizgesi ile $B$ üzerindeki bir $G_B$ çizgesinin birleştirmesi olsun; burada $\lvert A \rvert \ge 2$ ve $\lvert B \rvert \ge 2$'dir. @sec:esst-opening kısmı, $G$ içindeki bir sekizyüzlünün $A$ ve $B$'nin içinde en az 4 ayrıt kullandığını gösterir.

1. Şunu ispatlayın: $G$ ancak ve ancak $G_A$ veya $G_B$ bir $C_4$ içeriyorsa ya da $G_A$ ve $G_B$ çizgelerinin her ikisi de 3 köşeli bir yol içeriyorsa bir sekizyüzlü içerir.
2. $n \ge 8$ olmak üzere $T_2(n)$ Turán çizgesine, bir sekizyüzlü ortaya çıkacak şekilde, 4 ayrıtlı hangi kümeleri ekleyebiliriz?
:::

::: exercise exr:esst-decaen-five {level=2}
$\mathcal{G}$, $n \ge 5$ köşeli, $e > 0$ ayrıtlı, $K_4^{(3)}$ hiperçizgesinin $q$ kopyasını içeren ve $K_5^{(3)}$ içermeyen 3-düzgün bir hiperçizge olsun.

1. $Q$'nun bir $K_4^{(3)}$ kopyası, $Q'$'nün kopya olmayan 4 köşeli bir küme ve $\lvert Q \cap Q' \rvert = 3$ olduğu $(Q, Q')$ ikililerini sayın. En az $2(n - 4) q$ ikili olduğunu gösterin ve $q \le \frac{n - 2}{8} e$ sonucunu çıkarın.
2. @thm:esst-decaen ispatındaki alt sınırı $\lvert P \rvert \ge (n - 3) e - 4q$ olarak değiştirin.
3. $\operatorname{ex}(n, K_5^{(3)}) \le \left( 1 - \frac{n - 4}{6(n - 2)} \right) \binom{n}{3}$ ve $\pi(K_5^{(3)}) \le \frac{5}{6}$ sonucuna varın.
:::

::: exercise exr:esst-linear {level=2}
$\mathcal{G}$, her köşe ikilisinin en çok bir ayrıtta bulunduğu, $n$ köşeli 3-düzgün bir hiperçizge olsun.

1. $\mathcal{G}$'nin en çok $\frac{n(n-1)}{6}$ ayrıtı olduğunu ve Fano düzleminin bu sınıra ulaştığını gösterin.
2. Demek ki Fano düzleminin az ayrıtı vardır: 35 üçlüden 7'si. Buna rağmen Turán yoğunluğunun 0 olmadığını ispatlayın. Belirtilen $\frac{3}{4}$ değerini kullanmayın.
:::

::: exercise exr:esst-search-six {level=2 compute=true}
6 köşeli, $K_4^{(3)}$ içermeyen bir hiperçizgenin eksik üçlülerinin en küçük sayısını, ortalama alma yoluyla elde edilen sınırı kullanmadan bulan bir program yazın. Sonra bu büyüklükteki bütün eksik üçlü kümelerini listeleyin. Kaç tane vardır ve köşelerin yeniden adlandırılması farkıyla kaç tane vardır? Bunları Turán'ın kuruluşuyla karşılaştırın.
:::

::: exercise exr:esst-lean-density {level=2 lean=true}
Mathlib'de Turán yoğunluğu `SimpleGraph.turanDensity` olarak bulunur. Erdős-Stone teoreminin, ayrıt sayısı yerine en küçük dereceyi kullanan bir biçimi de vardır: `SimpleGraph.eventually_completeEquipartiteGraph_isContained_of_minDegree`.

1. $H$, 3 renkle uygun boyaması olan sonlu bir çizge ve $\varepsilon > 0$ olsun. Yeterince büyük bütün $n$'ler için, $n$ köşeli ve en küçük derecesi en az $(\frac{1}{2} + \varepsilon) n$ olan her çizgenin $H$'yi içerdiğini Lean'de ispatlayın.
2. $H$, 2 renkle uygun boyaması olmayan bir çizge olsun. $\pi(H) \ge \frac{1}{2}$ olduğunu Lean'de ispatlayın.
3. Kâğıt üzerinde ayrıtlardan derecelere geçin: $n$ köşeli ve en az $(\frac{1}{2} + \varepsilon) \binom{n}{2}$ ayrıtlı bir çizgenin, büyük $n$ için, $n' \ge \frac{\sqrt{\varepsilon}}{2} n$ köşeli ve en küçük derecesi en az $(\frac{1}{2} + \frac{\varepsilon}{4}) n'$ olan bir üretilmiş alt çizgesi olduğunu gösterin. Kromatik sayısı 3 olan her $H$ çizgesi için $\pi(H) = \frac{1}{2}$ sonucuna varın.
:::

::: exercise exr:esst-random-partite {level=3}
$k \ge 2$ ve $t \ge 2$ olsun. Şunu ispatlayın: $k$ ve $t$'ye bağlı öyle bir $c > 0$ vardır ki her $n \ge k$ için $n$ köşeli, $K^{(k)}(t)$ içermeyen bir $k$-düzgün hiperçizge vardır ve bu hiperçizgenin ayrıt sayısı en az şudur:
$$ c \, n^{k - \beta} \quad \text{ayrıt, burada } \beta = \frac{k(t-1)}{t^k - 1}, $$
Üssü, $k = 3$ ve $t = 2$ için @thm:esst-erdos-partite ile karşılaştırın.
:::

::: exercise exr:esst-minus-edge {level=3}
$K_4^{(3)-}$, 4 köşeli ve 3 ayrıtlı hiperçizge olsun. $0, 1, 2, 3, 4, \infty$ köşelerini ve $i = 0, \dots, 4$ için $\{\infty, i, i+1\}$ ve $\{i, i+1, i+3\}$ biçimindeki on üçlüyü alın; burada sayılar 5 modülüne göre okunur.

1. 4 köşeli her kümenin bu on üçlüden tam olarak 2 tanesini içerdiğini gösterin.
2. Her köşenin yerine $6^{j-1}$ köşeli bir sınıf koyun, on üçlüye karşılık gelen bütün üçlüleri alın ve kuruluşu her sınıfın içinde tekrarlayın. $6^j$ köşe üzerinde elde edilen sonucun $K_4^{(3)-}$ içermediğini gösterin.
3. $\pi(K_4^{(3)-}) \ge \frac{2}{7}$ sonucunu çıkarın.
:::

::: exercise exr:esst-graph-jumps {level=3}
1. Her $\alpha \in [0, 1)$ sayısının $k = 2$ için bir sıçrama olduğunu ispatlayın ve her $\alpha$ için bir $c$ sabiti bulun.
2. Kromatik sayıları kullanmadan şunu çıkarın: her biri en az bir ayrıtlı çizgelerden oluşan, boş olmayan her ailenin Turán yoğunluğu, $r \ge 1$ olmak üzere $1 - \frac{1}{r}$ sayılarından biridir.
:::

::: exercise exr:esst-larger-tripartite {level=3}
$t \ge 2$ olsun. $G$, $A$ üzerindeki $K_{t,t}$ içermeyen bir çizge ile $B$ üzerindeki bir eşlemenin birleştirmesi olsun.

1. $G$'nin $K_3(t)$ içermediğini ispatlayın.
2. Şunu çıkarın: $t$'ye bağlı öyle bir $c > 0$ vardır ki yeterince büyük bütün $n$'ler için $\operatorname{ex}(n, K_3(t)) \ge \frac{n^2}{4} + c \, n^{2 - 2/(t+1)}$ olur.
:::

::: exercise exr:esst-second-construction {level=4 source=kostochka1982}
Kostochka, Turán'ın kuruluşu kadar ayrıtı olan geniş bir hiperçizge sınıfı buldu [@kostochka1982]. Bu alıştırma, ikililerin Fon-Der-Flaass'a dayanan bir yönlendirmesiyle [@razborov2011] bunlardan bazılarını verir.

$S$, tekrarlara izin verilen, $m \ge 1$ gerçek sayıdan oluşan sonlu bir liste olsun; $S$ içindeki bütün $x, y$ için, $x = y$ durumunda da, $x + y \ne 0$ olsun. $m$ köşeli üç sınıf alın: $V_0, V_1, V_2$. Her sınıfta $S$'nin sayılarını köşelere verin. Farklı sınıflardan her köşe ikilisini bir okla birleştirin. $u \in V_i$ köşesinin sayısı $x$, $w \in V_{i+1}$ köşesinin sayısı $y$ olsun. Ok, $x + y < 0$ ise $u$'dan $w$'ye, $x + y > 0$ ise $w$'den $u$'ya gider. Bir üçlü, ikililerinin en az ikisinde ok varsa ve üçlünün hiçbir köşesi diğer iki köşenin her ikisine birden ok göndermiyorsa bir ayrıttır.

1. $S$ içindeki bütün sayılar negatifse bunun Turán'ın kuruluşu olduğunu gösterin.
2. Bir $K_4^{(3)}$ hiperçizgesinin iki sınıfın her birinde iki köşesi olduğunu ve oklarının yönlü bir 4-döngü oluşturduğunu gösterin. Hiperçizgenin $K_4^{(3)}$ içermediği sonucunu çıkarın.
3. Her köşenin tam olarak $m$ ok gönderdiğini gösterin ve her $S$ seçimi için ayrıt sayısının $\frac{1}{2}(5m^3 - 3m^2)$ olduğu sonucunu çıkarın.
4. $m \ge 3$ olsun ve $S$ içinde $1$ sayısı bir kez, $-2$ sayısı tam olarak $m - 1$ kez bulunsun. Hiperçizgenin Turán'ın kuruluşuna izomorf olmadığını gösterin.
:::

## Konuşalım

1. Ayrıt sayısı $\frac{n^2}{4}$'ten biraz fazla olan bir çizgede neden yalnızca bir üçgen değil, bir sekizyüzlü de bulunduğunu bir arkadaşınıza açıklayın. “Birçok kopya” ve “yoğun üçlü kümesi” sözlerini kullanın.
2. Çizgeler için Turán yoğunlukları $0, \frac{1}{2}, \frac{2}{3}, \dots$ sayılarıdır. Turán yoğunluğu $\frac{2}{9}$'nin biraz üzerinde olan bir hiperçizge bulmak için önce ne denerdiniz? Soruyu zor kılan nedir?
3. 7 köşe üzerindeki bir arama, 1000 köşeli bütün hiperçizgeler hakkında bir önermeyi ispatlar. Bunu hangi adım mümkün kılar ve bu adımda ne kaybedilir?
4. Küçük proje: 3 ayrıtlı, kendi seçtiğiniz bir 3-düzgün hiperçizge alın. $n \le 7$ için $\operatorname{ex}(n, \mathcal{H})$ sayısını programla bulun, @alg:esst-average içindeki zinciri çalıştırın ve sonucu elle bulduğunuz bir kuruluşla karşılaştırın.
