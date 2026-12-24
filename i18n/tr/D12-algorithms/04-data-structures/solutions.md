---
title: Çözümler
source: content/D12-algorithms/04-data-structures/solutions.md
source_hash: "efa12027"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dst-adt
1. İkili yığın: $n$ ekleme ve $n$ ExtractMin çağrısı $O(n \log n)$ adıma mal olur. Bütün eklemeler önce geldiği için sıralı bir dizi de işe yarar: $O(n \log n)$ adımda tek bir sıralama yapılır, sonra her minimum $O(1)$ adımda bulunur.
2. Ekleme, ikiliyi sonuncudan sonraki yere yazar. Silme önce anahtarı bulmak zorundadır ve bu, en çok $n$ gözü tarar. Sonra son ikiliyi boşluğa $O(1)$ adımda taşır.
3. $\{(3, c), (5, b)\}$, sonra aynı küme, çünkü 4 anahtarı yoktur, sonra da $\{(3, c), (4, d), (5, b)\}$.
:::

::: answer chk:dst-priority-queues
1. 6 anahtarı 4. yerdedir. Ebeveyni 1. yerdeki 5, büyük ebeveyni 0. yerdeki 2'dir. İkisi de 1'den büyüktür, bu yüzden ikisi de aşağı iner. Dizi 2 karşılaştırmadan sonra $1, 2, 3, 9, 5, 4, 8$ olur.
2. $100 = 1100100_2$ olduğundan 3 ağaç vardır: $B_6$, $B_5$ ve $B_2$. Bunlar $64 + 32 + 4$ anahtar içerir.
3. En çok $n = 1000$ ExtractMin çağrısı ve Insert ile DecreaseKey çağrıları birlikte en çok $2m = 10\,000$ olur. Bunların en çok 1000'i Insert çağrısıdır.
:::

::: answer chk:dst-bst
1. Kök 8'in çocukları 3 ve 10'dur. 3'ün çocukları 1 ve 6, 6'nın çocukları 4 ve 7, 10'un sağ çocuğu 14, 14'ün sol çocuğu 13'tür. Yükseklik 3'tür. 7 düğümünün sağ çocuğu yoktur ve sol alt ağacı 7'yi içeren en alçak atası 8'dir. Bu yüzden ardıl 8'dir.
2. 3 düğümünün iki çocuğu vardır. Ardılı, 6'nın altındaki alt ağacın en soldaki düğümü olan 4'tür. 4 anahtarı 3'ün yerine geçer ve 6 sol çocuğunu kaybeder.
3. $2, 1, 3$ ve $2, 3, 1$ sıraları. Ağacın yüksekliği ancak ve ancak 2 kök ise 1'dir.
:::

::: answer chk:dst-avl
1. Her düğümde iki alt ağacın yükseklikleri en çok 1 farklıdır. Ama 9, 8'in sol çocuğudur ve 8'den büyüktür. Bu yüzden ağaç bir arama ağacı değildir, dolayısıyla AVL ağacı da değildir.
2. $N(6) = F_9 - 1 = 33$.
3. 1 eklendikten sonra 3 düğümünün sol alt ağacının yüksekliği 1, sağ alt ağacı boştur. Sol çocuğu 2 solda daha yüksektir. Bu yüzden 3'te yapılan bir sağa döndürme, çocukları 1 ve 3 olan 2 kökünü verir.
:::

::: answer chk:dst-red-black
1. Hayır. Kök siyahtır. Kökten kendi nil yaprağına giden yol 1 siyah düğüm görür. En alçak düğümün nil yapraklarına inen yol, diğer iki iç düğümü ve bir nil yaprağı görür. Bu yüzden iki iç düğüm de kırmızı olmalıdır, ama bunlar yan yanadır ve bu, 2. kurala aykırıdır.
2. Yedi. @thm:dst-red-black-height ispatındaki lemma gereğince en az $2^3 - 1 = 7$ iç düğüm vardır ve bütün düğümleri siyah olan, yüksekliği 2 olan mükemmel bir ağacın 7 düğümü vardır.
3. En az $2t^h - 1 = 17$ anahtar. En çok $(2t)^{h+1} - 1 = 215$, yani $1 + 6 + 36$ düğümün her biri 5 anahtar tuttuğunda.
:::

