---
title: Hankel operatörleri
source: content/N24-integral-equations/10-toeplitz-szego/04-tplz-hankel.md
source_hash: "3bef3584"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T(ab) - T(a) T(b) = H(a) H(\tilde b)$ formülü, çarpımın hatasını iki Hankel operatörüne taşır. Bu kısım, hatanın birçok durumda küçük olduğunu gösterir: iki sembolden biri sürekliyse hata kompakt bir operatördür.

## Bir Hankel operatörü ne zaman kompakttır

::: proposition prop:tplz-hankel-compact (Kompakt Hankel operatörleri) {lean="none: the library has no Hankel operators"}
$a \in L^\infty(\mathbb{T})$ olsun.

1. $a$ sürekliyse $H(a)$ kompakttır.
2. $H(a)$ operatörü, ancak ve ancak $\sum_{k \ge 1} k \, |a_k|^2 < \infty$ ise bir Hilbert-Schmidt operatörüdür. Bu durumda
$$ \lVert H(a) \rVert_{\mathrm{HS}}^2 = \sum_{k=1}^{\infty} k \, |a_k|^2 . $$ {#eq:tplz-hankel-hs}
:::

::: proof
1. $a$ sürekli olsun. $\sigma_N a$ Fejér ortalamasının katsayısı $|k| \le N$ için $\big( 1 - \frac{|k|}{N+1} \big) a_k$, öteki $k$'ler için 0'dır (@prop:fejr-fejer-formula). Demek ki $H(\sigma_N a)$'nın matrisinin yalnızca sonlu çoklukta elemanı 0'dan farklıdır ve $H(\sigma_N a)$ sonlu ranklıdır. Her $b \in L^\infty(\mathbb{T})$ için $\lVert H(b) \rVert \le \lVert b \rVert_\infty$'dur, çünkü $J$ normları korur ve $\lVert P \rVert = 1$'dir. Demek ki
$$ \lVert H(a) - H(\sigma_N a) \rVert \le \lVert a - \sigma_N a \rVert_\infty \longrightarrow 0 $$
olur; bu, Fejér teoremidir (@thm:fejr-fejer). Sonlu ranklı operatörlerin normda bir limiti kompakttır (@prop:fred-ideal).

2. Hilbert-Schmidt normunun karesi, $|a_{j+k+1}|^2$'nin bütün $j, k \ge 0$ üzerinden toplamıdır (@def:cst-hilbert-schmidt). $l = j + k + 1$ sayısı tam olarak $l$ tane $(j, k)$ çiftinde ortaya çıkar.
:::

::: corollary cor:tplz-product-error (Bir çarpımın hatası) {lean="none: the library has no Toeplitz and no Hankel operators"}
$a, b \in L^\infty(\mathbb{T})$ olsun.

1. $a$ ya da $b$ sürekliyse $T(ab) - T(a) T(b)$ kompakttır.
2. $\sum_{k \ge 1} k \, |a_k|^2 < \infty$ ve $\sum_{k \ge 1} k \, |b_{-k}|^2 < \infty$ ise $T(ab) - T(a) T(b)$, iki Hilbert-Schmidt operatörünün çarpımıdır ve izi şudur:
$$ \operatorname{tr} \big( T(ab) - T(a) T(b) \big) = \sum_{k=1}^{\infty} k \, a_k \, b_{-k} . $$ {#eq:tplz-product-trace}
:::

::: proof
@prop:tplz-product gereğince fark $H(a) H(\tilde b)$'dir. $a$ sürekliyse birinci çarpan kompakttır; $b$ sürekliyse $\tilde b$ süreklidir ve ikinci çarpan kompakttır. Bu, @prop:fred-ideal gereğince madde 1'i ispatlar. Madde 2 için, $\tilde b_k = b_{-k}$ olduğundan, @prop:tplz-hankel-compact gereğince iki çarpan da Hilbert-Schmidt operatörüdür. $1, z, z^2, \dots$ tabanıyla @prop:fdet-trace içindeki iz şudur:
$$ \sum_{j \ge 0} \sum_{k \ge 0} a_{j+k+1} \, \tilde b_{k+j+1} = \sum_{l \ge 1} l \, a_l \, b_{-l} . $$
:::

Madde 2'deki koşul, $a$'nın ve $b$'nin her birinin katsayılarının birer yarısıyla ilgilidir. @eq:tplz-product-trace içindeki sayı, güçlü limit teoreminin üssündeki toplamdır. @sec:tplz-strong-szego kısmında oraya buradan gelir.

## Hilbert matrisi

Hilbert matrisinin elemanları, $j, k \ge 0$ için $\frac{1}{j + k + 1}$'dir. N7, onun $\ell^2$ üzerinde, normu en çok $\pi$ olmak üzere sınırlı olduğunu gösterdi (@thm:bop-hilbert-inequality). Bu bir Hankel matrisidir ve bir sembol ikinci bir ispat verir.

::: example ex:tplz-hilbert (Hilbert matrisi ve sembolü)
$k \ge 1$ için $a_k = \frac1k$ olan sınırlı bir $a$ fonksiyonu arıyoruz. İlk akla gelen $\sum_{k \ge 1} \frac{z^k}{k} = - \log(1 - z)$'dir, ama bu fonksiyon $z = 1$'in yakınında sınırlı değildir. Bir Hankel matrisi $k \le 0$ olan katsayıları kullanmaz. Demek ki onları seçebiliriz ve şunu alırız:
$$ a(e^{i\theta}) = i(\pi - \theta) , \qquad 0 < \theta < 2\pi . $$
Kısmi integrasyon $k \ne 0$ için şunu verir:
$$ a_k = \frac{i}{2\pi} \int_0^{2\pi} (\pi - \theta) e^{-ik\theta} \, d\theta = \frac{i}{2\pi} \cdot \frac{2\pi}{ik} = \frac1k , $$
Ayrıca $a_0 = 0$'dır. Demek ki $H(a)$, Hilbert matrisidir ve $\lVert H(a) \rVert \le \lVert a \rVert_\infty = \pi$'dir. Sembol $z = 1$'de $-i\pi$'den $i\pi$'ye sıçrar.

Hilbert matrisi kompakt değildir. $f_n = n^{-1/2} (1 + z + \dots + z^{n-1})$ olsun. Bu bir birim vektördür ve
$$ \langle f_n, H(a) f_n \rangle = \frac1n \sum_{j, k = 0}^{n-1} \frac{1}{j + k + 1} \ge \frac1n \cdot \frac{n^2}{2n} = \frac12 . $$
Öte yandan her $g$ polinomu için $\langle g, f_n \rangle \to 0$'dır ve $f_n$'ler birim vektörler olduğundan bu, her $g \in H^2$ için geçerlidir. Demek ki $f_n$ zayıf olarak 0'a yakınsar. $H(a)$ kompakt olsaydı @prop:fred-weak-to-norm gereğince $\lVert H(a) f_n \rVert_2 \to 0$ olurdu. Bu, $\frac12$ alt sınırıyla çelişir.
:::

Norm tam olarak $\pi$'dir (@exr:tplz-hilbert-norm). Sonlu köşeler ona yavaş yaklaşır. $n$ boyutlu köşenin en büyük tekil değeri $n = 20$ için 1.907, $n = 200$ için 2.274 ve $n = 2000$ için 2.501'dir. @fig:tplz-hankel tekil değerleri pürüzsüz bir sembolünkilerle karşılaştırır.

::: figure fig:tplz-hankel {fig=n24-tplz-hankel width=0.8}
Logaritmik ölçekte $s_1, \dots, s_9$ tekil değerleri. En alttaki noktalar, $a(z) = e^z$ için $H(a)$'ya aittir. Öteki üç sıra, aşağıdan yukarıya, Hilbert matrisinin $n = 20$, $200$ ve $2000$ boyutlu köşelerine aittir.
:::

$a(z) = e^z$ için elemanlar $\frac{1}{(j+k+1)!}$'dir ve tekil değerler her geometrik diziden daha hızlı azalır. Hilbert matrisinde ise köşelerin her bir tekil değeri $n$ ile büyür.

## En iyi sembol

$a_1, a_2, \dots$ katsayıları aynı olan farklı fonksiyonların Hankel operatörü aynıdır. Operatör normu, her birinin maksimum normundan büyük değildir. Zeev Nehari, bu sınırların en iyisinin norm olduğunu ispatladı. Onun teoremini ve Philip Hartman'ın kompaktlık üzerine teoremini ispatsız ifade ediyoruz. İspatlar [@nehari1957], [@hartman1958] ve [@bottchersilbermann2006, Bölüm 2]'dedir.

::: theorem thm:tplz-nehari (Nehari teoremi) {lean="none: the library has no Hankel operators, and the book states the theorem without a proof"}
$\alpha_1, \alpha_2, \dots$ karmaşık sayılar olsun. $(\alpha_{j+k+1})_{j, k \ge 0}$ matrisi, ancak ve ancak her $k \ge 1$ için $b_k = \alpha_k$ olan bir $b \in L^\infty(\mathbb{T})$ fonksiyonu varsa $H^2$ üzerinde sınırlı bir operatör verir. Bu durumda operatörün normu, böyle bütün $b$'ler üzerinden $\lVert b \rVert_\infty$'un en küçük değeridir ve bir $b$ bu değere ulaşır.
:::

::: theorem thm:tplz-hartman (Hartman teoremi) {lean="none: the library has no Hankel operators, and the book states the theorem without a proof"}
$a \in L^\infty(\mathbb{T})$ olsun. $H(a)$ operatörü, ancak ve ancak $\mathbb{T}$ üzerinde her $k \ge 1$ için $b_k = a_k$ olan sürekli bir $b$ fonksiyonu varsa kompakttır.
:::

Birinci sonuca **Nehari teoremi** (Nehari's theorem) denir. Bu teorem, örneğin en iyi sembolü bulduğunu söyler. Her $k \ge 1$ için $b_k = \frac1k$ olan her sınırlı $b$ fonksiyonu için $\lVert b \rVert_\infty \ge \pi$'dir, çünkü Hilbert matrisinin normu $\pi$'dir. İkinci sonuç, @prop:tplz-hankel-compact önermesinin 1. maddesinin, olabilecek en iyi biçimde, karşıtıdır. Demek ki hiçbir sürekli fonksiyonun $k \ge 1$ için katsayıları $\frac1k$ değildir.

::: pitfall pit:tplz-hankel-symbol (Sembol tek türlü belirli değildir)
Bir Toeplitz operatörü sembolünü belirler ve $\lVert T(a) \rVert = \lVert a \rVert_\infty$'dur. Hankel operatörleri için bu iki ifadeden hiçbiri doğru değildir. $H(a)$ operatörü $a = z^{-1}$ için, ayrıca her sabit $a$ için 0'dır. Büyük bir sembolden Hankel operatörünün büyük olduğu, ya da sürekli olmayan bir sembolden $H(a)$'nın kompakt olmadığı sonucunu çıkarmayın. $\overline{a} \in H^\infty$ ise, $a$ sürekli olmasa da, $H(a) = 0$'dır.
:::

::: check chk:tplz-hankel
1. $H(z^3)$'ün matrisini yazın. Rankı ve Hilbert-Schmidt normu nedir?
2. $k \ge 1$ için $a_k = 2^{-k}$ olsun. $\lVert H(a) \rVert_{\mathrm{HS}}$'yi @eq:tplz-hankel-hs ile hesaplayın. Matrisin rankı 1'dir. Bu, $\lVert H(a) \rVert$ hakkında ne söyler?
3. $a = z + z^{-1}$ ve her $b \in L^\infty(\mathbb{T})$ için $T(ab) - T(a) T(b)$ kompakt mıdır?
:::
