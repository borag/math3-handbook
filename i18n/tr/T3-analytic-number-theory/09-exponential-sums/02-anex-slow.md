---
title: "Fazı yavaş olan toplamlar"
source: content/T3-analytic-number-theory/09-exponential-sums/02-anex-slow.md
source_hash: "b804cbd4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Doğrusal bir faz

$f(n) = n\alpha$ için toplam geometriktir.

::: lemma lem:anex-geometric (Geometrik toplam)
$\alpha$ gerçek bir sayı ve $I$ en çok $N$ tam sayı içeren bir aralık olsun. O zaman
$$ \Big|\sum_{n \in I} e(n\alpha) \Big| \le \min\Big( N, \frac{1}{2 \lVert \alpha \rVert} \Big) . $$ {#eq:anex-geometric}
$\alpha$ bir tam sayıysa minimum $N$'dir.
:::

::: proof
$N$ sınırı aşikâr sınırdır. $\alpha$ bir tam sayı olmasın ve $a, a + 1, \dots, a + M - 1$, $I$'daki tam sayılar olsun. Toplam $e(a\alpha) \frac{e(M\alpha) - 1}{e(\alpha) - 1}$'dir. $|e(\alpha) - 1| = 2 |\sin \pi\alpha| = 2 \sin(\pi \lVert \alpha \rVert)$ ve $|e(M\alpha) - 1| \le 2$ olur. Demek ki toplam mutlak değerce en çok $\frac{1}{\sin \pi \lVert \alpha \rVert}$'dır. $0 \le y \le \frac12$ için sinüs içbükeydir, dolayısıyla $\sin \pi y \ge 2y$'dir.
:::

Bu bölümün ispatlarının çoğu, fazı $m\alpha$ olan birçok doğrusal toplama götürür. $m\alpha$ ne sıklıkla bir tam sayıya yakındır? $\alpha$, bir $\frac aq$ kesrine yakınsa ardışık $q$ nokta, paydası $q$ olan birbirinden farklı $q$ kesre yakındır. @fig:anex-minima bunu gösterir.

::: figure fig:anex-minima {fig=t3-anex-minima width=0.9}
$n = 1, \dots, 13$ ve $\alpha = \frac{\sqrt 5 - 1}{2}$ için 1 modülünde $n\alpha$ noktaları; her noktanın üstünde $n$ sayısı vardır. Çentikler $\frac{1}{13}$'ün katlarıdır. $\frac{8}{13}$ kesri $\alpha$'nın bir yakınsayanıdır ve her noktanın kendi çentiğine uzaklığı en çok $\frac{1}{13}$'tür. Demek ki yalnız birkaç nokta 0 ve 1 tam sayılarına yakın olabilir.
:::

::: lemma lem:anex-sum-minima (Minimumların toplamları)
$\alpha$ gerçek bir sayı olsun; $a$ ve $q \ge 1$, $\gcd(a, q) = 1$ ve $|\alpha - \frac aq| \le \frac{1}{q^2}$ koşullarını sağlayan tam sayılar olsun.

(a) Her $\beta$ gerçek sayısı, her $X > 0$ gerçek sayısı ve en çok $M \ge 1$ ardışık $m$ tam sayısından oluşan her blok için
$$ \sum_m \min\Big( X, \frac{1}{2 \lVert m\alpha + \beta \rVert} \Big) \le \Big( \frac Mq + 1 \Big) (3X + q \log 8q) . $$ {#eq:anex-minima-block}

(b) Her $X \ge 1$ gerçek sayısı ve her $M \ge 1$ tam sayısı için
$$ \sum_{m = 1}^M \min\Big( \frac Xm, \frac{1}{2 \lVert m\alpha \rVert} \Big) \le 6 \Big( \frac Xq + M + q \Big) \log 8qM . $$ {#eq:anex-minima-weighted}
:::

::: proof
*Adım 1: $q$ tam sayıdan oluşan bir blok.* $0 \le r < q$ olmak üzere $m = m_0 + r$ olsun. $|\delta| \le \frac{1}{q^2}$ olmak üzere $\alpha = \frac aq + \delta$ ve $b$ bir tam sayı, $|\eta| \le \frac12$ olmak üzere $m_0 \alpha + \beta = \frac{b + \eta}{q}$ yazın. O zaman $\eta' = \eta + qr\delta$ ve $|\eta'| \le \frac12 + 1 = \frac32$ olmak üzere $m\alpha + \beta = \frac{ar + b + \eta'}{q}$ olur. $\gcd(a, q) = 1$ olduğundan $ar + b$ sayıları $q$ modülündeki bütün sınıfları dolaşır. $k$, $k \equiv ar + b$ ve $-\frac q2 < k \le \frac q2$ koşullarını sağlayan sayı olsun. Her $k$ bir kez gelir ve $\lVert m\alpha + \beta \rVert \ge \frac1q (|k| - \frac32)$'dir. $k = -1, 0, 1$ için $X$ sınırını kullanırız. Öbür terimler en çok şunu verir:
$$ 2 \sum_{2 \le k \le q/2} \frac{q}{2 (k - \frac32)} \le q \Big( 2 + \int_2^{q/2} \frac{du}{u - \frac32} \Big) \le q (2 + \log q) \le q \log 8q , $$
burada integral yalnız $q \ge 4$ için vardır. Demek ki bir blok ya da onun bir parçası en çok $3X + q \log 8q$ verir. (a)'daki $M$ tam sayı en çok $\frac Mq + 1$ blokta bulunur. Bu, (a)'yı ispatlar.

*Adım 2: ilk $\frac q2$ tam sayı.* $1 \le m \le \frac q2$ için $\frac{ma}{q}$ bir tam sayı değildir, dolayısıyla $\lVert \frac{ma}{q} \rVert \ge \frac1q$'dur. $m |\delta| \le \frac{1}{2q}$ hatası bunun en çok yarısıdır. Demek ki $\lVert m\alpha \rVert \ge \frac12 \lVert \frac{ma}{q} \rVert$'dir ve bu $m$'ler en çok $2 \sum_{1 \le k \le q/2} \frac qk \le 2q (1 + \log q) \le 2q \log 8q$ verir.

*Adım 3: öbür tam sayılar.* Bunları $h = 1, 2, \dots$ için $\frac q2 + (h - 1) q < m \le \frac q2 + hq$ bloklarına ayırırız. $h$ numaralı blokta $\frac Xm \le \frac{2X}{hq}$'dur. Adım 1'e göre blok en çok $\frac{6X}{hq} + q \log 8q$ verir. En çok $\frac Mq + 1 \le M + 1$ blok vardır, dolayısıyla hepsi birlikte en çok $\frac{6X}{q} (1 + \log(M + 1)) + (M + q) \log 8q$ verir. Burada $1 + \log(M + 1) \le \log 8qM$'dir. Adım 2'nin sınırını ekleyin.
:::

Lemma, orta büyüklükteki $q$'lar için yararlıdır. @thm:cfr-error gereğince $\alpha$'nın her $\frac aq$ yakınsayanı varsayımı sağlar.

## Hemen hemen doğrusal olan bir faz

$n$'den $n + 1$'e adım, fazı yaklaşık $f'(n)$ kadar değiştirir. $f'(n)$ bütün tam sayılardan uzak duruyorsa ve monotonsa, toplamı teleskopik bir toplamla karşılaştırabiliriz.

::: theorem thm:anex-kusmin-landau (Kusmin, Landau)
$0 < \lambda \le \frac12$ olsun, $a \le b$ tam sayılar olsun ve $f$, $[a, b]$ üzerinde türevlenebilir olsun. $f'$ monoton olsun ve $[a, b]$'deki bütün $x$'ler için $\lVert f'(x) \rVert \ge \lambda$ olsun. O zaman
$$ \Big|\sum_{n = a}^b e(f(n)) \Big| \le \cot \frac{\pi\lambda}{2} \le \frac{2}{\pi\lambda} . $$ {#eq:anex-kusmin-landau}
:::

::: proof
$a = b$ ise toplamın büyüklüğü 1'dir ve $\cot \frac{\pi\lambda}{2} \ge \cot \frac\pi4 = 1$'dir. $a < b$ olsun.

*Adım 1: bir normal biçim.* Bir türev, herhangi iki değerinin arasındaki bütün değerleri alır. Demek ki $f'$, $k$ bir tam sayı olmak üzere, tek bir $[k + \lambda, k + 1 - \lambda]$ aralığında kalır. $f(x)$'in yerine $f(x) - kx$ koyun. Bu, hiçbir terimi değiştirmez ve artık $\lambda \le f' \le 1 - \lambda$'dır. $f'$ azalıyorsa $f(x)$'in yerine $x - f(x)$ koyun. Yeni toplam eskisinin karmaşık eşleniğidir ve yeni türev $1 - f'$ aynı sınırlar arasında artar. Demek ki $f'$ artıyor olsun.

*Adım 2: teleskopik bir toplam.* $a \le n < b$ için $e_n = e(f(n))$ ve $g_n = f(n + 1) - f(n)$ yazın. Ortalama değer teoremine göre $g_n$, $f'$'nün $(n, n + 1)$'deki bir değeridir. Demek ki $\lambda \le g_a \le g_{a + 1} \le \dots \le g_{b - 1} \le 1 - \lambda$'dır. $e_n - e_{n + 1} = e_n (1 - e(g_n))$ olduğundan, $C_n = \frac{1}{1 - e(g_n)} = \frac12 (1 + i \cot \pi g_n)$ olmak üzere $e_n = (e_n - e_{n + 1}) \, C_n$ olur. Bunları $a \le n < b$ için toplayın, $e_b$'yi ekleyin ve her $e_n$'nin çarpanlarını bir araya getirin:
$$ \sum_{n = a}^b e_n = e_a C_a + \sum_{n = a + 1}^{b - 1} e_n (C_n - C_{n - 1}) + e_b (1 - C_{b - 1}) . $$ {#eq:anex-telescoping}

*Adım 3: büyüklükler.* Kotanjant $(0, \pi)$ üzerinde azalır, dolayısıyla $\cot \pi g_n$ sayıları azalır. Ortadaki toplam mutlak değerce en çok $\frac12 (\cot \pi g_a - \cot \pi g_{b - 1})$'dir. Ayrıca $|C_a| = \frac{1}{2 \sin \pi g_a}$ ve $|1 - C_{b - 1}| = \frac{1}{2 \sin \pi g_{b - 1}}$'dir. $\frac{1 + \cos y}{\sin y} = \cot \frac y2$ ve $\frac{1 - \cos y}{\sin y} = \tan \frac y2$ formülleri toplamda şunu verir:
$$ \Big|\sum_{n = a}^b e_n \Big| \le \frac12 \cot \frac{\pi g_a}{2} + \frac12 \tan \frac{\pi g_{b - 1}}{2} \le \frac12 \cot \frac{\pi\lambda}{2} + \frac12 \tan\Big( \frac\pi2 - \frac{\pi\lambda}{2} \Big) = \cot \frac{\pi\lambda}{2} . $$
Teoremin son eşitsizliği, $0 \le y < \frac\pi2$ için $\tan y \ge y$ olmasıdır.
:::

Buna **Kusmin-Landau eşitsizliği** (Kusmin-Landau inequality) denir. Sınır, terimlerin sayısını içermez.

::: example ex:anex-log-phase (Bir zeta toplamının ilk kısmı)
$t > 0$ olmak üzere $f(u) = -\frac{t}{2\pi} \log u$ olsun. O zaman $f'(u) = -\frac{t}{2\pi u}$ artar. $u \ge \frac t\pi$ için $|f'(u)| \le \frac12$, dolayısıyla $\lVert f'(u) \rVert = \frac{t}{2\pi u}$ olur. $N \ge \frac t\pi$ olmak üzere $N \le n \le 2N$ üzerinde $\lambda = \frac{t}{4\pi N}$ alabiliriz ve $|\sum_{n = N}^{2N} n^{-it} | \le \frac{8N}{t}$ olur. $t = N = 1000$ için sınır 8'dir ve toplamın büyüklüğü 3.01'dir.
:::

::: pitfall pit:anex-monotone
Tam sayılardan uzaklık bütün aralık üzerinde gereklidir. Bir $k$ tam sayısı için $f'(x) = k$ ise $x$'in yakınındaki terimler aynı yönü gösterir ve üst üste eklenir. Bu yüzden $f(x) = \frac{x^2}{2M}$ ve $|x| \le \frac M2$ için, $f'$ monoton olduğu hâlde, toplamın büyüklüğü yaklaşık $\sqrt M$'dir.
:::

::: check chk:anex-slow
1. $\lVert \alpha \rVert = 0.01$ ve $N = 1000$ olsun. @lem:anex-geometric hangi sınırı verir?
2. $\lVert \alpha \rVert = \lambda$ olmak üzere $f(n) = n\alpha$ için @thm:anex-kusmin-landau hangi sınırı verir? Küçük $\lambda$ için bunu @lem:anex-geometric ile karşılaştırın.
:::
