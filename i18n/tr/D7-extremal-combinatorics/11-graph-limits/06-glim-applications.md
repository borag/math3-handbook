---
title: Kompaktlıkla teoremler
source: content/D7-extremal-combinatorics/11-graph-limits/06-glim-applications.md
source_hash: "a0fc7ec3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yöntem

“Her $\varepsilon$ için bir $\delta$ vardır” biçimindeki bir önerme çelişkiyle ispatlanabilir. Önerme bir $\varepsilon$ için yanlışsa $\delta = 1, \frac{1}{2}, \frac{1}{3}, \dots$ için $G_1, G_2, \dots$ karşı örnekleri vardır. Bir alt dizi bir $W$ grafonuna yakınsar ve $W$ içinde küçük hatalar yok olmuştur. $W$'yi inceleriz, sonra yapısını çizgelere geri taşırız. Bunun bedeli, ispatın $\delta$ için bir değer vermemesidir.

Sıradaki lemma geri dönüş yoludur. $[0, 1]$ aralığının bir bölüntüsünün, köşelerin ayrıt sayıları hemen hemen aynı olan bir bölüntüsünü verdiğini söyler.

::: lemma lem:glim-assign (Limitten çizgeye)
$G$, $n \ge 1$ köşeli bir çizge, $W$ bir grafon, $\eta \ge 0$ ve $\varphi$, $\lVert W_G - W^\varphi \rVert_\square \le \eta$ koşulunu sağlayan bir yeniden düzenleme olsun. $J_1, \dots, J_M$, $[0, 1]$ aralığının Borel kümelerine bir bölüntüsü olsun ve $B$, $1 \le a, b \le M$ olan $(a, b)$ ikililerinin, $(a, b)$ ile birlikte $(b, a)$ ikilisini de içeren bir kümesi olsun. O zaman öyle bir $\alpha \colon V(G) \to \{1, \dots, M\}$ dönüşümü vardır ki $G$'nin $(\alpha(i), \alpha(j)) \in B$ olan $ij$ ayrıtlarının sayısı en çok şudur:
$$ \frac{n^2}{2} \Big( \sum_{(a, b) \in B} \int_{J_a \times J_b} W + \lvert B \rvert \, \eta \Big) . $$ {#eq:glim-assign}
:::

::: proof
$K_a = \varphi^{-1}(J_a)$ olsun. $\alpha(i)$'yi rastgele, bütün köşeler için bağımsız olarak, $\mathbb{P}(\alpha(i) = a) = n \lvert I_i \cap K_a \rvert$ olacak şekilde seçelim. $(a, b)$'yi sabit tutalım. $ij \in E(G)$, $\alpha(i) = a$ ve $\alpha(j) = b$ olan $(i, j)$ sıralı ikililerinin beklenen sayısı şudur:
$$ \sum_{(i, j) \colon ij \in E(G)} n^2 \lvert I_i \cap K_a \rvert \lvert I_j \cap K_b \rvert = n^2 \int_{K_a \times K_b} W_G \le n^2 \Big( \int_{K_a \times K_b} W^\varphi + \eta \Big) = n^2 \Big( \int_{J_a \times J_b} W + \eta \Big) . $$
Bunu $B$ üzerinde toplarız. Her ayrıt iki sıralı ikili verir, bu yüzden lemmadaki ayrıtların beklenen sayısı en çok @eq:glim-assign sayısıdır. $\alpha$'nın en az bir seçimi ortalamanın üstünde değildir.
:::

## Yeniden çıkarma lemması

::: theorem thm:glim-removal (Limitlerle çizge çıkarma lemması)
$H$, $h$ köşeli ve en az bir ayrıtlı bir çizge olsun. Her $\varepsilon > 0$ için şu özelliği taşıyan bir $\delta > 0$ vardır. $n \ge 1$ köşeli bir çizgede $H$'nin en çok $\delta n^h$ kopyası varsa, en çok $\varepsilon n^2$ ayrıt silerek kalanı $H$ içermeyen bir çizge yapabiliriz.
:::

Bu, @thm:rmvl-graph-removal teoremidir. Yeni ispat Szemerédi düzenlilik lemmasını kullanmaz.

::: proof
Plan: karşı örneklerin bir $W$ limiti için $t(H, W) = 0$ olur. $[0, 1]$ aralığını küçük aralıklara böleriz ve $W > 0$ kümesinin hemen hemen doldurmadığı bütün bloklardaki ayrıtları sileriz.

*Limit.* Teoremin $H$ ve $\varepsilon$ için yanlış olduğunu varsayalım. O zaman her $k \ge 1$ için, $n_k$ köşeli ve $H$'nin en çok $\frac{1}{k} n_k^h$ kopyasını içeren öyle bir $G_k$ çizgesi vardır ki $\varepsilon n_k^2$ ya da daha az ayrıtın silinmesiyle $H$ içermeyen bir çizgeye dönüşmez. $G_k$ en az bir kopya içerir, bu yüzden $n_k^h \ge k$ ve $n_k \to \infty$ olur. Her kopya en çok $h!$ birebir dönüşümden gelir ve en çok $\binom{h}{2} n_k^{h-1}$ dönüşüm birebir değildir. Demek ki $t(H, G_k) \le \frac{h!}{k} + \binom{h}{2} \frac{1}{n_k} \to 0$. @thm:glim-compactness gereğince, bir $W$ grafonu için $\delta_\square(G_k, W) \to 0$ olduğunu varsayabiliriz. @thm:glim-counting gereğince $t(H, W) = 0$ olur.

*İyi bloklar.* $Z = \{ (x, y) : W(x, y) > 0 \}$ olsun. $m \ge 1$ için $[0, 1]$ aralığını aynı uzunlukta $M = 2^m$ aralığa, $J_1, \dots, J_M$ aralıklarına bölelim. Bir $J_a \times J_b$ bloğuna, $Z$ onun alanının $1 - \frac{1}{2e(H)}$ payından fazlasını örtüyorsa *iyi*, aksi hâlde *kötü* diyelim. Öyle bir $\theta \colon V(H) \to \{1, \dots, M\}$ dönüşümü olduğunu varsayalım ki $J_{\theta(u)} \times J_{\theta(v)}$, $H$'nin her $uv$ ayrıtı için iyi olsun. $J_{\theta(v)}$ içinde düzgün dağılımlı, bağımsız $x_v$ noktaları seçelim. Her ayrıt için $(x_u, x_v) \notin Z$ olasılığı $\frac{1}{2e(H)}$'den küçüktür. Demek ki $\frac{1}{2}$'den büyük bir olasılıkla bütün $W(x_u, x_v)$ çarpanları pozitiftir ve $t(H, W) > 0$ olur. Bu bir çelişkidir. Demek ki böyle bir $\theta$ dönüşümü yoktur.

*Kötü bloklar küçüktür.* $g_m$, $\mathbf{1}_Z$'nin her blok üzerindeki ortalaması olsun. $g_1, g_2, \dots$ fonksiyonları kare üzerinde sınırlı bir martingal oluşturur ve @thm:mconv-levy-upward gereğince $L^1$ içinde $g_m \to \mathbf{1}_Z$ olur, çünkü bütün adımların blokları $[0, 1)^2$'nin Borel kümelerini üretir. $Z$'nin kötü bir blokta bulunan bir noktasında $\mathbf{1}_Z - g_m \ge \frac{1}{2e(H)}$ olur. Demek ki $Z$'nin kötü bloklardaki kısmının alanı en çok $2e(H) \lVert \mathbf{1}_Z - g_m \rVert_1$'dir ve $W$'nin bütün kötü bloklar üzerindeki integrali bundan büyük değildir. Bu integralin en çok $\varepsilon$ olduğu bir $m$'yi sabit tutalım.

*Silme.* $B$, kötü blokların $(a, b)$ ikililerinin kümesi olsun. $k$'yi, $\eta = \frac{\varepsilon}{M^2}$ ile $\delta_\square(G_k, W) < \eta$ olacak kadar büyük seçelim. @lem:glim-assign öyle bir $\alpha \colon V(G_k) \to \{1, \dots, M\}$ dönüşümü verir ki en çok $\frac{n_k^2}{2} (\varepsilon + M^2 \eta) = \varepsilon n_k^2$ tane $ij$ ayrıtının $(\alpha(i), \alpha(j))$ bloğu kötüdür. Bunları silelim. Kalan çizge $H$'nin bir kopyasını içerseydi $\alpha$, $V(H)$'den çıkan ve her ayrıtı iyi bir bloğa götüren bir $\theta$ dönüşümü verirdi. Böyle bir dönüşüm yoktur. Demek ki kalan çizge $H$ içermez ve bu, $G_k$'nin seçimiyle çelişir.
:::

## Sayılar olmadan kararlılık

Mantel teoreminin (@thm:tur-mantel) bir kararlılık biçimi vardır: hemen hemen $\frac{n^2}{4}$ ayrıtlı üçgensiz bir çizge, hemen hemen $T_2(n)$ çizgesidir, yani tarafları olabildiğince eşit olan tam iki parçalı çizgedir. Bölüm 1'de bunun açık bir $\delta$'sı vardır (@thm:tstb-stability). Limitlerle, ekstremal problemi yalnızca grafonlar için çözmemiz gerekir; orada problemin tek bir kesin çözümü vardır.

::: proposition prop:glim-stability (Üçgen probleminin kararlılığı)
Her $\varepsilon > 0$ için öyle bir $\delta > 0$ vardır ki bütün $n \ge 1$ sayıları için, $n$ köşeli ve en az $\frac{n^2}{4} - \delta n^2$ ayrıtlı her üçgensiz çizgenin $T_2(n)$ çizgesine uzaklığı en çok $\varepsilon n^2$'dir (@def:tstb-edit-distance).
:::

::: proof
Bunun bir $\varepsilon$ için yanlış olduğunu varsayalım ve $G_k$, $n_k$ köşeli ve $\delta = \frac{1}{k}$ için bir karşı örnek olsun. Bir $n$, $n_k$ sayıları arasında sonsuz kez geçiyorsa büyük $k$ için $\frac{n^2}{4} - \frac{n^2}{k} > \lfloor \frac{n^2}{4} \rfloor - 1$ olur. Demek ki $G_k$'nin $\lfloor \frac{n^2}{4} \rfloor$ ayrıtı vardır ve @thm:tur-mantel gereğince $T_2(n)$'dir; bu bir çelişkidir. Demek ki $n_k \to \infty$ olur ve $\delta_\square(G_k, W) \to 0$ olduğunu varsayabiliriz.

*Limit.* $t(K_3, W) = 0$ ve $t(K_2, W) = \lim \frac{2 e(G_k)}{n_k^2} \ge \frac{1}{2}$ olur. $d = d_W$ olsun. $W(x, y) > 0$ olan hemen hemen her $(x, y)$ için $\int W(x, z) W(y, z) \, dz = 0$ olur. Demek ki $W(x, \cdot)$ ve $W(y, \cdot)$, kesişimi sıfır ölçülü olan kümeler üzerinde pozitiftir ve $d(x) + d(y) \le 1$ olur. $W(x, y)$ ile çarpar ve integral alırız:
$$ 2 \int_0^1 d(x)^2 \, dx = \int W(x, y) \big( d(x) + d(y) \big) \, dx \, dy \le \int W = \int_0^1 d(x) \, dx . $$
$q = \int_0^1 d$ ile $2 q^2 \le 2 \int d^2 \le q$ elde ederiz. Demek ki $q \le \frac{1}{2}$, dolayısıyla $q = \frac{1}{2}$ ve $\int d^2 = q^2$ olur. Bu, hemen her yerde $d = \frac{1}{2}$ demektir. $W(x, y) > 0$ olan hemen hemen her $(x, y)$ için, kesişimi sıfır ölçülü olan iki kümenin her birinin ölçüsü en az $d(x) = d(y) = \frac{1}{2}$'dir. Demek ki her ikisinin ölçüsü $\frac{1}{2}$'dir ve birincisi üzerinde $W(x, \cdot) = 1$ olur. Ayrıca $\int W(x, z) W(x, z') W(z, z') \, dz \, dz' = 0$ koşulunu da sağlayan böyle bir $x$'i sabit tutalım ve $A = \{ z : W(x, z) > 0 \}$ olsun. O zaman $\lvert A \rvert = \frac{1}{2}$ olur ve $A \times A$ üzerinde hemen her yerde $W = 0$ olur. $d = \frac{1}{2}$ olduğundan, hemen her yerde olmak üzere, $A \times A^c$ ve $A^c \times A$ üzerinde $W = 1$, sonra da $A^c \times A^c$ üzerinde $W = 0$ elde ederiz.

*Çizgelere dönüş.* $\eta > 0$ olsun. Büyük $k$ için $\frac{1}{k} < \eta$, $\frac{1}{n_k} < \eta$ ve $\delta_\square(G_k, W) < \eta$ olur. @lem:glim-assign lemmasını $J_1 = A$, $J_2 = A^c$ ve $B = \{ (1, 1), (2, 2) \}$ ile uygularız. Lemma, $n = n_k$ köşenin $X$ ve $Y$ kümelerine, $X$ ve $Y$ içinde en çok $\eta n^2$ ayrıt bulunan bir bölüntüsünü verir. En az $\frac{n^2}{4} - 2 \eta n^2$ ayrıt $X$'ten $Y$'ye gider. Demek ki $\lvert X \rvert \lvert Y \rvert \ge \frac{n^2}{4} - 2 \eta n^2$ olur, bu da $\big\lvert \lvert X \rvert - \frac{n}{2} \big\rvert \le \sqrt{2 \eta} \, n$ demektir ve $X$ ile $Y$ arasındaki en çok $2 \eta n^2$ ikili ayrıt değildir. En çok $3 \eta n^2$ değişiklikten sonra $G_k$, tarafları $X$ ve $Y$ olan tam iki parçalı çizge olur. En çok $\sqrt{2 \eta} \, n + 1$ köşeyi, her biri için en çok $n$ değişiklikle, öbür tarafa taşırsak $T_2(n)$ olur. Demek ki uzaklık en çok $(4 \eta + \sqrt{2 \eta}) n^2$'dir. Küçük $\eta$ için bu, $\varepsilon n^2$'den küçüktür; bu bir çelişkidir.
:::

## Kuazi rastgele çizgelerin limiti sabittir

::: proposition prop:glim-quasirandom (Sabit limitler)
$0 \le p \le 1$ olsun ve $G_1, G_2, \dots$, köşe sayıları sonsuza giden çizgeler olsun. Şu önermeler denktir: (a) dizi $p$ yoğunluğuyla kuazi rastgeledir; (b) $\delta_\square(G_n, p) \to 0$; (c) $t(K_2, G_n) \to p$ ve $t(C_4, G_n) \to p^4$.
:::

::: proof
Bir sabit, yeniden düzenleme altında değişmez, bu yüzden $\delta_\square(G_n, p) = \lVert W_{G_n} - p \rVert_\square$ olur. @eq:glim-discrepancy gereğince (a) ve (b) denktir. @thm:glim-counting gereğince (b), (c)'yi gerektirir. Şimdi (c) sağlansın ve sonsuz sayıda $n$ için $\delta_\square(G_n, p) \ge \varepsilon > 0$ olduğunu varsayalım. Kompaktlık gereğince bu çizgelerin bazıları, $\delta_\square(W, p) \ge \varepsilon$ olan bir $W$ grafonuna yakınsar. Ayrıca $t(K_2, W) = p$ ve $t(C_4, W) = p^4$ olur. @exr:glim-c4-equality gereğince hemen her yerde $W = p$ olur; bu bir çelişkidir.
:::

Bu, @thm:szrl-quasirandom teoreminin ana kısmıdır ve o teoremdeki birçok özelliğin neden denk olduğunu bir cümle açıklar: her biri limiti sabit olmaya zorlar.

::: check chk:glim-applications
1. @thm:glim-removal ispatında, hemen her yerde $W = 0$ olan bloklardaki ayrıtları silmek neden yeterli değildir?
2. $T_3(n)$ çizgelerinin limiti, denklik farkıyla, hangi grafondur? Ayrıt yoğunluğunu ve üçgen yoğunluğunu bulun.
3. $G_n$, $n$ köşeli, $t(K_2, G_n) \to \frac{1}{2}$ ve $t(C_4, G_n) \to \frac{1}{16}$ olan çizgeler olsun. $t(K_3, G_n)$'nin limiti nedir?
:::
