---
title: "Yoğunluk"
source: content/T2-algebraic-number-theory/10-dedekind-zeta/08-dzet-density.md
source_hash: "13aa894b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Q}(i)$'de asalların yaklaşık yarısı, $\mathbb{Q}(\zeta_5)$'te ise yaklaşık dörtte biri parçalanır. $\zeta_K$'nin kutbu bu payları açıklar ve daha fazlasını gösterir: $\mathbb{Q}$'nun bir Galois genişlemesi, onda hangi asalların tam parçalandığını bildiğimiz anda bilinir.

## Bir asallar kümesini ölçmek

$m = 1$ ile @thm:dzet-dirichlet gereğince bütün asallar üzerinden $\sum_p p^{-s}$ toplamı $1 < s < 2$ için $\log\frac{1}{s-1} + O(1)$'dir. Öteki asallar kümelerini onunla karşılaştırıyoruz.

::: definition def:dzet-density (Dirichlet yoğunluğu)
Şu geçerliyse $\delta$ sayısına bir $A$ asallar kümesinin **Dirichlet yoğunluğu** (Dirichlet density) denir:
$$ \lim_{s \to 1,\ s > 1}\ \frac{\sum_{p \in A}p^{-s}}{\log\frac{1}{s-1}} = \delta . $$
:::

::: lean def:dzet-density
:::

Bütün asalların kümesinin yoğunluğu $1$'dir ve sonlu bir kümenin yoğunluğu $0$'dır. $A$ ve $B$ ayrıksa ve yoğunlukları varsa $A \cup B$'nin yoğunluğu bunların toplamıdır. @thm:dzet-dirichlet gereğince, $\gcd(a, m) = 1$ ile $p \equiv a \pmod m$ asallarının Dirichlet yoğunluğu $1/\varphi(m)$'dir.

A5 *doğal yoğunluğu* kullanır. Bu, varsa, $p \leq x$ asallarından $A$'da olanların payının limitidir. İki kavram bir yönde uyuşur.

::: proposition prop:dzet-natural-density (Doğal yoğunluk Dirichlet yoğunluğunu verir) {lean="none: the proof by partial summation uses the natural density of a set of primes, which Mathlib does not have"}
Bir $A$ asallar kümesinin doğal yoğunluğu $\delta$ ise Dirichlet yoğunluğu da $\delta$'dır.
:::

::: proof
Bir $p$ asalı için, $p \in A$ ise $u_p = 1 - \delta$, aksi hâlde $u_p = -\delta$ olsun. $U(x) = \sum_{p \leq x}u_p$ ve $\pi(x)$, $p \leq x$ asallarının sayısı olsun. $\eta > 0$ olsun. Varsayım gereğince, $x \geq x_0$ için $\lvert U(x)\rvert \leq \eta\pi(x)$ olan bir $x_0$ vardır. $s > 1$ için $p^{-s} = \int_p^\infty sx^{-s-1}\,dx$'tir, dolayısıyla şu geçerlidir:
$$ \Bigl\lvert\sum_p\frac{u_p}{p^s}\Bigr\rvert = \Bigl\lvert\int_2^\infty\frac{s\,U(x)}{x^{s+1}}\,dx\Bigr\rvert \leq \pi(x_0) + \eta\int_2^\infty\frac{s\,\pi(x)}{x^{s+1}}\,dx = \pi(x_0) + \eta\sum_p\frac{1}{p^s} . $$
$\log\frac{1}{s-1}$'e bölüyor ve $s$'yi $1$'e yaklaştırıyoruz. O zaman $1$'e yakın bütün $s$ için sol taraf en çok $2\eta$'dır. $\eta$ keyfî olduğundan limit $0$'dır ve $\sum_{p \in A}p^{-s} = \sum_p u_pp^{-s} + \delta\sum_p p^{-s}$'dir.
:::

## Derecesi 1 olan asallar

::: lemma lem:dzet-degree-one (Kalan sınıfı derecesi 1 olan asallar) {lean="none: the sum over the primes of residue degree 1 needs the Euler product of the Dedekind zeta function, which Mathlib does not have"}
$K$ bir sayı cismi ve $n_1(p)$, $K$'nin $p$'nin üstündeki, kalan sınıfı derecesi $1$ olan asal ideallerinin sayısı olsun. O zaman $1 < s < 2$ için şu geçerlidir:
$$ \sum_p\frac{n_1(p)}{p^s} = \log\frac{1}{s-1} + O(1) . $$
:::

::: proof
@thm:dzet-class-number-formula gereğince $(s-1)\zeta_K(s)$ fonksiyonu $1 < s \leq 2$ için sürekli ve pozitiftir ve $s = 1$'de pozitif bir limiti vardır. Demek ki $\log\zeta_K(s) = \log\frac{1}{s-1} + O(1)$'dir. @prop:dzet-euler gereğince şu geçerlidir:
$$ \log\zeta_K(s) = \sum_{\mathfrak{p}}\sum_{k=1}^{\infty}\frac{1}{k(\operatorname{N}\mathfrak{p})^{ks}} . $$
$k = 1$ olan ve kalan sınıfı derecesi $1$ olan terimler lemmanın toplamını verir. Her $p$'nin üstünde en çok $n = [K : \mathbb{Q}]$ asal ideal vardır. $p$'nin üstündeki tek bir $\mathfrak{p}$ için öteki terimler, katsayıları en çok $1$ olan, $j \geq 2$ ile farklı $p^{-js}$ kuvvetleridir. Demek ki birlikte en çok $\sum_p n\sum_{j \geq 2}p^{-j} \leq n$'dirler.
:::

