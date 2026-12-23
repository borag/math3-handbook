---
title: Helly seçim teoremi
source: content/P3-probability-theory/05-weak-convergence/04-wconv-helly.md
source_hash: "6e21be77"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sınırlı bir gerçek sayı dizisinin yakınsak bir alt dizisi vardır. Dağılımlar için benzer bir önerme var mıdır? $\mathbb{R}$ üzerindeki bir dağılım, dağılım fonksiyonuyla, yani değerleri $[0, 1]$ içinde olan azalmayan bir fonksiyonla verilir. Bu kısım, böyle fonksiyonların her dizisinin, sayılabilir sayıda nokta dışında her noktada yakınsayan bir alt dizisi olduğunu gösterir. Limit azalmayandır, ama bir dağılım fonksiyonu olmak zorunda değildir: kütlenin bir kısmı $\pm\infty$'a kaçabilir.

## Kaçan kütle

::: example ex:wconv-escape (Kütle kaybetmenin iki yolu)
$\mu_n = \delta_n$, yani $n$ noktasındaki nokta kütlesi olsun. Dağılım fonksiyonu $F_n$, $n$'den önce $0$, $n$'den itibaren $1$'dir. Sabit her $x$ için $n > x$ olur olmaz $F_n(x) = 0$ olur, dolayısıyla $F_n(x) \to 0$. Bütün kütle $+\infty$'a gider.

$\mu_n$, $F_n(x) = \Phi(x / \sqrt{n})$ olan $N(0, n)$ normal dağılımı olsun. Sabit her $x$ için $F_n(x) \to \Phi(0) = \frac12$. $x = 1$ ve $n = 100$ için değer şimdiden $\Phi(0.1) = 0.5398$'dir. Kütlenin yarısı $+\infty$'a, yarısı $-\infty$'a gider.
:::

@fig:wconv-escape her iki dizinin dağılım fonksiyonlarını çizer.

::: figure fig:wconv-escape {fig=p3-wconv-escape width=1.0 panels=2}
(a) $n = 1$, $2$ ve $4$ için $\delta_n$'nin dağılım fonksiyonları: sağa kayan basamaklar; her $x$'te limit $0$'dır. (b) $n = 1$, $10$ ve $100$ için $N(0, n)$'nin dağılım fonksiyonları: $\frac12$ yüksekliğindeki doğruya (kesikli) doğru yassılaşırlar.
:::

::: proposition prop:wconv-escape (Yakınsak alt dizisi olmayan bir dizi)
Ne $\delta_n$ dağılımlarının ne de $N(0, n)$ dağılımlarının zayıf yakınsak bir alt dizisi vardır.
:::

::: proof
$\delta_n$'nin bir alt dizisinin, dağılım fonksiyonu $F$ olan bir $\mu$ dağılımına zayıf yakınsadığını varsayalım. @prop:wconv-cdf gereğince $F$'nin her $x$ süreklilik noktasında $F(x) = \lim_k F_{n_k}(x) = 0$ olur. Süreklilik noktaları yoğundur ve $F$ sağdan sürekli ve azalmayandır, dolayısıyla her yerde $F = 0$'dır. Bu, $x \to \infty$ iken $F(x) \to 1$ olmasıyla çelişir. $N(0, n)$ için aynı akıl yürütme her süreklilik noktasında, dolayısıyla her yerde $F = \frac12$ verir; bu da yine $F(x) \to 1$ ile çelişir.
:::

## Seçim teoremi

@ex:wconv-escape örneğindeki limit her noktada vardır, ama bir dağılım fonksiyonu değildir. Azalmayan ve sağdan sürekli bir $G : \mathbb{R} \to [0, 1]$ fonksiyonuna *eksik dağılım fonksiyonu* deyin. Böyle bir fonksiyon bir $\nu$ ölçüsü için $G(x) = G(-\infty) + \nu((-\infty, x])$ biçimindedir, yani $\nu((a, b]) = G(b) - G(a)$'dır; $\nu$'nün toplam kütlesi $\nu(\mathbb{R}) = G(\infty) - G(-\infty) \le 1$'dir, burada $G(\pm\infty)$, $\pm\infty$'daki limitlerdir. $1 - \nu(\mathbb{R})$ kütlesi, kaçmış olan kütledir.

