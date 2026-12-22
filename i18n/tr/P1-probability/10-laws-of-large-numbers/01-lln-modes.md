---
title: Üç tür yakınsama
source: content/P1-probability/10-laws-of-large-numbers/01-lln-modes.md
source_hash: "39803435"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a_n$ sayı dizisi, $|a_n - a|$ küçüldüğünde ve küçük kaldığında $a$'ya yakınsar. $X_n$ rastgele değişken dizisi, $\Omega$ üzerinde tanımlı fonksiyonlardan oluşan bir dizidir ve her $\omega$ sonucu için $X_n(\omega)$ sayı dizisini elde ederiz. Her $\omega$ için $X_n(\omega) \to X(\omega)$ olmasını isteyebiliriz. Yazı tura atmada bu istek fazladır. “Hep yazı” sonucu $\Omega$ içindedir ve bu sonuç için tura oranı her $n$ için 0'dır. Yani tura oranı her sonuçta $\frac12$'ye yakınsamaz. Çoğu sonuçta yakınsar ve bunu hangi anlamda söylediğimizi kesinleştirmemiz gerekir. Olasılık teorisi üç tür yakınsama kullanır ve bu kısım onları tanımlar.

## Olasılıkta yakınsama

Birinci tür, her büyük $n$ için büyük bir hatanın olasılığının küçük olmasını ister.

::: definition def:convergence-in-probability (Olasılıkta yakınsama)
$X, X_1, X_2, \ldots$ aynı olasılık uzayında tanımlı rastgele değişkenler olsun. Her $\varepsilon > 0$ için şu koşul sağlanıyorsa dizi $X$'e **olasılıkta yakınsar** (converges in probability):
$$ \mathbb{P}(|X_n - X| > \varepsilon) \to 0 \quad \text{şu durumda: } n \to \infty . $$
Bunu $X_n \xrightarrow{\mathbb{P}} X$ diye yazarız.
:::

::: lean def:convergence-in-probability
:::

$X_n$, $[0, \frac1n]$ üzerinde düzgün olsun. O zaman $\frac1n \le \varepsilon$ olur olmaz $\mathbb{P}(|X_n - 0| > \varepsilon) = 0$ olur, bu yüzden $X_n \xrightarrow{\mathbb{P}} 0$. $X_n$, $\frac1n$ olasılıkla $n$, aksi hâlde 0 olsun. O zaman $\mathbb{P}(|X_n| > \varepsilon) \le \frac1n$ olur, dolayısıyla yine $X_n \xrightarrow{\mathbb{P}} 0$, oysa her $n$ için $\mathbb{E}[X_n] = 1$'dir. Olasılıkta yakınsama ortalamalar hakkında hiçbir şey söylemez: küçük olasılıklı büyük bir değer onu bozmaz.

## Hemen hemen kesin yakınsama

İkinci tür, tek bir sonuç için $X_1(\omega), X_2(\omega), \ldots$ dizisinin tamamına bakar.

::: definition def:almost-sure-convergence (Hemen hemen kesin yakınsama)
$X, X_1, X_2, \ldots$ aynı olasılık uzayında tanımlı rastgele değişkenler olsun. Şu koşul sağlanıyorsa dizi $X$'e **hemen hemen kesin yakınsar** (converges almost surely):
$$ \mathbb{P}\big(\{\omega : X_n(\omega) \to X(\omega)\}\big) = 1 . $$
Bunu $X_n \to X$ h.h.k. ya da $X_n \xrightarrow{\text{h.h.k.}} X$ diye yazarız.
:::

::: lean def:almost-sure-convergence
:::

Tanımdaki küme bir olaydır. Limit tanımına göre $X_n(\omega) \to X(\omega)$ olması, her $k \ge 1$ için, tüm $n \ge N$ değerlerinde $|X_n(\omega) - X(\omega)| \le \frac1k$ olacak biçimde bir $N$ bulunması demektir. Yani şu eşitlik vardır:
$$ \{X_n \to X\} = \bigcap_{k \ge 1} \bigcup_{N \ge 1} \bigcap_{n \ge N} \Big\{ |X_n - X| \le \tfrac1k \Big\} , $$
ve olayların sayılabilir birleşimleri ile kesişimleri de olaydır (@def:sigma-algebra). Tümleyeni, dizinin $X$'e yakınsamadığı olaydır.

Yazı tura atmada @sec:lln-strong-law kısmındaki güçlü yasa, tura oranının hemen hemen kesin olarak $\frac12$'ye yakınsadığını söyler. “Hep yazı” sonucu istisna kümesindedir ve başka birçok sonuç da öyledir, örneğin turaların yalnızca $1, 4, 9, 16, \ldots$ numaralı atışlarda geldiği bütün diziler. Ama istisna kümesinin olasılığı 0'dır.

## Dağılımda yakınsama

Üçüncü tür yalnızca dağılımları karşılaştırır. Değişkenlerin aynı olasılık uzayında olmasına gerek yoktur.

