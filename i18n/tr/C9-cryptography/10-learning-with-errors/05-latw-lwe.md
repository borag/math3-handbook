---
title: Hatalarla öğrenme
source: content/C9-cryptography/10-learning-with-errors/05-latw-lwe.md
source_hash: "63dadcaa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir asal modülünde bir doğrusal denklem sistemini çözmek kolaydır: Gauss yok etmesi bunu polinom zamanda yapar. Her sağ tarafa küçük, rastgele bir hata ekleyin; artık sistemin nasıl çözüleceğini hiç kimse bilmez. Regev bu problemi 2005'te tanımladı ve bir kafes varsayımı altında zor olduğunu ispatladı [@regev2009]. Kullanımdaki kafes kriptografisinin neredeyse tamamının altında bu problem vardır. Bu kısım onu tanımlar, arama ve karar biçimlerinin denk olduğunu ispatlar ve onu kafeslere bağlar.

## Problem

Bir $n$ boyutunu, bir $q$ modülünü, örneklerin $m$ sayısını ve $\mathbb{Z}$ üzerinde, yüksek olasılıkla küçük değerler veren bir $\chi$ dağılımını sabit tutun. Bu kısımdaki vektörler, bölümün geri kalanındaki gibi satırlardır ve $A$, sütunları örnekler olan $n \times m$ boyutlu bir matristir.

