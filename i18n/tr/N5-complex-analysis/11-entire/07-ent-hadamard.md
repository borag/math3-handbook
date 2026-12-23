---
title: Hadamard çarpanlara ayırma teoremi
source: content/N5-complex-analysis/11-entire/07-ent-hadamard.md
source_hash: "6bd61e50"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Weierstrass teoremindeki $e^{g}$ çarpanı, sıfırı olmayan herhangi bir tam fonksiyon olabilir. Hadamard, sonlu mertebeli fonksiyonlar için $g$'nin bir polinom olduğunu ve çarpımın hep aynı temel çarpanla (tek bir $p$ ile) kurulabileceğini gösterdi. Böylece sıfırlar, fonksiyonu sonlu sayıda sabit farkıyla belirler.

## Cins

::: definition def:ent-genus (Cins)
$a_1, a_2, \dots$, $|a_n| \to \infty$ olan sıfırdan farklı karmaşık sayılar olsun ve yakınsaklık üssü sonlu olsun. Dizinin [cins]{.idx}i, $\sum_n |a_n|^{-(p + 1)} < \infty$ koşulunu sağlayan en küçük $p \ge 0$ tam sayısıdır. Bu $p$ için $\prod_n E_p(z/a_n)$ çarpımı, dizinin [kanonik çarpım]{.idx}ıdır.
:::

::: lean def:ent-genus
:::

Tüm $p_n = p$ alınarak @thm:ent-weierstrass uygulanırsa kanonik çarpım yakınsar ve bir tam fonksiyondur. $\lambda$ yakınsaklık üssü ise $p \le \lambda \le p + 1$ olur. $\sin \pi z$ fonksiyonunun $0$ dışındaki sıfırlarının cinsi $1$, $\cos \sqrt{z}$ fonksiyonunun sıfırlarının cinsi $0$'dır.

## Teorem

