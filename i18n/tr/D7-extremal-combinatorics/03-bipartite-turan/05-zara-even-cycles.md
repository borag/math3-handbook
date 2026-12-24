---
title: Çift döngüler
source: content/D7-extremal-combinatorics/03-bipartite-turan/05-zara-even-cycles.md
source_hash: "1986ce67"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek uzunluklu bir döngüyü zorlamak için $\lfloor n^2/4 \rfloor$ sayısından fazla ayrıt gerekir, çünkü tam iki parçalı bir çizgede tek uzunluklu döngü yoktur. Bir çift döngü $C_{2k}$ için mertebe çok daha küçüktür. Bu kısımdaki sınırın üssü $1 + 1/k$'dir ve $k$ büyüdükçe bu üs 1'e yaklaşır.

Dereceleri büyük olan ve uzunluğu en çok $2k$ olan *hiçbir döngü içermeyen* bir çizgeyi sınırlamak kolaydır. Bir köşeden $k$ adım yürüyebiliriz ve geri dönmeyen bütün yürüyüşler farklı köşelerde biter. Böylece $\delta^k$, yaklaşık olarak ulaştığımız köşelerin sayısıdır; burada $\delta$ en küçük derecedir. Yalnızca $C_{2k}$ yasaklanırsa, daha kısa döngüler yürüyüşleri yeniden bir araya getirebilir. Kısa döngülerden oluşan bir kalabalığı $2k$ uzunluğunda bir döngüye çeviren bir araca ihtiyacımız var.

## Bir döngünün iki parçası arasındaki yollar

$F$, bir *kirişi* olan bir döngü olsun; yani döngü üzerinde komşu olmayan iki köşe arasında bir ayrıt daha bulunsun. Köşelerini iki renkle boyayın. Bir renkte başlayıp öbür renkte biten bir yolun uzunluğu hangi değerleri alabilir? @fig:zara-chord bütün uzunlukların ortaya çıktığı bir örnek gösteriyor.

::: figure fig:zara-chord {fig=d7-zara-chord width=1}
6 köşeli ve bir kirişli bir döngü. Dolu köşeler $A$ parçası, içi boş köşeler $B$ parçasıdır. Beş panel, bir ucu $A$'da ve bir ucu $B$'de olan, uzunlukları 1 ile 5 arasındaki yolları gösteriyor. Renkler döngü üzerinde dönüşümlü olarak değişir, bu yüzden 2 ve 4 uzunluğundaki yolların kirişe ihtiyacı vardır.
:::

::: lemma lem:zara-ab-paths (İki parça arasındaki yollar)
$F$, bir kirişi olan ve $v(F)$ köşeli bir döngü olsun. $V(F) = A \cup B$ olsun; burada $A$ ve $B$ ayrık olsun ve boş olmasın. $F$'nin, sınıfları $A$ ve $B$ olan iki parçalı bir çizge olmadığını varsayalım. O zaman $1 \le \ell \le v(F) - 1$ koşulunu sağlayan her $\ell$ uzunluğu için $F$'de, uzunluğu $\ell$ olan, bir ucu $A$'da ve öbür ucu $B$'de bulunan bir yol vardır.
:::

Bu durumu dışarıda bırakmamız gerekir: iki parçalı bir çizgede çift uzunluklu bir yolun her iki ucu aynı sınıftadır. İspat için bir $\ell$ uzunluğunun eksik olduğunu varsayarız. O zaman döngü üzerindeki yollar, boyamanın periyodik olduğunu gösterir. Kirişten geçen yollar periyodun 2 olduğunu gösterir ve o zaman $F$, sınıfları $A$ ve $B$ olan iki parçalı bir çizgedir.