::: definition def:latw-lwe (Hatalarla öğrenme)
$s \in \mathbb{Z}_q^n$ düzgün dağılımlı olsun, $A \in \mathbb{Z}_q^{n \times m}$ düzgün dağılımlı olsun ve $e \in \mathbb{Z}^m$'nin bileşenleri bağımsız ve $\chi$ dağılımlı olsun. Şunu koyun:
$$ b = sA + e \bmod q . $$ {#eq:latw-lwe}
$\mathrm{LWE}_{n, q, \chi, m}$ ile gösterilen **hatalarla öğrenme**nin (learning with errors) arama probleminde girdi $(A, b)$'dir ve görev $s$'yi bulmaktır. Karar probleminde girdi, her biri $\frac12$ olasılıkla, ya $(A, b)$'dir ya da $u \in \mathbb{Z}_q^m$ düzgün dağılımlı olmak üzere $(A, u)$'dur ve görev hangisi olduğunu söylemektir.
:::

$A$'nın her $a_j$ sütunu ile $b$'nin $b_j$ bileşeni bir $(a_j, b_j)$ örneği, yani $q$ modülünde yaklaşık bir $\langle s, a_j \rangle \approx b_j$ doğrusal denklemi oluşturur. Regev'in seçiminde $\chi$, küçük bir $\alpha$ ve $\alpha q > 2\sqrt n$ için, genişliği yaklaşık $\alpha q$ olan ve tam sayılara yuvarlanan bir normal dağılımdır (Kısım 10.8 onu kesin olarak verir). Oyuncak örneklerimizde $\chi$, $\{-1, 0, 1\}$ üzerinde düzgün dağılımdır. Karar LWE için bir algoritma, @def:secd-distinguisher anlamında bir ayırt edicidir ve avantajı $\lvert \Pr[\mathcal{D}(A, b) = 1] - \Pr[\mathcal{D}(A, u) = 1] \rvert$'dir.

Hatalar olmadan, sütunları bağımsız olan $n$ örnek, Gauss yok etmesiyle $s$'yi verir. Hatalarla yok etme başarısız olur. $s$'yi çözmek için örnekleri, $\mathbb{Z}_q$'nun herhangi elemanları olan katsayılarla birleştirir ve o zaman hataların aynı bileşimi $\mathbb{Z}_q$'nun tamamına yayılır.

::: example ex:latw-lwe-small (Çok küçük bir örnek)
$n = 2$, $q = 11$, $m = 5$ ve $s = (4, 9)$ sırrını alın. $A$'nın sütunları $(5, 1)$, $(2, 8)$, $(6, 1)$, $(10, 5)$, $(0, 9)$ ve hatalar $e = (-1, 1, -1, -1, -1)$ olsun. O zaman $sA = (7, 3, 0, 8, 4)$ ve $b = (6, 4, 10, 7, 3)$ olur.

İlk iki örnek üzerinde Gauss yok etmesi, $11$ modülünde $5 s_1 + s_2 = 6$ ve $2 s_1 + 8 s_2 = 4$ denklemlerini çözer ve $(0, 6)$ döndürür. Bu yanlıştır. Üçüncü örnek için $6$ öngörür, ama $b_3 = 10$'dur.

Yalnızca $q^n = 121$ aday olduğundan hepsini deneyebiliriz. Her $s'$ adayı için $b - s'A$'yı, bileşenlerini $\{-5, \ldots, 5\}$ içinde alarak hesaplayın. Beş bileşenin hepsini $\{-1, 0, 1\}$ içine yalnızca $s' = (4, 9)$ getirir. Yanlış bir aday her örneği $\frac{3}{11}$ olasılıkla geçer, bu yüzden beşinin hepsini yaklaşık $120 \cdot (\frac{3}{11})^5 = 0.18$ yanlış aday geçer. $n = 500$ için $q^n$ aday üzerinde arama umutsuzdur.
:::

@fig:latw-lwe, $n = 1$ durumunu gösterir. $b = sa + e$ olan $(a, b)$ örnekleri $b = sa - kq$ doğrularının yakınındadır ve göz sırrı görür. $n$ boyutta örnekler $\mathbb{Z}_q^{n+1}$'de bir hiperdüzlem düzenlemesinin yakınındadır ve göz hiçbir şey görmez.

::: figure fig:latw-lwe {fig=c9-latw-lwe width=0.86}
Solda: $n = 1$, $q = 97$, sır $s = 3$ ve standart sapması $3$ olan yuvarlanmış normal hatalarla LWE'nin 300 $(a, b)$ örneği. Örnekler $b = 3a - 97k$ doğrularının yakınındaki üç banttadır. Sağda: 300 düzgün dağılımlı ikili. $1$ boyutta iki resim bir bakışta ayrılır; yüzler düzeyindeki $n$ için ise bilinen hiçbir algoritma onları ayırt edemez.
:::

## Arama ve karar

Bir şifrenin karar problemine ihtiyacı vardır: bir şifreli metin yalnızca $s$'yi gizlemekle kalmamalı, düzgün dağılımlı görünmelidir. $q$ polinom büyüklüğünde bir asal olduğunda iki problem denktir. Yönlerden biri kolaydır: $s$'den $b - sA$'nın küçük olup olmadığını test edebiliriz. Öteki yön, $s$ için tahminleri her defasında bir koordinat olmak üzere test eder.

Bir örnek kaynağı kullanıyoruz: arama algoritması, aynı $s$ sırrıyla, istediği kadar yeni $(a, \langle s, a \rangle + e)$ örneği isteyebilir. Bir $\mathcal{D}$ karar algoritması, $(A, b)$ olarak yazdığımız $m$ örnek okur.

::: theorem thm:latw-search-decision (Arama karara indirgenir)
$q$ asal olsun ve $\mathcal{D}$, $(A, sA + e)$'yi $(A, u)$'dan $\varepsilon$ avantajla ayırt etsin; burada $s$, $A$, $e$ ve $u$, @def:latw-lwe içindeki gibidir. $\delta > 0$ olsun. O zaman, $N = \lceil 32 \ln(2(nq+1)/\delta) / \varepsilon^2 \rceil$ olmak üzere, $\mathcal{D}$'nin $(nq + 1) N$ çalıştırmasını, $nqNm$ örneği ve bunların dışında $n$, $q$, $m$ ve $N$ cinsinden polinom miktarda iş kullanarak $s$'yi en az $1 - \delta$ olasılıkla bulan bir algoritma vardır.
:::

::: proof
Bir koordinatı, diyelim birincisini, ve $s_1$ için bir $g \in \mathbb{Z}_q$ tahminini sabit tutun. Her yeni $(a, b)$ örneğini şuna dönüştürün:
$$ (a', b') = \bigl( a + r e_1,\ b + rg + \langle t, a + r e_1 \rangle \bigr) , $$
Burada $r \in \mathbb{Z}_q$ düzgün dağılımlıdır ve her örnek için yenidir, $e_1 = (1, 0, \ldots, 0)$'dır, $t \in \mathbb{Z}_q^n$ ise düzgün dağılımlıdır ve $m$ örneklik her grup için yenidir. $a$ düzgün dağılımlı olduğundan $a'$ vektörü de öyledir.

$g = s_1$ ise $b + rg = \langle s, a \rangle + r s_1 + e = \langle s, a' \rangle + e$ olur, bu yüzden $b' = \langle s + t, a' \rangle + e$'dir. Böyle $m$ örneklik bir grubun dağılımı, düzgün dağılımlı $s' = s + t$ sırrıyla $(A, s'A + e)$'nin dağılımının tam kendisidir.

