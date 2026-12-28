---
title: Kalıcılık ve geçicilik
source: content/P1-probability/12-markov/05-markov-recurrence.md
source_hash: "c96dad93"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$i$ durumundan başlayan bir zincirin $i$ durumuna geri dönmesi kesin olabilir ya da sonsuza dek ayrılma olasılığı pozitif olabilir. Bu kısım iki durumu, $P^n(i, i)$ sayıları üzerinde bir testle ayırır. Sonra George Pólya'nın bir sorusunu yanıtlar: kafes üzerindeki rastgele yürüyüş başlangıç noktasına geri döner mi?

## Bir duruma dönüşler

Bir $i$ durumu için dönüş zamanı şudur:
$$ T_i = \min\{n \ge 1 : X_n = i\} , $$
zincir hiç geri dönmezse $T_i = \infty$ alınır. $n \ge 1$ olduğuna dikkat edin: 0 zamanı sayılmaz, bu Kısım 4'teki ulaşma zamanından farklıdır. $f_i = \mathbb{P}_i(T_i < \infty)$ dönüş olasılığı olsun.

::: definition def:recurrent-state (Kalıcı ve geçici durumlar)
$f_i = 1$ ise $i$ durumu **kalıcı durum** (recurrent state) olur, yani $i$'den başlayan zincir 1 olasılıkla $i$'ye geri döner. $f_i < 1$ ise $i$ durumu **geçici durum** (transient state) olur.
:::

::: lean def:recurrent-state
:::

Kalıcı bir durum tekrar tekrar ziyaret edilir. Geçici bir durum yalnızca sonlu sayıda ziyaret edilir.

::: proposition prop:markov-returns-geometric (Dönüşlerin sayısı) {lean="none: this library has only the mean number of returns, not its geometric law"}
$R_i$, $X_n = i$ olan $n \ge 1$ zamanlarının sayısı olsun. O zaman her $k \ge 0$ için $\mathbb{P}_i(R_i \ge k) = f_i^k$ olur. Yani $i$ kalıcıysa $R_i = \infty$ olması 1 olasılıklıdır. $i$ geçiciyse $R_i$ sonludur ve bu 1 olasılıklıdır, ayrıca $\mathbb{P}_i(R_i = k) = f_i^k (1 - f_i)$ olur: dönüş sayısı geometriktir ve beklenen değeri $\frac{f_i}{1 - f_i}$'dir.
:::

::: proof
$k$ üzerinden tümevarım yaparız; $k = 0$ durumu açıktır. $A_m$, $i$'ye $k$'inci dönüşün $m$ zamanında olması olayı olsun. Bu olay yalnızca $X_0, \dots, X_m$'ye bağlıdır ve $A_m \subset \{X_m = i\}$ olur. $\mathbb{P}_i(A_m) > 0$ olan $A_m$ verildiğinde, @prop:markov-restart gereğince $m$ zamanından sonraki zincir $i$'den başlayan zincirdir. Yani bir kez daha $f_i$ olasılıkla geri döner ve
$$ \mathbb{P}_i(R_i \ge k + 1) = \sum_m \mathbb{P}_i(A_m) \, f_i = \mathbb{P}_i(R_i \ge k) \, f_i = f_i^{k+1} . $$
$\{R_i = \infty\}$ olayı, $k$ arttıkça küçülen $\{R_i \ge k\}$ olaylarının kesişimidir. Olasılığın sürekliliğine göre $\mathbb{P}_i(R_i = \infty) = \lim f_i^k$ olur; bu değer $f_i = 1$ için 1, $f_i < 1$ için 0'dır. $f_i < 1$ iken $R_i$'nin dağılımı ve beklenen değeri, $\mathbb{P}_i(R_i = k) = f_i^k - f_i^{k+1}$ eşitliğinden ve kuyruk formülünden (@prop:tail-formula) çıkar: $\mathbb{E}_i[R_i] = \sum_{k \ge 1} f_i^k = \frac{f_i}{1 - f_i}$.
:::

$f_i$ dönüş olasılığını doğrudan hesaplamak zordur. $P^n(i, i)$ sayıları daha kolaydır ve sıradaki teorem ikisini birbirine bağlar.

