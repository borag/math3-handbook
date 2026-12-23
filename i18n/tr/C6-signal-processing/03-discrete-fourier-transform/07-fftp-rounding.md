---
title: "Yuvarlama hataları"
source: content/C6-signal-processing/03-discrete-fourier-transform/07-fftp-rounding.md
source_hash: "e7deea27"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2^{20}$ uzunluğunda bir dönüşüm, kayan noktalı aritmetikte $10^8$ dolayında işlem yapar ve neredeyse her biri yuvarlar. Hatalar geriye hiçbir şey kalmayana kadar büyür mü? Hayır: bağıl hata yalnızca aşama sayısı $\log_2 N$ gibi büyür.

C3'ün modelini (@lem:bks-gamma-rules) kullanıyoruz. Her gerçek işlem, kesin sonucun, $\lvert \delta \rvert \le u$ olmak üzere $1 + \delta$ katını döndürür; burada $u$ [[unit-roundoff|birim yuvarlama]]dır ve $\gamma_n = \frac{nu}{1 - nu}$'dur. Hiçbir şey taşmaz ya da alttan taşmaz. Döndürme çarpanları da hesaplanır ve ne kadar iyi hesaplandıklarını söylememiz gerekir. Kesin bir $w$ çarpanının hesaplanan $\hat w$ hâlinin her zaman $\lvert \hat w - w \rvert \le \mu$ koşulunu sağladığını varsayıyoruz. Gerçek ve sanal kısım, doğru yuvarlanmış kesin kısımlarsa $\mu = u$ alınabilir.

