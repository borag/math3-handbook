---
title: Sınırlı değişim ve Riemann-Stieltjes integrali
source: content/N3-real-analysis/12-bounded-variation/index.md
source_hash: "81dd63cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fonksiyonun grafiği yukarı ve aşağı doğru ne kadar yol alır? @fig:bv-opening içindeki fonksiyonun grafiği toplam $3.79$ yükselir ve $2.29$ alçalır, yani dikey doğrultuda $6.08$ yol alır. Bu sayı fonksiyonun toplam değişimidir. Monoton fonksiyonlar, Lipschitz fonksiyonları ve bunların farkları için sonludur. $0$ yakınındaki $x \sin(1/x)$ gibi bazı sürekli fonksiyonlar için ise sonsuzdur.

::: figure fig:bv-opening {fig=n3-bv-opening width=0.85}
$[0, 3]$ üzerinde $f(x) = \sin(\pi x) + x/2$ fonksiyonu. İki aralıkta $1.26$ ve $2.53$ kadar yükselir, iki aralıkta $1.53$ ve $0.76$ kadar alçalır. Sağdaki çubuk yükselmeleri ve alçalmaları üst üste dizer. Toplamları olan $6.08$, $f$ fonksiyonunun toplam değişimidir. Yükselmelerden alçalmalar çıkarılınca $f(3) - f(0) = 1.5$ bulunur.
:::

Toplam değişimi sonlu olan fonksiyonlar, sınırlı değişimli fonksiyonlardır. Camille Jordan, bu fonksiyonların tam da iki artan fonksiyonun farkları olduğunu buldu. Bu yüzden monoton fonksiyonların özelliklerini paylaşırlar: her yerde tek yönlü limitleri vardır ve en çok sayılabilir sayıda sıçraması vardır. Yine de bir monoton fonksiyon tuhaf olabilir. Cantor fonksiyonu $0$'dan $1$'e artar ve süreklidir, ama toplam uzunluğu $1$ olan aralıklarda sabittir.

Bölümün ikinci yarısında bu tür fonksiyonlara göre integral alınır. Bir Riemann-Stieltjes integrali $\int f \, d\alpha$, bir bölüntünün her $[x_{i-1}, x_i]$ parçasını uzunluk yerine $\alpha(x_i) - \alpha(x_{i-1})$ artışıyla ağırlıklandırır. Basamak fonksiyonu olan bir $\alpha$ integrali sonlu bir toplama, pürüzsüz bir $\alpha$ ise $\int f \alpha' \, dx$ integraline dönüştürür. Böylece toplamlar ve integraller tek bir kavramın iki durumu olur. İntegral, sürekli $f$ için ve sınırlı değişimli $\alpha$ için vardır. Abel'in kısmi toplama formülünü içeren bir kısmi integrasyon formülünü sağlar. Bölüm, Frigyes Riesz'in bir teoremiyle biter: $C[a, b]$ üzerindeki her sınırlı doğrusal fonksiyonel, sınırlı değişimli bir fonksiyona göre alınan bir integraldir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun toplam değişimini hesaplamak ve fonksiyonun sınırlı değişimli olup olmadığına karar vermek;
- sınırlı değişimli bir fonksiyonu iki artan fonksiyonun farkı olarak yazmak, artan bir fonksiyonu sıçramalarına ve sürekli kısmına ayırmak;
- Cantor fonksiyonunu tanımlamak ve onun neden sürekli ve artan olduğunu, ama $[0, 1]$ aralığının büyük bölümünde sabit olduğunu açıklamak;
- basamak ve pürüzsüz integratörlerle Riemann-Stieltjes integrallerini hesaplamak ve sürekli fonksiyonlar ile sınırlı değişimli integratörler için var olduklarını ispatlamak;
- serileri toplamak ve ikinci ortalama değer teoremini ispatlamak için Riemann-Stieltjes integrallerinde kısmi integrasyonu kullanmak;
- $C[a, b]$ üzerindeki pozitif bir doğrusal fonksiyoneli bir Riemann-Stieltjes integrali olarak göstermek.

## Ön koşullar

N1'den bölüntüleri, alt ve üst toplamları, Riemann toplamlarını ve Riemann integralini (@def:ri-partition, @def:lower-sum, @def:upper-sum, @def:riemann-sum, @def:mesh, @def:riemann-integrable, @thm:riemann-sums-converge, @thm:integral-properties) ve monoton fonksiyonların tek yönlü limitlerini (@prop:cont-monotone-one-sided, @prop:monotone-discontinuities-countable) bilmeniz gerekir. Ortalama değer teoremini (@thm:mean-value) ve analizin temel teoremini (@thm:ftc-second) de bilmeniz gerekir. Önceki bölümlerden kompakt kümeler üzerinde düzgün sürekliliği (@thm:mcont-heine-cantor), Lipschitz dönüşümlerini (@def:mcont-lipschitz) ve Cantor kümesini (@def:cpt-cantor-set) bilmeniz gerekir. Ayrıca maksimum normuyla $C[a, b]$ uzayını (@cor:cmpl-continuous-functions), sınırlı doğrusal dönüşümleri (@def:nsp-bounded-operator, @def:nsp-operator-norm) ve büzülme ilkesini (@thm:cmap-banach) bilmeniz gerekir.
