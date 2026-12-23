---
title: Serilerin toplamları
source: content/N5-complex-analysis/06-residues/07-res-sums.md
source_hash: "f9b0d498"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:res-cot gereğince $\pi \cot \pi z$ fonksiyonunun her tam sayıda rezidüsü $1$ olan basit bir kutbu vardır. $f$, $n$ tam sayısında holomorf ise $\pi \cot(\pi z) f(z)$ çarpımının orada rezidüsü $f(n)$'dir, bunu @prop:res-simple-pole verir. Yani bir $\sum f(n)$ toplamı, rezidülerin toplamıdır. Büyük kapalı eğriler üzerindeki integraller $0$'a yakınsarsa, tam sayılardaki ve $f$'nin kutuplarındaki rezidülerin toplamı $0$ olur.

## Kareler

$N = 1, 2, \dots$ için $C_N$, köşeleri $(N + \frac12)(\pm 1 \pm i)$ olan karenin saat yönünün tersine dolaşılan sınırı olsun. Kenarları iki tam sayının tam ortasından geçer ve @fig:res-squares içindeki resimde görüldüğü gibi $\pi \cot \pi z$ fonksiyonunun bütün kutuplarından uzak durur.

::: figure fig:res-squares {fig=n5-res-squares width=0.55}
Köşeleri $(N + \frac12)(\pm 1 \pm i)$ olan $C_1$, $C_2$ ve $C_3$ kareleri, $\pi \cot \pi z$ fonksiyonunun tam sayılardaki kutupları ve $\frac{1}{z^2 + 1}$ fonksiyonunun $\pm i$ kutupları. Her karenin üzerinde $|\cot \pi z| \le \coth \frac{\pi}{2} \approx 1.090$.
:::

::: lemma lem:res-cot-bound (Karelerin üzerinde kotanjant)
Her $N \ge 1$ ve $z \in C_N^*$ için $|\cot \pi z| \le \coth \frac{\pi}{2} < 2$.
:::

::: proof
Düşey kenarlarda $z = \pm (N + \frac12) + iy$ olur. Kotanjantın periyodu $\pi$'dir ve $\cot(w + \frac{\pi}{2}) = -\tan w$ olduğundan $\cot \pi z = -\tan(i\pi y) = -i \tanh \pi y$ bulunur, bunun modülü $1$'den küçüktür. Yatay kenarlarda $z = x + iy$ ve $|y| = N + \frac12 \ge \frac12$ olur. $q = e^{2\pi i z}$ için $\cot \pi z = i \frac{q + 1}{q - 1}$ ve $|q| = e^{-2\pi y}$ olur. $y \ge \frac12$ için $|q| \le e^{-\pi}$ ve $|\cot \pi z| \le \frac{1 + e^{-\pi}}{1 - e^{-\pi}} = \coth \frac{\pi}{2}$ olur. $y \le -\frac12$ için aynı sınır, $q$ yerine $1/q$ alınarak elde edilir.
:::

::: lean lem:res-cot-bound
:::

## Rasyonel fonksiyonların toplamları

