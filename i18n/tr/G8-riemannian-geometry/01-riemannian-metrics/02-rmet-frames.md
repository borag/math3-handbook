---
title: "Metrikler ve çatılar"
source: content/G8-riemannian-geometry/01-riemannian-metrics/02-rmet-frames.md
source_hash: "de806792"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x = (x^1, \dots, x^n)$, $U \subseteq M$ üzerinde, koordinat alanları $\partial_i = \frac{\partial}{\partial x^i}$ olan bir harita olsun. $U$ üzerinde metrik, $g_{ij} = \langle \partial_i, \partial_j \rangle$ pürüzsüz elemanlarıyla $G = (g_{ij})$ simetrik, pozitif tanımlı matrisidir. O zaman $g = \sum_{i, j} g_{ij} \, dx^i \, dx^j$ ve $\langle X, Y \rangle = \sum_{i, j} g_{ij} X^i Y^j$'dir. $y$ ikinci bir harita ve $J$, $\frac{\partial x^i}{\partial y^j}$ türevlerinin matrisi ise, $g$'nin $y$ haritasındaki matrisi şudur:
$$ \tilde{G} = J^{\mathsf T} G J . $$ {#eq:rmet-change}
Düzlemin kutupsal koordinatlarında bu, $dx^2 + dy^2$'yi $dr^2 + r^2 d\theta^2$'ye çevirir.

Her noktada, $|w| \le \rho$ olan $w$ vektörleri bir elipsoit, $n = 2$ için bir elips oluşturur. Haritada bu, $w^{\mathsf T} G w \le \rho^2$ ile verilir. Haritanın manifoldu küçülttüğü yerde büyüktür. @fig:rmet-ellipses içindeki resim bu elipsleri iki metrik için çizer.

::: figure fig:rmet-ellipses {fig=g8-rmet-ellipses width=0.95}
Teğet uzaylardaki $|w| \le 0.2$ yuvarları, iki haritada çizilmiş olarak. (a) $u$ boylamı ve $v$ enlemiyle birim küre; $g = \cos^2 v \, du^2 + dv^2$. (b) $g = \frac{dx^2 + dy^2}{y^2}$ ile yarı düzlem; burada yuvarlar, yarıçapı $0.2 y$ olan disklerdir.
:::

## Ortonormal çatılar

Koordinat alanları nadiren ortonormaldir.

::: definition def:rmet-frame (Ortonormal çatı alanı)
Bir $U \subseteq M$ açık kümesi üzerinde **ortonormal çatı alanı** (orthonormal frame field), $U$ üzerindeki pürüzsüz vektör alanlarının, her $p \in U$ için $E_1(p), \dots, E_n(p)$, $T_pM$'nin bir ortonormal tabanı olacak biçimdeki bir $E_1, \dots, E_n$ ailesidir.
:::

::: proposition prop:rmet-frames (Ortonormal çatılar yerel olarak vardır)
$M$'nin her noktasının, üzerinde bir ortonormal çatı alanı bulunan bir komşuluğu vardır. Daha kesin olarak, $X_1, \dots, X_n$, $U$ üzerinde, her $p \in U$ noktasında $T_pM$'nin bir tabanı olan pürüzsüz alanlar olsun. O zaman $U$ üzerinde, her $E_k$, $X_k$'nin katsayısı pozitif olacak biçimde $X_1, \dots, X_k$'nin bir bileşimi olmak üzere, tek bir $E_1, \dots, E_n$ ortonormal çatı alanı vardır.
:::

::: proof
Her noktada Gram ve Schmidt yöntemini kullanırız. Şöyle koyalım:
$$ V_k = X_k - \sum_{i < k} \langle X_k, E_i \rangle E_i , \qquad E_k = \frac{V_k}{|V_k|} , \qquad k = 1, \dots, n . $$
$E_1, \dots, E_{k-1}$ pürüzsüz ise $V_k$ de pürüzsüzdür. $V_k$ hiçbir noktada $0$ değildir, çünkü $X_k$, $X_1, \dots, X_{k-1}$'in gereninde değildir. Demek ki $|V_k|$ pürüzsüz, pozitif bir fonksiyondur ve $E_k$ pürüzsüzdür. Her noktada $E_k$, $X_1, \dots, X_k$'nin gereninde olan, $X_1, \dots, X_{k-1}$'e dik olan ve $X_k$ katsayısı pozitif olan birim vektördür. Bu, teklik iddiasını verir. İlk iddia için koordinat alanlarını alın.
:::

Dual koçatı, $\omega^i(E_j) = \delta^i_j$ olan $\omega^1, \dots, \omega^n$ kovektör alanları ailesidir. $E_j$'leri yerine koyarak $g = \sum_i \omega^i \otimes \omega^i$ ve $X = \sum_i \langle X, E_i \rangle E_i$ olduğunu görürüz. Tersine, $g$, $n$ kovektör alanının karelerinin toplamı olduğunda bunlar bir ortonormal koçatı oluşturur.

::: example ex:rmet-polar-frame (Koordinat çatısı olmayan bir çatı)
$0$ dışındaki düzlemde $g = dr^2 + (r \, d\theta)^2$'dir. Demek ki $\omega^1 = dr$, $\omega^2 = r \, d\theta$ bir ortonormal koçatıdır ve çatısı $E_1 = \partial_r$, $E_2 = \frac1r \partial_\theta$'dır. $E_1, E_2$ bir $(y^1, y^2)$ haritasının koordinat alanları olsaydı, $\omega^2 = dy^2$ için $d\omega^2 = 0$ olurdu. Ama $d(r \, d\theta) = dr \wedge d\theta \ne 0$'dır.
:::

Koordinat alanları ortonormal olan bir harita yalnızca metrik düzse vardır, çünkü o zaman $g = \sum_i (dx^i)^2$'dir.

## Vektörler ve kovektörler

Metrik $T_pM$'yi $T_p^*M$ ile özdeşleştirir: bir $v$ vektörü $v^\flat = \langle v, \cdot \rangle$ kovektörünü, bir $\omega$ kovektörü de $\langle \omega^\sharp, w \rangle = \omega(w)$ olan $\omega^\sharp$ vektörünü verir. Bir haritada bu, $G$ ile ve $G^{-1} = (g^{ij})$ ile çarpmadır (@eq:tlie-musical). Bir ortonormal çatıda $E_i^\flat = \omega^i$'dir, dolayısıyla $v$ ile $v^\flat$'nin bileşenleri aynıdır.

$\nabla f = (df)^\sharp$ gradyanı (@def:tlie-gradient) bir ortonormal çatıda $\sum_i (E_i f) E_i$'dir.

::: pitfall
Bir haritadaki $X^i$ sayıları ile bir ortonormal çatıdaki $\langle X, E_i \rangle$ sayıları, aynı vektörün farklı bileşenleridir. Uzunluk, yalnızca ikinci türdekiler için kareler toplamının kareköküdür.
:::

## Yerel izometriler

Bir $F \colon (M, g) \to (N, h)$ yerel izometrisi $F^*h = g$ koşulunu sağlar (@def:tlie-isometry). Buna denk olarak, $dF_p$ her $p$ için $T_pM$'nin bir ortonormal tabanını $T_{F(p)}N$'nin bir ortonormal tabanına gönderir. $\mathbb{R}^3$ içindeki yüzeyler için bu, G3'ün tanımıdır.

Bir yerel izometri her eğrinin uzunluğunu korur, dolayısıyla $d_h(F(p), F(q)) \le d_g(p, q)$'dur. Bir izometri uzaklığı korur, çünkü tersi de aynı eşitsizliği sağlar. Bir yerel izometri uzaklıkları kısaltabilir: $\mathbb{R}$'den birim çember üzerine giden $t \mapsto (\cos t, \sin t)$ dönüşümü $0$ ile $2\pi$'yi aynı noktaya gönderir.

::: check chk:rmet-frames
1. Düzlemin bir açık kümesi üzerinde metrik $dx^2 + 2x \, dx \, dy + (1 + x^2) \, dy^2$'dir. Onu iki karenin toplamı olarak yazın ve bir ortonormal çatı bulun.
2. $g = e^{2x}(dx^2 + dy^2)$ olsun. $|\nabla x|$'i hesaplayın.
:::
