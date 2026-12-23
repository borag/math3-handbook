---
title: "Biriciklik ve çarpımlar"
source: content/T3-analytic-number-theory/01-dirichlet-series/04-ands-uniqueness.md
source_hash: "a2234e1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Fonksiyonlarla hesap yapmak ve sonucu diziler hakkında bir ifade olarak okumak istiyoruz. Bunun için bir fonksiyonun yalnız bir katsayı dizisi olmalıdır. Büyük bir $\sigma$ için bir Dirichlet serisinin ilk terimi ötekilerden çok daha büyüktür: $\zeta(20) = 1.00000095\ldots$ Demek ki $\sigma \to \infty$ iken limit $a_1$'i verir. $a_1$'i çıkarın, $2^\sigma$ ile çarpın; bu kez limit $a_2$'yi verir.

::: theorem thm:ands-uniqueness (Katsayıların biricikliği)
$F(s) = \sum a_n n^{-s}$ ve $G(s) = \sum b_n n^{-s}$, her biri bir noktada yakınsayan iki Dirichlet serisi olsun. Büyük bütün gerçek $\sigma$'lar için $F(\sigma) = G(\sigma)$ ise, bütün $n$'ler için $a_n = b_n$'dir.
:::

::: proof
$c_n = a_n - b_n$ olsun. $H(s) = \sum c_n n^{-s}$ serisi bir yerde yakınsar, dolayısıyla @prop:ands-abscissas gereğince gerçek bir $\sigma_1$'de mutlak yakınsar. $c_n$'lerden en az birinin 0'dan farklı olduğunu varsayın ve $m$, $c_m \ne 0$ olan en küçük indis olsun. $\sigma \ge \sigma_1$ için
$$ \big\lvert m^\sigma H(\sigma) - c_m \big\rvert \le \sum_{n > m} \lvert c_n \rvert \Big( \frac mn \Big)^\sigma \le \Big( \frac{m}{m + 1} \Big)^{\sigma - \sigma_1} \sum_{n > m} \lvert c_n \rvert \Big( \frac mn \Big)^{\sigma_1} . $$
Son toplam $\sigma$'ya bağlı değildir, dolayısıyla $\sigma \to \infty$ iken sağ taraf 0'a yakınsar. Ama büyük $\sigma$ için $H(\sigma) = 0$'dır, dolayısıyla sol taraf $\lvert c_m \rvert$'dir. Bu bir çelişkidir.
:::

Daha azı da yeter. Özdeşlik teoremi (@thm:cif-identity) gereğince, $F$ ve $G$'nin, her ikisinin de yakınsadığı bir yarı düzlemde yığılma noktası olan bir küme üzerinde aynı olması yeter.

## Çarpım

$\sum f(n) n^{-s}$ ve $\sum g(n) n^{-s}$ gibi iki seri, @eq:ands-tau-series eşitliğindeki gibi çarpılır. $f(a) a^{-s}$ ile $g(b) b^{-s}$'nin çarpımı $n = ab$'ye aittir. $ab = n$ olan bütün ikililer birlikte, @def:arf-convolution tanımındaki $(f * g)(n) = \sum_{ab = n} f(a) g(b)$ Dirichlet evrişimini verir.

::: theorem thm:ands-product (İki Dirichlet serisinin çarpımı)
$F(s) = \sum f(n) n^{-s}$ ve $G(s) = \sum g(n) n^{-s}$'nin her ikisi de $s$'de mutlak yakınsasın. O zaman $f * g$'nin Dirichlet serisi $s$'de mutlak yakınsar ve toplamı $F(s)\, G(s)$'dir.
:::

::: proof
$f_1(n) = \lvert f(n) \rvert n^{-\sigma}$ ve $g_1(n) = \lvert g(n) \rvert n^{-\sigma}$ olsun. Her $N$ için
$$ \sum_{n \le N} \frac{\lvert (f * g)(n) \rvert}{n^\sigma} \le \sum_{ab \le N} f_1(a)\, g_1(b) \le \sum_{a = 1}^\infty f_1(a) \sum_{b = 1}^\infty g_1(b) , $$
dolayısıyla $f * g$'nin serisi mutlak yakınsar. Değeri için kısmi toplamları karşılaştırın:
$$ \sum_{a \le N} \frac{f(a)}{a^s} \sum_{b \le N} \frac{g(b)}{b^s} - \sum_{n \le N} \frac{(f * g)(n)}{n^s} = \sum_{\substack{a, b \le N \\ ab > N}} \frac{f(a) g(b)}{(ab)^s} . $$
Sağdaki her terimde $a > \sqrt N$ ya da $b > \sqrt N$'dir. Demek ki sağ tarafın mutlak değeri en çok $\sum_{a > \sqrt N} f_1(a) \sum_b g_1(b) + \sum_a f_1(a) \sum_{b > \sqrt N} g_1(b)$'dir ve bu, $N \to \infty$ iken 0'a yakınsar.
:::