::: definition def:convergence-in-distribution (Dağılımda yakınsama)
$X, X_1, X_2, \ldots$ dağılım fonksiyonları $F, F_1, F_2, \ldots$ olan rastgele değişkenler olsun. Şu koşul sağlanıyorsa dizi $X$'e **dağılımda yakınsar** (converges in distribution):
$$ F_n(x) \to F(x) \quad \text{şu koşulu sağlayan her } x \text{ için: } F \text{ orada süreklidir.} $$
Bunu $X_n \xrightarrow{d} X$ diye yazarız.
:::

::: lean def:convergence-in-distribution
:::

Neden yalnızca süreklilik noktalarında? Sabitler olarak $X_n = \frac1n$ ve $X = 0$ olsun. Makul her yakınsama kavramı $X_n \to X$ vermelidir. Ama her $n$ için $F_n(0) = \mathbb{P}(\frac1n \le 0) = 0$ iken $F(0) = 1$'dir. 0 noktası $F$'nin bir sıçrama noktasıdır ve tanım onu yok sayar. Her $x \ne 0$ için $F_n(x) \to F(x)$ olur. Bölüm 11 dağılımda yakınsamayı ayrıntılı inceler, çünkü merkezî limit teoremi bu türden bir ifadedir.

## Üçü birbiriyle nasıl ilişkilidir

::: proposition prop:as-implies-probability (Hemen hemen kesin yakınsama olasılıkta yakınsamayı gerektirir)
$X_n \to X$ hemen hemen kesin ise $X_n \xrightarrow{\mathbb{P}} X$ olur.
:::

::: proof
$\varepsilon > 0$ sabit olsun ve $A_N = \bigcup_{n \ge N} \{|X_n - X| > \varepsilon\}$ olsun. Bu, $N$ anından sonraki en az bir hatanın $\varepsilon$'dan büyük olduğu olaydır. $A_N$ olayları azalır. $\omega$ her $A_N$ içindeyse sonsuz çoklukta $n$ için $|X_n(\omega) - X(\omega)| > \varepsilon$ olur ve $X_n(\omega) \not\to X(\omega)$ olur. Yani $\bigcap_N A_N \subseteq \{X_n \not\to X\}$ olur; bu olayın olasılığı 0'dır. Olasılığın yukarıdan sürekliliğine göre (@thm:continuity-of-probability), $\mathbb{P}(A_N) \to \mathbb{P}(\bigcap_N A_N) = 0$ olur. $\{|X_N - X| > \varepsilon\} \subseteq A_N$ olduğundan $\mathbb{P}(|X_N - X| > \varepsilon) \to 0$ da olur.
:::

::: lean prop:as-implies-probability
:::

::: proposition prop:lln-probability-implies-distribution (Olasılıkta yakınsama dağılımda yakınsamayı gerektirir)
$X_n \xrightarrow{\mathbb{P}} X$ ise $X_n \xrightarrow{d} X$ olur.
:::

::: proof
$F_n$ ve $F$ dağılım fonksiyonları olsun, $x$ de $F$'nin bir süreklilik noktası olsun ve $\varepsilon > 0$ alalım. $X_n \le x$ ise $X \le x + \varepsilon$ ya da $|X_n - X| > \varepsilon$ olur. Yani
$$ F_n(x) \le F(x + \varepsilon) + \mathbb{P}(|X_n - X| > \varepsilon) . $$
Aynı biçimde, $X \le x - \varepsilon$ ise $X_n \le x$ ya da $|X_n - X| > \varepsilon$ olur, bu yüzden $F(x - \varepsilon) \le F_n(x) + \mathbb{P}(|X_n - X| > \varepsilon)$. $n \to \infty$ olsun. Büyük hata olasılıkları 0'a gider ve
$$ F(x - \varepsilon) \le \liminf_n F_n(x) \le \limsup_n F_n(x) \le F(x + \varepsilon) . $$
Şimdi $\varepsilon \to 0$ olsun. $F$, $x$'te sürekli olduğundan iki uç da $F(x)$'e gider ve böylece $F_n(x) \to F(x)$ olur.
:::

::: lean prop:lln-probability-implies-distribution
:::

Karşıtları doğru değildir. @fig:lln-modes gerektirmeleri ve geri dönüşü engelleyen örnekleri gösteriyor.

::: figure fig:lln-modes {fig=p1-modes-of-convergence width=0.9}
Üç tür yakınsama. Düz ok bir gerektirmedir. Çarpı konmuş ok, geçerli olmayan bir gerektirmedir ve yanında bunu gösteren örnek vardır. Kesikli ok, etiketindeki ek koşul altında geçerlidir ve bunu @lem:lln-fast-convergence ispatlar.
:::

::: example ex:lln-typewriter (Daktilo: olasılıkta yakınsar ama hemen hemen kesin yakınsamaz)
$\Omega = [0, 1]$ olsun ve üzerinde düzgün olasılık alalım. $[0, 1]$'i önce 2 yarıya, sonra 4 çeyreğe, sonra 8 sekizde bire bölün ve parçaları şu sırayla dizin: $[0, \frac12], [\frac12, 1], [0, \frac14], [\frac14, \frac12], \ldots$. $X_n$, $n$ numaralı parçanın gösterge fonksiyonu olsun. @fig:lln-typewriter ilk parçaları gösteriyor. $n$ numaralı parçanın uzunluğu $2^{-k}$'dır; burada $2^k \le n + 1 < 2^{k+1}$. Yani her $\varepsilon \in (0, 1)$ için $\mathbb{P}(X_n > \varepsilon) \le 2^{-k} \to 0$ olur ve $X_n \xrightarrow{\mathbb{P}} 0$.