::: theorem thm:res-series-sum (Rezidülerle toplamlar) {lean="none: rests on thm:res-residue-theorem"}
$f = P/Q$, $\deg Q \ge \deg P + 2$ olan bir rasyonel fonksiyon ve $a_1, \dots, a_k$ onun kutupları olsun. O zaman
$$ \sum_{n \in \mathbb{Z}, \, n \ne a_j} f(n) = -\sum_{j=1}^{k} \operatorname{Res}\big( \pi \cot(\pi z) f(z), a_j \big) , $$ {#eq:res-series-sum}
olur. Burada soldaki toplam, $f$'nin kutbu olmayan tam sayılar üzerinden alınır ve mutlak yakınsaktır.
:::

::: proof
Büyük $|z|$ için $|f(z)| \le K/|z|^2$ olur, bu yüzden toplam $\sum 1/n^2$ ile karşılaştırılarak mutlak yakınsar. $g(z) = \pi \cot(\pi z) f(z)$ olsun. Kutupları tam sayılar ve $a_j$'lerdir. $N$'yi bütün $|a_j| < N$ olacak kadar büyük alın. $C_N$ eğrisinin, $|n| \le N$ olan $n$ tam sayıları ve her $a_j$ etrafındaki indisi $1$'dir. @thm:res-residue-theorem gereğince
$$ \oint_{C_N} g(z) \, dz = 2\pi i \Big( \sum_{|n| \le N, \, n \ne a_j} f(n) + \sum_{j=1}^{k} \operatorname{Res}(g, a_j) \Big) . $$
$C_N$ üzerinde $|z| \ge N + \frac12$ olduğundan @lem:res-cot-bound gereğince $|g| \le 2\pi K/N^2$ olur. $C_N$'nin uzunluğu $4(2N + 1)$'dir ve integral en çok $\frac{8\pi K (2N + 1)}{N^2} \to 0$ olur. $N \to \infty$ alın.
:::

::: example ex:res-sum-squares-plus ($1/(n^2 + b^2)$ toplamı)
$b > 0$ ve kutupları $\pm ib$ olan $f(z) = \frac{1}{z^2 + b^2}$ olsun. @eq:res-simple-pole gereğince ve $\cot(iw) = -i \coth w$ kullanılarak
$$ \operatorname{Res}(g, ib) = \frac{\pi \cot(i\pi b)}{2ib} = -\frac{\pi \coth \pi b}{2b} , $$
bulunur ve $-ib$ noktasındaki rezidü de aynıdır. Böylece
$$ \sum_{n \in \mathbb{Z}} \frac{1}{n^2 + b^2} = \frac{\pi}{b} \coth \pi b . $$ {#eq:res-sum-b}
$b = 1$ için değer $\pi \coth \pi \approx 3.1533$'tür.
:::

::: proposition prop:res-basel (Ters karelerin toplamı)
$$ \sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6} . $$
:::

::: proof
@thm:res-series-sum teoremini, tek kutbu $0$ olan $f(z) = \frac{1}{z^2}$ fonksiyonuna uygulayın. @sec:res-residues kısmında @eq:res-cot-series serisinden bulunduğu gibi, $\frac{\pi \cot \pi z}{z^2}$ fonksiyonunun $0$'daki rezidüsü $-\frac{\pi^2}{3}$'tür. Böylece $\sum_{n \ne 0} \frac{1}{n^2} = \frac{\pi^2}{3}$ olur ve $n$ ile $-n$ için terimler eşittir.
:::

::: lean prop:res-basel
:::

@fig:res-basel serinin ne kadar yavaş yakınsadığını gösteriyor. $N$ terimden sonraki hata $\sum_{n > N} \frac{1}{n^2}$'dir ve N1'deki integral testi gereğince $\frac{1}{N + 1}$ ile $\frac{1}{N}$ arasındadır. Rezidü hesabı limiti hemen verir.

::: figure fig:res-basel {fig=n5-res-basel width=0.6}
$N = 1, \dots, 30$ için $s_N = \sum_{n=1}^{N} \frac{1}{n^2}$ kısmi toplamları ve $\frac{\pi^2}{6} \approx 1.6449$ limiti. $\frac{\pi^2}{6} - s_N$ hatası yaklaşık $\frac1N$'dir: $N = 10$ için $0.0952$, $N = 30$ için $0.0328$'dir.
:::

Aynı yöntem, tam sayı olmayan bir noktada çift katlı kutbu olan serilerin de toplamını verir.

::: example ex:res-shifted-squares ($1/(n + a)^2$ toplamı)
$a$ tam sayı olmayan bir gerçek sayı olsun ve $-a$ noktasında çift katlı kutbu olan $f(z) = \frac{1}{(z + a)^2}$ alın. @eq:res-higher-pole gereğince $\frac{\pi \cot \pi z}{(z + a)^2}$ fonksiyonunun $-a$ noktasındaki rezidüsü, $\pi \cot \pi z$ fonksiyonunun $-a$ noktasındaki türevidir, bu da $-\frac{\pi^2}{\sin^2 \pi a}$'dir. Böylece @thm:res-series-sum şunu verir:
$$ \sum_{n \in \mathbb{Z}} \frac{1}{(n + a)^2} = \frac{\pi^2}{\sin^2 \pi a} . $$ {#eq:res-shifted-squares}
$a = \frac12$ için sol taraf $4 \sum_{n \in \mathbb{Z}} \frac{1}{(2n + 1)^2} = 8 \sum_{n \ge 0} \frac{1}{(2n + 1)^2}$'dir ve sağ taraf $\pi^2$'dir. Demek ki tek sayıların ters karelerinin toplamı $\frac{\pi^2}{8}$'dir. Bu, @prop:res-basel ile uyumludur: çift terimler bütün toplamın $\frac14$'üdür ve $\frac34 \cdot \frac{\pi^2}{6} = \frac{\pi^2}{8}$'dir.
:::

Alterne toplamlar, $\pi \cot \pi z$ yerine $\frac{\pi}{\sin \pi z}$ kullanır. @ex:res-cot gereğince bu fonksiyonun $n$ tam sayısında rezidüsü $(-1)^n$'dir ve $C_N$ kareleri üzerinde aynı biçimde sınırlıdır. Böylece $\sum (-1)^n f(n)$, $\frac{\pi f(z)}{\sin \pi z}$ fonksiyonunun $f$'nin kutuplarındaki rezidüleri toplamının eksilisidir. Ayrıntılar @exr:res-mitrinovic içindedir.

$n$ noktasında rezidüsü $(-1)^n$ olan $\frac{\pi}{\sin \pi z}$ fonksiyonuyla aynı ispat, alterne toplamları verir (@exr:res-mitrinovic). @eq:res-cot-series içindeki $z^3$ katsayısı $\sum 1/n^4 = \pi^4/90$ sonucunu verir (@exr:res-zeta-four). Bölüm 12 bu değerlere zeta fonksiyonunun değerleri olarak geri döner.

::: check chk:res-sums
1. $\operatorname{Res}\big( \frac{\pi \cot \pi z}{z^2 + 4}, 2i \big)$ değerini hesaplayın.
2. @prop:res-basel içindeki toplam neden $n = 0$ terimini dışarıda bırakır?
3. @eq:res-cot-series içindeki hangi katsayı $\sum_{n=1}^\infty \frac{1}{n^4}$ toplamını verir?
:::
