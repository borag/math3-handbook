---
title: Kutudaki bölüntüler
source: content/D2-combinatorics/04-q-analogues/03-qan-partitions-in-box.md
source_hash: "c50b4dfd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1 Bölüm 3, $W(n, k)$ kümesinin kelimelerini kafes yolları olarak çizdi ve D1 Bölüm 7 de bölüntüleri Ferrers diyagramları olarak çizdi. Bu kısım iki resmi bir araya getirir. Bir kelimenin inversiyonları bir Ferrers diyagramının hücreleri olur ve bir Gauss binom katsayısı bir dikdörtgene sığan bölüntüleri sayar.

## Kelimeler, yollar ve diyagramlar

Bir $u \in W(n, k)$ kelimesini soldan sağa okuyun ve $(0, 0)$ noktasından bir [kafes yolu]{.idx} çizin: 1 sağa doğru bir E adımı, 0 ise yukarı doğru bir N adımıdır. Yol $(k, n - k)$ noktasında biter. Yol, köşeleri $(0, 0)$ ve $(k, n - k)$ olan dikdörtgenin içinde kalır. Bu dikdörtgenin birim hücrelerden oluşan $n - k$ satırı ve $k$ sütunu vardır. Bu dikdörtgene kutu deriz.

Yol kutuyu iki parçaya böler. Yolun üstündeki hücrelere bakın. $j$-inci E adımının sütununda yolun üstündeki hücreler, o adımın yüksekliğinin üstündeki hücrelerdir ve yükseklik, o 1'den önceki sıfırların sayısıdır. Bu yüzden sütunda, o 1'den sonra gelen her 0 için yolun üstünde bir hücre vardır ve yolun üstündeki hücrelerin sayısı, bir 1'in bir 0'dan önce geldiği ikililerin sayısıdır:
$$ \#\{\text{şu kelimenin yolunun üstündeki hücreler: } u\} = \operatorname{inv}(u) . $$ {#eq:qan-area}
@fig:qan-box-paths içindeki resim 9 inversiyonlu $u = 010011010$ kelimesini ve yolunun üstündeki 9 hücreyi gösterir.

::: figure fig:qan-box-paths {fig=d2-qan-box-paths width=1.0}
(a) $u = 010011010$ kelimesi, 5 satırlı ve 4 sütunlu bir kutuda bir yol olarak. Yolun üstündeki 9 hücre renklidir. Bu hücrelerin satırlarında yukarıdan aşağı $4, 3, 1, 1$ hücre vardır. (b) Köşeye giden yollar, renkli gösterilen son adımlarına göre ayrılmış. Son adım E ise geriye bir sütun eksik bir kutuda bir yol kalır. Son adım N ise üst satırın tamamı yolun üstünde kalır ve bu, @eq:qan-pascal-1 içindeki $q^k$ çarpanını verir.
:::

Yolun üstündeki hücreleri üstten başlayarak satır satır okuyun. Kutunun daha yüksekteki bir satırı yolun daha büyük bir kısmının üstünde kalır, bu yüzden yolun üstündeki hücre satırları aşağıdan yukarıya doğru uzar. Her satır kutunun sol kenarından başlar. Böylece hücreler, sol üst köşede, en uzun satırı üstte olan bir $\lambda$ bölüntüsünün Ferrers diyagramını oluşturur. Bölüntünün her satır için bir tane olmak üzere en çok $n - k$ parçası vardır ve her parça en çok kutunun genişliği olan $k$'dir. En çok $a$ parçası varsa ve her parçası en çok $b$ ise $\lambda$ bölüntüsü $a \times b$ kutusuna [sığar]{.idx} deriz.

Tersine, $(n - k) \times k$ kutusuna sığan bir $\lambda$ bölüntüsünün, diyagramının sağ alt kenarı boyunca $(0, 0)$ noktasından $(k, n - k)$ noktasına giden tek bir yolu vardır. Yani kelimeler, yollar ve kutudaki bölüntüler aynı ailenin üç görünümüdür.

