---
title: "Aralık dönüşümleri"
source: content/N16-ergodic-theory/08-entropy/07-kse-interval-maps.md
source_hash: "12dbb66b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İkiye katlama dönüşümünün eğimi $2$, entropisi $\log 2$'dir. Genel olarak entropi, eğimin logaritmasının ortalamasıdır. Nedeni şudur: $\xi_0^{n-1}$'in bir hücresi $T^n$ ile bütün aralığa uzatılır, dolayısıyla uzunluğu yaklaşık $1/\lvert (T^n)' \rvert$'dir. Gerisini Shannon, McMillan ve Breiman teoremi yapar.

::: proposition prop:kse-rokhlin (Rokhlin formülü)
$T$, $[0, 1)$'in bir dönüşümü ve $\xi$, $[0, 1)$'in, hücreleri sıfır ölçülü bir küme farkıyla aralıklar olan sayılabilir bir bölüntüsü olsun ve şu özellikler sağlansın.

1. Her hücrenin içinde $T$ sürekli türevlenebilir ve kesin monotondur ve $T$, hücrenin içini $(0, 1)$'in üzerine götürür.
2. $\xi_0^{n-1}$'in hücrelerinin uzunluklarının en büyüğü $n \to \infty$ iken $0$'a yakınsar.
3. Öyle bir $D$ sabiti vardır ki bütün $n$'ler ve $\xi_0^{n-1}$'in aynı hücresinin içindeki bütün $x, y$'ler için $\lvert (T^n)'(x) \rvert \le D \, \lvert (T^n)'(y) \rvert$'dir. Bu, [[bounded-distortion|sınırlı bozulmadır]] (@def:gkm-distortion).
4. $T$, yoğunluğu $\rho$ olan ergodik bir $\mu$ olasılığını korur ve bir $c$ sabiti için $\frac1c \le \rho \le c$'dir.
5. $H(\xi) < \infty$'dur ve $\log \lvert T' \rvert$ integrallenebilirdir.

O zaman
$$ h_\mu(T) = h_\mu(T, \xi) = \int \log \lvert T' \rvert \, d\mu . $$ {#eq:kse-rokhlin}
:::

::: proof
Açık bir aralık, 2. özellik gereğince, sıfır ölçülü bir küme farkıyla, $\xi, \xi_0^1, \xi_0^2, \dots$ bölüntülerinin bu aralığın içinde kalan hücrelerinin birleşimidir. Demek ki $\xi$ bir üreteçtir ve @thm:kse-kolmogorov-sinai birinci eşitliği verir.

$C$, $\xi_0^{n-1}$'in bir hücresinin içi olsun. 1\. özellik gereğince $T^n$, sonlu ya da sayılabilir sayıda nokta farkıyla, $C$'yi $(0, 1)$'in üzerine birebir götürür. Demek ki $\int_C \lvert (T^n)' \rvert \, dm = 1$'dir. 3\. özellik gereğince her $x \in C$ için
$$ \frac1D \le m(C) \, \lvert (T^n)'(x) \rvert \le D . $$ {#eq:kse-cell-length}
$\mu(C)$ ve $m(C)$ ölçüleri arasındaki çarpan $\frac1c$ ile $c$ arasındadır. Zincir kuralı gereğince $\log \lvert (T^n)' \rvert$, $\log \lvert T' \rvert$'nün yörünge boyunca toplamıdır. Demek ki hemen hemen her $x$ için
$$ \Big\lvert -\log \mu\big( \xi_0^{n-1}(x) \big) - \sum_{j=0}^{n-1} \log \lvert T'(T^j x) \rvert \Big\rvert \le \log(cD) . $$ {#eq:kse-rokhlin-orbit}
$n$'ye bölün. Birinci terim @thm:kse-smb gereğince $h_\mu(T, \xi)$'ye, ikincisi @thm:bkh-birkhoff gereğince integrale yakınsar.
:::

