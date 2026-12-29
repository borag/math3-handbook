---
title: Uç noktalar ve holomorf fonksiyonlar
source: content/N23-special-functions-asymptotics-approximation/13-jackson-and-bernstein/07-jkbn-analytic.md
source_hash: "3805128b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Uçlar yardım eder

Aralık için durum farklıdır. @cor:jkbn-jackson-interval sonucunun 1. maddesi gereğince, $g(\theta) = f(\cos \theta)$ ile $E_n(f) = E_n^*(g)$'dir. Demek ki hız $f$'ye değil, $g$'ye aittir. $x = \pm 1$ yakınında $g$ fonksiyonu $f$'den daha pürüzsüz olabilir, çünkü $1 - \cos \theta$ yaklaşık $\frac{\theta^2}{2}$'dir.

::: example ex:jkbn-square-root (Uçta bir kök)
$f(x) = \sqrt{1 - x}$ olsun. Bu fonksiyon $\frac12$ üssüyle Hölder süreklidir, daha büyük hiçbir üsle değildir. Demek ki $\omega(f, \delta) = \sqrt\delta$'dır ve sonucun 2. maddesi yalnızca $E_n(f) = O(n^{-1/2})$ verir. Ama
$$ g(\theta) = \sqrt{1 - \cos \theta} = \sqrt2 \, \Big| \sin \frac\theta2 \Big| $$
sabiti $\frac{\sqrt2}{2}$ olan bir Lipschitz fonksiyonudur. Demek ki $E_n(f) \le \frac{\pi \sqrt2}{4(n+1)} < \frac{1.12}{n+1}$'dir. Gerçek sayılar $n = 4$ için $0.0490587$ ve $n = 16$ için $0.0123743$'tür. $n E_n(f)$ çarpımı $0.2$ yakınındadır. $\theta = 2\varphi$ ile $E_n(f) = \sqrt2 \, E_{2n}(|x|)$ elde edilir, dolayısıyla @prop:jkbn-absolute gereğince $\frac1n$ hızı kesindir.

Kök aralığın içindeyse böyle bir kazanç yoktur. $\sqrt{|x|}$ için $g(\theta) = \sqrt{|\cos \theta|}$ fonksiyonu yalnızca $\frac12$ üssüyle Hölder süreklidir. @thm:jkbn-inverse gereğince $n^{-1/2}$ hızı, $\alpha > \frac12$ olan hiçbir $n^{-\alpha}$'ya iyileştirilemez.
:::

Timan'ın bir teoremi bunu her noktada görünür kılar. Öyle bir $C$ sayısı vardır ki her $f \in C[-1, 1]$ ve her $n \ge 1$ için en az bir $p \in \mathcal{P}_n$ şunu sağlar:
$$ |f(x) - p(x)| \le C \, \omega \Big( f, \, \frac{\sqrt{1 - x^2}}{n} + \frac{1}{n^2} \Big) \qquad (-1 \le x \le 1) . $$
Bunu ispatsız ifade ediyoruz; açık erişimli olan [@kopotun2011, Kısım 6.1] kaynağına ya da [@devorelorentz1993, Bölüm 8] kaynağına bakın. Uzaklık ortada $\frac1n$, uçlarda $\frac{1}{n^2}$'dir. Bunlar Bernstein ve Markov eşitsizliklerinin iki büyüklüğüdür.

## Holomorf fonksiyonlar

$f$'nin türevlerden fazlası varsa hız da bir kuvvetten fazlasıdır. Bu alt kısımda fonksiyonların ve polinomların değerleri karmaşık olabilir ve $E_n(f)$, derecesi en çok $n$ olan karmaşık polinomlara uzaklıktır. Gerçek $f$ için bu aynı sayıdır, çünkü bir polinomun gerçek kısmı $[-1, 1]$ üzerinde en az onun kadar iyi bir yaklaşımdır.

