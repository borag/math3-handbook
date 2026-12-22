---
title: Alıştırmalar
source: content/A1-linear-algebra/06-linear-maps/exercises.md
source_hash: "ad7fb3b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:which-linear {level=1}
Bu dönüşümlerden hangileri doğrusaldır? Doğrusal olmayan her dönüşüm için iki kuraldan birini bozan vektörler bulun.

1. $\mathbb{R}^2$ üzerinde $T(x, y) = (x + y,\ xy)$
2. $\mathbb{R}^3$'ten $\mathbb{R}^2$'ye $T(x, y, z) = (2x - z,\ 0)$
3. $\mathcal{P}_2$'den $\mathbb{R}$'ye $p \mapsto p(0) + p(1)$
4. $\mathcal{P}_1$'den $\mathcal{P}_2$'ye $p \mapsto p^2$
5. Sabit bir $B$ matrisi için $\mathbb{R}^{2 \times 2}$ üzerinde $A \mapsto BA$
6. $\mathbb{R}^{2 \times 2}$ üzerinde $A \mapsto A^{\mathsf T}A$
:::

::: exercise exr:standard-matrices {level=1}
Her doğrusal dönüşümün standart matrisini bulun.

1. Düzlemin $\theta$ açısı kadar saat yönünün tersine dönmesi.
2. Düzlemin $y = x$ doğrusu üzerine izdüşümü. Bu izdüşüm $\mathbf{v}$'yi doğrunun en yakın noktasına gönderir.
3. $\mathbb{R}^3$'ten $\mathbb{R}^2$'ye $(x, y, z) \mapsto (x - y,\ 2z)$ dönüşümü.
4. $\mathbb{R}^3$'ten kendisine $(x, y, z) \mapsto (z, x, y)$ dönüşümü. Küpü nedir?
:::

::: exercise exr:matrix-in-bases {level=1}
$T \colon \mathcal{P}_2 \to \mathbb{R}^2$, $p$'yi $(p(0), p(1))$'e göndersin.

1. $T$'nin matrisini $\mathcal{P}_2$'nin $1, x, x^2$ tabanında ve $\mathbb{R}^2$'nin standart tabanında bulun.
2. Matrisini $\mathcal{P}_2$'nin $1, x, x(x - 1)$ tabanında ve $\mathbb{R}^2$'nin standart tabanında bulun.
3. $T$'nin çekirdeğini ikinci matristen okuyun ve rank-sıfırlık teoremini kontrol edin.
:::

::: exercise exr:kernels-images {level=2}
Her dönüşümün çekirdeğini ve görüntüsünü, ayrıca bunların boyutlarını bulun. Her durumda rank-sıfırlık teoremini kontrol edin.

1. $\mathcal{P}_4$ üzerinde ikinci türev $D^2$.
2. $\mathbb{R}^{3 \times 3}$ üzerinde iz.
3. $\mathbb{R}^{n \times n}$ üzerinde $A \mapsto A - A^{\mathsf T}$.
4. $M = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ için $\mathbb{R}^{2 \times 2}$ üzerinde $X \mapsto MX$.
:::

::: exercise exr:shift-polynomial {level=2}
$S \colon \mathcal{P}_2 \to \mathcal{P}_2$, $p(x)$'i $p(x + 1)$'e göndersin.

1. $S$'nin doğrusal olduğunu gösterin ve matrisini $1, x, x^2$ tabanında bulun.
2. $S$'nin tersinir olduğunu gösterin ve $S^{-1}$'in matrisini bulun.
3. $D$ türevinin matrisini $1,\ x + 1,\ (x + 1)^2$ tabanında bulun. Bunu $1, x, x^2$ tabanındaki matrisle karşılaştırın ve sonucu $DS = SD$ ile açıklayın.
:::

::: exercise exr:x-derivative {level=2}
$T \colon \mathcal{P}_3 \to \mathcal{P}_3$, $p$'yi $xp'$ polinomuna göndersin.