::: proof
$N = v(F)$ olsun ve döngü, indisler $N$ modülüne göre alınmak üzere $v_0 v_1 \dots v_{N-1}$ olsun. Kiriş $v_0 v_r$ olsun. $2 \le r \le N/2$ varsayabiliriz, çünkü döngüyü öbür yönde dolaşabilir ve kirişin öbür ucundan başlayabiliriz. $v_i$'nin rengi için $\chi(i)$ yazalım; bu renk $A$ ya da $B$'dir. Uzunluğu $\ell$ olan hiçbir yolun uçlarının farklı renklerde olmadığını varsayalım.

*Periyot.* $v_i v_{i+1} \dots v_{i + \ell}$ yolunun uzunluğu $\ell \le N - 1$'dir. Demek ki bütün $i$'ler için $\chi(i + \ell) = \chi(i)$ olur. $m \ge 1$, bütün $i$'ler için $\chi(i + m) = \chi(i)$ koşulunu sağlayan en küçük sayı olsun. Bütün periyotların kümesi toplama ve çıkarma altında kapalıdır ve $\ell$ ile $N$'yi içerir. Demek ki $m$, $\ell$'yi ve $N$'yi böler; öbür bütün periyotları da böler. Her iki renk de bulunduğu için $m \ge 2$'dir. O hâlde $\chi(i)$ hakkında, ardışık $m$ tane $i$ sayısı için doğru olan bir önerme bütün $i$'ler için doğrudur. $m = 2$ olduğunu ve $r$'nin tek olduğunu gösteriyoruz. O zaman renkler döngü üzerinde dönüşümlü olarak değişir ve kirişin uçları farklı renklerdedir. Demek ki $F$, sınıfları $A$ ve $B$ olan iki parçalı bir çizgedir; bu da varsayıma aykırıdır.

*Kirişten geçen dört tip yol.* Kirişi kullanan, uzunluğu $\ell$ olan bir yolun, $0 \le j \le \ell - 1$ koşulunu sağlayan bir $j$ için, kirişten önce $j$ ayrıtı ve kirişten sonra $\ell - 1 - j$ ayrıtı vardır. Yol, kirişin her ucundan iki yönde ayrılabilir. Örneğin $v_{-j} \dots v_{-1} v_0 v_r v_{r+1} \dots v_{r + \ell - 1 - j}$ yolu bu türdendir. İki parçası kesişmiyorsa bu bir yoldur. Uçlar aynı renktedir ve $m$, $\ell$'yi böldüğü için bir indisten $\ell$'yi atabiliriz. Bu şunları verir:

1. $\chi(-j) = \chi(r - 1 - j)$, eğer $\ell \le N - r$ ise;
2. $\chi(j) = \chi(r + 1 + j)$, eğer $\ell \le r$ ise;
3. $\chi(-j) = \chi(r + 1 + j)$, eğer $j \le N - r - 1$ ve $\ell - 1 - j \le r - 1$ ise;
4. $\chi(j) = \chi(r - 1 - j)$, eğer $j \le r - 1$ ve $\ell - 1 - j \le N - r - 1$ ise.

Tip 1 ve tip 2'de her iki parça kirişin aynı tarafındadır. Tip 3 ve tip 4'te parçalar farklı taraflardadır.

*$\ell \le r$ durumu.* $r \le N - r$ olduğundan, tip 1 ve tip 2, sayısı $\ell \ge m$ olan $j = 0, \dots, \ell - 1$ sayıları için geçerlidir. Demek ki $r - 1$ ve $r + 1$ periyottur. Dolayısıyla $m$, $(r + 1) - (r - 1) = 2$ sayısını böler. Demek ki $m = 2$'dir ve $r - 1$ çifttir.