::: answer chk:dst-chaining
1. $3 \cdot 50 + 5 = 155$, $155 \bmod 101 = 54$ ve $54 \bmod 8 = 6$. Yani 50, 6. göze gider. Bu gözün zincirinde 11 vardır ve arama 1 anahtarı karşılaştırır.
2. İki yerde: $p$, $a(x - y)$'yi bölmez, bu yüzden $r \ne s$ olur. Ayrıca $x - y$'nin $p$ modülünde bir tersi vardır, bu yüzden $(a, b) \mapsto (r, s)$ dönüşümü tersine çevrilebilir.
3. $\alpha = 3$. Bulunmayan bir anahtar için en çok 3 anahtar, bulunan bir anahtar için anahtarın kendisi dahil en çok 4 anahtar.
:::

::: answer chk:dst-open-addressing
1. 5, 5. göze 1 yoklamayla gider. 16'nın özeti 5'tir ve 2 yoklamayla 6'ya gider. 27'nin özeti 5'tir ve 3 yoklamayla 7'ye gider. 6'nın özeti 6'dır ve 3 yoklamayla 8'e gider.
2. 27'nin araması 5. gözü yoklar, 6. gözdeki işaretin yanından geçer ve 27'yi 7. gözde bulur. 6. göz boş olsaydı arama orada dururdu ve 27'nin bulunmadığını bildirirdi.
3. $1/(1 - \alpha) \le 4$ eşitsizliği $\alpha \le 3/4$ verir.
:::

## Alıştırmalar

::: solution exr:dst-bst-hand
Ağacın kökü 41'dir ve çocukları 20 ile 65'tir. 20'nin çocukları 11 ve 29'dur, 29'un sağ çocuğu 32'dir. 65'in çocukları 50 ve 91'dir, 91'in çocukları 72 ve 99'dur. Yükseklik 3'tür. 20'yi silmek ardılı 29'u alır ve 29'un sağ çocuğu 32'dir: sonuçta 29'un çocukları 11 ve 32 olur. 41'i silmek ardılı 50'yi alır, o bir yapraktır. Sonra kök 50 olur, sol alt ağaç $29(11, 32)$, sağ çocuk 65'tir ve 65'in yalnızca sağ çocuğu 91 vardır. Yükseklik 3 kalır.
:::

::: solution exr:dst-rotations
Ağaç, her anahtarı bir öncekinin sağ çocuğu olan, yüksekliği 4 olan $1, 2, 3, 4, 5$ yoludur. 1'de yapılan bir sola döndürme, kökü 2, kökün çocukları 1 ile $3, 4, 5$ yolu olan ve yüksekliği 3 olan bir ağaç verir. 3'te yapılan bir sola döndürme, kökü 2, kökün çocukları 1 ile $4(3, 5)$ olan ve yüksekliği 2 olan bir ağaç verir. $y$'de yapılan bir döndürme, $A$'nın düğümlerini bir düzey yükseltir, $C$'nin düğümlerini bir düzey alçaltır ve diğer bütün derinlikleri değiştirmez. Bu yüzden en büyük derinlik en çok 1 düşer ve iki döndürme gerekir.
:::

::: solution exr:dst-hash-hand
Zincirlemede 0. gözde $44, 88, 11$, 1. gözde $12, 23$, 2. gözde 13, 6. gözde $94, 39$ ve 9. gözde 20 vardır. Diğer gözler boştur. Doğrusal yoklamada anahtarlar, ekleme sırasına göre $1, 0, 2, 3, 4, 6, 5, 7, 9$ gözlerine gider ve sırasıyla $1, 1, 1, 4, 4, 1, 6, 2, 1$ yoklama yapılır. Tablo $44, 12, 13, 88, 23, 11, 94, 39, -, 20, -$ olur. 11 anahtarı 6 yoklama yapar, çünkü 0. gözden 4. göze uzanan küme onun yolu üzerindedir.
:::

