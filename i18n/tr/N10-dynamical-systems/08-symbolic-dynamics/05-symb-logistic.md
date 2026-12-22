---
title: 4'ün ötesinde lojistik dönüşüm
source: content/N10-dynamical-systems/08-symbolic-dynamics/05-symb-logistic.md
source_hash: "14f2fb1a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım açılıştaki örneğe döner. $\mu > 4$ için $f(x) = \mu x (1 - x)$ lojistik dönüşümü $[0, 1]$ aralığının bazı noktalarını aralığın dışına gönderir. Hiç ayrılmayan noktalar bir Cantor kümesi $\Lambda$ oluşturur. @fig:symb-opening içindeki adlar, $f$'yi $\Lambda$ üzerinde $\Sigma_2$ üzerindeki kaydırmaya dönüştürür.

## Kalan küme

$\mu > 4$ olsun. $f$'nin maksimumu $f(\frac12) = \mu/4 > 1$ değeridir. $f(x) = 1$ denkleminin iki kökü $a$ ve $1 - a$'dır; burada $a$ şudur:
$$ a = \frac{1 - \sqrt{1 - 4/\mu}}{2} \in \Big( 0, \frac12 \Big) . $$
$I_0 = [0, a]$ ve $I_1 = [1 - a, 1]$ olsun. $[0, 1]$ aralığındaki bir $x$ noktası için ancak ve ancak $x \in I_0 \cup I_1$ ise $f(x) \in [0, 1]$ olur. $[0, 1]$ aralığından ayrılan bir nokta bir daha geri dönmez: $x < 0$ ise $f(x) < x$, $x > 1$ ise $f(x) < 0$ olur. Böylece yörünge azalarak $-\infty$'a ıraksar. $f$, $I_0$ üzerinde artar, $I_1$ üzerinde azalır ve her birini $[0, 1]$ üzerine örten biçimde gönderir.

$\Lambda_n$, $1 \le k \le n$ için $f^k(x) \in [0, 1]$ olan $x \in [0, 1]$ noktalarının kümesi olsun. $\Lambda = \bigcap_n \Lambda_n$ de yörüngeleri $[0, 1]$ içinde kalan noktaların kümesi olsun.

::: definition def:symb-itinerary (Güzergâh)
$\mu > 4$ ve $x \in \Lambda$ olsun. $x$'in **güzergâh**ı (itinerary), $f^k(x) \in I_0$ iken $s_k = 0$, $f^k(x) \in I_1$ iken $s_k = 1$ olan $S(x) = s_0 s_1 s_2 \ldots \in \Sigma_2$ dizisidir.
:::

$w = w_0 \ldots w_{n-1}$ kelimesi için $I_w$, $0 \le k < n$ olmak üzere $f^k(x) \in I_{w_k}$ koşulunu sağlayan $x \in [0, 1]$ noktalarının kümesi olsun. O zaman $\Lambda_n$, uzunluğu $n$ olan $w$ kelimeleri için $2^n$ tane $I_w$ kümesinin birleşimidir. Örneğin $S(0) = \overline{0}$, $S(1) = 1\overline{0}$ ve $1 - 1/\mu$ sabit noktasının güzergâhı $S = \overline{1}$'dir. Tanım gereği $S(f(x)) = \sigma(S(x))$ olur.

::: lemma lem:symb-intervals (Bir kelimenin aralıkları)
$\mu > 4$ olsun. $g_0 \colon [0, 1] \to I_0$ ve $g_1 \colon [0, 1] \to I_1$, $f$'nin $I_0$ ve $I_1$ üzerindeki tersleri olsun. Uzunluğu $n$ olan her $w$ kelimesi için şu eşitlik geçerlidir:
$$ I_w = g_{w_0} \circ g_{w_1} \circ \cdots \circ g_{w_{n-1}} ([0, 1]) , $$
Bu küme boş olmayan kapalı bir aralıktır ve $f^n$ onu $[0, 1]$ üzerine örten biçimde gönderir. $2^n$ tane $I_w$ aralığı ayrıktır ve $j = 0, 1$ için $I_{wj} \subseteq I_w$ olur.
:::

