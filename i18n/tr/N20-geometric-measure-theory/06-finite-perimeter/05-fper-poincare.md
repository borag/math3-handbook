---
title: Yuvarlar üzerinde iki eşitsizlik
source: content/N20-geometric-measure-theory/06-finite-perimeter/05-fper-poincare.md
source_hash: "3954ae7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir küme, sınırının büyük bir parçasını bir $B$ yuvarının dışında gizleyebilir. İçeride ne kadar sınırı olmak zorundadır? $E$, $B$'nin bir yarısını dolduruyorsa $B$ içindeki sınır iki yarıyı birbirinden ayırmalıdır. Bu kısım bu önermeyi kesin hâle getirir. Sonuç, bir kümenin yerel incelemesinin ana aracıdır.

Bir $B$ yuvarı ve $u \in L^1(B)$ için $u_B = \frac{1}{|B|} \int_B u \, dx$ ortalama olsun.

::: theorem thm:fper-poincare (BV fonksiyonları için Poincaré eşitsizliği)
Yalnızca $n$'ye bağlı öyle bir $C$ sabiti vardır ki $\mathbb{R}^n$ içindeki $r$ yarıçaplı her $B$ yuvarı ve her $u \in BV(B)$ için şu sağlanır:
$$ \int_B |u - u_B| \, dx \le C r \, |Du|(B) , $$ {#eq:fper-poincare}
ve $n \ge 2$ için ayrıca şu sağlanır:
$$ \Big( \int_B |u - u_B|^{n/(n-1)} \, dx \Big)^{(n-1)/n} \le C \, |Du|(B) . $$ {#eq:fper-sobolev-poincare}
:::

::: proof
$u \in W^{1,1}(B)$ için her iki eşitsizlik de $p = 1$ ile @cor:esm-sobolev-poincare içindedir, çünkü $|Du|(B) = \int_B |\nabla u|$ olur. $u \in BV(B)$ için $u_h$ dizisini $U = B$ ile @thm:fper-approximation içindeki gibi alalım. $u_h$'nin ortalamaları $u_B$'ye yakınsar ve $(u_h)$'nin bir alt dizisi $u$'ya hemen her yerde yakınsar. Fatou lemması gereğince $u$ için sol taraf, $u_h$ için sol tarafların alt limitinden büyük değildir. Sağ taraflar $C r |Du|(B)$ ve $C |Du|(B)$ değerlerine yakınsar.
:::

@eq:fper-sobolev-poincare eşitsizliğindeki sabitte $r$ çarpanı yoktur. Her iki taraf aynı biçimde ölçeklenir: $u_\lambda(x) = u(\lambda x)$ ise her ikisi de $\lambda^{1 - n}$ çarpanını alır.

::: theorem thm:fper-relative (Göreli izoperimetrik eşitsizlik)
$n \ge 2$ olsun. Öyle bir $C(n)$ sabiti vardır ki her $B \subset \mathbb{R}^n$ yuvarı ve her ölçülebilir $E$ kümesi için şu sağlanır:
$$ \min \big( |E \cap B|, |B \setminus E| \big)^{(n-1)/n} \le C(n) \, P(E; B) . $$ {#eq:fper-relative}
Buna **göreli izoperimetrik eşitsizlik** (relative isoperimetric inequality) denir.
:::

::: proof
$P(E; B) < \infty$ olsun, çünkü aksi hâlde gösterilecek bir şey yoktur. $E \cap B$ ve $B \setminus E$ kümelerinin $B$ içindeki çevreleri aynıdır. Bu yüzden $m = \frac{|E \cap B|}{|B|} \le \frac12$ olduğunu varsayabiliriz. $m$ sayısı $1_E$'nin $B$ üzerindeki ortalamasıdır ve $E$ üzerinde $1_E - m = 1 - m \ge \frac12$ olur. $q = \frac{n}{n-1}$ ile @eq:fper-sobolev-poincare eşitsizliği şunu verir:
$$ \tfrac12 |E \cap B|^{1/q} \le \Big( \int_B |1_E - m|^q \, dx \Big)^{1/q} \le C \, P(E; B) . $$
Böylece @eq:fper-relative eşitsizliği $C(n) = 2C$ ile sağlanır.
:::

*Göreli* sözcüğü, @fig:fper-relative (a) içindeki gibi, yalnızca $B$'nin içindeki sınırı saydığımızı söyler. Sabit, yarıçapa da merkeze de bağlı değildir. $n = 1$ için soldaki kuvvet $0$ olurdu. Teoremin yerine, bir $B$ aralığı için şu geçerlidir: $E \cap B$ ve $B \setminus E$ kümelerinin her ikisi de pozitif ölçülüyse $P(E; B) \ge 1$ olur. Bu, @prop:fper-line önermesinden çıkar.

::: figure fig:fper-relative {fig=n20-fper-relative width=0.95}
(a) Yarım açısı $\alpha = 60°$ olan bir kiriş, diski eşit olmayan iki parçaya ayırır. $P(E; B)$ içinde yalnızca kiriş sayılır. (b) $\alpha$'nın fonksiyonu olarak @eq:fper-chord oranı.
:::

::: example ex:fper-chord (Bir diskin kirişleri)
$B$, düzlemde $r$ yarıçaplı bir disk olsun ve $E$, @fig:fper-relative içindeki gibi, bir kirişin kestiği küçük parça olsun. Kiriş merkezden $2\alpha \le \pi$ açısı altında görülüyorsa $|E| = r^2(\alpha - \sin \alpha \cos \alpha)$ ve $P(E; B) = 2r \sin \alpha$ olur. @eq:fper-relative eşitsizliğinin iki tarafının sabit olmadan oranı şudur:
$$ \frac{|E|^{1/2}}{P(E; B)} = \frac{\sqrt{\alpha - \sin \alpha \cos \alpha}}{2 \sin \alpha} . $$ {#eq:fper-chord}
Bir çap için bu oran $\frac12 \sqrt{\frac\pi2} = 0.6267$ olur. Dolayısıyla $C(2)$ bu sayıdan küçük olamaz. Kısa kirişler için oran $0$'a yakınsar, çünkü ince bir parçanın alanı kirişine göre küçüktür. Bu sayı $r$'yi içermez.
:::

Yuvar bütün uzaya büyürse teorem $E$'nin büyüklüğü hakkında bir şey söyler.

::: corollary cor:fper-one-finite (Bir taraf sonludur)
$n \ge 2$ ve $P(E) < \infty$ olsun. O zaman $|E| < \infty$ veya $|\mathbb{R}^n \setminus E| < \infty$ olur.
:::

::: proof
$M = (C(n) P(E))^{n/(n-1)}$ olsun. Her $r > 0$ için $|E \cap B(0, r)|$ ve $|B(0, r) \setminus E|$ sayılarından biri en çok $M$'dir. İki durumdan biri istenildiği kadar büyük $r$ değerleri için gerçekleşir. Bu durumda bütün kümenin ölçüsü en çok $M$'dir, çünkü sayılar $r$ ile birlikte artar.
:::

$\mathbb{R}$ içindeki bir yarı doğrunun çevresi $1$'dir, bu yüzden bu sonuç $n = 1$ için yanlıştır.

::: check chk:fper-poincare
1. $P(E; B) = 0$ ise @eq:fper-relative ne söyler?
2. $B$ yerine ayrık iki yuvarın birleşimi alınırsa @eq:fper-relative bir sabitle doğru olur mu?
3. @ex:fper-chord örneğinde $E$, $B$'nin içinde küçük bir disk olsun. Oran nedir?
:::
