---
title: "Alıştırmalar"
source: content/T2-algebraic-number-theory/08-quadratic-fields/exercises.md
source_hash: "8a5717ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:qfld-list {level=1}
$\lvert d \rvert \leq 20$ olan bütün $d$ temel diskriminantlarını bulun ve her birinin cismini adlandırın.
:::

::: exercise exr:qfld-split-23 {level=1}
$2$, $3$, $5$ ve $7$ asalları $\mathbb{Q}(\sqrt{-23})$'te nasıl parçalanır? Parçalanan her asal için, onun üstündeki bir asal idealin formunu verin.
:::

::: exercise exr:qfld-reduce {level=1}
$7x^2 + 11xy + 5y^2$ formunu indirgeyin. Formun $1$ değerini aldığı $x, y$ tam sayılarını bulun.
:::

::: exercise exr:qfld-39 {level=1}
$-39$ diskriminantının sınıf sayısını ve grubun yapısını bulun.
:::

::: exercise exr:qfld-norm-nine {level=2}
$x^2 - 10y^2 = 9$'un bütün tam sayı çözümlerini, $\mathbb{Z}[\sqrt{10}]$'daki normu $9$ olan ideallerle bulun.
:::

::: exercise exr:qfld-six {level=2}
$p$, $24$'ü bölmeyen bir asal olsun. $p = x^2 + 6y^2$'nin ancak ve ancak $p \equiv 1$ ya da $7 \pmod{24}$ ise bir çözümü olduğunu gösterin. Hangi asallar $2x^2 + 3y^2$ biçimindedir?
:::

::: exercise exr:qfld-sqrt-three {level=2}
$\mathbb{Q}(\sqrt 3)$'ün norma göre bir Öklid cismi olduğunu ispatlayın.
:::

::: exercise exr:qfld-cycles-60 {level=2}
Diskriminantı $60$ olan bütün indirgenmiş formları ve devirlerini bulun. $h^+(60)$ ve $h(60)$ nedir? Kaç cins vardır?
:::

::: exercise exr:qfld-narrow {level=2}
@prop:qfld-narrow önermesini ispatlayın.
:::

::: exercise exr:qfld-lucky {level=2}
$h(-43) = h(-67) = h(-163) = 1$ olduğunu @thm:qfld-reduced ile ispatlayın. @thm:qfld-rabinowitsch teoremi $q = 11$, $17$ ve $41$ için ne söyler?
:::

::: exercise exr:qfld-composition {level=3}
@prop:qfld-composition önermesini ispatlayın. İpucu: taban elemanlarının dört çarpımını $r + s\frac{\sqrt d}{2}$ olarak yazın ve @prop:idfn-quadratic-ideals önermesini kullanın.
:::

::: exercise exr:qfld-order-two {level=3}
$d < 0$ bir temel diskriminant olsun. İndirgenmiş bir $[a, b, c]$ formunun sınıfının mertebesinin ancak ve ancak $b = 0$, $a = b$ ya da $a = c$ ise en çok $2$ olduğunu gösterin.
:::

::: exercise exr:qfld-negative-unit {level=3}
$p \equiv 1 \pmod 4$ bir asal olsun. $\mathbb{Q}(\sqrt p)$'nin temel biriminin normunun $-1$ olduğunu ve $h(p) = h^+(p)$'nin tek sayı olduğunu gösterin.
:::

::: exercise exr:qfld-principal-genus {level=3}
Bir $p$ asalının ancak ve ancak $p = 2$, $p = 7$ ya da $p \equiv 1, 9, 15, 23, 25, 39 \pmod{56}$ ise $-56$ diskriminantının esas cinsinin bir formunun değeri olduğunu gösterin.
:::

::: exercise exr:qfld-5460 {level=3}
$d = -5460 = -4 \cdot 3 \cdot 5 \cdot 7 \cdot 13$ olsun. Her ideal sınıfının mertebesinin en çok $2$ olduğunu ve $h(d) = 16$ olduğunu gösterin. Her cinsin tek bir sınıfı olduğu sonucunu çıkarın. İpucu: @prop:idfn-class-bound önermesini kullanın ve $p \leq 42$ asallarına bakın.
:::

::: exercise exr:qfld-real-euclidean {level=4 source=chatlanddavenport1950}
Norma göre Öklid olan gerçek kuadratik cisimler, şu $m$'ler için $\mathbb{Q}(\sqrt m)$ cisimleridir:
$$ m = 2, 3, 5, 6, 7, 11, 13, 17, 19, 21, 29, 33, 37, 41, 57, 73 . $$ {#eq:qfld-euclidean-list}
İspat birçok yazarın çalışmasıdır. Chatland ve Davenport, diskriminantların son aralıklarından birini ele aldı [@chatlanddavenport1950]. Lemmermeyer'in tarihçesinde anlattığı gibi [@lemmermeyer1995], 1952'de Barnes ve Swinnerton-Dyer $m = 97$'yi listeden çıkardı. Burada bir parçayı ispatlıyoruz.

1. $m \equiv 3 \pmod 4$ karesiz olsun ve $t$, $5m < t^2 < 6m$ olan ve tek sayı olan bir tam sayı olsun. $\mathbb{Q}(\sqrt m)$'nin norma göre bir Öklid cismi olmadığını gösterin. İpucu: $\xi = \frac tm\sqrt m$ alın ve $8$ modülünde çalışın.
2. $m \equiv 2 \pmod 4$ karesiz olsun ve $t$, $2m < t^2 < 3m$ olan ve tek sayı olan bir tam sayı olsun. $\mathbb{Q}(\sqrt m)$'nin norma göre bir Öklid cismi olmadığını gösterin.
3. $m > 0$ ve $m \equiv 2, 3 \pmod 4$ olan, norma göre bir $\mathbb{Q}(\sqrt m)$ Öklid cismi için $m \in \{2, 3, 6, 7, 11, 14, 19, 26, 35, 47, 59\}$ olduğu sonucunu çıkarın.
:::

::: exercise exr:qfld-table {level=2 compute=true}
$-10\,000 < d < 0$ olan bütün temel diskriminantların sınıf sayılarını hesaplayan bir program yazın. Kaç diskriminant vardır? $1$, $2$ ve $3$ sınıf sayılarından hangileri ortaya çıkar ve kaçar kez? Sınıf sayısı en büyük olan $d$ hangisidir?
:::

::: exercise exr:qfld-lean {level=2 lean=true}
$\mathbb{Z}[\sqrt{-5}]$'in birimlerinin $1$ ve $-1$ olduğunu ispatlayın. Mathlib'de halka `ℤ√(-5)`'tir ve `Zsqrtd.norm_eq_one_iff'` birimleri normla ilişkilendirir.

```lean
import Mathlib.NumberTheory.Zsqrtd.Basic
import Mathlib.Tactic.Linarith

example (x : ℤ√(-5)) : IsUnit x ↔ x = 1 ∨ x = -1 := by
  sorry
```
:::
