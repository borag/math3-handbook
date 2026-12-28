---
title: SAT zaman ya da alan gerektirir
source: content/D14-computational-complexity/04-polynomial-hierarchy/07-phie-fortnow.md
source_hash: "61b8ff27"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

25 Aralık 2026 itibarıyla hiç kimse, $\mathrm{SAT}$ kümesinin, bir $\varepsilon > 0$ için $n^{1 + \varepsilon}$ zaman gerektirdiğini @def:tihi-machine ile tanımlanan makineler üzerinde ispatlayamıyor. Ama aynı anda hem az zaman hem az alan kullanan bir makinenin olmadığı gösterilebilir.

## Model ve kod

Bu kısımdaki bütün makineler @def:tihi-machine ile tanımlanan makinelerdir ve alan @def:spcx-space içindeki gibidir. Aynı makine her girdide ikisini birden sağlıyorsa, bir makine bir kümeye *$t$ zamanda ve $s$ alanda* karar verir deriz.

Konjonktif normal biçimdeki formüllerin bir kodunu sabitleyelim. Kodun beş sembolü $0$, $1$, $+$, $-$ ve $;$ sembolleridir ve her biri üç bitle kodlanır. Bir literal, bir işaret ile onu izleyen, değişkenin numarasının yazımından oluşur. İşaret, değişken için $+$, değişkenin değillemesi için $-$ olur ve numaranın başında sıfırlar bulunabilir. Bir tümce, literallerinin listesi ile onu izleyen $;$ sembolüdür ve bir literal iki kez geçebilir. $\mathrm{SAT}$, sağlanabilir formüllerin kodlarının kümesidir. Bir $f$ fonksiyonuna, bütün $n \geq 1$ için $f(n) \leq n^d + d$ olacak şekilde bir $d$ sabiti varsa ve bir makine $\operatorname{bin}(n)$ girdisinden $\operatorname{bin}(f(n))$ değerini $\log n$ cinsinden polinom zamanda hesaplıyorsa *tertipli* deriz. Uzunluğu $0$ olan girdiyi makinelerimizin sonlu denetimi ele alır. Tertipli fonksiyonların toplamları ve çarpımları tertiplidir. Rasyonel $r > 0$ için $\lfloor n^r \rfloor$ ve $\lceil \log n \rceil^a$ da tertiplidir, çünkü ikili arama bir kökü bulur.

::: theorem thm:phie-fortnow (SAT için zaman ve alan) {lean="none: Mathlib has no such machines"}
Hiçbir $c$ sabiti için, $\mathrm{SAT}$ kümesine $c \, m^{1.2}$ zamanda ve $c \, m^{0.2}$ alanda karar veren bir makine yoktur; burada $m \geq 1$ girdinin uzunluğudur.
:::

Buna **sağlanabilirlik için zaman-alan ödünleşimi** (time-space tradeoff for satisfiability) denir; buradaki biçimi Fortnow ile Fortnow, Lipton, van Melkebeek ve Viglas vermiştir (@fortnow1997, @fortnowlipton2005). İspat için, bir $\mathrm{Sol}$ makinesinin $\mathrm{SAT}$ kümesine $c \, m^{1.2}$ zamanda ve $c \, m^{0.2}$ alanda karar verdiğini varsayalım.

## Bir niceleyiciyi çıkarmak

::: lemma lem:phie-solver (Hızlı bir çözücü tahminleri deterministik yapar) {lean="none: Mathlib has no such machines"}
$\mathrm{Sol}$ yukarıdaki gibi olsun. $T$ tertipli ve zaman kurulabilir olsun ve $L \in \mathrm{NTIME}(T)$ olsun. O zaman bir $a$ sabiti için, bir makine, uzunluğu $n \geq 2$ olan girdilerde, $L$ kümesine $O(T(n)^{1.2} (\log n)^a)$ zamanda ve $O(T(n)^{0.2} (\log n)^a)$ alanda karar verir.
:::

$L$ için formül bu alana göre fazla uzundur. Bu yüzden makine, $\mathrm{Sol}$ makinesinin okuduğu her harfi @thm:npcr-short-cook-levin teoreminin 3. maddesi ile hesaplar.