Dağılım fonksiyonlarının her dizisinin böyle bir fonksiyona yakınsayan bir alt dizisi olduğunu söyleyen sonuca **Helly seçim teoremi** (Helly's selection theorem) denir.

::: theorem thm:wconv-helly (Helly seçim teoremi)
$F_1, F_2, \ldots$, $\mathbb{R}$ üzerinde dağılım fonksiyonları olsun. Öyle bir $F_{n_k}$ alt dizisi ve öyle bir $G$ eksik dağılım fonksiyonu vardır ki $G$'nin sürekli olduğu her $x$ noktasında $F_{n_k}(x) \to G(x)$ olur.
:::

::: proof
Adım 1: rasyonel sayılar. Rasyonel sayıları $q_1, q_2, \ldots$ diye sıralayın. $F_n(q_1)$ sayıları $[0, 1]$ içindedir, dolayısıyla Bolzano ve Weierstrass teoremi gereğince sonsuz bir $N_1$ kümesi için $n \in N_1$ olan $F_n$ alt dizisi $q_1$'de yakınsar. $N_1$ içinde, $n \in N_2$ boyunca $F_n(q_2)$ yakınsayacak biçimde sonsuz bir $N_2$ kümesi seçin ve böyle devam edin. $n_k$, $N_k$'nin $k$-inci elemanı olsun. Her $j$ için $(n_k)_{k \ge j}$ dizisi $N_j$ içindedir, dolayısıyla $F_{n_k}(q_j)$ yakınsar. Limitine $H(q_j)$ deyin. Her $F_n$ azalmayan olduğundan $H$ rasyonel sayılar üzerinde azalmayandır ve değerleri $[0, 1]$ içindedir.

Adım 2: limit fonksiyonu. Şu fonksiyonu tanımlayın:
$$ G(x) = \inf \{ H(q) : q \text{ rasyonel}, \; q > x \} . $$
O zaman $G$ azalmayandır ve değerleri $[0, 1]$ içindedir. $G$ sağdan süreklidir: $x$ ve $\varepsilon > 0$ verildiğinde, $H(q) < G(x) + \varepsilon$ olan bir $q > x$ rasyonel sayısı seçin. $x \le y < q$ için $G(x) \le G(y) \le H(q) < G(x) + \varepsilon$ elde edilir.

Adım 3: süreklilik noktalarında yakınsama. $G$, $x$ noktasında sürekli ve $\varepsilon > 0$ olsun. $H(q) < G(x) + \varepsilon$ olan bir $q > x$ rasyonel sayısı seçin. O zaman
$$ \limsup_k F_{n_k}(x) \le \lim_k F_{n_k}(q) = H(q) < G(x) + \varepsilon . $$
Süreklilik gereğince $G(y) > G(x) - \varepsilon$ olan bir $y < x$ ve $y < r < x$ olan bir $r$ rasyonel sayısı seçin. $G(y)$'nin tanımı gereğince $H(r) \ge G(y)$ olur, dolayısıyla
$$ \liminf_k F_{n_k}(x) \ge \lim_k F_{n_k}(r) = H(r) \ge G(y) > G(x) - \varepsilon . $$
$\varepsilon$ keyfî olduğundan $F_{n_k}(x) \to G(x)$ olur.
:::

Adım 1'deki $n_k$ seçimi köşegen yöntemidir. Bu, N3'teki Arzelà ve Ascoli teoreminin (@thm:asc-arzela-ascoli) ispatındaki yöntemin aynısıdır. Burada her $F_n$'nin monotonluğu eş sürekliliğin yerini tutar ve yakınsamayı rasyonel sayılardan bütün süreklilik noktalarına taşır.

::: example ex:wconv-helly-sine (Gezinen merkezler)
$m_n = 2 \sin n$ olmak üzere $\mu_n = N(m_n, 1)$ olsun. $m_n$ merkezleri $[-2, 2]$ aralığını yoğun biçimde doldurur, dolayısıyla $F_n(x) = \Phi(x - m_n)$'nin limiti yoktur. Şekil programı önce $n_1 = 1$'i seçer, sonra her adımda $2$'ye uzaklığı $2 - m_n$, bir önceki seçilenin uzaklığının yarısından küçük olan sonraki $n$'yi seçer. İlk beşi için $n_k = 1, 8, 33, 366, 15\,609$ bulur; $m_8 = 1.97872$ ve $m_{33} = 1.99982$'dir. Böyle seçilen alt dizinin tamamı boyunca her $x$ için $F_{n_k}(x) \to \Phi(x - 2)$ olur. Burada merkezler sınırlı kaldığından limit bir dağılım fonksiyonudur.
:::

@fig:wconv-helly, dizinin ilk on dağılım fonksiyonunu ve yakınsak bir alt diziyi çizer.

::: figure fig:wconv-helly {fig=p3-wconv-helly width=1.0 panels=2}
(a) $n = 1, \ldots, 10$ için $N(2 \sin n, 1)$'in dağılım fonksiyonları: dizinin limiti yoktur. (b) Merkezleri $2$'ye yakınsayan bir alt dizi ve limiti $\Phi(x - 2)$ (kesikli).
:::

Bir alt dizinin $G$ limiti kütlenin tamamını ne zaman korur? @ex:wconv-helly-sine örneğinde dağılımlar sınırlı bir bölgede kalır, @ex:wconv-escape örneğinde ise kalmaz. Sonraki kısım bunu bir koşula, sıkılığa dönüştürür ve ihtiyacımız olanın tam olarak bu olduğunu ispatlar.

::: check chk:wconv-helly
1. $\mu_n$, $[-n, n]$ üzerindeki düzgün dağılım olsun. Dağılım fonksiyonlarının $G(x)$ limitini bulun. Ne kadar kütle kaçar?
2. $\mu_n = \delta_{(-1)^n n}$ olsun. Eksik limitleri farklı olan iki alt dizi bulun.
3. @thm:wconv-helly teoreminin ispatı, $G$'nin $x$ noktasında sürekli olduğunu nerede kullanır?
:::
