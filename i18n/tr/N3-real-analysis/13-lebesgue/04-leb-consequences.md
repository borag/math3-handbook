---
title: Ölçütün sonuçları
source: content/N3-real-analysis/13-lebesgue/04-leb-consequences.md
source_hash: "5e4671b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lebesgue ölçütü, alt ve üst toplamlarla ilgili soruları süreksizlik kümeleriyle ilgili sorulara çevirir. N1'deki pek çok olgu bunun ardından birkaç satırda çıkar. Ölçüt ayrıca küçük olmayan bir kapalı küme verir ve bu kümeyle, integrallenebilir fonksiyonların limiti olan ama integrallenebilir olmayan sınırlı bir fonksiyon elde edilir.

## İntegrallenebilir fonksiyonların cebiri

::: proposition prop:leb-compositions (İntegrallenebilirliği koruyan işlemler)
$f$ ve $g$, $[a, b]$ üzerinde integrallenebilir olsun.

1. $f + g$, $f g$ ve $|f|$ fonksiyonları integrallenebilirdir.
2. $\varphi$, $f([a, b])$ kümesini içeren kapalı ve sınırlı bir aralıkta sürekliyse $\varphi \circ f$ integrallenebilirdir.
3. Bir $c > 0$ ve her $x$ için $|g(x)| \ge c$ ise $1/g$ integrallenebilirdir.
:::

::: proof
$D_f$ ve $D_g$, $f$ ve $g$ fonksiyonlarının süreksizlik kümeleri olsun. @thm:leb-criterion gereğince bunların ölçüsü sıfırdır ve @prop:leb-countable-union gereğince $D_f \cup D_g$ kümesinin de ölçüsü sıfırdır. Listedeki her fonksiyon sınırlıdır ve $D_f \cup D_g$ dışındaki her noktada süreklidir. Örneğin $\varphi$ kompakt bir aralıkta sürekli olduğundan $\varphi \circ f$ sınırlıdır ve $f$'nin sürekli olduğu her yerde $\varphi \circ f$ de süreklidir. Böylece her fonksiyonun süreksizlik kümesi, ölçüsü sıfır olan bir kümenin alt kümesidir. Ölçüsü sıfır olan bir kümenin alt kümesinin ölçüsü sıfırdır ve @thm:leb-criterion sonucu verir.
:::

N1, $f + g$ ve $|f|$ durumlarını toplamlarla, $f g$ durumunu ise ayrı bir eşitsizlikle ispatlamıştı (@exr:ri-product). Ölçütle bütün durumların ispatı aynıdır. İki integrallenebilir fonksiyonun $f \circ g$ bileşkesi, $f$'nin yalnızca bir süreksizlik noktası olsa bile integrallenebilir olmayabilir (@exr:leb-composition-fails). 2. maddedeki $\varphi$'nin sürekliliği integrallenebilirliğe zayıflatılamaz.

## Monoton fonksiyonlar ve Thomae fonksiyonu

Monoton bir fonksiyonun en çok sayılabilir çoklukta süreksizlik noktası vardır (@prop:monotone-discontinuities-countable). Sayılabilir bir kümenin ölçüsü sıfırdır. Böylece @thm:leb-criterion, @thm:monotone-integrable sonucunu yeniden verir.

Thomae fonksiyonu $T$ için, $q \ge 1$ olmak üzere en sade biçimde yazılmış $p/q$ kesrinde $T(p/q) = 1/q$ ve irrasyonel $x$ için $T(x) = 0$ olur. Fonksiyon her irrasyonel noktada sürekli, her rasyonel noktada süreksizdir (@prop:cont-thomae). Rasyonel sayıların ölçüsü sıfırdır, bu yüzden $T$, $[0, 1]$ üzerinde integrallenebilirdir. Bir bölüntünün her parçası bir irrasyonel nokta içerir, bu yüzden her $P$ için $L(T, P) = 0$ olur ve integral $0$'dır.