Ama her $\omega \in [0, 1]$, her kuşağın en az bir parçası içindedir. Bu yüzden sonsuz çoklukta $n$ için $X_n(\omega) = 1$ olur. İkinci kuşaktan itibaren her kuşağın $\omega$'yı kaçıran parçaları da olduğundan sonsuz çoklukta $n$ için $X_n(\omega) = 0$ olur. $X_n(\omega)$ dizisi hiçbir $\omega$ için yakınsamaz. Küçük uzunluklu bir blok, bir daktilonun kafası gibi aralığın üzerinden tekrar tekrar geçer ve her geçişte her noktaya uğrar.
:::

::: figure fig:lln-typewriter {fig=p1-typewriter width=1}
Daktilo dizisi. Her satır bir $X_n$'dir: vurgulu çubuk, $X_n = 1$ olan kümedir. Çubuklar kısalır, bu yüzden $\mathbb{P}(X_n = 1) \to 0$. Ama her kuşak $[0, 1]$'in tamamını tarar, bu yüzden $\omega = 0.6$ noktasındaki gri dikey çizgi her kuşakta bir çubukla kesişir ve $X_n(0.6)$ yakınsamaz.
:::

::: example ex:lln-flip (Dağılımda yakınsar ama olasılıkta yakınsamaz)
$X$, her biri $\frac12$ olasılıkla 0 ya da 1 olsun ve her $n$ için $X_n = 1 - X$ olsun. O zaman $X_n$'in dağılımı $X$'inkiyle aynıdır, yani $F_n = F$ ve $X_n \xrightarrow{d} X$. Ama her sonuçta $|X_n - X| = 1$ olduğundan $X_n$, $X$'e olasılıkta yakınsamaz. Dağılımda yakınsama yalnızca dağılımları görür, her sonuçtaki değerleri görmez.
:::

Olasılıkta yakınsamadan geri dönmenin bir yolu vardır. Büyük hata olasılıkları toplamları sonlu olacak kadar hızlı 0'a giderse yakınsama hemen hemen kesindir. Güçlü yasa için araç budur.

::: lemma lem:lln-fast-convergence (Olasılıkta hızlı yakınsama)
$X, X_1, X_2, \ldots$ aynı olasılık uzayında tanımlı rastgele değişkenler olsun. Her $\varepsilon > 0$ için $\sum_n \mathbb{P}(|X_n - X| > \varepsilon) < \infty$ ise $X_n \to X$ hemen hemen kesin olur.
:::

::: proof
$k \ge 1$ sabit olsun ve $B_k$, sonsuz çoklukta $n$ için $|X_n - X| > \frac1k$ olduğu olay olsun. Borel ve Cantelli'nin birinci lemması gereğince (@thm:borel-cantelli-first), $\mathbb{P}(B_k) = 0$. $B = \bigcup_k B_k$ olsun. Birleşim sınırına göre (@thm:union-bound), $\mathbb{P}(B) \le \sum_k \mathbb{P}(B_k) = 0$. $\omega \notin B$ ise her $k$ için yalnızca sonlu çoklukta $n$ için $|X_n(\omega) - X(\omega)| > \frac1k$ olur. Yani $X_n(\omega) \to X(\omega)$ olur ve bu, olasılığı 0 olan bir olayın dışında geçerlidir.
:::

::: lean lem:lln-fast-convergence
:::

::: pitfall pit:lln-same-space (Aynı uzayda iki değişken)
Olasılıkta yakınsama ve hemen hemen kesin yakınsama, aynı sonuçtaki $X_n(\omega)$ ve $X(\omega)$ değerlerini karşılaştırır, bu yüzden bütün değişkenler aynı olasılık uzayında bulunmalıdır. Dağılımda yakınsama yalnızca dağılım fonksiyonlarını karşılaştırır. “$n$ atışta tura sayısı, standartlaştırılınca, bir normal değişkene dağılımda yakınsar” cümlesinin anlamı vardır. “Bir normal değişkene olasılıkta yakınsar” cümlesinin ise, hangi normal değişken ve hangi uzayda olduğu söylenmedikçe anlamı yoktur.
:::

::: check chk:lln-modes
1. $X_n$, $[-\frac1n, \frac1n]$ üzerinde düzgün olsun. $X_n$ olasılıkta yakınsar mı? Hangi limite?
2. Bir $X$ rastgele değişkeni için $X_n = X + \frac{1}{n}$ olsun. $X_n$'in $X$'e hemen hemen kesin yakınsadığını gösterin.
3. @ex:lln-typewriter örneğinde ilk 14 değişken arasında $X_n(0.6) = 1$ olan bütün $n$ değerlerini bulun.
:::
