---
title: "Trotter çarpım formülü"
source: content/N12-spectral-theory/05-stone-theorem/07-ston-trotter.md
source_hash: "4d22dc36"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H = -\Delta + V$ Hamilton operatörü, grupları açık olarak bilinen iki operatörün toplamıdır: $e^{-it(-\Delta)}$ bir Fourier çarpanıdır, $e^{-itV}$ ise bir fonksiyonla çarpmadır. Toplamın grubu, kısa zamanlar üzerinden çarpımların limitidir.

::: theorem thm:ston-trotter (Trotter çarpım formülü)
$A$ ve $B$ öz-eşlenik olsun ve $C = A + B$'nin $D(A) \cap D(B)$ üzerinde öz-eşlenik olduğunu varsayalım. O zaman her $x \in \mathcal{H}$ ve gerçek $t$ için şu geçerlidir:
$$ e^{itC} x = \lim_{n \to \infty} \big( e^{itA/n} e^{itB/n} \big)^n x . $$ {#eq:ston-trotter}
:::

Buna **öz-eşlenik operatörler için Trotter çarpım formülü** (Trotter product formula for self-adjoint operators) denir.

::: proof
$S(s) = e^{isA} e^{isB}$ ve $V(s) = e^{isC}$ olsun; bunlar üniter operatörlerdir. *Adım 1.* $x \in D(C) = D(A) \cap D(B)$ için,
$$ \frac{S(s) x - x}{s} = e^{isA} \frac{e^{isB} x - x}{s} + \frac{e^{isA} x - x}{s} \to i B x + i A x = i C x $$
yakınsaması, $\lVert e^{isA} z_s - z \rVert \le \lVert z_s - z \rVert + \lVert e^{isA} z - z \rVert$ olduğundan, @prop:ston-exp önermesinin 2. maddesi gereğince $s \to 0$ iken geçerlidir. Ayrıca $(V(s) x - x)/s \to i C x$'tir, dolayısıyla $x \in D(C)$ için $\phi_s x = (S(s) - V(s)) x / s \to 0$ olur.

*Adım 2: teleskopik toplam.* $\tau = t/n$ için,
$$ S(\tau)^n - V(\tau)^n = \sum_{k = 0}^{n - 1} S(\tau)^k \big( S(\tau) - V(\tau) \big) V(\tau)^{n - 1 - k} , $$
ve $V(\tau)^n = V(t)$'dir. $S(\tau)$ üniter olduğundan şu elde edilir:
$$ \lVert (S(\tau)^n - V(t)) x \rVert \le n \max_{0 \le k < n} \lVert (S(\tau) - V(\tau)) V(k\tau) x \rVert \le |t| \sup_{|r| \le |t|} \lVert \phi_\tau V(r) x \rVert . $$

*Adım 3: düzgünlük.* $C$ kapalı olduğundan, $\lVert x \rVert_C = \lVert x \rVert + \lVert C x \rVert$ grafik normuyla $D(C)$ bir Banach uzayıdır ve her $\phi_s$, bu uzaydan $\mathcal{H}$'ye, normu en çok $2/|s|$ olan sınırlı bir operatördür. 1. adım gereğince her $x \in D(C)$ için $\phi_{t/n} x \to 0$'dır, dolayısıyla Banach-Steinhaus teoremi (@thm:omap-banach-steinhaus) gereğince $\phi_{t/n}$'lerin $D(C)$'den $\mathcal{H}$'ye normları bir $M$ ile sınırlıdır. $x \in D(C)$ olsun. $r \mapsto V(r) x$ dönüşümü, @prop:ston-exp önermesinin 3. maddesi gereğince $C V(r) x = V(r) C x$ olduğundan, grafik normlu $D(C)$'ye süreklidir, dolayısıyla $Q = \{ V(r) x : |r| \le |t| \}$ kümesi $D(C)$'de kompakttır. $Q$'yu $q_1, \dots, q_m$ çevresinde, grafik normunda $\varepsilon$ yarıçaplı sonlu sayıda yuvarla örtmek $\sup_{q \in Q} \lVert \phi_{t/n} q \rVert \le M \varepsilon + \max_j \lVert \phi_{t/n} q_j \rVert$ verir ve maksimum $0$'a yakınsar. Demek ki 2. adımın sınırı $0$'a yakınsar ve @eq:ston-trotter, $x \in D(C)$ için geçerlidir.

*Adım 4.* $S(t/n)^n - V(t)$ operatörlerinin normu en çok $2$'dir ve bunlar yoğun $D(C)$ kümesi üzerinde güçlü anlamda $0$'a yakınsar. Bir $3\varepsilon$ argümanı bunu her $x$'e genişletir.
:::

Hata komütatörden gelir. Sınırlı $A$ ve $B$ için kuvvet serileri şunu verir:
$$ e^{i\tau A} e^{i\tau B} - e^{i\tau (A + B)} = -\frac{\tau^2}{2} [A, B] + O(\tau^3) , \qquad [A, B] = A B - B A , $$ {#eq:ston-lie-error}
dolayısıyla bu Lie parçalanışının $n$ adımı, en çok yaklaşık $\frac{t^2}{2n} \lVert [A, B] \rVert$ kadar bir toplam hata yapar. $e^{i\tau A/2} e^{i\tau B} e^{i\tau A/2}$ Strang parçalanışı ile $e^{i\tau(A + B)}$, $O(\tau^3)$ farkıyla aynıdır, dolayısıyla toplam hatası $O(1/n^2)$'dir (@exr:ston-strang-order). @fig:ston-trotter içindeki resim iki hızı da gösteriyor.

::: figure fig:ston-trotter {fig=n12-ston-trotter width=0.95}
(a) $A = \sigma_x$, $B = \sigma_z$ Pauli matrisleri için $t = 1$'de Lie ve Strang parçalanışlarının hataları, logaritmik eksenlerde, $0.70/n$ ve $0.27/n^2$ ile (kesikli). (b) $n$'deki hatanın $2n$'deki hataya oranları; bunlar $2$'ye ve $4$'e yakınsar.
:::

$A + B$ üzerindeki varsayım, $B$ sınırlı iken geçerlidir, çünkü o zaman @prop:sadj-sum-product önermesinin 3. maddesi gereğince $(A + B)^* = A^* + B = A + B$'dir; Bölüm 7'nin Kato-Rellich teoremi gereğince, $B$, $A$'ya göre küçük iken de geçerlidir. Kato, formülün yarı gruplar için bir biçimini ispatladı: $A \dotplus B$ form toplamı (Bölüm 6) yoğun tanımlı olan $A, B \ge 0$ için güçlü anlamda $(e^{-tA/n} e^{-tB/n})^n \to e^{-t(A \dotplus B)}$'dir. $A = -\Delta$ ve $B = V$ ile bu, P rafının Feynman-Kac formülüne götürür.

::: check chk:ston-trotter
1. $A$ ve $B$ köşegen $2 \times 2$ matrisler olsun. Her $n$ için $(e^{itA/n} e^{itB/n})^n = e^{it(A + B)}$ olduğunu kontrol edin.
2. Üç üstel fonksiyonu $\tau^2$ mertebesindeki terimlere kadar açarak, sınırlı $A$ ve $B$ için @eq:ston-lie-error eşitliğini ispatlayın.
:::
