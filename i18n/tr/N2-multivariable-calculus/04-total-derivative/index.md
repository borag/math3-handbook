---
title: Kısmi türevler ve tam türev
source: content/N2-multivariable-calculus/04-total-derivative/index.md
source_hash: "84f98928"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tek değişkenli bir fonksiyonun bir türevi vardır. Bu türev, grafiğinin eğimini veren tek bir sayıdır. İki değişkenli bir fonksiyonun grafiği bir yüzeydir ve bir yüzeyin her yönde bir eğimi vardır. Bu bölümde $\mathbb{R}^n$'den $\mathbb{R}^m$'ye giden bir dönüşüm için doğru türev kavramını bulacağız.

@fig:tot-tangent-plane içindeki resim, iki değişkenli bir fonksiyonun grafiğini ve bir noktanın yakınında ona en yakın olan düzlemi gösteriyor. Bu düzlem, fonksiyonun doğrusal yaklaşımının grafiğidir ve içindeki doğrusal dönüşüm, fonksiyonun o noktadaki türevidir.

::: figure fig:tot-tangent-plane {fig=n2-tangent-plane width=0.75}
$f(x, y) = 1.8 - x^2/2 - 0.4\,y^2$ fonksiyonunun grafiği ve $(0.4, -0.5)$ noktasının üstündeki noktada teğet düzlemi, yani $z = 1.62 - 0.4\,(x - 0.4) + 0.4\,(y + 0.5)$ düzlemi. Noktanın yakınında düzlem ile grafik birbirine yakındır, noktadan uzaklaştıkça ayrılırlar.
:::

İlk fikir, her seferinde tek bir eksen boyunca ilerlemektir. Bu, kısmi türevleri ve daha genel olarak yönlü türevleri verir. Bunları hesaplamak kolaydır ama söyledikleri azdır: bir fonksiyonun bir noktada bütün kısmi türevleri var olabilir ve fonksiyon yine de orada sıçrayabilir. Doğru kavram N1'den gelir. Orada $f'(a)$, $f(a) + f'(a)h$ ifadesini $f(a + h)$ için en iyi doğrusal yaklaşım yapan sayıdır. $\mathbb{R}^n$ üzerindeki bir dönüşüm için yaklaşımı koruruz ve sayının yerine bir doğrusal dönüşüm koyarız. Bu doğrusal dönüşüm tam türevdir. Matrisi kısmi türevlerin matrisidir. Değerleri $\mathbb{R}$ içinde olan bir fonksiyon için ise bu, gradyandır: en dik artış yönünü gösteren vektör.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kısmi türevleri, yönlü türevleri, gradyanları ve Jacobi matrislerini hesaplamak;
- kısmi türevlerin bir fonksiyonu neden türevlenebilir yapmadığını bir örnekle açıklamak;
- bir dönüşümün türevlenebilir olduğunu tanımdan ispatlamak ve sürekli kısmi türevlerin onu türevlenebilir yaptığı bilgisini kullanmak;
- bir fonksiyonun en dik artış yönünü ve bir grafiğin teğet düzlemini bulmak.

## Ön koşullar

N1'den türevi ve doğrusal yaklaşımını (@def:derivative, @prop:linear-approximation) ve ortalama değer teoremini (@thm:mean-value) bilmeniz gerekir. A1'den doğrusal dönüşümleri ve matrislerini (@def:linear-map, @thm:matrix-of-map) ve iç çarpımı (@def:dot-product) bilmeniz gerekir.

Bölüm 1'den normu, Cauchy-Schwarz eşitsizliğini ve operatör normunu (@def:euclidean-norm, @eq:rn-cauchy-schwarz, @def:operator-norm) bilmeniz gerekir. Bölüm 2'den $\mathbb{R}^n$ içinde açık kümeleri, limitleri ve sürekliliği (@def:open-set, @def:top-function-limit, @def:continuous-rn) bilmeniz gerekir.
