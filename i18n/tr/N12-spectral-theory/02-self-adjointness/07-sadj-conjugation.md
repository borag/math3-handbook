---
title: "Eşlenik alma dönüşümleri"
source: content/N12-spectral-theory/02-self-adjointness/07-sadj-conjugation.md
source_hash: "a1ebcf48"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eksiklik indekslerini hesaplamak zor olabilir, ama çoğu zaman yalnızca öz-eşlenik bir genişlemenin var olduğunu bilmek istenir. Von Neumann, $n_+ = n_-$ olmasını güvence altına alan bir simetri buldu. Model, $L^2$ üzerinde $u \mapsto \bar u$ karmaşık eşlenik almadır; bu, gerçek katsayılı her diferansiyel operatörle değişmelidir.

::: definition def:sadj-conjugation (Eşlenik alma dönüşümleri)
$\mathcal{H}$ üzerinde bir *eşlenik alma dönüşümü*, eşlenik doğrusal olan, yani $C(\lambda x + y) = \bar\lambda C x + C y$ olan, $C^2 = 1$ olan ve bütün $x, y \in \mathcal{H}$ için $\langle C x, C y \rangle = \langle y, x \rangle$ olan bir $C : \mathcal{H} \to \mathcal{H}$ dönüşümüdür.
:::

Demek ki $C$, normları koruyan birebir örten bir dönüşümdür ve $\langle C e_j, C e_k \rangle = \langle e_k, e_j \rangle$ olduğundan ortonormal bir sistemi ortonormal bir sisteme götürür. $L^2(X, \mu)$ üzerinde $C u = \bar u$ bir eşlenik alma dönüşümüdür; $\phi \circ \phi = \mathrm{id}$ olan, ölçüyü koruyan bir $\phi$ dönüşümü için $C u(x) = \overline{u(\phi(x))}$ de öyledir.

::: theorem thm:sadj-von-neumann-conjugation (Eşlenik alma dönüşümleri üzerine von Neumann teoremi)
$A$ simetrik olsun ve $C$, $C D(A) \subset D(A)$ ve $x \in D(A)$ için $A C x = C A x$ olan bir eşlenik alma dönüşümü olsun. O zaman $n_+ = n_-$'dir ve $A$'nın öz-eşlenik bir genişlemesi vardır.
:::

::: proof
Önce, $C$ aynı anlamda $A^*$ ile de değişmelidir. $y \in D(A^*)$ ve $x \in D(A)$ olsun. $\langle C u, C v \rangle = \langle v, u \rangle$ ve $C^2 = 1$ iki kez kullanılınca şu elde edilir:
$$ \langle C y, A x \rangle = \langle C A x, y \rangle = \langle A C x, y \rangle = \overline{\langle y, A C x \rangle} = \overline{\langle A^* y, C x \rangle} = \langle C x, A^* y \rangle = \langle C A^* y, x \rangle . $$
Demek ki $C y \in D(A^*)$ ve $A^* C y = C A^* y$'dir. $A^* u = i u$ ise $A^* C u = C(i u) = -i C u$'dur, dolayısıyla $C$, $K_+$'yı $K_-$'nin içine ve aynı biçimde $K_-$'yi $K_+$'nın içine götürür. $C^2 = 1$ olduğundan $C$, $K_+$'yı $K_-$ üzerine götürür ve $K_+$'nın ortonormal bir tabanını $K_-$'nin ortonormal bir tabanına taşır. Buradan $n_+ = n_-$ çıkar. $\bar A$ kapanışının eksiklik alt uzayları aynıdır, dolayısıyla @thm:sadj-extensions gereğince öz-eşlenik bir genişlemesi vardır ve bu, $A$'nın bir genişlemesidir.
:::

::: example ex:sadj-real-sturm-liouville (Gerçek Sturm-Liouville operatörleri)
$I$ açık bir aralık, $I$ üzerinde $p > 0$ fonksiyonu $C^1$ sınıfından, $q$ da sürekli ve gerçek olsun ve $L^2(I)$'de $C_c^\infty(I)$ üzerinde $\tau u = -(p u')' + q u$ olsun. İki kısmi integrasyon bunun simetrik olduğunu gösterir ve $p$ ile $q$ gerçek olduğundan $\tau \bar u = \overline{\tau u}$'dur. $C u = \bar u$ ile @thm:sadj-von-neumann-conjugation gereğince, $I$'nın uçlarındaki davranışı ne olursa olsun, böyle her operatörün eksiklik indeksleri eşittir ve öz-eşlenik bir genişlemesi vardır. Örneğin $C_c^\infty(0, \infty)$ üzerindeki $-\frac{d^2}{dx^2}$'nin indeksleri $(1, 1)$'dir: $-u'' = \pm i u$'nun $\infty$'da karesi integrallenebilir olan çözümleri, $\omega = \frac{1 - i}{\sqrt 2}$ ve $\omega^2 = -i$ olmak üzere, $e^{-\omega x}$'in ve $e^{-\bar \omega x}$'in katlarıdır.
:::

Momentum $u \mapsto \bar u$ ile değişmeli değildir, çünkü $-i$ çarpanı işaret değiştirir. $(0, 1)$ üzerinde, $e^{-x}$'i $e^{x - 1}$'e götüren, $K_+$'dan $K_-$ üzerine olan $C u(x) = \overline{u(1 - x)}$ ile değişmelidir (@ex:sadj-momentum-extensions). $(0, \infty)$ üzerinde $(1, 0)$ indeksleri, hiçbir eşlenik alma dönüşümünün onunla değişmeli olmadığını gösterir.

::: check chk:sadj-conjugation
1. $C u(x) = \overline{u(1 - x)}$'in $L^2(0, 1)$ üzerinde bir eşlenik alma dönüşümü olduğunu kontrol edin.
2. $i$ ile çarpma $C u = \bar u$ ile değişmeli midir?
:::