::: theorem thm:fftp-rounding (2 tabanlı dönüşümün hatası) {lean="none: Mathlib has no model of floating point arithmetic with unit roundoff, so the error bound for the radix-2 transform has no statement there"}
$N = 2^t$ ve $2u < 1$ olsun; $\hat X$, $x$'in bu aritmetikte, hatası en çok $\mu$ olan döndürme çarpanlarıyla hesaplanan 2 tabanlı dönüşümünün sonucu olsun. Şunu alın:
$$ \eta = (1 + \mu)(1 + \sqrt2\, \gamma_2)(1 + u) - 1 . $$ {#eq:fftp-eta}
$t\eta < 1$ ise şu geçerlidir:
$$ \lVert \hat X - X \rVert_2 \le \big( (1 + \eta)^t - 1 \big)\, \lVert X \rVert_2 \le \frac{t \eta}{1 - t\eta}\, \lVert X \rVert_2 . $$ {#eq:fftp-round}
$\mu = u$ için $\eta \approx (2 + 2\sqrt2)\, u \approx 4.83\, u$'dur. Demek ki bağıl hata en çok yaklaşık $4.83\, u \log_2 N$'dir.
:::

::: proof
@thm:fagr-fft gereğince dönüşüm $x$'in elemanlarını sıralar ve sonra $t$ aşamadan geçer. Her aşama, $\lvert w \rvert = 1$ olan $\frac N2$ [[butterfly-operation|kelebek]]ten, yani $(a, b) \mapsto (a + wb, a - wb)$ işleminden oluşan bir kümedir ve her sayı bunlardan yalnız birine girer. Şu geçerlidir:
$$ \lvert a + wb \rvert^2 + \lvert a - wb \rvert^2 = 2 \lvert a \rvert^2 + 2 \lvert b \rvert^2 , $$ {#eq:fftp-butterfly}
dolayısıyla bir aşama, üniter bir dönüşümün $\sqrt2$ katıdır.

*Bir çarpma.* $\hat w = c + is$ ve $b = f + ig$ olsun. $\hat w b$'nin hesaplanan gerçek kısmı, $\lvert \theta \rvert, \lvert \theta' \rvert \le \gamma_2$ olmak üzere $cf(1 + \theta) - sg(1 + \theta')$'dür; yuvarlamalardan biri çarpma, biri toplama içindir. Sanal kısım benzerdir. Demek ki iki hata en çok $\gamma_2 (\lvert cf \rvert + \lvert sg \rvert)$ ve $\gamma_2 (\lvert cg \rvert + \lvert sf \rvert)$'dir. İki sınırın karelerinin toplamı için şu geçerlidir:
$$ \gamma_2^2 \big( (c^2 + s^2)(f^2 + g^2) + 4 \lvert cfsg \rvert \big) \le 2 \gamma_2^2\, \lvert \hat w \rvert^2 \lvert b \rvert^2 , $$
çünkü $2 \lvert cs \rvert \le c^2 + s^2$ ve $2 \lvert fg \rvert \le f^2 + g^2$'dir. Demek ki hesaplanan $q$ çarpımı $\lvert q - \hat w b \rvert \le \sqrt2\, \gamma_2 (1 + \mu) \lvert b \rvert$ koşulunu sağlar. $\lvert \hat w b - wb \rvert \le \mu \lvert b \rvert$ ile birlikte, $1 + \zeta = (1 + \mu)(1 + \sqrt2\, \gamma_2)$ olmak üzere $\lvert q - wb \rvert \le \zeta \lvert b \rvert$ elde ederiz.

*Bir kelebek.* $(a + q, a - q)$ çiftinin $(a + wb, a - wb)$'den farkı $(q - wb)(1, -1)$'dir ve bunun normu $\sqrt2\, \lvert q - wb \rvert \le \sqrt2\, \zeta\, \lVert (a, b) \rVert$'dir. İki karmaşık toplam her gerçek bileşende yuvarlanır ve bu, çifti en çok normunun $u$ katı kadar değiştirir. Bu norm $\sqrt2\, \lVert (a, q) \rVert \le \sqrt2\, (1 + \zeta) \lVert (a, b) \rVert$'dir. Kelebeğin toplam hatası en çok $\sqrt2\, (\zeta + u(1 + \zeta)) \lVert (a, b) \rVert = \sqrt2\, \eta\, \lVert (a, b) \rVert$'dir.

*Bütün aşamalar.* $v_s$, $s$ aşama sonraki kesin vektör, $\hat v_s$ de hesaplanan vektör olsun. $\hat v_{s-1} - v_{s-1}$'e uygulanan kesin aşama, normunu $\sqrt2$ ile çarpar. Kelebekler üzerinden toplayınca, aşamanın yeni hatası en çok $\sqrt2\, \eta\, \lVert \hat v_{s-1} \rVert$'dir. $\lVert v_s \rVert = \sqrt2\, \lVert v_{s-1} \rVert$ olduğundan $\varepsilon_s = \lVert \hat v_s - v_s \rVert / \lVert v_s \rVert$ bağıl hataları şunu sağlar:
$$ \varepsilon_s \le \varepsilon_{s-1} + \eta (1 + \varepsilon_{s-1}) , \qquad \text{dolayısıyla} \qquad 1 + \varepsilon_s \le (1 + \eta)(1 + \varepsilon_{s-1}) . $$
$\varepsilon_0 = 0$ ile bu, $1 + \varepsilon_t \le (1 + \eta)^t \le e^{t\eta} \le \frac{1}{1 - t\eta}$ verir. ($x = 0$ için her şey $0$'dır.)
:::

Büyüme yavaştır, çünkü her sayı yalnızca $t$ aşamadan geçer ve üniter bir dönüşüm, zaten var olan hataları büyütmez. Yalın biçimiyle @eq:fftp-dft toplamında $N$ toplamalık zincirler vardır ve aynı türden bir sınır, $\log_2 N$'nin yerinde $N$ içerir.

Tek duyarlıkta $u = 2^{-24}$'tür. $N = 2^{16}$ için sınır $4.6 \cdot 10^{-6}$'dır. [@higham2002, Bölüm 24] içindeki ispat hataları başka bir yolla gruplar; $\mu = u$ için $2 + 2\sqrt2$'nin yerinde $1 + 4\sqrt2$ vardır ve sınır $6.3 \cdot 10^{-6}$ olur. @fig:fftp-rounding, bunu rastgele karmaşık sinyaller için ölçülen hatalarla karşılaştırır. Ölçülen hatalar bunun yaklaşık otuzda biridir, $N = 2^{16}$'da $1.6 \cdot 10^{-7}$'dir, çünkü farklı işaretli hatalar birbirini götürür. Çift duyarlıkta, $2^{20}$ uzunluğundaki bir dönüşümün bağıl hatası en çok $1.07 \cdot 10^{-14}$'tür.

::: figure fig:fftp-rounding {fig=c6-fftp-rounding width=0.95}
Tek duyarlıkta 2 tabanlı dönüşümün, her uzunluktan yalnız bir rastgele karmaşık sinyal için, 2-normundaki bağıl hatası (noktalar). Düz çizgi, $\mu = u$ ile @eq:fftp-round sınırıdır. Kesikli çizgi $u \log_2 N$, noktalı çizgi $u$'dur. İki eksen de logaritmiktir.
:::

Teorem, tek tek her elemanın değil, vektörün bütününün doğru olduğunu söyler. Öbürlerinden çok daha küçük olan bir $X[k]$ elemanının bağıl hatası büyük olabilir. Spektrumun bütününün normuna göre $-140$ dB'nin çok altındaki bir ton, bağıl büyüklüğü $10^{-7}$ olan hataların içinde kaybolabilir.

::: pitfall pit:fftp-twiddle-recursion (Yinelenen çarpmalarla döndürme çarpanları)
$w^{k+1} = w^k \cdot w$ hesaplamak ve sinüs ile kosinüs çağrılarından tasarruf etmek çekicidir. O zaman $\mu$ hatası $k$ ile, en kötü durumda $ku$ gibi büyür. @eq:fftp-eta $\mu$'yü bütünüyle içerdiğinden, $\frac N2$'ye kadar olan $k$'ler için bu, sınırı yok eder. Her çarpanı kendi başına ya da $\log_2 k$ mertebesinde çarpma yapan formüllerle hesaplayın.
:::

::: check chk:fftp-rounding
1. $N = 2^{10}$'dan $N = 2^{20}$'ye geçince sınır kaç katına çıkar?
2. Ters dönüşüm, eşlenik çarpanlarla ve $N$'ye bir bölmeyle aynı algoritmadır. Bir dönüşümün ardından tersinin bağıl hatasını, $u$'ya göre birinci mertebede sınırlayın.
3. $x[n] = e^{2\pi i n/N}$ sinyalinin dönüşümü 1. kutuda $N$, başka yerde $0$'dır. Program, $N = 2^{16}$ ile tek duyarlıkta, 5. kutuda $4 \cdot 10^{-4}$ modülünü yazdırıyor. Bu, teoremle çelişir mi?
:::