::: theorem thm:qan-partitions-in-box (Kutudaki bölüntüler) {lean="none: needs the bijection of partitions in a box with words; long"}
$a, b \ge 0$ tam sayıları için şu eşitlik geçerlidir:
$$ \sum_{\lambda \text{ şu kutuya sığar: } a \times b} q^{|\lambda|} = \binom{a + b}{a}_q , $$ {#eq:qan-box}
burada $|\lambda|$, $\lambda$ bölüntüsünün parçalarının toplamıdır. Yani $\binom{a + b}{a}_q$ içinde $q^m$'nin katsayısı, $m$ sayısının en çok $a$ parçalı ve her parçası en çok $b$ olan bölüntülerinin sayısıdır.
:::

::: proof
$n = a + b$ ve $k = b$ alın. Bir kelimeden yolunun üstündeki bölüntüye giden dönüşüm, $W(n, k)$ kümesinden $a \times b$ kutusuna sığan bölüntülere bir eşlemedir ve @eq:qan-area gereğince $\operatorname{inv}(u)$ değerini $|\lambda|$ değerine götürür. Dolayısıyla @eq:qan-box eşitliğinin sol tarafı @eq:qan-words eşitliğinin sol tarafına eşittir ve bu da $\binom{a + b}{b}_q = \binom{a + b}{a}_q$ eder.
:::

Kutunun simetrileri, @prop:qan-symmetry içindeki simetrileri yeniden verir. @def:conjugate-partition içindeki eşlenik alma, diyagramı köşegenine göre yansıtır ve $a \times b$ kutusunu $b \times a$ kutusuna götürür. Diyagramın kutudaki tümleyeni, yarım dönüşle çevrildiğinde, kutudaki başka bir bölüntünün diyagramıdır ve bu diyagramın $ab - |\lambda|$ hücresi vardır.

## Son adım ve kutunun boyutu

@thm:qan-pascal teoreminin ispatı kelimeleri son harflerine göre ayırdı. Kutuda son harf, @fig:qan-box-paths içindeki (b) resminde olduğu gibi, yolun son adımıdır. Son adımın E olması, son sütunda yolun üstünde hiç hücre olmadığı anlamına gelir. Bu yüzden $\lambda$, bir sütunu eksik bir kutuya sığar. Son adımın N olması, üst satırın dolu olduğu anlamına gelir. Bu yüzden $\lambda$ bölüntüsünün ilk parçası $k$'ye eşittir ve o satırı çıkarmak, bir satırı eksik bir kutuda bir bölüntü bırakır.

Kutunun $b$ genişliğini büyütün. $m$ sayısının en çok $a$ parçalı bir bölüntüsü, $b \ge m$ olur olmaz $a \times b$ kutusuna sığar. Bu yüzden her $m$ için, $b \ge m$ olur olmaz $\binom{a + b}{a}_q$ içinde $q^m$'nin katsayısı, $m$ sayısının en çok $a$ parçalı bölüntülerinin sayısıdır. Eşlenik alınca bu sayı, $m$ sayısının parçaları en çok $a$ olan bölüntülerinin sayısına da eşittir ve D1 bunları @eq:gf-partitions-at-most çarpımıyla saymıştı. Bu, sonraki sonucu ispatlar.

::: corollary cor:qan-box-limit (Sağ tarafı olmayan kutu) {lean="none: rests on thm:qan-partitions-in-box"}
Her $a \ge 0$ için, $q$ cinsinden formal kuvvet serileri olarak şu eşitlik geçerlidir:
$$ \lim_{b \to \infty} \binom{a + b}{a}_q = \sum_{\lambda \text{ en çok } a \text{ parçalı}} q^{|\lambda|} = \frac{1}{(1 - q)(1 - q^2) \cdots (1 - q^a)} . $$ {#eq:qan-box-limit}
Limit, her $m$ için $q^m$'nin katsayısının bütün $b \ge m$ değerleri için aynı olduğu anlamına gelir.
:::

## q-Vandermonde özdeşliği

Vandermonde özdeşliği (@thm:vandermonde), $m + n$ elemanlı bir kümeden $k$ eleman seçmeyi, ilk $m$ elemandan $j$ tane ve son $n$ elemandan $k - j$ tane seçerek yapar. Onun $q$-analogu, bir kelimeyi $m$-inci harfinden sonra keser.

::: theorem thm:qan-q-vandermonde (q-Vandermonde özdeşliği)
$m, n, k \ge 0$ tam sayıları için
$$ \binom{m + n}{k}_q = \sum_{j} q^{j (n - k + j)} \binom{m}{j}_q \binom{n}{k - j}_q . $$ {#eq:qan-q-vandermonde}
Toplam, $0 \le j \le m$ ve $0 \le k - j \le n$ koşullarını sağlayan $j$ değerleri üzerindendir.
:::

::: proof
$u \in W(m + n, k)$ olsun ve onu $m$ uzunluğundaki ilk parça $u'$ ve $n$ uzunluğundaki ikinci parça $u''$ olmak üzere ikiye kesin. $u'$ içinde $j$ tane 1 varsa $u' \in W(m, j)$ ve $u'' \in W(n, k - j)$ olur ve böyle her kelime ikilisi bir $u$ verir. $u$ kelimesinin bir inversiyonu, bir 0'dan önce gelen bir 1'dir. İki harf de $u'$ içindedir, ya da ikisi de $u''$ içindedir, ya da 1 $u'$ içinde, 0 $u''$ içindedir. $u'$ içinde $j$ tane 1, $u''$ içinde $n - (k - j)$ tane 0 vardır, dolayısıyla
$$ \operatorname{inv}(u) = \operatorname{inv}(u') + \operatorname{inv}(u'') + j (n - k + j) . $$
Verilen bir $j$ için kelimeler üzerinden $q^{\operatorname{inv}(u)}$ toplamını alın. @thm:qan-inversions-of-words gereğince bu, @eq:qan-q-vandermonde eşitliğinin sağ tarafındaki $j$ indisli terimi verir. Terimleri $j$ üzerinden toplayın.
:::

::: lean thm:qan-q-vandermonde
:::

Kutuda kesim çizgisi bir köşegen doğrudur. $u$ yolu, $m$ adım sonra $x + y = m$ doğrusunu $(j, m - j)$ noktasında keser. @fig:qan-q-vandermonde içindeki resim yolun üstündeki hücrelerin üç parçasını gösterir. Yolun ilk parçasının üstündeki hücreler $(m - j) \times j$ kutusunda bir bölüntü oluşturur, ikinci parçanın üstündekiler ise $(n - k + j) \times (k - j)$ kutusunda bir bölüntü oluşturur. İkisinin arasında, $j$ sütunlu ve $n - k + j$ satırlı, tamamı yolun üstünde olan bir dikdörtgen yer alır. Onun $j (n - k + j)$ hücresi $q$'nun kuvvetini verir.

::: figure fig:qan-q-vandermonde {fig=d2-qan-q-vandermonde width=0.6}
$m = n = 4$ ve $k = 3$ için $01001010$ kelimesi. Yol, $x + y = 4$ kesikli doğrusunu $(1, 3)$ noktasında keser, yani $j = 1$. $1 \times 2$ hücrelik koyu dikdörtgen her durumda yolun üstündedir. Yolun iki parçasının üstündeki açık renkli hücreler $\operatorname{inv}(0100) = 2$ ve $\operatorname{inv}(1010) = 3$ değerlerini sayar.
:::

$q = 1$ için @eq:qan-q-vandermonde, Vandermonde özdeşliği olur. $q$'nun kuvveti iki parçanın sırasına bağlıdır. Kelimeyi $m$ uzunluğunda bir son parça ve $n$ uzunluğunda bir ilk parça olarak keserseniz aynı toplamı, $q^{j (n - k + j)}$ yerine $q^{(m - j)(k - j)}$ ile elde edersiniz (@exr:qan-vandermonde-proof).

::: check chk:qan-partitions-in-box
1. $1100101$ kelimesinin yolunu çizin ve onun üstündeki bölüntüyü bulun. Bölüntünün büyüklüğünün inversiyon sayısı olduğunu kontrol edin.
2. $2 \times 3$ kutusuna sığan bölüntüleri listeleyin ve $\binom{5}{2}_q$ ile karşılaştırın.
3. @eq:qan-q-vandermonde eşitliğini $m = n = 2$ ve $k = 2$ için kontrol edin.
:::
