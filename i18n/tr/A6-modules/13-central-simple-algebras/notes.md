---
title: Notlar
source: content/A6-modules/13-central-simple-algebras/notes.md
source_hash: "713fcb38"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Hamilton kuaterniyonları 1843'te buldu ve 1844'te tanımladı [@hamilton1844]. Frobenius 1878'de $\mathbb{R}$, $\mathbb{C}$ ve $\mathbb{H}$ dışında gerçek sayılar üzerinde bölme cebiri olmadığını gösterdi [@frobenius1878]. Bu, @thm:csa-frobenius teoremidir. Wedderburn, @thm:csa-little-wedderburn sonucunu 1905'te ispatladı [@wedderburn1905]. Dickson aynı yıl bir ispat verdi. @sec:csa-little-wedderburn kısmındaki sınıf denklemiyle ispat, Witt'in 1931 tarihli ispatıdır [@witt1931].

Skolem @thm:csa-skolem-noether sonucunu 1927'de ispatladı [@skolem1927]. Noether cebirlere modüller yoluyla yaklaştığı çalışmasında bu sonucu 1933'te yeniden buldu [@noether1933]. Brauer cebir sınıflarının grubunu 1929'da tanımladı [@brauer1929] ve @exr:csa-brauer1929 alıştırmasındaki gibi bunların parçalanma cisimlerini inceledi. Brauer, Hasse ve Noether 1932'de bir sayı cismi üzerindeki her merkezî bölme cebirinin devirli olduğunu ispatladı [@brauerhassenoether1932]. Albert aynı sonucu Hasse ile çalışmasında buldu.

## Buradan nereye

A10, Galois kohomolojisiyle $\operatorname{Br}(L/k) \cong H^2(G, L^\times)$ grubunu hesaplar; yerel ve global cisimlerin Brauer gruplarını ise T6 bulur. A8, cebirsel kapalı olmayan cisimler üzerindeki temsiller için @thm:csa-little-wedderburn ve @thm:csa-skolem-noether sonuçlarını kullanır. Bölüm 14, Brauer denkliğinin Morita denkliği olduğunu gösterir: $A$ ve $M_n(A)$ aynı modüllere sahiptir.

Mathlib'de [@mathlib2026] `QuaternionAlgebra R a b c` için $i^2 = a + bi$ ve $j^2 = c$ olur, dolayısıyla $(a, b)_k$ cebiri `ℍ[k, a, 0, b]` ile verilir ve `ℍ[k, a, b]` diye yazılır. `Quaternion.normSq`, `ℍ[R]` cebirinin normudur, yani @eq:csa-norm eşitliğinin $a = b = -1$ durumudur. `Quaternion.instDivisionRing` ise sıralı bir cisim üzerinde `ℍ[R]` cebirini bir bölme halkası yapar. `Algebra.IsCentral` ve `IsSimpleRing` birlikte @def:csa-central-simple tanımını verir. `Subalgebra.centralizer` ise @def:csa-centralizer tanımıdır. `IsBrauerEquivalent` @def:csa-brauer-equivalence tanımıdır. `BrauerGroup K` sınıfların kümesidir ve @thm:csa-brauer-group içindeki grup işlemi henüz yoktur. `littleWedderburn` örneği @thm:csa-little-wedderburn teoremidir. Mathlib'de yapılan bir aramada Skolem-Noether teoremi, çift merkezleyen teoremi ya da Frobenius teoremi bulunmaz.

## Başka kitaplar

[@lam2001], bölme halkalarını Bölüm 5'te ele alır: Wedderburn'ün küçük teoremi, kuaterniyon ve devirli cebirler, ayrıca Skolem-Noether ve çift merkezleyen teoremleriyle maksimal alt cisimler.
