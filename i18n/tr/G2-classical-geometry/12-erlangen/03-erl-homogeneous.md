---
title: Homojen uzaylar
source: content/G2-classical-geometry/12-erlangen/03-erl-homogeneous.md
source_hash: "73a31383"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Klein geometrisinde asıl nesne gruptur ve noktalar kümesi gruptan yeniden kurulabilir. Bir nokta, onu sabit tutan alt grupla tanınır.

::: definition def:erl-homogeneous-space (Homojen uzay)
$G$'nin geçişli bir etkisiyle donatılmış bir $X$ kümesine $G$'nin bir **homojen uzay**ı (homogeneous space) denir. $G$'nin bir $H$ alt grubu için grup, $H$'nin sol yan kümelerinin $G / H$ kümesi üzerinde $g \cdot (g' H) = (g g') H$ ile etki eder.
:::

Demek ki bir Klein geometrisi, şekillerine bir ad verilmiş bir homojen uzaydır. Sonraki teorem her homojen uzayın bir yan kümeler kümesi olduğunu söyler.

::: theorem thm:erl-homogeneous (Homojen uzay bir yan kümeler kümesidir)
$G$, $X$ üzerinde geçişli etki etsin, $x$, $X$ içinde olsun ve $H = G_x$ onun sabitleyeni olsun (@def:act-stabilizer).

1. $\varphi : G / H \to X$, $\varphi(g H) = g \cdot x$ dönüşümü bire bir örtendir ve her $g$ ile $g'$ için $\varphi(g' \cdot g H) = g' \cdot \varphi(g H)$ olur.
2. $G$ içindeki her $g$ için $g \cdot x$ noktasının sabitleyeni $g H g^{-1}$'dir.
3. $G$'nin her $K$ alt grubu için $G$'nin $G / K$ üzerindeki etkisi geçişlidir ve $K$ yan kümesinin sabitleyeni $K$'dir.
:::

::: proof
1. @thm:act-orbit-stabilizer gereğince $\varphi$ iyi tanımlıdır ve $x$'in yörüngesi üzerine bire bir örtendir; etki geçişli olduğundan bu yörünge $X$'tir. Ayrıca $\varphi(g' g H) = (g' g) \cdot x = g' \cdot (g \cdot x)$ olur.
2. Bir $k$ elemanı ancak ve ancak $g^{-1} k g$, $x$'i sabit tutuyorsa, yani $k$, $g H g^{-1}$ içindeyse $g \cdot x$'i sabit tutar.
3. $g K$ yan kümesi $g \cdot K$'dir, bu yüzden $K$'nin yörüngesi $G / K$'nin tamamıdır. Ayrıca $g K = K$ ancak ve ancak $g$, $K$ içindeyse doğrudur.
:::

Madde 2 gereğince bütün noktaların sabitleyenleri eşleniktir, bu yüzden tek bir $H$ alt grubu hepsini betimler. Madde 3, her grup ve alt grup ikilisinin bir homojen uzay verdiğini söyler. Bu cildin üç metrik düzlemi için $o$ taban noktası olarak $\mathbb{R}^2$'nin orijinini, $S^2$ ve $\mathbf{H}^2$ için de $e_3 = (0, 0, 1)$ noktasını alırız.

::: example ex:erl-three-quotients (Bölüm kümeleri olarak üç düzlem)
1. @prop:ipl-semidirect gereğince $\mathrm{E}(2)$ içinde $0$'ın sabitleyeni $\mathrm{O}(2)$'dir, bu yüzden $\mathrm{E}^2 = \mathrm{E}(2) / \mathrm{O}(2)$ olur.
2. $\mathrm{O}(3)$'ün $A e_3 = e_3$ olan bir $A$ matrisi $e_3^{\perp}$ düzlemini korur, bu yüzden $Q$, $\mathrm{O}(2)$ içinde olmak üzere $\operatorname{diag}(Q, 1)$ biçimindedir. @thm:sph-isometries teoremiyle birlikte $S^2 = \mathrm{O}(3) / \mathrm{O}(2)$ olur.
3. @lem:hyb-transitive gereğince, aynı $\operatorname{diag}(Q, 1)$ blok matrisleriyle $\mathbf{H}^2 = \mathrm{O}^+(2,1) / \mathrm{O}(2)$ olur.
:::

Üç sabitleyen de aynı $\mathrm{O}(2)$ grubudur ve taban noktasındaki doğrultular üzerinde aynı biçimde etki eder. Taban noktasının yakınındaki bir gözlemci, noktayı sabit tutan hareketlerle üç düzlemi birbirinden ayıramaz. Fark, noktayı yerinden oynatan hareketlerdedir: düzlemin ötelemeleri değişmelidir, ama kürenin iki eksen etrafındaki dönmeleri değişmeli değildir. @fig:erl-homogeneous içindeki resim sabitleyeni iş başında gösterir.