Lemma, Galois olsun olmasın, her sayı cismi için geçerlidir. $\mathbb{Q}$ üzerinde indirgenemez olan bir polinomun $p$ modülünde, asallar üzerinden ortalama olarak, tek bir kökü vardır.

::: theorem thm:dzet-split-density (Tam parçalanan asallar) {lean="none: the proof uses the sum over the primes of residue degree 1, which needs an Euler product that Mathlib does not have"}
$K$, $\mathbb{Q}$'nun derecesi $n$ olan bir Galois genişlemesi olsun. $K$'de tam parçalanan asalların Dirichlet yoğunluğu $1/n$'dir.
:::

::: proof
$K$'de sonlu sayıda asal dallanır (@thm:ramk-discriminant). Öteki asallar için, $K$ Galois olduğundan (@thm:ramk-transitive), $p$'nin üstündeki bütün kalan sınıfı dereceleri eşittir ve $e = 1$ ile $efg = n$'dir. Demek ki $p$ tam parçalanıyorsa $n_1(p) = n$, aksi hâlde $n_1(p) = 0$ olur. @lem:dzet-degree-one gereğince $p^{-s}$'nin tam parçalanan asallar üzerinden toplamı $\frac1n\log\frac{1}{s-1} + O(1)$'dir.
:::

::: example ex:dzet-shares (Üç cisim)
İlk $10\,000$ asaldan $4984$'ü $\mathbb{Q}(i)$'de, $2484$'ü $\mathbb{Q}(\zeta_5)$'te ve $1634$'ü $x^3 - 2$'nin parçalanma cisminde tam parçalanır (@fig:dzet-density). Dereceler $2$, $4$ ve $6$'dır. Üçüncü cisim için bu asalları hiçbir denklik betimlemez (@prop:ramk-no-congruence).
:::

::: figure fig:dzet-density {fig=t2-dzet-density width=0.85}
$N \leq 10\,000$ için, ilk $N$ asal arasında tam parçalanan asalların payı: $\mathbb{Q}(i)$'de, $\mathbb{Q}(\zeta_5)$'te ve $x^3 - 2$'nin parçalanma cisminde. Kesikli çizgiler $\frac12$, $\frac14$ ve $\frac16$'dır.
:::

## Asallar cismi belirler

::: corollary cor:dzet-bauer (Bauer) {lean="none: the proof uses the density of the primes that split completely, which Mathlib does not have"}
$K$ ve $L$, $\mathbb{Q}$'nun $\mathbb{C}$ içindeki sonlu Galois genişlemeleri olsun. $K$'de tam parçalanan bütün asallar, sonlu sayıda asal dışında, $L$'de tam parçalanıyorsa $L \subseteq K$ olur. Demek ki ancak ve ancak, sonlu sayıda asal dışında, $K$'de ve $L$'de aynı asallar tam parçalanıyorsa $K = L$ olur.
:::

@exr:dzet-bauer ispatı ister; ispat $K$ ve $KL$ bileşik cismi için yoğunlukları karşılaştırır. Sonuç Bauer'e uzanır [@bauer1916]. Demek ki hangi asalların tam parçalandığını söyleyen yasa, bir Galois genişlemesinin tam bir betimlemesidir. $\mathbb{Q}$'nun Abel genişlemeleri için yasa bir denkliktir ve başka cisimler üzerinde böyle yasalar bulmak sınıf cismi teorisinin amacıdır.

::: pitfall pit:dzet-bauer (Galois olması gerekir)
$K = \mathbb{Q}(\sqrt[3]2)$ ve $L$ onun Galois kapanışı olsun. @prop:ramk-split-subfield gereğince $K$'de ve $L$'de aynı asallar tam parçalanır, ama $K \neq L$'dir. Galois olmayan cisimler için zeta fonksiyonunun tamamı bile cismi izomorfizma farkıyla belirlemez (@exr:dzet-perlis).
:::

Tam parçalanma, olanaklı biçimlerden biridir. Bir Galois genişlemesinde dallanmamış her asalın, eşlenik olma farkıyla, bir [[frobenius-element|Frobenius elemanı]] vardır ve bu eleman $1$ olduğunda asal tam parçalanır. Chebotarev teoremi bütün elemanları aynı biçimde ele alır. A5 onu doğal yoğunlukla ifade eder (@thm:cgal-chebotarev). Grubu $G$ olan bir $K/\mathbb{Q}$ Galois genişlemesi ve $G$'nin bir $C$ eşlenik sınıfı için, Frobenius elemanları $C$'de olan asalların yoğunluğu $\lvert C\rvert/\lvert G\rvert$'dir.

@prop:dzet-natural-density gereğince Dirichlet yoğunlukları da aynıdır. $C = \{1\}$ için bu, @thm:dzet-split-density teoremidir. $K = \mathbb{Q}(\zeta_m)$ için $p$'nin Frobenius elemanı $\zeta_m$'yi $\zeta_m^p$'ye gönderir ve ifade @thm:dzet-dirichlet teoremidir. Demek ki bu bölüm, Dirichlet yoğunluğu için, Chebotarev teoreminin iki durumunu ispatlar. Genel durumu Chebotarev ispatlamıştır [@chebotarev1926].

::: check chk:dzet-density
1. $1$ ya da $9$ ile biten asalların yoğunluğu nedir? Hangi kuadratik cisimde parçalanırlar?
2. $\mathbb{Q}(\sqrt2, \sqrt3)$'te tam parçalanan asalların yoğunluğu nedir? Bu asalları bir denklikle betimleyin.
3. $K$, $\mathbb{Q}$ üzerinde Galois olmayan bir kübik cisim olsun. $K$'de tam parçalanan asalların yoğunluğu nedir?
:::
