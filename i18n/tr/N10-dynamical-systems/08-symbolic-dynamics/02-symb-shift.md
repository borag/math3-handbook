---
title: Kaydırma
source: content/N10-dynamical-systems/08-symbolic-dynamics/02-symb-shift.md
source_hash: "ded901f4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dizinin ilk sembolünü silmek, $\Sigma_N$ kümesinden kendisine giden bir dönüşümdür. Kaydırma denen bu dönüşüm, bölümdeki bütün kaotik dönüşümlerin modelidir. Periyodik noktaları sıralanabilir ve yörüngelerinden biri, her noktaya yaklaşacak biçimde yazılabilir.

## Kaydırma dönüşümü

::: definition def:symb-shift (Kaydırma)
$\sigma \colon \Sigma_N \to \Sigma_N$ **kaydırma dönüşümü** (shift map), bir dizinin ilk sembolünü siler:
$$ \sigma(s_0 s_1 s_2 \ldots) = s_1 s_2 s_3 \ldots . $$
:::

Yani $\sigma^n(s)_i = s_{i + n}$: $\sigma^n$ yinelemesi ilk $n$ sembolü siler. Bölüm 1'deki ikiye katlama dönüşümünün ikili biçimi @eq:orb-doubling-binary, ikili basamaklar üzerinden okunduğunda $\Sigma_2$ üzerindeki kaydırmadır. @sec:symb-markov kısmı bunu kesinleştirir. @prop:symb-cantor içindeki $h$ homeomorfizması aracılığıyla, $\Sigma_2$ üzerindeki kaydırma, Cantor kümesi üzerinde $[0, \frac13]$ aralığında $g(x) = 3x$, $[\frac23, 1]$ aralığında $g(x) = 3x - 2$ olan $g$ dönüşümüne dönüşür; bkz. @fig:symb-shift içindeki resim. Gerçekten de $h(\sigma(s)) = 3 h(s) - 2 s_0$ olur.

::: figure fig:symb-shift {fig=n10-symb-shift panels=2 width=1.0}
Bir dizi üzerinde ve Cantor kümesi üzerinde kaydırma. (a) $s = 10110010\ldots$ dizisi ve görüntüsü $\sigma(s) = 0110010\ldots$: her sembol bir yer sola kayar ve ilki kaybolur. (b) @prop:symb-cantor içindeki $h$ aracılığıyla $\sigma$, Cantor kümesi $C$ üzerinde $g(x) = 3x \bmod 1$ olur. Resim, $C$ kümesinin dördüncü aşamasındaki $16$ aralığın üzerine çizilmiştir. $C \cap [0, \frac13]$ üzerinde $y = 3x$, $C \cap [\frac23, 1]$ üzerinde $y = 3x - 2$ olur. Üçüncü aşamanın her aralığı, dördüncü aşamanın iki aralığının görüntüsüdür, bu yüzden $g$ ikiye birdir.
:::

::: theorem thm:symb-shift (Kaydırma)
1. Her $s, t \in \Sigma_N$ için $d(\sigma(s), \sigma(t)) \le 2\, d(s, t)$. Özellikle $\sigma$ süreklidir.
2. Kaydırma $\Sigma_N$ kümesini kendi üzerine götürür ve her noktanın tam olarak $N$ ters görüntüsü vardır. $n \ge 2$ olmak üzere her $[w_0 w_1 \ldots w_{n-1}]$ silindirini $[w_1 \ldots w_{n-1}]$ üzerine, her $[w_0]$ silindirini $\Sigma_N$ üzerine götürür.
3. Her $n \ge 1$ için $\sigma^n(s) = s$ koşulunu sağlayan tam olarak $N^n$ tane $s$ noktası vardır.
4. $\sigma$ dönüşümünün periyodik noktaları $\Sigma_N$ içinde yoğundur.
5. $s \ne t$ ise bir $n \ge 0$ için $d(\sigma^n(s), \sigma^n(t)) \ge 1$ olur.
:::

::: proof
Madde 1 için şu olur:
$$ d(\sigma(s), \sigma(t)) = \sum_{i \ge 0} \frac{\delta(s_{i+1}, t_{i+1})}{2^i} = 2 \sum_{i \ge 1} \frac{\delta(s_i, t_i)}{2^i} \le 2\, d(s, t) . $$
Madde 3 için: $\sigma^n(s) = s$ her $i$ için $s_{i + n} = s_i$ demektir. O zaman $s$, $s_0 \ldots s_{n-1}$ kelimesinin sonsuza kadar tekrarıdır, $s = \overline{s_0 \ldots s_{n-1}}$, ve $N^n$ kelimenin her biri böyle bir nokta verir. Madde 4 için $s \in \Sigma_N$ ve $n \ge 1$ olsun. $t = \overline{s_0 \ldots s_{n-1}}$ noktası periyodiktir ve $[s_0 \ldots s_{n-1}]$ içindedir, dolayısıyla @prop:symb-cylinders gereğince $d(s, t) \le 2^{-(n-1)}$ olur. Madde 2 ve 5, @exr:symb-shift-proof alıştırmasında ispatlanır.
:::

Madde 5, iki farklı yörüngenin sabit bir uzaklıkla ayrıldığını söyler. Bu özelliğe ekspansiflik denir. Madde 1 ise bir adımda en çok $2$ çarpanıyla ayrıldıklarını söyler. $[s_0 \ldots s_{n-1}]$ içindeki noktalar $k < n$ adım boyunca birbirine $2^{-(n-1-k)}$ kadar yakın kalır, sonra her yerde olabilirler. Bu, Bölüm 1'deki ikiye katlama dönüşümünün başlangıç koşullarına hassas bağımlılığının sembollerle ifadesidir.

