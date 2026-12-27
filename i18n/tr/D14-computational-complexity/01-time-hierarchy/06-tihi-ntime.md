---
title: Nondeterministik zaman
source: content/D14-computational-complexity/01-time-hierarchy/06-tihi-ntime.md
source_hash: "d4a1feb4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

D12, $\mathrm{NP}$'yi sertifikalarla tanımladı. Aynı sınıf, tahmin eden makinelerden de elde edilir.

::: definition def:tihi-ntime (Nondeterministik zaman) {lean="none: Mathlib has no nondeterministic time"}
Bir *nondeterministik makine* $N$, @def:tihi-machine içindeki gibi, ama $\delta_0$ ve $\delta_1$ olmak üzere iki geçiş fonksiyonu olan bir makinedir. Her adımda bunlardan herhangi birini kullanabilir. $\{0, 1\}$ üzerinde bir $b_1 b_2 \dots b_t$ kelimesi ilk $t$ adımın seçimlerini belirler. Her seçim dizisi, $N$'nin $x$ üzerinde bir *yol*unu verir ve bu yol $N$ durduğunda biter. $\delta_0$ ile $\delta_1$'in aynı olduğu bir adımda iki seçim de aynı yolu verir. En az bir yol $q_{\mathrm{acc}}$ durumunda durursa $N$, $x$'i *kabul eder*.

Uzunluğu $n$ olan her girdi üzerindeki her yol en çok $T(n)$ adımdan sonra duruyorsa ve $N$'nin kabul ettiği girdiler $x \in A$ olanlar ve yalnız onlarsa, $N$, $A$'ya $T$ *zamanında* karar verir. Bir nondeterministik makinenin, bir $c$ sabiti için $c \, T$ zamanında karar verdiği bütün kümelerin sınıfı [[ntime-class|**NTIME sınıfı**]]$(T)$'dir (class NTIME). Ayrıca $\mathrm{NE} = \bigcup_{c \geq 1} \mathrm{NTIME}(2^{cn})$ ve $\mathrm{NEXP} = \bigcup_{k \geq 1} \mathrm{NTIME}(2^{n^k})$ olur.
:::

Bir nondeterministik makinenin betimlemesi iki tabloyu da listeler. Kodlar ve numaralar @sec:tihi-machines kısmındaki gibidir; $N_\alpha$ ve $N_i$, kodu $\alpha$ olan ve numarası $i$ olan nondeterministik makinelerdir.

$\delta_0 = \delta_1$ durumu $\mathrm{DTIME}(T) \subseteq \mathrm{NTIME}(T)$ verir. $T$ zaman kurulabilir ise deterministik bir makine, uzunluğu $c \, T(n)$ olan bütün seçim kelimelerini birbiri ardına deneyebilir. Bu yüzden $\mathrm{NTIME}(T) \subseteq \bigcup_{c \geq 1} \mathrm{DTIME}(2^{c \, T})$ olur.

::: proposition prop:tihi-np (Tahminle NP) {lean="none: Mathlib has no class NP"}
$\mathrm{NP} = \bigcup_{k \geq 1} \mathrm{NTIME}(n^k)$.
:::

::: proof
$V$, $A$ için polinomu $p$ olan bir doğrulayıcı olsun (@def:npc-verifier). Bir nondeterministik makine bir saatle $p(n)$'ye kadar sayar ve bu sırada uzunluğu en çok $p(n)$ olan bir $y$ kelimesi tahmin eder. Sonra $V$'yi $(x, y)$ üzerinde çalıştırır. Her yol polinom zaman alır ve en az bir yol ancak ve ancak $x$'in bir sertifikası varsa kabul eder. Tersine, $N$, $A$'ya polinom zamanda karar versin. Kabul eden bir yolun seçim kelimesi bir sertifikadır ve doğrulayıcı $N$'yi bu kelime boyunca çalıştırır.
:::

İki cevap simetrik değildir. Kabul eden bir yol $N$'nin kabul etmesine yeter, ama $N$ yalnızca bütün yollar reddederse reddeder.

## Bir kayıt tahmin edip kontrol etmek

Deterministik makinelerde iki şeride inmenin bedeli bir $\log T$ çarpanıdır. Tahmin eden bir makine bu bedeli ödemez. Bir çalışmanın eksiksiz kaydını tahmin eder, sonra kaydı her şerit için birbiri ardına kontrol eder.

