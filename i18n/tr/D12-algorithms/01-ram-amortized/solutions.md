---
title: Çözümler
source: content/D12-algorithms/01-ram-amortized/solutions.md
source_hash: "32e9f32c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:amz-ram
1. Her geçiş artık 5 adım tutar: adres, okuma, toplama, $i$'nin artırılması ve test. Başlangıçtaki 2 adımla birlikte toplam $5n + 2$ adım tutar. Döngü sonda $i \le n$ koşulunu bir kez daha test ederse $5n + 3$ adım tutar. İkisi de $\Theta(n)$'dir.
2. $a[i]$ öğesi, her biri 2 kelimelik $i - 1$ öğeden sonra gelir, bu yüzden $b + 2(i - 1)$ adresinde başlar.
3. Bir kelime $2^w = n$ değerinden küçük bir sayı tutar. $k$ kez kare aldıktan sonra $x = 2^{2^k}$ olur ve bu yalnızca $2^k < w$ iken sığar, yani $\log_2 w = \log_2 \log_2 n$ adımdan daha az adım için. Daha büyük bir çarpım parçalar hâlinde hesaplanmalıdır.
:::

::: answer chk:amz-invariants
1. Döngü 12 geçişten ve 7 yer değiştirmeden sonra R R R R W W W W W B B B ile biter. Kırmızı bayraklar için 4 yer değiştirme vardır, bunlardan biri bir bayrağın kendisiyle yer değiştirmesidir. Mavi bayraklar için 3 yer değiştirme vardır.
2. $V = j - i + 1$. Bir geçişten önce $i < j$ olduğu için $V \geq 2$ olur ve geçişten sonra $V \geq 0$ olur. Her geçiş $V$'yi 2 ya da 1 azaltır. Böylece döngü en çok $n + 1$ geçiş yapar.
3. Tümevarım varsayımı yalnızca daha küçük üsler için geçerlidir, bu yüzden çağrı daha küçük bir üsle yapılmalıdır. $n = 0$ için $\lfloor 0/2 \rfloor = 0$ daha küçük değildir ve algoritma orada çağrı yapmadan 1 döndürür.
:::

::: answer chk:amz-analysis
1. $1/2$ olasılıkla arama ortalama $(n+1)/2$ karşılaştırma yapar, aksi hâlde $n$ karşılaştırma yapar. Ortalama $(n+1)/4 + n/2 = (3n + 1)/4$ olur.
2. $\sqrt{x}$ fonksiyonu $[0, n]$ üzerinde artandır ve $\int_0^n \sqrt{x}\,dx = \frac{2}{3} n^{3/2}$. Böylece $\frac{2}{3} n^{3/2} \le \sum_{k=1}^{n} \sqrt{k} \le \frac{2}{3} n^{3/2} + \sqrt{n}$ olur. Üst sınır, 0'dan $n - 1$'e kadar olan toplama son terim $\sqrt{n}$'yi ekler.
3. Evet, çünkü $2^n / 3^n = (2/3)^n \to 0$. Hayır: @prop:amz-log-factorial gereğince $\log_2 n! / (n \log_2 n) \to 1$.
:::

::: answer chk:amz-aggregate
1. 0'dan 100'e kadar 100 artırma vardır ve $s(100) = 3$. Bu yüzden $2 \cdot 100 - 3 = 197$ bit çevirirler.
2. İkinci multipop 5 öğe bulduğu için maliyet $6 + 4 + 3 + 5 = 18$ olur. 12 işlem vardır ve sınır $2 \cdot 12 = 24$'tür.
3. Kapasite 128'dir, yani 2'nin 100'e eşit ya da ondan büyük en küçük kuvvetidir. Kopyalanan öğeler $1 + 2 + 4 + \dots + 64 = 127$ tanedir.
:::

