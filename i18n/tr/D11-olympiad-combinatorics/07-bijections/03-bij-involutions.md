---
title: İnvolüsyonlar
source: content/D11-olympiad-combinatorics/07-bijections/03-bij-involutions.md
source_hash: "d5122b6e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir eşleme, iki sayımın eşit olduğunu ispatlar. $1 - 4 + 6$ gibi alterne bir toplam, sayımların farkıdır. Pozitif ve negatif terimler arasındaki bir eşleme, terimlerin çoğunu götürür. Geriye kalan, toplamın değeridir. D1 Bölüm 1 bu fikri bir kez kullandı: 1 elemanını ekleyip çıkarmak, $[n]$ kümesinin eleman sayısı çift olan alt kümelerini eleman sayısı tek olanlarla eşler, böylece $\sum_k (-1)^k \binom{n}{k} = 0$ olur (@prop:cnt-even-odd). Bu kısım, bu fikri genel bir yönteme dönüştürür.

## İşaret değiştiren involüsyonlar

$X$ sonlu bir küme olsun ve her $x \in X$ elemanına $+1$ ya da $-1$ olan bir $\varepsilon(x)$ işareti verin. $X$'in bir involüsyonu, her $x$ için $\varphi(\varphi(x)) = x$ olan bir $\varphi \colon X \to X$ dönüşümüdür. $\varphi$'nin bir sabit noktası, $\varphi(x) = x$ olan bir $x$ elemanıdır.

