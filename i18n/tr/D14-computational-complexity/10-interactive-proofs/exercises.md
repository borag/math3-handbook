---
title: Alıştırmalar
source: content/D14-computational-complexity/10-interactive-proofs/exercises.md
source_hash: "096235c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ipsp-three-graphs {level=1}
$n \geq 1$ olmak üzere üç $G_0, G_1, G_2$ çizgesinin köşeleri $1, \dots, n$'dir. Bunlardan hiçbir ikisinin izomorf olmadığına ikna olmak istiyorsunuz. $i \in \{0, 1, 2\}$'yi ve bir $\pi$ permütasyonunu düzgün dağılımla seçiyor, $\pi(G_i)$'yi gönderiyor ve $i$ cevabını kabul ediyorsunuz. Çizgelerden tam olarak ikisi izomorfsa ve üçü de izomorfsa bir ispatlayıcının en iyi şansı ne kadardır? Kaç çalıştırma hatayı en çok $\frac13$'e indirir?
:::

::: exercise exr:ipsp-few-coins {level=1}
$\mathrm{NP} \subseteq \mathrm{MA}$ olduğunu $0$ hatayla gösterin. Sonra şunu gösterin: @def:ipsp-am, Madde 1'deki $D$, bir $c$ sabiti ve bütün $n \geq 2$ için, $r$'nin yalnızca ilk $\lfloor c \log n \rfloor$ harfine bakıyorsa küme $\mathrm{NP}$ içindedir.
:::

::: exercise exr:ipsp-product {level=1}
$A, B \in \mathrm{IP}$ olsun. İki doğrulayıcıyı art arda çalıştırarak $A \cap B$ ve $A \cup B$'nin $\mathrm{IP}$ içinde olduğunu gösterin.
:::

::: exercise exr:ipsp-clause {level=1}
$x_1 \lor \lnot x_2 \lor x_3$ tümcesinin polinomunu @eq:ipsp-arithmetic ile bulun ve açın. $\{0, 1\}^3$ üzerinden toplamı nedir ve neden? $\lor$ kuralı $x_1 \lor x_1$ için ne verir?
:::

::: exercise exr:ipsp-colours {level=2}
Bir kırmızı ve bir yeşil topunuz var; toplar bunun dışında aynıdır. Arkadaşınız renkleri göremiyor ve topların farklı olduğuna inanmıyor. Arkadaşınızı en çok $10^{-6}$ hatayla ikna eden bir protokol betimleyin. @thm:ipsp-gni içindeki çizgelere, permütasyona ve paraya ne karşılık gelir? Arkadaşınız sonunda hâlâ neyi bilmez?
:::

::: exercise exr:ipsp-one-sided {level=2}
(a) $\mathrm{IP}$ içindeki her kümenin tamlığı $1$ olan bir doğrulayıcısı olduğunu gösterin. (b) Sağlamlık hatası $0$ ve tamlığı $\frac23$ olan bir doğrulayıcısı varsa bir kümenin $\mathrm{NP}$ içinde olduğunu gösterin.
:::

::: exercise exr:ipsp-gap {level=2}
$s$, $s(n) \geq 1$ olan bir polinom ve $a(n)$, $1^n$'den polinom zamanda hesaplanan, $[0, 1]$ içinde bir rasyonel sayı olsun. @def:ipsp-am, Madde 1'i değiştirin: $x \in A$ için en az bir $y$'nin olasılığı en az $a(n) + \frac{1}{s(n)}$, $x \notin A$ için her $y$'nin olasılığı en çok $a(n)$ olsun. Sınıfın hâlâ $\mathrm{MA}$ olduğunu gösterin.
:::

::: exercise exr:ipsp-conp-am {level=2}
Sağlayan ataması olmayan 3-CNF'lerin kümesinin, en çok $100$ mesajlı ve hataları en çok $\frac13$ olan, açık paralı bir protokolü olduğunu varsayalım. $\mathrm{PH} = \Sigma_2^p$ olduğunu gösterin. @sec:ipsp-sum-check neden böyle bir protokol vermez?
:::

::: exercise exr:ipsp-triangles {level=2}
Bir çizgenin, $l \geq 1$ olmak üzere, $l$ uzunluğundaki kelimelerle adlandırılmış $n = 2^l$ köşesi vardır. Üçgenlerinin sayısını, her değişkene göre derecesi en çok $2$ olan bir polinomun $\{0, 1\}^{3l}$ üzerinden bir toplamıyla yazın. $3l$ turlu ve hatası en çok $\frac13$ olan öyle bir protokol verin ki dürüst ispatlayıcı $n$'ye göre polinom zaman kullansın ve doğrulayıcı, bir asalın aranması dışında, $O(n^2 l)$ kez çarpma ve toplama yapsın.
:::

::: exercise exr:ipsp-three-values {level=2}
Toplam denetimi protokolünü, bir $p \geq 3$ asalı için, $\{0, 1\}^n$ yerine $\{0, 1, 2\}^n$ üzerinden toplamlar için değiştirin. Hata nedir? $g$ orada yalnızca $0$ ve $1$ değerlerini alıyorsa protokol hangi $p$'ler için $g(x) = 1$ olan $x \in \{0, 1, 2\}^n$'lerin sayısını ispatlar?
:::