::: answer chk:amz-accounting
1. Bir ekleme $n$'ye 1 ekler, bu yüzden $2n - c$ 2 artar ve değişmez için 2 kredi daha gerekir. Başka bir deyişle, son büyütmeden bu yana yapılan $c/2$ ekleme, eski öğeler de dâhil, $c$ öğenin tamamının kopyalanması için ödeme yapmalıdır.
2. Yığıtları alttan üste doğru yazın. Kuyruğa ekleme işlemlerinden sonra $\mathit{In} = 1, 2, 3$ olur, maliyet 3'tür. İlk çıkarma üçünü de taşır, böylece $\mathit{Out} = 3, 2, 1$ olur ve 1'i çeker, maliyet 7'dir. İkinci çıkarma 2'yi çeker, maliyet 1'dir. Sonra $\mathit{In} = 4, 5$ olur, maliyet 2'dir. Sonraki çıkarma 3'ü çeker, maliyet 1'dir. Bir sonraki 4 ve 5'i taşır ve 4'ü çeker, maliyet 5'tir. Sonuncusu 5'i çeker, maliyet 1'dir. Toplam 20'dir ve bu $3e + d = 15 + 5$ eder.
3. $\mathit{In}$ içindeki daha yeni öğeler, $\mathit{Out}$ içindeki daha eski öğelerin üstüne düşer. Örneğin 1 ve 2'yi kuyruğa ekleyin, 1'i döndüren bir çıkarma yapın ve 3'ü ekleyin. Sonraki çıkarma 3'ü 2'nin üstüne taşır ve 2 yerine 3'ü döndürür.
:::

::: answer chk:amz-potential
1. @thm:amz-potential-method ispatı, toplamdan $\Phi(D_0)$'ı atmak için $\Phi(D_0) = 0$ koşulunu kullanır. $2^k - 1$ ile başlayan bir sayacın $\Phi(D_0) = k$ değeri vardır ve ilk artırması $k + 1$ maliyetlidir. Bu durumda $m$ artırma $2m + k - \Phi(D_m)$ maliyetlidir ve bu değer $2m$'yi aşabilir.
2. Değerler $\max(2, -1) = 2$, $\max(0, 0) = 0$, $\max(-2, 1) = 1$ ve $\max(-4, 2) = 2$'dir.
3. Hayır. $\Phi = c - n$ başlangıçta 0'dır ve sonra en az 0'dır. Ama kapasitesi $c$ olan dolu bir bloğa ekleme $1 + c$ maliyetlidir ve $\Phi$'yi 0'dan $c - 1$'e çıkarır, bu yüzden amortize maliyeti $2c$'dir. Bloğu yarıya indiren bir silme sorun çıkarmaz: amortize maliyeti $2 + n' - c/2 < 2$'dir.
:::

::: answer chk:amz-expected
1. Rekorlar 2, 7 ve 8'dir. Sayı 3'tür.
2. $H_4 = 1 + 1/2 + 1/3 + 1/4 = 25/12$. 4 rekoru olan tek sıralama 1 2 3 4'tür. 1 rekoru olan sıralamalar 4 ile başlayan 6 sıralamadır.
3. Listeyi karıştıran firmanın beklenen maliyeti yine $n c_i + c_h H_n$'dir. Adayları ajansın sırasıyla görüşen firma $n$ adayın hepsini işe alır, bu yüzden onun ortalama durum sınırı geçerli değildir.
:::

## Alıştırmalar

::: solution exr:amz-count-steps
1. İç satır $1 + 2 + \dots + n = n(n+1)/2$ kez çalışır.
2. Her geçiş $i$'yi yarıya böler, bu yüzden döngü $i \geq 2$ iken çalışır ve $t$ geçişten sonra $i$ değeri $\lfloor n/2^t \rfloor$ olur. Döngü $\lfloor \log_2 n \rfloor$ geçiş yapar.
3. Her $i$ için iç döngü $\lfloor n/i \rfloor$ kez çalışır. $\sum_{i=1}^{n} \lfloor n/i \rfloor$ toplamı $n H_n - n$ ile $n H_n$ arasındadır, dolayısıyla @prop:harmonic-log gereğince $\Theta(n \log n)$'dir. $n = 10$ için toplam 27'dir.
:::

::: solution exr:amz-find-invariant
1. $i$ ile yapılan geçişten önce $m = \max(a[1], \dots, a[i-1])$ olur. Sonda $m$, $a[1..n]$ içindeki en büyük öğedir.
2. $p = 2^i$. Döngü durduğunda $i = n$ olur, bu yüzden $p = 2^n$.
3. $a = qb + r$ ve $r \geq 0$. Döngü durduğunda ayrıca $r < b$ olur, bu yüzden $q = \lfloor a/b \rfloor$ ve $r = a \bmod b$. Varyant $r$'dir.
:::