::: theorem thm:ent-hadamard (Hadamard çarpanlara ayırma teoremi) {lean="none: the factorization theorem of Hadamard is not in Mathlib; the proof is long"}
$f$, sonlu $\rho$ mertebeli bir tam fonksiyon olsun. $0$'da mertebesi $m \ge 0$ olan bir sıfırı olsun ve diğer sıfırları, mertebelerine göre tekrarlanarak, $a_1, a_2, \dots$ olsun. $p$, $p \le \rho < p + 1$ olan tam sayı olsun. O zaman $\sum_n |a_n|^{-(p + 1)} < \infty$ ve
$$ f(z) = z^m e^{g(z)} \prod_{n} E_p \Big( \frac{z}{a_n} \Big) $$ {#eq:ent-hadamard}
olur; burada $g$, derecesi en çok $p$ olan bir polinomdur.
:::

::: proof
$f_0(z) = f(z)/z^m$ olsun. Bu bir tam fonksiyondur ve $f_0(0) \ne 0$ olur. $|z| = r \ge 1$ üzerinde $|f_0| \le |f|$ olduğundan $f_0$ da aynı $M(r) \le e^{r^{\lambda}}$ sınırlarını sağlar. $\rho < \lambda < p + 1$ olacak biçimde $\lambda$ seçin. @prop:ent-zero-count gereğince $\sum |a_n|^{-(p + 1)} < \infty$ olur ve büyük $R$ için $n(R) \le R^{\lambda}$ olur. $p_n = p$ ile @thm:ent-weierstrass uygulanırsa $f_0 = e^{g} P$ bulunur; burada $P = \prod E_p(z/a_n)$ ve $g$ bir tam fonksiyondur.

Adım 1. @prop:ent-elementary-bound ispatından $E_p'(w)/E_p(w) = -w^p/(1 - w)$ olur. Böylece @eq:ent-log-derivative, sıfırların dışında şunu verir:
$$ \frac{f_0'}{f_0}(z) = g'(z) + \sum_n \frac{(z/a_n)^p}{z - a_n} . $$
Her terim, $\frac{1}{z - a_n}$ ile derecesi $p$'den küçük bir polinomun toplamıdır. Terim terim $p$ kez türev alın (@cor:cif-series):
$$ \Big( \frac{f_0'}{f_0} \Big)^{(p)}(z) = g^{(p + 1)}(z) + (-1)^p p! \sum_n \frac{1}{(z - a_n)^{p + 1}} . $$ {#eq:ent-hadamard-product}

Adım 2. $|z| = R$ üzerinde sıfır bulunmayacak biçimde $R$ seçin ve @sec:ent-jensen içindeki gibi $\beta_a(z) = \frac{R(z - a)}{R^2 - \bar a z}$ olsun. @thm:ent-jensen ispatındaki gibi, $F = f_0 / \prod_{|a_n| < R} \beta_{a_n}$ fonksiyonunun, $R' > R$ olan bir $D(0, R')$ diskinde sıfırı yoktur ve $|z| = R$ üzerinde $|F| = |f_0|$ olur. Orada $F = e^{H}$ yazın. $H(Rz)$ için Schwarz formülü (@prop:harm-schwarz-formula), $|z| < R$ için şunu verir:
$$ H(z) = \frac{1}{2\pi} \int_0^{2\pi} \frac{Re^{it} + z}{Re^{it} - z} \log |f_0(Re^{it})| \, dt + i \operatorname{Im} H(0) . $$
İntegral işareti altında $p + 1$ kez türev alırız (@prop:cif-integral-holomorphic). Öte yandan $H' = F'/F$, $f_0'/f_0$ ile $|a_n| < R$ üzerinden alınan $\beta_a'/\beta_a = \frac{1}{z - a} + \frac{\bar a}{R^2 - \bar a z}$ terimlerinin toplamının farkıdır. @eq:ent-hadamard-product ile birlikte bu şunu verir:
$$ \begin{aligned} g^{(p + 1)}(z) = {} & - (-1)^p p! \sum_{|a_n| > R} \frac{1}{(z - a_n)^{p + 1}} + p! \sum_{|a_n| < R} \frac{\bar a_n^{\, p + 1}}{(R^2 - \bar a_n z)^{p + 1}} \\ & + \frac{(p + 1)!}{\pi} \int_0^{2\pi} \frac{Re^{it}}{(Re^{it} - z)^{p + 2}} \log |f_0(Re^{it})| \, dt . \end{aligned} $$

Adım 3. $z$'yi sabitleyin ve $R \to \infty$ olsun; $R$, $|z| = R$ üzerinde sıfır bulunmayan değerlerden geçsin. $R \ge 2|z|$ alın. Birinci toplam yakınsak bir serinin kuyruğudur, çünkü $|a_n| \ge 2|z|$ için $|z - a_n| \ge |a_n|/2$ olur. İkinci toplamda $|R^2 - \bar a_n z| \ge R^2/2$ ve $|a_n| < R$ olduğundan her terim en çok $(2/R)^{p+1}$ olur. $n(R) \le R^{\lambda}$ terim vardır ve toplamları en çok $2^{p+1} R^{\lambda - p - 1} \to 0$ olur. İntegralde kesir en çok $2^{p + 2} R^{-(p + 1)}$ olur. $u = \log |f_0(Re^{it})|$ ve $u^+ = \max(u, 0)$ yazın. O zaman $|u| = 2u^+ - u$ olur, $u^+$'nın integrali en çok $2\pi R^{\lambda}$ olur ve @eq:ent-jensen gereğince $-\int u \, dt \le -2\pi \log |f_0(0)|$ olur. Dolayısıyla şu eşitsizlik geçerlidir:
$$ \int_0^{2\pi} |u| \, dt \le 4\pi R^{\lambda} - 2\pi \log |f_0(0)| , $$
ve integral terimi en çok bir sabit çarpı $R^{\lambda - p - 1} \to 0$ kadardır. Böylece her $z$ için $g^{(p + 1)}(z) = 0$ olur ve $g$, derecesi en çok $p$ olan bir polinomdur.
:::

Bu teorem, yani **Hadamard çarpanlara ayırma teoremi** (Hadamard factorization theorem), $f$ hakkındaki soruları $f$'nin sıfırları ve bir polinom hakkındaki sorulara dönüştürür. $p$ tam sayısı en çok $\rho$ kadar olduğundan $g$'nin derecesi de en çok $\rho$ olur. @exr:ent-hadamard-borel, Schwarz formülü yerine Borel ile Carathéodory'nin bir lemmasını kullanan ikinci bir ispat verir.

## Sonuçlar

Sinüs ilk örnektir. $\sin \pi z$ fonksiyonunun mertebesi @prop:ent-order-examples gereğince $1$'dir ve tam sayılarda basit sıfırları vardır. Burada $p = 1$ olduğundan şu eşitlik geçerlidir:
$$ \sin \pi z = z e^{az + b} \prod_{n \ne 0} \Big( 1 - \frac{z}{n} \Big) e^{z/n} = z e^{az + b} \prod_{n \ge 1} \Big( 1 - \frac{z^2}{n^2} \Big) . $$
Sinüs ve $z \prod (1 - z^2/n^2)$ tek fonksiyonlardır, bu yüzden $e^{az + b}$ çift fonksiyondur ve $a = 0$ olur. $z \to 0$ iken $z$'ye oranın limiti sol tarafta $\pi$, sağ tarafta $e^{b}$ olur. Bu, @thm:ent-sine-product için ikinci bir ispattır.

$\cos \sqrt{z}$ için mertebe $\frac{1}{2}$ ve $p = 0$ olur. Sıfırlar $k \ge 1$ için $a_k = ((k - \frac{1}{2})\pi)^2$ sayılarıdır ve $0$'daki değer $1$'dir, dolayısıyla şu eşitlik geçerlidir:
$$ \cos \sqrt{z} = \prod_{k = 1}^{\infty} \Big( 1 - \frac{4z}{(2k - 1)^2 \pi^2} \Big) . $$
@fig:ent-hadamard içindeki resim, fonksiyonu ve pozitif eksendeki sıfırlarını gösteriyor. Negatif eksende $\cos \sqrt{z} = \cosh \sqrt{|z|}$ olur ve sıfırı yoktur.

::: figure fig:ent-hadamard {fig=n5-ent-hadamard width=0.56}
$-3 \le x \le 130$ için $\cos \sqrt{x}$ fonksiyonu; mertebesi $\frac{1}{2}$ olan bir fonksiyondur. Pozitif eksendeki sıfırları $((k - \frac{1}{2})\pi)^2$ sayılarıdır: bu aralıkta $2.47$, $22.2$, $61.7$ ve $120.9$. Sıfırlar $k^2$ gibi büyür, bu yüzden $n(r)$, $\sqrt{r}/\pi$'ye yakındır ve ancak ve ancak $s > \frac{1}{2}$ ise $\sum_k a_k^{-s} < \infty$ olur.
:::

Derecesi $d$ olan bir $g$ polinomu, mertebesi $d$ olan bir $e^{g}$ verir; bu bir tam sayıdır. Demek ki sonlu mertebeli ve sonlu sayıda sıfırı olan bir fonksiyonun mertebesi tam sayıdır. Bu şu sonucu verir.

::: corollary cor:ent-noninteger-order (Mertebesi tam sayı olmayan fonksiyonlar) {lean="none: rests on thm:ent-hadamard"}
Bir tam fonksiyonun $\rho$ mertebesi sonluysa ve tam sayı değilse, bu fonksiyonun sonsuz sayıda sıfırı vardır. Her $w \in \mathbb{C}$ değerini sonsuz kez alır.
:::

İspat @exr:ent-noninteger-proof alıştırmasında yapılıyor. $\cos \sqrt{z}$ fonksiyonu bir örnektir. Tam sayı mertebeler için sonuç geçersizdir: $e^{z}$ fonksiyonunun mertebesi $1$'dir ve $0$ değerini almaz.

Sıfırı olmayan sonlu mertebeli bir fonksiyon, çarpım olmadan @eq:ent-hadamard gereğince, bir $g$ polinomu için $e^{g}$ biçimindedir. Bu, sonlu mertebeli fonksiyonlar için Picard'ın küçük teoremini verir: sabit olmayan sonlu mertebeli bir tam fonksiyonun almadığı en çok bir değer vardır. Bölüm 5'teki @exr:laur-little-picard alıştırmasında ispat yapılıyor.

::: check chk:ent-hadamard
1. $\cos \pi z$ fonksiyonunu @eq:ent-hadamard biçiminde yazın. $m$, $p$ ve $g$ nedir?
2. Mertebesi $\frac{3}{2}$ olan bir tam fonksiyonun sıfırı yoktur. Bu neden olanaksızdır?
3. $f$, mertebesi $1$ olan, $f(0) = 1$ koşulunu sağlayan ve sıfırı olmayan bir tam fonksiyon olsun. $f$ ne olabilir?
:::
