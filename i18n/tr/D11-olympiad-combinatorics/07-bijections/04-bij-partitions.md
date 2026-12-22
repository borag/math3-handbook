---
title: Bölüntüler
source: content/D11-olympiad-combinatorics/07-bijections/04-bij-partitions.md
source_hash: "284b57bd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$ sayısının bir [[integer-partition|tam sayı bölüntüsü]], toplamı $n$ olan $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_r$ pozitif tam sayı listesidir (@def:integer-partition). Ferrers diyagramında her parça için $\lambda_i$ hücrelik bir satır vardır. Satırlar sola yaslanır ve en uzun satır üstte durur (@fig:gf-ferrers). Bölüntüler arasındaki birçok özdeşliğin üreteç fonksiyonlarla kısa ispatları vardır, ama bu ispatlar hangi bölüntünün hangisine karşılık geldiğini söylemez. Diyagramlar üzerindeki bir eşleme bu eksik bilgiyi verir. D1'de bu türden iki dönüşüm var: diyagramı sütunlara göre okuyan [[conjugate-partition|eşlenik bölüntü]] (@thm:conjugate-partition) ve tek sayı olan parçalardan birbirinden farklı parçalara giden Glaisher dönüşümü (@thm:odd-equals-distinct). Bu kısımda ikinci dönüşümü genişletiyoruz, sonra Euler'in beşgen sayı teoremini bir involüsyonla ispatlıyoruz.

## Glaisher teoremi

$k \ge 2$ olsun. Her pozitif $q$ tam sayısı, $j \ge 0$ ve $k$, $p$'yi bölmeyecek biçimde, $q = p \cdot k^j$ olarak tek bir biçimde yazılabilir: sonuç tam sayı olduğu sürece $q$'yu $k$'ye bölün. Her $m \ge 0$ sayısının da $0 \le d_j < k$ basamaklarıyla tek bir $k$ tabanı gösterimi vardır: $m = d_0 + d_1 k + d_2 k^2 + \dots$. Dönüşümü bu iki olgu yürütür.

::: theorem thm:bij-glaisher (Glaisher teoremi)
$k \ge 2$ ve $n \ge 0$ olsun. $n$ sayısının bölüntülerinden hiçbir parçası $k$ ile bölünmeyenlerin sayısı, hiçbir parçası $k$ ya da daha fazla kez geçmeyenlerin sayısına eşittir [@glaisher1883].
:::

::: proof
$\lambda$, hiçbir parçası $k$ ile bölünmeyen bir $n$ bölüntüsü olsun. $p$ parçası $m$ kez geçsin ve $m = d_0 + d_1 k + d_2 k^2 + \dots$ yazalım ($k$ tabanında). $m$ tane $p$ parçasını, her $j$ için $d_j$ tane $p k^j$ parçasıyla değiştirin. Toplam değişmez, çünkü $m p = \sum_j d_j \, p k^j$. Bunu her $p$ parça büyüklüğü için yapın ve sonuca $g(\lambda)$ deyin.

$g(\lambda)$ bölüntüsünün bir $q$ parçası $k \nmid p$ olmak üzere $p k^j$ biçimindedir ve bu biçim tektir. Yani $q$ parçalarının hepsi tek bir $p$ parça büyüklüğünden ve tek bir $j$ üssünden gelir ve $q$ tam $d_j < k$ kez geçer. Böylece $g(\lambda)$ ikinci türden bir bölüntüdür.

Ters dönüşüm için $\mu$, her parçası $k$'den az kez geçen bir $n$ bölüntüsü olsun. Her $q$ parçasını $k \nmid p$ olmak üzere $p k^j$ diye yazın ve $q$'nun $d$ kopyasını $d k^j$ tane $p$ ile değiştirin. Sonuçta $k$ ile bölünen parça kalmaz. $p$ parçası artık $\sum_j d_j k^j$ kez geçer; burada $d_j < k$, $p k^j$ parçasının $\mu$ içinde kaç kez geçtiğidir. $k$ tabanı gösteriminin tekliği gereğince bu sayının basamakları $d_j$'lerdir, yani sonucun $g$ altındaki görüntüsü $\mu$'dür. Aynı biçimde $g(\lambda)$'nın tersi $\lambda$'dır.
:::

::: lean thm:bij-glaisher
:::

$k = 2$ için teorem, D1'deki gibi, bütün parçaları tek sayı olan bölüntüleri parçaları birbirinden farklı olan bölüntülerle eşler. @fig:bij-glaisher dönüşümü 20'nin bir bölüntüsü üzerinde gösteriyor.

