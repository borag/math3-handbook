---
title: Tam fonksiyonun mertebesi
source: content/N5-complex-analysis/11-entire/06-ent-order.md
source_hash: "6ec974f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:cif-polynomial-growth gereğince, büyük $|z|$ için $|f(z)| \le C |z|^d$ sağlayan bir tam fonksiyon polinomdur. Diğer her tam fonksiyon, $|z|$'nin her kuvvetinden daha hızlı büyür. Bu büyümenin ölçeği $e^{|z|^{\lambda}}$'dir ve doğru $\lambda$ üssü mertebedir. Bu kısımda her yerde $M(r) = \max_{|z| = r} |f(z)|$ alınır.

## Mertebe

::: definition def:ent-order (Tam fonksiyonun mertebesi)
Bir $f$ tam fonksiyonu için şu koşulu sağlayan bir $\lambda \ge 0$ varsa, $f$'ye **sonlu mertebe**li denir:
$$ M(r) \le e^{r^{\lambda}} \qquad \text{yeterince büyük her değer için: } r . $$
Böyle bütün $\lambda$ sayılarının infimumu olan $\rho$ sayısına, $f$ için **tam fonksiyonun mertebesi** (order of an entire function) denir. Böyle bir $\lambda$ yoksa $f$ fonksiyonunun mertebesi $\rho = \infty$'dur.
:::

::: lean def:ent-order
:::

