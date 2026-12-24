---
title: Sudakov ve Fernique eşitsizliği
source: content/P8-high-dimensional-probability/08-gaussian-comparison/04-gcp-sudakov-fernique.md
source_hash: "03d500a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir maksimumun beklenen değeri, @eq:gcp-polar gereğince yalnızca kanonik metriğe bağlıdır. Öyleyse beklenen değerlerin karşılaştırılması, varyanslar üzerine hiçbir varsayım gerektirmemelidir. Bu doğrudur ve ispat, maksimumun yerine pürüzsüz bir fonksiyon kullanır.

$\beta > 0$ ve $x \in \mathbb{R}^n$ için şu olsun:
$$ F_\beta(x) = \frac1\beta \log \sum_{i=1}^n e^{\beta x_i} , \qquad \max_i x_i \le F_\beta(x) \le \max_i x_i + \frac{\log n}{\beta} . $$ {#eq:gcp-smooth}
İki sınır geçerlidir, çünkü toplam en az en büyük terimi kadardır ve en çok bu terimin $n$ katıdır. @fig:gcp-smooth, $F_\beta$ fonksiyonunu iki sayı için gösteriyor.

::: figure fig:gcp-smooth {fig=p8-gcp-smooth width=0.8}
$x$ ile $0$ sayılarının maksimumu (düz çizgi) ve $F_\beta(x, 0) = \frac1\beta \log(e^{\beta x} + 1)$ fonksiyonları: $\beta = 1$ (kesikli eğri) ve $\beta = 3$ (noktalı eğri) için. Uzaklık en büyük değerini $x = 0$ noktasında alır ve orada $(\log 2)/\beta$ olur.
:::

::: theorem thm:gcp-sudakov-fernique (Sudakov-Fernique eşitsizliği) {lean="none: not in Mathlib"}
$X$ ve $Y$, $\mathbb{R}^n$ içinde, $\lVert X_i - X_j \rVert_{L^2} \le \lVert Y_i - Y_j \rVert_{L^2}$ koşulunu bütün $i$ ve $j$ için sağlayan merkezlenmiş Gauss vektörleri olsun. O hâlde şu geçerlidir:
$$ \mathbb{E} \max_i X_i \le \mathbb{E} \max_i Y_i . $$ {#eq:gcp-sudakov-fernique}
$(X_t)_{t \in T}$ ve $(Y_t)_{t \in T}$, boş olmayan bir $T$ kümesi üzerinde $d_X \le d_Y$ koşulunu sağlayan merkezlenmiş Gauss süreçleri ise $\mathbb{E} \sup_T X_t \le \mathbb{E} \sup_T Y_t$ olur. Her iki taraf da sonsuz olabilir.
:::

Bu eşitsizliğe **Sudakov-Fernique eşitsizliği** (Sudakov-Fernique inequality) denir.

::: proof
$X$ ile $Y$'yi bağımsız alabiliriz. $p_i(x) = e^{\beta x_i} / \sum_l e^{\beta x_l}$ diyelim; böylece $p_i > 0$ ve $\sum_i p_i = 1$ olur. $F_\beta$ fonksiyonunun türevleri şunlardır:
$$ \partial_i F_\beta = p_i , \qquad \partial_i \partial_i F_\beta = \beta (p_i - p_i^2) , \qquad \partial_i \partial_j F_\beta = - \beta p_i p_j \quad (i \ne j) . $$
Bunlar sınırlıdır ve $\lvert F_\beta(x) \rvert \le \lvert x \rvert + (\log n)/\beta$ olur. Bu yüzden @lem:gcp-interpolation sonucunu $\phi(u) = \mathbb{E} F_\beta(Z_u)$ için kullanabiliriz. $D = \Sigma^X - \Sigma^Y$ ve $p_i = \sum_j p_i p_j$ ile şunu buluruz:
$$ \sum_{i,j} D_{ij} \, \partial_i \partial_j F_\beta = \beta \Big( \sum_i D_{ii} p_i - \sum_{i,j} D_{ij} p_i p_j \Big) = \frac\beta2 \sum_{i,j} ( D_{ii} + D_{jj} - 2 D_{ij} ) \, p_i p_j . $$
Son parantez $\lVert X_i - X_j \rVert_{L^2}^2 - \lVert Y_i - Y_j \rVert_{L^2}^2 \le 0$ ifadesidir. Öyleyse $\phi' \le 0$ eşitsizliği $(0, 1)$ üzerinde geçerlidir ve $\mathbb{E} F_\beta(X) \le \mathbb{E} F_\beta(Y)$ olur. @eq:gcp-smooth gereğince şu geçerlidir:
$$ \mathbb{E} \max_i X_i \le \mathbb{E} F_\beta(X) \le \mathbb{E} F_\beta(Y) \le \mathbb{E} \max_i Y_i + \frac{\log n}\beta , $$
ve $\beta \to \infty$ limiti @eq:gcp-sudakov-fernique eşitsizliğini verir. Süreçler için eşitsizlik her sonlu $F \subseteq T$ için geçerlidir ve @eq:gcp-sup-finite iddiayı verir.
:::

Teorem yalnızca beklenen değerleri karşılaştırır. Bütün $X_i$ değişkenleri $2 g_1$'e eşitse $X$'in bütün uzaklıkları $0$ olur. Ama büyük $\tau$ için $\{ 2 g_1 > \tau \}$ olayı $\{ \max(g_1, g_2) > \tau \}$ olayından daha olasıdır. Öyleyse dağılımlar arasında bir karşılaştırma yoktur.

::: example ex:gcp-contraction (Koordinatların büzülmeleri)
$T \subseteq \mathbb{R}^n$ boş olmayan bir küme olsun ve $\psi_i : \mathbb{R} \to \mathbb{R}$ fonksiyonları $\lvert \psi_i(a) - \psi_i(b) \rvert \le \lvert a - b \rvert$ koşulunu sağlasın. O hâlde şu geçerlidir:
$$ \mathbb{E} \sup_{t \in T} \sum_{i=1}^n g_i \psi_i(t_i) \le \mathbb{E} \sup_{t \in T} \sum_{i=1}^n g_i t_i . $$ {#eq:gcp-contraction}
Gerçekten de $s$ ile $t$ arasındaki sol taraftaki uzaklığın karesi $\sum_i (\psi_i(s_i) - \psi_i(t_i))^2 \le \lvert s - t \rvert^2$ olur. Örneğin her $t_i$ koordinatının yerine $\lvert t_i \rvert$ ya da $\min(t_i, 1)$ koyabiliriz.
:::

::: check chk:gcp-sudakov-fernique
1. Merkezlenmiş bir $X$ Gauss vektörü $\mathbb{R}^n$ içindedir ve bütün uzaklıkları en çok $a$'dır. $\mathbb{E} \max_i X_i$ için, $n$ bağımsız standart değişkenin maksimumunun beklenen değeri cinsinden bir üst sınır bulun.
2. İspat, $\sum_i p_i = 1$ olduğunu nerede kullanır?
:::