::: figure fig:bij-glaisher {fig=d11-bij-glaisher}
$k = 2$ için Glaisher dönüşümü. Solda: 20'nin, bütün parçaları tek sayı olan $5 + 3 + 3 + 3 + 1 + 1 + 1 + 1 + 1 + 1$ bölüntüsü. Sağda: parçaları birbirinden farklı olan görüntüsü $6 + 5 + 4 + 3 + 2$. 3 parçası $3 = 1 + 2$ kez geçer ve 3 ile 6 parçalarını verir. 1 parçası $6 = 2 + 4$ kez geçer ve 2 ile 4 parçalarını verir. Bir satırın içindeki kalın çizgiler birleştirilen parçaları gösterir.
:::

::: example ex:bij-glaisher-three ($k = 3$ durumu)
16'nın, hiçbir parçası 3 ile bölünmeyen $5 + 2 + 2 + 2 + 2 + 1 + 1 + 1$ bölüntüsünü alın. 5 parçası bir kez geçer. 2 parçası $4 = 1 + 1 \cdot 3$ kez geçer, bu yüzden bir 2 parçası ve bir 6 parçası verir. 1 parçası $3 = 0 + 1 \cdot 3$ kez geçer, bu yüzden bir 3 parçası verir. Görüntü $6 + 5 + 3 + 2$'dir; bu, hiçbir parçası üç kez geçmeyen bir 16 bölüntüsüdür. Ters dönüşüm 6'yı iki tane 2'ye, 3'ü üç tane 1'e ayırır ve ilk bölüntüyü geri verir.
:::

## Euler'in beşgen sayı teoremi

$(1 - x)(1 - x^2)(1 - x^3) \cdots$ çarpımını açın. Açılımın her terimi birbirinden farklı sonlu sayıda üs seçer, yani parçaları birbirinden farklı olan bir $\lambda$ bölüntüsü seçer ve $(-1)^{r} x^{n}$ katkısını verir; burada $r$ parça sayısı, $n$ parçaların toplamıdır. Böylece $x^n$'nin katsayısı $e(n) - o(n)$'dir; $e(n)$ ve $o(n)$, $n$ sayısının, parçaları birbirinden farklı olan bölüntülerinden parça sayısı sırasıyla çift ve tek olanları sayar. $n = 7$ için parçaları birbirinden farklı olan bölüntüler $7$, $6 + 1$, $5 + 2$, $4 + 3$ ve $4 + 2 + 1$'dir, yani $e(7) = 3$ ve $o(7) = 2$. Euler bu farkların çoğunun 0 olduğunu buldu. D1 ispatı bir alıştırma olarak bıraktı (@exr:gf-pentagonal). Burada @lem:bij-involution için bir örnek olarak tam hâliyle veriliyor.

$r \ge 1$ parçası olan ve parçaları birbirinden farklı olan bir $\lambda$ bölüntüsü için $b$ tabanı, en küçük parçası, yani diyagramın alt satırı olsun. $s$ eğimi, üstteki $s$ satırın uzunluklarının $\lambda_1, \lambda_1 - 1, \dots, \lambda_1 - s + 1$ olduğu en büyük sayı olsun. Bu satırların son hücreleri bir köşegen oluşturur. Franklin hamlesi şudur [@franklin1881]:

- $b \le s$ ise alt satırı kaldırın ve üstteki $b$ satırın her birine bir hücre ekleyin;
- $b > s$ ise üstteki $s$ satırın her birinin son hücresini kaldırın ve bunları $s$ hücrelik yeni bir alt satır olarak ekleyin.

@fig:bij-franklin hamleyi $8 + 7 + 6 + 3 + 2$ bölüntüsü üzerinde gösteriyor; burada $b = 2 \le 3 = s$.

::: figure fig:bij-franklin {fig=d11-bij-franklin}
Franklin hamlesi. Solda: $8 + 7 + 6 + 3 + 2$ bölüntüsü; $b = 2$ hücrelik taban gölgeli, $s = 3$ hücrelik eğim çerçeveli. Sağda: taban üstteki iki satıra taşınınca $9 + 8 + 6 + 3$ elde edilir; burada $b = 3$ ve $s = 2$. Eğimi iki gölgeli hücredir ve bu bölüntünün hamlesi onları aşağı geri götürür.
:::

Hamle iki durumda yapılamaz; ikisinde de eğim $r$ satırın hepsinden geçer. $s = r$ ve $b = s$ ise alt satır eğimin parçasıdır ve onu kaldırdıktan sonra hücrelerini alacak yalnızca $s - 1$ satır kalır. $s = r$ ve $b = s + 1$ ise eğimi kaldırmak alt satırı $s$ hücreye indirir; bu yeni satırın büyüklüğüdür ve parçalar artık birbirinden farklı olmaz. Bu istisnai bölüntüler, toplamı $s(3s - 1)/2$ olan $(2s - 1) + (2s - 2) + \dots + s$ ve toplamı $s(3s + 1)/2$ olan $2s + (2s - 1) + \dots + (s + 1)$ bölüntüleridir. İkisinin de $s$ parçası vardır. $s(3s \mp 1)/2$ sayıları $1, 2, 5, 7, 12, 15, 22, 26, \dots$ beşgen sayı dizisidir ve hepsi birbirinden farklıdır.