*$\ell > r$ durumu.* Tip 3, $\ell - r \le j \le \min(\ell - 1, N - r - 1)$ koşulunu sağlayan $j$'ler için geçerlidir. Tip 4, $\max(0, \ell - N + r) \le j \le r - 1$ koşulunu sağlayan $j$'ler için geçerlidir. Her aralıkta $\min(r, N - \ell)$ sayı vardır. Bunun en az $m$ olduğunu iddia ediyoruz. $N - \ell$ sayısı pozitiftir ve $m$ ile bölünür, bu yüzden $N - \ell \ge m$ olur. $r < N - \ell$ ise $\ell < N - r$ olur ve tip 1, $j = 0, \dots, \ell - 1$ için geçerlidir. Demek ki $r - 1$, $m$'nin pozitif bir katıdır ve $r > m$ olur. Bu, iddiayı ispatlar. Demek ki tip 3 ve tip 4'ün eşitlikleri bütün $j$ tam sayıları için geçerlidir. Tip 4'te $j$ yerine $-j$ koyarız ve $\chi(-j) = \chi(r - 1 + j)$ elde ederiz. Tip 3 ile birlikte bu, bütün $j$'ler için $\chi(r + 1 + j) = \chi(r - 1 + j)$ verir. Demek ki 2 bir periyottur ve $m = 2$'dir. Tip 4, $j = 0$ için $\chi(0) = \chi(r - 1)$ verir, bu yüzden $r - 1$ çifttir.
:::

Bir program, lemmayı küçük döngülerin bütün boyamaları için kontrol edebilir ve bu bölümün testleri bunu $v(F) = 9$ değerine kadar yapar.

## Teorem

::: theorem thm:zara-bondy-simonovits (Bondy ve Simonovits)
$k \ge 2$ ve $n \ge 1$ olsun. $n$ köşeli olan ve $C_{2k}$ içermeyen her çizgenin ayrıt sayısı $8k \, n^{1 + 1/k}$ sayısından küçüktür.
:::

İspatın planı şudur. Bütün dereceleri büyük olan iki parçalı bir alt çizgeye geçeriz. Bir köşeden başlayarak bir [[breadth-first-search|genişlik öncelikli arama]]nın düzeylerine bakarız. @lem:zara-ab-paths, ardışık iki düzey arasında az ayrıt olduğunu gösterir. O zaman her düzey bir önceki düzeyden çok daha büyük olmak zorundadır ve $k$ adımdan sonra $n$'den fazla köşe olur. Önce, çok ayrıtlı çizgeler hakkında iki olguya ihtiyacımız var.

::: lemma lem:zara-dense (Yoğun alt çizgeler)
1. $a > 0$ bir gerçek sayı olsun. $n \ge 1$ köşeli ve en az $an$ ayrıtlı bir çizgenin, her derecesi $a$'dan büyük olan boş olmayan bir alt çizgesi vardır.
2. $k \ge 2$ olsun. $N \ge 1$ köşeli ve en az $kN$ ayrıtlı iki parçalı bir çizge, bir kirişi olan ve en az $2k$ köşeli bir döngü içerir.
:::

::: proof
1. Derecesi en çok $a$ olan bir köşe bulunduğu sürece onu silin. Her adım bir köşe ve en çok $a$ ayrıt siler, bu yüzden ayrıt sayısı, köşe sayısının en az $a$ katı olarak kalır. Tek bir köşe kaldığında bu $0 \ge a$ verirdi ve bu yanlıştır. Demek ki süreç bundan önce durur ve o zaman bütün dereceler $a$'dan büyüktür.
2. Madde 1 gereğince, her derecesi en az $k + 1$ olan bir alt çizge vardır. $v_0 v_1 \dots v_M$ bu alt çizgede bir en uzun yol olsun. $v_0$'ın bütün komşuları yol üzerindedir, çünkü aksi hâlde daha uzun bir yol vardır. Çizge iki parçalıdır, bu yüzden bu komşular, $i$ indisi tek sayı olan $v_i$ köşeleridir. Bunlardan en az $k + 1$ tane vardır, bu yüzden sonuncusu $i \ge 2k + 1$ olan bir $v_i$'dir. $v_0 v_1 \dots v_i$ döngüsünün en az $2k + 2$ köşesi vardır. $k + 1 \ge 3$ olduğundan $v_0$'ın $1 < h < i$ koşulunu sağlayan başka bir $v_h$ komşusu vardır ve $v_0 v_h$ bir kiriştir.
:::

