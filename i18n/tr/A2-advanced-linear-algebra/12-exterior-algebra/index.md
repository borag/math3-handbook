---
title: Çok doğrusal ve dış cebir
source: content/A2-advanced-linear-algebra/12-exterior-algebra/index.md
source_hash: "c15a311d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemdeki iki $u$ ve $v$ vektörü bir paralelkenar gerer ve $\det[u \; v]$ bu paralelkenarın işaretli alanıdır. Uzaydaki iki vektör de bir paralelkenar gerer, ama A1'deki hiçbir determinant onun alanını vermez. Bu bölüm, paralelkenarı kaydeden bir $u \wedge v$ nesnesi kurar: $u$ ile $v$'nin kama çarpımı. Bu nesne paralelkenarın düzlemini, alanını ve dönüş yönünü tutar. @fig:wedge-opening içindeki resim onu düzlemde gösteriyor; orada $u \wedge v$, $\det[u \; v]$ sayısı ile sabit bir $e_1 \wedge e_2$ elemanının çarpımıdır.

::: figure fig:wedge-opening {fig=a2-wedge-opening width=0.95}
İki düzlem vektörünün kama çarpımı. (a) $u = (2, 0.5)$ ve $v = (0.7, 1.6)$ alanı $2.85$ olan bir paralelkenar gerer ve $u$'dan $v$'ye dönüş saat yönünün tersinedir, bu yüzden $u \wedge v = 2.85\, e_1 \wedge e_2$ olur. (b) Ters sırada dönüş saat yönündedir ve $v \wedge u = -u \wedge v$ olur.
:::

Kama çarpımı determinantın kurallarına uyar: çok doğrusaldır ve alternedir. $\Lambda^k V$ dış kuvveti alterne dönüşümler için neyse, Bölüm 11'deki tensör çarpımı da çift doğrusal dönüşümler için odur. Elemanları $v_1 \wedge \dots \wedge v_k$ kama çarpımlarının toplamlarıdır ve $\dim V = n$ ise boyutu $\binom{n}{k}$ olur.

$k = n$ için $\Lambda^n V$ uzayı bir doğrudur ve bir $T$ doğrusal dönüşümü bu doğru üzerinde $\det T$ sayısıyla çarparak etki eder. Bu, determinantı koordinatsız tanımlar. $k$ boyutlu bir alt uzay, bir çarpan farkıyla, $\Lambda^k V$'nin tek bir elemanıyla betimlenir; bu elemanın koordinatları Plücker koordinatlarıdır. $V$ üzerindeki bir iç çarpım $\Lambda^k V$ üzerinde de bir iç çarpım verir; bu iç çarpımda bir kama çarpımının uzunluğu bir hacimdir ve Hodge yıldızı A1'deki vektörel çarpımı içerir. Son kısım, elemanları polinomlar olan simetrik kuvvetleri kurar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- çok doğrusal alterne dönüşümlerle ve $\Lambda^k V$'nin evrensel özelliğiyle çalışmak;
- $v_1 \wedge \dots \wedge v_k$ ifadesini $[v_1 \; \cdots \; v_k]$ matrisinin $k \times k$ minörleriyle $e_S$ tabanında yazmak;
- bir operatörün determinantını $\Lambda^n V$ üzerindeki etkisiyle tanımlamak ve bununla çarpım kuralını ve Cauchy-Binet formülünü ispatlamak;
- vektörlerin bağımsızlığını tek bir kama çarpımıyla, bir 2-vektörü de Plücker bağıntılarıyla test etmek;
- $\mathbb{R}^n$ içinde $k$ boyutlu hacimleri ve Hodge yıldızını hesaplamak;
- bir uzayın simetrik kuvvetlerini kurmak ve boyutlarını bulmak.

## Ön koşullar

Bölüm 11'den tensör çarpımını, evrensel özelliğini (@def:tp-tensor-product, @thm:tp-universal) ve tabanını (@thm:tp-basis) bilmeniz gerekir. Bölüm 2'den bölüm uzayını ve evrensel özelliğini (@def:quo-quotient-space, @thm:quo-universal), Bölüm 3'ten de dual uzayı (@def:dual-space) bilmeniz gerekir. Bölüm 1'den herhangi bir [[field|cisim]] üzerinde [[basis|tabanları]] ve [[dimension|boyutu]], ayrıca bir doğrusal dönüşümün bir taban üzerinde istenen değerleri alabileceğini (@thm:fld-free-on-basis) bilmeniz gerekir.

A1'den [[determinant|determinantı]] bilmeniz gerekir: kurallarını (@def:determinant), permütasyonlu formülü (@thm:det-formula) ve çarpım kuralını (@thm:det-product). Ayrıca [[permutation-sign|permütasyonun işaretini]] (@def:permutation-sign), [[cross-product|vektörel çarpımı]] (@def:cross-product), [[inner-product|iç çarpımı]] ve [[orthonormal-basis|ortonormal tabanları]], bir de $A^{\mathsf T} A$'dan gelen hacmi (@prop:lsq-gram-determinant) bilmeniz gerekir.
