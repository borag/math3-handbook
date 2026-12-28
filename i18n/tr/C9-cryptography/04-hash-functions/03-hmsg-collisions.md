---
title: Çakışmalar
source: content/C9-cryptography/04-hash-functions/03-hmsg-collisions.md
source_hash: "72ae63be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 4.2'deki kodlar mesajın her bloğu için cismin bir bloğunu gerektirir, sözde rastgele bir fonksiyondan elde edilen kod ise tek bir kısa bloğu işler. Uzun mesajlar için önce herhangi uzunluktaki bir metni kısa bir değere dönüştüren bir araç gerekir. Özet fonksiyonu bunu yapar ve herkese açıktır: onu herkes hesaplayabilir. Sonra bir kod, ya da Bölüm 8'deki gibi bir imza, kısa değer üzerinde çalışır. Bu, ancak aynı değeri alan iki metni kimse bulamıyorsa güvenlidir, çünkü o zaman birinin etiketi diğerinin de etiketi olurdu.

Böyle ikililer her zaman vardır. Bütün metinlerden 256 bitlik kelimelere giden bir fonksiyon sonsuz sayıda metni sonlu bir kümeye gönderir, bu yüzden güvercin yuvası ilkesi gereğince aynı değeri alan iki metin vardır (@exr:hmsg-lean). Demek ki güvenlik, böyle bir ikilinin var olmadığı anlamına gelemez. Hiçbir verimli algoritmanın böyle bir ikili bulmadığı anlamına gelmelidir.

Sabit tek bir fonksiyon için bunu ifade etmek zordur. Aynı değeri alan bir ikili vardır, bu yüzden bu ikiliyi yazdıran algoritma da vardır ve hangi algoritma olduğunu kimse bilmese bile hızlıdır. Bu nedenle asimptotik tanım, rastgele çekilen ve sonra saldırgana verilen bir anahtarı olan bir fonksiyon ailesi kullanır. Bir kodun anahtarından farklı olarak bu anahtar herkese açıktır: yalnızca fonksiyonu seçer.

::: definition def:hmsg-collision-resistant (Çakışma direnci)
Bir özet fonksiyonu, verimli algoritmalardan oluşan bir $(\mathrm{Gen}, H)$ ikilisi ile bir $\ell$ polinomudur. $1^\lambda$ girdisinde $\mathrm{Gen}$ bir $s$ anahtarı verir. Sonra $H$, $s$'yi ve bir $x \in \{0,1\}^*$ kelimesini alır ve $H^s(x) \in \{0,1\}^{\ell(\lambda)}$ çıktısını verir. Çakışma oyununda meydan okuyan $s \leftarrow \mathrm{Gen}(1^\lambda)$ çeker ve $s$'yi $\mathcal{A}$ saldırganına verir; saldırgan iki kelime, $x$ ve $x'$ verir. $x \ne x'$ ve $H^s(x) = H^s(x')$ ise kazanır; böyle bir ikili bir çakışmadır. Her verimli saldırgan ihmal edilebilir olasılıkla kazanıyorsa özet fonksiyonunun **çakışma direnci** (collision resistance) vardır. O zaman ona çakışmaya dirençli özet fonksiyonu da deriz.
:::

SHA-256 gibi kullanımdaki fonksiyonların anahtarı yoktur ve çıktıları sabit olarak 256 bittir. Onlar için iddia somuttur: hiç kimse bir çakışma yayımlamadı ve bilinen en iyi yöntem yaklaşık $2^{128}$ hesaplama gerektirir, bu da aşağıdaki genel saldırının maliyetidir. Katz ve Lindell, anahtarlı tanımı ve gerçek fonksiyonlarla ilişkisini ayrıntılı olarak ele alır [@katzlindell2020, Bölüm 6].

Daha zayıf iki özellik de kullanılır. İkinci ters görüntü oyununda saldırgan $s$'yi ve $n$ bitlik, düzgün dağılımlı bir $x$ alır ve $H^s(x') = H^s(x)$ olan bir $x' \ne x$ bulmalıdır. Ters görüntü oyununda $s$'yi ve $n$ bitlik, düzgün dağılımlı bir $x$ için $y = H^s(x)$ değerini alır ve $H^s(x') = y$ olan herhangi bir $x'$ bulmalıdır. İkinci bir ters görüntü bir çakışmadır, bu yüzden çakışma direnci ikinci ters görüntü direncini hemen verir.

Fonksiyon girdisini yeterince, örneğin $n \ge \ell + \lambda$ olacak kadar kısalttığında çakışma direnci ters görüntü direncini de verir. Bir ters görüntü bulucuyu $y = H^s(x)$ üzerinde çalıştırın. Cevabı olan $x'$ yalnızca $y$'ye bağlıdır ve $y$ verildiğinde $x$ girdisi, değeri $y$ olan $n$ bitlik girdilerin $H^{-1}(y)$ kümesi üzerinde düzgün dağılır. Bu yüzden $x' = x$ olasılığı en çok şudur:
$$ \sum_{y} \Pr[H^s(x) = y] \cdot \frac{1}{\lvert H^{-1}(y) \rvert} = \sum_{y} \frac{\lvert H^{-1}(y) \rvert}{2^n} \cdot \frac{1}{\lvert H^{-1}(y) \rvert} \le \frac{2^{\ell}}{2^{n}} \le 2^{-\lambda} , $$
burada toplam, ortaya çıkan $y$ değerleri üzerindendir. Bulucunun $x' \ne x$ olan her başarısı $(x, x')$ çakışmasını verir. İki özellikten hiçbiri değerin girdisini gizlediği anlamına gelmez. @exr:hmsg-half-input, değeri girdinin yarısını gösteren çakışmaya dirençli bir fonksiyon verir.