::: proof (@thm:zara-bondy-simonovits için ispat)
$G$, $n$ köşeli ve en az $8k \, n^{1 + 1/k}$ ayrıtlı bir çizge olsun. $G$'nin $C_{2k}$ içerdiğini gösteriyoruz.

*Hazırlık.* Bir çizgenin, ayrıtlarının en az yarısını içeren iki parçalı bir alt çizgesi vardır: köşeleri birbiri ardına, daha önce yerleştirilmiş komşularından daha azını içeren sınıfa koyun. Demek ki $G$'nin $n$ köşeli ve en az $4k \, n^{1/k} \cdot n$ ayrıtlı iki parçalı bir alt çizgesi vardır. @lem:zara-dense içindeki madde 1 gereğince bu alt çizge, her derecesi $\delta = 4k \, n^{1/k}$ sayısından büyük olan boş olmayan bir $G'$ alt çizgesi içerir. $G'$'nin $C_{2k}$ içermediğini varsayalım. $G'$'nin bir $x$ köşesini seçelim ve $V_i$, $G'$'de $x$'e uzaklığı $i$ olan köşelerin kümesi olsun. $G'$ iki parçalı olduğundan, $V_i$'ye değen her ayrıt $V_{i-1}$'e ya da $V_{i+1}$'e gider.

*İddia: $1 \le i \le k - 1$ ise ve $V_i$ boş değilse, $V_i$ ile $V_{i+1}$ arasındaki ayrıt sayısı $k (\lvert V_i \rvert + \lvert V_{i+1} \rvert)$ sayısından küçüktür.* Böyle olmadığını varsayalım. @lem:zara-dense içindeki madde 2 gereğince $V_i$ ile $V_{i+1}$ arasındaki çizge, bir kirişi olan ve $v(F) \ge 2k$ koşulunu sağlayan bir $F$ döngüsü içerir. $Y = V(F) \cap V_i$ olsun. O zaman $\lvert Y \rvert \ge k \ge 2$ olur. $T$, $x$'ten başlayan bir genişlik öncelikli aramanın ağacı olsun; böylece $j \ge 1$ olan bir $V_j$ düzeyindeki her köşenin ebeveyni $V_{j-1}$'dedir. $y$, $Y$'nin bütün köşeleri $y$'nin soyundan gelecek şekilde, $T$'nin $x$'e uzaklığı en büyük olan köşesi olsun. $\lvert Y \rvert \ge 2$ olduğundan $y$ köşesi, $j < i$ olan bir $V_j$ düzeyindedir. $y$'nin seçimi gereği, $Y$'nin her köşesi $y$'nin bir çocuğudur ya da bir çocuğunun altındadır ve en az iki çocuk ortaya çıkar. $z$ bu çocuklardan biri olsun, $A$, $Y$'nin $z$ olan ya da $z$'nin altında bulunan köşelerinin kümesi olsun ve $B = V(F) \setminus A$ olsun (@fig:zara-levels (a)).