$g \ne s_1$ ise $b' = \langle s + t, a' \rangle + e + r(g - s_1)$'dir. $q$ asal olduğundan $g - s_1$ tersinirdir, bu yüzden $r(g - s_1)$, $\mathbb{Z}_q$ üzerinde düzgün dağılır. $a'$ verildiğinde $r$ sayısı yine düzgün dağılır, çünkü $a$ düzgün dağılımlıdır ve $a = a' - r e_1$'dir. Demek ki $b'$ düzgün dağılımlıdır ve $a'$'nden bağımsızdır ve bir grubun dağılımı $(A, u)$'nun dağılımıdır.

$p_1$ ve $p_0$, $\mathcal{D}$'nin sırasıyla $(A, sA + e)$ ve $(A, u)$ üzerinde $1$ cevabını verme olasılıkları olsun; o zaman $\lvert p_1 - p_0 \rvert = \varepsilon$'dur. Her $g$ tahmini için $\mathcal{D}$'yi dönüştürülmüş $N$ grup üzerinde çalıştırın ve $1$ cevaplarının oranı $\hat p_g$ olsun. Ayrıca $\mathcal{D}$'yi kendi ürettiğimiz, düzgün dağılımlı $N$ grup üzerinde çalıştırın ve $1$ cevaplarının oranı $\hat p$ olsun. Gerçek ortalamalar doğru tahmin için $p_1$, yanlış bir tahmin için $p_0$ ve $\hat p$ için $p_0$'dır. @thm:hoeffding gereğince bu $q + 1$ oranın her biri, en çok $2 \exp(-2N \varepsilon^2/64) \le \delta/(nq + 1)$ olasılıklı bir durum dışında, ortalamasına en çok $\varepsilon/8$ uzaklıktadır.

$\lvert \hat p_g - \hat p \rvert > \varepsilon/2$ olan $g$ tahminini seçin. Bütün oranlar ortalamalarına en çok $\varepsilon/8$ uzaklıktaysa doğru tahmin için $\lvert \hat p_g - \hat p \rvert \ge \varepsilon - \varepsilon/4$, her yanlış tahmin için $\lvert \hat p_g - \hat p \rvert \le \varepsilon/4$'tür, bu yüzden tek bir tahmin geçer ve o doğrudur. Aynısını, $e_1$ yerine $e_i$ koyarak, $n$ koordinatın her biri için yapın. Tek bir $\hat p$ kestirimi bütün koordinatlara yeter, bu yüzden $nq + 1$ kestirim vardır ve @thm:union-bound gereğince, en çok $\delta$ olasılıklı bir durum dışında, hepsi ortalamasına en çok $\varepsilon/8$ uzaklıktadır.
:::

İspat, $g \ne s_1$ adımı için asal bir $q$, $q$ tahminin hepsini denediği için de küçük bir $q$ gerektirir. İki koşul da zayıflatılabilir [@peikert2016]. $\varepsilon$ ihmal edilebilir değilse ve $q$, $n$ cinsinden polinomsa algoritmanın tamamı verimlidir. @exr:latw-search-decision maliyetini somut bir durumda sayar.

## Sır kısa olabilir

Regev'in tanımında sır düzgün dağılımlıdır. Sır, $\chi$ hata dağılımından da çekilebilir; bu biçim birçok şemayı küçültür.

::: proposition prop:latw-normal-form (Kısa sırlar)
$(A, b)$, LWE'nin, $A_1$ $n \times n$ boyutlu ve $q$ modülünde tersinir olmak üzere $A = (A_1 \mid A_2)$ ve $b = (b_1, b_2)$ diye ayrılmış $n + m$ örneği olsun. $A' = -A_1^{-1} A_2$ ve $b' = b_1 A' + b_2$ koyun. O zaman $e = (e_1, e_2)$ hatalar olmak üzere $b' = e_1 A' + e_2 \bmod q$'dur. Demek ki $(A', b')$, bileşenlerinin dağılımı $\chi$ olan $e_1$ sırrıyla LWE'nin bir örneğidir ve $A'$ düzgün dağılımlıdır. $b$ düzgün dağılımlıysa $b'$ de düzgün dağılımlıdır.
:::

İspat @exr:latw-normal-form alıştırmasıdır. Bir $q$ asalı modülünde rastgele bir $n \times n$ matris $\prod_{i=1}^{n} (1 - q^{-i}) > 1 - 1/(q-1)$ olasılıkla tersinirdir, bu yüzden birkaç ek örnek her zaman uygun bir $A_1$ verir.

## Kafes problemi olarak LWE