::: proof
*Formül.* $N$, $L$ kümesine $c_0 T$ zamanda karar versin. $T$ tertipli olduğundan @thm:npcr-short-cook-levin teoreminin 3. maddesi uygulanabilir. Bu maddenin ispatı gereğince, bir makine $\operatorname{bin}(n)$ girdisinden $\Phi_n$ formülünün tümcelerinin $K$ sayısını $\log n$ cinsinden polinom zamanda hesaplar. Ayrıca $\Phi_n$ formülünün bütün değişkenlerine yeten bir $b = O(\log n)$ basamak sayısını da hesaplar. $w_x$, $\varphi_x$ formülünün üç değişiklik yapılmış kodu olsun. $z_1 \cdots z_n = x$ eşitliğini sabitleyen $n$ tümce, bu sırayla, başta gelir. Her tümce, bir literal yinelenerek, kesin olarak üç literal alır. Her numara yazımı kesin olarak $b$ basamak alır. O zaman her tümcenin kodu aynı $W = 3 (3(b + 1) + 1)$ uzunluğundadır ve $w_x$ kelimesinin uzunluğu $m' = (n + K) W = O(T(n) (\log n)^2)$ olur. Madde 1 gereğince $x \in L$, ancak ve ancak $w_x \in \mathrm{SAT}$ ise doğrudur.

*Şeritler.* $D$ makinesinde $\mathrm{Sol}$ makinesinin çalışma şeritleri, $\mathrm{Sol}$ makinesinin girdi kafasının $h$ konumunu ikili yazımla tutan bir şerit ve bir tümcenin hesabı için şeritler vardır. $D$, $w_x$ kelimesini yazmadan, $\mathrm{Sol}$ makinesini $w_x$ üzerinde adım adım çalıştırır. Tümceler $0$'dan başlayarak numaralandığında, $w_x$ kelimesinin $h$ yerindeki harfi $j = \lfloor (h - 1)/W \rfloor$ tümcesinde, bu tümcenin $h - 1 - jW$ yerinde bulunur.

*Harfler.* $j \geq n$ ise $D$, $\Phi_n$ formülünün $j - n + 1$ numaralı tümcesini Madde 3 ile $\log n$ cinsinden polinom zamanda hesaplar. $j < n$ ise tümce $z_{j+1}$ değişkenini sabitler ve $D$, kendi girdisinin $x_{j+1}$ harfine ihtiyaç duyar. $\mathrm{Sol}$ makinesinin kafası bir adımda en çok bir hücre hareket ettiğinden $j$ en çok $1$ değişir. Bu yüzden $D$, girdi kafasını $j < n$ olduğu sürece $j + 1$ hücresinde, ondan sonra $n + 1$ hücresinde tutar ve $\mathrm{Sol}$ makinesinin her adımı için en çok bir hücre hareket ettirir. $h = 0$ ve $h = m' + 1$ yerleri boş sembol verir.

*Maliyet.* $D$ önce $x$ kelimesinin harflerini $O(n)$ zamanda sayar. Sonra $\mathrm{Sol}$ makinesinin her adımı $\log n$ cinsinden polinom zaman tutar. Böylece bir $a_0$ sabiti için zaman $O(n + m'^{1.2} (\log n)^{a_0}) = O(T(n)^{1.2} (\log n)^{2.4 + a_0})$, alan ise $O(m'^{0.2} + (\log n)^{a_0}) = O(T(n)^{0.2} (\log n)^{a_0})$ olur.
:::

## Bir niceleyici eklemek

Bir makinenin çalışmasını denetlemek için bir oyuncu $k$ parçanın uçlarındaki konfigürasyonları söyler, öbür oyuncu bir parça seçer (@fig:phie-speedup).

::: figure fig:phie-speedup {fig=d14-phie-speedup width=0.95}
Zamanı $t$ ve alanı $s$ olan bir makinenin $k$ parçaya kesilmiş çalışması. Birinci oyuncu $C_1, \dots, C_{k-1}$ konfigürasyonlarını söyler. İkinci oyuncu bir parça seçer, burada üçüncüyü, ve bir makine $C_2$ konfigürasyonunun $C_3$ konfigürasyonuna götürdüğünü denetler.
:::

::: lemma lem:phie-cut (Bir çalışmayı parçalara kesmek) {lean="none: Mathlib has no such machines"}
Bir $D$ makinesi $L$ kümesine $t$ zamanda ve $s$ alanda karar versin ve $k \geq 2$ olsun; burada $t$, $s \geq \log n$ ve $k$ tertiplidir ve $t(n) \leq k(n)^2 s(n)$ sağlanır. O zaman $\lambda(n) = O(k(n) s(n))$ olan tertipli bir $\lambda$ fonksiyonu ve, $m$ girdinin uzunluğu olmak üzere, bir $Q \in \mathrm{NTIME}(m + 1)$ kümesi vardır öyle ki uzunluğu en az $1$ olan bütün $x$ için şu sağlanır:
$$ x \in L \iff \exists C \in \{0, 1\}^{\lambda(|x|)} \; \langle x, C \rangle \notin Q . $$
:::