O zaman $A$ ve $B$ boş değildir. $F$ çizgesi bağlantılı ve iki parçalıdır ve yalnız bir sınıf ikilisi vardır: $Y$ ve $V(F) \setminus Y$. $A$, $Y$'nin boş olmayan bir öz alt kümesi olduğundan, $A$ ve $B$ parçaları bu sınıflar değildir. $\ell = 2k - 2(i - j)$ olsun. $1 \le i - j \le i \le k - 1$ eşitsizliklerinden $2 \le \ell \le 2k - 2 \le v(F) - 1$ elde ederiz. @lem:zara-ab-paths gereğince $F$'de, uzunluğu $\ell$ olan, bir ucu $a \in A$ ve bir ucu $b \in B$ olan bir $P$ yolu vardır. $\ell$ sayısı çifttir, bu yüzden her iki uç $F$'nin aynı sınıfındadır. $a \in Y$ olduğundan $b \in Y \setminus A$ olur. $T$'de $a$'dan yukarı $y$'ye giden yol $z$'den geçer, $b$'den yukarı $y$'ye giden yol ise geçmez. Her ikisinin uzunluğu $i - j$'dir ve yalnızca $y$'de kesişirler. $a$ ve $b$ dışındaki bütün köşeleri $V_i$'den önceki düzeylerdedir, bu yüzden $P$ üzerinde değildirler. $P$ ile birlikte uzunluğu $\ell + 2(i - j) = 2k$ olan bir döngü oluştururlar. Bu bir çelişkidir ve iddia ispatlanmıştır.