1. $T$'nin matrisini $1, x, x^2, x^3$ tabanında bulun.
2. $T$'nin çekirdeğini ve görüntüsünü bulun.
3. Hangi $c$ sayıları için $T - cI$ bir izomorfizmadır?
:::

::: exercise exr:projection-change {level=2}
$T$, düzlemin $y = 2x$ doğrusu üzerine izdüşümü olsun.

1. $T$'nin matrisini $(1, 2)$, $(-2, 1)$ tabanında bulun.
2. Standart matrisi $A$'yı bulmak için @thm:change-of-basis teoremini kullanın.
3. $A^2 = A$ olduğunu kontrol edin ve bunu resimle açıklayın.
:::

::: exercise exr:sequence-shifts {level=2}
$L$ ve $R$, @ex:linear-map-examples örneğindeki bütün dizilerin uzayında sola ve sağa kaydırmalar olsun.

1. $LR = I$ olduğunu ama $RL \neq I$ olduğunu gösterin.
2. $L$'nin, $R$'nin ve $RL$'nin çekirdeğini ve görüntüsünü bulun.
3. Sonlu boyutlu bir uzayda $ST = I$ ve $TS \neq I$ olacak biçimde $S$ ve $T$ operatörlerinin neden olmadığını açıklayın.
:::

::: exercise exr:isomorphism-basis {level=2}
$T \colon V \to W$ bir izomorfizma olsun ve $\mathbf{v}_1, \dots, \mathbf{v}_k$, $V$'nin vektörleri olsun. Şunları ispatlayın:

1. $\mathbf{v}_i$'ler doğrusal bağımsızsa $T\mathbf{v}_i$'ler de doğrusal bağımsızdır;
2. $\mathbf{v}_i$'ler $V$'yi geriyorsa $T\mathbf{v}_i$'ler $W$'yi gerer;
3. $V$'nin sonlu boyutlu her $U$ alt uzayı için, $T\mathbf{u}$ vektörlerinin $T(U)$ kümesi $W$'nin bir alt uzayıdır ve $\dim T(U) = \dim U$ olur.
:::

::: exercise exr:affine-moves {level=2}
Homojen koordinatlarda $3 \times 3$ matrisleri kullanın.

1. $y = 1$ doğrusuna göre yansımanın matrisini bulun.
2. $(1, 2)$ noktası etrafında saat yönünün tersine $90^\circ$ dönmenin matrisini bulun.
3. Bir nokta etrafında $\theta$ kadar dönmenin ardından başka bir nokta etrafında $-\theta$ kadar dönmenin bir öteleme olduğunu gösterin.
:::

::: exercise exr:rank-nullity-second-proof {level=3}
@thm:rank-nullity-maps teoreminin ikinci bir ispatı şöyledir. $\mathbf{w}_1, \dots, \mathbf{w}_r$, $\operatorname{im} T$'nin bir tabanı olsun, $T\mathbf{u}_i = \mathbf{w}_i$ olacak biçimde $\mathbf{u}_i$'leri seçin ve $\mathbf{k}_1, \dots, \mathbf{k}_q$, $\ker T$'nin bir tabanı olsun. $\mathbf{u}_1, \dots, \mathbf{u}_r, \mathbf{k}_1, \dots, \mathbf{k}_q$ listesinin $V$'nin bir tabanı olduğunu ispatlayın. Bu ispat neden önce $\operatorname{im} T$'nin sonlu boyutlu olduğunu bilmeyi gerektirir?
:::

::: exercise exr:kernel-equals-image {level=3}
1. Hiçbir $T \colon \mathbb{R}^3 \to \mathbb{R}^3$ doğrusal dönüşümünün $\ker T = \operatorname{im} T$ sağlamadığını ispatlayın.
2. $\ker T = \operatorname{im} T$ olan bir $T \colon \mathbb{R}^4 \to \mathbb{R}^4$ doğrusal dönüşümü bulun.
3. $\ker T = \operatorname{im} T$ koşulunun $T^2 = 0$ gerektirdiğini ve $T^2 = 0$ koşulunun $\operatorname{im} T \subseteq \ker T$ gerektirdiğini gösterin.
:::

