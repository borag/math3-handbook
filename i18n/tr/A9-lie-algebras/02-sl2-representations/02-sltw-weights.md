---
title: "Ağırlıklar ve ilkel vektörler"
source: content/A9-lie-algebras/02-sl2-representations/02-sltw-weights.md
source_hash: "8e0e5d5a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## h'nin özdeğerleri

$V$, $\mathfrak{sl}_2$ üzerinde bir modül olsun. Bölüm 1'deki gibi, $x \in \mathfrak{sl}_2$'nin $v \in V$ üzerindeki etkisi için $xv$ yazarız. O zaman $ef$ gibi bir kelime $v \mapsto e(fv)$ bileşke operatörü, $f^k$ ise $k$ kez uygulanan $f$ demektir.

::: definition def:sltw-weight ($\mathfrak{sl}_2$ üzerinde bir modülün ağırlıkları)
$V$, $\mathfrak{sl}_2$ üzerinde bir modül ve $\lambda \in \mathbb{C}$ olsun. Şunu koyun:
$$ V_\lambda = \{ v \in V : hv = \lambda v \} . $$
$V_\lambda \ne 0$ ise $\lambda$, $V$'nin bir [ağırlık]{.idx}ıdır ve $V_\lambda$ onun ağırlık uzayıdır.
:::

::: lean def:sltw-weight
:::

Demek ki bir ağırlık $h$'nin bir [[eigenvalue|özdeğeridir]], bir ağırlık uzayı ise bir özuzaydır. Ağırlık sözünü kullanırız, çünkü Bölüm 6 $h$'nin yerine birbiriyle değişmeli elemanlardan oluşan bütün bir alt cebir koyar ve orada bir ağırlık bu alt cebir üzerinde bir doğrusal fonksiyondur.

::: proposition prop:sltw-raise-lower (Yükseltme ve alçaltma)
$V$, $\mathfrak{sl}_2$ üzerinde bir modül ve $\lambda \in \mathbb{C}$ olsun. O zaman $eV_\lambda \subseteq V_{\lambda + 2}$ ve $fV_\lambda \subseteq V_{\lambda - 2}$'dir.
:::

::: proof
$hv = \lambda v$ olsun. Modül kuralı gereğince $h(ev) - e(hv) = [h, e]v = 2ev$'dir, dolayısıyla $h(ev) = \lambda ev + 2ev = (\lambda + 2)ev$'dir. Aynı biçimde $h(fv) = f(hv) + [h, f]v = (\lambda - 2)fv$'dir.
:::

::: lean prop:sltw-raise-lower
:::

Yalnızca parantezler kullanılır, dolayısıyla önerme her boyuttaki modüller için, her cisim üzerinde geçerlidir. $ev$ vektörü $0$ olabilir. Önerme $\lambda + 2$'nin bir ağırlık olduğunu söylemez.

## e'nin sıfırladığı vektörler

::: definition def:sltw-primitive (İlkel vektör)
$\mathfrak{sl}_2$ üzerinde bir $V$ modülünde, $hv = \lambda v$ ve $ev = 0$ olan, sıfırdan farklı bir $v \in V$'ye, ağırlığı $\lambda$ olan bir **ilkel vektör** (primitive vector) denir.
:::

::: lean def:sltw-primitive
:::

Derecesi $m$ olan polinomların modülünde $x^m$ tek terimlisi, ağırlığı $m$ olan bir ilkel vektördür. Birçok kitap en yüksek ağırlık vektörü ya da maksimal vektör der.

::: proposition prop:sltw-primitive-exists (İlkel vektörler vardır)
$\mathfrak{sl}_2(\mathbb{C})$ üzerinde sonlu boyutlu ve sıfırdan farklı her $V$ modülü bir ilkel vektör içerir.
:::

::: proof
$\mathbb{C}$ cebirsel kapalı olduğundan $h$'nin, $hv = \lambda v$ olan bir $v$ özvektörü vardır. @prop:sltw-raise-lower gereğince $v, ev, e^2v, \dots$ vektörleri $V_\lambda, V_{\lambda+2}, V_{\lambda+4}, \dots$ içindedir. $\lambda + 2j$ sayıları birbirinden farklıdır. Farklı özdeğerlerin özvektörleri doğrusal bağımsızdır, dolayısıyla $e^jv$ vektörlerinin en çok $\dim V$ tanesi $0$ değildir. $j$, $e^jv \ne 0$ olan en büyük indis olsun. O zaman $e^jv$, ağırlığı $\lambda + 2j$ olan bir ilkel vektördür.
:::