Kafes nerededir? Şunu koyun:
$$ \Lambda_q(A) = \{ y \in \mathbb{Z}^m : y \equiv sA \pmod q \text{ şu vektörlerden biri için: } s \in \mathbb{Z}^n \} . $$ {#eq:latw-primal}
Bu küme $q\mathbb{Z}^m$'yi içerir, bu yüzden tam ranklı bir kafestir ve onu $A$'nın satırları $q\mathbb{Z}^m$ ile birlikte üretir.

::: proposition prop:latw-primal (LWE'nin kafesi)
$q$ asal olsun ve $m \ge n$ olmak üzere $A \in \mathbb{Z}_q^{n \times m}$'nin rankı $n$ olsun.

(a) $\det \Lambda_q(A) = q^{m-n}$.

(b) $\Lambda_q(A)^* = \frac{1}{q} \Lambda_q^{\perp}(A)$.

(c) $b = sA + e \bmod q$, $\mathbb{Z}^m$'nin bir vektörü olarak okunsun. O zaman $\operatorname{dist}(b, \Lambda_q(A)) \le \lvert e \rvert$'dir. $\lvert e \rvert < \lambda_1(\Lambda_q(A))/2$ ise $\Lambda_q(A)$'nın $b$'ye en yakın noktası $y = b - e$'dir ve $s$, $y \equiv sA$'dan Gauss yok etmesiyle bulunur.
:::

İspat @exr:latw-primal alıştırmasıdır. (c) maddesi, arama LWE'nin, $\Lambda_q(A)$ biçimindeki rastgele bir kafes üzerinde $\mathrm{BDD}$'nin bir örneği olduğunu söyler. @cor:latw-shortest ile verilen Minkowski sınırı $\lambda_1(\Lambda_q(A)) \le \sqrt m \, q^{1 - n/m}$ verir; rastgele bir $A$ için ise değer, bir yuvarın hacminin öngördüğü gibi, $\sqrt{m/(2\pi e)}\, q^{1 - n/m}$'ye yakındır ve hatanın uzunluğu standart sapmasının yaklaşık $\sqrt m$ katıdır. Demek ki doğru parametreler için hata $\lambda_1/2$'nin epeyce altındadır ve en yakın nokta tektir. Örnek kafes bir örnektir: $\Lambda_{11}^{\perp}((3, -1))$'dir ve (b) gereğince duali $\frac{1}{11} \Lambda_{11}((3, -1))$'dir; bu, $L^*$'ın @ex:latw-dual içindeki betimlemesidir.

(b) maddesi, karar problemine karşı ikinci bir saldırı verir. $z \ne 0$, $\Lambda_q^{\perp}(A)$'nın kısa bir vektörü olsun. O zaman şu geçerlidir:
$$ \langle b, z \rangle = s A z^{T} + \langle e, z \rangle \equiv \langle e, z \rangle \pmod q , $$
$\lvert z \rvert \lvert e \rvert$, $q$'ya göre küçük olduğunda bu küçüktür. Düzgün dağılımlı $u$ için $\langle u, z \rangle \bmod q$ sayısı düzgün dağılır. Demek ki $\Lambda_q^{\perp}(A)$'nın kısa bir vektörü, yani SIS'in bir çözümü, LWE'yi düzgün dağılımdan ayırt eder. İki saldırı da, boyutu yaklaşık $m$ olan bir kafeste kısa vektörler bulmaya indirgenir ve bunun için bilinen en iyi algoritmalar $n$ cinsinden üstel süre gerektirir.

::: pitfall pit:latw-lwe-errors (Hatalar fazla küçük ya da fazla düzenli olmamalıdır)
Hatalar yalnızca $-1$, $0$ ve $1$ değerlerini alıyorsa her örnek, $s$ bilinmeyeni için üçüncü dereceden $(b_j - \langle s, a_j \rangle + 1)(b_j - \langle s, a_j \rangle)(b_j - \langle s, a_j \rangle - 1) \equiv 0$ denklemini verir. $s$'nin bileşenlerinde derecesi en çok $3$ olan her tek terimliye yeni bir bilinmeyen gibi davranın. Tek terimlilerden, yani yaklaşık $n^3/6$'dan daha çok örnekle sistem doğrusaldır ve Gauss yok etmesi onu genellikle çözer. Oyuncak örneklerimiz böyle hatalar ve az sayıda örnek kullanır; bu, örnekler için uygundur ama bir şifre için değildir. Regev'in ispatı, genişliği $\alpha q > 2\sqrt n$ olan Gauss hataları ister ve kullanımdaki şemalar buna uyar.
:::

::: check chk:latw-lwe
1. $q = 11$ ve $s = (4, 9)$ ile, sütunu $(3, 3)$ ve hatası $1$ olan örnek hangi $b$ değerini verir?
2. @thm:latw-search-decision ispatı neden sırra rastgele $t$ kaymasını ekler?
3. Her $y \in \Lambda_q(A)$'nın her $z \in \Lambda_q^{\perp}(A)$'ya $q$ modülünde dik olduğunu gösterin.
:::
