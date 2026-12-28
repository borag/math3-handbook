---
title: Alıştırmalar
source: content/C7-combinatorial-optimization/11-semidefinite/exercises.md
source_hash: "0a837575"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:sdpr-two-vertices {level=1}
Bir çizgenin iki köşesi ve ağırlığı gerçek bir $w$ sayısı olan bir ayrıtı var. @eq:sdpr-cut-program programını yalnızca $s = v_1 \cdot v_2$ sayısıyla yazın ve $w > 0$ ile $w < 0$ için çözün. İki durumda da değer bir kesimin ağırlığı mıdır?
:::

::: exercise exr:sdpr-bipartite {level=1}
$G$, bütün ayrıtlarında $w > 0$ ağırlıkları olan bağlantılı ve iki parçalı bir çizge olsun. Programın değerini ve bütün optimal çözümlerini bulun.
:::

::: exercise exr:sdpr-right-angle {level=1}
1. Rastgele bir doğru, düzlemde aralarındaki açı 90 derece olan iki vektörü ayırıyor. Bunun olasılığı nedir?
2. $\mathbb{R}^3$'te üç vektör birbirine ortogonaldir. Rastgele bir düzlemin ayırdığı çiftlerin beklenen sayısı nedir?
3. Üçünün de aynı tarafta olmasının olasılığı nedir?
:::

::: exercise exr:sdpr-three-by-three {level=1}
Bu iki matristen hangileri birim vektörlerin iç çarpım tablosudur? Cevap evet ise olabildiğince az boyutta vektörler verin.
$$ \begin{bmatrix} 1 & 0 & 0.8 \\ 0 & 1 & 0.6 \\ 0.8 & 0.6 & 1 \end{bmatrix} , \qquad \begin{bmatrix} 1 & 0.9 & 0.9 \\ 0.9 & 1 & 0.1 \\ 0.9 & 0.1 & 1 \end{bmatrix} $$
:::

::: exercise exr:sdpr-complete {level=2}
$n \ge 2$ olsun ve $K_n$ tam çizgesinin bütün ağırlıkları 1 olsun. $\operatorname{sdp}(K_n) = \frac{n^2}{4}$ olduğunu gösterin ve en büyük kesimle karşılaştırın. $v_1 + \dots + v_n$'nin uzunluğunun karesiyle başlayın.
:::

::: exercise exr:sdpr-directed {level=2}
Bir yönlü çizgenin yaylarının $w \ge 0$ ağırlıkları var. $U$'dan $V \setminus U$'ya giden yaylarının toplam ağırlığı en büyük olan bir $U$ köşe kümesi arıyoruz.

1. “$U$'da” için bir $v_0$ vektörü kullanın ve bir vektör programı yazın. $i$'den $j$'ye giden bir yay ne sayar?
2. Üç köşeli yönlü döngü için optimumu ve programın değerini bulun.
3. $i$'den $j$'ye giden bir yay için $v_0 \cdot v_i = \frac12$ ve $v_0 \cdot v_j = v_i \cdot v_j = -\frac12$ olsun. Böyle vektörlerin var olduğunu gösterin. Programın saydığını, rastgele düzlemin $i$'yi $U$'ya koyup $j$'yi koymama olasılığıyla karşılaştırın. Bu, bu problem için @thm:sdpr-max-2sat teoreminin ispatı hakkında ne söyler?
:::

::: exercise exr:sdpr-triangles {level=2}
$x_{ij} = v_i \cdot v_j$ olsun. @eq:sdpr-cut-program programına, birbirinden farklı bütün $i, j, k$ köşe üçlüleri için $x_{ij} + x_{jk} + x_{ik} \ge -1$ ve $x_{ij} - x_{jk} - x_{ik} \ge -1$ *üçgen eşitsizliklerini* ekleyin.

1. İşaretlerin bunları sağladığını, yani programın hâlâ bir gevşetme olduğunu gösterin.
2. Beş köşeli döngü için değerin artık 4 olduğunu gösterin.
3. 144 derecelik açıları olan vektör çözümü bunları sağlar mı?
:::

