---
title: "Değişkenler ve kodlamalar"
source: content/C5-data-analysis/01-data-as-matrices/02-dmx-variables.md
source_hash: "c200623f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Penguen dosyasının bir sütunu üç tür değer tutabilir. Bir [sayısal değişken]{.idx}in değerleri, milimetre cinsinden yüzgeç uzunluğu gibi, toplayıp çıkarabileceğimiz değerlerdir. Bir [sıralı değişken]{.idx}in değerlerinin bir sırası vardır, ama aralarındaki boşlukların sabit bir büyüklüğü yoktur. Bir kırmızı şarabın kalitesi, tadımcıların verdiği, 0 ile 10 arasında bir nottur ve dosyada yalnızca 3'ten 8'e kadar olan notlar geçer. Bir [nitel değişken]{.idx}in değerlerinin ise, bir penguenin türü ya da adası gibi, sırası yoktur. S13 böyle değerlere [[categorical-data|nitel veri]] demişti.

Bir matris sayılar tutar, bu yüzden nitel bir sütun $X$'e girmeden önce sayılara dönüşmelidir. Biscoe, Dream ve Torgersen adalarını 1, 2 ve 3 olarak yazmak kötü bir seçimdir. Bu seçim, Dream'in öteki ikisinin arasında olduğunu ve Biscoe'dan Dream'e adımın Dream'den Torgersen'e adıma eşit olduğunu söyler. Bir uzaklık ya da bir doğrusal model de bu yanlış sırayı kullanır.

## One-hot kodlama

::: definition def:dmx-one-hot (One-hot kodlama)
Nitel bir değişken, $k$ düzeyden oluşan bir $\{1, \ldots, k\}$ kümesinde değerler alsın ve $c_i$ onun $i$ nesnesindeki değeri olsun. Değişkenin **one-hot kodlama**sı (one-hot encoding), $c_i = j$ ise $e_{ij} = 1$, aksi hâlde $e_{ij} = 0$ olan $E \in \{0, 1\}^{n \times k}$ matrisidir.
:::

::: lean def:dmx-one-hot
:::

$E$'nin her satırında 1'e eşit olan tek bir eleman vardır, bu yüzden $E \mathbf{1} = \mathbf{1}$'dir. Sütun toplamları her düzeydeki nesneleri sayar. 342 penguen ve ada değişkeni için sütun toplamları Biscoe'da 167, Dream'de 124 ve Torgersen'de 51'dir. $E$'nin farklı düzeylerdeki iki satırı arasındaki üç uzaklığın hepsi $\sqrt 2$'dir, yani kodlama hiçbir düzeyi bir başkasına daha yakın koymaz.

$E$'nin sütunları düzeylerin [[indicator-variable|gösterge değişkenleri]]dir. P2 bunları regresör olarak kullandı ve bir sabit terimin yanında tam bir gösterge takımı kullanmaya karşı uyardı (@pit:ols-dummy-trap).

