---
title: "Karakterler ve ortogonallik bağıntıları"
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/index.md
source_hash: "a8758a03"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1'de üçgenin düzlemi $S_3$'e altı matris verdi; aynı düzlemin başka bir tabanı ise başka altı matris verir. @fig:chor-opening iki takımı da gösterir. Matrislerin elemanları farklıdır, ama her grup elemanının iki matrisinin izi aynıdır ve altı iz her iki satırda da $2, -1, -1, 0, 0, 0$'dır. Taban değişikliği izleri korur. İzlerin listesi, iki temsili birbirinden ayırt etmeye de yeter mi?

::: figure fig:chor-opening {fig=a8-chor-opening width=0.95}
$S_3$'ün, üçgenin düzlemine etki eden altı elemanı $1, r, r^2, s_1, s_2, s_3$. Üst satır bunların standart tabandaki matrislerini verir; burada $r$, $120^\circ$'lik dönmedir. Alt satır, iki köşe vektöründen oluşan $v_1, v_2$ tabanındaki matrislerini verir. Her çiftin altında ortak iz durur.
:::

Bu bölümün cevabı, $\mathbb{C}$ üzerinde, evettir. Bir temsilin karakteri $g \mapsto \operatorname{tr}\rho(g)$ fonksiyonudur. Karakter, eşlenik sınıfları üzerinde sabittir; direkt toplamları, dualleri ve tensör çarpımlarını fonksiyonların toplamlarına, karmaşık eşleniklerine ve çarpımlarına dönüştürür. Bu fonksiyonlar üzerindeki bir iç çarpım, indirgenemez temsillerin karakterlerini ortonormal yapar. Bölümü bu ortogonallik bağıntıları taşır. Bunlar her indirgenemez temsilin katlılığını, bir indirgenemezlik testini, indirgenemez temsillerin sayısını ve $|G| = \sum \chi(1)^2$ formülünü verir. Aynı olgular, grup cebirinin içinde merkezî idempotentler ve merkezî karakterler olarak görünür. Bir Go paketi iç çarpımları kesin olarak hesaplar ve bir karakteri indirgenemez karakterlere ayırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir karakteri matrislerden, özdeğerlerden ya da sabit noktaları sayarak hesaplamak;
- direkt toplamların, duallerin, tensör çarpımlarının, dönüşüm uzaylarının, simetrik ve dış karelerin karakterlerini bulmak;
- sınıf fonksiyonlarının iç çarpımlarını hesaplamak ve ortogonallik bağıntılarını kullanmak;
- bir temsili karakteri yardımıyla indirgenemez temsillere ayırmak ve indirgenemezliği $\langle \chi, \chi \rangle = 1$ ile test etmek;
- bir grubun indirgenemez temsillerini saymak ve $|G| = \sum \chi(1)^2$ eşitliğini kullanmak;
- $\mathbb{C}[G]$'nin merkezî idempotentlerini ve merkezî karakterlerini yazmak ve sonlu bir grubun Fourier dönüşümünün tersini almak.

## Ön koşullar

Bölüm 1'den temsiller (@def:rgal-representation), örgüleyen dönüşümler (@def:rgal-intertwining) ile permütasyon temsili ve düzenli temsil (@def:rgal-permutation, @def:rgal-regular) gerekir. Dual, tensör çarpımı ve $\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$ özdeşliği de gerekir (@def:rgal-dual, @def:rgal-tensor, @thm:rgal-hom-invariants). Bölüm 2'den Maschke teoremi gerekir: $\mathbb{C}$ üzerinde, sonlu bir grubun her temsili indirgenemez temsillerin direkt toplamıdır. A6'dan [[schur-lemma|Schur lemması]] ve [[isotypic-component|izotipik bileşenler]] (Bölüm 10) ile $\mathbb{C}[G]$'nin yapısı (Bölüm 11) gerekir. A3'ten [[conjugacy-class|eşlenik sınıfları]] (Bölüm 4) ve $S_n$'nin sınıfları (Bölüm 6) gerekir. A2'den [[hermitian-inner-product|Hermitsel iç çarpımlar]] (Bölüm 8) ve [[exterior-power|dış kuvvetler]] (Bölüm 12) gerekir. A1'den [[trace|iz]] ve [[diagonalizable|köşegenleştirilebilir]] matrisler gerekir.