@fig:leb-thomae, on eşit parça için üst toplamı gösteriyor. $n$ eşit parça için $U(T, P_n)$ üst toplamları, $n = 10$, $100$, $1000$ ve $10\,000$ için $0.4567$, $0.1308$, $0.0374$ ve $0.0111$'dir. Bunlar $0$'a yakınsar, ama yavaş. $n$ on katına çıktığında üst toplam yaklaşık $3.4$ kat azalır, bu da $\sqrt{10} \approx 3.16$ değerine yakındır.

::: figure fig:leb-thomae {fig=n3-leb-thomae width=0.85}
$[0, 1]$ üzerinde, paydası en çok $20$ olan kesirlerde çizilmiş Thomae fonksiyonu ve on eşit parça için üst toplam. Her parçada supremum, parçadaki kesirlerin en küçük paydası $q$ olmak üzere $1/q$'dur. Üst toplam $0.4567$, alt toplam $0$'dır.
:::

## Şişman bir Cantor kümesi

Cantor kümesinin ölçüsü sıfırdır (@ex:leb-cantor-null), çünkü çıkarılan aralıkların toplam uzunluğu $1$'dir. Daha az çıkarırsak kalan küme yine kapalıdır ve hiçbir aralık içermez, ama küçük değildir.

$S_0 = [0, 1]$ olsun. $S_{k-1}$, eşit uzunlukta $2^{k-1}$ ayrık kapalı aralığın birleşimiyse, bunların her birinden uzunluğu $4^{-k}$ olan açık orta aralığı çıkarın. Sonuç olan $S_k$, eşit uzunlukta $2^k$ ayrık kapalı aralığın birleşimidir. $k$. aşamada çıkarılan toplam uzunluk $2^{k-1} 4^{-k} = 2^{-k-1}$ olduğundan şu eşitlik geçerlidir:
$$ |S_k| = 1 - \sum_{j=1}^{k} 2^{-j-1} = \frac12 + 2^{-k-1} , $$ {#eq:leb-fat-length}
burada $|S_k|$, $S_k$ kümesinin aralıklarının toplam uzunluğudur. Bu durumda $S_k$'nin her aralığının uzunluğu $(\frac12 + 2^{-k-1}) 2^{-k}$ olur ve bu uzunluk $4^{-k-1}$'den büyüktür, bu yüzden bir sonraki aşama yapılabilir. $S = \bigcap_k S_k$ kümesi bir **şişman Cantor kümesi**dir (fat Cantor set).

::: proposition prop:leb-fat-cantor (Şişman Cantor kümesi)
$S$ şişman Cantor kümesi kapalıdır, pozitif uzunlukta hiçbir aralık içermez ve ölçüsü sıfır değildir. Gösterge fonksiyonu $\mathbf 1_S$, $S$'nin her noktasında süreksiz, $[0, 1] \setminus S$'nin her noktasında süreklidir. Dolayısıyla $\mathbf 1_S$ Riemann integrallenebilir değildir.
:::

::: proof
Her $S_k$ kapalıdır, bu yüzden $S$ kapalıdır. $S_k$'nin her aralığının uzunluğu en çok $2^{-k}$'dir ve $S$ içindeki bir aralık her $k$ için $S_k$'nin bir aralığının içinde kalır. Bu yüzden uzunluğu $0$'dır.

Açık $I_1, I_2, \dots$ aralıklarının $S$'yi örttüğünü ve toplam uzunluklarının $\frac12$'den az olduğunu varsayın. Çıkarılan açık aralıkların toplam uzunluğu $\frac12$'dir ve bunlar $I_j$ aralıklarıyla birlikte $[0, 1]$'i örten sayılabilir bir açık aralık ailesi oluşturur. Bu ailenin toplam uzunluğu $1$'den azdır ve bu, @thm:leb-interval-not-null ile çelişir. Demek ki $S$'nin ölçüsü sıfır değildir.

$x \in S$ olsun. $x$ çevresindeki hiçbir aralık $S$ içinde kalmaz, bu yüzden $\mathbf 1_S = 0$ olan noktalar içerir ve $\omega_{\mathbf 1_S}(x) = 1$ olur. $S$'nin $[0, 1]$ içindeki tümleyeni $[0, 1]$ içinde açıktır ve orada $\mathbf 1_S = 0$ olur, bu yüzden $\mathbf 1_S$ orada süreklidir. Süreksizlik kümesi $S$'dir ve @thm:leb-criterion, $\mathbf 1_S$'nin integrallenebilir olmadığını gösterir.
:::

@fig:leb-fat-cantor ilk aşamaları ve $\mathbf 1_S$ fonksiyonunun kötü hücrelerini gösteriyor. $\mathbf 1_{S_k}$ fonksiyonları basamak fonksiyonlarıdır, bu yüzden integrallenebilirdir ve integralleri $\frac12 + 2^{-k-1}$'dir. Her noktada $\mathbf 1_S$'ye azalarak yakınsarlar. Limit integrallenebilir değildir. Demek ki hepsi $1$ ile sınırlı, integrallenebilir fonksiyonlardan oluşan azalan bir dizinin noktasal limiti integrallenebilir olmayabilir. @alg:leb-bad-intervals diliyle, `oscillation` programı $\varepsilon = \frac12$ için $n = 1024$ iken $\beta_n = 0.5605$, $n = 65\,536$ iken $\beta_n = 0.5078$ verir. Kötü uzunluk $0$'a değil, $|S| = \frac12$ değerine yakınsar.

::: figure fig:leb-fat-cantor {fig=n3-leb-fat-cantor width=0.85}
(a) Şişman Cantor kümesinin $S_0, \dots, S_4$ aşamaları. $k$. aşamada $2^{k-1}$ aralığın her birinden uzunluğu $4^{-k}$ olan orta aralık çıkarılır ve toplam uzunluk $\frac12$'ye yakınsar. (b) $\varepsilon = \frac12$ için, $n = 2^4, \dots, 2^{16}$ hücrede $\mathbf 1_S$ fonksiyonunun kötü hücrelerinin toplam uzunluğu $\beta_n$. Bu uzunluk $\frac12$'ye yakınsar, bu yüzden $\mathbf 1_S$ integrallenebilir değildir.
:::

$\mathbf 1_S$ fonksiyonunun üst integrali $\frac12$'dir, çünkü $\mathbf 1_{S_k} \ge \mathbf 1_S$ ve her $P$ bölüntüsü için $U(\mathbf 1_S, P) \ge \frac12$ olur. İkinci eşitsizlik için, $P$'nin $S$ ile kesişen parçaları $S$'yi örter ve yukarıdaki ispattaki akıl yürütme bunlara uygulanır. Alt integral $0$'dır, çünkü bir bölüntünün her parçası çıkarılmış bir aralıkla kesişir. $\mathbf 1_S$ fonksiyonuna, $\mathbf 1_{S_k}$ integrallerinin limiti olan $\frac12$ integralini vermesi gereken bir integral teorisi, Riemann toplamlarından fazlasına ihtiyaç duyar.

::: remark rem:leb-volterra (Volterra fonksiyonu)
Şişman bir Cantor kümesi, integrallenebilir olmayan bir türev de verir. Volterra, $[0, 1]$ üzerinde her noktada türevlenebilir, türevi $V'$ sınırlı olan ve $V'$ fonksiyonu şişman bir Cantor kümesinin her noktasında süreksiz olan bir $V$ fonksiyonu kurdu. @thm:leb-criterion gereğince $V'$ Riemann integrallenebilir değildir. Bu yüzden analizin temel teoremi, $\int_a^b V' = V(b) - V(a)$ biçiminde, $V$ için Riemann integraliyle ifade bile edilemez. @exr:leb-volterra kurulumun bir taslağını verir.
:::

::: check chk:leb-consequences
1. $T$ Thomae fonksiyonu olmak üzere $\sqrt{T}$ fonksiyonu $[0, 1]$ üzerinde integrallenebilir mi? İntegrali kaçtır?
2. Ölçüsü sıfır olan bir kümenin alt kümesi neden ölçüsü sıfır olan bir kümedir?
3. Şişman Cantor kümesinin tümleyeninin gösterge fonksiyonu $[0, 1]$ üzerinde integrallenebilir mi?
:::
