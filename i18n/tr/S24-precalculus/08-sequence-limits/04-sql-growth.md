---
title: "Sınırsızca büyümek ve artan diziler"
source: content/S24-precalculus/08-sequence-limits/04-sql-growth.md
source_hash: "8abdd6e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı dizilerin limiti yoktur, çünkü her sınırı aşarak büyürler. 1.1'den başlayıp kare düğmesine art arda basınca çıkan sayılar böyledir. Yine de bir yere giderler ve nereye gittiklerini söyleyebiliriz. Sonra büyüyen dizileri hızlarına göre karşılaştırırız ve hesap makinesi oyununu çözen teoremi ispatlarız: bir sınırın altında kalan artan bir dizinin limiti vardır.

## Sonsuza ıraksamak

::: definition def:sql-infinity (Sonsuza ıraksamak)
Her $M$ düzeyi için şu koşulu sağlayan bir $N$ doğal sayısı varsa $a_n$ dizisi **sonsuza ıraksar**:
$$ a_n > M \quad \text{şu değerlerin her biri için: } n \ge N. $$
Bunu $a_n \to \infty$ ya da $\lim_{n \to \infty} a_n = \infty$ diye yazarız. Aynı biçimde, her $M$ için terimler belli bir indisten sonra $M$'den küçükse $a_n \to -\infty$ olur.
:::

Sonsuza ıraksayan bir dizi yine de ıraksaktır: $\infty$ bir sayı değildir ve @sec:sql-tends kısmındaki tanım ona uygulanmaz. Oyun öncekiyle aynıdır, yalnızca bandın yerine bir düzey vardır. Bir oyuncu istediği kadar yüksek bir $M$ düzeyi söyler, öbür oyuncu da bütün terimlerin düzeyin üstünde kaldığı bir $N$ ile cevap vermelidir.

::: example ex:sql-sqrt-infinity (Kökler, kuvvetler ve logaritmalar sınırsızca büyür)
$a_n = \sqrt n$ ve $M > 0$ düzeyi için $\sqrt n > M$ eşitsizliği ancak ve ancak $n > M^2$ ise sağlanır. Bu yüzden $M$ doğal sayı olduğunda, @fig:sql-infinity içindeki gibi $N = M^2 + 1$ işe yarar. $a_n = \log_2 n$ için $\log_2 n > M$ eşitsizliği ancak ve ancak $n > 2^M$ ise sağlanır. Demek ki logaritma da sonsuza ıraksar, ama $M = 30$ düzeyine ancak bir milyar terimden sonra ulaşır. $b > 1$ için S20'deki @thm:gsq-size teoremi $b^n \to \infty$ olduğunu söyler.
:::

::: figure fig:sql-infinity {fig=s24-sql-infinity width=0.9}
$\sqrt{n}$ terimleri ve $M = 5$ düzeyi. $N = 26$'dan sonraki her terim düzeyin üstündedir. $M = 10$ düzeyi için $N = 101$ gerekir.
:::

::: proposition prop:sql-reciprocal (Büyük ve küçük)
Her $n$ için $a_n > 0$ olsun. O zaman $a_n \to \infty$ olur ancak ve ancak $\frac{1}{a_n} \to 0$ ise.
:::

::: proof
$M > 0$ ve $\varepsilon = \frac1M$ için $a_n > M$ ve $\frac{1}{a_n} < \varepsilon$ eşitsizlikleri aynı şeyi söyler. Bu yüzden biri için işe yarayan bir $N$ öteki için de işe yarar.
:::

::: pitfall pit:sql-unbounded (Sınırsız olmak sonsuza ıraksamakla aynı şey değildir)
Çift $n$ için $a_n = n$, tek $n$ için $a_n = 0$ olan $0, 2, 0, 4, 0, 6, \dots$ dizisinin üst sınırı yoktur. Ama sonsuza ıraksamaz, çünkü sürekli 0'a geri döner. Tanım, belli bir indisten sonra bütün terimlerin düzeyin üstünde olmasını ister, bazılarının değil.
:::

## Büyüme merdiveni

