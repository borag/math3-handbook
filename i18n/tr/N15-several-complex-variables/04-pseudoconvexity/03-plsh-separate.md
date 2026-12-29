---
title: "Her değişkende holomorfluk yeter"
source: content/N15-several-complex-variables/04-pseudoconvexity/03-plsh-separate.md
source_hash: "c5a550d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 1.1 bir soruyu açık bıraktı. $f$, bir $\Omega \subseteq \mathbb{C}^n$ açık kümesi üzerinde, ötekiler sabitken her bir değişkene göre holomorf olan bir fonksiyon olsun. Sürekli ya da sınırlı olduğu varsayımı olmadan $f$ holomorf mudur?

Gerçek değişkenler için cevap hayırdır. $g(0, 0) = 0$ ile $g(x, y) = \frac{xy}{x^2 + y^2}$ fonksiyonu, her sabit $y$ için $x$'e göre ve her sabit $x$ için $y$'ye göre gerçek analitiktir. Ama $x \ne 0$ için $g(x, x) = \frac12$'dir, dolayısıyla $g$ 0'da sürekli değildir. Karmaşık sayılarla bu örnek başarısız olur: $\frac{zw}{z^2 + w^2}$'nin $z$'ye göre $\pm i w$'de bir kutbu vardır. Hartogs 1906'da hiçbir örnek bulunmadığını ispatladı.

::: theorem thm:plsh-separate (Ayrı ayrı analitiklik üzerine Hartogs teoremi) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun. $f \colon \Omega \to \mathbb{C}$ her değişkene göre holomorfsa $f \in \mathcal{O}(\Omega)$'dır. Bu, **ayrı ayrı analitiklik üzerine Hartogs teoremi**dir (Hartogs' theorem on separate analyticity).
:::

@prop:hsev-osgood önermesinin 2. maddesi gereğince, $\Omega$'nın her noktasının, üzerinde $f$'nin sınırlı olduğu bir komşuluğu olduğunu göstermek yeter. İspat bunu dört adımda yapar.

1. Tümevarımla $f$, $z' = (z_1, \ldots, z_{n-1})$ değişkenlerinin tümüne birden göre holomorftur. Baire teoremi, üzerinde $f$'nin sınırlı olduğu ince bir polidisk verir. Bu polidisk $z'$ yönünde incedir ve $z_n$ yönünde tam genişliktedir.
2. Orada $f$, $c_\nu(z_n)$ katsayıları holomorf olan, $z'$'ye göre bir kuvvet serisidir.
3. Her sabit $z_n$ için bu seri büyük bir polidiskte yakınsar. Bu, her $z_n$ noktasında $\lvert c_\nu(z_n) \rvert^{1/\lvert \nu \rvert}$'nin üst limitini sınırlar.
4. Hartogs lemması, daha küçük bir diskteki $z_n$'ler için düzgün olan, biraz daha büyük bir sınır verir. Demek ki seri, verilen noktayı içeren büyük bir polidisk üzerinde sınırlıdır.

@fig:plsh-separate üç polidiski gösterir.

::: figure fig:plsh-separate {fig=n15-plsh-separate width=0.95 panels=2}
$n = 2$ ve $R = 1$ için ispattaki polidiskler, $\operatorname{Re} z_1$ ve $\operatorname{Re} z_2$ düzleminde. Solda: Baire teoremi $p$'nin çevresinde, üzerinde $f$'nin sınırlı olduğu, tam yükseklikte dar bir küme verir. Tek tek serilerin her birinin yakınsadığı küme geniştir. Sağda: Hartogs lemması, 0 noktasının bir komşuluğunu içerecek kadar geniş bir küme üzerinde bir sınır verir.
:::

::: proof
$n$ üzerine tümevarım kullanırız. $n = 1$ için ispatlanacak bir şey yoktur. $n \ge 2$ olsun ve teorem $n - 1$ değişken için doğru olsun. $\Omega$'nın bir noktası verilsin. Bir ötelemeden sonra bu nokta 0'dır. $\lvert z \rvert_\infty \le R$ olan bütün $z$'ler $\Omega$'da olacak biçimde bir $R > 0$ seçin. $z' \in \mathbb{C}^{n-1}$ için $\lvert z' \rvert_\infty$ en büyük $\lvert z_j \rvert$'yi, $P'(p, s)$ ise $\mathbb{C}^{n-1}$'deki, merkezi $p$ ve bütün yarıçapları $s$ olan polidiski göstersin.

