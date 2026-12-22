---
title: Alıştırmalar
source: content/D12-algorithms/04-data-structures/exercises.md
source_hash: "ecb1659d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dst-bst-hand {level=1}
$41, 20, 65, 11, 29, 50, 91, 32, 72, 99$ sayılarını bu sırayla boş bir ikili arama ağacına ekleyin. Ağacı çizin ve yüksekliğini yazın. Sonra @alg:dst-bst-delete ile önce 20'yi, ardından 41'i silin ve her silmeden sonra ağacı çizin.
:::

::: exercise exr:dst-rotations {level=1}
$1, 2, 3, 4, 5$ sayılarını bu sırayla düz bir arama ağacına ekleyin. Ağacı, olabildiğince az döndürmeyle yüksekliği 2 olan bir ağaca dönüştürün. Bir döndürmenin ağacın yüksekliğini en çok 1 azalttığını gösterin. Böylece bulduğunuz sayının en küçük sayı olduğunu görürsünüz.
:::

::: exercise exr:dst-hash-hand {level=1}
$12, 44, 13, 88, 23, 94, 11, 39, 20$ sayılarını bu sırayla, $h(k) = k \bmod 11$ olan $m = 11$ gözlü bir tabloya bir kez zincirleme ile, bir kez de doğrusal yoklama ile ekleyin. İki tabloyu da çizin ve doğrusal yoklamada her eklemenin yoklama sayısını sayın.
:::

::: exercise exr:dst-successor {level=2}
Bir arama ağacının her düğümü ebeveynine bir bağ tutsun. Successor($x$) algoritmasını yazın ve bunun bir sonraki daha büyük anahtara sahip düğümü $O(h)$ adımda döndürdüğünü ispatlayın. Sonra minimumdan başlayıp Successor'ı $n - 1$ kez çağıran bir yürüyüşün toplamda yalnızca $O(n)$ adım tuttuğunu gösterin.
:::

::: exercise exr:dst-catalan {level=2}
$1, \dots, n$ anahtarları üzerindeki ikili arama ağaçlarının, $n$ düğümlü ikili ağaçlarla birebir karşılık geldiğini gösterin. @prop:tree-binary-count sonucundan bunların sayısının $C_n = \frac{1}{n+1}\binom{2n}{n}$ olduğunu çıkarın. $n = 3$ için beş ağacı listeleyin ve her birini veren ekleme sıralarının sayısını bulun.
:::

::: exercise exr:dst-d-ary {level=2}
$d$ çocuklu bir en küçük yığında $i$ yerinin çocukları $di + 1, \dots, di + d$ yerleridir.

1. $i$'nin ebeveynini yazın ve yüksekliğin $\log_d((d - 1)n + 1)$ değerinden küçük olduğunu gösterin.
2. DecreaseKey'in $O(\log_d n)$, ExtractMin'in $O(d \log_d n)$ karşılaştırma yaptığını gösterin.
3. $d = \max(2, \lceil m/n \rceil)$ alındığında Dijkstra algoritmasının $O(m \log_d n)$ adımda çalıştığını gösterin. Sabit bir $\varepsilon > 0$ için $m \ge n^{1 + \varepsilon}$ ise bu süre $O(m)$ olur.
:::

::: exercise exr:dst-avl-sorted {level=2}
$1, 2, \dots, 7$ sayılarını bu sırayla boş bir AVL ağacı içine @alg:dst-avl-insert ile ekleyin. Her döndürmeden sonra ağacı çizin. Sonunda hangi ağacı elde ediyorsunuz ve kaç döndürme yapıldı?
:::

::: exercise exr:dst-empty-slots {level=2}
$n$ anahtarı $m$ gözlü bir tabloya ekleyin. Her anahtar, bağımsız olarak, düzgün rastgele bir göze gitsin. Boş göz sayısının beklenen değerinin $m(1 - 1/m)^n$ olduğunu gösterin. Bu değer $m e^{-\alpha}$ değerine yakındır. Tam olarak bir anahtar içeren gözlerin beklenen sayısını bulun. @fig:dst-chaining içinde bu sonuç kaç boş göz öngörüyor?
:::