$\rho > 1$ için $D_\rho$, odakları $\pm 1$ ve yarı eksenleri $\frac12 (\rho + \frac1\rho)$ ve $\frac12 (\rho - \frac1\rho)$ olan elipsin içindeki açık küme olsun. Bu eğriye sık sık Bernstein elipsi denir. Şu dönüşümü alın:
$$ z = \tfrac12 \Big( w + \frac1w \Big) $$ {#eq:jkbn-joukowski}
Bu dönüşüm, $R > 1$ olan her $|w| = R$ çemberini $R$'nin elipsine, $|w| = 1$ çemberini $[-1, 1]$'e götürür. Demek ki $\frac1\rho < |w| < \rho$ dairesel halkası $D_\rho$'ya gider; orada $w$ ile $\frac1w$ aynı noktayı verir.

::: theorem thm:jkbn-analytic (Holomorf fonksiyonlar için Bernstein sınırı) {lean="none: Mathlib has no rate of polynomial approximation; the proof comes with the Lean file of the volume"}
$\rho > 1$ olsun ve $f$, $D_\rho$ içinde holomorf olsun ve orada $|f| \le M$ olsun. O zaman her $n \ge 0$ için
$$ E_n(f) \le \frac{2M}{\rho - 1} \, \rho^{-n} . $$
:::

::: proof
$F(w) = f \big( \frac12 (w + \frac1w) \big)$ fonksiyonu $\frac1\rho < |w| < \rho$ dairesel halkasında holomorftur ve $|F| \le M$'dir. $F(w) = \sum_{k \in \mathbb{Z}} c_k w^k$ onun Laurent serisi olsun (@thm:laur-laurent). $F(\frac1w) = F(w)$ olduğundan $c_{-k} = c_k$'dir. $c_k = \frac{1}{2\pi i} \int_{|w| = R} F(w) w^{-k-1} \, dw$ formülü her $R < \rho$ için $|c_k| \le M R^{-k}$ verir, dolayısıyla $k \ge 0$ için $|c_k| \le M \rho^{-k}$'dir. $w = e^{i\theta}$ ve $x = \cos \theta$ ile şunu elde ederiz:
$$ f(x) = c_0 + 2 \sum_{k=1}^\infty c_k \cos k\theta = c_0 + 2 \sum_{k=1}^\infty c_k T_k(x) . $$
$k = n$'ye kadar olan toplam, derecesi en çok $n$ olan bir polinomdur. Hata en çok $2 \sum_{k > n} M \rho^{-k} = \frac{2M}{\rho - 1} \rho^{-n}$'dir.
:::

İspattaki seri, $f$'nin Chebyshev serisidir. Karşıtı için bir polinomun düzlemde ne kadar hızlı büyüdüğünü bilmemiz gerekir. Gerçek $x$ için kesin cevap @thm:chba-growth teoremindedir. Karmaşık noktalar için aşağıdaki yeterlidir.

::: lemma lem:jkbn-walsh (Bir elips üzerinde büyüme) {lean="none: Mathlib has no such lemma; it comes with the Lean file of the volume"}
$p$, derecesi en çok $n$ olan ve $[-1, 1]$ üzerinde $|p| \le 1$'i sağlayan karmaşık bir polinom olsun. $|w| \ge 1$ ile $z = \frac12 (w + \frac1w)$ ise $|p(z)| \le |w|^n$'dir.
:::

::: proof
$G(u) = u^n \, p \big( \frac12 (u + \frac1u) \big)$ fonksiyonu $u$'ya göre bir polinomdur. $|u| = 1$ için $\frac12 (u + \frac1u)$ noktası $[-1, 1]$ içindedir, dolayısıyla $|G(u)| \le 1$'dir. Maksimum ilkesi (@cor:cif-maximum-boundary) gereğince $|u| \le 1$ için $|G(u)| \le 1$'dir. $u = \frac1w$ koyar ve $|w|^{-n} |p(z)| \le 1$ elde ederiz.
:::

::: theorem thm:jkbn-analytic-converse (Bernstein'ın karşıt teoremi) {lean="none: Mathlib has no inverse theorem of approximation; the proof comes with the Lean file of the volume"}
$f$, $[-1, 1]$ üzerinde sürekli olsun ve $\rho > 1$ için $\limsup_{n \to \infty} E_n(f)^{1/n} \le \frac1\rho$ olsun. O zaman $f$, $D_\rho$ üzerinde holomorf bir fonksiyonun kısıtlamasıdır.
:::

::: proof
$1 < R < R' < \rho$ olsun. Her $n \ge 0$ için $E_n(f) \le C R'^{-n}$ olan bir $C$ vardır. $p_n$, derecesi en çok $n$ olan bir en iyi yaklaşım olsun. $[-1, 1]$ üzerinde $|p_{n+1} - p_n| \le 2 C R'^{-n}$'dir. Demek ki @lem:jkbn-walsh gereğince $D_R$ üzerinde $|p_{n+1} - p_n| \le 2 C R'^{-n} R^{n+1}$'dir. $R < R'$ olduğundan $p_0 + \sum_{n \ge 0} (p_{n+1} - p_n)$ serisi $D_R$ üzerinde düzgün yakınsar. Toplamı orada holomorftur (@thm:cif-weierstrass) ve $[-1, 1]$ üzerinde $f$'ye eşittir. İki farklı $R$'nin fonksiyonları $[-1, 1]$ üzerinde aynıdır, dolayısıyla özdeşlik teoremi (@thm:cif-identity) gereğince küçük küme üzerinde de aynıdır. Birlikte $D_\rho$ üzerinde holomorf bir fonksiyon tanımlarlar.
:::

İki teorem birbirine uyar. $\rho > 1$, $f$'nin $D_\rho$ içinde holomorf olduğu en büyük sayı ise $\limsup E_n(f)^{1/n} = \frac1\rho$'dur. Üst sınır için @thm:jkbn-analytic teoremini her $R < \rho$ için kullanırız. Hızı bulmak için en küçük elips üzerindeki tekillik aranır.

::: example ex:jkbn-pole-rate (İki kutbu olan bir fonksiyon)
$\frac{1}{1 + 25 x^2}$ fonksiyonunun kutupları $\pm \frac i5$'tir. $\frac12 (\rho - \frac1\rho) = \frac15$ ise bir elips bunlardan geçer. Demek ki $\rho = \frac{1 + \sqrt{26}}{5} = 1.2198039$'dur ve $E_n^{1/n}$'nin üst limiti $\frac1\rho = 0.8198039$'dur. @ex:chba-pole içindeki kesin formülde de aynı sayı vardır. Gerçek doğru üzerinde bu fonksiyonun bütün mertebelerden türevleri vardır ve doğru üzerindeki hiçbir şey, onun sayısının neden 2 değil de 1.22 olduğunu göstermez. Nedenini @fig:jkbn-ellipse gösteriyor.
:::

::: figure fig:jkbn-ellipse {fig=n23-jkbn-ellipse width=0.8}
$\rho = 1.1$ (noktalı), $1.2198$ (düz çizgi) ve $1.5$ (kesikli) için odakları $\pm 1$ (yuvarlak noktalar) olan elipsler. Düz çizgili olan, $\frac{1}{1 + 25 x^2}$'nin $\pm \frac i5$ kutuplarından (çarpılar) geçer.
:::

@fig:jkbn-rates içindeki resme yeniden bakın. İki logaritmik ölçekte $n$'nin bir kuvveti bir doğrudur, $\rho^{-n}$ ise aşağı doğru bükülür. Orta büyüklükteki $n$'ler için bir kuvvet, $\rho$'su 1'e yakın olan geometrik bir hızdan daha iyi olabilir. Kesikli eğri $|x|^3$'ün doğrusunun altına ancak $n = 60$ yakınında iner.

::: check chk:jkbn-analytic
1. $\frac{1}{x - 2}$ hangi $\rho$'lar için $D_\rho$ içinde holomorftur?
2. Her $n$ için $E_n(f) \le 3^{-n}$ olduğunu varsayalım. Bu, $x = 1.5$'te $f(x)$ hakkında ne söyler?
3. @ex:jkbn-square-root neden @thm:jkbn-inverse ile çelişmez?
:::