$\log_2 n$, $n^2$, $2^n$ ve $n!$ dizilerinin hepsi sonsuza ıraksar, ama farklı hızlarla. $n = 20$ için değerleri yaklaşık olarak 4.3, 400, bir milyon ve $2.4 \cdot 10^{18}$'dir. $\frac{a_n}{b_n} \to 0$ olduğunda $b_n$ dizisinin $a_n$ dizisinden *daha hızlı büyüdüğünü* söyleriz. Böyle ifadeleri ispatlamak için iki komşu terimin bölümünü kullanırız.

::: proposition prop:sql-ratio (Diziler için oran testi)
Her $n$ için $a_n > 0$ olsun ve $\frac{a_{n+1}}{a_n} \to \rho$ ile $\rho < 1$ olsun. O zaman $a_n \to 0$ olur.
:::

::: proof
$q = \frac{1 + \rho}{2}$ olsun, böylece $\rho < q < 1$ olur. $q - \rho$ toleransıyla, her $n \ge m$ için $\frac{a_{n+1}}{a_n} < q$ olacak şekilde bir $m$ vardır. O zaman $a_{m+1} < q\,a_m$, $a_{m+2} < q^2 a_m$ olur ve tümevarımla $n > m$ için $0 < a_n < a_m q^{n-m}$ bulunur. Sağ taraf, $q^n$ ile bir sabitin çarpımıdır ve 0'a yakınsar. Sıkıştırma teoremi (@thm:sql-squeeze) $a_n \to 0$ sonucunu verir.
:::

Test, diziyi geometrik bir diziyle karşılaştırır. $\rho = 1$ olduğunda hiçbir şey söylemez: $\frac1n$ ve $1$ dizilerinin oranlarının ikisi de 1'e yakınsar, ama yalnızca birincisi 0'a yakınsar.

::: proposition prop:sql-ladder (Büyüme merdiveni)
$k \ge 1$ bir doğal sayı ve $b > 1$ olsun. O zaman şunlar doğrudur:
$$ \frac{\log_2 n}{n} \to 0, \qquad \frac{n^k}{b^n} \to 0, \qquad \frac{b^n}{n!} \to 0, \qquad \frac{n!}{n^n} \to 0. $$
Yani $\log_2 n$, $n^k$, $b^n$, $n!$ ve $n^n$ dizilerinin her biri kendinden öncekinden daha hızlı büyür.
:::

::: proof
$a_n = \frac{n^k}{b^n}$ için oran $\frac{a_{n+1}}{a_n} = \frac{1}{b}\left(1 + \frac1n\right)^k$ olur. Kurallara göre $\left(1 + \frac1n\right)^k \to 1$ olur, bu yüzden oran $\frac1b < 1$ değerine yakınsar ve @prop:sql-ratio önermesi uygulanır.

$a_n = \frac{b^n}{n!}$ için oran $\frac{b}{n + 1}$ olur ve bu, $0 < 1$ değerine yakınsar.

$a_n = \frac{n!}{n^n}$ için oran şudur:
$$ \frac{(n + 1)!}{(n + 1)^{n+1}} \cdot \frac{n^n}{n!} = \frac{n^n}{(n + 1)^n} = \frac{1}{\left(1 + \frac1n\right)^n} \le \frac12, $$
çünkü @prop:dbl-bernoulli gereğince $\left(1 + \frac1n\right)^n \ge 1 + n \cdot \frac1n = 2$ olur. Böylece $a_{n+1} \le \frac12 a_n$ olur ve $0 < a_n \le \left(\frac12\right)^{n-1} a_1$ ifadesi 0'a yakınsar.

Logaritma için $2^k \le n < 2^{k+1}$ olacak şekilde $k$ doğal sayısını alın. O zaman $k \le \log_2 n < k + 1$ olur, bu yüzden şunu elde ederiz:
$$ 0 \le \frac{\log_2 n}{n} < \frac{k + 1}{2^k} = 2 \cdot \frac{k + 1}{2^{k+1}}. $$
$b = 2$ ile ikinci limite göre, $k$ yeterince büyük olduğunda, diyelim $k \ge K$ için, sağ taraf verilen her $\varepsilon$ değerinden küçüktür. Her $n \ge 2^K$ için $k \ge K$ olur, bu yüzden bu $n$ değerleri için $\frac{\log_2 n}{n} < \varepsilon$ olur.
:::