::: exercise exr:sdpr-half {level=2}
$w \ge 0$ olsun, $W$ toplam ağırlık olsun ve $n \ge 2$ olsun.

1. Birbirine ortogonal $n$ birim vektörü rastgele bir düzlemle yuvarlayın. En az bir kesimin ağırlığının en az $\frac12 W$ olduğu sonucunu çıkarın.
2. $\operatorname{opt} \ge \bigl( \frac12 + \frac{1}{\pi (n-1)} \bigr) W$ olduğunu göstermek için iç çarpımları $-\frac{1}{n-1}$ olan $n$ birim vektör kullanın. Böyle vektörler neden vardır?
:::

::: exercise exr:sdpr-corners {level=2}
$K$, @fig:sdpr-elliptope içindeki cisim olsun. Köşeleri onun [[extreme-point|uç noktalarıdır]] (@def:cvxs-extreme-point). Şunları gösterin:

1. bölmelerin dört matrisi köşedir;
2. $K$'de, rankı 2 olan ve köşegen dışında hiçbir elemanı 1 ya da $-1$ olmayan bir matris köşedir;
3. başka köşe yoktur.
:::

::: exercise exr:sdpr-near-bipartite {level=2}
Toplam ağırlık $W > 0$ olmak üzere $w \ge 0$ olsun ve küçük bir $x \ge 0$ için $\operatorname{sdp}(G, w) = (1 - x) W$ olduğunu varsayın.

1. Rastgele düzlemin, açısı $\theta$ olan bir ayrıtı en çok $\sqrt{q}$ olasılıkla birlikte bıraktığını gösterin; burada $q = \frac12 (1 + \cos\theta)$, programın bu ayrıtta kaybettiğidir.
2. Kesimin beklenen ağırlığının en az $(1 - \sqrt x) W$ olduğunu gösterin.
3. Köşe sayısı tek olan uzun döngüler için programın kaybı ile en büyük kesimin kaybını karşılaştırın. Karekök gerekli midir?
:::

::: exercise exr:sdpr-dimension {level=2}
1. Bir çizgenin $\mathbb{R}^1$'de üç renkle bir vektör boyamasının ancak ve ancak çizge iki parçalıysa bulunduğunu gösterin.
2. $\mathbb{R}^2$'de bir vektör boyamasının ancak ve ancak çizgenin üç renkle bir boyaması varsa bulunduğunu gösterin.
3. Üçgen, Petersen çizgesi ve Grötzsch çizgesi için en küçük boyutu bulun.
:::

::: exercise exr:sdpr-exactly-two {level=2}
Bir formülün bütün tümcelerinin tam olarak iki literali var ve $w \ge 0$ ağırlıklarının toplamı $W$.

1. Hilesiz bir para hangi beklenen ağırlığı verir? Her zaman bu ağırlığa ulaşan, para kullanmayan bir algoritma betimleyin.
2. Hiçbir doğruluk değerinin daha iyisini yapmadığı bir formül verin.
:::

::: exercise exr:sdpr-derandomize {level=3 source=mahajanramesh1999}
Rastgele düzlemin yerine bir hesap koyuyoruz. $W > 0$ olmak üzere $w \ge 0$ olsun, $v_1, \dots, v_n \in \mathbb{R}^r$, @eq:sdpr-cut-program programının bir optimal çözümü olsun ve $0 < \delta < 1$ sabit olsun. Gerçek sayılarla işlemleri sayın. $k = \lceil 18 / \delta^2 \rceil$ olsun ve $p$, $p \ge kr$ olan ve tek sayı olan en küçük asal sayı olsun.