*Adım 1.* $X = \{ z' : \lvert z' \rvert_\infty \le R \}$ kümesi bir tam metrik uzaydır. $M = 1, 2, \ldots$ için şunu tanımlayın:
$$ E_M = \{ z' \in X : \lvert f(z', z_n) \rvert \le M \text{ şunların hepsi için: } \lvert z_n \rvert \le R \} . $$ {#eq:plsh-baire}
Sabit $z_n$ için $f(\cdot, z_n)$ fonksiyonu $X$'in yakınında $n - 1$ değişkenin her birine göre holomorftur. Tümevarım varsayımı gereğince holomorftur, dolayısıyla süreklidir. Bu yüzden $E_M$ kapalı kümelerin bir kesişimidir ve kapalıdır. Sabit $z' \in X$ için $f(z', \cdot)$ fonksiyonu $\lvert z_n \rvert \le R$ diski üzerinde süreklidir, dolayısıyla orada sınırlıdır. Bu, $X$'in $E_M$ kümelerinin birleşimi olduğu anlamına gelir. @cor:baire-category sonucunun 3. maddesi gereğince $E_M$'lerin içleri birlikte $X$'te yoğundur. Demek ki bir $M \ge 1$, $\lvert p \rvert_\infty < \frac R4$ olan bir $p$ noktası ve $P'(p, s) \subseteq E_M$ olan bir $s > 0$ sayısı vardır.

*Adım 2.* $P'(p, s) \times D(0, R)$ üzerinde $\lvert f \rvert \le M$'dir. @prop:hsev-osgood önermesinin 2. maddesi gereğince $f$ orada holomorftur. @thm:hsev-taylor gereğince
$$ f(z', z_n) = \sum_\nu c_\nu(z_n) \, (z' - p)^\nu , \qquad c_\nu(z_n) = \frac{1}{\nu!} \, \partial^\nu f(p, z_n) , $$ {#eq:plsh-series}
eşitlikleri geçerlidir; burada $\nu$, $z'$ için çoklu indisler üzerinde dolaşır. @thm:hsev-equivalent gereğince $c_\nu$ fonksiyonları $D(0, R)$ üzerinde holomorftur. Cauchy kestirimleri gereğince orada $\lvert c_\nu \rvert \le M s^{-\lvert \nu \rvert}$'dür.

*Adım 3.* $z_n \in D(0, R)$'yi sabitleyin. $f(\cdot, z_n)$ fonksiyonu $P'(p, \frac34 R)$ üzerinde holomorftur, çünkü bu polidisk $X$'in içindedir. $p$'deki Taylor katsayıları $c_\nu(z_n)$'lerdir. Demek ki @eq:plsh-series içindeki seri bu polidisk üzerinde mutlak yakınsar ve toplamı $f(z', z_n)$'dir. Özel olarak, $0 < t < \frac34 R$ için, sonlu sayıda $\nu$ dışında her $\nu$ için $\lvert c_\nu(z_n) \rvert \, t^{\lvert \nu \rvert} \le 1$'dir. $k \ge 1$ için şunu koyun:
$$ v_k(z_n) = \max_{\lvert \nu \rvert = k} \frac1k \log \lvert c_\nu(z_n) \rvert , \qquad \log 0 = -\infty . $$ {#eq:plsh-coefficients}
O zaman her $t < \frac34 R$ için $\limsup_k v_k(z_n) \le -\log t$'dir. Demek ki her $z_n \in D(0, R)$ için $\limsup_k v_k(z_n) \le -\log(\frac34 R)$'dir.

*Adım 4.* $v_k$ fonksiyonları $D(0, R)$ üzerinde alt harmoniktir. Çünkü $\log \lvert c_\nu \rvert$, @ex:plsh-log gereğince alt harmoniktir. Bir $\nu$ için $v_k(a) = \frac1k \log \lvert c_\nu(a) \rvert$ ise bu sayı $\frac1k \log \lvert c_\nu \rvert$'nün $a$'nın çevresindeki küçük bir çember üzerindeki ortalamasını, dolayısıyla $v_k$'nin ortalamasını aşmaz. 2\. adımın sınırı her $k$ için $v_k \le \log M - \log s$ verir. Demek ki @lem:plsh-hartogs, $c = -\log(\frac34 R)$, $\lvert z_n \rvert \le \frac R2$ kompakt kümesi ve $\varepsilon = \log \frac32$ ile uygulanabilir. Şunu sağlayan bir $k_0$ elde ederiz:
$$ \lvert c_\nu(z_n) \rvert \le \Bigl( \frac2R \Bigr)^{\lvert \nu \rvert} \qquad \text{şunlar için: } \lvert z_n \rvert \le \tfrac R2 \text{ ve } \lvert \nu \rvert \ge k_0 . $$ {#eq:plsh-uniform}
$z' \in P'(p, \frac38 R)$ olsun. $\lvert \nu \rvert \ge k_0$ için serinin terimi en çok $(\frac34)^{\lvert \nu \rvert}$'dür ve bu sayıların bütün $\nu$'ler üzerinden toplamı @eq:hsev-geometric gereğince $4^{n-1}$'dir. Öteki sonlu sayıdaki terim de 2. adım gereğince sınırlıdır. Demek ki $f$, $P'(p, \frac38 R) \times D(0, \frac R2)$ üzerinde sınırlıdır. $\lvert p \rvert_\infty < \frac R4$ olduğundan bu küme, $\lvert z \rvert_\infty < \frac R8$ olan bütün $z$'leri içerir.
:::

Baire teoremi bize $M$'nin ne kadar büyük, $s$'nin ne kadar küçük olduğunu söylemez. Bunun önemi yoktur: $\log M - \log s$'ye yalnızca Hartogs lemmasındaki ortak sınır olarak ihtiyaç duyarız.

Bundan sonra bir fonksiyona, her değişkene göre holomorf olur olmaz holomorf diyebiliriz. $f$'yi daha küçük bir doğru ailesi üzerinde test etmek yetmez. $zw = 0$ için $f(z, w) = 1$ ve $zw \ne 0$ için $f(z, w) = 0$ olan fonksiyon, $w = 0$ doğrusu üzerinde ve $z = 0$ doğrusu üzerinde holomorftur. Ama $w = 1$ doğrusu üzerinde $z = 0$'da sürekli değildir.

::: check chk:plsh-separate
1. İspat, $E_M$'deki $z_n$ diskinin herhangi bir yarıçapının değil, tam $R$ yarıçapının olduğunu nerede kullanır?
2. $E_M$'nin kapalı olduğunu görmek için neden $n - 1$ değişken için teorem gerekir?
3. $f$, $\mathbb{C}^2$ üzerinde, her sabit $w$ için $z$'nin bir polinomu ve her sabit $z$ için $w$'nin bir polinomu olan bir fonksiyon olsun. Hangi teorem $f$'nin holomorf olduğunu söyler?
:::