::: solution exr:dst-successor
$x$'in sağ çocuğu varsa, sağ alt ağacın en soldaki düğümünü döndürün. Yoksa, geçerli düğüm bir sağ çocuk olduğu sürece $x$'ten yukarı çıkın ve onun ebeveynini döndürün, kökte ise “yok” döndürün. İlk durumda sonuç, $x$'in alt ağacında $x$'ten büyük en küçük anahtardır. $x$'ten büyük bütün diğer anahtarlar, $x$'in alt ağacından büyüktür. İkinci durumda döndürülen düğüme $y$ deyin. O zaman $x$, $y$'nin sol alt ağacındaki en büyük anahtardır ve aralarında hiçbir anahtar yoktur. Her durum tek bir yol boyunca yürür ve $O(h)$ adım sürer. Bütün ağacı dolaşırken her ayrıt en çok iki kez geçilir, bir kez aşağı, bir kez yukarı. Bu yüzden $n - 1$ çağrı toplamda $O(n)$ adıma mal olur.
:::

::: solution exr:dst-catalan
Bir arama ağacından anahtarları çıkarırsanız bir ikili ağaç elde edersiniz. Tersine, $n$ düğümlü bir ikili ağaca sıralı gezinti sırasıyla $1, \dots, n$ anahtarlarını verirsiniz ve @prop:dst-inorder gereğince onu arama ağacı yapmanın tek yolu budur. Böylece iki kümenin eleman sayısı aynıdır: $C_n$. $n = 3$ için $C_3 = 5$ ağaç vardır. Kökü 2 olan ağaç $2, 1, 3$ ve $2, 3, 1$ sıralarından gelir. Dört yolun her biri bir sıradan gelir: $1, 2, 3$, sonra $1, 3, 2$, sonra $3, 1, 2$ ve $3, 2, 1$. Altı sıranın hepsi hesaba katılmıştır.
:::

::: solution exr:dst-d-ary
1. $i \ge 1$ düğümünün ebeveyni $\lfloor (i - 1)/d \rfloor$'dir. Yüksekliği $h$ olan bir yığının $0, \dots, h - 1$ düzeyleri doludur ve bunlar $(d^h - 1)/(d - 1) < n$ öğe tutar. Bu yüzden $d^h < (d - 1)n + 1$.
2. DecreaseKey, yukarı çıkarken her düzeyde bir karşılaştırma yapar. ExtractMin, her düzeyde $d$ çocuğun en küçüğünü $d - 1$ karşılaştırmayla bulur ve inen anahtarla bir karşılaştırma daha yapar.
3. $n$ ExtractMin çağrısı ve $O(m)$ DecreaseKey çağrısıyla maliyet $O(nd \log_d n + m \log_d n)$ olur ve $nd = O(m + n)$'dir. $m \ge n^{1+\varepsilon}$ ise $d \ge n^\varepsilon$ ve $\log_d n \le 1/\varepsilon$ olur.
:::

::: solution exr:dst-avl-sorted
1, 2, 3 anahtarları, 1'de, kökü 2 yapan bir sola döndürme verir. 5 anahtarı 3 düğümünü 2 birim sağa yatırır ve 3'te yapılan bir sola döndürme $2(1, 4(3, 5))$ verir. 6 anahtarı kökü 2 birim sağa yatırır ve 2'de yapılan bir sola döndürme $4(2(1, 3), 5(-, 6))$ verir. 7 anahtarı 5'te bir sola döndürme verir. Sonuç, yüksekliği 2 olan mükemmel $4(2(1, 3), 6(5, 7))$ ağacıdır ve 4 tek döndürmeden sonra elde edilir.
:::

