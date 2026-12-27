---
title: "Dağılım düzeyi"
source: content/T3-analytic-number-theory/11-bombieri-vinogradov/08-anbv-level.md
source_hash: "2d633570"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hataların toplamı nereye kadar küçük kalır?

## Üs için bir ad

::: definition def:anbv-level (Dağılım düzeyi)
$0 < \theta \le 1$ olsun. Bütün $\varepsilon > 0$ ve $A > 0$ ve bütün $x \ge 3$ için şu geçerliyse, asallar $\theta$ [[level-of-distribution|**dağılım düzeyi**]]ne (level of distribution) sahiptir denir:
$$ \sum_{q \le x^{\theta - \varepsilon}} \ \max_{\gcd(a, q) = 1} \Big| \pi(x; q, a) - \frac{\operatorname{li}(x)}{\varphi(q)} \Big| = O_{A, \varepsilon}\Big( \frac{x}{(\log x)^A} \Big) . $$ {#eq:anbv-level}
:::

Asallar $\theta$ düzeyine sahipse, daha küçük her düzeye de sahiptir. Bu sözlerle Bombieri-Vinogradov teoremi, @cor:anbv-pi-form gereğince, *asalların $\frac12$ düzeyine sahip olduğunu* söyler: her $B$ için, $x$ büyük olduğunda $x^{1/2 - \varepsilon} \le \sqrt x \, (\log x)^{-B}$'dir. Genelleştirilmiş Riemann hipotezi, @eq:anbv-under-grh ile, daha iyi bir düzey vermez.

::: pitfall pit:anbv-level-definitions
Bazı yazarlar $\varepsilon$'u bırakır ve toplamı $q \le x^\theta$ üzerinden ister. O zaman teorem, her $\theta < \frac12$'nin bir düzey olduğunu söyler.
:::

## Sanı

Hatalar $\sqrt{x / q}$ büyüklüğünde rastgele sayılar olsaydı, $q \le Q$ için toplamları yaklaşık $\sqrt{xQ}$ olurdu. Bu, $x$ bölü logaritmanın kuvvetlerine kadar bütün $Q$'lar için $x$'ten küçüktür. Demek ki $\frac12$'den fazlasını umabiliriz. [[elliott-halberstam-conjecture|**Elliott-Halberstam sanısı**]] (Elliott-Halberstam conjecture) *asalların 1 düzeyine sahip olduğunu* söyler [@elliotthalberstam1970]. Başka bir deyişle, sabit tutulan her $\theta < 1$ için $q \le x^\theta$ üzerinden toplam $O_{A, \theta}(x (\log x)^{-A})$'dır.

$x^{1 - \varepsilon}$ yerine $x (\log x)^{-B}$ konabilir mi? Rastgele model buna izin verirdi, ama yanıt hayırdır. Friedlander ve Granville tek bir $a$ tam sayısı alır ve $|\psi(x; q, a) - \frac{x}{\varphi(q)}|$ hatalarını, $a$ ile aralarında asal $q \le x (\log x)^{-B}$'ler üzerinden toplar. Sabit tutulan her $B > 0$ için, bu toplamın en az $x$'in pozitif bir sabit katı olduğu, istenildiği kadar büyük $x$ ve $a$ vardır [@friedlandergranville1989]. Böyle bir aralıkta bir sınıfta yalnızca az sayıda asal vardır: $\log x$'in bir kuvveti kadar. Sabit tutulan her $\theta < 1$ için olan sanı hâlâ çözülmemiştir.

## Karekökün ötesindeki modüller

$\frac12$'den büyük hiçbir düzey ispatlanmamıştır. Ama bütün sınıflar üzerinden maksimumdan ve mutlak değerlerden daha azını istersek, $\sqrt x$'in ötesindeki modüllerle sonuçlar vardır. @fig:anbv-levels bunlardan ikisini gösteriyor. Bunları ispatsız ifade ediyoruz.

::: figure fig:anbv-levels {fig=t3-anbv-levels width=0.95}
$Q = x^\theta$'nın $\theta$ üsleri. $\frac12$'ye kadar: Bombieri-Vinogradov teoremi. $\frac12 + \frac{1}{584}$'e kadar: pürüzsüz modüller ve Zhang'a gereken sınıflar. $\frac47$'ye kadar: sabit tutulan tek bir sınıf ve özel ağırlıklar. 1'e kadar: Elliott ve Halberstam'ın sanısı. Alttaki doğru, $\frac12$ yakınındaki parçayı büyütür.
:::

Bombieri, Friedlander ve Iwaniec tek bir $a \ne 0$ tam sayısını sabit tutar. $\lambda(q)$ ağırlıklarının özel biçimleri olmak üzere, $\lambda(q) \big( \psi(x; q, a) - \frac{x}{\varphi(q)} \big)$'nun $\gcd(a, q) = 1$ olan $q \le Q$'lar üzerinden toplamlarını incelerler. Çarpanlara iyi ayrılan ağırlıklar için $Q = x^{4/7 - \varepsilon}$'a ulaşırlar. $\lambda(q) = 1$ sabit ağırlığı için hatalar birbirini götürebilir ve $B$, $A$'ya bağlı olmak üzere $Q = x (\log x)^{-B}$'ye ulaşırlar. Bu, Titchmarsh'ın probleminde ikinci bir ana terim ve $x$'ten, $\log x$'in herhangi bir kuvveti kadar bir çarpanla daha küçük olan bir hata verir [@bfi1986].

## Asallar arasında küçük boşluklar

Düzeyin $\frac12$'den büyük olup olmadığı neden önemlidir? Goldston, Pintz ve Yıldırım, asal çiftleri için, düzeyin belirleyici olduğu bir elek buldu [@goldston2009]:

- asallar bir $\theta > \frac12$ düzeyine sahipse, öyle bir $H(\theta)$ sabiti vardır ki sonsuz sayıda asal çiftinin farkı en çok $H(\theta)$'dır;
- Elliott-Halberstam sanısı altında sonsuz sayıda asal çiftinin farkı en çok 16'dır;
- hiçbir hipotez olmadan $\liminf \frac{p_{n + 1} - p_n}{\log p_n} = 0$'dır; burada $p_n$, $n$. asaldır.

Bu bölümün teoremi birinci önermenin tam kıyısında durur. Zhang kıyıyı aştı. @eq:anbv-level gibi bir toplamı, $x^{1/2 + 1/584}$'e kadar olan modüller için ispatladı. Onun toplamında yalnızca, bütün asalları $x$'in sabit tutulan küçük bir kuvvetinden küçük olan karesiz $q$'ler ve yalnızca eleğe gereken sınıflar bulunur. Bundan, sonsuz sayıda asal çiftinin farkının $7 \cdot 10^7$'den küçük olduğu sonucunu çıkardı [@zhang2014].

Maynard eleğin ağırlıklarını değiştirdi ve o zaman her $\theta > 0$ düzeyi yeter. Bombieri-Vinogradov teoremiyle, sonsuz sayıda çiftin farkının en çok 600 olduğunu ispatladı. Elliott-Halberstam sanısı altında onun sınırı 12'dir [@maynard2015].

::: check chk:anbv-level
1. Asalların $\theta$ düzeyine sahip olduğunu varsayın. @def:anbv-level tanımından, her $0 < \theta' < \theta$ için $\theta'$ düzeyine de sahip olduklarını gösterin.
2. @thm:anbv-bdh neden 1 düzeyini ispatlamaz?
3. $Q = x^{0.99}$ için sanılan nedir ve $Q = x (\log x)^{-10}$ için bilinen nedir?
:::