::: exercise exr:ipsp-prover-power {level=2}
$\mathrm{\#P}$ içindeki bir kâhinin @thm:ipsp-sharp-sat protokolünün dürüst ispatlayıcısı için yeterli olduğunu gösterin: böyle bir kâhini olan deterministik bir makine cevapları polinom zamanda hesaplar.
:::

::: exercise exr:ipsp-degree {level=2}
$n \geq 2$ olsun. (a) $\forall_2 \forall_3 \cdots \forall_n \, x_1$'i, doğrusallaştırma olmadan, tam sayılar üzerinde bir polinom olarak hesaplayın. (b) $\Lambda_1 \forall_2 \Lambda_1 \forall_3 \cdots \Lambda_1 \forall_n \, x_1$ satırını hesaplayın. (c) Bir doğrulayıcı bir $p \leq 2^{n-1}$ asalını kullanıyor ve doğrusallaştırma yapmıyor. Sağlamlık ispatı neden hiçbir şey söylemez?
:::

::: exercise exr:ipsp-np-bpp {level=2}
$\mathrm{NP}^{\mathrm{BPP}} \subseteq \mathrm{MA}$ olduğunu gösterin; burada $\mathrm{NP}^{\mathrm{BPP}}$, $B \in \mathrm{BPP}$ olan bütün $\mathrm{NP}^B$'lerin birleşimidir.
:::

::: exercise exr:ipsp-perfect {level=3}
$\mathrm{MA}$ içindeki her kümenin @def:ipsp-am içindeki gibi, her $x \in A$ için en az bir $y$'nin $1$ olasılıkla kabul edildiği bir protokolü olduğunu gösterin. Buradan $\mathrm{MA} \subseteq \Sigma_2^p$ sonucunu çıkarın. (İpucu: Merlin, @thm:bppr-sigma-two içindeki gibi, kaydırmalar da gönderir.)
:::

::: exercise exr:ipsp-no-toda {level=3}
$\mathrm{PH} \subseteq \mathrm{IP}$ olduğunu, @thm:shrp-toda ve @thm:spcx-tqbf olmadan iki yolla ispatlayın: (a) @lem:ipsp-shen ve @thm:phie-sigma-sat içindeki tam kümelerle; (b) @thm:ipsp-sharp-sat ve @thm:shrp-ph-parity ile.
:::

::: exercise exr:ipsp-upper {level=4}
$S \neq \emptyset$ olmak üzere $S \subseteq \{0, 1\}^m$ olsun. Doğrulayıcının elinde $S$'nin, ispatlayıcının görmediği, düzgün dağılımlı rastgele bir $r$ elemanı vardır. İspatlayıcı bir $K \geq 1$ tam sayısı için $|S| \leq K$ olduğunu iddia ediyor. Doğrulayıcı $2^{k-1} < 4K \leq 2^k$ olan $k$'yi ve $2$ modülüne göre rastgele bir $h(y) = (a_1 \cdot y + b_1, \dots, a_k \cdot y + b_k)$ afin dönüşümü seçiyor. $h$'yi ve $h(r)$'yi gönderiyor ve ispatlayıcı $r$ cevabını verirse kabul ediyor.

1. $|S| \leq K$ için bir ispatlayıcının en az $\frac34$ olasılıkla doğru cevap verdiğini gösterin.
2. Her $S$ ve her ispatlayıcı için olasılığın en çok $\frac{2^k}{|S|}$ olduğunu gösterin. $|S| \geq 32K$ için bundan ne çıkar?
3. İspatlayıcı $r$'yi görürse ne yapabilir?
:::

::: exercise exr:ipsp-liar {level=2 compute=true}
$p = 101$ ile @ex:ipsp-sum toplamını ve yanlış $5$ iddiasını alın. $x_1, x_2, x_3$'e göre dereceler $2, 1, 1$'dir. (a) `SumCheck`'i `Liar`'a karşı, ikisi için tek bir `rand.New(rand.NewPCG(10, 7))` kaynağıyla $100\,000$ kez çalıştırın. Yalancı kaç kez kazanır? (b) Bir yalancının kazanabileceği en büyük olasılığı hesaplayın. (c) $\frac{2 + 1 + 1}{p}$ sınırının en çok $\frac{1}{1000}$ olduğu en küçük asalı bulun.
:::

::: exercise exr:ipsp-lean {level=2 lean=true}
Toplam denetimi protokolünün bir turunun sağlam olduğunu Lean'de ispatlayın. $t$ mesajının ve gerçek $s$ polinomunun derecesi en çok $d$ olsun ve $0$ ile $1$'deki değerlerinin toplamları farklı olsun. O zaman sonlu $F$ cisminin en çok $d$ noktasında aynı değeri alırlar.

```lean
import Mathlib.Algebra.Polynomial.Roots

open Polynomial

theorem one_round {F : Type*} [Field F] [Fintype F] [DecidableEq F] (s t : F[X]) (d : ℕ)
    (hs : s.natDegree ≤ d) (ht : t.natDegree ≤ d)
    (h : t.eval 0 + t.eval 1 ≠ s.eval 0 + s.eval 1) :
    (Finset.univ.filter fun r => t.eval r = s.eval r).card ≤ d := by
  sorry
```
:::