::: proof
$n$'deki değerler için $t$, $s$, $k$ ve $\lambda$ yazarız. $D$ makinesinin kabul etmeden önce şeritlerini silmesini ve kafalarını $0$ hücresine götürmesini sağlayabiliriz; böylece tek bir kabul eden konfigürasyonu, $C_{\mathrm{acc}}$, olur. Bu, $t$'yi bir sabitle çarpar. Yeni sınır için de $t$ yazarız, yani bir $e_0$ sabiti için $t \leq e_0 k^2 s$ olur. $D$ makinesinin $n$ uzunluğundaki bir girdi üzerindeki her konfigürasyonunu, bir $e$ sabiti için, uzunluğu kesin olarak $e s$ olan bir kelimeyle kodlayın; girdi kafasının konumu ikili yazımla verilir. Bu, $s \geq \log n$ koşulunu kullanır. $\lambda = (k - 1) e s$ ve $u = \lceil t/k \rceil$ olsun.

$C_0$, $x$ üzerindeki başlangıç konfigürasyonu ve $C_k = C_{\mathrm{acc}}$ olsun. $C$, $|C| = \lambda$ olmak üzere $C_1, \dots, C_{k-1}$ konfigürasyonlarının $k - 1$ kodunun bir listesiyse ve $D$ her $i \leq k$ için $C_{i-1}$ konfigürasyonundan $C_i$ konfigürasyonuna $u$ adımda gidiyorsa $\langle x, C \rangle \notin Q$ olsun. Durmuş bir çalışma, olduğu yerde kalıyor sayılır. Diğer bütün kelimeler $Q$ kümesindedir.

$x \in L$ ise $C_i$, $D$ makinesinin $x$ üzerinde $i u$ adımdan sonraki konfigürasyonu olsun. O zaman $k u \geq t$ olduğundan $C_k = C_{\mathrm{acc}}$ olur ve $\langle x, C_1 \cdots C_{k-1} \rangle \notin Q$ sağlanır. $\langle x, C \rangle \notin Q$ ise parçalar birleşerek $D$ makinesinin $x$ üzerinde başlangıçtan $C_{\mathrm{acc}}$ konfigürasyonuna giden bir çalışmasını verir, dolayısıyla $x \in L$ olur.

Nondeterministik bir makine $Q$ kümesine şöyle karar verir. $n$'yi sayar ve $\lambda$, $k$, $u$ ve $e s$ değerlerini $O(n)$ zamanda hesaplar. Girdinin biçimini $O(m)$ zamanda denetler ve biçim yanlışsa kabul eder. Değilse $i$'yi tahmin eder, $C_{i-1}$ konfigürasyonunu çalışma şeritlerine kopyalar, girdi kafasını $x$ kelimesinin $D$ makinesinin girdi kafası altındaki harfine götürür ve $D$ makinesini $u$ adım çalıştırır. Sonuç $C_i$ konfigürasyonundan farklıysa kabul eder. Bu, $O(m + u)$ zaman alır. $k - 1 \geq k/2$ olduğundan $u \leq t/k + 1 \leq e_0 k s + 1 = O(\lambda + 1)$ olur ve $D$ makinesini çalıştıran yollarda $\lambda \leq m$ sağlanır. Böylece bütün yollar $O(m + 1)$ zamanda durur.
:::

## İspat

::: example ex:phie-exponents (Üsler)
$L \in \mathrm{NTIME}(n^2)$ olsun. $\log n$ kuvvetleri farkıyla, @lem:phie-solver $L$ için zamanı $t \approx n^{2.4}$ ve alanı $s \approx n^{0.4}$ olan bir makine verir. $k \approx n$ parça ile $C$ kelimelerinin uzunluğu yaklaşık $k s \approx n^{1.4}$ olur ve her parçada $t/k \approx n^{1.4}$ adım vardır. Böylece $Q$ kümesine, uzunluğu $m \approx n^{1.4}$ olan girdilerde nondeterministik doğrusal zamanda, @lem:phie-solver gereğince de deterministik olarak yaklaşık $m^{1.2} \approx n^{1.68}$ zamanda karar verilir. Demek ki $C$ kelimesini tahmin eden bir makine $L$ kümesine yaklaşık $n^{1.68}$ nondeterministik zamanda karar verir ve bu $n^2$'den küçüktür.
:::

