---
title: Bir noktanın bir doğruya uzaklığı
source: content/S23-vectors-and-complex-numbers/04-lines/04-distance.md
source_hash: "08d5c4e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir gölde $P$ noktasında bulunan bir yüzücü, düz bir kıyıya olabildiğince çabuk ulaşmak istiyor. Kıyının hangi noktası en yakındır? Cevabı geometriden biliyorsunuz: kıyıya dik olarak yüzmek gerekir. Bu kısımda o noktayı vektörlerle buluyoruz ve uzaklık için bir formül veriyoruz. Sonra açılıştaki gemiyle ilgili soruları cevaplıyoruz.

## Bir doğrunun en yakın noktası

Bir noktanın [bir doğruya uzaklığı]{.idx sub="noktanın doğruya"}, noktanın doğrunun noktalarına olan uzaklıklarının en küçüğüdür. Sıradaki önerme, bu en küçük uzaklığın doğrunun hangi noktasında elde edildiğini bulur.

::: proposition prop:line-foot (Dikme ayağı)
$\ell$, $\mathbf{r} = \mathbf{a} + t\mathbf{d}$ doğrusu olsun ve $P$, yer vektörü $\mathbf{p}$ olan bir nokta olsun. $F$, $\ell$ doğrusunun parametresi şu sayı olan noktası olsun:
$$ t_0 = \frac{\mathbf{d} \cdot (\mathbf{p} - \mathbf{a})}{\mathbf{d} \cdot \mathbf{d}}. $$ {#eq:line-foot}
O zaman $\overrightarrow{FP}$ vektörü $\mathbf{d}$ vektörüne diktir ve $F$, $\ell$ doğrusunun $P$ noktasına en yakın noktasıdır. $\ell$ doğrusunun diğer her $Q$ noktası için $PQ > PF$ olur.
:::

::: proof
$F$ noktası için $\mathbf{f} = \mathbf{a} + t_0\mathbf{d}$ olur. O zaman $t_0$ böyle seçildiği için şu eşitlik geçerlidir:
$$ \mathbf{d} \cdot (\mathbf{p} - \mathbf{f}) = \mathbf{d} \cdot (\mathbf{p} - \mathbf{a}) - t_0\,\mathbf{d} \cdot \mathbf{d} = 0 $$
Yani $\overrightarrow{FP}$ vektörü $\mathbf{d}$ vektörüne diktir. $Q$, $\ell$ doğrusunun başka bir noktası olsun ve $\mathbf{q} = \mathbf{a} + t\mathbf{d}$ olsun. O zaman $\overrightarrow{FQ} = (t - t_0)\mathbf{d}$ vektörü $\overrightarrow{FP}$ vektörüne diktir ve $PFQ$ üçgeninin $F$ köşesindeki açısı dik açıdır. $FQ > 0$ olduğu için Pisagor bağıntısına göre $PQ^2 = PF^2 + FQ^2 > PF^2$ olur.
:::

::: lean prop:line-foot
:::

$F$ noktası, $P$ noktasından $\ell$ doğrusuna indirilen [dikme ayağı]{.idx}dır (@fig:line-foot). $P$ noktası $\ell$ üzerindeyse $F = P$ olur. $t_0\mathbf{d}$ vektörü, Bölüm 3'teki anlamıyla $\mathbf{p} - \mathbf{a}$ vektörünün $\mathbf{d}$ üzerindeki [[vector-projection|izdüşümüdür]]. Yani dikme ayağı, $A$ noktası artı $\overrightarrow{AP}$ vektörünün doğru üzerindeki izdüşümüdür.

::: figure fig:line-foot {fig=s23-line-foot width=0.55}
$P$ noktasından $\mathbf{r} = \mathbf{a} + t\mathbf{d}$ doğrusuna indirilen dikmenin $F$ ayağı. Burada $\mathbf{a} = (1, 1)$, $\mathbf{d} = (3, 1)$ ve $\mathbf{p} = (3, 4)$ olduğundan $t_0 = \tfrac{9}{10}$ ve $F = (3.7, 1.9)$ bulunur.
:::

@fig:line-foot içindeki resimde $\mathbf{p} - \mathbf{a} = (2, 3)$ olduğundan $\mathbf{d} \cdot (\mathbf{p} - \mathbf{a}) = 6 + 3 = 9$ ve $\mathbf{d} \cdot \mathbf{d} = 10$ olur. Buradan $t_0 = \tfrac{9}{10}$, $F = (1 + 2.7, \; 1 + 0.9) = (3.7, 1.9)$ ve $\overrightarrow{FP} = (-0.7, 2.1)$ bulunur. Uzaklık $\lVert \overrightarrow{FP} \rVert = \sqrt{0.49 + 4.41} = \sqrt{4.9} = 7 / \sqrt{10} \approx 2.21$ olur.

## Uzaklık için bir formül

Doğrunun denklemi $n_1 x + n_2 y = c$ biçimindeyse uzaklığın kısa bir formülü vardır.

::: theorem thm:distance-point-line (Bir noktanın bir doğruya uzaklığı)
$\ell$, $\mathbf{n} = (n_1, n_2) \ne \mathbf{0}$ olmak üzere $n_1 x + n_2 y = c$ doğrusu olsun ve $P = (x_0, y_0)$ olsun. $P$ noktasının $\ell$ doğrusuna uzaklığı şudur:
$$ \frac{|n_1 x_0 + n_2 y_0 - c|}{\sqrt{n_1^2 + n_2^2}} = \frac{|\mathbf{n} \cdot \mathbf{p} - c|}{\lVert \mathbf{n} \rVert}. $$ {#eq:distance-point-line}
:::

::: proof
Plan: $P$ noktasından normal boyunca $\ell$ doğrusuna ulaşana dek yürürüz ve ulaştığımız noktanın dikme ayağı olduğunu gösteririz.

$k = (\mathbf{n} \cdot \mathbf{p} - c) / (\mathbf{n} \cdot \mathbf{n})$ alalım ve $F$, $\mathbf{f} = \mathbf{p} - k\mathbf{n}$ olan nokta olsun. O zaman $\mathbf{n} \cdot \mathbf{f} = \mathbf{n} \cdot \mathbf{p} - k\,\mathbf{n} \cdot \mathbf{n} = c$ olur, yani $F$ noktası $\ell$ üzerindedir. $\ell$ doğrusunun her $Q$ noktası için $\mathbf{n} \cdot \mathbf{q} = c$ olduğundan şu eşitlik geçerlidir:
$$ \overrightarrow{FP} \cdot \overrightarrow{FQ} = k\mathbf{n} \cdot (\mathbf{q} - \mathbf{f}) = k(c - c) = 0. $$
Yani $PFQ$ üçgeninin $F$ köşesindeki açısı dik açıdır ve $PQ^2 = PF^2 + FQ^2 \ge PF^2$ olur. Demek ki $P$ noktasının $\ell$ doğrusuna uzaklığı $PF = \lVert k\mathbf{n} \rVert = |k| \, \lVert \mathbf{n} \rVert$ olur. $\mathbf{n} \cdot \mathbf{n} = \lVert \mathbf{n} \rVert^2$ olduğundan bu, $|\mathbf{n} \cdot \mathbf{p} - c| / \lVert \mathbf{n} \rVert$ eder.
:::

::: lean thm:distance-point-line
:::

Yukarıdaki kutu, teoremi Lean ispat yardımcısının ifade ettiği biçimde gösterir.

@fig:line-distance içindeki resim formüle ikinci bir bakış sunar. Doğrunun herhangi bir $A$ noktasını alın. Uzaklık, $\overrightarrow{AP}$ vektörünün normal üzerindeki gölgesinin uzunluğudur ve $\mathbf{n} \cdot (\mathbf{p} - \mathbf{a}) = \mathbf{n} \cdot \mathbf{p} - c$ olur.

::: example ex:line-distance
$P = (5, 4)$ noktasının $3x + 4y = 12$ doğrusuna uzaklığı şudur:
$$ \frac{|3 \cdot 5 + 4 \cdot 4 - 12|}{\sqrt{3^2 + 4^2}} = \frac{19}{5} = 3.8. $$
$(1, 1)$ noktası için $|3 + 4 - 12| / 5 = 1$ bulunur. $3x_0 + 4y_0 - 12$ sayısı $P$ için pozitif, $(1, 1)$ için negatiftir. Bu yüzden iki nokta doğrunun farklı yanlarındadır.
:::

::: figure fig:line-distance {fig=s23-line-distance width=0.55}
$P = (5, 4)$ noktasının $3x + 4y = 12$ doğrusuna uzaklığı. Renkli dikdörtgen, $PF$ uzunluğunun, $\overrightarrow{AP}$ vektörünün $A = (4, 0)$ noktasından geçen $\mathbf{n} = (3, 4)$ normali üzerindeki $AN$ gölgesi kadar olduğunu gösteriyor. İkisi de $3.8$ olur.
:::

::: pitfall pit:line-distance-absolute (Mutlak değeri koruyun ve uzunluğa bölün)
Mutlak değer olmazsa @eq:distance-point-line formülü negatif bir sayı verebilir, oysa bir uzaklık hiçbir zaman negatif olmaz. İşaret yalnızca $P$ noktasının doğrunun hangi yanında olduğunu söyler. İkinci bir hata, $\lVert \mathbf{n} \rVert$ ile bölmeyi unutmaktır. Doğruyu önce $n_1 x + n_2 y = c$ biçiminde yazın; sağ tarafta yalnızca $c$ kalsın.
:::

## Gemi ve deniz feneri

Şimdi açılıştaki soruları cevaplayabiliriz.

::: example ex:line-lighthouse
Gemi $\mathbf{r} = (1, 1) + t(2, 1)$ doğrusu üzerindedir; burada $t$, saat 12:00'den sonra 10 dakikalık adımlarla sayılır. Deniz feneri $L = (6, 6)$ noktasındadır. $\mathbf{l} - \mathbf{a} = (5, 5)$ olduğundan @eq:line-foot formülü şunu verir:
$$ t_0 = \frac{(2, 1) \cdot (5, 5)}{(2, 1) \cdot (2, 1)} = \frac{15}{5} = 3. $$
Yani gemi deniz fenerine $t = 3$ anında, yani saat 12:30'da, $C = (7, 4)$ noktasında en çok yaklaşır (@fig:line-lighthouse). Uzaklık $\lVert (6, 6) - (7, 4) \rVert = \sqrt{1 + 4} = \sqrt{5} \approx 2.24$ km olur. @thm:distance-point-line teoremindeki formül de aynı sonucu verir: yol $x - 2y = -1$ doğrusudur ve $|6 - 12 + 1| / \sqrt{5} = 5 / \sqrt{5} = \sqrt{5}$ olur.
:::

::: figure fig:line-lighthouse {fig=s23-line-lighthouse width=0.7}
Gemi $L$ deniz fenerinin en yakınından saat 12:30'da, $C = (7, 4)$ noktasında geçer. Orada $L$ noktasından gelen doğru yola diktir ve $LC = \sqrt{5} \approx 2.24$ km olur.
:::

İlk yöntem zamanı ve yeri verir. Formül yalnızca uzaklığı verir ama daha hızlıdır. Elinizdeki soruyu cevaplayan yöntemi kullanın.

::: check chk:distance
1. $(2, 3)$ noktasının $4x - 3y = 5$ doğrusuna uzaklığını bulun.
2. $(0, 5)$ noktasından $\mathbf{r} = t(1, 2)$ doğrusuna indirilen dikmenin ayağını bulun.
3. Bir $P$ noktasının bir doğruya uzaklığı 0'dır. Bu, $P$ hakkında ne söyler?
:::
