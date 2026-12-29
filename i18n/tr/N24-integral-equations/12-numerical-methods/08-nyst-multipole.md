---
title: Hızlı çokkutup yöntemi
source: content/N24-integral-equations/12-numerical-methods/08-nyst-multipole.md
source_hash: "c7478d78"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$N$ düğümlü bir eğri, $N^2$ sayılı bir matris verir. Bir vektörle her çarpım $N^2$ çarpma, bir yok etme yaklaşık $\frac{2N^3}{3}$ işlem gerektirir. $N = 10^5$ için matris 80 gigabayt ister. Ama elemanları tek bir basit fonksiyonun, bir uzaklığın logaritmasının ya da onun bir türevinin, değerleridir. Şimdi çarpımları önceden verilen bir doğrulukla hesaplıyoruz ve matrisi hiç kurmuyoruz. İşlemler yalnızca $N$ ile orantılı büyür.

İş şudur. $z_1, \dots, z_N$, düzlemin karmaşık sayılar olarak yazılmış, yükleri $q_1, \dots, q_N$ olan noktaları olsun. Şu $N$ toplamı istiyoruz:
$$ V_i = \sum_{j \ne i} q_j \log |z_i - z_j| , \qquad 1 \le i \le N . $$ {#eq:nyst-sums}
Gerçek yükler için $V_i$, $\sum_j q_j \log(z_i - z_j)$'nin gerçek kısmıdır. Karmaşık logaritmanın birçok değeri vardır ve bunların farkları $2\pi i$'nin katlarıdır. Her formülde hangisini aldığımızı söylüyoruz. Bu, toplamı $2\pi i$ çarpı bir gerçek sayı kadar değiştirir ve gerçek kısım aynı kalır.

## Uzaktan bir yük bulutu

::: theorem thm:nyst-multipole (Çokkutup açılımı) {lean="none: the library has no fast summation of potentials"}
$q_j \in \mathbb{C}$ yükleri $|z_j| \le R$ olan noktalarda bulunsun, $A = \sum_j |q_j|$ olsun ve şunu koyun:
$$ Q = \sum_j q_j , \qquad a_k = -\frac1k \sum_j q_j z_j^k \quad (k \ge 1) . $$ {#eq:nyst-multipole-coefficients}
$c > 1$ ve $|z| \ge cR$ olsun. $\log z$'nin sabit bir değeri için $\log(z - z_j)$, esas logaritmayla $\log z + \operatorname{Log} \big( 1 - \frac{z_j}{z} \big)$ değeri olsun. O zaman her $p \ge 0$ için
$$ \Big| \sum_j q_j \log(z - z_j) - Q \log z - \sum_{k=1}^p \frac{a_k}{z^k} \Big| \le \frac{A}{(p + 1)(c - 1)} \, c^{-p} . $$ {#eq:nyst-multipole-error}
:::

::: proof
$|w| < 1$ için $\operatorname{Log}(1 - w) = -\sum_{k \ge 1} \frac{w^k}{k}$'dir. Bunu, $|w| \le \frac1c$ olan $w = \frac{z_j}{z}$ için kullanırız. $j$ üzerinden toplam $Q \log z + \sum_{k \ge 1} a_k z^{-k}$'dir. $p$ terimden sonraki kalan en çok şudur:
$$ \sum_{k > p} \frac{A c^{-k}}{k} \le \frac{A}{p + 1} \cdot \frac{c^{-p-1}}{1 - \frac1c} = \frac{A \, c^{-p}}{(p + 1)(c - 1)} . $$
:::

Bu, bir **çokkutup açılımı**dır (multipole expansion). $Q \log z$ terimi, merkezdeki toplam yükün potansiyelidir; $\frac{a_1}{z}$ bir dipolün potansiyelidir ve sonraki terimler bulutun daha ince ayrıntılarına aittir. Her yeni terim sınırı $c$'ye böler ve yüklerin sayısı sınırda bulunmaz. Demek ki $p + 1$ sayı, yarıçapı $cR$ olan diskin dışındaki bütün noktalar için aynı anda bulutun yerini tutar. Katsayılar $Np$ çarpma gerektirir.

::: example ex:nyst-charges (Yüz yük)
Bir rastgele sayı üreteci, birim diskte 100 nokta ve $-1$ ile 1 arasında yükler verir. Burada $A = 48.86$ ve $Q = -2.67$'dir. Tabloda gerçek kısmın, $|z| = 2$ çemberinin 360 noktasındaki en büyük hatası ve @thm:nyst-multipole teoreminin $c = 2$ ile sınırı vardır.

| $p$ | 2 | 5 | 10 | 20 |
| --- | --- | --- | --- | --- |
| en büyük hata | $.19$ | $4.3 \cdot 10^{-3}$ | $1.4 \cdot 10^{-4}$ | $5.1 \cdot 10^{-8}$ |
| sınır | $4.1$ | $.25$ | $4.3 \cdot 10^{-3}$ | $2.2 \cdot 10^{-6}$ |

Hata sınırdan küçüktür, çünkü yüklerin işaretleri farklıdır ve yüklerin azı diskin kenarına yakındır. Hız aynıdır. @fig:nyst-multipole diskin çevresindeki hatayı gösterir.
:::

::: figure fig:nyst-multipole {fig=n24-nyst-multipole width=0.62}
@ex:nyst-charges örneğinin birim diskteki 100 yükü (pozitif yükler için dolu, negatif yükler için içi boş noktalar). Gölge, diskin dışında, $p = 10$ olan çokkutup açılımının hatasını gösterir: en koyu parçanın hatası $10^{-2}$'den büyüktür ve her daha açık basamak bir 100 çarpanı demektir. Kesikli $|z| = 2$ çemberi üzerinde hata en çok $1.4 \cdot 10^{-4}$'tür.
:::

## Üç öteleme

Tek bir bulut yetmez. $z_i$ noktaları aynı zamanda yüklerin yerleridir ve hepsinin uzak olduğu bir merkez yoktur. Yöntem, kendi merkezleri olan birçok küçük bulut kullanır ve yüklere geri dönmeden bir merkezden ötekine geçer.

::: lemma lem:nyst-translations (Üç öteleme) {lean="none: the library has no fast summation of potentials"}
$p \ge 1$ olsun.

1. *Çokkutuptan çokkutba.* $Q, a_1, \dots, a_p$, bir bulutun $z_0$ merkezine göre @eq:nyst-multipole-coefficients katsayıları, yani $z_j^k$ yerine $(z_j - z_0)^k$ konmuş olanlar olsun. Aynı bulutun 0 merkezine göre katsayıları $Q$ ve şunlardır:
$$ b_l = -\frac{Q z_0^l}{l} + \sum_{k=1}^l \binom{l-1}{k-1} a_k z_0^{l-k} , \qquad 1 \le l \le p . $$ {#eq:nyst-shift}
2. *Çokkutuptan yerele.* Bulut, $|z_0| \ge (c + 1)R$ ve $c > 1$ olmak üzere $|z - z_0| \le R$ diskinde bulunsun ve $Q, a_1, \dots, a_p$ madde 1'deki gibi olsun. Şunu koyun:
$$ b_0 = Q \log(-z_0) + \sum_{k=1}^p (-1)^k \frac{a_k}{z_0^k} , \qquad b_l = \frac{1}{z_0^l} \Big( -\frac Ql + \sum_{k=1}^p (-1)^k \binom{l+k-1}{k-1} \frac{a_k}{z_0^k} \Big) \quad (l \ge 1) . $$ {#eq:nyst-to-local}
Burada $\log(-z_0)$ herhangi bir değerdir ve $\log(z - z_j) = \log(-z_0) + \operatorname{Log} \big( 1 - \frac{z - (z_j - z_0)}{z_0} \big)$'dır. O zaman $|z| \le R$ için
$$ \Big| \sum_j q_j \log(z - z_j) - \sum_{l=0}^p b_l z^l \Big| \le \frac{2A}{(p + 1)(c - 1)} \, c^{-p} . $$ {#eq:nyst-local-error}
3. *Yerelden yerele.* Her $z_1$ için $\sum_{l=0}^p b_l z^l = \sum_{l=0}^p b'_l (z - z_1)^l$'dir; burada
$$ b'_l = \sum_{k=l}^p \binom kl b_k z_1^{k-l} . $$ {#eq:nyst-shift-local}
:::

::: proof
$s_j = z_j - z_0$ koyun.

1. Binom teoremi gereğince $-\frac1l \sum_j q_j (z_0 + s_j)^l = -\frac1l Q z_0^l - \sum_{k=1}^l \frac1l \binom lk z_0^{l-k} \sum_j q_j s_j^k$'dir. $\frac1l \binom lk = \frac1k \binom{l-1}{k-1}$ olduğundan bu, @eq:nyst-shift eşitliğidir.

2. $b_l$ sayısı yükler üzerinden bir toplamdır. $|s| \le R$ olmak üzere $z_0 + s$'deki tek bir $q$ yüküne bakar ve sonuçları sonda toplarız. Onun $z_0$ çevresindeki $p$ terimli çokkutup açılımı şudur:
$$ m(z) = q \Big( \log(z - z_0) - \sum_{k=1}^p \frac{s^k}{k \, (z - z_0)^k} \Big) , \qquad \log(z - z_0) = \log(-z_0) + \operatorname{Log} \Big( 1 - \frac{z}{z_0} \Big) . $$
$|z| \le R$ için $|z - z_0| \ge |z_0| - R \ge cR$'dir. Demek ki @thm:nyst-multipole $|q \log(z - z_j) - m(z)| \le \frac{|q| c^{-p}}{(p+1)(c-1)}$ verir. Teoremin logaritması lemmanın logaritmasıdır: iki taraf da $s$'ye göre süreklidir ve $s = 0$ için eşittir.

   $m$ fonksiyonu $|z| < |z_0|$ için holomorftur. $(z - z_0)^{-k} = (-1)^k z_0^{-k} \sum_{l \ge 0} \binom{l+k-1}{k-1} \big( \frac{z}{z_0} \big)^l$'den ve logaritmanın serisinden onun Taylor katsayılarını elde ederiz; bunlar, bütün $l \ge 0$ için, $b_l$'nin $q$'ya ait parçasıdır. Geriye $l > p$ olan terimleri sınırlamak kalır. $l \ge 1$ için $\frac1k \binom{l+k-1}{k-1} = \frac1l \binom{l+k-1}{k}$'yi kullanırız. Demek ki $m$'de $z^l$'nin katsayısının mutlak değeri en çok şudur:
$$ \frac{|q|}{|z_0|^l} \cdot \frac1l \sum_{k=0}^\infty \binom{l+k-1}{k} \Big( \frac{R}{|z_0|} \Big)^k = \frac{|q|}{l \, |z_0|^l} \Big( 1 - \frac{R}{|z_0|} \Big)^{-l} = \frac{|q|}{l \, (|z_0| - R)^l} \le \frac{|q|}{l \, (cR)^l} . $$
   $|z| \le R$ için $l > p$ olan terimler en çok $|q| \sum_{l > p} \frac{c^{-l}}{l} \le \frac{|q| c^{-p}}{(p+1)(c-1)}$'dir. İki hata ve yükler üzerinden toplam @eq:nyst-local-error sınırını verir.

3. Bu, $z^k = (z_1 + (z - z_1))^k$ için binom teoremidir.
:::

Birinci ve üçüncü ötelemenin hiç hatası yoktur. İlk $p$ katsayı biliniyorsa yenileri aynı bulutun kesin katsayılarıdır. Yalnızca ikinci öteleme bir seriyi keser. Bu, hata analizini kısaltır.

## Bir kareler ağacı

Bütün noktaların, kenarı $s_0$ olan bir karede bulunduğunu varsayın. Onu dört eşit kareye, bunların her birini yine dörde böleriz ve $4^L$ kareli bir $L$ düzeyine kadar böyle devam ederiz. $l$ düzeyindeki bir karenin kenarı $s = 2^{-l} s_0$'dır ve kare, merkezinin çevresindeki $R = \frac{s}{\sqrt2}$ yarıçaplı diskin içindedir.

Bir düzeyin iki karesi birbirine değiyorsa ya da eşitse *yakın*dır. Her karenin en çok 9 yakın karesi vardır. Bir $T$ karesinin *uzak liste*sinde, onun düzeyindeki, $T$'ye yakın olmayan ama ebeveyni $T$'nin ebeveynine yakın olan kareler vardır. Ebeveynin yakın karelerinin çocukları en çok 36 karedir ve $T$'nin yakın kareleri bunların arasındadır. Demek ki uzak listede en çok $36 - 9 = 27$ kare vardır. Büyük karenin kenarında daha azı vardır. @fig:nyst-tree bir karenin iki listesini de gösterir.

::: figure fig:nyst-tree {fig=n24-nyst-tree width=0.62}
4\. düzeydeki siyah karenin listeleri. 9 yakın kare, siyah kare ile 8 koyu karedir; uzak listenin 27 karesi açık renklidir. Kalın çizgiler 3. düzeyin kareleridir. Bütün beyaz kareler 2. ve 3. düzeylerde ele alınmıştır.
:::

$T$ ve $S$, bir düzeyin yakın olmayan iki karesi olsun. Merkezlerinin uzaklığı en az $2s = 2\sqrt2 R$'dir. Demek ki @lem:nyst-translations, $c + 1 = 2\sqrt2$ ile, yani şu değerle uygulanabilir:
$$ c = 2\sqrt2 - 1 = 1.828\ldots . $$ {#eq:nyst-ratio}

::: algorithm alg:nyst-multipole (Hızlı çokkutup yöntemi)
Girdi: bir karedeki $z_j$ noktaları, $q_j$ yükleri, terimlerin $p$ sayısı ve son düzey $L \ge 2$. Çıktı: $V_i$ toplamlarının yaklaşımları.

1. Noktaları en küçük $4^L$ kareye dağıtın. Her biri için, yüklerinin karenin merkezi çevresindeki çokkutup açılımını hesaplayın.
2. *Yukarı.* $l = L - 1, \dots, 2$ ve $l$ düzeyindeki her kare için, dört çocuğunun çokkutup açılımlarını, karenin merkezine öteledikten sonra toplayın.
3. *Aşağı.* $l = 2, \dots, L$ ve $l$ düzeyindeki her $T$ karesi için, ebeveyninin $T$'nin merkezine ötelenmiş yerel açılımıyla ($l = 2$ için 0 ile) başlayın. $T$'nin uzak listesindeki bütün karelerin çokkutup açılımlarının yerel açılımlarını ekleyin.
4. En küçük bir $T$ karesindeki her $z_i$ noktası için, $T$'nin yerel açılımının $z_i$'deki değerini alın ve $T$'nin yakın karelerindeki bütün öteki $z_j$ noktaları için $q_j \log(z_i - z_j)$'yi ekleyin. Gerçek kısmı döndürün.

Yöntemin tamamı `examples/N24/multipole` paketindedir. İki listeyi yapan fonksiyon şudur.

```go file=examples/N24/multipole/tree.go region=lists
s, side := square{x, y}, 1<<l
px, py := x/2, y/2
for u := max(0, 2*px-2); u < min(side, 2*px+4); u++ {
    for v := max(0, 2*py-2); v < min(side, 2*py+4); v++ {
        if s.near(square{u, v}) {
            near = append(near, [2]int{u, v})
        } else {
            far = append(far, [2]int{u, v})
        }
    }
}
return near, far
```
:::

::: theorem thm:nyst-cost (Hata ve maliyet) {lean="none: the library has no model for the number of operations"}
$c = 2\sqrt2 - 1$ ve $p \ge 2$ olsun ve yükler, $A = \sum_j |q_j|$ ile, gerçek olsun.

1. Her $L \ge 2$ için @alg:nyst-multipole algoritmasının $V'_i$ sayıları, yuvarlama olmadan, şunu sağlar:
$$ |V'_i - V_i| \le \frac{2A}{(p + 1)(c - 1)} \, c^{-p} \le A c^{-p} \qquad \text{her indis için: } i . $$ {#eq:nyst-fast-error}
2. $N \ge 16p$ olsun ve $L$, $4^L \le \frac Np$ olan en büyük sayı olsun. Noktaların düzgün dağıldığını varsayın: en küçük $4^L$ karenin her birinde en çok $\kappa N 4^{-L}$ nokta vardır. O zaman algoritmadaki toplamların hepsinde birlikte en çok $(90 + 36\kappa) N p$ terim vardır ve işlem sayısı $O(Np)$'dir.

$\varepsilon \in (0, 1)$ ve $p = \max \big( 2, \lceil \frac{\log(1/\varepsilon)}{\log c} \rceil \big)$ olsun. $N < 16p$ ise ya da noktalar madde 2'deki gibi düzgün dağılmışsa bütün @eq:nyst-sums toplamları, en çok $\varepsilon A$ hatayla, $O \big( N (1 + \log \frac1\varepsilon) \big)$ işlemde hesaplanabilir. Sabit yalnızca $\kappa$'ya bağlıdır.
:::

::: proof
*Plan.* Her yükün her noktaya tam olarak bir yolla, ya doğrudan ya da ikinci türden tam olarak bir ötelemeyle etki ettiğini gösteriyoruz. O zaman hatalar toplanarak bütün yükler için tek bir sınır verir. Maliyet için kareleri sayarız.

*Madde 1.* $z_i$ en küçük $T_L$ karesinde, $z_j$ en küçük $S_L$ karesinde bulunsun. $T_l$ ve $S_l$, $l$ düzeyinin onları içeren kareleri olsun. $T_l$ ile $S_l$ yakınsa $T_{l-1}$ ile $S_{l-1}$ de yakındır. $T_1$ ve $S_1$ kareleri yakındır, çünkü 1. düzeyin dört karesi de bir noktada birbirine değer. Demek ki iki durum vardır. $T_L$ ile $S_L$ yakınsa 4. adım $z_j$'nin terimini doğrudan ekler ve $S_l$ hiçbir $T_l$'nin uzak listesinde değildir. Aksi hâlde $T_l$ ile $S_l$'nin yakın olmadığı bir ilk $l \ge 2$ düzeyi vardır. O zaman $S_l$, $T_l$'nin uzak listesindedir. Başka düzeylerde $S_m$, $T_m$'nin uzak listesinde değildir, çünkü ya $T_m$ ile $S_m$ yakındır ya da ebeveynleri yakın değildir.

@lem:nyst-translations lemmasının 1. maddesi gereğince 2. adımın açılımları, her karedeki yüklerin kesin ilk katsayılarıdır. Lemmanın 3. maddesi polinomlar için bir eşitliktir. Demek ki $T_L$'nin yerel açılımının $z_i$'deki değeri, ikinci ötelemenin $T_2, \dots, T_L$ kareleri ve onların uzak listeleri için yaptığı bütün polinomların $z_i$'deki değerlerinin toplamıdır. Lemmanın 2. maddesi gereğince bir $S$ karesi için polinomun hatası en çok $\frac{2 A_S c^{-p}}{(p+1)(c-1)}$'dir; burada $A_S$, $S$'deki $|q_j|$'lerin toplamıdır. Her yük bu $S$ karelerinin en çok birindedir, dolayısıyla $\sum_S A_S \le A$'dır. Lemmanın logaritmalarının öteki değerlerden farkları $2\pi i$'nin katlarıdır ve yükler gerçektir, dolayısıyla gerçek kısım doğrudur. Bu, @eq:nyst-fast-error içindeki birinci sınırdır. İkincisi, $(p + 1)(c - 1) \ge 3 \cdot .828 > 2$ olduğu için geçerlidir.

*Madde 2.* Bütün toplamların terimlerini sayarız. 1. adımın ve 4. adımdaki değerlerin en çok $2N(p + 1)$ terimi vardır. 2'den $L$'ye kadar düzeylerde en çok $\sum_{l \le L} 4^l \le \frac43 4^L$ kare vardır. Her karenin birinci türden en çok bir, üçüncü türden en çok bir ve ikinci türden en çok 27 ötelemesi vardır ve her ötelemenin en çok $(p + 1)^2$ terimi vardır. Bu, en çok $29 \cdot \frac43 \cdot 4^L (p + 1)^2$ terim verir. $4^L \le \frac Np$ ve $p \ge 2$ için $(p + 1)^2 \le \frac94 p^2$ olduğundan bu en çok $87 Np$'dir. $L$'nin seçimi gereğince $4^{-L} < \frac{4p}{N}$'dir, dolayısıyla en küçük bir karede en çok $4\kappa p$ nokta vardır. Doğrudan toplamların en çok $N \cdot 9 \cdot 4\kappa p$ terimi vardır. Üç sayının toplamı en çok $(3 + 87 + 36\kappa)Np$'dir. Binom katsayıları ve listeler, her terim ve her kare için sınırlı sayıda işlem gerektirir.

*Son ifade.* $p$'nin seçimi gereğince $c^{-p} \le \varepsilon$'dur, dolayısıyla madde 1 hatayı verir. $p \le 2 + 2 \log \frac1\varepsilon$ olduğundan madde 2 işlem sayısını verir. $N < 16p$ ise çift döngünün en çok $16Np$ terimi vardır.
:::

Bu, L. Greengard ile V. Rokhlin'in **hızlı çokkutup yöntemi**dir (fast multipole method) [@greengardrokhlin1987]. Rokhlin bu türden açılımları integral denklemleri için daha önce kullanmıştı [@rokhlin1985]. $\log c = .603$ olduğundan, sınıra göre bir ondalık basamak $3.8$ terim gerektirir.

::: example ex:nyst-fast (Çift döngüye karşı hızlı yöntem)
Noktalar birim karede, yükler $(-1, 1)$'de düzgün dağılımlıdır ve $L$ teoremdeki gibi, ama en az 2 olarak seçilmiştir. Hata, bütün $N$ nokta üzerinden en büyük hatanın $A$'ya bölümüdür. @eq:nyst-fast-error sınırı $p = 10$ için $5.3 \cdot 10^{-4}$, $p = 20$ için $6.6 \cdot 10^{-7}$'dir. Süreler test makinemizin tek bir çekirdeğinde saniye cinsindendir ve yalnızca büyümeleri önemlidir.

| $N$ | $p$ | $L$ | doğrudan çiftler | yerele ötelemeler | hata / $A$ | hızlı | çift döngü |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1000 | 10 | 3 | 121 352 | 1272 | $5.8 \cdot 10^{-8}$ | .008 | .049 |
| 4000 | 10 | 4 | 518 778 | 6900 | $4.2 \cdot 10^{-8}$ | .045 | .82 |
| 16 000 | 10 | 5 | 2 151 796 | 31 920 | $3.8 \cdot 10^{-8}$ | .22 | 13.8 |
| 1000 | 20 | 2 | 395 008 | 156 | $8.7 \cdot 10^{-12}$ | .025 | .061 |
| 4000 | 20 | 3 | 1 913 116 | 1272 | $5.0 \cdot 10^{-12}$ | .11 | .99 |
| 16 000 | 20 | 4 | 8 252 388 | 6900 | $3.8 \cdot 10^{-12}$ | .48 | 14.3 |

Dört kat nokta, çift döngü için yaklaşık 16 kat, hızlı yöntem için 4 ile 6 kat arası süre gerektirir (@fig:nyst-cost). 16 000 nokta için çift döngüde 256 milyon çift vardır. Hatalar, bütün yüklerin aynı anda en kötü yerlerde bulunması için yapılmış olan sınırdan çok daha küçüktür.
:::

::: figure fig:nyst-cost {fig=n24-nyst-cost width=0.62}
@ex:nyst-fast örneğinin $p = 20$ ve $N = 1000$, 4000, 16 000 için süreleri, logaritmik bir resimde, ve hızlı yöntemin $N = 64\,000$ ile bir çalıştırması daha. Kesikli doğruların eğimleri 2 ve 1'dir.
:::

## Bir integral denkleminin matrisi

Çift tabaka için, @eq:nyst-double-cauchy gereğince, karmaşık $m_j = \frac{n_j w_j \varphi_j}{2\pi}$ sayılarıyla $\frac{m_j}{z - z_j}$'nin toplamlarına ihtiyacımız vardır. Bu, $\sum_j m_j \log(z - z_j)$'nin türevidir ve hiç dalı yoktur. Demek ki 4. adımda yerel açılımların türevini ve $\frac{m_j}{z_i - z_j}$'nin doğrudan toplamlarını alırsak aynı algoritma karmaşık yükler için çalışır. @lem:nyst-translations lemmasının ispatı, kesilen terimlerin türevini de sınırlar. Yarıçapı $R$ olan en küçük bir karede hata, $A = \sum_j |m_j|$ ile, en çok $\frac{2 A c^{-p}}{(c - 1)R}$'dir (@exr:nyst-fast-ellipse). @alg:layr-dirichlet algoritmasının matrisinin bir `x` vektörüyle çarpımı o zaman şu fonksiyondur.

```go file=examples/N24/multipole/multipole_test.go region=apply
apply := func(x []float64) []float64 {
    m := make([]complex128, N)
    for j := range m {
        m[j] = complex(c.NX[j], c.NY[j]) * complex(x[j]*c.W[j]/(2*math.Pi), 0)
    }
    _, s, _ := Sum(z, m, complex(-2.1, -2.1), 4.2, p, L)
    y := make([]float64, N)
    for i := range y {
        y[i] = real(s[i]) + (c.Kernel(i, i)*c.W[i]-0.5)*x[i]
    }
    return y
}
phi, res := nystrom.GMRES(apply, b, 1e-12, 50)
```

`GMRES` fonksiyonu sistemi yalnızca böyle çarpımlarla çözer. Sonraki kısım, bunlardan neden bu kadar azına ihtiyaç duyduğunu gösterir.

::: pitfall pit:nyst-curve-squares (Bir eğri üzerindeki noktalar)
Bir eğrinin noktaları bir karede düzgün dağılmaz. En küçük karelerin çoğu boştur ve ötekilerde çok nokta vardır. @thm:nyst-cost teoreminin $L$'siyle, elips üzerinde $N = 10\,000$ düğüm ve $p = 30$ olan bir çalıştırma $3.8$ saniye, $L = 8$ ile $.57$ saniye sürdü. Pürüzsüz bir eğride yaklaşık $2^L$ karede nokta vardır, bu yüzden $L$, $2^L$ sayısı $\frac Np$ ile orantılı olacak biçimde seçilir.
:::

Herhangi bir biçimde duran noktalar için yalnızca, sabit bir sayıdan çok noktası olan kareler bölünür. O zaman listelerdeki karelerin boyutları farklıdır ve iki tür liste daha gerekir. J. Carrier, L. Greengard ve V. Rokhlin bu uyarlamalı yöntemi verdi ve işlem sayısı yine $N$ ile orantılıdır [@carrier1988]. Bunu ispatlamıyoruz.

Yöntem çekirdeğin yalnızca bir özelliğine ihtiyaç duyar. Bir diskteki $z$ ve uzaktaki başka bir diskteki $\zeta$ için $\log(z - \zeta)$, küçük bir hata farkıyla, $z$'nin bir fonksiyonu ile $\zeta$'nın bir fonksiyonunun birkaç çarpımının toplamıdır. Doğrusal cebirin sözcükleriyle, matrisin iki uzak kareye ait bloğu, rankı $p + 1$ olan bir matrise yakındır.

::: check chk:nyst-multipole
1. $+1$ ve $-1$ yükleri $\frac12$ ve $-\frac12$'dedir. $Q$, $a_1$, $a_2$ ve $a_3$'ü bulun.
2. Köşedeki bir karenin uzak listesinde, 2. düzeyde ve 3. düzeyde, kaç kare vardır?
3. Algoritma neden 0. ve 1. düzeyleri hiç kullanmaz?
4. Kaç $p$ terimi @eq:nyst-fast-error sınırını $10^{-6} A$'dan küçük yapar?
:::