::: exercise exr:product-rank {level=3 lean=true}
$T \colon V \to W$ ve $S \colon W \to U$ doğrusal olsun ve $V$ sonlu boyutlu olsun.

1. $\operatorname{rank}(ST) \le \operatorname{rank} S$ ve $\operatorname{rank}(ST) \le \operatorname{rank} T$ olduğunu ispatlayın.
2. Buradan matrisler için $\operatorname{rank}(AB) \le \min(\operatorname{rank} A, \operatorname{rank} B)$ sonucunu çıkarın.
3. Rankları 1 olan ve $AB = 0$ koşulunu sağlayan $2 \times 2$ boyutlu $A$ ve $B$ matrislerini bulun.
:::

::: exercise exr:st-and-ts {level=3 lean=true}
$T \colon V \to W$ ve $S \colon W \to V$ doğrusal olsun. $\lambda \neq 0$ sayısı ve $\mathbf{v} \neq \mathbf{0}$ vektörü için $ST\mathbf{v} = \lambda\mathbf{v}$ olduğunu varsayın.

1. $T\mathbf{v} \neq \mathbf{0}$ ve $TS(T\mathbf{v}) = \lambda\,T\mathbf{v}$ olduğunu ispatlayın.
2. $V = \mathbb{R}^2$ ve $W = \mathbb{R}$ olan bir örnekle önermenin $\lambda = 0$ için geçersiz olduğunu gösterin.

Bölüm 8 böyle bir $\lambda$'ya özdeğer der. Alıştırma, $ST$ ve $TS$'nin sıfırdan farklı özdeğerlerinin aynı olduğunu gösterir.
:::

::: exercise exr:space-of-maps {level=3}
$V$ ve $W$'nin sırasıyla $n$ vektörlü $\mathcal{B}$ ve $m$ vektörlü $\mathcal{C}$ tabanları olsun.

1. $T \mapsto [T]_{\mathcal{C}\mathcal{B}}$ dönüşümünün $\mathcal{L}(V, W)$ uzayından $\mathbb{R}^{m \times n}$ uzayına bir izomorfizma olduğunu gösterin.
2. Buradan $\dim \mathcal{L}(V, W) = mn$ sonucunu çıkarın.
3. Bir elemanı 1, diğer bütün elemanları 0 olan matrislere karşılık gelen doğrusal dönüşümleri betimleyin.
:::

::: exercise exr:rank-normal-form {level=3}
$T \colon V \to W$, rankı $r$ olan doğrusal bir dönüşüm olsun ve $\dim V = n$, $\dim W = m$ olsun.

1. $V$'nin bir $\mathcal{B}$ ve $W$'nin bir $\mathcal{C}$ tabanını öyle bulun ki $[T]_{\mathcal{C}\mathcal{B}}$ matrisinin $(1, 1), \dots, (r, r)$ yerlerindeki elemanları $1$, diğer bütün elemanları $0$ olsun. @thm:rank-nullity-maps teoreminin ispatını kullanın.
2. Buradan, $m \times n$ boyutlu iki $A$ ve $B$ matrisinin rankının aynı olmasının, tersinir $P$ ve $Q$ matrisleri için $B = Q^{-1}AP$ olmasına denk olduğunu çıkarın.
:::

::: exercise exr:hermite-interpolation {level=3}
$H \colon \mathcal{P}_3 \to \mathbb{R}^4$, $p$'yi $(p(0), p'(0), p(1), p'(1))$'e göndersin.

1. $H$'nin bir izomorfizma olduğunu ispatlayın. Yalnızca çekirdeğinin $\{\mathbf{0}\}$ olduğunu göstermeniz yeter.
2. $Hp = (1, 0, 0, 0)$ olan $p$ polinomunu bulun.
3. Sonucun, yazı tiplerinin ve araba gövdelerinin tasarımındaki gibi, iki noktadan verilen eğimlerle geçmesi gereken bir eğri için ne anlama geldiğini açıklayın.
:::