1. $a, b, c, d \in \{0, \dots, p-1\}$ için $p$ modunda $h(x) = a + bx + cx^2 + dx^3$ ve $\kappa = \sqrt{12 / (p^2 - 1)}$ olmak üzere $\sigma(x) = \kappa \, \bigl( h(x) - \frac{p-1}{2} \bigr)$ koyun. $a, b, c, d$ rastgeleyse, dört farklı $x \in \{0, \dots, p-1\}$ için $\sigma(x)$'lerin bağımsız olduğunu ve $\mathbb{E}[\sigma] = 0$, $\mathbb{E}[\sigma^2] = 1$, $\mathbb{E}[\sigma^4] \le 3$ olduğunu gösterin.
2. Farklı $x$'ler için $kr$ tane $\sigma(x)$ değerini $k \times r$ boyutlu bir $S$ matrisine yazın ve $u_i = \frac{1}{\sqrt k} S v_i \in \mathbb{R}^k$ olsun. $\mathbb{E} \bigl[ (u_i \cdot u_j - v_i \cdot v_j)^2 \bigr] \le \frac2k$ olduğunu, $i = j$ için de, gösterin.
3. $\hat u_i$, $u_i$ yönündeki birim vektör, $u_i = 0$ ise herhangi bir birim vektör olsun. $a, b, c, d$'nin en az bir seçimi için $\hat u_i$ vektörlerinin değerinin en az $(1 - \delta) \operatorname{sdp}(G, w)$ olduğunu gösterin.
4. $\mathbb{R}^k$'de 0'dan geçen ve $\hat u_i$ vektörlerinin hiçbirini içermeyen düzlemlerin bu vektörleri en çok $2n^{k-1}$ biçimde böldüğünü gösterin. Sonra, sabit $k$ için bütün bu biçimlerin polinom zamanda bulunabildiğini gösterin.
5. Şu sonucu çıkarın: sabit $\delta$ için, rastgelelik kullanmayan polinom zamanlı bir algoritma $v_1, \dots, v_n$'den, ağırlığı en az $(1 - \delta) \, \alpha_{\mathrm{GW}} \operatorname{sdp}(G, w)$ olan bir kesim bulur.
:::

::: exercise exr:sdpr-clusters {level=3 source=charikarguruswamiwirth2005}
Bir koleksiyondaki herhangi iki $i$ ve $j$ fotoğrafı için “aynı kişi” için bir $p_{ij} \ge 0$, “farklı kişiler” için bir $m_{ij} \ge 0$ sayısı var. Fotoğrafları istediğimiz sayıda gruba ayırıyoruz. $i$ ile $j$ aynı gruptaysa $p_{ij}$, değilse $m_{ij}$ kazanıyoruz.

1. Şu programın bir gevşetme olduğunu gösterin: $v_i \cdot v_j \ge 0$ olan birim vektörler için $\sum_{i < j} \bigl( p_{ij} \, v_i \cdot v_j + m_{ij} (1 - v_i \cdot v_j) \bigr)$ toplamını maksimize edin.
2. En çok dört grup oluşturan bağımsız iki rastgele düzlemle yuvarlayın. $i$ ile $j$ hangi olasılıkla aynı gruptadır?
3. Beklenen kazancın, programın değerinin en az $\frac34$ katı olduğunu gösterin. $s = \theta / \pi$ ile $[0, \frac12]$ üzerinde iki eşitsizliğe ihtiyacınız vardır; biri dışbükey, biri içbükey bir fonksiyon için.
:::

::: exercise exr:sdpr-clebsch {level=3}
Derecesi 5 olan Clebsch çizgesinin köşeleri, dört bitlik 16 kelimedir. İki kelime tam olarak bir yerde ya da dört yerin hepsinde farklıysa birleştirilir.

1. Bir $a$ kelimesi için $z_a$, $x$ kelimesindeki elemanı $(-1)^{a_1 x_1 + \dots + a_4 x_4}$ olan vektör olsun. 16 $z_a$ vektörünün Laplace matrisinin özvektörleri olduğunu gösterin ve bütün özdeğerleri bulun.
2. Programın değerini ve en büyük kesimi bulun.
3. @prop:sdpr-eigenvalue-bound önermesinin ispatındaki $X = \frac nk P$ çözümünün iç çarpımı her ayrıt için $-\frac35$'tir. Rastgele bir düzlem onun için ne verir? İkinci maddeyle karşılaştırın.
:::