@fig:sql-growth merdiveni $n \le 20$ için gösteriyor. Sıralama yalnızca belli bir indisten sonra geçerlidir: 2'den 58'e kadar her $n$ için $n^{10}$, $2^n$'den büyüktür ve $2^n$ onu kalıcı olarak ancak $n = 59$'da geçer. Bu, yine @pit:sql-table uyarısındaki tuzaktır. O uyarıdaki $\frac{1000^n}{n!}$ dizisi, $\frac{1000}{n + 1}$ oranı sayesinde 0'a yakınsar, ama oranı ancak $n = 1000$'de 1'in altına düşer.

::: figure fig:sql-growth {fig=s24-sql-growth width=0.9}
$n = 1, \dots, 20$ için logaritmik ölçekte büyüme merdiveni. $2^n$ gibi bir geometrik dizi bu ölçekte bir doğrudur. $n$'nin kuvvetleri onun altında aşağı doğru kıvrılır, $n!$ ise üstünde yukarı doğru kıvrılır.
:::

## Sınırı olan artan diziler

Birçok dizinin limiti için bir formül yoktur. Bunlar için, limitin ne olduğunu söylemeden var olduğunu ispatlamanın bir yoluna ihtiyacımız var. Aşağıdaki teorem en yararlı olanıdır. S20'deki gibi, her $n$ için $a_n \le a_{n+1}$ ise dizi *artandır*. $a_n \le B$ eşitsizliğini her $n$ için sağlayan bir $B$ sayısı varsa dizi *üstten sınırlıdır*.

::: theorem thm:sql-monotone (Artan ve sınırlı)
Üstten sınırlı artan bir dizinin limiti vardır. Alttan sınırlı azalan bir dizinin limiti vardır.
:::

::: proof
$a_n$ artan olsun ve her $n$ için $a_n \le B$ olsun. @fig:sql-bisection içindeki gibi, ikiye bölerek kapalı aralıklar kurarız. $[l_0, u_0] = [a_1, B]$ ile başlayın. Her aralığın iki özelliği olacaktır: en az bir terim sol ucundan küçük değildir ve hiçbir terim sağ ucundan büyük değildir. İlk aralığın bu özellikleri vardır: $a_1$ ve $B$ bunu sağlar.

$[l_k, u_k]$ verildiğinde $m$ onun orta noktası olsun. Bir terim $m$'den küçük değilse $[l_{k+1}, u_{k+1}] = [m, u_k]$ alın. Değilse $[l_k, m]$ alın. Her iki durumda da yeni aralık iki özelliği korur. Her aralık öncekinin içinde kalır ve $k$. aralığın genişliği $\frac{B - a_1}{2^k}$'dir, bu da 0'a yakınsar. Gerçek sayıların tamlığı (@rem:rexp-complete) gereğince hepsinin içinde bulunan tek bir $L$ sayısı vardır.

$a_n \to L$ olduğunu ispatlayalım. $\varepsilon > 0$ olsun ve $\frac{B - a_1}{2^k} < \varepsilon$ olacak şekilde $k$ seçin. Bir $a_M$ terimi $l_k$'dan küçük değildir. Dizi arttığı için her $n \ge M$ için $a_n \ge a_M \ge l_k$ olur ve ikinci özellik gereğince $a_n \le u_k$ olur. Böylece hem $a_n$ hem de $L$, $[l_k, u_k]$ içinde yer alır ve $n \ge M$ için $|a_n - L| \le u_k - l_k < \varepsilon$ olur.

$a_n$ azalan ve alttan sınırlıysa $-a_n$ artan ve üstten sınırlıdır. Onun limiti vardır ve @thm:sql-rules teoreminin 2. maddesi gereğince $a_n$ dizisinin de vardır.
:::

::: figure fig:sql-bisection {fig=s24-sql-bisection width=0.9}
$B = 3$ sınırıyla $a_n = 2 - \frac1n$ için ispat. Hiçbir terim 2'ye ulaşmaz, bu yüzden tutulan aralıklar $[1, 3]$, $[1, 2]$, $[1.5, 2]$, $[1.75, 2]$ ve $[1.875, 2]$'dir. Bunlar 2 limitine doğru daralır.
:::