::: proof (@thm:phie-fortnow için)
$g(n) = n^2 + 2$ ve $f(n) = \lfloor n^{19/10} \rfloor + 2$ olsun. Her ikisi de tertipli ve zaman kurulabilirdir: bir makine girdisini sayar ve değerin yazımını, kökü ikili aramayla bularak hesaplar. $f$ fonksiyonu azalmayandır ve $f(n + 1) = o(g(n))$ olur. @thm:tihi-ntime-hierarchy gereğince bir $L \in \mathrm{NTIME}(g) \setminus \mathrm{NTIME}(f)$ kümesi vardır. $L \in \mathrm{NTIME}(f)$ olduğunu gösteririz ve bu bir çelişkidir.

@lem:phie-solver gereğince bir $D$ makinesi, $c_1$ ve $a$ sabitleri için, $L$ kümesine $t(n) = c_1 (\lfloor n^{12/5} \rfloor + 1) (\lceil \log n \rceil + 1)^a$ zamanda ve $s(n) = c_1 (\lfloor n^{2/5} \rfloor + 1) (\lceil \log n \rceil + 1)^a$ alanda karar verir; burada $c_1$ sabiti $1$ uzunluğunu da kapsar. Büyük $n$ için $(n^2 + 2)^{1.2} \leq 2 n^{2.4}$ olur. $k(n) = c_2 (n + 1)$ olsun; burada $c_2$ sabiti $t(n) \leq k(n)^2 s(n)$ olacak kadar büyüktür. @lem:phie-cut, $\lambda(n) = O(n^{1.4} (\log n)^a)$ ve $Q \in \mathrm{NTIME}(m + 1)$ verir. $m + 1$ fonksiyonu tertipli ve zaman kurulabilirdir. @lem:phie-solver gereğince bir makine $Q$ kümesine, dolayısıyla onun tümleyenine de, $O(m^{1.2} (\log m)^{a'})$ zamanda karar verir.

$L$ için nondeterministik bir makine $\lambda(n)$ değerini hesaplar, bu uzunlukta bir $C$ tahmin eder, $\langle x, C \rangle$ kelimesini bir çalışma şeridine yazar ve $Q$ kümesinin tümleyeni için olan makineyi bu kelime üzerinde çalıştırır. Burada $m = 2n + 2 + \lambda(n) = O(n^{1.4} (\log n)^a)$ olur. Böylece zaman $O(n + m^{1.2} (\log m)^{a'}) = O(n^{1.68} (\log n)^{1.2 a + a'})$ olur ve $1.68 < 1.9$ olduğundan bu, en çok $f(n)$'nin bir sabit katıdır. Demek ki $L \in \mathrm{NTIME}(f)$ olur.
:::

Aynı ispat, $c (c + \varepsilon) < 2$ olduğu sürece $n^c$ zaman ve $n^{\varepsilon}$ alan ile de işler (@exr:phie-root-two). Dört yazar, daha çok almaşma kullanarak, her $c < (1 + \sqrt{5})/2 \approx 1.618$ için $n^{o(1)}$ alanla birlikte $n^c$ zamanın olanaksız olduğunu gösterdi (@fortnowlipton2005). 25 Aralık 2026 itibarıyla $n^{o(1)}$ alan için bilinen en iyi sonuç Williams'ındır: her $c < 2 \cos(\pi/7) \approx 1.8019$ değerini kapsar (@williams2008). Buss ve Williams, yalnızca bu şekilde almaşma takas eden ispatların daha büyük bir üs veremeyeceğini ispatladı (@busswilliams2015).

::: check chk:phie-fortnow
1. @lem:phie-solver ispatında $D$, $x$ için olan $n$ tümceyi neden başa koyar?
2. @ex:phie-exponents içinde $k \approx n^{1/2}$ alınırsa $C$ kelimelerinin uzunluğu ne olur ve o zaman son makine ne kadar zaman gerektirir?
3. Çelişki neden $f(n) = \lfloor n^{19/10} \rfloor + 2$ ile elde edilir de $f(n) = n^{1.68}$ ile edilmez?
:::
