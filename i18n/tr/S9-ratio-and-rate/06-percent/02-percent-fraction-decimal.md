---
title: Yüzde, kesir ve ondalık gösterim
source: content/S9-ratio-and-rate/06-percent/02-percent-fraction-decimal.md
source_hash: "e73d61b8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yüzde, kesir ve ondalık gösterim, bir bütünün bir parçasını yazmanın üç yoludur. Bir kekin dörtte üçü, kekin %75'i ve kekin 0.75'i aynı miktarda kektir.

## Bir biçimden diğerine

$\%p$ yüzdesi $p : 100$ oranıdır, bu yüzden bütünün bir parçası olarak $\tfrac{p}{100}$ kesridir.

::: proposition prop:pct-fraction (Kesir ve ondalık gösterim olarak yüzde)
$\%p$ yüzdesi bütünün $\tfrac{p}{100}$ kesridir ve ondalık gösterimi $p \div 100$'dür. Bütünün $q$ kesri olan bir parça, bütünün $\%(q \times 100)$'üdür.
:::

::: proof
Parça bütünün $\%p$'sidir, bu yüzden parça ile bütün $p : 100$ oranındadır. @prop:rat-part-to-whole uyarınca parçayı $p$ eşit kutu, geri kalanı $100 - p$ kutu olarak düşünün. Bütün $p + (100 - p) = 100$ kutudur, dolayısıyla parça bütünün $\tfrac{p}{100}$ kesridir. Paydası 100 olan bir kesir, $p \div 100$ ondalık gösterimidir. İkinci iddia için parça, bütünün $q = \tfrac{q \times 100}{100}$ kesridir. Birinci iddiaya göre bu, $\%(q \times 100)$ eder.
:::

Böylece %75, $\tfrac{75}{100} = \tfrac{3}{4}$ ve 0.75 olur. Öbür yönde, $\tfrac{2}{5}$ kesri $\%(\tfrac{2}{5} \times 100) = \%40$ eder, 0.08 ise $\%(0.08 \times 100) = \%8$ eder. @fig:pct-three-forms üç biçimi tek bir şeritte gösteriyor.

::: figure fig:pct-three-forms {fig=s9-pct-three-forms width=1}
Bütün için tek bir şerit; yüzdeler üstte, ondalık gösterimler altta. Boyalı parça şeridin %75'idir. Aynı zamanda şeridin 0.75'idir ve 4 eşit parçadan 3'üdür, yani şeridin $\tfrac{3}{4}$'üdür.
:::

Bir yüzdeyi ondalık gösterime çevirmek için 100'e bölün: rakamları noktanın sağına doğru iki basamak kaydırın. Böylece %37, 0.37; %5, 0.05; %120 ise 1.2 olur. Bir ondalık gösterimi yüzdeye çevirmek için 100 ile çarpın: 0.6, %60; 0.025 ise %2.5 eder.

## Temel yüzdeler

Bazı yüzdeler o kadar sık karşımıza çıkar ki kesirlerini bilmelisiniz. @fig:pct-fractions bunlardan üçünü gösteriyor.

::: figure fig:pct-fractions {fig=s9-pct-fractions width=1}
Yüzlük karede üç kesir. (a) Karenin yarısı 50 hücredir, yani $\tfrac{1}{2} = \%50$. (b) Dörtte bir 25 hücredir, yani $\tfrac{1}{4} = \%25$. (c) Onda bir 10 hücredir, yani $\tfrac{1}{10} = \%10$.
:::

| Yüzde | Kesir | Ondalık gösterim |
| --- | --- | --- |
| %1 | $\tfrac{1}{100}$ | 0.01 |
| %5 | $\tfrac{1}{20}$ | 0.05 |
| %10 | $\tfrac{1}{10}$ | 0.1 |
| %20 | $\tfrac{1}{5}$ | 0.2 |
| %25 | $\tfrac{1}{4}$ | 0.25 |
| %50 | $\tfrac{1}{2}$ | 0.5 |
| %75 | $\tfrac{3}{4}$ | 0.75 |
| %100 | 1 | 1 |

Bazı kesirlerin yüzdesi bir doğal sayı olmaz. Üçte bir, $\%(\tfrac{1}{3} \times 100) = \%33\tfrac{1}{3}$ eder, üçte iki ise $\%66\tfrac{2}{3}$ eder. Onda birler basamağına yuvarlamak yeterliyse bunları %33.3 ve %66.7 olarak yazabilirsiniz.

::: example ex:pct-convert (Üç biçim)
$\tfrac{7}{20}$ kesrini yüzde ve ondalık gösterim olarak yazın. %64'ü en sade biçimde kesir olarak yazın.

$\tfrac{7}{20} = \tfrac{7 \times 5}{20 \times 5} = \tfrac{35}{100}$, yani %35 ve 0.35 eder. Şimdi %64, $\tfrac{64}{100}$'tür. Payı ve paydayı 4'e bölün: $\tfrac{16}{25}$ bulursunuz.
:::

## 100'ün üstü ve 1'in altı

Bir yüzde 100'den büyük olabilir. O zaman yüzde, bir parçayı bütünüyle karşılaştırmaz. İki niceliği karşılaştırır ve birincisi ikincisinden büyüktür. Örneğin bir ağaç 2 m boyundaydı ve şimdi 2.6 m boyunda. Yeni boyu, eski boyunun %130'udur, çünkü $2.6 : 2$ oranı $130 : 100$ oranıyla aynıdır. @fig:pct-over içindeki resim %130'u, dolu bir yüzlük kare ve ikinci bir karenin 30 hücresi olarak gösteriyor.

::: figure fig:pct-over {fig=s9-pct-over width=1}
100'ün üstünde bir yüzde. (a) Tam bir kare %100'dür. (b) 30 hücresi boyalı ikinci bir kare %30 fazladır. Birlikte %130 eder, yani $\tfrac{130}{100} = 1.3$ kesri.
:::

Bir yüzde 1'den de küçük olabilir. O zaman parça, yüzlük karenin bir hücresinden küçüktür. Örneğin %0.5, %1'in yarısıdır; bu da bütünün $\tfrac{0.5}{100} = \tfrac{1}{200}$'i, yani 0.005'idir.

::: pitfall pit:pct-half-percent (%0.5, %50 değildir)
Leo, bir kutudaki yumurtaların %0.5'inin kırık olduğunu okuyor ve yumurtaların yarısının kırık olduğunu sanıyor. Bu yanlıştır. Yumurtaların yarısı %50'dir. %0.5, %1'in yarısıdır, yani her 200 yumurtadan 1'idir. %0.5, %1'den küçüktür. Bütünün 0.5'i değildir.
:::

::: check chk:pct-forms
1. %45'i ondalık gösterim olarak ve en sade biçimde kesir olarak yazın.
2. $\tfrac{3}{8}$ ve 0.07'yi yüzde olarak yazın.
3. Bir bitki 40 cm boyundaydı ve şimdi 50 cm boyunda. Yeni boyu, eski boyunun yüzde kaçıdır?
4. %0.2'yi ondalık gösterim olarak yazın.
:::
