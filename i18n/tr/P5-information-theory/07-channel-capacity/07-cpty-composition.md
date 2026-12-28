---
title: Birçok kullanım, birkaç kanal
source: content/P5-information-theory/07-channel-capacity/07-cpty-composition.md
source_hash: "70de4f2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kanalın tek bir kullanımı nadiren yeterlidir. Bu kısım, kullanımlardan oluşan bir kelimenin, yan yana duran iki kanalın ve iki kanal arasında bir seçimin kapasitesini hesaplar. Sonunda, hiçbir hataya izin verilmezse geriye ne kaldığını sorarız.

## Birçok kullanım

::: theorem thm:cpty-n-letters (Kelimeler en çok toplam kadar taşır) {lean="none: not in Mathlib"}
$W_1, \ldots, W_n$ kanallar olsun; $W_i$, $\mathcal{X}_i$'den $\mathcal{Y}_i$'ye gitsin. $X^n$, herhangi bir ortak dağılımı olan rastgele bir kelime olsun ve $X^n = x^n$ verildiğinde $Y^n$ çıktısının olasılığı $\prod_i W_i(y_i \mid x_i)$ olsun. O zaman
$$ I(X^n; Y^n) \le \sum_{i=1}^n I(X_i; Y_i) \le \sum_{i=1}^n C(W_i) . $$ {#eq:cpty-n-letters}
$X_1, \ldots, X_n$ bağımsızsa birinci eşitsizlik bir eşitliktir.
:::

::: proof
Ortak dağılımı $x_i$ ve $y_i$ dışındaki bütün harfler üzerinden toplayın. Bu, $\mathbb{P}(X_i = x, Y_i = y) = \mathbb{P}(X_i = x) W_i(y \mid x)$ verir. Demek ki $(X_i, Y_i)$ ikilisi $W_i$ kanalına aittir ve $I(X_i; Y_i) \le C(W_i)$'dir. Bu, ikinci eşitsizliktir.

Olasılığı pozitif olan bir $x^n$ kelimesi sabitleyin. $X^n = x^n$ verildiğinde $Y^n$'nin harfleri bağımsızdır. @cor:entr-subadditivity gereğince $H(Y^n \mid X^n = x^n) = \sum_i H(W_i(\cdot \mid x_i))$'dir. $x^n$ üzerinden ortalama şudur:
$$ H(Y^n \mid X^n) = \sum_{i=1}^n H(Y_i \mid X_i) . $$
Aynı sonuç gereğince $H(Y^n) \le \sum_i H(Y_i)$'dir. Çıkarır ve @eq:mutu-forms eşitliğini kullanırız:
$$ I(X^n; Y^n) = H(Y^n) - H(Y^n \mid X^n) \le \sum_{i=1}^n \big( H(Y_i) - H(Y_i \mid X_i) \big) = \sum_{i=1}^n I(X_i; Y_i) . $$
Girdiler bağımsızsa $X^n$ ile $Y^n$'nin ortak dağılımı $i$ üzerinden bir çarpımdır. Demek ki çıktılar da bağımsızdır ve $H(Y^n) = \sum_i H(Y_i)$ olur.
:::

Demek ki daktilo, kelimelerin her seçimi için, $n$ vuruşta en çok $n \log 13$ bit taşır. Teoremin belleksiz bir kanala ihtiyacı vardır. @ex:cpty-one-noise içinde her $I(X_i; Y_i)$ 0'dır, ama kelime $n - 1$ bit taşıyabilir. Teoremin geri beslemesiz bir kullanıma da ihtiyacı vardır, çünkü ispatta ortak dağılım kullanılır.

*Yan yana* duran iki kanal, çarpım kanalını oluşturur. Bunun girdileri $(x_1, x_2)$ ikilileridir ve $(y_1, y_2)$ çıktısı için olasılığı $W_1(y_1 \mid x_1) W_2(y_2 \mid x_2)$'dir. $n$ kanalın çarpımı, her kanal için bir çarpanla, aynı şekilde tanımlanır.

::: corollary cor:cpty-product (Yan yana kanallar) {lean="none: not in Mathlib"}
$W_1, \ldots, W_n$ kanallarının çarpımının kapasitesi $C(W_1) + \cdots + C(W_n)$'dir. Özel olarak $C(W^n) = n \, C(W)$'dir.
:::

::: proof
Teorem her girdi dağılımı için üst sınırı verir. $X_i$'nin dağılımı $W_i$ için en iyi olmak üzere, bağımsız girdiler alın. O zaman bilgi $\sum_i I(X_i; Y_i) = \sum_i C(W_i)$ olur.
:::

## İki kanal arasında bir seçim

Şimdi gönderici her seferinde iki kanaldan yalnızca birini kullansın. İki kanalın ortak bir girdi harfi ve ortak bir çıktı harfi yoktur, bu yüzden okuyucu hangisinin kullanıldığını görür. Bu, kanalların *toplamıdır*. Matrisinde iki matris köşegen üzerinde durur ve başka her yerde sıfırlar vardır.

::: proposition prop:cpty-sum (İki kanalın toplamı) {lean="none: not in Mathlib"}
$W_1$ ve $W_2$ kanallarının kapasiteleri $C_1$ ve $C_2$ olsun. Toplamlarının $C$ kapasitesi şunu sağlar:
$$ 2^C = 2^{C_1} + 2^{C_2} . $$ {#eq:cpty-sum}
En iyi bir dağılım $W_1$'i $\mu = 2^{C_1 - C}$ olasılıkla kullanır ve her kanalın içinde o kanalın en iyi bir dağılımıdır.
:::

::: proof
Bir dağılım $W_1$'i $\lambda$ olasılıkla kullansın; $W_1$ içindeki dağılım $p_1$, $W_2$ içindeki dağılım $p_2$ olsun. $\lambda$, 0 ya da 1 ise bu iki dağılımdan biri keyfîdir. $U$, kullanılan kanala göre 1 ya da 2 olsun. $U$, $Y$ çıktısının bir fonksiyonudur, çünkü çıktı alfabeleri ayrıktır. Demek ki @thm:entr-chain-rule bize $H(Y) = H(U, Y) = H(U) + H(Y \mid U)$ verir ve bu $h(\lambda) + \lambda H(p_1 W_1) + (1 - \lambda) H(p_2 W_2)$'dir. @eq:mutu-ipw gereğince toplamın bilgisi şudur:
$$ I = h(\lambda) + \lambda I(p_1, W_1) + (1 - \lambda) I(p_2, W_2) \le h(\lambda) + \lambda C_1 + (1 - \lambda) C_2 , $$
eşitlik, $p_1$ ve $p_2$ en iyi dağılımlarsa sağlanır. $S = 2^{C_1} + 2^{C_2}$ ve $\mu = 2^{C_1}/S$ olsun. O zaman $0 < \mu < 1$, $C_1 = \log S + \log \mu$ ve $C_2 = \log S + \log(1 - \mu)$'dür. Demek ki sağ taraf şudur:
$$ \log S + h(\lambda) + \lambda \log \mu + (1 - \lambda) \log (1 - \mu) = \log S - d(\lambda \,\Vert\, \mu) . $$
@thm:mutu-nonnegative gereğince bu, en büyük değeri olan $\log S$'yi ancak ve ancak $\lambda = \mu$ ise alır.
:::

Demek ki $2^C$ harfleri sayar. Kapasitesi $C$ olan bir kanal, gürültüsüz $2^C$ harf değerindedir ve bir seçim bu sayıları toplar.

::: example ex:cpty-silence (Bir bit ya da sessizlik)
Gürültüsü 0.1 olan ikili simetrik kanalı alın ve gönderici sessiz de kalabilsin. Okuyucu sessizliği her zaman fark eder. Sessiz bir harf, tek girdili bir kanaldır; dolayısıyla kapasitesi 0'dır ve $2^0 = 1$ harf sayılır. Bit $2^{0.531} = 1.445$ harf sayılır. Demek ki
$$ C = \log (1.445 + 1) = 1.290 . $$
En iyi gönderici $\frac1{2.445} = 0.409$ olasılıkla sessizdir. Sessizlik olanağı kapasiteyi iki katından fazlasına çıkarır.
:::

@fig:cpty-parallel iki yolu gösteriyor. Gürültüsü 0.1 olan iki gürültülü bit yan yana durursa kapasite 1.062'dir. Bir seçim olarak kapasiteleri $\log (2 \cdot 1.445) = 1.531$'dir, çünkü seçimin kendisi gürültüsüz bir bittir.

::: figure fig:cpty-parallel {fig=p5-cpty-parallel width=1.0 panels=2}
Gürültülü bir biti ve ikinci bir kanalı kullanmanın iki yolu. Sol: yan yana; her seferinde ikisi de kullanılır ve kapasiteler toplanır. Sağ: bir seçim; her seferinde ikisinden biri kullanılır ve $2^{C}$ sayıları toplanır.
:::

## Hiç hata olmadan

Kapasitenin, küçük ama 0 olmayan hatalar için sınır olduğu ortaya çıkacak. Okuyucu hiçbir zaman yanılmamalıysa ne gönderebiliriz?

Farklı iki $x$ ve $x'$ girdi harfi, bir $y$ çıktısı için $W(y \mid x) > 0$ ve $W(y \mid x') > 0$ ise *karıştırılabilir*. Köşeleri girdi harfleri olan ve karıştırılabilen harfler arasında bir ayrıt bulunan bir çizge çizin. Farklı iki $x^n$ ve $z^n$ kelimesi, aynı çıktı kelimesini verebiliyorlarsa karıştırılabilir. @eq:cpty-memoryless gereğince bu, her yerde $x_i = z_i$ olması ya da $x_i$ ile $z_i$'nin karıştırılabilmesi demektir. $\alpha_n$, hiçbir ikisi karıştırılamayacak biçimde seçilebilen $n$ uzunluğundaki kelimelerin en büyük sayısı olsun. $n = 1$ için bu, çizgenin bağımsızlık sayısıdır.

::: proposition prop:cpty-zero-limit (Limit vardır) {lean="none: not in Mathlib"}
Her $W$ kanalı için $\frac1n \log \alpha_n$ sayıları supremumlarına yakınsar ve bu limit 0 ile $C(W)$ arasındadır.
:::

::: proof
$a_n = \log \alpha_n$ ve $a_0 = 0$ olsun. Bir kelimeye her zaman izin vardır, bu yüzden $a_n \ge 0$'dır. $m$ uzunluğunda $\alpha_m$ kelimelik iyi bir küme ve $n$ uzunluğunda $\alpha_n$ kelimelik iyi bir küme alın ve birincinin her kelimesini ikincinin her kelimesiyle birleştirin. Birleştirilmiş farklı iki kelime, iki parçadan birinde farklıdır ve orada karıştırılamazlar. Demek ki $a_{m+n} \ge a_m + a_n$'dir.

*Limit.* $s$, $\frac{a_n}n$ sayılarının supremumu olsun. $\alpha_n \le |\mathcal{X}|^n$ olduğundan $s$ en çok $\log |\mathcal{X}|$'tir. $\varepsilon > 0$ olsun ve $\frac{a_m}m > s - \varepsilon$ olan bir $m$ seçin. $n \ge m$ için, $0 \le r < m$ olmak üzere $n = km + r$ yazın. O zaman $a_n \ge k a_m + a_r \ge k a_m$ ve
$$ s \ge \frac{a_n}n \ge \frac{km}n \cdot \frac{a_m}m \ge \Big( 1 - \frac mn \Big) \frac{a_m}m . $$
Sağ taraf bütün büyük $n$'ler için $s - \varepsilon$'dan büyüktür. Demek ki $\frac{a_n}n \to s$.

*Sınır.* $X^n$, $\alpha_n$ kelimelik iyi bir küme üzerinde düzgün dağılsın. Çıktı kelimesi girdi kelimesini belirler. Demek ki $I(X^n; Y^n) = H(X^n) = \log \alpha_n$'dir ve @thm:cpty-n-letters gereğince bu en çok $n C$'dir.
:::

::: definition def:cpty-zero-error (Sıfır hata kapasitesi) {lean="none: not in Mathlib"}
$W$ kanalının **sıfır hata kapasitesi** (zero-error capacity) şudur:
$$ C_0(W) = \lim_{n \to \infty} \frac1n \log \alpha_n . $$ {#eq:cpty-zero-error}
:::

Matriste yalnızca sıfırların yerleri önemlidir. $0 < \varepsilon < 1$ olan ikili simetrik kanal için bütün kelimeler karıştırılabilir; dolayısıyla, $\varepsilon$ ne kadar küçük olursa olsun, $\alpha_n = 1$ ve $C_0 = 0$'dır. 26 tuşlu daktilo için 13 güvenli tuş $C_0 \ge \log 13 = C$ verir, demek ki $C_0 = C$'dir.

::: example ex:cpty-pentagon (Beş tuş)
Daktilonun yalnızca 5 tuşu olsun: $0, 1, 2, 3, 4$. @eq:cpty-typewriter içindeki gibi bilgi $H(Y) - 1$'dir ve düzgün dağılım en büyük değer olan $C = \log 5 - 1 = \log \frac52 = 1.322$'yi verir. Çizge, uzunluğu 5 olan bir döngüdür ve $\alpha_1 = 2$'dir. Demek ki bir vuruş hatasız 1 bit taşır.

2 uzunluğundaki kelimeler daha iyisini yapar. Beş $(i, 2i \bmod 5)$ kelimesini alın, yani
$$ (0, 0), \quad (1, 2), \quad (2, 4), \quad (3, 1), \quad (4, 3) . $$
Bunlardan ilk harfleri $i \ne j$ olan ikisi, ancak $i - j$ ve $2(i - j)$'nin ikisi de 5 modülünde $1$ ya da $-1$ ise karıştırılabilir. Ama $i - j = \pm 1$ ise $2(i - j) = \pm 2$'dir. Demek ki $\alpha_2 \ge 5$'tir, oysa tek tek harfler yalnızca $2^2 = 4$ kelime verir.

Beşten çok kelime olanaksızdır. $i$ ya da $i + 1$ ile başlayan kelimeler arasında ilk harfler eşittir ya da karıştırılabilir. Demek ki ikinci harfler farklı olmalı ve hiçbir zaman karıştırılmamalıdır; böyle en çok 2 kelime vardır. Bunu $i$'nin beş değeri üzerinden toplayın. Her kelime iki kez sayılır, dolayısıyla $2 \alpha_2 \le 10$'dur. Buradan $\alpha_2 = 5$ ve
$$ C_0 \ge \tfrac12 \log 5 = 1.161 . $$
:::

@fig:cpty-pentagon beş kelimeyi gösteriyor. Shannon böyle beş kelimeyi 1956'da buldu [@shannon1956]. László Lovász 1979'da daha uzun kelimelerin yardımcı olmadığını ispatladı: $C_0 = \frac12 \log 5$ [@lovasz1979a]. Onun çizgeler için olan sınırı, bu ciltte bulunmayan araçlar gerektirir.

::: figure fig:cpty-pentagon {fig=p5-cpty-pentagon width=1.0 panels=2}
Sol: beş tuş; karıştırılabilen tuşlar arasında bir ayrıt vardır. Sağ: 2 uzunluğundaki 25 kelime. İşaretli beş kelime ikişer ikişer güvenlidir. Boyalı kare, (1, 2) kelimesi için mümkün olan dört çıktıyı gösterir.
:::

7 tuş için $C_0$, 2026-12-27 itibarıyla bilinmiyor. Lovász'ın sınırı $2^{C_0} \le 3.3177$ verir. Pjotr Buys, Sven Polak ve Jeroen Zuiddam'ın Temmuz 2026 tarihli bir ön baskısı, Lean'de kontrol edilmiş bir ispatla $2^{C_0} \ge 3.258805$ verir [@buys2026]. Ravi Tandon'ın Ağustos 2026 tarihli bir ön baskısı bunu 3.258832'ye çıkarır [@tandon2026]. Daha sonraki iddialar biraz daha büyüktür, Aralık 2026'da yaklaşık 3.25886'ya kadar çıkar ve hepsi kontrol edilmiş değildir. Demek ki bir kanalın en iyi dağılımı kısa bir hesaptır, ama hatasız kapasitesi 7 uzunluğunda bir döngü için bile erişilmez olabilir.

::: check chk:cpty-composition
1. Bir göndericinin $\alpha = \frac12$ olan iki ikili silinti kanalı var. Her seferinde ikisi de kullanılırsa ve her seferinde ikisinden biri seçilirse kapasiteyi bulun.
2. $0 < \alpha < 1$ olan ikili silinti kanalının sıfır hata kapasitesi nedir?
3. $X_1$ hilesiz bir bit ve $X_2 = X_1$ olsun; ikisini de gürültüsü 0.1 olan ikili simetrik kanaldan gönderin. $I(X^2; Y^2)$, $2 \cdot 0.531$'e eşit midir?
:::