::: example ex:kse-doubling (İkiye katlama dönüşümü, çadır dönüşümü ve lojistik dönüşüm)
İkiye katlama dönüşümü ve çadır dönüşümü için eğim $\pm 2$'dir ve dyadik aralıklar hücrelerdir. Demek ki iki entropi de $\log 2 = 0.6931$'dir. $L(x) = 4x(1 - x)$ lojistik dönüşümünün, $L' = 0$ olan $\frac12$ kritik noktası vardır. Demek ki bozulma sınırlı değildir. Ama $L$, kendi ölçüsüyle, $m$ ile çadır dönüşümüne izomorftur. Demek ki @prop:kse-invariant gereğince onun entropisi de $\log 2$'dir. @ex:bkh-logistic gereğince $\log \lvert L' \rvert$'nün integrali de $\log 2$'dir.
:::

::: example ex:kse-gauss (Gauss dönüşümü)
$G$, $\mu$ [[gauss-measure|Gauss ölçüsüyle]] [[gauss-map-continued-fractions|Gauss dönüşümü]] ve $\xi$, ilk basamak $a_1$'e göre bölüntü olsun. $\xi_0^{n-1}$'in hücreleri $I(a_1, \dots, a_n)$ aralıklarıdır. 1\. özellik @prop:gkm-cylinder önermesidir, $D = 4$ ile 3. özellik @lem:gkm-distortion lemmasıdır ve $\mu$, yoğunluğu $\frac{1}{2 \log 2}$ ile $\frac{1}{\log 2}$ arasında olan ergodik bir ölçüdür (@thm:gkm-ergodic). Uzunluklar en çok $\frac{1}{q_n^2}$'dir ve bu, düzgün olarak $0$'a yakınsar. $k$ basamağının ölçüsü $c_k \le \frac{1}{k^2 \log 2}$'dir ve $[0, 1]$ üzerinde $-t \log t \le 2 \, t^{3/4}$'tür. Demek ki $H(\xi) = \sum_k \phi(c_k)$ sonludur. $\log \lvert G'(x) \rvert = -2 \log x$ fonksiyonu integrallenebilirdir ve
$$ h_\mu(G) = -2 \int_0^1 \frac{\log x}{(1 + x) \log 2} \, dx = \frac{\pi^2}{6 \log 2} = 2.3731 , $$ {#eq:kse-gauss}
yani basamak başına $3.4237$ bittir. İntegral, @thm:gkm-levy teoreminin integralidir.
:::

Bir basamağın entropisi $H(\xi) = 3.4325$ bittir. Demek ki geçmiş basamaklar, basamak başına yalnızca $0.0088$ bit kazandırır: rastgele bir sayının basamakları neredeyse bağımsızdır.

Entropi, [[levy-constant|Lévy sabitini]] ve Lochs teoremini açıklar. @eq:kse-smb gereğince $x$'in $k$ basamağının aralığının uzunluğu, $h = h_\mu(G)$ ile, yaklaşık $e^{-k h}$'dir. $n$ ondalık basamağın aralığının uzunluğu $10^{-n} = e^{-n \log 10}$'dur. İkisi, $\frac kn$ şu olduğunda yaklaşık olarak eşittir:
$$ \frac{\log 10}{h_\mu(G)} = \frac{6 \log 2 \log 10}{\pi^2} = 0.9703 . $$
Bu, @thm:gkm-lochs teoreminin sayısıdır, iki entropinin oranıdır: bir ondalık basamakta $3.3219$ bit, sürekli kesrin bir basamağında $3.4237$ bit vardır.

::: check chk:kse-interval-maps
1. $T$, $[0, \frac14)$ ve $[\frac14, 1)$'i doğrusal olarak $[0, 1)$'in üzerine götürsün. $m$'ye göre entropiyi iki yolla hesaplayın.
2. $\beta = \frac{1 + \sqrt 5}{2}$ için $\beta$-dönüşümü 1. özelliği sağlamaz. Hangi hücre $(0, 1)$'in üzerine gitmez?
:::
