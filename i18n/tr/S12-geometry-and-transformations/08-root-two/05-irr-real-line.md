---
title: Gerçek sayı doğrusu
source: content/S12-geometry-and-transformations/08-root-two/05-irr-real-line.md
source_hash: "69d955b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sqrt{2}$ sayısının bir kesir olmadığını biliyoruz. Ama o bir uzunluktur: kenarı 1 olan bir karenin köşegenidir. Bu yüzden sayı doğrusunda bir yeri vardır ve bu yeri bir pergelle bulabiliriz.

::: algorithm alg:irr-compass (2'nin karekökünü sayı doğrusuna yerleştirin)
1. Sayı doğrusunu çizin ve 0 ile 1 arasındaki doğru parçasının üzerine kenarı 1 olan bir kare çizin.
2. Pergelin iğnesini 0'a koyun ve pergeli karenin karşı köşesine kadar açın. Bu açıklık köşegendir, yani $\sqrt{2}$.
3. Pergeli sayı doğrusuna doğru döndürün. Pergel doğruyu $\sqrt{2}$ noktasında keser.
:::

@fig:irr-compass içindeki (a) resmi adımları gösteriyor. Bu, Bölüm 3'teki gibi bir [[ruler-compass-construction|cetvel ve pergelle çizim]]dir. (b) kısmı $\pi$ sayısını doğruya başka bir yolla yerleştirir: çapı 1 olan bir tekerlek bir tam dönüş yapar.

::: figure fig:irr-compass {fig=s12-irr-compass width=0.95}
(a) 0 ile 1 arasındaki doğru parçası üzerindeki birim karenin köşegeni sayı doğrusuna döndürülür ve $\sqrt{2}$ noktasını işaretler. (b) Çapı 1 olan bir tekerlek 0'dan başlayarak bir tam dönüş yapar ve çevresindeki başlangıç noktası $\pi$ noktasına iner.
:::

## Her yerde kesir var, ama her yerde değil

Birbirinden farklı iki kesrin arasında her zaman üçüncü bir kesir vardır: ortalamaları ikisinin arasındadır. $\frac{7}{5}$ ile $\frac{3}{2}$ arasında $\frac{29}{20}$, $\frac{7}{5}$ ile $\frac{29}{20}$ arasında $\frac{57}{40}$ vardır ve böyle sürer. Bu yüzden kesirler doğrunun her parçasında birbirine yakındır. @fig:irr-closer, @sec:irr-search içindeki kesirleri $\sqrt{2}$ yakınında gösteriyor. Kesirler soldan ve sağdan gittikçe yaklaşır, ama hiçbiri $\sqrt{2}$ üzerine düşmez.

::: figure fig:irr-closer {fig=s12-irr-closer width=0.9}
Üstteki doğru 1.3'ten 1.55'e gider. $\frac{7}{5}$ kesri $\sqrt{2}$'nin solundadır, $\frac{10}{7}$ ve $\frac{3}{2}$ ise sağındadır. Alttaki doğru 1.413 ile 1.417 arasındaki parçayı büyütür. $\frac{41}{29}$ kesri solda, $\frac{99}{70}$ ve $\frac{17}{12}$ ise sağdadır. Hiçbir kesir $\sqrt{2}$'nin kendisinde değildir.
:::

Böylece, her küçük aralıkta bir kesir olsa bile, kesirler doğruda boşluklar bırakır. $\sqrt{2}$ noktası böyle bir boşluktadır. $\sqrt{3}$, $1 + \sqrt{2}$ ve $\pi$ da öyledir. Boşluklar kesirlerden çok daha fazladır, ama bunun ispatı sonraki bir kitaba aittir.

## Bitmeyen ve tekrar etmeyen ondalık gösterimler

Bir kesrin ondalık gösterimi, $0.25$ ve $0.333\ldots$ gibi, ya sona erer ya da tekrar eder. Sona eren ya da tekrar eden her ondalık gösterim de bir kesirdir. Bu yüzden bir irrasyonel sayının ondalık gösterimi hiç bitmez ve hiç tekrar etmez. Örneğin $\sqrt{2} = 1.41421356\ldots$ ya da $0.101001000100001\ldots$ İkinci sayıda her seferinde bir artan sıfır blokları vardır.

Sayı doğrusunun her noktasının bir ondalık gösterimi vardır: @sec:sqr-between içindeki sıkıştırma yöntemi rakamlarını birbiri ardına bulur. Rakamları sona eren, tekrar eden ya da ikisini de yapmayan her ondalık gösterim de doğrunun bir noktasını adlandırır. Böylece sayıların bütün ailesi ortaya çıkar.

::: definition def:irr-real (Gerçek sayı)
Ondalık gösterimi sona eren, tekrar eden ya da tekrar etmeden sonsuza kadar giden bir sayıya **gerçek sayı** denir. Gerçek sayılar tam olarak sayı doğrusunun noktalarıdır. Bir gerçek sayı rasyoneldir ya da irrasyoneldir, ikisi birden olamaz.
:::

@fig:irr-families sayı ailelerini gösteriyor. Doğal sayılar tam sayıların içindedir, tam sayılar rasyonel sayıların içindedir ve rasyonel sayılarla irrasyonel sayılar birlikte gerçek sayıları oluşturur.

::: figure fig:irr-families {fig=s12-irr-families width=0.8}
Gerçek sayılar iki parçadır. Rasyonel sayılar tam sayıları, tam sayılar da doğal sayıları içerir. $\sqrt{2}$ ve $\pi$ gibi irrasyonel sayılar rasyonel sayıların dışındadır.
:::

::: example ex:irr-sort (Sayıları sınıflandırın)
$0.25 = \frac{1}{4}$, $\sqrt{9} = 3$, $\frac{1}{3} = 0.333\ldots$ ve $-5$ sayıları rasyoneldir. $\sqrt{2}$, $\sqrt{40}$, $1 + \sqrt{2}$ ve $\pi$ sayıları irrasyoneldir. Sekizi de gerçek sayıdır.
:::

::: check chk:irr-real-line
1. $\sqrt{2}$ sayısını bir pergelle sayı doğrusuna nasıl yerleştireceğinizi anlatın. $-\sqrt{2}$ nereye gider?
2. $\frac{41}{29}$ ile $\frac{3}{2}$ arasında bir kesir bulun.
3. Rasyonel ve irrasyonel olarak ayırın: $0.75$, $\sqrt{16}$, $\sqrt{17}$, $0.\overline{12}$, $2\pi$.
:::
