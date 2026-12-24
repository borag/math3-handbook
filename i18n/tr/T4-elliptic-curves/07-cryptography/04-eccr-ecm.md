---
title: Lenstra'nın çarpanlara ayırma yöntemi
source: content/T4-elliptic-curves/07-cryptography/04-eccr-ecm.md
source_hash: "6a8129a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

[[pollard-p-minus-one|Pollard'ın $p - 1$ yöntemi]], $p - 1$ pürüzsüz olduğunda $n$ sayısının bir $p$ asal çarpanını bulur. Yöntem, $L = \operatorname{lcm}(1, 2, \dots, B)$ için $a^L$ değerini mod $n$ hesaplar ve @prop:prt-pollard-p-1 gereğince $p$, $\gcd(a^L - 1, n)$ sayısını böler. Yöntem, $p$'yi bilmeden $(\mathbb{Z}/p\mathbb{Z})^\times$ grubunda çalışır ve bu grubun mertebesi olan $p - 1$ sabittir. $p - 1$'in büyük bir asal çarpanı olduğunda hiçbir şey işe yaramaz.

Lenstra, $(\mathbb{Z}/p\mathbb{Z})^\times$ grubunun yerine $E(\mathbb{F}_p)$ grubunu koydu [@lenstra1987]. Hasse sınırına (@thm:ecff-hasse) göre $\#E(\mathbb{F}_p)$, $p + 1 - 2\sqrt{p}$ ile $p + 1 + 2\sqrt{p}$ arasında kalır ve eğriyle birlikte değişir. Bir eğri başarısız olursa bir sonrakinin mertebesi başkadır ve pürüzsüz olma şansı da başkadır.

## $n$ modülünde aritmetik

$\gcd(n, 6) = 1$ olmak üzere $y^2 = x^3 + ax + b$ eğrisi için @prop:glaw-formulas formülleriyle mod $n$ hesap yaparız. Mod $n$ bir nokta, $O$ ya da $y^2 \equiv x^3 + ax + b$ koşulunu sağlayan $(x, y)$ kalan çiftidir. $P_1 = (x_1, y_1)$ ile $P_2 = (x_2, y_2)$ noktalarını toplamak için:

- $x_1 \not\equiv x_2$ ise kirişi kullanın; payda $d = x_2 - x_1$'dir;
- $x_1 \equiv x_2$ ve $y_1 + y_2 \equiv 0$ ise toplam $O$'dur;
- aksi durumda $P_1$ noktasındaki teğeti kullanın; payda $d = y_1 + y_2$'dir.

Her adım $d$'nin mod $n$ tersini ister ve bu ters ancak ve ancak $\gcd(d, n) = 1$ ise vardır. $\gcd(d, n) > 1$ ise hesap durur ve $n$'nin bir bölenini bulmuş oluruz.

$p$, $n$'nin $p \nmid 4a^3 + 27b^2$ koşulunu sağlayan bir asal çarpanı olsun. O zaman eğrinin mod $p$ hâli $\mathbb{F}_p$ üzerinde bir eliptik eğridir. Her ters var olduğunda hesap, mod $p$ indirgenince $E(\mathbb{F}_p)$ grubunun grup işlemine dönüşür. Birinci durumda $p \nmid d$ olduğundan $x_1 \not\equiv x_2 \pmod p$ olur. Üçüncü durumda $(y_1 - y_2)(y_1 + y_2) \equiv x_1^3 - x_2^3 + a(x_1 - x_2) \equiv 0$ ve $y_1 + y_2$ tersinir olduğundan $y_1 \equiv y_2$ ve $P_1 = P_2$ olur. Ayrıca mod $n$ bir afin nokta, afin bir noktaya indirgenir; hiçbir zaman $O$'ya indirgenmez.

## Yöntem

Lenstra'nın **eliptik eğri yöntemi** (elliptic curve method) bir eğriden ötekine geçerek çalışır. Her eğride $Q = B!P$ noktasını adım adım hesaplar: $k = 2, 3, \dots, B$ için $Q \leftarrow kQ$.

::: algorithm alg:eccr-ecm (Lenstra'nın eliptik eğri yöntemi)
Girdi: bir asal kuvveti olmayan ve $\gcd(n, 6) = 1$ koşulunu sağlayan bir $n$ tam sayısı, bir $B$ sınırı ve eğri sayısı $C$.

1. $C$ kez tekrarlayın:
2. $n$ modülünde rastgele $a$, $x_0$, $y_0$ kalanlarını seçin ve $b = y_0^2 - x_0^3 - ax_0$ ile $P = (x_0, y_0)$ alın.
3. $g = \gcd(4a^3 + 27b^2, n)$ olsun. $1 < g < n$ ise $g$ değerini döndürün. $g = n$ ise 2. adıma dönün.
4. $Q \leftarrow P$ yapın. $k = 2, 3, \dots, B$ için, mod $n$ aritmetikle @alg:eccr-double-add kullanarak $Q \leftarrow kQ$ yapın. Bir $d$ paydası için ters alma başarısız olursa $g = \gcd(d, n)$ olsun; $g < n$ ise $g$ değerini döndürün, $g = n$ ise sonraki eğriye geçin. $Q = O$ ise sonraki eğriye geçin.
5. Başarısızlık döndürün.
:::

$b$ seçimi, mod $n$ karekök almadan $P$ noktasını eğri üzerine koyar. Sonraki teorem, 4. adımın bir eğride durması için bir koşul verir.

::: theorem thm:eccr-ecm-works (Çarpan neden ortaya çıkar)
$n$, $a$, $b$ ve $P$, @alg:eccr-ecm içindeki gibi olsun ve $p$, $n$'nin $p \nmid 4a^3 + 27b^2$ koşulunu sağlayan bir asal çarpanı olsun. $P$ noktasının $E(\mathbb{F}_p)$ içindeki mod $p$ mertebesinin $B!$ sayısını böldüğünü varsayalım. O zaman 4. adım ya $\gcd(d, n) > 1$ olan bir $d$ paydası için ters almanın başarısız olmasıyla durur ya da mod $n$ olarak $Q = O$ noktasına ulaşır.
:::

İspat @exr:eccr-ecm-proof alıştırmasındadır. Fikir şudur: her ters var olduğu sürece $Q$, mod $p$ indirgenince $E(\mathbb{F}_p)$ içinde $k!P$ olur. $k = B$ için bu $O$'dur ve mod $n$ bir afin nokta hiçbir zaman $O$'ya indirgenmez.

Aynı olay, aynı adımda $n$'nin her asalı modülünde birden gerçekleşmedikçe EBOB, $n$'nin 1'den ve $n$'den farklı bir çarpanıdır. Bu durum nadirdir. O durumda sonraki eğri yeniden dener.

## 455 839 örneği

$n = 455839$, $y^2 = x^3 + 5x - 5$ eğrisi ve $P = (1, 1)$ noktasını alın. Hepsi mod $n$ hesaplanan ilk katlar şunlardır:
$$ 2!P = (14, 455786) , \quad 3!P = (179685, 427131) , \quad 4!P = (67658, 34840) , $$
$$ 5!P = (129563, 249834) , \quad 6!P = (422839, 402728) , \quad 7!P = (70028, 403526) . $$
Şimdiye kadar her ters var. $8!P = 8 \cdot 7!P$ için, $8 = 1000_2$ olduğundan ikiye katla ve topla yöntemi üç kez ikiye katlar. Paydalar her noktada $2y$'dir:

1. $7!P$ noktasında $d = 351213$ ve $\gcd(d, n) = 1$; sonuç $(141564, 410014)$;
2. bu noktada $d = 364189$ ve $\gcd(d, n) = 1$; sonuç $(42672, 157537)$;
3. bu noktada $d = 315074$ ve $\gcd(315074, 455839) = 599$.

Böylece $n = 599 \cdot 761$ bulunur (@fig:eccr-ecm).

::: figure fig:eccr-ecm {fig=t4-eccr-ecm width=0.95}
$455839$ üzerinde $y^2 = x^3 + 5x - 5$ ve $P = (1, 1)$ ile Lenstra'nın yöntemi. Kutular, $2!P$'den $7!P$'ye kadar olan noktaları mod $n$ gösterir. $8!P$ adımı üç kez ikiye katlar. Üçüncü ikiye katlama $315074 = 2 \cdot 157537$ sayısının tersini ister ve $\gcd(315074, 455839) = 599$ olur.
:::

Neden 599 ve neden $k = 8$? Nokta sayımı $\#E(\mathbb{F}_{599}) = 640$ verir ve $P$ noktasının mod 599 mertebesi $640 = 2^7 \cdot 5$'tir. $7! = 2^4 \cdot 3^2 \cdot 5 \cdot 7$ olduğundan $7!P$ noktasının mod 599 mertebesi $640/80 = 8$ olur. İki ikiye katlama, mertebesi 2 olan bir nokta verir ve gerçekten $157537 = 599 \cdot 263$ olduğundan $y \equiv 0 \pmod{599}$ olur. Üçüncü ikiye katlama $2y$'ye böler.

Mod 761 için sayım $\#E(\mathbb{F}_{761}) = 777 = 3 \cdot 7 \cdot 37$ verir ve $P$ noktasının mertebesi 777'dir. $37 \nmid 8!$ olduğundan mod 761 hiçbir şey olmaz ve EBOB $n$ değil, 599 olur. Her iki sayım da @thm:ecff-hasse teoremine uyar: $|600 - 640| = 40 < 2\sqrt{599}$ ve $|762 - 777| = 15 < 2\sqrt{761}$.

Bu $n$ için Pollard'ın yöntemi de $B = 19$ ile başarılı olurdu, çünkü $760 = 2^3 \cdot 5 \cdot 19$. Lenstra yönteminin üstünlüğü, bir başarısızlığın yolun sonu olmamasıdır: her yeni eğri yeni bir mertebe verir.

Yöntemin çarpanı bulan adımı, başarısız olan ters almadır. Go'da `ellcurve.Mod` bunu EBOB'u taşıyan bir hata olarak bildirir ve `ECMCurve` bu EBOB'u döndürür.

```go file=examples/T4/ecc/ecm.go region=ecm
// ECMCurve runs Lenstra's method on y^2 = x^3 + ax + b over Z/nZ, with b
// chosen so that P = (x0, y0) lies on the curve. It computes Q = k!P for
// k = 2, ..., bound and stops when a denominator d has gcd(d, n) > 1. It
// returns a proper factor of n and the k where it appeared, or nil when
// the bound is reached or the gcd is n itself.
func ECMCurve(n *big.Int, a, x0, y0 int64, bound int) (*big.Int, int) {
    m := ellcurve.ModBig(n)
    x, y := m.Int(x0), m.Int(y0)
    b := m.Sub(m.Mul(y, y), m.Add(m.Mul(m.Mul(x, x), x), m.Mul(m.Int(a), x)))
    E := ellcurve.Short(m, m.Int(a), b)
    Q := E.Point(x, y)
    for k := 2; k <= bound; k++ {
        var err error
        Q, _, _, err = DoubleAdd(E, big.NewInt(int64(k)), Q)
        var bad *ellcurve.NotInvertibleError
        if errors.As(err, &bad) {
            if bad.Factor.Cmp(n) == 0 {
                return nil, k // every prime of n at once: try another curve
            }
            return bad.Factor, k
        }
        if Q.Inf {
            return nil, k
        }
    }
    return nil, bound
}
```

## Çalışma süresi

Yöntem, bir eğrinin $\#E(\mathbb{F}_p)$ mertebesi $B!$ sayısını böler bölmez genellikle $p$'yi bulur. @fig:eccr-ecm-orders, $p = 599$ için mertebelerin nasıl dağıldığını gösterir.

::: figure fig:eccr-ecm-orders {fig=t4-eccr-ecm-orders width=0.95}
$1 \leq a \leq 40$ ve $1 \leq b \leq 25$ olan 1000 adet $y^2 = x^3 + ax + b$ eğrisinin $\#E(\mathbb{F}_{599})$ mertebeleri; 552 ile 648 arasındaki her mertebe için bir sütun. 640 gibi 13-pürüzsüz mertebelerin sütunları koyudur: 1000 eğriden 288'inin mertebesi böyledir.
:::

Maliyeti ifade etmek için
$$ L_x[\alpha, c] = \exp\left( (c + o(1)) (\ln x)^{\alpha} (\ln \ln x)^{1 - \alpha} \right) , $$ {#eq:eccr-subexp}
fonksiyonunu kullanırız; burada $0 \leq \alpha \leq 1$ ve $c > 0$'dır. $\alpha = 0$ için bu $\ln x$'in bir kuvvetidir, $\alpha = 1$ için $x$'in bir kuvvetidir; aradaki değerlere alt üstel denir. $p$ civarındaki pürüzsüz sayıların yoğunluğu tahmin edilebilir. $B = L_p[1/2, 1/\sqrt{2}]$ ile, her biri yaklaşık $B$ işleme mal olan $L_p[1/2, 1/\sqrt{2}]$ eğri beklenir. Toplam, mod $n$ olarak $L_p[1/2, \sqrt{2}]$ işlemdir. Lenstra bunu, kısa aralıklardaki pürüzsüz sayılar hakkında hâlâ ispatlanmamış bir hipotez altında ispatladı [@lenstra1987].

Maliyet, en küçük asal çarpan olan $p$'ye bağlıdır; $n$'ye yalnızca mod $n$ aritmetiğin maliyeti yoluyla bağlıdır. Bu yüzden yöntem, $n$'ye göre küçük çarpanlar için ilk tercihtir. Gerçek uygulamalar $2, 3, \dots, B$ yerine $B$'ye kadar olan asal kuvvetleriyle çarpar ve aşağıdaki ikinci aşamayı ekler.

## İkinci aşama

Birinci aşama, yani @alg:eccr-ecm yöntemi, $P$ noktasının mod $p$ mertebesi $B!$ sayısını böldüğünde bir eğride durur (@thm:eccr-ecm-works). Mertebe çoğu kez, $B$'nin biraz üzerindeki bir $\ell$ asalı dışında pürüzsüzdür. İkinci aşama bu durumu ele alır; burada kullanılan biçimi Montgomery'nin makalesi verir [@montgomery1987]. İkinci bir $B_2 > B$ sınırı ve birinci aşamadaki $Q = B!P$ noktasını alın. $P$ noktasının mod $p$ mertebesi, $\ell \leq B_2$ olan bir $\ell$ asalı için $B! \, \ell$ sayısını bölüyorsa $\ell Q$ noktası mod $p$ olarak $O$'dur.

İkinci aşama, $B < \ell \leq B_2$ olan asallar için $\ell Q$ noktalarını artan sırayla hesaplar. Ardışık asalların farkları küçük çift sayılardır; bu yüzden en büyük farka kadar olan çift $d$ sayıları için $dQ$ noktalarını saklar. Böylece $\ell$'den sonraki her yeni $\ell'$ asalı bir toplamaya mal olur:
$$ \ell' Q = \ell Q + (\ell' - \ell) Q . $$ {#eq:eccr-stage-two}
$\ell' Q$ noktası mod $p$ olarak $O$ olduğunda, $\ell Q$ ve $-(\ell' - \ell)Q$ noktaları mod $p$ eşittir. $x$-koordinatları da eşittir, dolayısıyla bu toplamanın paydası $p$ ile bölünür.

::: example ex:eccr-stage-two (1421681 üzerinde ikinci aşama)
$n = 1421681$, $y^2 = x^3 + 2x + 1$ eğrisi ve $P = (0, 1)$ olsun; $B = 10$ ve $B_2 = 100$ alın. Birinci aşama $Q = 10!P = (821179, 293847)$ verir ve çarpan bulunmaz. 11'den 97'ye kadar olan ardışık asallar arasındaki farklar en çok 8'dir; bu yüzden ikinci aşama $2Q$, $4Q$, $6Q$ ve $8Q$ noktalarını saklar. @eq:eccr-stage-two ile $11Q$, $13Q$, $17Q$ ve böyle devam eden noktaları adım adım hesaplar. $53Q = 47Q + 6Q$ noktasında payda $x(6Q) - x(47Q) \equiv 720426$ olur ve $\gcd(720426, n) = 1009$ bulunur. Böylece $n = 1009 \cdot 1409$.

Mod 1009 için $P$ noktasının mertebesi $530 = 2 \cdot 5 \cdot 53$'tür, dolayısıyla orada $Q$ noktasının mertebesi 53'tür. Mod 1409 için $P$ noktasının mertebesi $482 = 2 \cdot 241$'dir; bu, iki aşamanın da erişemediği bir mertebedir.
:::

Kazanç büyüktür. $B_2 = 100$'e kadar ikinci aşama 29 grup işlemine mal olur: $11Q$ için 5, saklanan noktalar için 4 ve 20 toplama. Birinci aşamada $B$ değerini 10'dan 100'e çıkarmak, $k = 11, \dots, 100$ adımları için 673 işlem daha gerektirirdi. Gerçek uygulamalar ikinci aşamadaki ters almalardan da kaçınır. Projektif koordinatlarda, mod $p$ olarak $O$ olan bir noktanın $Z$-koordinatı $p$ ile bölünür. Bu yüzden bütün $\ell Q$ noktalarının $Z$-koordinatları mod $n$ çarpılır ve sonda tek bir EBOB alınır.

::: check chk:eccr-ecm
1. Örnekte $7!P$ hesabı neden 599'u bulmaz?
2. $P$ noktasının mod 761 mertebesi de $8!$ sayısını bölseydi ve iki olay aynı ikiye katlamada gerçekleşseydi ne olurdu?
3. $L_x[1, c] = x^{c + o(1)}$ ve $L_x[0, c] = (\ln x)^{c + o(1)}$ olduğunu gösterin.
:::