::: figure fig:erl-homogeneous {fig=g2-erl-homogeneous width=1.0}
$o$ taban noktasının $\mathrm{E}^2$ içinde, $S^2$ üzerinde ve $\mathbf{H}^2$ içinde (Klein modelinde çizilmiş) $\mathrm{O}(2)$ sabitleyeni. Bir $y$ noktasını $o$'ya $d(o, y) = 0.8$ uzaklıktaki noktaların çemberi boyunca hareket ettirir ve $o$'dan başka hiçbir noktayı sabit tutmaz.
:::

## İkililerin ve dört noktanın değişmezleri

Bir metrik geometride uzaklık, ikililerin bir değişmezidir. Sonraki sonuç, iki noktanın birbiri hakkında bildiği her şeyin uzaklık olduğunu söyler. Projektif düzlemde ikililerin hiç değişmezi yoktur; ilk değişmez, bir doğru üzerindeki dört nokta için ortaya çıkar.

::: proposition prop:erl-invariants-pairs (İkililerin ve dört noktanın değişmezleri)
1. $\mathrm{E}^2$, $S^2$ ve $\mathbf{H}^2$ geometrilerinin her birinde, $(x, y)$ ve $(x', y')$ nokta ikilileri ancak ve ancak $d(x, y) = d(x', y')$ ise eştir.
2. $\mathrm{PGL}_3(\mathbb{R})$ ile birlikte $\mathbb{RP}^2$ içinde, farklı noktalardan oluşan her iki ikili eştir. Her biri bir doğru üzerinde olan, farklı dört noktadan oluşan $(A, B, C, D)$ ve $(A', B', C', D')$ listeleri ancak ve ancak $(A, B; C, D) = (A', B'; C', D')$ ise eştir.
:::

::: proof
1. İzometriler uzaklıkları korur, bu yüzden eş ikililerin uzaklığı aynıdır. Tersine, $d(x, y) = d(x', y') = r$ olsun. Geçişlilik sayesinde $x$ ve $x'$'yü $o$ taban noktasına götürün ve $y$ ile $y'$'nün görüntülerine yine $y$ ve $y'$ deyin. $o$'ya $r$ uzaklıktaki noktalar $\mathrm{E}^2$ içinde $|u| = r$ çemberini, $S^2$ üzerinde $x_3 = \cos r$ çemberini, $\mathbf{H}^2$ üzerinde de $x_3 = \cosh r$ çemberini oluşturur. Her durumda $\operatorname{diag}(Q, 1)$ sabitleyeni ilk iki koordinatı döndürür, bu yüzden bu çember üzerinde geçişli etki eder ve $y$'yi $y'$'ye götürür.
2. Farklı iki noktadan oluşan bir $P$, $Q$ ikilisi bir $P, Q, R, S$ çatısına tamamlanır (@def:pmap-frame), $P', Q'$ ikilisi de öyle. @thm:pmap-frame gereğince bir projektif dönüşüm ilk çatıyı ikinciye götürür. Bir doğru üzerindeki dört nokta için bir projektif dönüşüm çapraz oranı korur (@thm:pmap-cross-ratio-invariant). Tersine, çapraz oranlar eşit olsun. $A = [a]$, $B = [b]$, $C = [a + b]$ olacak biçimde vektörler seçin; $C$, $AB$ üzerinde olduğu ve $A$ ile $B$'den farklı olduğu için bu mümkündür. İkinci liste için de aynı biçimde $a'$, $b'$ seçin. $a$ ile $b$'nin gerdiği uzayın dışında bir $e$, $a'$ ile $b'$'nün gerdiği uzayın dışında bir $e'$ seçin. $a \mapsto a'$, $b \mapsto b'$, $e \mapsto e'$ olan doğrusal dönüşüm, $f(A) = A'$, $f(B) = B'$ ve $f(C) = C'$ olan bir $f$ projektif dönüşümü verir. O zaman $(A', B'; C', f(D)) = (A, B; C, D) = (A', B'; C', D')$ olur. @lem:pmap-cross-ratio-coordinates gereğince $(c - a)(d - b) / ((c - b)(d - a))$ çapraz oranı, $d$'nin $(\alpha d + \beta) / (\gamma d + \delta)$ biçiminde bir kesridir ve her değeri en çok bir kez alır. Bu yüzden $f(D) = D'$ olur.
:::

Demek ki çapraz oran projektif geometride, uzaklığın metrik geometride oynadığı rolü oynar. Sonraki kısım bu gözlemi bir yapıya çevirir: bir çapraz orandan elde edilen bir uzaklık.

::: check chk:erl-homogeneous
1. $\mathrm{E}(2)$ içinde $(1, 2)$ noktasının sabitleyeni nedir? Bunu $g\,\mathrm{O}(2)\,g^{-1}$ biçiminde yazın.
2. $\mathrm{E}^2$ içinde kenar uzunlukları eşit olan iki üçgen eş midir? Uzaklığı $5$ olan bir nokta ikilisi, uzaklığı $3$ olan bir ikiliye eş midir?
3. @prop:erl-invariants-pairs önermesinin 2. maddesi neden $C \ne A$ ve $C \ne B$ koşullarını gerektirir?
:::