*Düzeyler büyür.* $0 \le i \le k - 1$ için şunu tümevarımla gösteriyoruz:
$$ \lvert V_{i+1} \rvert > n^{1/k} \, \lvert V_i \rvert . $$ {#eq:zara-growth}
$i = 0$ için bu doğrudur, çünkü $\lvert V_1 \rvert$, $x$'in derecesidir ve bu derece $4k \, n^{1/k}$ sayısından büyüktür. $1 \le i \le k - 1$ olsun ve @eq:zara-growth eşitsizliğinin $i - 1$ için geçerli olduğunu varsayalım. O zaman $\lvert V_{i-1} \rvert \le \lvert V_i \rvert$ olur ve $V_i$ boş değildir. $V_i$'deki ayrıtlar $V_{i-1}$'e ya da $V_{i+1}$'e gider. $V_{i-1}$ ile $V_i$ arasında en çok $k (\lvert V_{i-1} \rvert + \lvert V_i \rvert)$ ayrıt vardır: $i \ge 2$ için bu, iddianın kendisidir; $i = 1$ için ise $\lvert V_1 \rvert$ ayrıt vardır. Demek ki şu geçerlidir:
$$ \delta \, \lvert V_i \rvert \le k \left( \lvert V_{i-1} \rvert + \lvert V_i \rvert \right) + k \left( \lvert V_i \rvert + \lvert V_{i+1} \rvert \right) \le 3k \, \lvert V_i \rvert + k \, \lvert V_{i+1} \rvert , $$
ve $i$'ye uygulanan iddia gereğince ilk eşitsizlik kesindir. $k$ ile böleriz ve $n^{1/k} \ge 1$ olduğundan $\lvert V_{i+1} \rvert > (4 n^{1/k} - 3) \lvert V_i \rvert \ge n^{1/k} \lvert V_i \rvert$ elde ederiz.

*Son.* @eq:zara-growth gereğince $\lvert V_k \rvert > (n^{1/k})^k \lvert V_0 \rvert = n$ olur. Ama $G'$'nin en çok $n$ köşesi vardır. Demek ki $G'$ bir $C_{2k}$ içerir.
:::

@fig:zara-levels (b), kısa döngüleri olmayan bir çizgede düzeylerin büyümesini gösteriyor.

::: figure fig:zara-levels {fig=d7-zara-levels width=1}
(a) $k = 4$, $i = 3$ ve $j = 1$ için iddia. $V_1$, $V_2$, $V_3$, $V_4$ düzeyleri soldan sağa gider. $x$ kökü soldadır. $V_3$ ile $V_4$ arasındaki 4 uzunluğundaki kalın $P$ yolu $a \in A$ köşesini $b \in B$ köşesine bağlar, ağaç da her ikisini $y$'ye 2 uzunluğundaki yollarla bağlar. Birlikte 8 uzunluğunda bir döngüdürler. (b) @sec:zara-wenger kısmındaki çizgede, $k = 3$ ve $p = 5$ için, bir noktadan başlayan düzeylerin büyüklükleri; bu çizgede $C_4$ ve $C_6$ yoktur. 0 ile 6 arasındaki düzeylerin 1, 5, 20, 80, 100, 40, 4 köşesi vardır. Kesikli çizginin değerleri $5 \cdot 4^{i-1}$'dir: $k = 3$ düzeyine kadar, geri dönmeyen her yürüyüş yeni bir köşede biter.
:::

İspat, dereceler için zayıf bir alt sınır kullanır ve sabit iyileştirilebilir. J. Verstraëte aynı lemmayı, ardışık birçok çift uzunlukta döngü bulmak için kullanır [@verstraete2000]. $\operatorname{ex}(n, C_{2k})$ sayısının mertebesinin $k = 4$ için ya da herhangi bir $k \ge 6$ için $n^{1 + 1/k}$ olup olmadığı bilinmiyor. Bir sonraki kısmın gösterdiği gibi, $k = 2, 3, 5$ için mertebe budur.

::: pitfall pit:zara-girth (Yasaklanan bir uzunluk, büyük çevre demek değildir)
Teorem yalnızca bir uzunluğu yasaklar. $C_6$ içermeyen bir çizgenin birçok üçgeni ve birçok 4-döngüsü olabilir. Bir örnek, küçük sınıfın iki köşesi arasına bir ayrıt daha eklenmiş $K_{2, n-2}$'dir. Bu çizgenin $2(n - 2) + 1$ ayrıtı vardır. Şimdi uzunluğu en çok $2k$ olan bütün döngüleri yasaklayın, yani [[girth|çevre]] $2k$'den büyük olsun. O zaman düzeylerin sayımı için lemma gerekmez ve en çok $n^{1 + 1/k} + n$ ayrıt mümkündür (@exr:zara-girth-deletion). Üs, her iki üst sınırda aynıdır.
:::

## Teta çizgeleri

::: definition def:zara-theta (Teta çizgesi)
$k \ge 2$ ve $\ell \ge 2$ olsun. $\theta_{k, \ell}$ **teta çizgesi** (theta graph), iki köşeden ve bunların arasındaki, başka ortak köşesi olmayan, $k$ uzunluğunda $\ell$ yoldan oluşur.
:::

Demek ki $\theta_{k,2} = C_{2k}$ ve $\theta_{2,\ell} = K_{2,\ell}$ olur. $\theta_{k,\ell}$ çizgesinin $2 + \ell (k - 1)$ köşesi ve $k \ell$ ayrıtı vardır. R. J. Faudree ve M. Simonovits, $k$ ve $\ell$'ye bağlı bir $c$ sabitiyle $\operatorname{ex}(n, \theta_{k,\ell}) \le c \, n^{1 + 1/k}$ olduğunu ispatladı [@faudreesimonovits1983]. @exr:zara-theta, $\theta_{3,3}$ için bir ispat verir. Demek ki çok yollu çizgeyi yasaklayabiliriz ve üs aynı kalır. Çok yollu teta çizgeleri için üssün her $k$ için doğru olduğu biliniyor: D. Conlon, her $k \ge 2$ için öyle bir $\ell$ olduğunu ispatladı ki bir $c > 0$ sabitiyle $\operatorname{ex}(n, \theta_{k,\ell}) \ge c \, n^{1 + 1/k}$ olur [@conlon2019]. Her iki olguyu ispatsız veriyoruz.

::: check chk:zara-even-cycles
1. 8 köşeli ve $v_0 v_3$ kirişli bir döngünün köşelerini, 2 uzunluğundaki hiçbir yolun uçları farklı renklerde olmayacak şekilde boyayın. Her iki rengi de içeren böyle kaç boyama vardır?
2. @thm:zara-bondy-simonovits için verilen ispat, $G'$'nin iki parçalı olmasını nerede kullanır?
3. Teorem $\operatorname{ex}(n, C_4)$ için hangi sınırı verir ve bu sınır @thm:tur-kst ile karşılaştırıldığında nasıldır?
:::
