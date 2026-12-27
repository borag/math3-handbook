---
title: İki dağılımı birbirinden ayırt etmek
source: content/C9-cryptography/01-security-definitions/04-secd-distinguish.md
source_hash: "0050b162"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir makinenin adil bitlerden oluşan anahtarlar üretmesi gerekir, ama bitlerinin her biri $0.6$ olasılıkla 1'dir. Elinize ya bu makineden ya da adil bir paradan gelen 100 bitlik bir şerit geçiyor. Şeritte 56 ya da daha fazla bir varsa “makine” diyorsunuz. Ne sıklıkla haklı çıkarsınız ve başka bir kural daha iyisini yapabilir mi?

::: definition def:secd-distinguisher (Ayırt edici)
$X$ ve $Y$, sonlu bir $S$ kümesinde değer alan rastgele değişkenler olsun. $S$'nin bir elemanını alan ve bir bit döndüren olasılıksal bir $\mathcal{D}$ algoritmasına **ayırt edici** (distinguisher) denir. Bu algoritma $X$ ve $Y$'nin dağılımlarını bilir ve bunlardan birinin bir değerini görür. Kendi rastgele seçimleri bu değerden bağımsızdır. Avantajı şudur:
$$ \mathrm{Adv}(\mathcal{D}) = \lvert \Pr[\mathcal{D}(X) = 1] - \Pr[\mathcal{D}(Y) = 1] \rvert . $$ {#eq:secd-distinguisher}
:::

Bu, iki dünyalı biçimdir. @prop:secd-two-forms gereğince, dünyayı $\mathcal{D}$ ile tahmin eden kişinin avantajı bu sayının yarısıdır.

::: proposition prop:secd-tv-optimal (En iyi ayırt edici)
$X$ ile $Y$ arasındaki bir ayırt edicinin en büyük avantajı, şu toplam varyasyon uzaklığıdır:
$$ \Delta(X, Y) = \frac12 \sum_{x \in S} \lvert \Pr[X = x] - \Pr[Y = x] \rvert . $$ {#eq:secd-tv}
Bu değere, $B = \{x : \Pr[X = x] > \Pr[Y = x]\}$ kümesinin bütün elemanlarında ve yalnızca onlarda 1 döndüren ayırt edici ulaşır.
:::

::: proof
$d(x) = \Pr[X = x] - \Pr[Y = x]$ ve $r(x) = \Pr[\mathcal{D}(x) = 1]$ olsun. $\mathcal{D}$'nin seçimleri girdisinden bağımsızdır, bu yüzden şu eşitlik geçerlidir:
$$ \Pr[\mathcal{D}(X) = 1] - \Pr[\mathcal{D}(Y) = 1] = \sum_{x \in S} r(x)\, d(x) . $$
$0 \le r(x) \le 1$ olduğundan bu toplam en çok $\sum_{x \in B} d(x)$ olur, bu da @prop:markov-tv-formula gereğince $\Delta(X, Y)$'ye eşittir. Toplam, en az negatif $d(x)$ değerlerinin toplamı kadardır. Bütün $d(x)$ değerlerinin toplamı 0'dır, bu yüzden o toplam $-\Delta(X, Y)$ olur. Böylece her avantaj $\Delta(X, Y)$ ile üstten sınırlanır. $B$ üzerinde $r = 1$ ve diğer yerlerde $r = 0$ için ilk sınır bir eşitliktir.
:::

::: algorithm alg:secd-distinguish (İki sonlu dağılımın en iyi ayırt edicisi)
1. girdi: bütün $x \in S$ için $X$'in $p(x)$ olasılıkları ve $Y$'nin $q(x)$ olasılıkları
2. $B := \emptyset$ ve $\delta := 0$
3. her $x \in S$ için:
4. $\quad$ $p(x) > q(x)$ ise $x$'i $B$'ye koyun ve $p(x) - q(x)$ farkını $\delta$'ya ekleyin
5. $B$ ve $\delta$'yı döndürün; burada ayırt edici $B$ üzerinde 1 cevabını verir ve avantajı $\delta = \Delta(X, Y)$ olur
:::

```go file=examples/C9/games/games.go region=distinguish
// Best returns the set where the law p is larger than the law q, and
// the advantage p(set) - q(set) of the adversary that says 1 on it.
func Best(p, q []float64) (set []bool, advantage float64) {
    set = make([]bool, len(p))
    for x := range p {
        if p[x] > q[x] {
            set[x] = true
            advantage += p[x] - q[x]
        }
    }
    return set, advantage
}
```

::: example ex:secd-biased (Yanlı anahtar)
$X$, $\Pr[1] = 0.6$ olan $n$ bağımsız bit, $Y$ de $n$ adil bit olsun. $j$ tane bir içeren bir kelimenin olasılıkları $0.6^j\, 0.4^{n - j}$ ve $2^{-n}$'dir. Demek ki $B$ yalnızca $j$'ye bağlıdır: çok sayıda bir içeren kelimelerden oluşur. $n = 10$ için bu, 6 ya da daha fazla bir içeren kelimelerin kümesidir ve @fig:secd-tv ile gösterilmiştir. $n = 100$ için küme 56 tane birden başlar, yani sizin kuralınız en iyisiydi. Uzaklıklar bir bit için $0.1$, 10 bit için $0.256150$ ve 100 bit için $0.685472$'dir. İki kaynak eşit olasılıklıysa 100 bit, $1/2 + 0.685472/2 = 0.842736$ olasılıkla doğru tahmin etmenizi sağlar.

Yanlı bitleri bir bit için anahtar olarak kullanın. 0'ın şifreli metni $0.6$ olasılıkla 1'dir, 1'in şifreli metni ise $0.4$ olasılıkla 1'dir. Fark $0.2$'dir ve tek mesajlı oyundaki avantaj $0.1$'dir.
:::

::: figure fig:secd-tv {fig=c9-secd-tv width=0.86}
10 bit içindeki birlerin sayısı; $P$, $\Pr[1] = 0.6$ için dağılım, $U$ ise adil bitler için dağılımdır. En iyi ayırt edici boyalı tarafta, yani 6 tane birden başlayarak, yanlı dağılımın daha büyük olduğu yerde 1 der. Avantajı olan $0.256150$, oradaki farkların toplamıdır.
:::

::: proposition prop:secd-tv-map (Bir dönüşüm uzaklığı hiçbir zaman artırmaz)
$f$, $S$'den sonlu bir $T$ kümesine bir dönüşüm olsun; $f$, $X$ ve $Y$'den bağımsız rastgele seçimler kullanabilir. O zaman $\Delta(f(X), f(Y)) \le \Delta(X, Y)$ olur.
:::

Nedeni kısadır: $f(X)$'i $f(Y)$'den ayırt eden kişi, önce $f$'yi uygulayarak $X$'i $Y$'den de ayırt edebilir. İspat @exr:secd-tv-map alıştırmasındadır. Demek ki sonradan yapılan hiçbir hesap, bir örneklemin gösterdiğine bir şey ekleyemez.

@fig:secd-biased içinde yanlı anahtarın uzaklığı uzunlukla birlikte büyür. Böyle bir uzaklık ne kadar hızlı büyüyebilir? Bitleri birer birer değiştirin ve aradaki dağılımlara bakın.

::: figure fig:secd-biased {fig=c9-secd-biased width=0.86}
Yanlı anahtarın düzgün dağılıma uzaklığı, bitlerin $n$ sayısına göre. Uzaklık 45 bitte $1/2$ değerini geçer ve 100 bitte $0.685472$ olur. Dik kesikli doğru, @eq:secd-product ile verilen $0.1\,n$ sınırıdır.
:::

::: theorem thm:secd-hybrid (Hibrit argüman)
$H_0, H_1, \ldots, H_k$, $k \ge 1$ olmak üzere, $S$'de değer alan rastgele değişkenler ve $\mathcal{D}$ bir ayırt edici olsun. $\delta_i = \Pr[\mathcal{D}(H_i) = 1] - \Pr[\mathcal{D}(H_{i-1}) = 1]$ ve $\delta = \Pr[\mathcal{D}(H_k) = 1] - \Pr[\mathcal{D}(H_0) = 1]$ diyelim.

1. Öyle bir $i$ vardır ki $1 \le i \le k$ ve $\lvert \delta_i \rvert \ge \lvert \delta \rvert / k$ olur.
2. $I$, $\{1, \ldots, k\}$ üzerinde düzgün dağılmışsa ve diğer her şeyden bağımsızsa $\Pr[\mathcal{D}(H_I) = 1] - \Pr[\mathcal{D}(H_{I-1}) = 1] = \delta / k$ olur.
:::

::: proof
$\delta_1 + \cdots + \delta_k$ toplamı teleskopik olarak $\delta$'ya iner. Bu yüzden $\lvert \delta \rvert \le \sum_i \lvert \delta_i \rvert$ olur ve her $\lvert \delta_i \rvert$, $\lvert \delta \rvert / k$'den küçük olsaydı toplam $\lvert \delta \rvert$'dan küçük olurdu. Bu, madde 1'i ispatlar. Toplam olasılık kuralı gereğince madde 2'nin sol tarafı $\frac1k \sum_i \delta_i = \delta/k$ olur.
:::

$H_i$'lere hibritler denir ve onlarla yapılan bir ispata **hibrit argüman** (hybrid argument) denir. Madde 1, hangi adımın $\mathcal{D}$ için iyi olduğunu söylemez. Madde 2 böyle bir bilgiye ihtiyaç duymaz ve sıradaki sonuç onu kullanır.

::: corollary cor:secd-many-samples (Birçok örnek)
$X$ ve $Y$, bir algoritmanın örnekleyebildiği rastgele değişkenler olsun. $\mathcal{D}$, $X$'in $k$ bağımsız kopyası ile $Y$'nin $k$ bağımsız kopyası arasında bir ayırt edici olsun. O zaman $X$ ile $Y$ arasında öyle bir $\mathcal{B}$ ayırt edicisi vardır ki $\mathrm{Adv}(\mathcal{B}) = \mathrm{Adv}(\mathcal{D})/k$ olur. Bu ayırt edici $\mathcal{D}$'yi bir kez çalıştırır ve $k - 1$ örnek çeker. Özel olarak şu geçerlidir:
$$ \Delta\bigl((X_1, \ldots, X_k), (Y_1, \ldots, Y_k)\bigr) \le k\, \Delta(X, Y) . $$ {#eq:secd-product}
:::

::: proof
Bileşenleri bağımsız olmak üzere $H_i = (X_1, \ldots, X_i, Y_{i+1}, \ldots, Y_k)$ olsun. O zaman $H_k$ yalnızca $X$'in kopyalarını, $H_0$ yalnızca $Y$'nin kopyalarını içerir. $z$ girdisi üzerinde $\mathcal{B}$, $I$'yı $\{1, \ldots, k\}$ kümesinden düzgün dağılımla çeker ve $\mathcal{D}(X_1, \ldots, X_{I-1}, z, Y_{I+1}, \ldots, Y_k)$ değerini döndürür; diğer bileşenleri kendisi örnekler. $z$, $X$'in bir kopyasıysa $\mathcal{D}$'nin girdisi $H_I$'nın dağılımına sahiptir. $z$, $Y$'nin bir kopyasıysa girdi $H_{I-1}$'in dağılımına sahiptir. @thm:secd-hybrid içindeki madde 2, $\mathrm{Adv}(\mathcal{B}) = \lvert \delta \rvert / k = \mathrm{Adv}(\mathcal{D})/k$ eşitliğini verir. En iyi $\mathcal{D}$ için @prop:secd-tv-optimal bunu @eq:secd-product eşitsizliğine dönüştürür.
:::

::: example ex:secd-hybrid (Üç adım)
Yanlı bir $X$ biti ve adil bir $Y$ biti ile $k = 3$ alın ve $\mathcal{D}$, iki ya da daha fazla bir gördüğünde 1 desin. $H_0, \ldots, H_3$ üzerinde 1 cevabının olasılıkları, @fig:secd-hybrid içindeki gibi, $0.5$, $0.55$, $0.6$ ve $0.648$'dir. Adımlar $0.05$, $0.05$ ve $0.048$'dir, toplamları da $0.148$'dir. Demek ki $\mathcal{B}$'nin avantajı $0.148/3$, yani yaklaşık $0.0493$'tür. Bir bitin en iyi ayırt edicisinin avantajı $0.1$'dir.
:::

::: figure fig:secd-hybrid {fig=c9-secd-hybrid width=0.95}
Üç bit için hibritler zinciri. $H_i$'de ilk $i$ bit yanlı, diğerleri adildir. Her hibritin altındaki sayı, $\mathcal{D}$'nin 1 deme olasılığıdır ve her okun üzerinde iki ucunun farkı yazar.
:::

::: pitfall pit:secd-hybrid-sampling (Hibritleri örneklemek kolay olmalıdır)
$\mathcal{B}$, diğer $k - 1$ bileşeni kendisi oluşturur. Bir dağılım $\mathcal{B}$'nin elinde olmayan bir gizli bilgiye bağlıysa bu adım başarısız olur ve hibrit argüman hiçbir şey ispatlamaz. Aynı gizli anahtar altındaki iki şifreli metin bu türdendir (@exr:secd-one-not-two).
:::

::: check chk:secd-distinguish
1. $\{1, 2, 3, 4\}$ üzerinde düzgün dağılmış $X$ ve $\{1, 2, 3\}$ üzerinde düzgün dağılmış $Y$ için $\Delta(X, Y)$'yi ve bir en iyi ayırt ediciyi bulun.
2. 10 bitlik yanlı anahtar için hibrit sınırı $10 \cdot 0.1 = 1$'dir. Gerçek uzaklık nedir ve bu neden bir çelişki değildir?
3. Bir ayırt edicinin, $X$'in ve $Y$'nin $2^{10}$ kopyası arasındaki avantajı $2^{-20}$'dir. @cor:secd-many-samples bir kopya için ne verir?
:::