::: exercise exr:sdpr-two-over-pi {level=4 source=alonnaor2006}
@thm:sdpr-nesterov teoreminin $\frac2\pi$ oranının, rastgele hiperdüzlemle yuvarlama için olanaklı en iyi oran olduğunu gösteriyoruz. $d \ge 2$ ve $N = 2^d$ olsun. $v_1, \dots, v_N$, $\mathbb{R}^d$'de elemanları $\pm \frac{1}{\sqrt d}$ olan $N$ vektör olsun ve $A$, $a_{ij} = \frac{1}{N^2} \, v_i \cdot v_j$ olan $N \times N$ matris olsun.

1. $A \succeq 0$ ve $\sum_i v_i v_i^{\mathsf T} = \frac Nd I$ olduğunu gösterin.
2. $u_1, \dots, u_N$ birim vektörleri için $M = \frac1N \sum_i u_i v_i^{\mathsf T}$ koyun. $\sum_{i,j} a_{ij} \, u_i \cdot u_j = \sum_{k,l} M_{kl}^2$ olduğunu gösterin. Sonra bu sayıyı $\frac1N \sum_i u_i \cdot M v_i$ olarak yazın ve en çok $\frac1d$ olduğunu gösterin. $u_i = v_i$'nin bir optimal çözüm olduğu sonucunu çıkarın.
3. Sabit bir $i$ ve rastgele bir $j$ için $T = v_i \cdot v_j$ olsun. $\mathbb{E}[T^2] = \frac1d$ ve $\mathbb{E}[T^4] \le \frac{3}{d^2}$ olduğunu gösterin.
4. $-1 \le t \le 1$ için $t \arcsin t \le t^2 + (\frac\pi2 - 1) t^4$ olduğunu gösterin.
5. $v_1, \dots, v_N$'nin rastgele hiperdüzlemle yuvarlanmasının en çok $\frac2\pi \bigl( 1 + \frac2d \bigr) \frac1d$ olan bir beklenen değer verdiğini gösterin. Bundan oran için ne çıkar?
6. Değeri $\frac1d$ olan işaretler bulun. Bunlar program hakkında ve yuvarlama hakkında ne söyler?
:::

::: exercise exr:sdpr-cubic {level=2 compute=true}
Derecesi 3 olan 10, 20 ve 50 köşeli rastgele çizgeler üretin; her büyüklük için on çizge alın. Programı satır adımlarıyla çözün, bir sertifika hesaplayın ve 100 rastgele düzlemle kesin. En iyi kesimin sınıra oranı ne kadardır? Tek tek düzlemler üzerinden ortalamayı $\alpha_{\mathrm{GW}}$ ile karşılaştırın.
:::

::: exercise exr:sdpr-lean-gram {level=2 lean=true}
$v_1, \dots, v_n$, $\mathbb{R}^d$ Öklid uzayında vektörler olsun. Elemanları $v_i \cdot v_j$ olan matrisin pozitif yarı tanımlı olduğunu, kuadratik formunun bir uzunluğun karesi olmasından yola çıkarak Lean'de ispatlayın. Sonra bu ifadeyi Mathlib'de bulun.
:::

## Konuşalım

- *Öğretin.* 144 derecelik açılarla beş ok çizin ve bir arkadaşınız merkezden herhangi bir yönde bir cetvel geçirsin. Cetvel neden her zaman dört komşu çifti ayırır?
- Bir şirket, kesiminin optimumun $\%97$'si olduğunu söylüyor. Hangi iki sayıyı isterdiniz ve onları nasıl kontrol edebilirsiniz?
- Rastgele düzlem çizgeyi bilmez. Çizge hakkındaki bilgi nerededir?
- Proje: On arkadaşınıza, kimin kiminle aynı masada oturmaması gerektiğini, 1'den 5'e kadar ağırlıklarla sorun. Bu bölümün programıyla iyi bir bölme ve bir sınır bulun.