::: lemma lem:tihi-two-tape-ntime (Tahmin için iki şerit yeter) {lean="none: Mathlib has no such machines"}
1. Her nondeterministik $N$ makinesi için bir $c$ sabiti ve iki çalışma şeritli bir nondeterministik $N'$ makinesi vardır; $N'$, $N$'nin kabul ettiği kelimeleri ve yalnız onları kabul eder. $N$, $x$'i $t$ adımlık bir yolda kabul ederse $N'$ de bunu en çok $c \, (t + 1)$ adımlık bir yolda yapar.
2. Çalışma şeritlerinin sayısı sabit olan öyle bir nondeterministik $V$ makinesi vardır ki $V$, $\langle \alpha, x \rangle$ girdisini ancak ve ancak $\alpha$, $x$'i kabul eden bir nondeterministik $N_\alpha$ makinesinin kodu ise kabul eder. Bir $c$ sabiti vardır ve her $u$ betimlemesi için, bütün $\alpha = u10^j$ kodlarında geçerli bir $c_u$ sabiti vardır; bu sabitlerle şu sağlanır. $N_\alpha$, $x$'i $t$ adımlık bir yolda kabul ederse $V$, $\langle \alpha, x \rangle$ girdisini en çok $c \, |\alpha| + c_u (t + 1)$ adımlık bir yolda kabul eder.
:::

::: proof
1. $N$'nin $k$ çalışma şeridi olsun. $N$'nin bir adımı için bir *öğe*; durumdan, kafaların altındaki $k + 1$ sembolden ve $0$ ya da $1$ seçiminden oluşur.

*Tahmin.* Başlangıç durumu $q_{\mathrm{acc}}$ ise $N'$ hemen kabul eder. Değilse sonlu bir öğe dizisi tahmin eder ve bunları her hücreye bir tane gelecek şekilde birinci şeridine yazar. Her öğeden bir sonrakinin durumuna $\delta_0$ ya da $\delta_1$ ile geçildiğini kendi durumuyla kontrol eder. İlk öğede başlangıç durumu bulunmalı, son öğe de $q_{\mathrm{acc}}$ durumuna götürmelidir.

*Çalışma şeritlerinin kontrolü.* Makine her $j = 1, \dots, k$ için kaydı baştan geçer. İkinci şerit, henüz boş olan ayrı bir iz üzerinde, $N$'nin $j$ numaralı çalışma şeridinin rolünü oynar. $N'$ her öğe için ikinci kafasının altındaki sembolü, $j$ şeridi için tahmin edilen sembolle karşılaştırır. Bunlar farklıysa bu yol reddeder. Değilse öğenin söylediği gibi yazar ve hareket eder.

*Girdi şeridinin kontrolü.* $N'$ kaydı bir kez daha geçer, kendi girdi kafasını öğelerin söylediği gibi hareket ettirir ve harfleri karşılaştırır.

Bütün kontroller başarılı olursa her öğede $N$'nin o adımda gördüğü semboller vardır, dolayısıyla kayıt $N$'nin kabul eden bir yoludur. Tersine, kabul eden bir yolun kaydı bütün kontrollerden geçer. Tahmin, her kontrol ve birinci şeritteki her geri dönüş en çok $t + 1$ adım alır; hepsi birlikte en çok $(2k + 4)(t + 1)$ eder.

2. $V$ de aynısını yapar, ama bir öğe bir kelimedir ve $V$ adımlara üçüncü bir şeritteki $u$ içinde bakar. Benzetilen şeridin hücreleri, @cor:tihi-universal ispatındaki gibi, ikinci şerit üzerindeki kayıtlardır. Dördüncü bir şerit $j$ şeritlerini sayar ve kayıtları ölçer. Girdi şeridinin kontrolünde bir nokta daha vardır. $V$, $x$'i kendi girdisinin içinde okur ve $x$'in solundaki harf boşluk değildir. Bu yüzden ikinci şeridin henüz boş olan bir izi üzerindeki bir kafa girdi kafasıyla birlikte hareket eder ve bu izdeki bir işaret $x$'in $0$ hücresini gösterir. Bu kafa işaretin üzerindeyken $V$ sembolü boşluk sayar ve sola hareketin etkisi olmaz. Böylece $N_\alpha$'nın her adımının maliyeti yalnızca $u$'ya bağlıdır. Girdinin iki parçasını aramak $O(|\alpha|)$ adım alır.
:::