::: proposition prop:dmx-one-hot-rank (Bir one-hot kodlamanın rankı)
$E \in \{0, 1\}^{n \times k}$, $k$ düzeyin her birinin en az bir kez geçtiği bir one-hot kodlama olsun. O zaman $E$'nin rankı $k$'dir ve $k + 1$ sütunlu $[\mathbf{1} \ E]$ matrisinin rankı da $k$'dir. $E$'nin herhangi bir sütununu silersek, kalan $[\mathbf{1} \ E']$ matrisinin rankı $k$ olur, dolayısıyla $k$ sütunu bağımsızdır.
:::

::: proof
Her $j$ düzeyi için $c_{i_j} = j$ olan bir $i_j$ nesnesi seçin. $E$'nin $i_1, \ldots, i_k$ satırları $k \times k$ birim matrisi oluşturur, bu yüzden $E$'nin $k$ bağımsız satırı vardır ve [[rank-of-matrix|rankı]] $k$'dir. $\mathbf{1}$ sütunu $E \mathbf{1}$'e, yani $E$'nin sütunlarının bir toplamına eşittir. Dolayısıyla $[\mathbf{1} \ E]$'nin sütun uzayı $E$'ninkiyle aynıdır ve rankı $k$'dir. $k + 1$ sütunu bağımlıdır; sıfırdan farklı $(1, -1, \ldots, -1)$ vektörü sıfır uzayındadır.

$E$'nin $j$ sütununu silin ve kalana $E'$ deyin. $e_j$ sütunu $\mathbf{1} - E' \mathbf{1}$'e eşittir, bu yüzden $[\mathbf{1} \ E']$'nün sütun uzayı $E$'nin bütün sütunlarını içerir. Bu uzay $E$'nin sütun uzayının içindedir, dolayısıyla ikisi eşittir ve rank $k$'dir. Matrisin $k$ sütunu vardır, bu yüzden bunlar bağımsızdır.
:::

::: lean prop:dmx-one-hot-rank
:::

Sabit terimli ve bir nitel değişkenli bir doğrusal modelin [[design-matrix|tasarım matrisi]] $k - 1$ gösterge kullanır. Sütununu attığımız düzey referans düzeyidir ve başka bir düzeyin katsayısı, o düzeyin ortalama yanıtı ile referansınki arasındaki farktır. Uyum değerleri hangi düzeyi attığımıza bağlı değildir, çünkü sütun uzayı aynıdır. @exr:dmx-one-hot-rank, iki nitel değişken olduğunda rankın ne olduğunu sorar.

Bazı yöntemler tam $E$ matrisini ister. Nesneler arasındaki bir uzaklığın sabit terimi yoktur, bu yüzden $k$ sütunun hepsini kullanır. Bir sütunu atarsak, referans düzeyindeki nesneler bütün ötekilere 1 uzaklığında, öteki düzeylerden farklı ikisinde bulunan nesneler ise birbirine $\sqrt 2$ uzaklığında olur. O zaman atılan düzey öteki düzeylerin her birine daha yakın görünür.

## Bir penguenin yılı ve adası

Bir penguenin yılı bir sayıdır: 2007, 2008 ya da 2009. Bir doğrusal modelde sayısal bir sütun olarak tek bir katsayı verir: yanıtın her yıl için değişimi. Nitel bir sütun olarak iki gösterge verir ve herhangi üç ortalamaya izin verir. Üç yılın ortalama vücut kütleleri 4124.5, 4266.7 ve 4210.3 g'dır. Bu üç ortalama bir doğru üzerinde değildir. Sayısal bir yıl onlara doğrusal bir eğilim dayatır, nitel bir yıl ise onlara tam olarak uyar.

Seçim soruya bağlıdır. Üç yıllık saha çalışması, 2010'un bir pengueninin daha ağır olacağını söylemez ve veri bir eğilimi üç ayrı mevsimden ayırt edemez. Bu yüzden yılı nitel olarak ele alırız. Adanın hiçbir sırası yoktur, bu yüzden nitel olmak zorundadır. Üç adadaki ortalama kütleler Biscoe'da 4716.0 g, Dream'de 3712.9 g ve Torgersen'de 3706.4 g'dır. Bütün Gentoo penguenleri Biscoe'da yaşar, bu yüzden adanın ve türün etkileri birbirine karışır. Biscoe'daki 167 kuşun 123'ü Gentoo, 44'ü Adelie'dir.

Sıralı bir değişken iki biçimde de ele alınabilir. 3'ten 8'e kadar olan şarap notları 10, 53, 681, 638, 199 ve 18 kez geçer. Bir sayı olarak not, bir regresyona tek bir eğimle girer. Bir kategori olarak beş gösterge verir ve seyrek görülen 3 ve 8 notlarının katsayıları az sayıda şaraba dayanır. Bölüm 4 notu bir sayı olarak öngörür.

::: check chk:dmx-variables
1. a, b, a, c, b düzeylerinin one-hot kodlamasını yazın.
2. Bir modelde bir sabit terim, üç gösterge olarak ada ve yüzgeç uzunluğu vardır. Normal denklemlerin neden birden çok çözümü vardır?
3. Bir ölçümün yapıldığı ay sayısal mı, sıralı mı, nitel midir? Her seçim için bir gerekçe verin.
:::