::: theorem thm:recurrence-criterion (Kalıcılık ölçütü)
Bir $i$ durumu ancak ve ancak şu eşitlik sağlanıyorsa kalıcıdır:
$$ \sum_{n=0}^{\infty} P^n(i, i) = \infty . $$
$i$ geçiciyse toplam $\frac{1}{1 - f_i}$'dir.
:::

::: proof
$u_n = P^n(i, i)$ ve $m \ge 1$ için $g_m = \mathbb{P}_i(T_i = m)$ yazalım. Böylece $u_0 = 1$ ve $\sum_m g_m = f_i$ olur. $n \ge 1$ için $\{X_n = i\}$ olayını, ilk dönüşün $m \le n$ zamanına göre ayıralım. $T_i = m$ verildiğinde, @prop:markov-restart gereğince zincir $m$ zamanında yeniden $i$'den başlar. Dolayısıyla $n$ zamanında $u_{n-m}$ olasılıkla $i$'dedir. Böylece
$$ u_n = \sum_{m=1}^{n} g_m \, u_{n-m} \qquad (n \ge 1) . $$ {#eq:markov-renewal}
$U_N = \sum_{n=0}^{N} u_n$ olsun. @eq:markov-renewal eşitliğini $n = 1, \dots, N$ üzerinden toplayalım ve aynı $m$'li terimleri bir araya getirelim:
$$ U_N - 1 = \sum_{m=1}^{N} g_m \, U_{N-m} . $$ {#eq:markov-renewal-sum}
Her $U_{N-m}$, en fazla $U_N$'dir. Bu yüzden $U_N - 1 \le f_i U_N$ olur.

$f_i < 1$ ise her $N$ için $U_N \le \frac{1}{1 - f_i}$ çıkar. Yani seri yakınsar ve $i$ geçicidir, toplam sonludur.

$f_i = 1$ olsun ve serinin toplamı $U$ olacak şekilde yakınsadığını varsayalım. $M$'yi sabitleyelim ve $N \ge M$ için @eq:markov-renewal-sum eşitliğinde yalnızca $m \le M$ terimlerini tutalım: $U_N - 1 \ge \sum_{m=1}^{M} g_m U_{N-M}$. $N \to \infty$ alalım: $U - 1 \ge \left(\sum_{m=1}^{M} g_m\right) U$. Sonra $M \to \infty$ alalım: $U - 1 \ge f_i U = U$. Bu yanlıştır, dolayısıyla seri ıraksar.

Geçici durumda toplamın kesin değeri için @eq:markov-renewal-sum eşitliğinde $N \to \infty$ alalım. Sağ taraf $f_i U$'ya yakınsar: en fazla $f_i U$'dur ve her sabit $M$ için en az $\sum_{m \le M} g_m U_{N - M}$'dir. Böylece $U - 1 = f_i U$ olur.
:::

::: lean thm:recurrence-criterion
:::

Beklenen değerin doğrusallığına göre (@thm:linearity-expectation) $U_N$, $0, 1, \dots, N$ zamanlarında $i$'ye yapılan ziyaretlerin beklenen sayısıdır. Yani ölçüt şunu söyler: ziyaretlerin beklenen sayısı sonsuzsa $i$ kalıcıdır.

Kalıcılık, periyot gibi bir sınıfın içinde ortaktır.

::: proposition prop:markov-recurrence-class (Kalıcılık bir sınıf özelliğidir)
$i \leftrightarrow j$ ve $i$ kalıcı ise $j$ de kalıcıdır. Kapalı olmayan bir sınıf geçicidir. Sonlu kapalı bir sınıf kalıcıdır. Özel olarak, sonlu bir indirgenemez zincirin her durumu kalıcıdır.
:::

::: proof
$P^a(j, i) > 0$ ve $P^b(i, j) > 0$ olacak şekilde $a, b$ alalım. @eq:markov-ck-lower gereğince $P^{a+n+b}(j, j) \ge P^a(j, i) \, P^n(i, i) \, P^b(i, j)$ olur. $n$ üzerinden toplayalım: $P^m(j, j)$ toplamı, pozitif $P^a(j, i) P^b(i, j)$ sabitiyle $\sum_n P^n(i, i) = \infty$ çarpımından küçük değildir.

$C$ kapalı olmayan bir sınıf olsun: $P(i, j) > 0$ olan $i \in C$ ve $j \notin C$ vardır. O zaman $j$, $i$'ye ulaşmaz; yoksa $i \leftrightarrow j$ olurdu. $i$'den başlayan zincir ilk adımda $P(i, j)$ olasılıkla $j$'ye gider ve bundan sonra $i$'yi hiç ziyaret etmez. Dolayısıyla $1 - f_i \ge P(i, j) > 0$ olur.

$C$ sonlu kapalı bir sınıf ve $i \in C$ olsun. $i$'den başlayan zincir $C$ içinde kalır, yani her $n$ için $\sum_{j \in C} P^n(i, j) = 1$ ve $\sum_{j \in C} \sum_n P^n(i, j) = \infty$ olur. Serilerin sonlu bir toplamı ancak bir seri sonsuzsa sonsuzdur. Bu yüzden bir $j \in C$ için $\sum_n P^n(i, j) = \infty$ olur. $C$ bir sınıf olduğundan var olan $P^a(j, i) > 0$ koşulunu sağlayan $a$'yı alalım. @eq:markov-ck-lower gereğince $P^{a+n}(j, j) \ge P^a(j, i) P^n(i, j)$ olur ve $n$ üzerinden toplamak $\sum_m P^m(j, j) = \infty$ olduğunu gösterir. Yani $j$ kalıcıdır ve ispatın ilk paragrafı gereğince $i$ de kalıcıdır.
:::

::: lean prop:markov-recurrence-class
:::

@ex:markov-classes örneğindeki zincirde 1 ve 2 durumları geçici, 3, 4 ve 5 durumları kalıcıdır. Kumarbazın iflasında $1, \dots, N - 1$ durumları geçicidir. Sonlu bir zincirin geçici durumu bir daha dönülmemek üzere terk edilir: zincir geçici durumlarda yalnızca sonlu sayıda adım harcar, sonra kapalı bir sınıftadır.

## Pólya teoremi

1921'de Pólya, $\mathbb{Z}^d$ kafesi üzerindeki basit rastgele yürüyüşün başlangıç noktasına dönüp dönmediğini sordu [@polya1921]. $\mathbb{Z}^d$ üzerinde yürüyüş, $2d$ komşudan birine, her biri $\frac{1}{2d}$ olasılıkla gider. Yanıt $d$'ye bağlıdır.

::: theorem thm:polya-recurrence (Pólya teoremi) {lean="none: this library has only the recurrence in dimensions 1 and 2, not the transience in dimension 3"}
$\mathbb{Z}^d$ üzerindeki basit rastgele yürüyüş $d = 1$ ve $d = 2$ için kalıcı, $d = 3$ için geçicidir.
:::

Yürüyüş indirgenemezdir, bu yüzden @prop:markov-recurrence-class gereğince 0 durumunu incelemek yeter. Yürüyüşün periyodu 2'dir, yani tek sayı olan her $n$ için $P^n(0, 0) = 0$ olur. $P^{2n}(0, 0)$ değerlerinin büyüklüğüne ihtiyacımız var.

::: lemma lem:markov-central-binomial (Merkezî binom terimi)
$n \ge 1$ için $a_n = \binom{2n}{n} 4^{-n}$ olsun. O zaman şu eşitsizlikler geçerlidir:
$$ \frac{1}{2 \sqrt n} \le a_n \le \frac{1}{\sqrt{2n + 1}} . $$
:::

::: proof
İspatı @exr:markov-central-binomial alıştırmasına bırakıyoruz.
:::

::: lean lem:markov-central-binomial
:::

Stirling formülü (@thm:stirling) tam büyüklüğü verir: $a_n \sim \frac{1}{\sqrt{\pi n}}$. İspat için lemmadaki sınırlar yeter.

::: proof
Boyut 1. $2n$ adımlık bir yürüyüş, $n$ adım yukarı ve $n$ adım aşağı olduğunda 0'a döner. Yani $P^{2n}(0, 0) = \binom{2n}{n} 2^{-2n} = a_n \ge \frac{1}{2 \sqrt n}$ olur. $\sum \frac{1}{\sqrt n}$ serisi ıraksar (@prop:p-series), bu yüzden karşılaştırmayla (@thm:comparison-test) $\sum_n P^{2n}(0, 0) = \infty$ olur ve @thm:recurrence-criterion gereğince 0 kalıcıdır.

Boyut 2. Düzlemi $45°$ döndürelim: $(x, y)$ konumu için $u = x + y$ ve $v = x - y$ olsun. $(1, 0)$, $(-1, 0)$, $(0, 1)$, $(0, -1)$ adımları $(u, v)$'yi sırasıyla $(1, 1)$, $(-1, -1)$, $(1, -1)$, $(-1, 1)$ kadar değiştirir ve her biri $\frac14$ olasılıklıdır. Yani $u$ ve $v$'nin adımları her biri $\frac12$ olasılıkla $\pm 1$'dir ve bağımsızdırlar: dört işaret ikilisinin her birinin olasılığı $\frac14 = \frac12 \cdot \frac12$'dir. Böylece $u_n$ ve $v_n$, $\mathbb{Z}$ üzerinde iki bağımsız basit rastgele yürüyüştür. Yürüyüş tam olarak $u = v = 0$ iken $(0, 0)$'dadır, bu yüzden
$$ P^{2n}(0, 0) = a_n^2 \ge \frac{1}{4n} . $$
Harmonik seri ıraksar, dolayısıyla 0 kalıcıdır.

Boyut 3, bir taslak. $2n$ adımlık bir yürüyüş, birinci eksenin her yönünde $i$, ikinci eksenin her yönünde $j$ ve üçüncü eksenin her yönünde $k$ adım attığında 0'a döner. Burada $i + j + k = n$ olur. Bu yürüyüşleri multinom katsayılarıyla sayalım:
$$ P^{2n}(0, 0) = \sum_{i + j + k = n} \frac{(2n)!}{(i! \, j! \, k!)^2} \, 6^{-2n} = a_n \sum_{i + j + k = n} \left( \frac{n!}{i! \, j! \, k!} 3^{-n} \right)^2 . $$
$q_{ijk} = \frac{n!}{i! j! k!} 3^{-n}$ sayıları bir dağılımın olasılıklarıdır, yani $n$ topun 3 kutuya atılmasının sayımlarıdır; bu yüzden toplamları 1'dir. Dolayısıyla karelerinin toplamı en fazla en büyük değerleri olan $Q_n$'dir. Stirling formülüyle en büyük değer $i = j = k = \frac{n}{3}$ civarındadır ve bir $c$ sabiti için $Q_n \le \frac{c}{n}$ olur. Böylece $P^{2n}(0, 0) \le a_n \frac{c}{n} \le \frac{c}{n^{3/2}}$ olur ve seri @prop:p-series gereğince yakınsar. Yani 0 geçicidir.
:::

$d = 3$ taslağı bir kestirimi, yani $Q_n$ sınırını eksik bırakır; @exr:markov-polya-three alıştırması bunu tamamlar. $d \ge 4$ boyutları da geçicidir. Bu boyutlarda yürüyüşün ilk üç koordinatı, yalnızca onları hareket ettiren adımlarda izlenirse $\mathbb{Z}^3$ üzerindeki yürüyüşü oluşturur. Tam yürüyüş ancak bu koordinatlar 0 iken orijindedir ve bu koordinatlar yalnızca sonlu sayıda adımda 0'dır.

Shizuo Kakutani sonucu tek cümleyle söylemiştir: sarhoş bir adam evinin yolunu bulur, ama sarhoş bir kuş sonsuza dek kaybolabilir. @fig:random-walk-2d-3d içindeki resim düzlemde ve uzayda birer yürüyüşü gösteriyor.

::: figure fig:random-walk-2d-3d {fig=p1-random-walk-2d-3d width=1}
Noktadan başlayan 5000 adımlık basit rastgele yürüyüş: (a) düzlemde, (b) uzayda. Düzlemdeki yürüyüş başlangıcına 5 kez döner. Uzaydaki yürüyüş hiç dönmez. Düzlemde dönüşlerin beklenen sayısı sınırsız olarak $\frac{1}{\pi} \ln n$ gibi büyür. Uzayda, $f \approx 0.3405$ dönüş olasılığıyla $\frac{f}{1 - f} \approx 0.516$ değerine yakınsar.
:::

Uzaydaki dönüş olasılığı $f \approx 0.3405$'tir. George Watson bunu 1939'da kafes toplamları üzerindeki çalışmasında bir integral olarak hesapladı [@watson1939]. @prop:markov-returns-geometric gereğince dönüşlerin beklenen sayısı $\frac{f}{1 - f} \approx 0.516$'dır. Go paketinin `ReturnFraction` fonksiyonu, $d$ boyutunda her biri $10^4$ adımlık $10^4$ yürüyüş çalıştırır ve geri dönen yürüyüşleri sayar. $d = 1$ için $0.9919$, $d = 2$ için $0.7351$, $d = 3$ için $0.3388$ bulur.

## Pozitif ve sıfır kalıcılık

Kalıcı bir durum geri döner, ama dönüşün beklenen süresi sonsuz olabilir.

::: definition def:positive-recurrent (Pozitif ve sıfır kalıcılık)
Kalıcı bir $i$ durumu, $\mathbb{E}_i[T_i] < \infty$ ise **pozitif kalıcı durum** (positive recurrent state), $\mathbb{E}_i[T_i] = \infty$ ise [sıfır kalıcı]{.idx} durumdur.
:::

::: lean def:positive-recurrent
:::

::: example ex:markov-walk-null (Doğru üzerindeki yürüyüş sıfır kalıcıdır)
$(X_n)$, $\mathbb{Z}$ üzerindeki basit rastgele yürüyüş olsun. 0'dan ilk adım $\pm 1$'e gider ve simetri gereğince $\mathbb{E}_0[T_0] = 1 + \mathbb{E}_1[H_{\{0\}}]$ olur. $N \ge 2$'yi sabitleyelim. 1'den başlayan yürüyüş 0'a ulaşmadan önce $\{0, N\}$ kümesine ulaşmak zorundadır, yani $H_{\{0\}} \ge H_{\{0, N\}}$ olur. $\{0, N\}$ kümesine ulaşma zamanı, adil oyunda kumarbazın iflası probleminde oyunun uzunluğudur ve @prop:gamblers-ruin gereğince beklenen değeri $1 \cdot (N - 1)$'dir. Yani her $N$ için $\mathbb{E}_1[H_{\{0\}}] \ge N - 1$ ve $\mathbb{E}_0[T_0] = \infty$ olur. Yürüyüş kesinlikle geri döner, ama beklenen bekleme süresi sonsuzdur.
:::

Kısım 6, sonlu bir indirgenemez zincirde her durumun pozitif kalıcı olduğunu ve $\pi$ durağan dağılımı için $\mathbb{E}_i[T_i] = \frac{1}{\pi(i)}$ olduğunu gösterir.

::: pitfall pit:markov-recurrent-mean
“Kalıcı”, zincirin 1 olasılıkla geri döndüğü anlamına gelir. Zincirin yakında geri döneceği, hatta sonlu bir beklenen sürede döneceği anlamına gelmez. $\mathbb{Z}$ üzerindeki yürüyüş 0'a kesinlikle döner, ama $\mathbb{E}_0[T_0] = \infty$ olur ve bir yolun 1000 adım içinde geri dönmeme olasılığı $0.0252$'dir. Sonlu uzunlukta bir simülasyon kalıcılığı asla ispatlayamaz: yalnızca durduğu zamana kadarki dönüşleri gösterebilir.
:::

::: check chk:markov-recurrence
1. $\mathbb{Z}$ üzerindeki yürüyüş için $P^{2n}(0, 0) \le \frac{1}{\sqrt{2n + 1}}$ olduğunu göstermek üzere @lem:markov-central-binomial kullanın ve $P^{4}(0, 0)$ değerini hesaplayın.
2. $N = 3$ olan kumarbazın iflasında hangi durumlar kalıcıdır?
3. Bir $i$ durumunda $f_i = \frac34$. $i$'ye dönüşlerin beklenen sayısı kaçtır? $\sum_n P^n(i, i)$ kaçtır?
:::