$N'$ ve $V$ makinelerinin, tahminin sonsuza kadar sürdüğü yolları vardır. @lem:tihi-clock içindeki gibi bir saat bunları ortadan kaldırır.

## Köşegen neden doğrudan işe yaramaz

@thm:tihi-time-hierarchy ispatında $U$'nun yerini $V$ alsın. Köşegen makinesi, $N_w$'nin hiçbir yolu $w$'yi kabul etmiyorsa $w$'yi kabul etmelidir. Bir tahmin, en az bir yolun kabul ettiğini doğrulayabilir, ama hiçbirinin kabul etmediğini doğrulayamaz. Her yol cevabını tersine çevirirse makine, en az bir yol reddettiğinde kabul eder ve bu farklı bir kümedir. Bütün yolları denemek $2^{O(f(n))}$ zaman alır ve bu $g(n)$'den çok daha fazladır.

Bunun çevresinden dolaşmanın ilk yolunu 1973'te S. A. Cook buldu [@cook1973a]. Aşağıdaki ispat L. Fortnow ve R. Santhanam'a aittir [@fortnowsanthanam2011]. Bu ispattaki köşegen makinesi, $N_i$'nin davranışını daha uzun kelimelerden daha kısa kelimelere kopyalar ve yalnızca en uzun kelimelerde tersini yapar. Bu kelimeler bir yolun seçimlerini içerir, dolayısıyla makinenin orada yeterli zamanı vardır.

::: theorem thm:tihi-ntime-hierarchy (Nondeterministik zaman için hiyerarşi) {lean="none: Mathlib has no nondeterministic time"}
$f$ ve $g$ zaman kurulabilir olsun, $f$ azalmayan olsun ve $f(n + 1) = o(g(n))$ olsun. O zaman $\mathrm{NTIME}(f) \subsetneq \mathrm{NTIME}(g)$ olur.
:::