::: solution exr:dst-empty-slots
Belirli bir göz $(1 - 1/m)^n$ olasılığıyla boş kalır, çünkü her anahtar onu $1 - 1/m$ olasılığıyla ıskalar. Doğrusallıkla boş göz sayısının ortalaması $m(1 - 1/m)^n$'dir ve $(1 - 1/m)^n \approx e^{-n/m} = e^{-\alpha}$. Belirli bir gözün tam olarak bir anahtar alma olasılığı $n \cdot \frac1m (1 - \frac1m)^{n-1}$'dir. Bu yüzden böyle gözlerin sayısının ortalaması $n(1 - 1/m)^{n-1} \approx n e^{-\alpha}$'dır. $m = 8$ ve $n = 10$ için $8 \cdot (7/8)^{10} \approx 2.1$ boş göz beklenir. @fig:dst-chaining içindeki tabloda bir tane vardır.
:::

::: solution exr:dst-avl-height
$k = 0$ ve $k = 1$ için $\phi^0 = 1 = F_2$ ve $\phi < 2 = F_3$. İddia $k$ ve $k + 1$ için doğruysa $\phi^{k+2} = \phi^{k+1} + \phi^k \le F_{k+3} + F_{k+2} = F_{k+4}$ olur. Böylece $n + 1 \ge N(h) + 1 = F_{h+3} \ge \phi^{h+1}$ ve $h \le \log_\phi(n + 1) - 1$. $n = 10^6$ için bu $h \le 27.71$ verir, teorem ise $h < 27.39$ verir. İkisi de $h \le 27$ der.
:::

::: solution exr:dst-red-black-height
Bir nil yaprak $x$ için $\mathrm{bh}(x) = 0$ ve $0 = 2^0 - 1$ iç düğüm vardır. Bir iç düğüm $x$ için, her $c$ çocuğunda $c$ kırmızıysa $\mathrm{bh}(c) = \mathrm{bh}(x)$, siyahsa $\mathrm{bh}(x) - 1$ olur. Çocuklar $x$'ten alçaktır, bu yüzden tümevarımla $x$'in alt ağacında en az $1 + 2(2^{\mathrm{bh}(x) - 1} - 1) = 2^{\mathrm{bh}(x)} - 1$ iç düğüm vardır. Üst sınır için kökten bir nil yaprağa giden bir yol alın. Bu yolda kökün altında, nil yaprak dahil, $b$ siyah düğüm vardır ve üzerindeki her kırmızı düğümü bir siyah düğüm izler. Yani kökün altında en çok $2b$ düğümü vardır ve yükseklik en çok $2b - 1$'dir. Yüksekliği $2b - 1$ olan bir ikili ağacın en çok $2^{2b} - 1$ düğümü vardır (@prop:tree-binary-height).
:::

::: solution exr:dst-ax-mod-p
$p = 5$, $m = 3$, $x = 1$ ve $y = 4$ alın. $a = 1$ için değerler $1 \bmod 3 = 1$ ve $4 \bmod 3 = 1$'dir. $a = 4$ için $4 \bmod 3 = 1$ ve $(16 \bmod 5) \bmod 3 = 1$ olur. $a = 2$ ve $a = 3$ için farklıdırlar. Yani olasılık $2/4 = 1/2 > 1/3$'tür. Genel olarak $r = ax \bmod p$, $s = ay \bmod p$ ve $d = a(x - y) \bmod p$ olsun. $a$, $1, \dots, p - 1$ değerlerini alırken $d$ de aynı değerleri alır. Şimdi $r - s$, $d$ ya da $d - p$'dir, bu yüzden bir çakışma için $d \equiv 0$ ya da $d \equiv p \pmod m$ olmalıdır. Bunların her biri en çok $(p - 1)/m$ tane $d$ değeri için geçerlidir, bu yüzden olasılık en çok $2/m$'dir.
:::

