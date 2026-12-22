---
title: Alıştırmalar
source: content/D2-combinatorics/01-involutions/exercises.md
source_hash: "ca9f38f4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:invol-small-signed-sums {level=1}
Her işaretli kümenin elemanlarını sıralayarak işaretli toplamını bulun ve sonucu açıklayan bir işaret değiştiren involüsyon verin.

1. $[4]$ kümesinin alt kümeleri, işaret $(-1)^{\lvert S \rvert}$ olmak üzere.
2. 4'ün bileşimleri, yani 4'ü pozitif tam sayıların sıralı bir toplamı olarak yazma yolları, işaret $(-1)^{\text{parça sayısı}}$ olmak üzere.
3. $[3]$ kümesinin permütasyonları, işaret $\operatorname{sgn} \sigma$ olmak üzere.
:::

::: exercise exr:invol-toggle-five {level=1}
@prop:invol-alternating-binomial ispatındaki involüsyonu $n = 5$ ve $m = 2$ için çalıştırın. Çiftleri ve sabit noktaları sıralayın ve @eq:invol-alternating-binomial eşitliğini kontrol edin.
:::

::: exercise exr:invol-catalan-three {level=1}
Yarı uzunluğu 3 olan beş Dyck yolunu yazın. Her yol için, konturu o yol olan düzlem ağacını, @thm:invol-catalan-bijections içindeki madde 2'deki dönüşümün verdiği ikili ağacı ve madde 4'teki dönüşümün verdiği kesişmeyen bölüntüyü çizin.
:::

::: exercise exr:invol-binomial-squares {level=2}
İşaret değiştiren bir involüsyonla şunu ispatlayın:
$$ \sum_{k=0}^{n} (-1)^k \binom{n}{k}^2 = \begin{cases} (-1)^{n/2} \binom{n}{n/2} & \text{eğer } n \text{ çift sayı ise,} \\ 0 & \text{eğer } n \text{ tek sayı ise.} \end{cases} $$
$[n]$ kümesinin $\lvert S \rvert + \lvert T \rvert = n$ sağlayan $(S, T)$ alt küme çiftlerini ve $(-1)^{\lvert S \rvert}$ işaretini kullanın.
:::

::: exercise exr:invol-ternary-sum {level=2}
$\sum_{k=0}^{n} (-1)^k \binom{n}{k} 2^{n-k} = 1$ eşitliğini, $a$, $b$ ve $c$ harflerinden oluşan $n$ uzunluğundaki kelimeler üzerinde bir involüsyonla ispatlayın.
:::

::: exercise exr:invol-nc-dyck {level=2}
$\{1, 4\}, \{2, 3\}$ ve $\{1, 2, 5\}, \{3, 4\}$ kesişmeyen bölüntülerinin Dyck yollarını, @thm:invol-catalan-bijections içindeki madde 4'teki dönüşüme göre bulun. Yolu $UUUDDUDDUD$ olan kesişmeyen bölüntüyü bulun. Sonra bir kesişmeyen bölüntünün blok sayısının, yolundaki $UD$ tepelerinin sayısına eşit olduğunu ispatlayın.
:::

::: exercise exr:invol-narayana-count {level=2 compute=true}
Yarı uzunluğu $n$ olan ve $k$ tepesi bulunan Dyck yollarının sayısına $N(n, k)$ [Narayana sayısı]{.idx} denir. $N(n, k)$ sayısının, $[n]$ kümesinin $k$ bloklu kesişmeyen bölüntülerini ve $n$ ayrıtlı, $k$ yapraklı düzlem ağaçlarını da saydığını gösterin. $N(n, k) = \frac{1}{n}\binom{n}{k}\binom{n}{k-1}$ formülünü $n \le 4$ için elle, $n \le 10$ için bir programla kontrol edin.
:::

::: exercise exr:invol-fuss-catalan {level=2 compute=true}
$m \ge 2$ olsun. Devir lemmasını kullanarak, $(m-1)n + 1$ tane $+1$ adımı ve $n$ tane $-(m-1)$ adımı olan ve bütün kısmi toplamları pozitif olan kelimelerin sayısının şu olduğunu gösterin:
$$ \frac{1}{mn + 1} \binom{mn + 1}{n} = \frac{1}{(m-1)n + 1} \binom{mn}{n} . $$
$m = 3$ ve $n = 2$ için iyi kelimeleri sıralayın. $m = 2$ ne verir?
:::