::: solution exr:amz-increments-by-hand
1. Çevirmeler 1, 2, 1, 3, 1, 2, 1, 4 şeklinde devam eder ve 31'den 32'ye son artırmada 6 olur. $j$ numaralı bit $32/2^j$ kez çevrilir, bu yüzden toplam $32 + 16 + 8 + 4 + 2 + 1 = 63 = 2 \cdot 32 - s(32)$ olur.
2. 11'den 16'ya çevirmeler 3, 1, 2, 1 ve 5'tir, toplam 12. Burada $\Phi(D_0) = s(11) = 3$ ve $\Phi(D_5) = s(16) = 1$, bu yüzden $2m + \Phi(D_0) - \Phi(D_m) = 10 + 3 - 1 = 12$ olur. İkisi uyuşur, nitekim @thm:amz-potential-method amortize maliyeti 2 için bunu söyler.
:::

::: solution exr:amz-two-counters
Döngü $0 \le i \le j$ koşulunu korur, bu yüzden $V \geq j - i \geq 0$ olur ve $j(j+3)$ çift sayı olduğu için $V$ değerleri $\mathbb{N}$ içindedir. $i < j$ olan bir geçiş $i$'ye 1 ekler ve $V$'yi 1 azaltır. $i = j$ olan bir geçiş $V$'yi $j(j+3)/2 - j = j(j+1)/2$ değerinden $(j-1)(j+2)/2 = j(j+1)/2 - 1$ değerine getirir. Böylece $V$ her geçişte tam 1 azalır ve döngü $V = 0$ iken durur. Döngü $n(n+3)/2$ geçiş yapar.
:::

::: solution exr:amz-counter-reset
1. Art arda bir artırma ve bir Sıfırla işlemi yapın. Her çift $1 + k$ maliyetlidir, bu yüzden $m$ işlem yaklaşık $m(k+1)/2$ maliyetli olur.
2. $0, \dots, t$ bitlerini çeviren bir artırma $h$'yi $\max(h, t + 1)$ yapar. $h$ numaralı bitten itibaren bütün bitler 0 olduğu için $t \le h$ olur ve $h$ en çok 1 artar. Artırma $t + 1$ maliyetlidir, birlerin sayısını $1 - t$ kadar, $h$'yi en çok 1 kadar değiştirir, bu yüzden amortize maliyeti en çok 3'tür. Sıfırla işlemi $1 + h$ maliyetlidir ve $\Phi$'yi $(\text{birler}) + h$ değerinden 0'a düşürür, bu yüzden amortize maliyeti en çok 1'dir. Şimdi $\Phi \geq 0$ ve $\Phi(D_0) = 0$ olduğu için @thm:amz-potential-method $3m$ sınırını verir.
:::

::: solution exr:amz-growth-three-halves
Genel bir $g > 1$ alın ve $\Phi = (gn - c)/(g - 1)$ olsun, yani $g = 3/2$ için $\Phi = 3n - 2c$ olur. Başlangıçta $\Phi = 0$'dır. $c$'den $\lceil gc \rceil < gc + 1 \le g(c + 1)$ değerine bir büyütme $n = c + 1$ öğe bırakır, bu yüzden bundan sonra $\Phi \geq 0$ olur ve büyütmesiz eklemeler $\Phi$'yi artırır. Büyütmesiz bir ekleme 1 maliyetlidir ve $\Phi$'yi $g/(g-1)$ kadar artırır, bu yüzden amortize maliyeti $(2g - 1)/(g - 1)$'dir. $n = c \geq 1$ olan dolu bir bloğa ekleme $1 + c$ maliyetlidir. Ondan önce $\Phi = c$, sonra $\Phi = (g(c+1) - \lceil gc \rceil)/(g - 1) \le g/(g - 1)$ olur. Bu yüzden amortize maliyeti en çok $1 + g/(g-1) = (2g-1)/(g-1)$'dir. İlk ekleme 1 maliyetlidir ve $\Phi$'yi 1'e çıkarır, bu yüzden amortize maliyeti 2'dir. $g = 3/2$ için sınır 4'tür, dolayısıyla $n$ ekleme en çok $4n$ adım tutar.
:::

::: solution exr:amz-multipush
1. multipush($k$) ve multipop($k$) işlemlerini art arda yapın. Her işlem $k$ maliyetlidir, bu yüzden $m$ işlem $mk$ maliyetli olur ve bu, $k > C$ iken $Cm$'den büyüktür.
2. Her öğe en çok bir kez çekilir. Bu yüzden maliyet, itilen öğe sayısı ile çekilen öğe sayısının toplamıdır ve itilen sayının en çok iki katıdır. $\Phi$ yığıtın büyüklüğü olursa itmenin amortize maliyeti 2, multipush($k$) işleminin $2k$, çekme ve multipop işlemlerinin 0'dır.
:::