::: solution exr:dst-longest-chain
Bir göz en az $k$ anahtar alırsa, bu ancak anahtarlardan bazı $k$ tanesinin hepsi oraya düşerse olur. Olasılık en çok $\binom nk n^{-k} \le 1/k!$'dir. Birleşim sınırıyla, gözlerden en az birinin $k$ anahtar alma olasılığı en çok $n/k!$'dir. $k! \ge n^2$ olan en küçük $k$'yı seçin. $\ln k! \ge k \ln(k/e)$ olduğundan bu $k$, $O(\log n / \log \log n)$'dir. O zaman en uzun zincir en az $1 - 1/n$ olasılıkla $k$'dan küçüktür. Hiçbir zaman $n$'yi aşmaz, bu yüzden ortalaması en çok $k + n \cdot (1/n) = k + 1$'dir.
:::

::: solution exr:dst-treap
1. En küçük öncelikli anahtar kök olmalıdır, çünkü her diğer düğümün daha küçük bir atası vardır. Köke göre daha küçük anahtarlar yine bir treap olan sol alt ağacı oluşturur ve aynısı sağ tarafta da geçerlidir. Tümevarımla tek bir treap vardır. Öncelik sırasına göre kurulan arama ağacının kökü aynıdır ve tümevarımla alt ağaçları da aynıdır.
2. Önceliklerin sırası düzgün rastgele bir sıradır. Bu yüzden @prop:dst-random-bst-depth ispatı uygulanır. $j \ne i$ anahtarı, $1/(|i - j| + 1)$ olasılıkla $i$'nin atasıdır ve toplam, $j < i$ için $H_i - 1$, $j > i$ için $H_{n-i+1} - 1$'dir.
3. Anahtarı yeni bir rastgele önceliğe sahip bir yaprak olarak ekleyin ve önceliği ebeveyninin önceliğinden küçük olduğu sürece onu yukarı doğru döndürün. @prop:dst-rotation gereğince anahtarların sırası korunur ve sonunda yığın sırası geçerli olur. 1. madde gereğince sonuç, anahtarların ve önceliklerin tek treap'idir, bu yüzden biçimi rastgele bir arama ağacının biçimidir. Seidel ve Aragon, bir eklemenin beklenen değerde 2'den az döndürme yaptığını gösterir [@seidel1996].
:::

::: solution exr:dst-avl-paper
Makale ekler ve sonra dengesi bozulan en alçak düğümü, @alg:dst-avl-insert içindeki gibi iki döndürme türünden biriyle onarır. Silme için $T_h$'nin sağ omurgası $T_{h-2}, T_{h-4}, \dots$ köklerinden geçer. En büyük anahtarı silmek, bu omurganın alttaki ağacını 1 alçaltır. Omurgadaki ebeveyninin sol alt ağacı o zaman 2 daha yüksektir ve döndürülür, döndürülen alt ağaç öncekinden 1 alçaktır. Bu, omurganın her düğümünde tekrarlanır, yani $\lfloor h/2 \rfloor$ döndürme olur. $T_2, \dots, T_7$ ağaçlarının bir program kontrolü sırasıyla 1, 1, 2, 2, 3 ve 3 döndürme verir ve bu ağaçların hiçbir başka anahtarı daha fazlasını gerektirmez. $n = F_{h+3} - 1$ olduğundan $h = \Theta(\log n)$.
:::

::: solution exr:dst-carter-wegman
1. İki elemanlı cisim üzerinde $z = x - y \ne 0$ olsun ve $z_j = 1$ olsun. O zaman $Mz = 0$, $M$'nin $j$. sütununun, $z$'nin 1 olan bitlerindeki diğer sütunların toplamı olduğunu söyler. Diğer sütunların her seçimi için, $j$ sütununun $2^\ell$ değerinden tam olarak biri bunu sağlar. Yani olasılık $2^{-\ell} = 1/m$'dir.
2. $Mx$, $x_j = 1$ olan $M_j$ sütunlarının toplamıdır ve iki elemanlı cisim üzerindeki bir toplam, dışlayan veya işlemidir. Maliyet, $\ell$ bitlik kelimeler üzerinde en çok $b$ dışlayan veya işlemidir. Çarpma ve asal modülünde indirgeme yoktur.
3. Onların sınırı, fonksiyon çekilmeden önce sabitlenmiş her işlem dizisi için geçerlidir, @thm:dst-chaining içindeki gibi.
:::