::: theorem thm:bij-pentagonal (Euler'in beşgen sayı teoremi)
$n \ge 1$ olsun. Bir $j \ge 1$ tam sayısı için $n = j(3j - 1)/2$ ya da $n = j(3j + 1)/2$ ise $e(n) - o(n) = (-1)^j$ olur. Diğer bütün $n$ için $e(n) = o(n)$ olur.
:::

::: proof
$X$, $n$ sayısının, parçaları birbirinden farklı olan bölüntülerinin kümesi olsun ve işaret $(-1)^r$ olsun. $\varphi$, istisnai olmayan bölüntülerde Franklin hamlesi, istisnai olanlarda özdeşlik dönüşümü olsun. $\varphi$'nin, sabit noktaları dışında işareti değiştiren bir involüsyon olduğunu kontrol ederiz. O zaman @lem:bij-involution, $e(n) - o(n)$ farkını $n$ sayısının istisnai bölüntülerinin işaretli sayısı olarak verir. En çok bir tane vardır, o da ancak ve ancak $n = j(3j \mp 1)/2$ ise vardır ve $j$ parçası vardır.

Önce $b \le s$ olsun ve $b = s = r$ olmasın. O zaman $b \le r - 1$ olur, yani alt satır gittikten sonra üstteki $b$ satır hâlâ oradadır. Bunlar eğime aittir ve birer hücre daha alınca uzunlukları yine ardışıktır. $b + 1$ numaralı satır $b$ numaralı satırdan en az bir hücre kısaydı, şimdi en az iki hücre kısadır. Yani yeni eğim tam $b$'dir. Yeni taban, $b$'den büyük olan ve küçülmemiş bir parçadır, bu yüzden yeni taban yeni eğimden büyüktür. Parçalar hâlâ farklıdır. Sonuç istisnai olsaydı eğimi $b$, tüm $r - 1$ satırından geçerdi ve tabanı $b + 1$ ya da daha az olurdu. Ama bütün satırlar uzamıştır ve yeni taban en az $(b + 1) + 1$'dir. Yani sonuç istisnai değildir, ikinci durumdadır ve oradaki hamle eklediğimiz $b$ hücreyi kaldırıp alt satırı geri getirir. Parça sayısı bir azalmıştır.

Şimdi $b > s$ olsun ve $s = r$ iken $b = s + 1$ olmasın. Üstteki $s$ satır birer hücre kaybeder ve uzunlukları ardışık kalır. Eğim alt satıra ulaşmıyorsa alt satır $b > s$ hücresini korur. Ulaşıyorsa $b \ge s + 2$ olur ve alt satır $b - 1 > s$ hücresini korur. $s + 1$ numaralı satır, yeni satır değilse, $s$ numaralı satırdan en az iki hücre kısaydı, yani kısa kalır. Böylece parçalar farklıdır, yeni taban $s$'dir ve yeni eğim en az $s$'dir. Sonucun $r + 1 > s$ satırı vardır, bu yüzden tabanı eğimine eşit olan bir istisnai bölüntü değildir. Yani birinci durumdadır ve oradaki hamle $s$ hücrelik yeni satırı üstteki $s$ satıra geri götürür. Parça sayısı bir artmıştır.

Her iki durumda da parça sayısı bir değişir, yani işaret tersine döner ve hamle iki kez uygulanınca bölüntü geri gelir.
:::

$n = 7 = 2 \cdot 7/2$ için $j = 2$ olur ve istisnai bölüntü $4 + 3$'tür. Teorem $e(7) - o(7) = (-1)^2 = 1$ der, saydığımız gibi. Diğer dört bölüntü eşleşir: $7$ ile $6 + 1$, ve $5 + 2$ ile $4 + 2 + 1$. Çarpım üzerindeki gözlemle birlikte teorem, D1'deki şu özdeşliktir:
$$ \prod_{i \ge 1} (1 - x^i) = 1 + \sum_{j \ge 1} (-1)^j \bigl( x^{j(3j-1)/2} + x^{j(3j+1)/2} \bigr) = 1 - x - x^2 + x^5 + x^7 - x^{12} - x^{15} + \dots . $$

::: check chk:bij-partitions
1. @thm:bij-glaisher içindeki dönüşümü $k = 3$ ile $4 + 4 + 4 + 4 + 1 + 1$ bölüntüsüne uygulayın ve görüntüyü kontrol edin.
2. $6 + 4 + 3$ bölüntüsünün tabanını, eğimini ve Franklin hamlesi altındaki görüntüsünü bulun.
3. 12'nin bölüntülerinden, parçaları birbirinden farklı olan hangisi istisnaidir ve işareti nedir?
:::