::: exercise exr:dst-avl-height {level=3}
@thm:dst-avl-height teoremini, @sec:dst-lean içindeki gibi Binet formülünü kullanmadan ispatlayın. $\phi^2 = \phi + 1$ eşitliğini kullanarak $k \ge 0$ için $\phi^k \le F_{k+2}$ olduğunu tümevarımla gösterin ve $n$ düğümlü bir AVL ağacının yüksekliğinin $h \le \log_\phi(n + 1) - 1$ olduğunu çıkarın. Bu sınırı, $n = 10^6$ için teoremdeki sınırla karşılaştırın.
:::

::: exercise exr:dst-red-black-height {level=3}
Bir kırmızı-siyah ağacın her $x$ düğümünün altındaki alt ağacın en az $2^{\mathrm{bh}(x)} - 1$ iç düğüm içerdiğini, $x$'in yüksekliği üzerinden tümevarımla ispatlayın. Bu, @thm:dst-red-black-height teoreminin ispatını tamamlar. Sonra kökte siyah yüksekliği $b$ olan bir kırmızı-siyah ağacın en çok $4^b - 1$ iç düğüm içerdiğini gösterin.
:::

::: exercise exr:dst-ax-mod-p {level=3}
@thm:dst-universal içindeki aileden $b$'yi çıkarın: $a \in \{1, \dots, p - 1\}$ için $h_a(x) = (ax \bmod p) \bmod m$ olsun. Bu ailenin her zaman evrensel olmadığını gösterin: $\Pr[h_a(x) = h_a(y)] > 1/m$ olacak biçimde bir $p$ asalı, bir $m$ büyüklüğü ve $x \ne y$ anahtarları bulun. Sonra her $x \ne y$ için bu olasılığın en çok $2/m$ olduğunu gösterin.
:::

::: exercise exr:dst-longest-chain {level=3}
$n$ anahtarı zincirlemeli, $n$ gözlü bir tabloya ekleyin. Her anahtar, bağımsız olarak, düzgün rastgele bir göze gitsin. Belirli bir gözün en az $k$ anahtar alma olasılığının en çok $1/k!$ olduğunu gösterin. En uzun zincirin uzunluğunun en az $1 - 1/n$ olasılıkla $O(\log n / \log \log n)$ olduğunu ve beklenen uzunluğunun $O(\log n / \log \log n)$ olduğunu çıkarın.
:::

::: exercise exr:dst-treap {level=3}
Bir [treap]{.idx} her anahtara, $[0, 1]$ üzerinde düzgün dağılmış bağımsız bir rastgele öncelik verir. Treap, anahtarlarına göre bir ikili arama ağacı, önceliklerine göre bir yığındır: her düğümün önceliği çocuklarının önceliğinden küçüktür.

1. Öncelikler birbirinden farklıysa tek bir treap olduğunu gösterin. Bu treap, anahtarları öncelik sırasına göre artan biçimde ekleyerek kurulan arama ağacıdır.
2. $1, \dots, n$ arasındaki $i$ anahtarının beklenen derinliğinin $H_i + H_{n-i+1} - 2$ olduğunu çıkarın.
3. Bir treap'e döndürmelerle nasıl ekleme yapılacağını ve şeklin neden rastgele kaldığını gösterin.
:::

::: exercise exr:dst-avl-paper {level=4 source=adelson1962}
Adelson-Velsky ve Landis ağaçlarını 1962'de tanıttı [@adelson1962]. Makalelerini okuyun ve ekleme yöntemlerini @alg:dst-avl-insert ile karşılaştırın. Sonra $T_h$, @fig:dst-avl-fibonacci içindeki gibi, daha yüksek alt ağacı solda olacak biçimde kurulan, yüksekliği $h$ olan en küçük AVL ağacı olsun. En büyük anahtarının silinmesinin $\lfloor h/2 \rfloor$ döndürme yaptığını gösterin. Böylece bir silme $\Theta(\log n)$ döndürme gerektirebilir.
:::

