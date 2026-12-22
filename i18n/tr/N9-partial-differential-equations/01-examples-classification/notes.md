---
title: "Notlar"
source: content/N9-partial-differential-equations/01-examples-classification/notes.md
source_hash: "c3c2e83e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Kısmi diferansiyel denklemler matematiğe titreşen telle girdi. D'Alembert, dalga denklemini ve onun ilerleyen iki dalga olarak çözümünü, Berlin Akademisi'nin 1747 yılına ait bir incelemesinde buldu [@dalembert1747]. Fourier, 1822 tarihli kitabında ısı denklemini ısının dengesinden ve akı için kendi yasasından türetti ve trigonometrik serilerle çözdü [@fourier1822].

Cauchy 1842'de bazı analitik problemlerin analitik çözümleri olduğunu majorantlarla ispatladı [@cauchy1842]. Weierstrass'ın bir öğrencisi olan Kovalevskaya genel teoremi bağımsız olarak buldu. Onu 1875'te doktora çalışmasının bir parçası olarak yayımladı [@kovalevskaya1875]. Makale, @prop:pcl-heat-diverges önermesindeki gibi, formal serinin ıraksayabildiğini ısı denklemiyle gösterir. Demek ki yüzey karakteristik olmamalıdır. Cooke'un kitabı onun makalelerini izler [@cooke1984].

Hadamard 1902'de fiziğin hangi problemlerinin tek bir çözümü olduğunu sordu [@hadamard1902]. Yale'deki dersleri, @prop:pcl-hadamard önermesinin örneğini ve $2$. mertebeden denklemler için karakteristikler teorisini içerir [@hadamard1923]. Lewy'nin 1957 tarihli denklemi, pürüzsüz doğrusal denklemlerin yerel çözümleri olmasını beklemiş olan uzmanları şaşırttı [@lewy1957].

## Buradan nereye

Bölüm 2, $1$. mertebeden denklemleri karakteristik eğrileriyle çözer. Bölüm 3 ve 4 Laplace denklemini, Bölüm 5 ısı denklemini, Bölüm 6 dalga denklemini ele alır ve her biri problemlerinin iyi konulmuş olduğunu ispatlar. Bölüm 11 sembole döner: Fourier dönüşümü, sabit katsayılı bir diferansiyel operatörü bir polinomla çarpmaya dönüştürür.

## Başka kitaplar

[@strauss2008, Bölüm 1] model denklemleri fizikten türetir ve iyi konulmuş problemlerle ve tiplerle tanıştırır. [@evans2010, Bölüm 1] önemli denklemlerin kısa bir listesidir ve aynı kitapta Kısım 4.6 doğrusal olmayan Cauchy-Kovalevskaya teoremini majorantlarla ispatlar. [@john1982, Bölüm 1-3] karakteristikleri, kanonik biçimleri ve Holmgren teoremini ele alır. [@isakov2017], iyi konulmuş olmayan problemler üzerine bir araştırma kitabıdır.

Mathlib'de bir denklemin tipinin tanımı yoktur. Laplace operatörü `InnerProductSpace.laplacian` olarak vardır. Cauchy kestirimleri `Complex.norm_iteratedDeriv_le_of_forall_mem_sphere_norm_le`'dir [@mathlib2026]. Cauchy-Kovalevskaya teoremi Mathlib'de yoktur.
