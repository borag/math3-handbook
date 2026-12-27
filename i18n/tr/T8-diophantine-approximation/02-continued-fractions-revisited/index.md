---
title: Sürekli kesirlere yeniden bakış
source: content/T8-diophantine-approximation/02-continued-fractions-revisited/index.md
source_hash: "21059790"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kesirlerin bir sayıya ne kadar iyi yaklaştığını, o sayının kısmi bölümlerinden okuyabilir miyiz? @fig:dcfr-tails içindeki iki sayının kısmi bölümleri belli bir yerden sonra aynıdır. İlk kısmi bölümleri farklıdır, ama en iyi kesirleri uzun vadede aynı niteliktedir.

::: figure fig:dcfr-tails {fig=t8-dcfr-tails width=0.8}
$\sqrt2$ ve $\frac{3+\sqrt2}{7}$ sayılarının kısmi bölümleri. Üç yerlik bir kaydırmadan sonra iki liste uyuşur.
:::

T1 en iyi kesirleri buldu. Bu bölüm onları önce bir sabitle, sonra bir üsle ölçer ve $e$'nin bütün kısmi bölümlerini küçük integrallerle bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki sayının aynı kuyruğa sahip olup olmadığına tam sayı matrisleriyle karar vermek;
- karesel bir sayının yaklaşım sabitini periyodundan hesaplamak;
- Lagrange spektrumundaki en küçük iki sabiti bulmak ve Markov sayılarını bir ağaçla listelemek;
- $e$'nin sürekli kesrini integrallerle ispatlamak;
- bir sayının irrasyonellik üssünü kısmi bölümlerinden hesaplamak;
- bir sayının ilk katlarının bir çember üzerinde ayırdığı yayları bulmak.

## Ön koşullar

T1'deki Bölüm 7'ye ve oradaki harflere ihtiyacınız var: [[partial-quotient|kısmi bölümler]] için $a_n$, [[cf-convergent|yakınsayanlar]] için $p_n/q_n$ ve tam bölümler için $x_n$. Kesin hatayı (@thm:cfr-error), en iyi yaklaşımları (@thm:cfr-best-approximation) ve Legendre ölçütünü (@thm:cfr-legendre-criterion) kullanırız. T1'deki Bölüm 8'den Pell denklemine, N3'ten de alt ve üst limitlere ihtiyacınız var. Bu ciltteki Bölüm 1 gerekli değildir.
