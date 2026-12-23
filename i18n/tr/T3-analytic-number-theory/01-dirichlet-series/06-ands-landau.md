---
title: "Landau lemması"
source: content/T3-analytic-number-theory/01-dirichlet-series/06-ands-landau.md
source_hash: "6e391cfe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kuvvet serisinin, yakınsaklık diskini sınırlayan çember üzerinde bir tekil noktası vardır. Dirichlet serileri için bu yanlıştır. @eq:ands-alternating alterne serisi yalnızca $\sigma > 0$ için yakınsar. Ama $(1 - 2^{1 - s}) \zeta(s)$ fonksiyonu, @eq:gz-eta ve @thm:gz-functional-equation gereğince, bütün düzlem üzerinde holomorftur: birinci çarpanın 1'deki sıfırı kutbu götürür. Demek ki hiçbir nokta fonksiyonu durdurmaz, ama yine de seri $\sigma < 0$ için ıraksar.

@fig:ands-landau onu, yarı düzleminin ucunda bir kutbu olan $\zeta(\sigma)$ ile karşılaştırır.

::: figure fig:ands-landau {fig=t3-ands-landau width=1}
(a) Gerçek $\sigma > 1$ için $\zeta(\sigma)$ fonksiyonu. Serisinin apsisi olan $\sigma = 1$ (kesikli) yakınında sınırsızdır. (b) Alterne serinin fonksiyonu. Seri $\sigma < 0$ için ıraksar (eğrinin noktalı parçası), ama fonksiyon $0$'da ve $1$'de pürüzsüzdür.
:::

Landau 1905'te, farkı yaratanın işaretler olduğunu ispatladı. $F$, $\sigma > \sigma_c$ için holomorf olsun. $\sigma_c$ çevresindeki bir disk üzerinde, diskin $\sigma > \sigma_c$ parçasında $F$'ye eşit olan holomorf bir fonksiyon varsa, $F$'ye $\sigma_c$ noktasında düzenli denir. Aksi hâlde $F$'nin $\sigma_c$'de bir tekilliği vardır.

::: theorem thm:ands-landau (Landau lemması)
$F(s) = \sum a_n n^{-s}$'nin sonlu bir $\sigma_c$ yakınsaklık apsisi olsun ve büyük bütün $n$'ler için $a_n$'nin gerçek ve $a_n \ge 0$ olduğunu varsayın. O zaman $F$'nin gerçek $s = \sigma_c$ noktasında bir tekilliği vardır.
:::

Plan şudur: $F$, $\sigma_c$'de düzenliyse, merkezi sağda olan bir Taylor serisi $\sigma_c$'nin biraz solunda yakınsar. Bütün terimleri $\ge 0$'dır, dolayısıyla onu yeniden sıralayıp Dirichlet serisine geri döndürebiliriz.

::: proof
Sonlu sayıda $a_n n^{-s}$ terimi, $\mathbb{C}$ üzerinde holomorf bir fonksiyondur. Bu terimler olmadan serinin $\sigma_c$'si aynıdır. Demek ki bütün $n$'ler için $a_n \ge 0$ olduğunu varsayabiliriz.