Sabit olmayan bir $f$ için [[liouville-theorem]] gereğince $M(r) \to \infty$ olur ve mertebe şu formülle verilir:
$$ \rho = \limsup_{r \to \infty} \frac{\log \log M(r)}{\log r} . $$ {#eq:ent-order-limsup}
Gerçekten, $M(r) \le e^{r^{\lambda}}$ koşulu $\log \log M(r) \le \lambda \log r$ demektir. Yani mertebe, büyük $r$ için $\log \log M(r)$ değerinin $\log r$'ye göre eğimidir. @fig:ent-order içindeki resim bunu gösteriyor.

::: proposition prop:ent-order-examples (Bazı tam fonksiyonların mertebeleri) {lean="none: needs a separate growth estimate for each of the functions; the proof is long"}
1. Bir polinomun mertebesi $0$'dır.
2. Her $k \ge 1$ tam sayısı için $e^{z^k}$ fonksiyonunun mertebesi $k$'dir. $\sin z$ ve $\cos z$ fonksiyonlarının mertebesi $1$'dir.
3. $\cos \sqrt{z} = \sum_{n \ge 0} \frac{(-1)^n z^n}{(2n)!}$ bir tam fonksiyondur ve mertebesi $\frac{1}{2}$'dir.
4. $e^{e^z}$ fonksiyonunun mertebesi $\infty$'dur.
:::

::: proof
1. $|z| = r$ üzerinde $|p(z)| \le C r^d$ ise $\log \log M(r) \le \log(\log C + d \log r)$ olur. Bu ifadenin $\log r$'ye oranı $0$'a yakınsar.

2. $|z| = r$ üzerinde $|e^{z^k}| = e^{\operatorname{Re} z^k} \le e^{r^k}$ olur ve eşitlik $z = r$ noktasında sağlanır. Yani $M(r) = e^{r^k}$ ve $\rho = k$ bulunur. Sinüs için $|z| = r$ üzerinde $|\sin z| \le \frac{1}{2}(|e^{iz}| + |e^{-iz}|) \le e^{r}$ olur. $z = ir$ noktasında, $r \ge 1$ için $|\sin z| = \sinh r \ge e^{r}/4$ olur. Bu değer, $\lambda < 1$ ve büyük $r$ için $e^{r^{\lambda}}$ değerinden büyüktür, dolayısıyla $\rho = 1$ olur. Kosinüs de aynı şekilde incelenir.

3. Serinin yarıçapı $\infty$ olduğundan fonksiyon bir tam fonksiyondur. $|z| = r$ üzerinde fonksiyon en çok $\sum r^n/(2n)! = \cosh \sqrt{r} \le e^{\sqrt{r}}$ olur. $z = -r$ noktasında her terim pozitiftir ve değer $\cosh \sqrt{r} \ge e^{\sqrt{r}}/2$ olur. Böylece madde 2'deki gibi $\rho = \frac{1}{2}$ bulunur.

4. $z = r$ noktasında değer $e^{e^{r}}$ olur. Bu değer, her $\lambda$ için ve büyük $r$ için $e^{r^{\lambda}}$ değerinden büyüktür.
:::

::: figure fig:ent-order {fig=n5-ent-order width=0.52}
$e \le r \le e^5$ için $e^z$, $\sin z$ ve $\cos \sqrt{z}$ fonksiyonlarının $\log \log M(r)$ değerlerinin $\log r$'ye göre grafiği. İlk ikisinin eğimi $1$, üçüncünün eğimi $\frac{1}{2}$'dir. $r = 100$ için üç değer $4.605$, $4.598$ ve $2.231$'dir.
:::

Her $\rho \in [0, \infty]$ mertebesinde tam fonksiyonlar vardır. Aşkın bir fonksiyonun mertebesi $0$ olabilir: $\prod_{n \ge 1} (1 - z/2^n)$ çarpımı bunun bir örneğidir (@exr:ent-zeros-order). Bir fonksiyona mertebesi daha küçük fonksiyonlar eklemek ya da onu böyle fonksiyonlarla çarpmak mertebeyi değiştirmez (@exr:ent-order-sum-product).

## Sıfırlar ve büyüme

Jensen formülü, sonlu mertebeli bir fonksiyonun sıfırlarını sınırlar.

::: definition def:ent-exponent-convergence (Yakınsaklık üssü)
$|a_n| \to \infty$ olacak şekilde $a_1, a_2, \dots$ sıfırdan farklı karmaşık sayılar olsun. Dizinin **yakınsaklık üssü** (exponent of convergence) $\lambda$, $\sum_n |a_n|^{-s} < \infty$ koşulunu sağlayan $s > 0$ sayılarının infimumudur. Böyle bir $s$ yoksa $\infty$, dizi sonluysa $0$ olur.
:::

::: lean def:ent-exponent-convergence
:::

$\sin z$ fonksiyonunun sıfırlarının, yani $k \ne 0$ için $k\pi$ noktalarının yakınsaklık üssü $1$'dir. $\cos \sqrt{z}$ fonksiyonunun $((k + \frac{1}{2})\pi)^2$ sıfırlarının üssü $\frac{1}{2}$'dir, çünkü $\sum k^{-2s}$ serisi ancak ve ancak $s > \frac{1}{2}$ ise yakınsar. $\log n$ sayılarının üssü $\infty$'dur.

::: proposition prop:ent-zero-count (Sonlu mertebeli fonksiyonların sıfırları) {lean="none: needs a count of the zeros by the formula of Jensen and a sum by parts; the proof is long"}
$f$, $f(0) \ne 0$ olan, sonlu $\rho$ mertebesinde bir tam fonksiyon olsun. $a_1, a_2, \dots$ da onun sıfırları olsun ve her sıfır mertebesi kadar tekrarlansın. $\varepsilon > 0$ olsun. O zaman:

1. Büyük her $r$ için $n(r) \le r^{\rho + \varepsilon}$;
2. Her $s > \rho$ için $\sum_n |a_n|^{-s} < \infty$.

Yani sıfırların yakınsaklık üssü en çok $\rho$'dur.
:::

::: proof
1. $\lambda = \rho + \frac{\varepsilon}{2}$ alın. Böylece büyük $r$ için $M(2r) \le e^{(2r)^{\lambda}}$ olur. $n$ fonksiyonu artandır, bu yüzden $\int_r^{2r} \frac{n(t)}{t} \, dt \ge n(r) \log 2$ olur. @eq:ent-jensen-counting formülünü $2r$ yarıçapıyla uygulayınca şu elde edilir:
$$ n(r) \log 2 \le \int_0^{2r} \frac{n(t)}{t} \, dt \le \log M(2r) - \log |f(0)| \le (2r)^{\lambda} - \log |f(0)| . $$
Büyük $r$ için sağ taraf $r^{\rho + \varepsilon} \log 2$ değerinden küçüktür.

2. $\rho + \varepsilon < s$ olacak şekilde bir $\varepsilon$ alın. $2^j \le |a_n| < 2^{j+1}$ koşulunu sağlayan sıfırların sayısı, büyük $j$ için en çok $n(2^{j+1}) \le 2^{(j + 1)(\rho + \varepsilon)}$ olur ve her birinde $|a_n|^{-s} \le 2^{-js}$ olur. Dolayısıyla bunların toplama katkısı en çok $2^{\rho + \varepsilon} \, 2^{-j(s - \rho - \varepsilon)}$ olur. Bunlar yakınsak bir geometrik serinin terimleridir. $D(0, 1)$ içindeki sonlu sayıda sıfır toplama sonlu bir miktar ekler.
:::

@fig:ent-counting içindeki resim, $\sin z$ fonksiyonunun sayma fonksiyonunu gösteriyor. Fonksiyon, $1$ mertebesinin izin verdiği gibi $r$'nin birinci kuvveti olan $\frac{2r}{\pi}$ gibi büyür.

::: figure fig:ent-counting {fig=n5-ent-counting width=0.52}
$\sin z$ fonksiyonunun $k\pi$ sıfırlarının sayma fonksiyonu $n(r)$ ve $\frac{2r}{\pi}$ doğrusu, $0 \le r \le 20$ için. $n(r)$, $\pi, 2\pi, 3\pi, \dots$ noktalarında $2$ sıçrayan bir basamak fonksiyonudur. $r = 20$ için $n(20) = 13$ ve $\frac{40}{\pi} = 12.73$'tür.
:::

$\lambda \le \rho$ eşitsizliğinde eşitlik sağlanmayabilir: $e^{z}$ fonksiyonunun mertebesi $1$'dir ve sıfırı yoktur, yani $\lambda = 0$ olur. Sonraki kısım, $\lambda < \rho$ durumunun yalnızca $\rho$ bir tam sayı olduğunda mümkün olduğunu gösterir.

::: check chk:ent-order
1. $z^3 e^{2z}$, $e^{z^2} + z$ ve $\sin(z^2)$ fonksiyonlarının mertebelerini bulun.
2. $n^2$, $n^{1/3}$ ve $2^n$ dizilerinin yakınsaklık üssünü bulun.
3. $f(0) = 1$ olan bir $f$ tam fonksiyonu için her $r$ değerinde $M(r) \le e^{r^2}$ olsun. $f$ fonksiyonunun $D(0, r)$ içinde en çok $4r^2/\log 2$ sıfırı olduğunu gösterin.
:::