::: solution exr:amz-factorial-bounds
$\ln x$ fonksiyonu artandır ve ters türevi $x \ln x - x$'tir, bu yüzden $\int_1^n \ln x\,dx = n \ln n - n + 1$. @prop:amz-sum-integral $[1, n]$ üzerinde $\sum_{k=2}^{n} \ln k \geq n \ln n - n + 1$ verir, yani $n! \geq e (n/e)^n$. Aynı önerme $\sum_{k=1}^{n-1} \ln k \le n \ln n - n + 1$ de verir ve $\ln n$ eklenince $n! \le e n (n/e)^n$ olur. $n = 10$ için sınırlar $1\,234\,098 \le 3\,628\,800 \le 12\,340\,980$'dir.
:::

::: solution exr:amz-hiring-changes
1. Değişimler ilkinden sonraki rekorlardır, bu yüzden beklenen sayıları @thm:amz-records gereğince $H_n - 1$'dir.
2. Tek bir işe alım, ancak ve ancak en iyi aday ilk gelirse olur ve olasılığı $1/n$'dir. $n$ işe alım yalnızca en kötüden en iyiye doğru sıralamada olur ve olasılığı $1/n!$'dir.
3. Adayları başarı sıralarıyla yazın, 3 en iyisi olsun. 1 2 3 sıralamasında 3 işe alım vardır. 1 3 2, 2 1 3 ve 2 3 1 sıralamalarında 2, 3 1 2 ve 3 2 1 sıralamalarında 1 işe alım vardır. Ortalama $(3 + 6 + 2)/6 = 11/6 = H_3$'tür.
:::