Teorem, S18'de olduğu gibi, gerçek sayıların tamlığını ispatsız kabul eder. Rasyonel sayılarda teorem geçerli değildir: Heron kuralının terimleri kesirlerdir, $x_1$'den sonra azalırlar ve 1'in üstünde kalırlar, ama hiçbir kesir onların limiti değildir.

## Hesap makinesi oyunu çözüldü

::: proposition prop:sql-cos (Kosinüs düğmesi)
$x_0$ herhangi bir gerçek sayı olsun ve $x_{n+1} = \cos x_n$ olsun. O zaman dizi, $\cos L = L$ eşitliğini sağlayan tek $L$ sayısına yakınsar ve $L = 0.739\,085\ldots$ olur.
:::

::: proof
$[0, 1]$ içindeki $a$ ve $b$ için @prop:sql-inside önermesinin ispatı şunu verir:
$$ |\cos a - \cos b| = 2\left|\sin\frac{a + b}{2}\right|\left|\sin\frac{a - b}{2}\right| \le \sin 1 \cdot |a - b|, $$
çünkü $\frac{a + b}{2}$, $[0, 1]$ içindedir ve orada sinüs artar ve en çok $\sin 1 = 0.841\ldots$ olur. Ayrıca kosinüs $[0, 1]$ üzerinde azalır ve bu aralığı $[\cos 1, 1] = [0.540\ldots, 1]$ içine gönderir.

Önce $x_0 = 1$ olsun. O zaman bütün terimler $[0, 1]$ içinde yer alır. $x_2 = 0.857\ldots < x_0$ olduğu için kosinüs $x_3 > x_1$ verir ve yine $x_4 < x_2$ olur. Tümevarımla çift indisli terimler azalır, tek indisli terimler artar. @thm:sql-monotone gereğince bunların $A$ ve $B$ limitleri vardır. @prop:sql-inside gereğince $B = \cos A$ ve $A = \cos B$ olur. O zaman $\sin 1 < 1$ olmak üzere $|A - B| \le \sin 1 \cdot |A - B|$ olur, bu yüzden $A = B$ olur. Buna $L$ deyin. O zaman $\cos L = L$ olur ve bütün terimler $L$'ye yakınsar.

Şimdi $x_0$ herhangi bir sayı olsun. O zaman $x_1$, $[-1, 1]$ içinde, $x_2 = \cos x_1$ ise $[\cos 1, 1]$ içinde yer alır. $n = 2$'den itibaren bütün terimler $[0, 1]$ içinde yer alır ve şu eşitsizlik geçerlidir:
$$ |x_{n+1} - L| = |\cos x_n - \cos L| \le \sin 1 \cdot |x_n - L|. $$
Böylece $|x_n - L| \le (\sin 1)^{n-2}\,|x_2 - L|$ olur ve bu, 0'a yakınsar. Eğer $\cos L' = L'$ ise $x_0 = L'$ başlangıcı sabit $L'$ dizisini verir ve bu dizi $L$'ye yakınsamak zorundadır, yani $L' = L$ olur.
:::

İspat, hesap makinesinin hızını da açıklar. $L$ yakınında hata her basışta yaklaşık $\sin L = 0.67$ çarpanıyla küçülür, bu yüzden on basış yalnızca yaklaşık iki basamak kazandırır. Basamakların ikiye katlandığı Heron kuralı çok daha hızlıdır.

::: check chk:sql-growth
1. $a_n = n^2 - 10n$ dizisi için, her $n \ge N$ olduğunda $a_n > 1000$ olacak şekilde bir $N$ bulun.
2. Oran testini kullanarak $\frac{n^3}{3^n} \to 0$ olduğunu gösterin.
3. $n^{100}$ ile $1.01^n$ dizilerinden hangisi daha hızlı büyür? $n = 100$ için hangisi daha büyüktür?
4. $a_1 = 1$, $a_{n+1} = \sqrt{2 + a_n}$ dizisi artar ve 2'nin altında kalır. @thm:sql-monotone bu dizi hakkında ne söyler ve limit kaçtır?
:::