::: lemma lem:bij-involution (İşaret değiştiren involüsyonlar)
$\varphi$, sonlu ve işaretli bir $X$ kümesinin bir involüsyonu olsun ve $\varphi(x) \ne x$ olduğunda her zaman $\varepsilon(\varphi(x)) = -\varepsilon(x)$ olsun. O zaman
$$ \sum_{x \in X} \varepsilon(x) = \sum_{x \in X, \ \varphi(x) = x} \varepsilon(x) . $$ {#eq:bij-involution}
:::

::: proof
$\varphi(x) \ne x$ olan bir $x$ elemanı alın ve $y = \varphi(x)$ deyin. O zaman $\varphi(y) = x \ne y$ olur, yani $y$ de bir sabit nokta değildir ve $\varphi$, $\{x, y\}$ kümesini kendisine gönderir. Böylece sabit nokta olmayan elemanlar, iki farklı elemandan oluşan ayrık $\{x, \varphi(x)\}$ ikililerine ayrılır. Bir ikilinin iki elemanının işaretleri zıttır, bu yüzden her ikili toplama 0 ekler. Yalnızca sabit noktalar kalır.
:::

::: lean lem:bij-involution
:::

Uygulamada involüsyon, bir nesnenin küçük bir özelliğini değiştirir ve işaret, bir büyüklüğün paritesini kaydeder. Asıl iş, özelliği öyle seçmektir ki değişiklik, sayabileceğimiz küçük bir nesne kümesi dışında her zaman yapılabilsin.

::: example ex:bij-partial-alternating (Kısmi alterne toplamlar)
D1 Bölüm 3'teki özdeşliği (@prop:bin-partial-alternating) yeniden ispatlayalım: $n \ge 1$ ve $m \ge 0$ için
$$ \sum_{k=0}^{m} (-1)^k \binom{n}{k} = (-1)^m \binom{n - 1}{m} . $$
$X$, $[n]$ kümesinin en çok $m$ elemanlı $S$ alt kümelerinin kümesi olsun ve $S$'nin işareti $(-1)^{\lvert S \rvert}$ olsun. O zaman sol taraf $\sum_{S \in X} \varepsilon(S)$ olur. $\varphi$, sonuç hâlâ $X$ içindeyse D1'deki gibi 1 elemanını eklesin ya da çıkarsın. Bu işlemin $X$'in dışına çıkardığı tek kümeler, 1'i içermeyen $m$ elemanlı kümelerdir, çünkü 1'i eklemek $m + 1$ eleman verir. Bu kümelerde $\varphi(S) = S$ olsun. Bu işlem büyüklüğü bir değiştirir, bu yüzden işareti de değiştirir. $\binom{n-1}{m}$ sabit nokta vardır ve her birinin işareti $(-1)^m$'dir. @eq:bij-involution özdeşliği verir. @fig:bij-involution, $n = 4$ ve $m = 2$ durumunu gösteriyor.
:::

::: figure fig:bij-involution {fig=d11-bij-involution}
$\{1, 2, 3, 4\}$ kümesinin en çok iki elemanlı alt kümeleri, büyüklüğe göre satırlarda ve $+$, $-$, $+$ işaretleriyle. Her çizgi, bir kümeyi, 1'i ekleyip çıkarmanın verdiği kümeye bağlar. Gölgeli üç kümenin eşi yoktur, çünkü 1'i eklemek üç eleman verirdi. Böylece $1 - 4 + 6 = 3 = \binom{3}{2}$.
:::

## İçerme ve dışlama

D1 Bölüm 5'teki içerme ve dışlama ilkesi (@thm:inclusion-exclusion) alterne bir toplamdır ve bir involüsyon onu birkaç satırda ispatlar. Gösterimi hatırlayın: $A_1, \dots, A_n$, sonlu bir $U$ kümesinin alt kümeleridir ve $A_J$, her $j \in J$ için $A_j$ içinde bulunan $U$ elemanlarının kümesidir. $A_\varnothing = U$ alınır.

::: proof (@thm:inclusion-exclusion için ikinci bir ispat)
$X$, $J \subseteq [n]$ ve $u \in A_J$ olan $(u, J)$ ikililerinin kümesi olsun ve $(u, J)$'nin işareti $(-1)^{\lvert J \rvert}$ olsun. Sabit bir $J$ için $\lvert A_J \rvert$ ikili vardır, bu yüzden $\sum_{X} \varepsilon = \sum_J (-1)^{\lvert J \rvert} \lvert A_J \rvert$ olur. Bu, @eq:ie-general eşitliğinin sağ tarafıdır.

Şimdi $\varphi$'yi tanımlayalım. $u$ bazı $A_i$ kümelerinin içindeyse $i$, böyle indislerin en küçüğü olsun ve $\varphi(u, J) = (u, J \triangle \{i\})$ olsun. Bu, $i$'nin $J$'ye konduğu ya da $J$'den çıkarıldığı ikilidir. $u \in A_i$ olduğundan $u$ hâlâ $A_{J \triangle \{i\}}$ içindedir ve en küçük $i$ indisi yeni ikili için de aynıdır, bu yüzden $\varphi$ bir involüsyondur. $\lvert J \rvert$ sayısını bir değiştirir, dolayısıyla işareti değiştirir. $u$ hiçbir $A_i$ içinde değilse $\varphi(u, J) = (u, J)$ olsun. $u \in A_J$ olduğundan bu durumda $J = \varnothing$ olur. Böylece sabit noktalar, $u$ hiçbir $A_i$ içinde olmayan $(u, \varnothing)$ ikilileridir ve her birinin işareti $+1$'dir. @lem:bij-involution gereğince işaretli toplam, bu elemanların sayısıdır.
:::

Düzensiz sıralamalar için $U$, $[n]$ kümesinin permütasyonlarının kümesi olsun ve $A_i$, $i$'yi sabit bırakan permütasyonların kümesi olsun. $k$ elemanlı bir $J$ kümesinin bütün elemanlarını sabit bırakan bir permütasyon, diğer $n - k$ elemanın bir permütasyonudur, bu yüzden $\lvert A_J \rvert = (n - k)!$ olur. İspat, $J$'nin $\sigma$'nın sabit noktalarından oluşan bir küme olduğu $(\sigma, J)$ ikilileri hakkında bir ifadeye dönüşür: involüsyon, $\sigma$'nın en küçük sabit noktasını $J$'ye koyar ya da çıkarır. İnvolüsyonun sabit noktaları düzensiz sıralamalardır ve şu eşitlik elde edilir:
$$ D_n = \sum_{k=0}^{n} (-1)^k \binom{n}{k} (n - k)! = n! \sum_{k=0}^{n} \frac{(-1)^k}{k!} , $$
bu da @thm:derangement-count formülüdür.

## Eşleme ile bir indirgeme bağıntısı

Düzensiz sıralamalar, önceki iki terimi içeren bir indirgeme bağıntısını da sağlar ve bunun eşleme yoluyla doğrudan bir ispatı vardır. $D_0 = 1$ ve $D_1 = 0$ olduğunu hatırlayın.

::: proposition prop:bij-derangement-recurrence (Düzensiz sıralamalar için bir indirgeme bağıntısı)
$n \ge 2$ için
$$ D_n = (n - 1) \bigl( D_{n-1} + D_{n-2} \bigr) . $$
:::

::: proof
$\sigma$, $[n]$ kümesinin bir düzensiz sıralaması olsun ve $j = \sigma(n)$ olsun. O zaman $j \ne n$ olur, yani $j$ için $n - 1$ seçenek vardır. Her $j$ için $\sigma(n) = j$ olan $D_{n-1} + D_{n-2}$ düzensiz sıralama olduğunu gösteriyoruz. Bunları $\sigma(j)$ değerine göre iki türe ayırırız.

Birinci tür: $\sigma(j) = n$. O zaman $(j \, n)$, $\sigma$'nın bir devridir ve $\sigma$'nın diğer $n - 2$ elemana kısıtlaması bu elemanların bir düzensiz sıralamasıdır. Tersine, $[n] \setminus \{j, n\}$ kümesinin bir düzensiz sıralaması ile $(j \, n)$ devri birlikte bu türden bir düzensiz sıralamadır. Bu yüzden bunlardan $D_{n-2}$ tane vardır.

İkinci tür: $\sigma(j) \ne n$. $n$'yi devrinden çıkarın: $i \ne \sigma^{-1}(n)$ için $\tau(i) = \sigma(i)$ ve $\tau(\sigma^{-1}(n)) = j$ olsun. $n$'nin devrinin uzunluğu en az 3'tür, bu yüzden $\tau$, $[n - 1]$ kümesinin bir düzensiz sıralamasıdır. Tersine, $[n - 1]$ kümesinin bir $\tau$ düzensiz sıralamasından $\sigma$'yı geri elde ederiz: $n$'yi $j$'nin devrine, hemen $j$'den önce koyarız. $\sigma(\tau^{-1}(j)) = n$, $\sigma(n) = j$ ve diğer $i$ için $\sigma(i) = \tau(i)$ olur. O zaman $\sigma(j) = \tau(j) \ne n$ olur, yani $\sigma$ ikinci türdendir ve iki dönüşüm birbirinin tersidir. Bu yüzden bu türden $D_{n-1}$ düzensiz sıralama vardır.
:::

::: lean prop:bij-derangement-recurrence
:::

Örneğin $D_2 = 1 \cdot (0 + 1) = 1$, $D_3 = 2 \cdot (1 + 0) = 2$ ve $D_4 = 3 \cdot (2 + 1) = 9$. D1'deki indirgeme bağıntısı bundan çıkar. İki taraftan $n D_{n-1}$ çıkarın:
$$ D_n - n D_{n-1} = -\bigl( D_{n-1} - (n - 1) D_{n-2} \bigr) . $$
Böylece $D_n - n D_{n-1}$ farkı her adımda işaret değiştirir ve büyüklüğünü korur. Fark $D_1 - D_0 = -1$ ile başlar, bu yüzden $D_n = n D_{n-1} + (-1)^n$ olur. Bu, @prop:ie-derangement-step önermesidir. Eşleme ayrıca bir permütasyonun işaretini de izler ve @exr:bij-even-derangements bunu, çift ve tek düzensiz sıralamaları karşılaştırmak için kullanır.

::: check chk:bij-involutions
1. @ex:bij-partial-alternating özdeşliğini $n = 5$ ve $m = 2$ için kontrol edin ve eşi olmayan kümeleri söyleyin.
2. $n = 3$ için düzensiz sıralamalardaki involüsyonda (özdeşlik, $\{2, 3\}$) ikilisinin eşi nedir? Hangi ikililer sabittir?
3. $[4]$ kümesinin 9 düzensiz sıralamasını, @prop:bij-derangement-recurrence ispatındaki iki türe göre ayırın.
:::