Madde 3 ve @eq:orb-divisor-sum gereğince $\Sigma_2$ üzerindeki tam kaydırmanın asal periyodu $1, 2, 3, 4$ olan noktalarının sayısı $P_1 = 2$, $P_2 = 2$, $P_3 = 6$ ve $P_4 = 12$ olur. İki sabit nokta $\overline{0}$ ve $\overline{1}$'dir. Asal periyodu $2$ olan noktalar $\overline{01}$ ve $\overline{10}$ noktalarıdır ve tek bir yörünge oluşturur. Genel olarak $P_n = \sum_{d \mid n} \mu_M(n/d) N^d$ olur, burada $\mu_M$ Möbius fonksiyonudur.

## Yoğun bir yörünge

Bir dizinin yörüngesi, $w$ kelimesi dizide her göründüğünde $[w]$ silindirini ziyaret eder. Bu yüzden her kelimenin göründüğü bir dizinin yörüngesi yoğundur.

::: proposition prop:symb-dense-orbit (Yoğun bir yörünge)
$s^*$, önce uzunluğu $1$ olan bütün kelimeleri, sonra uzunluğu $2$ olanları, sonra $3$ olanları ve böyle devam ederek, her uzunluğu sözlük sırasıyla sıralayan dizi olsun. $N = 2$ için bu dizi şudur:
$$ s^* = 0\, 1\, 00\, 01\, 10\, 11\, 000\, 001\, 010\, \ldots . $$
$s^*$ dizisinin $\sigma$ altındaki yörüngesi $\Sigma_N$ içinde yoğundur.
:::

::: proof
$U$, $\Sigma_N$ içinde boş olmayan bir açık küme olsun. @prop:symb-cylinders gereğince $U$ bir $[w]$ silindiri içerir. $w$ kelimesi $s^*$ içinde, bir $k$ yerinden başlayarak görünür. O zaman $\sigma^k(s^*)$ dizisi $w$ ile başlar, dolayısıyla $\sigma^k(s^*) \in U$ olur.
:::

Her kelime $s^*$ içinde, daha uzun kelimelerin bir parçası olarak sonsuz kez görünür. Bu yüzden $s^*$ yörüngesi her açık kümeyi sonsuz kez ziyaret eder.

## İki yönlü kaydırma

Kaydırma ilk sembolü siler, yani geçmişi unutur. Bütün $\mathbb{Z}$ ile indislenen diziler ise geçmişi korur. $\Sigma_N^{\mathbb{Z}}$, $s = \ldots s_{-2} s_{-1} . s_0 s_1 s_2 \ldots$ biçimindeki iki yönlü dizilerin kümesi olsun. Buradaki nokta $0$ yerini işaretler. Uzaklık şudur:
$$ d(s, t) = \sum_{i \in \mathbb{Z}} \frac{\delta(s_i, t_i)}{2^{|i|}} . $$
Silindirler artık $-n$ ile $n$ arasındaki yerlerin sembollerini sabitler. $\sigma(s)_i = s_{i+1}$ dönüşümüne **iki yönlü kaydırma** (two-sided shift) denir; bu dönüşüm noktayı bir yer sağa taşır.

::: proposition prop:symb-two-sided (İki yönlü kaydırma)
$\Sigma_N^{\mathbb{Z}}$ uzayı kompakttır, tümüyle bağlantısızdır ve yalıtılmış noktası yoktur. İki yönlü kaydırma bu uzayın bir homeomorfizmasıdır, $\sigma^n(s) = s$ olan tam olarak $N^n$ noktası vardır, periyodik noktaları yoğundur ve yoğun bir yörüngesi vardır.
:::

::: proof
@prop:symb-cantor ve @prop:symb-cylinders ispatları, $i < n$ yerine $|i| \le n$ yerleri alınarak aynen geçerlidir. İki yönlü kaydırma birebir örtendir ve tersi $\sigma^{-1}(s)_i = s_{i-1}$ ile verilir. @thm:symb-shift teoreminin 1. maddesindeki gibi $d(\sigma(s), \sigma(t)) \le 2\, d(s, t)$ ve $d(\sigma^{-1}(s), \sigma^{-1}(t)) \le 2\, d(s, t)$ olur, dolayısıyla iki dönüşüm de süreklidir. $\sigma^n(s) = s$ olan bir nokta, bir $s_0 \ldots s_{n-1}$ bloğunu iki yönde tekrar eder. Yoğunluk için $s_{-n} \ldots s_{n}$ bloğunu tekrarlayın. Yoğun bir yörünge için @prop:symb-dense-orbit içindeki $s^*$ dizisini $i \ge 0$ yerlerine, $i < 0$ yerlerine ise $0$ koyun.
:::

Tek yönlü kaydırma birebir değildir, bu yüzden iki yönlü kaydırmaya eşlenik değildir, oysa ikisinin periyodik nokta sayıları aynıdır. Bölüm 9, iki yönlü kaydırmayı düzlemin bir dönüşümü olan Smale at nalının içinde bulur.

::: check chk:symb-shift
1. $\sigma^3(s) = s$ olan $s \in \Sigma_2$ noktalarını sıralayın ve yörüngelere ayırın.
2. $\Sigma_3$ üzerindeki kaydırma altında $s = \overline{0}$ noktasının üç ters görüntüsünü bulun.
3. @prop:symb-dense-orbit içindeki $s^*$ dizisi için ($N = 2$), $\sigma^k(s^*)$ ilk kez hangi $k$ yerinde $[11]$ silindirine girer?
:::