::: solution exr:dst-b-tree
1. 4'ün eklenmesi $[1, 2, 3]$ kökünü, $[2]$ kökü ile $[1]$ ve $[3, 4]$ yapraklarına böler. 6 ve 8'in eklenmesi dolu $[3, 4, 5]$ ve $[5, 6, 7]$ yapraklarını böler ve $[1], [3], [5], [7, 8]$ yapraklı $[2, 4, 6]$ kökünü verir. 10'un eklenmesi önce dolu kökü, çocukları $[2]$ ve $[6]$ olan $[4]$'e böler, sonra dolu $[7, 8, 9]$ yaprağını böler. Son ağacın kökü $[4]$'tür, çocukları $[2]$ ve $[6, 8]$'dir, yaprakları $[1], [3]$ ve $[5], [7], [9, 10]$'dur.
2. Bir düğüm en çok $2t - 1$ anahtar tutar ve en çok $2t$ çocuğu vardır. Bu yüzden yüksekliği $h$ olan bir ağaç en çok $(2t)^{h+1} - 1$ anahtar tutar.
3. Bir blok 256 girdi tutar, bu yüzden $2t - 1 \le 255$ ve $t = 128$. O zaman $h \le \log_{128}((10^{10} + 1)/2) < 4.61$, yani $h \le 4$ ve bir arama en çok 5 blok okur.
:::

::: solution exr:dst-splay
1. Bir zig-zig adımı 2 döndürme yapar ve yalnızca $x$, $y$ ve $z$'nin rankları değişir, $r'(x) = r(z)$. Bu yüzden amortize maliyet, $r'(y) \le r'(x)$ ve $r(y) \ge r(x)$ olduğundan $2 + r'(y) + r'(z) - r(x) - r(y) \le 2 + r'(x) + r'(z) - 2r(x)$'tir. $x$'in eski alt ağacı ve $z$'nin yeni alt ağacı, $x$'in yeni alt ağacının ayrık parçalarıdır. Bu yüzden $s(x) + s'(z) \le s'(x)$ ve ipucu $r(x) + r'(z) \le 2r'(x) - 2$ verir. Bununla maliyet en çok $3(r'(x) - r(x))$ olur.
2. Zig-zag adımının sınırı aynıdır ve son tek döndürmenin maliyeti en çok $1 + 3(r'(x) - r(x))$'tir. Toplam, $3(r(\text{kök}) - r(x)) + 1 \le 3 \log_2 n + 1$ olarak sadeleşir.
3. @exr:amz-splay-path içinde köke kadar yapılan tek döndürmeler, $n$ arama için $(n - 1)(n + 2)/2$ döndürmeye mal olur, bu yüzden amortize maliyetleri $\Theta(n)$'dir. Aynı yolun bir splay işlemi, üzerindeki düğümlerin derinliklerini yaklaşık yarıya indirir.
:::

::: solution exr:dst-random-depth-compute
Rastgele permütasyonlarla yapılan bir Python çalıştırması derinliğin şu ortalamalarını verdi:

| $n$ | permütasyon | ortalama derinlik | $2(1 + 1/n)H_n - 4$ | $2 \ln n$ |
| --- | --- | --- | --- | --- |
| 10 | 1000 | 2.427 | 2.444 | 4.605 |
| 100 | 1000 | 6.450 | 6.479 | 9.210 |
| 1000 | 200 | 10.986 | 10.986 | 13.816 |
| 10000 | 100 | 15.481 | 15.577 | 18.421 |
| 100000 | 20 | 20.134 | 20.181 | 23.026 |

Ortalamalar, çalıştırmaların gürültüsü içinde formülle uyuşur ve büyük $n$ için $2 \ln n$ ile fark yaklaşık $-2.85$'tir. Gerçekten de $2(1 + 1/n)H_n - 4 - 2 \ln n = 2(H_n - \ln n) - 4 + 2H_n/n \to 2\gamma - 4 = -2.8456\ldots$.
:::
