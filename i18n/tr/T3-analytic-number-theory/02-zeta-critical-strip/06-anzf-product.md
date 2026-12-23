---
title: "Sıfırlar üzerinden çarpım"
source: content/T3-analytic-number-theory/02-zeta-critical-strip/06-anzf-product.md
source_hash: "04e1c0b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir polinom, bir sabit dışında, sıfırlarından bilinir. $\zeta$ da sıfırlarından bilinir mi? Hadamard teoremi sonlu mertebeli bir tam fonksiyonu sıfırları üzerinden bir çarpım olarak yazar. Önce $\zeta$'nın kutbunu ve aşikâr sıfırlarını kaldırırız.

## Riemann ksi fonksiyonu

Şu fonksiyona **Riemann ksi fonksiyonu** (Riemann's xi function) denir:
$$ \xi(s) = \tfrac12 s (s - 1) \, \pi^{-s/2} \, \Gamma\Big( \frac s2 \Big) \zeta(s) = (s - 1) \, \pi^{-s/2} \, \Gamma\Big( \frac s2 + 1 \Big) \zeta(s) . $$ {#eq:anzf-xi}
@thm:gz-functional-equation gereğince $\pi^{-s/2} \Gamma(\frac s2) \zeta(s)$'nin iki kutbu basittir ve $0$ ile $1$'dedir. Demek ki $\xi$ tamdır ve $\xi(s) = \xi(1 - s)$'dir. İkinci biçim $\xi(0) = -\zeta(0) = \frac12$ verir. Fonksiyon gerçek eksen üzerinde gerçektir; $\overline{\xi(s)} = \xi(\bar s) = \xi(1 - s) = \xi(s)$ olan kritik doğru üzerinde de gerçektir. Gama çarpanının sıfırı yoktur ve aşikâr sıfırları götürür. Demek ki $\xi$'nin sıfırları, aynı mertebelerle, $\zeta$'nın aşikâr olmayan sıfırlarıdır.

::: lemma lem:anzf-xi-order (Ksi'nin mertebesi)
Öyle bir $C$ sabiti vardır ki $|s| \ge 2$ için $|\xi(s)| \le e^{C|s| \log|s|}$'dir; ayrıca $\sigma \to \infty$ iken $\frac{\log \xi(\sigma)}{\sigma} \to \infty$ olur. Demek ki $\xi$'nin mertebesi $1$'dir.
:::

::: proof
$\xi(s) = \xi(1 - s)$ olduğundan $\sigma \ge \frac12$ alalım. O zaman @eq:anzf-zeta-first, $|(s - 1) \zeta(s)| = O(|s|^3)$ verir ve $|\pi^{-s/2}| \le 1$'dir. @thm:anzf-stirling gereğince $\log|\Gamma(\frac s2 + 1)| = O(|s| \log|s|)$'dir. Bu, birinci iddiadır. Gerçek $\sigma \ge 2$ için $\zeta(\sigma) \ge 1$'dir, dolayısıyla $\log \xi(\sigma) \ge \log \Gamma(\frac\sigma2 + 1) - \frac\sigma2 \log \pi$'dir. Stirling formülü gereğince bu, $\frac\sigma2 \log \sigma + O(\sigma)$'dır. Demek ki @def:ent-order tanımındaki mertebe her $\lambda > 1$ için en çok $\lambda$'dır ve $1$'den küçük değildir.
:::

## Çarpım

::: theorem thm:anzf-product (Sıfırlar üzerinden çarpım)
$\rho$, $\zeta$'nın aşikâr olmayan sıfırları üzerinde, her biri mertebesi kadar yinelenerek dolaşsın. O zaman her $\varepsilon > 0$ için $\sum_\rho |\rho|^{-1 - \varepsilon} < \infty$'dur ve
$$ \xi(s) = e^{A + Bs} \prod_\rho \Big( 1 - \frac s\rho \Big) e^{s/\rho} , $$ {#eq:anzf-product}
burada çarpım mutlak ve yerel düzgün yakınsar. Burada $e^A = \frac12$'dir ve $B$ gerçektir; ayrıca
$$ B = - \sum_\rho \operatorname{Re} \frac1\rho . $$ {#eq:anzf-b-sum}
Bütün $\operatorname{Re} \frac1\rho = \frac{\beta_\rho}{|\rho|^2}$ terimleri pozitiftir ve bu toplam mutlak yakınsar.
:::

::: proof
$\xi$'nin mertebesi $1$'dir ve $\xi(0) = \frac12$'dir. Birinci iddia @prop:ent-zero-count önermesidir; $p = 1$ ile @thm:ent-hadamard, derecesi en çok $1$ olan bir $A + Bs$ polinomuyla çarpımı verir. $s = 0$'da $e^A = \frac12$ elde ederiz. $\sum |\rho|^{-2} < \infty$ ve $0 < \beta_\rho < 1$ olduğundan @eq:anzf-b-sum formülündeki toplam mutlak yakınsar.

@eq:ent-log-derivative gereğince, sıfırların dışında,
$$ \frac{\xi'}{\xi}(s) = B + \sum_\rho \Big( \frac{1}{s - \rho} + \frac1\rho \Big) , $$ {#eq:anzf-xi-log-derivative}
ve bu seri mutlak yakınsar. $s = 0$'da bu, $\frac{\xi'}{\xi}(0) = B$ verir; $\xi$ gerçek eksen üzerinde gerçek olduğundan bu sayı gerçektir. $\xi(s) = \xi(1 - s)$'den $\frac{\xi'}{\xi}(1) = -B$ elde ederiz. Demek ki $s = 1$'de
$$ -2B = \sum_\rho \Big( \frac{1}{1 - \rho} + \frac1\rho \Big) = \sum_\rho \operatorname{Re} \frac{1}{1 - \rho} + \sum_\rho \operatorname{Re} \frac1\rho . $$
$\rho \mapsto 1 - \rho$ dönüşümü sıfırların yerlerini kendi aralarında değiştirir, dolayısıyla son iki toplam eşittir.
:::

::: pitfall pit:anzf-sum-inverse (1/rho toplamı)
@exr:anzf-divergent gereğince $\sum_\rho \frac1\rho$ serisi mutlak yakınsamaz. Ancak belirli bir sırada bir değeri vardır. $|\gamma_\rho| \le T$ üzerinden toplam $\rho$ ile $\bar\rho$'yu birlikte içerir, dolayısıyla gerçektir ve $T \to \infty$ iken $-B$'ye yakınsar. Bu sırada çarpımın $e^{s/\rho}$ çarpanları ile $e^{Bs}$ birbirini götürür:
$$ \xi(s) = \tfrac12 \lim_{T \to \infty} \prod_{|\gamma_\rho| \le T} \Big( 1 - \frac s\rho \Big) . $$ {#eq:anzf-product-pairs}
:::

::: corollary cor:anzf-infinitely-many (Sonsuz sayıda sıfır)
$\zeta$'nın sonsuz sayıda aşikâr olmayan sıfırı vardır.
:::

::: proof
Sonlu sayıda olsaydı @eq:anzf-product, bir $B'$ sabitiyle, bir polinom çarpı $e^{A + B's}$ olurdu. O zaman $\sigma \ge 2$ için $\log \xi(\sigma) = O(\sigma)$ olurdu; bu, @lem:anzf-xi-order ile çelişir.
:::

Kritik doğru üzerindeki bir $\frac12 + i\gamma_\rho$ sıfırı ve eşleniği için @eq:anzf-product-pairs formülündeki iki çarpanın $s = \frac12 + it$'deki çarpımı $\frac{\gamma_\rho^2 - t^2}{\gamma_\rho^2 + 1/4}$'tür. @fig:anzf-product böyle çarpımları $\xi$ ile karşılaştırır. $100$ çiftli çarpım $t = 10$'da hâlâ fazla büyüktür: $0.0519$ verir, oysa $\xi(\frac12 + 10i) = 0.0380$'dir.

::: figure fig:anzf-product {fig=t3-anzf-product width=0.85}
$0 \le t \le 16$ için $\xi(\frac12 + it)$ (düz çizgi) ve sıfırların ilk $5$ (noktalı), $20$ (noktalı kesik çizgi) ve $100$ (kesik çizgi) çifti üzerinden çarpım. $t = 0$'da bütün eğriler $0.497$ ile $0.499$ arasındadır ve $t = 14.1347$'de hepsi $0$'dır.
:::

## Logaritmik türev

Bölüm 6 ve 7 şu formülün üzerine kuruludur.

::: corollary cor:anzf-log-derivative (Zetanın logaritmik türevi)
$\zeta$'nın bir sıfırı olmayan $s \neq 1$ için,
$$ \frac{\zeta'}{\zeta}(s) = B - \frac{1}{s - 1} + \tfrac12 \log \pi - \frac12 \, \frac{\Gamma'}{\Gamma}\Big( \frac s2 + 1 \Big) + \sum_\rho \Big( \frac{1}{s - \rho} + \frac1\rho \Big) , $$ {#eq:anzf-log-derivative}
burada seri mutlak yakınsar ve
$$ B = \tfrac12 \log(4\pi) - 1 - \tfrac\gamma2 = -0.0230957\ldots $$ {#eq:anzf-b-value}
:::

::: proof
@eq:anzf-xi formülündeki ikinci biçim $\frac{\xi'}{\xi}(s) = \frac{1}{s - 1} - \frac12 \log \pi + \frac12 \frac{\Gamma'}{\Gamma}(\frac s2 + 1) + \frac{\zeta'}{\zeta}(s)$ verir. Bunu @eq:anzf-xi-log-derivative ile birleştirin. $B$ için, sıfırlar üzerinden toplamın $0$ olduğu $s = 0$'ı koyun. Bunun için Kısım 2.8'deki $\zeta'(0) = -\frac12 \log 2\pi$ değeri gerekir; onun ispatı bu kısmı kullanmaz. Hesap @exr:anzf-b-value alıştırmasındadır.
:::

Demek ki @eq:anzf-b-sum gereğince $\sum_\rho \operatorname{Re} \frac1\rho = 0.0230957\ldots$'dir.

::: example ex:anzf-sum-pairs (Toplam nasıl dolar)
Bir $\frac12 \pm i\gamma_\rho$ çifti toplama $2 \operatorname{Re} \frac1\rho = \frac{1}{1/4 + \gamma_\rho^2}$ verir. Kısım 2.9'daki sıfırlar şu kısmi toplamları verir.

| çiftler | $1$ | $10$ | $100$ | $200$ | hepsi |
|---|---|---|---|---|---|
| toplam | $0.0049990$ | $0.0135352$ | $0.0199849$ | $0.0210349$ | $0.0230957$ |

Geri kalanı yavaş gelir, çünkü $200$ çift yalnızca $396$ yüksekliğine ulaşır.
:::

::: check chk:anzf-product
1. $\frac{\xi'}{\xi}(\frac12)$ nedir?
2. $\zeta$'nın aşikâr bir sıfırı @eq:anzf-log-derivative formülünde ne yapar?
3. $\xi(\frac12 + 5i)$'nin çarpımdan, gereğinden az çiftle hesaplandığını varsayın. Sonuç neden fazla büyüktür?
:::
