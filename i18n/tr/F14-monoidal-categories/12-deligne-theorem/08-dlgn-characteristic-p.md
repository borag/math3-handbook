---
title: Karakteristik p'de Deligne teoremi
source: content/F14-monoidal-categories/12-deligne-theorem/08-dlgn-characteristic-p.md
source_hash: "1b8d77d2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Karakteristik $p$'de, $p = 5$ ise $\mathsf{Ver}_p$ kategorisinin süper uzaylara giden hiçbir funktörü yoktur. Bu bir istisna mıdır, yoksa süper uzayların yerini alan yeni hedef midir? Bu kısım bir rapordur. Bütün önermeler ispatsız verilir.

## Füzyon kategorileri

::: theorem thm:dlgn-ostrik (Ostrik)
$K$, karakteristiği $p > 0$ olan cebirsel kapalı bir cisim ve $\mathcal{C}$, $K$ üzerinde bir simetrik füzyon kategorisi olsun. $K$-doğrusal, simetrik, güçlü monoidal bir $\mathcal{C} \to \mathsf{Ver}_p$ funktörü vardır.
:::

Bu, [@ostrik2020, Teorem 1.5] sonucudur. $p = 2$ için hedef $\mathsf{Vect}_K$, $p = 3$ için $\mathsf{sVect}_K$'dir (@prop:dlgn-verlinde-small).

## Frobenius koşulu

Yarı basit olmayan kategoriler için ılımlı büyüme yetmez. $K$ üzerindeki bir $V$ vektör uzayı için $v \mapsto v^p$ $p$. kuvveti, $S^p V$ simetrik kuvvetine gider. Simetrik bir kategoride $X^{\otimes p}$'nin döngüsel permütasyonu $\mathbb{Z}/p$'nin bir etkisini verir ve @thm:dlgn-semisimplification içindekiyle aynı fikirle $\mathcal{C}$'nin *Frobenius funktörü* elde edilir. Bu funktör iki yandan tamsa kategoriye *Frobenius tam* denir. Tanım [@coulembieretingofostrik2023] içindedir. Her yarı basit kategorinin bu özelliği vardır, çünkü orada her kısa tam dizi parçalanır.

::: theorem thm:dlgn-coulembier (Coulembier, Etingof ve Ostrik)
$K$, karakteristiği $p > 0$ olan cebirsel kapalı bir cisim olsun. $\mathcal{C}$, $K$ üzerinde, simetrisi olan bir tensör kategorisi olsun. İki yandan tam, $K$-doğrusal, simetrik, güçlü monoidal bir $\mathcal{C} \to \mathsf{Ver}_p$ funktörü ancak ve ancak $\mathcal{C}$ Frobenius tamsa ve bütün nesnelerinin büyümesi ılımlıysa vardır. O zaman funktör izomorfizma farkıyla tektir.
:::

Bu, [@coulembieretingofostrik2023, Teorem 1.1] sonucudur. Yarı basit kategoriler için koşul olarak yalnızca büyüme kalır. Demek ki $p = 2$ için ılımlı büyümeli her yarı basit simetrik tensör kategorisinin uzaylara giden, $p = 3$ için süper uzaylara giden böyle bir funktörü vardır.

## Açık soru

Frobenius koşulu kaldırılamaz. Benson, Etingof ve Ostrik, sonlu sayıda basit nesnesi olan
$$ \mathsf{Ver}_p \subset \mathsf{Ver}_{p^2} \subset \mathsf{Ver}_{p^3} \subset \cdots $$
simetrik tensör kategorilerini kurdu; $\mathsf{Ver}_{p^n}$ yalnızca $n = 1$ için Frobenius tamdır [@bensonetingofostrik2023]. Karakteristik $p$'de ılımlı büyümeli her simetrik tensör kategorisinin bu zincirin birleşimine giden bir funktörü olduğunu sanıyorlar [@bensonetingofostrik2023, Sanı 1.4].

Bildiğimiz kadarıyla bu sanı 2026'nın sonunda genel olarak açıktır. 24 Eylül 2026 tarihli bir ön baskı [@openai2026verlinde], sonlu tensör kategorileri, yani sonlu sayıda basit nesnesi ve yeterince projektif nesnesi olanlar için bir ispat iddia ediyor. Henüz hakem incelemesinden geçmemiştir ve bu kitap onu kullanmaz.