::: solution exr:amz-shrink-potential
1. $\Phi = \max(2n - c, 0)$ ile, bloğu yarıya indiren bir silmeden önce de sonra da $\Phi = 0$ olur. Amortize maliyeti gerçek maliyeti olan $1 + n'$'dir ve bu yaklaşık $c/4$'tür. Örneğin $2^k + 1$ ekleme sonrasında kapasite $2^{k+1}$ olur. $(2^{k-1} + 2)$. silme $2^{k-1} - 1$ öğe bırakır, bloğu yarıya indirir ve hepsini kopyalar.
2. $n = 2^k + 1$ ekleme alın. Yazmalar $n$, kopyalar $1 + 2 + \dots + 2^k = 2^{k+1} - 1$ maliyetlidir. Toplam $3 \cdot 2^k = 3n - 3$ olur, bu yüzden ortalama 3'e yaklaşır.
3. İki terim aynı anda negatif olamaz, bu yüzden $\Phi \geq 0$ ve $\Phi(0, 0) = 0$. Büyütmesiz bir eklemenin amortize maliyeti en çok $1 + 2 = 3$'tür. Kapasitesi $c \geq 1$ olan dolu bir bloğa ekleme $1 + c$ maliyetlidir ve $\Phi$'yi $c$ değerinden 2'ye getirir, bu yüzden amortize maliyeti 3'tür. Yarıya indirmeyen bir silme ikinci terimi 3 artırır, bu yüzden amortize maliyeti en çok 4'tür. Bloğu yarıya indiren ve ondan sonra $n'$ öğe bırakan, $3n' < c$ olan bir silme $1 + n'$ maliyetlidir. Önceki değer en az $3(c/2 - n' - 1)$, sonraki değer $\max(2n' - c/2, 3c/4 - 3n')$'dür. Birinci terim büyükse amortize maliyet en çok $4 + 6n' - 2c < 4$'tür. İkincisi büyükse en çok $4 + n' - 3c/4 < 4$'tür. $c = 1$ için 0'dır.
:::

::: solution exr:amz-decrement
$2(k+1)/3 > C$ olacak şekilde $k$ seçin. $2^k - 1$ artırma yapın, bunlar $2^{k+1}$'den az maliyetlidir ve sayacı $2^k - 1$'de bırakır. Sonra $2^k$ kez bir artırma ve bir azaltma yapın. Her biri $2^k - 1$'i $2^k$'ya ya da tersine çevirir ve $k + 1$ bit çevirir. Toplam $m = 2^k - 1 + 2^{k+1} < 3 \cdot 2^k$ işlem vardır ve bunlar en az $2^{k+1}(k + 1) > \frac{2(k+1)}{3} m > Cm$ maliyetlidir.
:::

::: solution exr:amz-deque
Her yığıt kendi parçasını, deque'in ucu üstte olacak biçimde tutar. Bir uçtaki itme ya da çekme kendi yığıtını kullanır. Kendi yığıtı boş olan bir çekme, öbür yığıt tek öğe tutuyorsa o öğeyi çeker ve ikisi de boşsa “boş” döndürür. Öbür yığıt, örneğin $R$, $n \geq 2$ öğe tutuyorsa $h = \lfloor n/2 \rfloor$ olsun. $R$'nin üstteki $n - h$ öğesini çekip üçüncü yığıta itin. Sonra $R$'nin kalan $h$ öğesini çekip $L$'ye itin, böylece deque'in sol ucu $L$'nin üstünde olur. Sonra üçüncü yığıtı $R$'ye geri taşıyın. Bu bölme $2n + 2(n - h) \le 3n + 1$ itme ve çekme tutar.

Bölmesiz bir itme ya da çekme 1 maliyetlidir ve $\Phi$'yi en çok 4 değiştirir, bu yüzden amortize maliyeti en çok 5'tir. Bölmeli bir çekme $\Phi = 4n$ ile başlar. Bölme ve çekmeden sonra büyüklükler en çok 2 farklıdır, bu yüzden $\Phi \le 8$ olur ve amortize maliyet en çok $3n + 2 + 8 - 4n \le 8$'dir. Şimdi $\Phi(D_0) = 0$ ve $\Phi \geq 0$ olduğu için $m$ işlem en çok $8m$ maliyetlidir.
:::

::: solution exr:amz-random-search
Arama, $x$ tutan tek bir yere ve rastgele sırada $x$ tutan $k$ yerin hepsinden önce gelen, $x$ içermeyen her yere bakar. $x$ içermeyen bir yere ve $x$ tutan $k$ yere bakın. Bu $k + 1$ yerin her biri aralarında ilk gelen olmaya eşit olasılıklıdır, bu yüzden bu yer $1/(k+1)$ olasılıkla ilk gelir. Beklenen değerin doğrusallığı ile ortalama her liste için $1 + (n - k)/(k+1) = (n+1)/(k+1)$ olur. Soldan doğrusal arama, $x$ son $k$ yeri doldurduğunda en kötü durumda $n - k + 1$ yere bakar. $k = 1$ için rastgele aramanın her listede ortalaması $(n+1)/2$'dir, doğrusal aramanın en kötü durumu ise $n$'dir.
:::

::: solution exr:amz-records-cycles
Bir $\pi$ permütasyonu verilsin. Her devri en büyük elemanı başta olacak şekilde yazın, devirleri bu elemanların artan sırasına dizin ve parantezleri silin. Bu, $1, \dots, n$ sayılarının bir $w$ dizisini verir. Bir devrin ilk elemanı $w$ içinde bir rekordur: kendi devrinin geri kalanından ve en büyük elemanları daha küçük olan önceki devirlerin tüm elemanlarından büyüktür. Başka herhangi bir eleman rekor değildir, çünkü kendi devrinin ilk elemanı ondan önce gelir ve ondan büyüktür. $w$'den $\pi$'yi geri almak için her rekorda yeni bir devir açın. Böylece bu dönüşüm $k$ devri $k$ rekora çeviren bir birebir eşlemedir. Düzgün dağılımı düzgün dağılıma götürür, dolayısıyla iki sayının dağılımı aynıdır. @thm:amz-records gereğince devir sayısının beklenen değeri $H_n$'dir.
:::

::: solution exr:amz-splay-path
1. $\hat{c}_i$ yükleri ve hiç negatif olmayan krediler verilsin. $\Phi_i$, $i$ işlemden sonra depolanan kredi sayısı olsun. Bu durumda $\Phi_0 = 0$, $\Phi_i \geq 0$ ve $\hat{c}_i = c_i + \Phi_i - \Phi_{i-1}$ olur. Bu $\Phi_i$ yalnızca duruma değil geçmişe de bağlı olabilir, ama @thm:amz-potential-method teoreminin teleskopik ispatı yalnızca $\Phi_i$ sayılarını kullanır. Tersine, bir potansiyel verilsin, $\hat{c}_i = c_i + \Phi(D_i) - \Phi(D_{i-1})$ yükünü uygulayın ve $\Phi(D_i)$ krediyi ortak bir depoda tutun. Depo hiç negatif olmaz. Böylece iki görünüm aynı sınırları ispatlar.
2. Bir döndürme sayıyı bir yer yukarı taşır, bu yüzden bir arama, sayının derinliği kadar döndürme maliyetlidir. İlk arama 1'i $n - 1$ derinliğinden yukarı taşır. Bundan sonra 1 köktür ve sağ çocuğu, her biri sol çocuğuyla birlikte $n, n-1, \dots, 2$ yoludur. Tümevarımla, $k \geq 2$ araması öncesinde kök $k - 1$'dir, sol yolu $k - 2, \dots, 1$'dir ve sağ çocuğu $n$'dir; $n$ de $n, n-1, \dots, k$ sol yolunun tepesidir. $k$ sayısının derinliği $n - k + 1$'dir. Onu yolda yukarı taşımak, onu o alt ağacın kökü yapar, sağ yolu $n, \dots, k + 1$ olur ve bir döndürme daha onu $k - 1$'in üstüne çıkarır. Böylece iddia $k + 1$ için geçerlidir. Toplam $(n - 1) + \sum_{k=2}^{n} (n - k + 1) = (n - 1) + n(n - 1)/2 = (n - 1)(n + 2)/2$ döndürmedir. $n$ aramasından sonra kök $n$'dir ve sol yolu $n - 1, \dots, 1$'dir, yani başlangıçtaki ağaç elde edilir.
3. Turu yineleyin. $n$ aramalık her tur $(n-1)(n+2)/2$ döndürme maliyetlidir, yani arama başına yaklaşık $n/2$. Bu yüzden $m$ arama $\Theta(mn)$ maliyetlidir ve $O(\log n)$ amortize maliyeti yoktur.
:::

::: solution exr:amz-knuth-omega
1. Çift $n$ için $f(n) = n^2 \geq n$ olur, bu yüzden sonsuz çoklukta $n$ için $f(n) \geq n$ ve Hardy ile Littlewood anlamında $f(n) = \Omega(n)$ olur. $n$ tek sayıysa $f(n) = 1$ olur ve $1 \geq Cn$ her $C > 0$ için ve tek sayı olan her $n > 1/C$ için bozulur. Bu yüzden $f$, Knuth anlamında $\Omega(n)$ değildir. $O(n)$ de değildir, çünkü $n^2 \le Cn$ her çift $n > C$ için bozulur.
2. $f(n) = o(g(n))$, her $C > 0$ için büyük tüm $n$ değerlerinde $f(n) < C g(n)$ olması demektir. Değillemesi, bir $C > 0$ için sonsuz çoklukta $n$ değerinde $f(n) \geq C g(n)$ olmasıdır. Bu, Hardy ve Littlewood'un $\Omega$ tanımıdır.
3. Hardy ve Littlewood anlamında $T(n) \geq C n \log n$ yalnızca sonsuz çoklukta $n$ için, örneğin yalnızca 2'nin kuvvetleri için geçerli olabilir ve sınır diğer büyüklükler hakkında hiçbir şey söylemez. Knuth anlamında her $n \geq n_0$ için geçerlidir. Her büyük girdi büyüklüğü için alt sınır veren yalnızca bu anlamdır ve $O$'nun üst sınırlarıyla eşleşen de budur.
:::

::: solution exr:amz-growth-compute
Herhangi bir dildeki bir program $n$, $c$ ve toplam maliyeti tutar. Her eklemede, $n = c$ ise maliyete $n$ ekler ve $c = \max(1, \lceil gc \rceil)$ yapar, sonra 1 ekler ve $n$'yi artırır. $n = 10^6$ için ortalamalar $g = 1.25$, $1.5$, $2$ ve $3$ için 5.489, 3.100, 2.049 ve 1.797'dir. Sınırlar ise 6, 4, 3 ve 2.5'tir. Ortalama, sınıra en çok bir büyütmeden hemen sonra yaklaşır, çünkü o zaman tüm öğeler bir kez kopyalanmıştır ve az sayıda yeni öğe gelmiştir. $g = 2$ ve $n = 2^{19} + 1 = 524\,289$ için ortalama $(524\,289 + 2^{20} - 1)/524\,289 \approx 2.99999$'dur. Daha büyük $g$ daha az kopyalama yapar ama daha çok bellek harcar, bloğun $1 - 1/g$ oranına kadar.
:::