::: exercise exr:dst-carter-wegman {level=4 source=carter1979}
Carter ve Wegman [@carter1979] da $b$ bitlik anahtarları, iki elemanlı cisim üzerinde rastgele bir $\ell \times b$ matrisi $M$ ile $\ell$ bite özetler. $h_M(x) = Mx$ alırlar. Burada $x$, anahtarın bit vektörüdür.

1. Bu ailenin $m = 2^\ell$ için evrensel olduğunu gösterin. ($x \ne y$ için $h_M(x) = h_M(y)$ olayı $M(x - y) = 0$ olayıdır.)
2. $h_M(x)$ değerinin, $M$'nin sütunlarından $x$'in 1 olan bitlerine karşılık gelenlerin dışlayan veya işlemi olduğunu gösterin ve maliyetini @thm:dst-universal içindeki ailenin maliyetiyle karşılaştırın.
3. Makalenin, herhangi bir evrensel aileyle bir işlem dizisinin beklenen maliyetini nasıl sınırladığını okuyun.
:::

::: exercise exr:dst-b-tree {level=4 source=bayer1972}
Bayer ve McCreight [@bayer1972], disklerdeki dizinler için B-ağaçlarını inceledi.

1. $1, 2, \dots, 10$ anahtarlarını bu sırayla $t = 2$ olan boş bir B-ağacına ekleyin. Aşağı inerken dolu düğümleri bölün ve her bölmeden sonra ağacı çizin.
2. $t \ge 2$ ve $n$ anahtarlı bir B-ağacının kökün altında en az $\log_{2t}(n + 1) - 1$ düzeyi olduğunu gösterin.
3. Bir blok 4096 bayt tutuyor ve bir anahtar, işaretçisiyle birlikte 16 bayt yer kaplıyor. $t$ değerini seçin ve $10^{10}$ anahtar arasında yapılan bir aramanın okuduğu blok sayısını sınırlayın.
:::

::: exercise exr:dst-splay {level=4 source=sleator1985}
Bir [splay ağacı]{.idx} [@sleator1985] bulduğu her düğümü çiftler hâlinde yapılan döndürmelerle köke taşır. $s(x)$, $x$'in alt ağacındaki düğüm sayısı olsun, $r(x) = \log_2 s(x)$ alın ve @def:amz-potential içindeki $\Phi = \sum_x r(x)$ potansiyelini kullanın.

1. Bir splay adımının üç durumunu okuyun: zig, zig-zig ve zig-zag. Ebeveyni $y$, büyük ebeveyni $z$ olan $x$ düğümündeki zig-zig adımının amortize maliyetinin en çok $3(r'(x) - r(x))$ olduğunu gösterin. Burada $r'$, adımdan sonraki ranktır. ($\log_2 a + \log_2 b \le 2 \log_2(a + b) - 2$ eşitsizliğini kullanın.)
2. $x$ üzerindeki bir splay işleminin amortize maliyetinin en çok $3(r(\text{kök}) - r(x)) + 1 = O(\log n)$ olduğunu çıkarın.
3. Tek döndürmelerin başarısız olduğu @exr:amz-splay-path ile karşılaştırın.
:::

::: exercise exr:dst-random-depth-compute {level=2 compute=true}
$n = 10, 10^2, \dots, 10^5$ için $1, \dots, n$ sayılarının rastgele permütasyonlarını düz bir arama ağacına ekleyin ve düğümlerin ortalama derinliğini, çok sayıda permütasyon üzerinden ortalama alarak hesaplayın. Sonucu @prop:dst-random-bst-depth içindeki $2(1 + 1/n)H_n - 4$ ile ve $2 \ln n$ ile karşılaştırın. $H_n = \ln n + \gamma + o(1)$ olduğuna göre, $2 \ln n$ ile farkın $2\gamma - 4$ değerine yakınsadığını gösterin.
:::