::: lean prop:sltw-primitive-exists
:::

::: example ex:sltw-primitive-adjoint (İki modülde ilkel vektörler)
$\mathfrak{sl}_2$'nin [[adjoint-representation|adjoint modülünde]] ağırlıklar $2, 0, -2$, ağırlık vektörleri $e, h, f$'dir. $[e, e] = 0$, $[e, h] = -2e$ ve $[e, f] = h$ olduğundan $\operatorname{ad} e$'nin çekirdeği $\mathbb{C}e$'dir. Demek ki bir skaler çarpan farkıyla ilkel vektör yalnızca $e$'dir ve ağırlığı $2$'dir.

$\mathbb{C}^2 \otimes \mathbb{C}^2$ içinde, @eq:sltw-on-xy içindeki gibi, her çarpanın tabanı için $x, y$ yazın. $e(v \otimes w) = ev \otimes w + v \otimes ew$ etkisi $e(x \otimes x) = 0$ ve $e(x \otimes y - y \otimes x) = x \otimes x - x \otimes x = 0$ verir. Demek ki $x \otimes x$, ağırlığı $2$ olan bir ilkel vektördür; $x \otimes y - y \otimes x$ ise ağırlığı $1 - 1 = 0$ olan bir ilkel vektördür.
:::

## e'yi f'nin ötesine geçirmek

::: lemma lem:sltw-commutation (Komütasyon kuralları) {lean="none: this library has only the action on a primitive vector, not the rules for the operators"}
$\mathfrak{sl}_2$ üzerinde bir $V$ modülünün doğrusal operatörlerinin cebirinde, her $k \ge 1$ tam sayısı için
$$ [h, f^k] = -2k f^k, \qquad [e, f^k] = k f^{k-1}(h - k + 1) . $$ {#eq:sltw-commutation}
:::

::: proof
Her iki kural da operatörler için $[a, bc] = [a, b]c + b[a, c]$ özdeşliğini ve $k$ üzerinde tümevarımı kullanır. $k = 1$ için bunlar $[h, f] = -2f$ ve $[e, f] = h$'dir.

$k$ için geçerli olduklarını varsayalım. Birincisi için $[h, f^{k+1}] = [h, f^k]f + f^k[h, f] = -2kf^{k+1} - 2f^{k+1} = -2(k+1)f^{k+1}$'dir. İkincisi için
$$ [e, f^{k+1}] = [e, f^k]f + f^k[e, f] = kf^{k-1}(h - k + 1)f + f^kh . $$
$hf = fh - 2f = f(h - 2)$ olduğundan ilk terim $kf^k(h - 2 - k + 1) = kf^k(h - k - 1)$'dir. Toplam $f^k(kh - k(k + 1) + h) = (k + 1)f^k(h - k)$'dir; bu, $k + 1$ için kuraldır.
:::

İspat hiç bölme kullanmaz, dolayısıyla lemma her cisim üzerinde geçerlidir. Ağırlığı $\lambda$ olan bir $v$ ilkel vektörü üzerinde $f^kev$ terimi $0$'dır ve ikinci kural şu biçimi alır:
$$ e f^k v = k(\lambda - k + 1) f^{k-1} v . $$ {#eq:sltw-ef-primitive}
$\mathbb{C}$ üzerinde $k(\lambda - k + 1)$ katsayısı bir $k \ge 1$ için yalnızca $\lambda = k - 1$ ise, yani $\lambda$ en az $0$ olan bir tam sayı ise $0$'dır.

Bir sınama için $v = x^3$ ve $k = 2$ alın. O zaman $f^2v = 6xy^2$ ve $e(6xy^2) = 12x^2y$'dir. Formül $2(3 - 1)f(x^3) = 4 \cdot 3x^2y = 12x^2y$ verir.

::: check chk:sltw-weights
1. $v$'nin ağırlığı $5$ olsun. $0$ değillerse $f^3v$ ve $e^2fv$'nin ağırlıkları nedir?
2. $x^2y$ bir ilkel vektör müdür? $x^3 + x^2$ bir ilkel vektör müdür?
3. Ağırlığı $3$ olan bir $v$ ilkel vektörü için $ef^4v$'yi hesaplayın.
:::
