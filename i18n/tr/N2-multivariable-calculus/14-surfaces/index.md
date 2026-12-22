---
title: Yüzeyler ve yüzey integralleri
source: content/N2-multivariable-calculus/14-surfaces/index.md
source_hash: "0005ca5f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uzayda bir eğri, bir aralığın $\boldsymbol{\gamma}(t)$ dönüşümü altındaki görüntüsüdür. Yüzey ise düzlemde bir bölgenin, iki parametreli $\mathbf{r}(u, v)$ dönüşümü altındaki görüntüsüdür. $a$ yarıçaplı küre, $[0, \pi] \times [0, 2\pi]$ dikdörtgeninin küresel koordinatlar altındaki görüntüsüdür. Silindir ise bir dikdörtgenin silindirik koordinatlar altındaki görüntüsüdür. $f(x, y)$ fonksiyonunun grafiği, tanım kümesinin $(x, y) \mapsto (x, y, f(x, y))$ altındaki görüntüsüdür.

Bölüm 3'te bir eğrinin uzunluğunu $\int \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$ olarak hesapladık: hız vektörü, aralığın küçük bir $dt$ parçasını eğrinin $\lVert \boldsymbol{\gamma}' \rVert \, dt$ uzunluğunda bir parçasına uzatır. Yüzeyde hızın yerini iki kısmi türev, $\mathbf{r}_u$ ve $\mathbf{r}_v$ alır. Tanım kümesindeki küçük bir $du \, dv$ dikdörtgeni, yüzeyde eğri bir parçaya dönüşür. Bu parça, @fig:surf-area-element ile gösterildiği gibi, $\mathbf{r}_u \, du$ ve $\mathbf{r}_v \, dv$ üzerine kurulan paralelkenara yakındır. A1'e göre bu paralelkenarın alanı, $\mathbf{r}_u \times \mathbf{r}_v$ vektörel çarpımının uzunluğudur. Yani yüzeyin alanı şudur:
$$ \iint_D \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, du \, dv . $$

::: figure fig:surf-area-element {fig=n2-surface-area-element width=0.95}
Alan elemanı. Solda, parametre tanım kümesinde kenarları $\Delta u$ ve $\Delta v$ olan küçük bir dikdörtgen. Sağda, bu dikdörtgenin yüzeydeki görüntüsü: köşesi $\mathbf{r}(u_0, v_0)$ olan eğri bir parça ve teğet düzlemde $\Delta u \, \mathbf{r}_u$ ile $\Delta v \, \mathbf{r}_v$ üzerine kurulan paralelkenar. Paralelkenarın alanı $\lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, \Delta u \, \Delta v$ değeridir.
:::

$\mathbf{r}_u \times \mathbf{r}_v$ vektörel çarpımı yüzeye ortogonaldir de ve yönü yüzeye bir yüz verir. Bununla bir vektör alanının bir yüzeyden akısını tanımlarız: bir akışkanın birim zamanda yüzeyi geçen miktarı. Akı için bir yüz seçmek gerekir. Möbius şeridi gibi bazı yüzeylerde bu seçimin sürekli yapılamadığını göreceğiz. En sonda alanın ve akının parametrizasyona bağlı olmadığını, yalnızca yüzeye ve onun yüzüne bağlı olduğunu gösteririz.

Bu bölüm Bölüm 15'e hazırlık yapar. Stokes teoremi, bir rotasyonelin bir yüzeyden akısını, yüzeyin kenarı boyunca bir eğrisel integrale dönüştürür. Gauss teoremi ise kapalı bir yüzeyden akıyı, yüzeyin içindeki cisim üzerinde bir üç katlı integrale dönüştürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- grafikleri, küreleri, silindirleri, konileri, simitleri ve dönel yüzeyleri parametrize etmek ve bir parametrizasyonun regüler olup olmadığına karar vermek;
- parametrize bir yüzeyin $\mathbf{r}_u \times \mathbf{r}_v$ normal vektörünü ve teğet düzlemini hesaplamak;
- bir yüzeyin alanını hesaplamak ve içine çizilen çokyüzlülerin neden alanı tanımlamadığını açıklamak;
- fonksiyonların, ince bir kabuğun kütlesi ve kütle merkezi gibi yüzey integrallerini hesaplamak;
- bir yüzeyi yönlendirmek, bir vektör alanının ondan akısını hesaplamak ve Möbius şeridinin neden yönlendirilemediğini açıklamak;
- alanın ve akının parametrizasyona bağlı olmadığını ispatlamak.

## Ön koşullar

A1'den vektörel çarpımı, uzunluğunun bir paralelkenarın alanı olduğunu ve karma çarpımı bilmeniz gerekir (@def:cross-product, @prop:cross-rules, @prop:cross-orthogonal, @prop:triple-product). Bölüm 3'ten parametrize eğrileri ve uzunluklarını bilmeniz gerekir (@def:parametrized-curve, @thm:arc-length-integral). Bölüm 4 ve 5'ten kısmi türevleri, $C^1$ sınıfı fonksiyonları, bir grafiğin teğet düzlemini, zincir kuralını ve küresel koordinatları bilmeniz gerekir (@def:partial-derivative, @def:class-c1-rn, @def:tangent-plane, @thm:chain-rule-rn, @def:spherical-map).

Bölüm 10'dan bir bölge üzerinde integrali bilmeniz gerekir (@def:integral-over-region, @thm:fubini-region). Bölüm 11'den değişken değiştirme teoremini ve kutupsal koordinatları bilmeniz gerekir (@def:diffeomorphism, @thm:change-of-variables, @thm:polar-integral). Bölüm 12'den vektör alanlarını bilmeniz gerekir (@def:vector-field).