İspat şu biçimdeki kelimeleri kullanır:
$$ x = 1^i \, 0 \, 1^m \, 0 \, w \qquad (i \geq 1, \ m \geq 1, \ w \in \{0, 1\}^*) . $$ {#eq:tihi-lazy-word}
$i$ sayısı, kodu $i$ numaralı kelime olan nondeterministik $N_i$ makinesini seçer, $m$ sayısı kelimeyi uzatır ve $w$ bir seçim listesidir. $y = 1^i 0 1^m 0$ kelimesine $x$'in *kök*ü deyin, uzunluğu $h = i + m + 2$ olsun ve $L = i \cdot f(h)$ olsun. $|w| \leq L$ olan $yw$ kelimeleri, @fig:tihi-lazy içindeki gibi, yüksekliği $L$ olan bir ikili ağaç oluşturur. Yapraklar, $N_i$'nin kök üzerindeki $L$ adımı için bütün seçim kelimeleridir.

::: figure fig:tihi-lazy {fig=d14-tihi-lazy width=0.9}
Bir $y$ kökünün altındaki $yw$ kelimelerinin ağacı, burada $L = 3$. Bir iç kelimede $B$ kümesi, ancak ve ancak $N_i$ makinesi onun altındaki iki kelimeyi de kabul ediyorsa evet der. Bir $yw$ yaprağında $B$ kümesi, ancak ve ancak $N_i$'nin $y$ kökü üzerindeki $w$ seçimli yolu kabul etmiyorsa evet der. $N_i$, $B$'ye karar veriyorsa kök ancak ve ancak bütün yapraklar evet diyorsa, yani ancak ve ancak $N_i$ kökü reddediyorsa evet der.
:::

::: proof
$f$ azalmayan olduğu için $f(n) \leq f(n + 1) = o(g(n))$ olur. Bu yüzden $\mathrm{NTIME}(f) \subseteq \mathrm{NTIME}(g)$ olur. İkinci sınıfta olan ama birincide olmayan bir $B$ kümesi kuruyoruz.

*$D$ makinesi.* Nondeterministik $D$ makinesi, uzunluğu $n$ olan bir $x$ girdisi üzerinde önce $\operatorname{bin}(g(n))$ değerini hesaplar ve bir saat başlatır. Bundan sonraki işin $g(n)$ adımının ardından, durmamış olan her yol reddeder.

1. $x$, @eq:tihi-lazy-word biçiminde değilse reddedin. Aksi hâlde $i$, $m$ ve $w$'yi, $N_i$'nin $\alpha$ kodunu, kökün $h$ uzunluğunu ve $L = i \cdot f(h)$ sayısını bulun.
2. $|w| < L$ ise $V$'yi $\langle \alpha, x0 \rangle$ üzerinde, sonra $V$'yi $\langle \alpha, x1 \rangle$ üzerinde çalıştırın. Her iki çalışma da kabul ederse kabul edin.
3. $|w| \geq L$ ise $y$ kökünü, iki yanında işaretli birer boşlukla, bir çalışma şeridine kopyalayın ve bu şeridi $N_i$'nin girdi şeridi olarak kullanın. İşaretler kafayı, girdi şeridinin uçları gibi durdurur. $N_i$'nin $y$ üzerinde, seçimleri $w$'nin harfleri olan yolunun kaydını tahmin edin. Kayıt, $N_i$ durduğunda ya da $w$ tükendiğinde biter. Kaydı @lem:tihi-two-tape-ntime ispatındaki gibi kontrol edin. Bir kontrol başarısız olursa reddedin. Kayıt doğruysa, $q_{\mathrm{acc}}$ durumunda bitmiyorsa kabul edin, bitiyorsa reddedin.

$B$, $D$'nin kabul ettiği kelimelerin kümesi olsun. Saat $D$'nin içindedir, dolayısıyla $N_i$ makineleri ne yaparsa yapsın $B \in \mathrm{NTIME}(g)$ olur. Adım 3'te, verilen $y$ ve $w$ için tek bir kayıt doğrudur. Bu yüzden $D$'nin tek bir yolu kontrollerden geçer ve bu yol ters cevabı verebilir.

*Yeterli zaman var mı?* $i$'yi sabit tutalım ve $c$ bir sabit olsun. Saatin, bir $m_0$'dan itibaren bütün $m$'ler ve $|w| \leq L$ olan bütün $w$'ler için yeterince uzun olduğunu iddia ediyoruz. Adım 2 için bunu yalnızca $N_i$, $x0$ ve $x1$'in her birini en çok $c \, f(n + 1)$ adımlık bir yolda kabul ediyorsa iddia ediyoruz.

- *Adım 1.* $i$, $m$ ve $|w|$ sayıları $O(n)$ adımda sayılır. $f(h)$ değeri $O(f(h))$ adım alır ve $h \leq n$ olduğu ve $f$ azalmayan olduğu için $f(h) \leq f(n + 1)$ olur. $i$ ile çarpma ve $|w|$ ile karşılaştırma kısadır. Bütün bunlar $O(n + f(n + 1))$ eder.
- *Adım 2.* $x0$ ve $x1$ kelimelerinin uzunluğu $n + 1$'dir. @lem:tihi-two-tape-ntime gereğince, $i$ sabit olduğu için $V$'nin kabul eden iki yolu $O(f(n + 1))$ adım alır.
- *Adım 3.* $y$'nin kopyalanması $O(n)$ adım alır. Kayıtta en çok $n$ öğe vardır ve $i$ sabit olduğu için her birinin kontrolünün maliyeti en çok bir sabittir. Bu $O(n)$ eder.

Şimdi $f(n + 1) \geq n + 2$ olduğundan üç maliyetin hepsi $O(f(n + 1)) = o(g(n))$ olur ve sabitler yalnızca $i$ ile $c$'ye bağlıdır. $n \geq m$ olduğu için bu, iddiayı ispatlar.

*Hiçbir makine $B$'ye $O(f)$ zamanında karar vermez.* Bir nondeterministik $N$ makinesinin $B$'ye karar verdiğini ve $N$'nin, uzunluğu $n$ olan her kelime üzerindeki her yolunun en çok $c \, f(n)$ adımı olduğunu varsayalım. Kodunun sonunda istenen sayıda sıfır bulunabildiği için $N$ makinesinin sonsuz çoklukta $i$ numarası vardır. $N_i = N$ olan bir $i \geq c$ alın, sonra bu $i$ ve $c$ için bir $m \geq m_0$ alın. $y = 1^i 0 1^m 0$, $h = |y|$ ve $L = i \cdot f(h)$ olsun. Zaman yeterlidir, dolayısıyla $D$ adımların söylediğini yapar:

- $|w| < L$ için, $N$, $B$'ye karar verdiğinden, $yw \in B$ olması ancak ve ancak $yw0 \in B$ ve $yw1 \in B$ ise sağlanır;
- $|w| = L$ için, $yw \in B$ olması ancak ve ancak $N$'nin $y$ üzerindeki $w$ seçimli yolu kabul etmiyorsa sağlanır.

Birinci önermeyi $|w| = L - 1, L - 2, \dots, 0$ için kullanınca, $y$ kökü ancak ve ancak $|w| = L$ olan bütün $yw$ kelimeleri $B$'de ise $B$'dedir. İkinci önermeye göre bu, $N$'nin $y$ üzerindeki hiçbir yolunun $L$ adım içinde kabul etmediği anlamına gelir. Ama $L \geq c \, f(h)$ olduğundan $N$'nin $y$ üzerindeki her yolu $L$ adım içinde durur. Dolayısıyla $y \in B$ olması ancak ve ancak $N$, $y$'yi kabul etmiyorsa sağlanır. Ama $N$, $B$'ye karar verir; bu bir çelişkidir.
:::

Burada iki saat vardır. $D$, kendi girdisi $x$ olmak üzere $g(|x|)$ adımdan sonra durur; $L$ ise $N_i$'nin daha kısa olan kök üzerindeki çalışmasını sınırlar. $f(n+1) = o(g(n))$ koşulu Adım 2'den gelir. Bu koşulda logaritma yoktur, çünkü $V$, $U$'dan daha ucuzdur.

::: example ex:tihi-lazy ($f(n) = n^2$ için ağaç)
$f(n) = n^2$ ve $g(n) = n^3$ olsun. $i = m = 1$ için kök $1010$'dır, $h = 4$ ve $L = 1 \cdot 4^2 = 16$ olur. Bu yüzden ağacın, uzunluğu $20$ olan $2^{16} = 65\,536$ yaprağı vardır. $i = 3$ ve $m = 4$ için kök $1110\,11110$'dır, $h = 9$ ve $L = 3 \cdot 9^2 = 243$ olur. Yaprakların uzunluğu $252$'dir, dolayısıyla her birinde $N_3$'ün kök üzerindeki bütün bir yolu için yer vardır.
:::

::: corollary cor:tihi-np-nexp (NP, NEXP değildir) {lean="none: Mathlib has no nondeterministic time"}
$\mathrm{NP} \subsetneq \mathrm{NEXP}$. Daha kesin olarak, $\mathrm{NTIME}(2^n) \subsetneq \mathrm{NTIME}(4^n)$.
:::

::: proof
Her iki sınır da zaman kurulabilirdir ve $2^{n+1} = o(4^n)$ olur. Bu yüzden @thm:tihi-ntime-hierarchy iki sınıfı ayırır. @prop:tihi-np gereğince $\mathrm{NP} \subseteq \mathrm{NTIME}(2^n)$ olur, ayrıca $\mathrm{NTIME}(4^n) \subseteq \mathrm{NEXP}$ olur.
:::

Bu ispat da görelileşir: $D$ başka makineleri çalıştırır ve kayıtları kontrol eder.

::: check chk:tihi-ntime
1. Bir makine, her tahminde bir harf olmak üzere, $|y| = |x|$ olan bir $y$ kelimesi tahmin ediyor ve onu $x$ ile karşılaştırıyor. Uzunluğu $n$ olan bir girdi üzerinde kaç yolu vardır? Kaçı kabul eder?
2. $f$'nin @thm:tihi-ntime-hierarchy içinde zaman kurulabilir olması neden gerekir de @thm:tihi-time-hierarchy içinde gerekmez?
3. @ex:tihi-lazy içinde $i = 2$ ve $m = 1$ için yaprakların uzunluğu kaçtır?
:::
