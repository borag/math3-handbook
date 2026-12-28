---
title: Yakınsaklık yarıçapı
source: content/D2-combinatorics/11-coefficient-asymptotics/02-acf-radius.md
source_hash: "1aea0d46"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Büyüme hızı ve yarıçap {#sec:acf-radius-link link=N1}

Bu kısım bölümü N1'deki [[power-series|kuvvet serilerine]] bağlar ve bölümün temel kısımları bu kısımdan yalnızca teorem ifadelerini kullanır. D1'deki $A(x) = \sum a_n x^n$ formal kuvvet serisinin bir noktada değeri yoktur. Katsayıları çok hızlı büyümüyorsa seri küçük karmaşık $z$ değerleri için yakınsar ve $A(z)$ bir fonksiyon olur. N1, serinin nerede yakınsadığını [[radius-of-convergence|yakınsaklık yarıçapı]] ve [[limit-superior|üst limit]] ile bulmuştu. @def:acf-growth-rate içindeki dille, $(a_n)$ dizisinin büyüme hızı $K$, $\limsup \lvert a_n \rvert^{1/n}$ değeridir ve N1'deki @thm:cauchy-hadamard şu biçimi alır.

::: theorem thm:acf-growth-radius (Büyüme hızı ve yarıçap) {lean="none: this library has it only for real sequences and a finite growth rate"}
$(a_n)$ dizisinin üstel büyüme hızı $K$ olsun. O zaman $\sum a_n z^n$ serisi, $\lvert z \rvert < 1/K$ olan karmaşık sayılar için mutlak yakınsar ve $\lvert z \rvert > 1/K$ için ıraksar. Burada $1/0 = \infty$ ve $1/\infty = 0$ alınır. Yani serinin yakınsaklık yarıçapı $R = 1/K$ olur.
:::

::: proof
@thm:cauchy-hadamard için verilen ispat karmaşık $z$ için değişmeden çalışır. $\lvert z \rvert < 1/K$ olsun ve $K \lvert z \rvert < q < 1$ olacak şekilde bir $q$ seçin. O zaman $\varepsilon = q/\lvert z \rvert - K > 0$ olur ve @def:acf-growth-rate tanımının 1. koşulu, yeterince büyük $n$ için $\lvert a_n z^n \rvert \le q^n$ verir. Böylece seri, $\sum q^n$ ile karşılaştırılarak mutlak yakınsar. $\lvert z \rvert > 1/K$ olsun. O zaman 2. koşul, sonsuz sayıda $n$ için $\lvert a_n z^n \rvert \ge 1$ verir, terimler 0'a yakınsamaz ve seri ıraksar.
:::

Demek ki büyüme hızı ve yarıçap aynı bilgidir: $K = 1/R$. $R > 0$ olan bir sayım en çok üstel hızla büyür ve üreteç fonksiyonu $\lvert z \rvert < R$ açık diski üzerinde bir fonksiyondur. Disk içinde D1'deki formal serilerle yapılan işlemler, fonksiyonlarla yapılan işlemlerle uyuşur. Toplam, çarpım, $A(0) \ne 0$ olan bir seriye bölme ve $B(0) = 0$ iken $A(B(z))$ bileşkesi iki tarafta da katsayı katsayı hesaplanır ve seriler, iki çarpanın da yakınsadığı yerde mutlak yakınsar. Örneğin Bölüm 8'deki $1/(2 - e^x)$ formal serisi, 0 yakınında $1/(2 - e^z)$ fonksiyonudur.

## En yakın tekillik

Yarıçap, 0'dan en yakın tekilliğe olan uzaklıktır. Kesin ifade için karmaşık analizin analitik fonksiyonları gerekir ve bunları N5 cildi geliştirir. Karmaşık değişkenli bir $f$ fonksiyonu, $U$ açık kümesinin her noktasında karmaşık türevi varsa $U$ üzerinde analitiktir. Analitik fonksiyonların toplamı, çarpımı, paydası sıfırdan farklı oranları ve bileşkeleri analitiktir. $e^z$, $\sin z$ ve polinomlar da öyledir. N5'ten iki olguyu ispatsız kullanıyoruz.

1. Yarıçapı $R > 0$ olan bir kuvvet serisi, $\lvert z \rvert < R$ diski üzerinde analitiktir.
2. $f$, $\lvert z \rvert < \rho$ diski üzerinde analitikse, 0'daki Taylor serisi bütün disk üzerinde $f$'ye yakınsar. Yani yarıçapı en az $\rho$'dur.

İkinci olgu şaşırtıcıdır. $1/(1 + x^2)$ fonksiyonunun 0'daki Taylor serisinin yarıçapı 1'dir, oysa fonksiyon gerçek doğru üzerinde pürüzsüzdür. Bunun nedeni, fonksiyonun tanımlı olmadığı $\pm i$ noktalarıdır. Gerçek fonksiyonlar için böyle bir kural yoktur. Analitik fonksiyonlarda yakınsaklık diski, $f$'nin analitik bir fonksiyon olarak tanımlanamadığı bir noktaya rastlayana kadar büyür. Bu yüzden $A(z)$, $\lvert z \rvert < \rho$ için analitikse ve daha büyük hiçbir disk üzerinde analitik bir fonksiyona genişletilemiyorsa $R = \rho$ olur ve katsayıların büyüme hızı $1/\rho$ olur. $1/(2 - e^z)$ fonksiyonu, $e^z = 2$ olan noktalar dışında analitiktir. Bu noktalar @fig:acf-opening içindeki $\log 2 + 2\pi i k$ noktalarıdır ve en yakını $\log 2$'dir. Böylece sıralı küme bölüntülerinde $a_n / n!$ için büyüme hızı $1/\log 2 \approx 1.4427$ olur.

Katsayıları negatif olmayan bir seride, en yakın tekilliklerden birini bulmak için gerçek eksen yeter.

::: theorem thm:acf-pringsheim (Vivanti ve Pringsheim) {lean="none: not in Mathlib; needs the Taylor expansion of the sum at an inner point"}
Her $n$ için $a_n \ge 0$ olsun ve $\sum a_n z^n$ serisinin yarıçapı $R$ olsun, öyle ki $0 < R < \infty$. O zaman $A(z)$ fonksiyonu, $z = R$ noktası çevresindeki hiçbir disk üzerinde analitik bir fonksiyona genişletilemez.
:::

Teoremi ispatsız veriyoruz. G. Vivanti ve A. Pringsheim onu 1890'larda buldu ve [@flajolet2009, Kısım IV.3] bir ispat içerir. Fikir şudur: katsayılar negatif olmadığında $\lvert A(z) \rvert \le A(\lvert z \rvert)$ olur, bu yüzden pozitif gerçek nokta her çemberin en kötü noktasıdır. Bir sayım için teorem, önce pozitif gerçek eksene bakılması gerektiğini söyler: $0 < r < \rho$ için $A(r)$ sonluysa ve $r \to \rho$ iken sonsuza ıraksıyorsa $R = \rho$ olur. Catalan serisi $(1 - \sqrt{1 - 4z})/(2z)$, $r = 1/4$ noktasında 2 değerini alır ve bu sonludur. Ama karekök, $1/4$'ün ötesine analitik bir fonksiyon olarak genişletilemez ve $R = 1/4$ olur.

Teorem, $\lvert z \rvert = R$ çemberi üzerinde başka tekillikleri dışlamaz. $1/(1 - z^2)$ serisinin $1$ ve $-1$ noktalarında iki tekilliği vardır ve katsayıları $1, 0, 1, 0, \dots$ bunun etkisini gösterir: çember üzerindeki tekillikler birbiriyle girişim yapar ve katsayılar salınır. Bu yüzden sonraki kısımlar, katsayıları pozitif olan sayımlar için bile karmaşık düzleme ihtiyaç duyar.

::: check chk:acf-radius-link
1. $\sum C_n z^n$ ve $\sum z^n / n!$ serilerinin yarıçapını katsayıların büyüme hızlarından bulun.
2. $1/(1 - z - z^2)$ fonksiyonu nerede analitik değildir? Yarıçapını bulun ve Fibonacci sayılarının büyüme hızıyla kontrol edin.
3. $\exp\bigl(z/(1 - z)\bigr)$ serisinin yarıçapını @thm:acf-pringsheim ile bulun.
:::