$F$'nin $\sigma_c$'de düzenli olduğunu varsayın. O zaman $F$, $\sigma > \sigma_c$ yarı düzleminden ve merkezi $\sigma_c$ olan bir diskten oluşan açık $U$ kümesi üzerinde holomorf bir fonksiyona genişler. $b = \sigma_c + 1$ olsun. $\lvert s - b \rvert \le 1$ kapalı diski $\sigma = \sigma_c$ doğrusuna yalnızca $\sigma_c$'de değer, dolayısıyla $U$'nun içindedir. Kompakttır, dolayısıyla $\lvert s - b \rvert < 1 + 2\delta$ diski de $U$'nun içinde olacak biçimde bir $\delta > 0$ vardır. @thm:cif-analytic gereğince $b$'deki Taylor serisi bu diskte $F$'ye yakınsar. @thm:ands-convergence ile, gerçek $c = b - 1 - \delta = \sigma_c - \delta$ noktasındaki değeri şudur:
$$ F(c) = \sum_{k = 0}^\infty \frac{F^{(k)}(b)}{k!} (c - b)^k = \sum_{k = 0}^\infty \frac{(b - c)^k}{k!} \sum_{n = 1}^\infty \frac{(\log n)^k a_n}{n^b} . $$ {#eq:ands-landau-taylor}
$(-1)^k$ çarpanları birbirini götürür, dolayısıyla çift toplamın her terimi $\ge 0$'dır. Bütün $N$ ve $K$'ler için
$$ \sum_{n \le N} \frac{a_n}{n^b} \sum_{k \le K} \frac{(b - c)^k (\log n)^k}{k!} = \sum_{k \le K} \frac{(b - c)^k}{k!} \sum_{n \le N} \frac{(\log n)^k a_n}{n^b} \le F(c) , $$
olur, çünkü yalnızca $\ge 0$ olan terimleri dışarıda bırakırız. $N$'yi sabit tutun ve $K \to \infty$ olsun. Soldaki iç toplam $e^{(b - c) \log n} = n^{b - c}$'ye yakınsar, dolayısıyla her $N$ için $\sum_{n \le N} a_n n^{-c} \le F(c)$ olur. Terimleri $\ge 0$ olan kısmi toplamlar sınırlıdır, dolayısıyla seri $c < \sigma_c$'de yakınsar. Bu, $\sigma_c$'nin tanımıyla çelişir.
:::

Bu, **Landau lemması**dır (Landau's lemma).

::: remark rem:ands-landau-use
Uygulamada lemmayı şu biçimde kullanırsınız. Büyük bütün $n$'ler için $a_n \ge 0$ olsun, seri bir yerde yakınsasın ve $F$, gerçek $\sigma > \beta$ yarı doğrusunun her noktasında holomorf olan bir fonksiyona genişlesin. O zaman $\sigma_c \le \beta$'dır, dolayısıyla $F$, $\sigma > \beta$ için, karmaşık noktalarda da, holomorftur.
:::

## İntegraller için biçimi

@eq:ands-integral-formula integral formülünde katsayıların yerinde $A(x)$ toplamları vardır. Böyle integraller için bir lemma daha da yararlıdır, çünkü $a_n$'ler tek bir işaret taşımadığında $A(x)$ tek bir işaret taşıyabilir. Gerçek $s$ için $\int_1^\infty A(x) x^{-s - 1}\, dx$ bir has olmayan Riemann integrali olsun. $A(x)$, $x \ge x_0$ için tek bir işaret taşıyorsa, $s$'deki yakınsaklık daha büyük bütün gerçek sayılarda yakınsaklık verir. Bu $s$'lerin infimumu integralin yakınsaklık apsisidir.

::: corollary cor:ands-landau-integral (İntegraller için Landau lemması)
$A \colon [1, \infty) \to \mathbb{R}$ her sınırlı aralık üzerinde Riemann integrallenebilir olsun ve öyle bir $x_0 \ge 1$ olduğunu varsayın ki ya bütün $x \ge x_0$ için $A(x) \ge 0$, ya da bütün $x \ge x_0$ için $A(x) \le 0$ olsun. $I(s) = \int_1^\infty A(x) x^{-s - 1}\, dx$ integralinin yakınsaklık apsisi sonlu $\beta$ olsun. O zaman $I$, $\sigma > \beta$ için holomorftur ve $s = \beta$'da bir tekilliği vardır.
:::

::: proof
$x \ge x_0$ için $A(x) \ge 0$ olsun; aksi hâlde $-A$'yı alın. Sınırlı bir $[u, v]$ aralığı üzerinde $A$ fonksiyonu sınırlıdır ve $x^{-s} = \sum_k \frac{(-s \log x)^k}{k!}$, $x$'e göre düzgün yakınsar. Demek ki
$$ \int_u^v \frac{A(x)}{x^{s + 1}}\, dx = \sum_{k = 0}^\infty \frac{(-s)^k}{k!} \int_u^v \frac{A(x) (\log x)^k}{x}\, dx $$
$s$'nin bütün $s$'ler için yakınsayan bir kuvvet serisidir ve bir tam fonksiyondur. Bu, $A$'nın her iki işareti de alabileceği $[1, x_0]$ için geçerlidir. Demek ki bu parçayı dışarıda bırakabilir ve $x_0$'dan başlayan integral için $I$ yazabiliriz.

$\sigma_1 > \beta$ olsun. $\sigma \ge \sigma_1$ ve $v > u \ge x_0$ için $u$'dan $v$'ye integral mutlak değerce en çok $\int_u^\infty A(x) x^{-\sigma_1 - 1}\, dx$'tir ve bu, $u \to \infty$ iken 0'a yakınsar. Demek ki $\int_{x_0}^v A(x) x^{-s - 1}\, dx$ tam fonksiyonları $\sigma \ge \sigma_1$ için düzgün yakınsar. @thm:cif-weierstrass gereğince $I$, $\sigma > \beta$ için holomorftur ve $I^{(k)}(s) = \int_{x_0}^\infty A(x) (-\log x)^k x^{-s - 1}\, dx$'tir.

Şimdi $I$'nın $\beta$'da düzenli olduğunu varsayın. @thm:ands-landau ispatındaki gibi, $b = \beta + 1$ ile, $I$'nın $b$'deki Taylor serisi $c = \beta - \delta$'da yakınsayacak biçimde bir $\delta > 0$ vardır. Her $v > x_0$ için
$$ \int_{x_0}^v \frac{A(x)}{x^{c + 1}}\, dx = \sum_{k = 0}^\infty \frac{(b - c)^k}{k!} \int_{x_0}^v \frac{A(x) (\log x)^k}{x^{b + 1}}\, dx \le \sum_{k = 0}^\infty \frac{(b - c)^k}{k!}\, (-1)^k I^{(k)}(b) = I(c) , $$
olur; burada birinci eşitlik, $x^{b - c}$ için sınırlı bir aralık üzerindeki üstel seridir ve eşitsizlik $A(x) (\log x)^k \ge 0$ olduğu için geçerlidir. Demek ki $[x_0, v]$ üzerindeki integral $v \to \infty$ iken sınırlıdır ve $v$ ile artar. $c < \beta$'da yakınsar; bu bir çelişkidir.
:::

Bölüm 7 bu sonucu $A(x) = \psi(x) - x \pm c \sqrt x$ için kullanır. $A(x)$ büyük $x$ için tek bir işaret taşısaydı, $\zeta(s)$'nin $\sigma > \frac12$ olan hiçbir sıfırı olamazdı.

::: check chk:ands-landau
1. $\lambda(n)$'nin $\frac{\zeta(2s)}{\zeta(s)}$ fonksiyonu $s = 1$'de holomorftur. Landau lemması size bu seri hakkında bir şey söyler mi?
2. $a_n \ge 0$ olsun ve $F$ bir tam fonksiyon olsun. $\sigma_c$ nedir?
3. @thm:ands-landau ispatı $\sigma_c$'nin sonlu olmasını nerede kullandı?
:::