::: exercise exr:sylvester-rank {level=4 lean=true source=hornjohnson2013}
$A$, $m \times n$ boyutlu ve $B$, $n \times p$ boyutlu bir matris olsun. [Sylvester rank eşitsizliği]{.idx} olan şu eşitsizliği ispatlayın:
$$ \operatorname{rank} A + \operatorname{rank} B - n \le \operatorname{rank}(AB) . $$
@thm:rank-nullity-maps teoremini, $A$'nın $C(B)$ alt uzayı üzerindeki dönüşümüne uygulayın. Bu dönüşümün görüntüsü $C(AB)$'dir. Buradan $AB = 0$ olmasının $\operatorname{rank} A + \operatorname{rank} B \le n$ gerektirdiğini çıkarın ve her $r \le n$ için $AB = 0$ olan ve eşitliği sağlayan matrisler bulun.
:::

::: exercise exr:rodrigues-rotation {level=4 compute=true source=foley1990}
$\mathbf{k}$, $\mathbb{R}^3$'te bir birim vektör olsun ve $K$, @ex:standard-matrix örneğindeki $\mathbf{v} \mapsto \mathbf{k} \times \mathbf{v}$ dönüşümünün matrisi olsun.

1. $\mathbf{v} = (\mathbf{k} \cdot \mathbf{v})\mathbf{k} + \mathbf{v}_\perp$ yazın; burada $\mathbf{v}_\perp$, $\mathbf{k}$'ye ortogonaldir. $\mathbf{k}$ ekseni etrafında $t$ açısı kadar dönmenin $\mathbf{v}$'yi şu vektöre gönderdiğini gösterin:
$$ (\cos t)\,\mathbf{v} + (\sin t)\,\mathbf{k} \times \mathbf{v} + (1 - \cos t)(\mathbf{k} \cdot \mathbf{v})\,\mathbf{k} . $$
2. Buradan dönmenin matrisi için Rodrigues formülünü çıkarın: $R = (\cos t)I + (\sin t)K + (1 - \cos t)\,\mathbf{k}\mathbf{k}^{\mathsf T}$.
3. $(1, 1, 1)$ noktasından geçen eksen etrafında $120^\circ$ dönmenin $R$ matrisini hesaplayın ve $\mathbf{e}_1$'i $\mathbf{e}_2$'ye, $\mathbf{e}_2$'yi $\mathbf{e}_3$'e, $\mathbf{e}_3$'ü $\mathbf{e}_1$'e gönderdiğini gösterin.
4. $\mathbf{c}$ noktasından geçen ve yönü $\mathbf{k}$ olan doğru etrafında $t$ kadar dönmenin $4 \times 4$ matrisini veren bir program yazın. Programı test edin: doğrunun noktaları yerinde kalmalı ve $t = 120^\circ$ için matrisin üç kez uygulanması birim matrisi vermelidir.
:::

## Konuşalım

- Türevin neden doğrusal bir dönüşüm olduğunu ve integral sabitinin neden onun çekirdeği olduğunu bir arkadaşınıza açıklayın. Analizin hangi kuralları doğrusallığın iki kuralıdır?
- Bir matrisin ne olduğunu bir arkadaşınızla tartışın: bir sayı tablosu mu, yoksa iki tabanda yazılmış bir doğrusal dönüşüm mü? Tabanlar değişince ne değişir, ne aynı kalır?
- Düzlemde bir ötelemenin neden doğrusal olmadığını ve bir koordinat daha eklemenin onu nasıl doğrusal yaptığını bir çizimle açıklayın.
- Küçük bir proje: @sec:graphics kısmındaki matrisleri kullanarak bir küpü birkaç kamera konumundan perspektifle çizen bir program yazın ve resimleri yazdırın. Ayrıtların kaçış noktalarını bulun.