::: proof
$n$ üzerinden tümevarımla. $n = 1$ için $I_{w_0} = g_{w_0}([0, 1])$ aralığını $f$, $[0, 1]$ üzerine örten biçimde gönderir. Daha uzun bir $w = w_0 w'$ kelimesi için bir $x$ noktası ancak ve ancak $x \in I_{w_0}$ ve $f(x) \in I_{w'}$ ise, yani bir $y \in I_{w'}$ için $x = g_{w_0}(y)$ ise $I_w$ içindedir. Böylece $I_w = g_{w_0}(I_{w'})$ olur. $g_{w_0}$ görüntüsüne bir homeomorfizma olduğundan bu küme kapalı bir aralıktır ve $f^n = f^{n-1} \circ f$ onu $f^{n-1}(I_{w'}) = [0, 1]$ üzerine gönderir. Uzunluğu $n$ olan iki farklı kelime bir $k$ yerinde ilk kez ayrılır. O zaman bu kelimelerin noktaları için $f^k(x)$, ayrık $I_0$ ve $I_1$ kümelerinde olur. $I_{wj} \subseteq I_w$ içermesi tanımdan gelir.
:::

@fig:symb-logistic-cantor içindeki resim, $\mu = 5$ için ilk dört aşamayı gösterir. $I_w$ aralıklarının doğru üzerindeki sırası $w$ ikili sayılarının sırası değildir, çünkü $g_1$ yönü tersine çevirir. $I_1$'in iki alt aralığından $I_{10}$ içinde olanı sağdadır.

::: figure fig:symb-logistic-cantor {fig=n10-symb-logistic-cantor panels=2 width=1.0}
$\mu = 5$ için $\Lambda$ kümesi, $a = 0.2764$. (a) $f^2$'nin $\Lambda_1$ üzerindeki grafiği, $1$ yüksekliğinde kesilmiş: dört dik dal, her biri uzunluğu $2$ olan $w$ için bir $I_w$ aralığını $[0, 1]$ üzerine gönderir. (b) $n = 1, \ldots, 4$ için $\Lambda_n$ aşamaları, her birinde $2^n$ aralık. Burada $\Lambda_1$ üzerinde $|f'| \ge \sqrt5$ olur ve $\Lambda_n$ aralıklarının uzunlukları en çok $a \cdot 5^{-(n-1)/2}$ kadardır.
:::

## Kodlama teoremi

$f'(x) = \mu (1 - 2x)$ türevinin $I_0 \cup I_1$ üzerindeki en küçük büyüklüğü, iç uçlar olan $a$ ve $1 - a$ noktalarındadır:
$$ |f'(x)| \ge \mu (1 - 2a) = \mu \sqrt{1 - 4/\mu} = \sqrt{\mu^2 - 4\mu} \qquad (x \in I_0 \cup I_1) . $$ {#eq:symb-expansion}
$c = \sqrt{\mu^2 - 4\mu}$ sınırı ancak ve ancak $\mu^2 - 4\mu - 1 > 0$ ise, yani $\mu > 2 + \sqrt5 = 4.236$ ise $1$'i aşar. $\mu = 4.5$ için bu sınır $1.5$, $\mu = 5$ için $\sqrt5$'tir.

::: theorem thm:symb-logistic (4'ün ötesinde lojistik dönüşüm)
$\mu > 4$ olsun. $\Lambda$ kümesi kompakttır, yalıtılmış noktası yoktur ve hiçbir aralık içermez. Bu yüzden Cantor kümesine homeomorftur. $S \colon \Lambda \to \Sigma_2$ güzergâh dönüşümü bir homeomorfizmadır ve $S \circ f = \sigma \circ S$ sağlanır. Yani $S$, $\Lambda$ üzerindeki $f$'den $\Sigma_2$ üzerindeki kaydırmaya bir eşlenikliktir.
:::

Teoremi $\mu > 2 + \sqrt5$ için ispatlıyoruz. $4 < \mu \le 2 + \sqrt5$ için türev $a$ ve $1 - a$ yakınında $1$'den küçüktür ve ispat, $f$'nin $\Lambda$ üzerinde genişleyen bir yinelemesini gerektirir; @exr:symb-logistic-proof alıştırması bunu $\mu = 4.1$ için $f^2$ ile yapar.

::: proof
$\mu > 2 + \sqrt5$ ve $c = \sqrt{\mu^2 - 4\mu} > 1$ olsun. $w$, uzunluğu $n$ olan bir kelime olsun. @lem:symb-intervals gereğince $f^{n-1}$, $I_w$ aralığını uzunluğu $a$ olan $I_{w_{n-1}}$ üzerine gönderir ve yol boyunca noktalar $I_0 \cup I_1$ içinde kalır. Zincir kuralı ve @eq:symb-expansion ile $I_w$ üzerinde $|(f^{n-1})'| \ge c^{n-1}$ olur, dolayısıyla ortalama değer teoremi gereğince şu olur:
$$ |I_w| \le a\, c^{-(n-1)} . $$ {#eq:symb-length}

$s \in \Sigma_2$ için $I_{s_0 \ldots s_{n-1}}$ aralıkları boş olmayan, kapalı ve iç içe aralıklardır. Bu yüzden kesişimleri boş değildir ve @eq:symb-length gereğince tek bir $x(s)$ noktasıdır. Bir $x \in \Lambda$ noktası için ancak ve ancak $x$ bu aralıkların hepsindeyse $S(x) = s$ olur. Böylece $S$, $\Lambda$'dan $\Sigma_2$ üzerine birebir örten bir dönüşümdür ve tersi $s \mapsto x(s)$ dönüşümüdür.

Ters dönüşüm süreklidir: $s$ ve $t$ ilk $n$ sembolde aynıysa $x(s)$ ve $x(t)$ aynı $I_w$ aralığında bulunur, dolayısıyla $|x(s) - x(t)| \le a\, c^{-(n-1)}$ olur. $\Lambda$ kümesi, kompakt $\Sigma_2$ uzayının sürekli bir dönüşüm altındaki görüntüsüdür, bu yüzden kompakttır. Kompakt bir uzaydan bir metrik uzaya giden sürekli birebir örten dönüşüm bir homeomorfizmadır. Böylece $S$ bir homeomorfizmadır ve $S \circ f = \sigma \circ S$ eşitliği yukarıda görülmüştü. @prop:symb-cantor gereğince $\Lambda$'nın yalıtılmış noktası yoktur. Hiçbir aralık içermez, çünkü @eq:symb-length gereğince $\Lambda$, uzunlukları en çok $a\, c^{-(n-1)}$ olan ayrık aralıkların birleşiminde yer alır. Böylece $\Lambda$ bir Cantor kümesidir ve $h \circ S$ ile $C$'ye homeomorftur.
:::

Kaydırma hakkında ispatlanan her şey artık $f$ için $\Lambda$ üzerinde geçerlidir. @thm:symb-shift gereğince $f$'nin $f^n(x) = x$ olan tam olarak $2^n$ noktası vardır, hepsi $\Lambda$ içindedir ve bu noktalar $\Lambda$ içinde yoğundur. @prop:symb-dense-orbit gereğince bir yörünge $\Lambda$ içinde yoğundur ve $\Lambda$ içindeki iki yörünge birbirinden ayrılır. $[0, 1]$ aralığında $\Lambda$ dışında kalan noktalar $-\infty$'a kaçar. $\mu = 4$ için hiçbir şey kaçmaz, $\Lambda = [0, 1]$ olur ve @prop:orb-tent-logistic gereğince $f$ çadır dönüşümüyle eşleniktir. Çadır dönüşümünü de @sec:symb-markov kısmı kodlar. Bölüm 7, lojistik aileyi $\mu = 0$'dan $4$'e kadar izler.

## Güzergâhları hesaplamak

Bir güzergâh, $f$ yinelenerek ve sonuç $\frac12$ ile karşılaştırılarak hesaplanır, çünkü $I_0$, $\frac12$'nin solunda ve $I_1$ sağındadır. Geri yol, yani bir kelimeden onun aralığına gitmek, @lem:symb-intervals ve şu ters dalları kullanır:
$$ g_0(y) = \frac{1 - \sqrt{1 - 4y/\mu}}{2} , \qquad g_1(y) = \frac{1 + \sqrt{1 - 4y/\mu}}{2} . $$

::: algorithm alg:symb-itinerary (4'ün ötesinde lojistik dönüşümün güzergâhı ve noktası)
1. girdi: $\mu > 4$ ve ya bir $x \in [0, 1]$ noktası ile bir $n$ uzunluğu ya da bir $w = w_0 \ldots w_{n-1}$ kelimesi
2. güzergâh: $k = 0, \ldots, n - 1$ için, $x \notin [0, 1]$ ise durun (yörünge kaçıyor); değilse $x < \frac12$ iken $s_k = 0$, aksi hâlde $s_k = 1$ kaydedin ve $x \leftarrow f(x)$ yapın
3. nokta: $[\ell, r] \leftarrow [0, 1]$
4. $k = n - 1$'den geriye doğru $0$'a kadar: $[\ell, r] \leftarrow g_{w_k}([\ell, r])$; $w_k = 1$ iken uçların yerini değiştirin
5. $s_0 \ldots s_{n-1}$ güzergâhını ya da @eq:symb-length gereğince uzunluğu en çok $a\, c^{-(n-1)}$ olan $I_w = [\ell, r]$ aralığını döndürün
:::

`shift` paketinin `Itinerary` ve `Point` fonksiyonları, 2. adımı ve 3 ile 5 arasındaki adımları izler.

```go file=examples/N10/shift/shift.go region=point
branch := func(sym int, y float64) float64 {
    r := math.Sqrt(1 - 4*y/mu)
    if sym == 0 {
        return (1 - r) / 2
    }
    return (1 + r) / 2
}
lo, hi = 0, 1
for k := len(s) - 1; k >= 0; k-- {
    lo, hi = branch(s[k], lo), branch(s[k], hi)
    if lo > hi {
        lo, hi = hi, lo
    }
}
return lo, hi
```

Kayan noktalı sayılarla güzergâh hesabı yalnızca sınırlı sayıda adım için güvenilirdir. @eq:symb-expansion gereğince $f^k(x)$'in hatası $c^k$ gibi büyür. Bu yüzden çift duyarlıkta en çok yaklaşık $52 \log 2/\log c$ sembol doğrudur, $\mu = 4.5$ için bu sayı $89$ olur. $c$ yalnızca $|f'|$ için bir alt sınır olduğundan gerçek sayı daha küçüktür, $\mu = 4.5$ için yaklaşık $33$. Geri yolun böyle bir sınırı yoktur, çünkü $c > 1$ iken $g_j$ dalları büzendir.

::: check chk:symb-logistic
1. $\mu = 4.5$ için $a$'yı bulun ve $I_0 = [0, \frac13]$ ile $I_1 = [\frac23, 1]$ olduğunu kontrol edin.
2. $\Lambda$'nın hangi noktasının güzergâhı $\overline{0}$, hangisinin güzergâhı $\overline{1}$'dir?
3. $\mu = 5$ için $\Lambda$'nın kaç noktası $f^4(x) = x$ sağlar ve bunların kaçının asal periyodu $4$'tür?
:::