::: exercise exr:invol-stirling-alternating {level=2}
$n \ge 1$ için $\sum_{k} (-1)^k k!\, S(n, k) = (-1)^n$ eşitliğini ispatlayın. Burada $S(n, k)$ bir ikinci tür Stirling sayısıdır. $[n]$ kümesinin sıralı küme bölüntülerini $(B_1, \dots, B_k)$ ve $(-1)^k$ işaretini kullanın ve $n$ elemanını taşıyın.
:::

::: exercise exr:invol-gm-table {level=2}
@sec:invol-garsia-milne kısmındaki örnekte, $\alpha$ dönüşümünün altı sabit noktasının her biri $a$ için $\Phi(a)$ değerini ve her birinin tur sayısını hesaplayın. Sonra $f$ dönüşümünü 5 modülünde 1 ekleyen dönüşümle değiştirin ve yeni tabloyu açıklayın.
:::

::: exercise exr:invol-ring-weights {level=3 lean=true}
$\iota$, sonlu bir $A$ kümesinin bir involüsyonu olsun ve $g: A \to R$, değişmeli bir halkaya giden, her $a \notin \operatorname{Fix} \iota$ için $g(\iota(a)) = -g(a)$ olan bir fonksiyon olsun. $\sum_{a \in A} g(a) = \sum_{a \in \operatorname{Fix} \iota} g(a)$ olduğunu ispatlayın. @thm:invol-signed-sum teoreminin ve ağırlıklı biçiminin neden bunun özel durumları olduğunu açıklayın.
:::

::: lean exr:invol-ring-weights
:::

::: exercise exr:invol-tournaments-small {level=3 compute=true}
1. $[3]$ üzerindeki 8 turnuvayı, işaretleri, ağırlıkları ve @thm:invol-vandermonde-tournaments içindeki involüsyona göre eşleriyle sıralayın ve sabit noktaların determinantın altı terimini verdiğini kontrol edin.
2. $[4]$ üzerinde puanları $(1, 1, 2, 2)$ olan bütün turnuvaları ve eşlerini bulun.
:::

::: exercise exr:invol-gm-general {level=3 lean=true}
@thm:invol-garsia-milne teoreminde $A$ ile $B$'nin rolleri değiştirilip $f^{-1}$ ile başlanan aynı sürecin $\Phi$'nin tersini hesapladığını gösterin. $f$, $\operatorname{Fix} \alpha$ kümesini $\operatorname{Fix} \beta$ kümesine gönderiyorsa $\operatorname{Fix} \alpha$ üzerinde $\Phi = f$ olduğunu gösterin.
:::

::: exercise exr:invol-rotation {level=3}
$T$, $n$ ayrıtlı bir düzlem ağacı olsun. Kökü çıkarın ve kök dışındaki her $v$ köşesini bir ikili ağacın düğümü yapın. Düğümün sol çocuğu $v$'nin ilk çocuğu, sağ çocuğu ise $v$'nin sağındaki ilk kardeşi olsun. Bunun $n$ düğümlü ikili ağaçlar üzerine bir eşleme olduğunu ve @thm:invol-catalan-bijections içindeki madde 1'deki dönüşümün ardından madde 2'deki dönüşümün uygulanmasına eşit olduğunu ispatlayın.
:::

::: exercise exr:invol-narayana-proof {level=4 source=stanley2015}
@exr:invol-narayana-count alıştırmasındaki Narayana sayıları formülünü ispatlayın.
:::

::: exercise exr:invol-kreweras {level=4 source=kreweras1972}
$1, 1', 2, 2', \dots, n, n'$ noktalarını bu sırayla bir çember üzerine koyun. $[n]$ kümesinin bir $\pi$ kesişmeyen bölüntüsü için $K(\pi)$, $\{1', \dots, n'\}$ kümesinin, $\pi$'nin blokları ile kendi bloklarının birlikte $2n$ noktanın tamamının kesişmeyen bir bölüntüsünü oluşturduğu en kaba bölüntüsü olsun. $K$'nin $[n]$ kümesinin kesişmeyen bölüntülerinden yine bu bölüntülere bir eşleme olduğunu, $\pi$ ile $K(\pi)$'nin birlikte $n + 1$ blok içerdiğini ve $N(n, k) = N(n, n + 1 - k)$ olduğunu ispatlayın.
:::

::: exercise exr:invol-cayley-hamilton {level=4 source=straubing1983}
$p_A$, $n \times n$ boyutlu bir $A$ matrisinin karakteristik polinomu olsun. Cayley-Hamilton teoremini işaret değiştiren bir involüsyonla ispatlayın: $p_A(A)$ matrisinin her elemanını ağırlıklı kombinatoryal nesnelerin işaretli toplamı olarak yazın ve hepsini götürün.
:::