Teorem mutlak yakınsaklık hakkındadır. $F$ ve $G$, $s$'de yalnızca koşullu yakınsadığında ispat ilk satırında bozulur. Ama $F(s) G(s) = \sum (f * g)(n) n^{-s}$ eşitliği, üç serinin hepsinin $\sigma_c$ apsislerinin sağındaki her $s$'de yine doğrudur. Üç fonksiyon orada holomorftur ve eşitlik büyük $\sigma$ için geçerlidir.

## Bir seriden üç seri

Sabit $\mathbf{1}$ dizisinin serisi $\zeta(s)$'dir. Evrişimin, $\varepsilon(1) = 1$ ve $n > 1$ için $\varepsilon(n) = 0$ olan $\varepsilon$ birim elemanının serisi 1'dir. Teoremle, T1'in her özdeşliği fonksiyonlar arasında bir eşitliğe dönüşür.

::: proposition prop:ands-first-series (μ, Λ ve φ'nin serileri)
$\sigma > 1$ için $\zeta(s) \ne 0$'dır ve
$$ \sum_{n = 1}^\infty \frac{\mu(n)}{n^s} = \frac{1}{\zeta(s)} , \qquad \sum_{n = 1}^\infty \frac{\Lambda(n)}{n^s} = -\frac{\zeta'(s)}{\zeta(s)} . $$ {#eq:ands-mu-lambda}
$\sigma > 2$ için
$$ \sum_{n = 1}^\infty \frac{\varphi(n)}{n^s} = \frac{\zeta(s - 1)}{\zeta(s)} . $$ {#eq:ands-phi-series}
Üç serinin hepsi bu yarı düzlemlerde mutlak yakınsar.
:::

::: proof
$\lvert \mu(n) \rvert \le 1$ olduğundan birinci seri $\sigma > 1$ için mutlak yakınsar. @prop:arf-mobius-sum gereğince $\mu * \mathbf{1} = \varepsilon$'dur, dolayısıyla $\zeta(s)$ ile çarpımı 1'dir. Özel olarak $\zeta(s) \ne 0$'dır.

@ex:arf-mangoldt-inversion gereğince $\Lambda * \mathbf{1} = \log$'dur. $0 \le \Lambda(n) \le \log n$ ve $\log n = O_\varepsilon(n^\varepsilon)$ olduğundan $\Lambda$'nın serisi $\sigma > 1$ için mutlak yakınsar. @thm:ands-convergence gereğince $\log n$'nin serisi $-\zeta'(s)$'dir. Demek ki $\Lambda$'nın serisi çarpı $\zeta(s)$, $-\zeta'(s)$'dir.

@prop:arf-phi-mobius gereğince $\varphi = \mu * \mathrm{id}$'dir. $\mathrm{id}(n) = n$'nin serisi, $\sigma > 2$ için, $\sum n^{1 - s} = \zeta(s - 1)$'dir.
:::

$s = 2$'de birinci formül $\sum \frac{\mu(n)}{n^2} = \frac{6}{\pi^2} = 0.6079$ der. İlk on terimi $0.6163$ verir. Şimdi ikinci formüle fonksiyonun tarafından bakın. $-\zeta'/\zeta$ oranının, $\zeta$'nın her sıfırında ve her kutbunda bir kutbu vardır. $\Lambda(n)$'nin bir toplamı ise asalların ağırlıklı bir sayımıdır. Bu, asallar ile sıfırlar arasındaki köprüdür ve Bölüm 3, 6 ve 7 bu köprüden geçer.

::: check chk:ands-uniqueness
1. $\zeta(s)^2 \cdot \frac{1}{\zeta(s)}$ fonksiyonu hangi dizinindir ve bu, T1'in hangi özdeşliğidir?
2. $\frac{1}{\zeta(s)^2}$'nin Dirichlet serisinin ilk dört katsayısını bulun.
3. $\sin s$, $\sigma > 1$ için bir Dirichlet serisinin toplamı olabilir mi? Gerçek $s$'ye bakın.
:::