Üç özelliğin her biri genel bir saldırıya yenilir; bu saldırı her fonksiyon için işler ve fonksiyonu bir kara kutu olarak kullanır. $\ell$ bitlik bir değerin ters görüntüsü için, biri $y$'yi verene kadar girdiler deneyin; her deneme yaklaşık $2^{-\ell}$ olasılıkla başarılı olur, bu yüzden bu yaklaşık $2^{\ell}$ deneme sürer. Bir çakışma çok daha ucuzdur.

## Doğum günü saldırısı

Birbirinden farklı $x_1, x_2, \ldots$ girdilerinin özetini alın ve bir değer ikinci kez gelene kadar $(H^s(x_i), x_i)$ ikililerini değere göre sıralı bir tabloda tutun. Bu aramaya **doğum günü saldırısı** (birthday attack) denir. Fonksiyon rastgele bir fonksiyon gibi davranıyorsa farklı girdilerdeki değerleri bağımsızdır ve düzgün dağılır; deneme sayısını D1'in doğum günü problemi verir.

::: proposition prop:hmsg-birthday-attack (Doğum günü saldırısı)
$y_1, y_2, \ldots$ bağımsız olsun ve $N$ elemanlı bir küme üzerinde düzgün dağılsın; $T$, $y_n$'nin daha önceki bir $y_i$'ye eşit olduğu en küçük $n$ olsun. O zaman her $n \ge 0$ için şunlar geçerlidir:
$$ \Pr[T \le n] \ge 1 - e^{-n(n-1)/(2N)} \quad \text{ve} \quad \Pr[T \le n] \le \frac{n(n-1)}{2N} , $$ {#eq:hmsg-birthday}
ve ortalama deneme sayısı için $\mathrm{E}[T] \le \sqrt{\pi N / 2} + 2$ olur.
:::

::: proof
$T > n$ olayı $y_1, \ldots, y_n$ değerlerinin hepsinin birbirinden farklı olduğunu söyler. @prop:birthday gereğince olasılığı $q_n \le e^{-n(n-1)/(2N)}$'dir, bu da birinci sınırı verir. $T \le n$ olayı $y_1, \ldots, y_n$ arasında eşit bir çift bulunduğunu söyler. Olasılığı en çok eşit çiftlerin sayısının beklenen değeridir, bu da aynı önerme gereğince $\binom{n}{2} / N$'dir. Bu, ikinci sınırı verir.

Ortalama için, değerleri pozitif tam sayılar olan her rastgele değişken için geçerli olan $\mathrm{E}[T] = \sum_{n \ge 0} \Pr[T > n]$ eşitliğini kullanın. Burada $q_0 = q_1 = 1$'dir ve $n(n-1) \ge (n-1)^2$ eşitsizliği $n \ge 1$ için $q_n \le e^{-(n-1)^2/(2N)}$ verir. $j = n - 1$ ile şu elde edilir:
$$ \mathrm{E}[T] \le 1 + \sum_{j \ge 0} e^{-j^2/(2N)} \le 1 + 1 + \int_0^\infty e^{-u^2/(2N)}\, du = 2 + \sqrt{\pi N / 2} , $$
çünkü $j \ge 1$ için terimler en çok, azalan $e^{-u^2/(2N)}$ fonksiyonunun $[j - 1, j]$ üzerindeki integrali kadardır.
:::

Daha ince bir hesap $\mathrm{E}[T] = \sqrt{\pi N / 2} + 2/3 + O(N^{-1/2})$ verir [@flajolet2009, Örnek II.10]. Demek ki saldırı ortalama yaklaşık $\sqrt{\pi/2}\,\sqrt{N} \approx 1.2533 \sqrt{N}$ deneme gerektirir ve @eq:hmsg-birthday içindeki birinci sınır gereğince $\sqrt{2 \ln 2}\,\sqrt{N} + 1 \approx 1.1774 \sqrt{N} + 1$ denemeden sonra en az $1/2$ olasılıkla başarılı olur. İkinci sınır, daha az denemenin pek işe yaramadığını söyler: $2^{\ell/2 - 10}$ deneme, $\ell$ bitlik rastgele bir fonksiyonun bir çakışmasını $2^{-21}$'in altında bir olasılıkla bulur.

32 bit için $N = 2^{32}$ ve $\sqrt{\pi N / 2} = 82137.2$'dir. Kesin ortalama $\sum_n q_n$, $82137.86$'dır ve bir çakışmanın olasılığı $77\,164$ denemede $1/2$'yi geçer. @fig:hmsg-birthday eğrinin tamamını gösterir. SHA-256 için saldırı yaklaşık $1.25 \cdot 2^{128}$ hesaplama gerektirir, bunu da kimse gerçekleştiremez.

::: figure fig:hmsg-birthday {fig=c9-hmsg-birthday width=0.9}
32 bitlik, düzgün dağılımlı $n$ değer arasında bir çakışma olması olasılığı. $n = 77\,164$'te $1/2$'yi geçer ve ortalama deneme sayısı $82\,138$'dir. Kesikli eğri, @eq:hmsg-birthday içindeki $n(n-1)/(2N)$ üst sınırıdır.
:::

Önerme düzgün dağılımlı değerler varsayar. Gerçek bir fonksiyon bazı değerleri diğerlerinden daha sık alabilir, ama bu yalnızca çakışmaların daha erken gelmesini sağlar. $p_y$, $y$ değerinin olasılığı olsun. Bir deneme çifti için eşit değerlerin olasılığı $\sum_y p_y^2$'dir. Cauchy-Schwarz eşitsizliği gereğince bu en az $1/N$'dir ve eşitlik ancak ve ancak değerler düzgün dağılımlı ise geçerlidir.

::: pitfall pit:hmsg-half-bits (Bitlerin yarısı)
$\ell$ bitlik bir özet, çakışmalara $2^{\ell}$ adıma kadar değil, yalnızca yaklaşık $2^{\ell/2}$ adıma kadar direnir. MD5 gibi 128 bitlik bir fonksiyon, kendine ait hiçbir zayıflığı olmasa bile, çakışmalara karşı en çok 64 bit güvenlik verir. $2^{64}$ hesaplama ise bugün erişilebilirdir: Kısım 4.5'teki SHA-1 çakışması yaklaşık $2^{63}$ hesaplama sürdü [@stevens2017]. Yeni sistemler için olan fonksiyonların çıktılarının 256 bit ya da daha uzun olmasının nedeni budur. @exr:hmsg-birthday-160, 160 bit için sayıları hesaplar.
:::

## Az bellekle çakışmalar

Doğum günü saldırısının tablosunda yaklaşık $\sqrt{N}$ kayıt vardır. 160 bitlik bir özet için, yani $N = 2^{160}$ iken, saldırı yaklaşık $2^{80}$ hesaplama yapar ve yaklaşık $2^{80}$ kayıt saklar. Hesaplamaları birçok makine paylaşabilir, ama kimsenin o kadar belleği yoktur. T1'in sayıları çarpanlara ayırmak için kullandığı Pollard'ın rho yöntemi (@alg:prt-pollard-rho), saklanan iki değerle bir çakışma bulur.

Özet fonksiyonunu $\ell$ bitlik girdilere kısıtlayın; böylece sonlu bir kümeden kendisine giden bir $f$ dönüşümü olur. Bir $x_0$ başlangıcından $x_{i+1} = f(x_i)$ dizisini izleyin. Küme sonlu olduğu için bir değer yinelenir. $x_t$, yeniden gelen ilk değer olsun ve $x_{t+c} = x_t$ eşitliğini sağlayan en küçük $c \ge 1$ alınsın. O zaman $x_0, \ldots, x_{t-1}$ bir kuyruk, $x_t, \ldots, x_{t+c-1}$ bir döngüdür ve dizinin resmi Yunan harfi $\rho$'ya benzer (@fig:hmsg-rho). $t \ge 1$ ise $x_t$ noktasının iki farklı öncülü vardır: kuyruktaki $x_{t-1}$ ve döngüdeki $x_{t+c-1}$. Bunlar bir çakışma oluşturur, çünkü $f(x_{t-1}) = x_t = x_{t+c} = f(x_{t+c-1})$ olur.

::: figure fig:hmsg-rho {fig=c9-hmsg-rho width=0.95}
$x$'i, $x$'in üç onaltılık basamağının SHA-256 değerinin ilk 12 bitine gönderen $f$ dönüşümü için, $x_0 = \mathtt{000}$'dan başlayan $x_{i+1} = f(x_i)$ dizisi. Kuyrukta 34 nokta, döngüde 7 nokta vardır. Kuyruğun son noktası $x_{33} = \mathtt{b56}$ ile döngünün son noktası $x_{40} = \mathtt{5b1}$, ikisi de $x_{34} = \mathtt{497}$'ye gider.
:::

Floyd'un fikri $x_i = x_{2i}$ olan bir $i$ indisi bulur ve yalnızca iki değer saklar (@prop:prt-rho-birthday). $x_i = x_{2i}$ olduğu için $x_i$ noktası döngüdedir ve $c$, $i$'yi böler; bu yüzden $i \ge t$ olur ve her $a \ge t$ için $x_a = x_{a+i}$ olur. $a < t$ için iki nokta farklıdır, çünkü $x_a$ kuyrukta, $x_{a+i}$ döngüdedir. İkinci bir yürüyüş, kuyruğun döngüyle buluştuğu noktaya ulaşmak için bunu kullanır.

::: algorithm alg:hmsg-rho-collision (Çakışma için rho yöntemi)
1. sonlu bir kümeden kendisine giden bir $f$ dönüşümü ve bir $x_0$ başlangıcı verilsin; $x = f(x_0)$ ve $y = f(f(x_0))$ olsun
2. $x \ne y$ olduğu sürece: $x$'in yerine $f(x)$, $y$'nin yerine $f(f(y))$ koyun
3. $x = x_0$ olsun
4. $f(x) \ne f(y)$ olduğu sürece: $x$'in yerine $f(x)$, $y$'nin yerine $f(y)$ koyun
5. $x \ne y$ ise $(x, y)$ çakışmasını döndürün, değilse “başarısız” döndürün ve sonra başka bir başlangıç deneyin
:::

Adım 2'nin sonunda, yukarıdaki gibi bir $i$ indisi için $x = x_i$ ve $y = x_{2i}$'dir. Adım 4'te $x = x_j$ ve $y = x_{j+i}$'dir, bu yüzden bu adım $x_{j+1} = x_{j+1+i}$ olan ilk $j$'de, yani $t \ge 1$ iken $j + 1 = t$ olduğunda durur. O zaman $x = x_{t-1}$ kuyrukta, $y = x_{t-1+i}$ döngüdedir, farklıdırlar ve ikisi de $x_t$'ye gider. $t = 0$ ise başlangıç döngüdedir, adım 4 hemen $x = y = x_0$ ile durur ve yöntem başarısız olur. Adım 2, $f$'nin üçer hesaplamasıyla $i \le t + c$ tur, adım 4 ise ikişer hesaplamayla $t$ tur yapar. Rastgele bir dönüşüm için $t + c$, ilk yinelenmeden önceki farklı değerlerin sayısıdır, yani @prop:hmsg-birthday-attack dilinde $T - 1$'dir; bu yüzden yöntem ortalama en çok yaklaşık $5 \cdot 1.25 \sqrt{N}$ hesaplama yapar. Doğum günü saldırısının birkaç katı kadar süre ve neredeyse hiç bellek gerektirmez.

```go file=examples/C9/hashing/rho.go region=rho-collision
// RhoCollision looks for a collision of a map f of a finite set to itself by
// the rho method from the start x0, and it stores two values only. It returns
// two different inputs with the same value, or false when x0 lies on a cycle.
func RhoCollision(f func(uint64) uint64, x0 uint64) (uint64, uint64, bool) {
    x, y := f(x0), f(f(x0))
    for x != y { // x = x_i and y = x_2i
        x, y = f(x), f(f(y))
    }
    x = x0 // from now on x = x_j and y = x_(j+i)
    for {
        fx, fy := f(x), f(y)
        if fx == fy {
            return x, y, x != y
        }
        x, y = fx, fy
    }
}
```

::: example ex:hmsg-rho-sha256 (SHA-256'nın 32 bitinin bir çakışması)
$f(x)$, $x$'in küçük harfle yazılan sekiz onaltılık basamağının SHA-256 değerinin ilk 32 biti olsun; bu, 32 bitlik kelimelerden kendilerine bir dönüşümdür. $x_0 = \mathtt{00000000}$'dan başlayan dizinin $t = 8368$ noktalı bir kuyruğu ve $c = 18\,781$ noktalı bir döngüsü vardır. Floyd'un adım 2'deki yürüyüşü $i = 18\,781$'de buluşur; bu, $c$'nin en az $t$ olan en küçük katıdır. Sonra adım 4, $8368$ tur yapar ve şunları döndürür:
$$ x = \mathtt{6b7690d5}, \qquad y = \mathtt{7dab59cd} . $$
Gerçekten de `6b7690d5` metninin SHA-256 değeri `933d034c1dfcc935` ile, `7dab59cd` metninin SHA-256 değeri `933d034cd55c9047` ile başlar: ilk 32 bit aynıdır. Arama SHA-256'nın $3 \cdot 18\,781 + 2 \cdot 8368 = 73\,079$ hesaplamasını yaptı ve iki kelime sakladı. Bu başlangıç şanslıydı, çünkü $t + c$'nin ortalaması yaklaşık $82\,137$'dir. Aynı fonksiyona yapılan doğum günü saldırısı yaklaşık $82\,000$ kelime saklar.
:::

Aynı yöntem, tam SHA-256'nın bir çakışmasını yaklaşık $2^{131}$ hesaplamadan sonra bulurdu; demek ki onu koruyan bellek değil, süredir. Kısa özetlerin çakışmaları için yapılan gerçek aramalar, rho yönteminin varyantlarını aynı anda birçok işlemcide çalıştırır. @exr:hmsg-multicollision içindeki çoklu çakışmalar doğum günü saldırısını tekrarlar, @exr:hmsg-compute ise bir tabloyla 32 bitlik ilk çakışmayı ister.

::: check chk:hmsg-collisions
1. Doğum günü saldırısı 64 bitlik bir özet için ortalama yaklaşık kaç hesaplama gerektirir, bir ters görüntü yaklaşık kaç hesaplama gerektirir?
2. $x_0$ başlangıcı döngüde olduğunda @alg:hmsg-rho-collision neden başarısız olur?
3. Çıktı uzunluğu $\ell(\lambda) = \lceil 2 \log_2 \lambda \rceil$ olan bir özet fonksiyonunun hiçbir zaman çakışmaya dirençli olmadığını gösterin.
:::
