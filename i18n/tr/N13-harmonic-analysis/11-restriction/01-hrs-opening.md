---
title: "Bir küre üzerindeki değerler"
source: content/N13-harmonic-analysis/11-restriction/01-hrs-opening.md
source_hash: "3a236cbb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f \in L^1(\mathbb{R}^n)$ için $\hat f$ dönüşümü süreklidir, dolayısıyla $S^{n-1}$ birim küresinin her noktasında bir değeri vardır. $f \in L^2(\mathbb{R}^n)$ için orada değerleri yoktur. $L^2$'deki her fonksiyon bir $f \in L^2$'nin dönüşümüdür (@thm:plch-plancherel) ve $L^2$'deki bir fonksiyon yalnızca ölçüsü $0$ olan kümeler farkıyla tanımlıdır. Küre böyle bir kümedir. $1 < p < 2$ için ne olur?

Hausdorff-Young eşitsizliği (@cor:hip-hausdorff-young) gereğince $\hat f \in L^{p'}(\mathbb{R}^n)$'dir. Bu da bir küre üzerinde değer vermez. Ama iyi fonksiyonlar için bir sınır verirdi.

::: definition def:hrs-restriction (Kısıtlama problemi) {lean="none: Mathlib has no restriction estimates"}
$\mu$, $\mathbb{R}^n$ üzerinde sonlu bir Borel ölçüsü ve $1 \le p, q \le \infty$ olsun. **Fourier dönüşümü için kısıtlama problemi** (restriction problem for the Fourier transform), öyle bir $C$ sabitinin olup olmadığını sorar ki
$$ \lVert \hat f \rVert_{L^q(\mu)} \le C \, \lVert f \rVert_p \qquad (f \in \mathcal{S}(\mathbb{R}^n)) . $$ {#eq:hrs-restriction}
:::

@eq:hrs-restriction eşitsizliğinin bir $p < \infty$ için geçerli olduğunu varsayalım. $\mathcal{S}(\mathbb{R}^n)$ uzayı $L^p$'de yoğundur, dolayısıyla $f \mapsto \hat f$ dönüşümü $L^p(\mathbb{R}^n)$'den $L^q(\mu)$'ye sınırlı bir dönüşüme genişler (@thm:cmpl-extension). $f \in L^1 \cap L^p$ için genişleme, sürekli $\hat f$ fonksiyonunun değerlerini verir. Bunu görmek için $f$'yi büyük bir yuvarın dışında kesin ve bir yumuşatıcıyla evrişimini alın. Bu, $L^1$'de ve $L^p$'de $f$'ye yakınsayan $\mathcal{S}(\mathbb{R}^n)$ fonksiyonlarını verir (@prop:lsp-mollify). Demek ki her $f \in L^p$ için, $\mu$'ye göre hemen her yerde $\hat f$'nin değerleri elde edilir.

Bu bölümde $\mu$, pürüzsüz bir hiperyüzey üzerinde yaşar. İlk örnek birim kürenin $\sigma$ yüzey ölçüsüdür.

@fig:hrs-opening içindeki $f$ için sorulacak bir şey yoktur, çünkü $f$ integrallenebilirdir. Kısıtlama problemi, $f$'nin yalnızca $L^p$'deki büyüklüğünü kullanan bir sınır ister. Birbirinden uzak birçok tümseğin $L^p$'deki normu, büyük $p$ için, sayılarına göre küçüktür. Dalgaları çemberin büyük bir parçası üzerinde birbirini güçlendirirse sınır bozulur.

::: example ex:hrs-two (2'den başlayan üsler)
Küre ve $p \ge 2$ için hiçbir @eq:hrs-restriction sınırı geçerli değildir. $\chi(0) = 1$ olan bir $\chi \in C_c^\infty(\mathbb{R})$ alalım ve $0 < \delta < 1$ için $f_\delta$, $\hat f_\delta(\xi) = \chi(\frac{|\xi|^2 - 1}{\delta})$ olan fonksiyon olsun. O zaman $S^{n-1}$ üzerinde $\hat f_\delta = 1$'dir ve $\hat f_\delta$, kalınlığı $C\delta$ olan bir kabuğun dışında $0$'dır. Eşlenik üs $1 \le p' \le 2$'yi sağlar. Demek ki ters dönüşüm için @cor:hip-hausdorff-young, $\lVert f_\delta \rVert_p \le \lVert \hat f_\delta \rVert_{p'} \le C \delta^{1/p'}$ verir ve bu, $\delta \to 0$ için $0$'a yakınsar.
:::

Demek ki $p < 2$ gerekir. Herhangi bir $p > 1$ mümkün müdür? Düz bir yüzey için değildir.

::: proposition prop:hrs-hyperplane (Bir hiperdüzleme kısıtlama yoktur) {lean="none: Mathlib has no restriction estimates"}
$n \ge 2$ ve $S = \{\xi \in \mathbb{R}^n : \xi_n = 0\}$ olsun ve $S$ üzerinde kompakt destekli olan ve özdeş olarak $0$ olmayan sürekli bir $\psi \ge 0$ fonksiyonuyla $\mu = \psi\sigma$ olsun. @eq:hrs-restriction bir $q \ge 1$ için geçerliyse $p = 1$'dir.
:::

Nedeni, bir yönde uzattığımız bir fonksiyondur. $\int h = 1$ ile $f_N(x) = g(x_1, \dots, x_{n-1}) \, h(\frac{x_n}{N})$ olsun. $L^p$'deki normu $N^{1/p}$ gibi büyür, ama $S$ üzerinde dönüşümü $N \hat g$'dir; bunu @exr:hrs-hyperplane alıştırmasında kontrol etmenizi istiyoruz. $f_N$'nin dönüşümü hiperdüzlemin yakınında yoğunlaşır ve $S$'nin tümü bu yoğunlaşmayı aynı anda görür. Bir küre üzerinde yüzeyin yalnızca küçük bir parçası verilen bir hiperdüzleme yakındır. Demek ki eğrilik yardım etmelidir.

Eder de: küre için, @eq:hrs-restriction sınırının geçerli olduğu $p > 1$ üsleri vardır. Bölümün geri kalanı bunları $q = 2$ için, düzlemde ise bütün $q$'lar için bulur.

::: check chk:hrs-opening
1. $1 < p < 2$ olmak üzere $f \in L^p(\mathbb{R}^n)$ olsun. $\hat f$ hangi anlamda vardır ve bu neden $S^{n-1}$ üzerinde değer vermez?
2. $\mu$ tek bir noktadaki birim kütleyse @eq:hrs-restriction hangi $p$'ler için geçerlidir?
3. $\mu$'nün $\mathbb{R}^n$'de kompakt destekli, sınırlı bir yoğunluğu olsun. @eq:hrs-restriction, $q = 2$ ile, hangi $1 \le p \le 2$ için geçerlidir?
:::
