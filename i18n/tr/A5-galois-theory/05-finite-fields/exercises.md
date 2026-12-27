---
title: Alıştırmalar
source: content/A5-galois-theory/05-finite-fields/exercises.md
source_hash: "bc24ab66"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ffld-f8-inverse {level=1}
@ex:ffld-f8 örneğindeki $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$ cisminde $(\alpha^2 + \alpha + 1)^{-1}$ ve $\alpha^{100}$ değerlerini hesaplayın. $b^2 = \alpha$ olan $b$ elemanını bulun.
:::

::: exercise exr:ffld-f13-generator {level=1}
2'nin $\mathbb{F}_{13}^\times$ grubunu ürettiğini, 3'ün üretmediğini gösterin. $\mathbb{F}_{13}^\times$ grubunun bütün üreteçlerini listeleyin.
:::

::: exercise exr:ffld-f64-subfields {level=1}
$\mathbb{F}_{64}$ ve $\mathbb{F}_{4096}$ cisimlerinin alt cisimlerinin kafesini çizin. $\mathbb{F}_{64}$ cisminin hangi alt cisimleri mertebesi 7 olan bir eleman içerir? Mertebesi 9 olan bir eleman içerir?
:::

::: exercise exr:ffld-frobenius-f27 {level=1}
$x^3 - x - 1$ polinomunun $\mathbb{F}_3$ üzerinde indirgenemez olduğunu gösterin. $\mathbb{F}_{27} = \mathbb{F}_3[x]/(x^3 - x - 1)$ cisminde $\beta$, $x$'in sınıfı olsun. $\operatorname{Fr}(\beta)$ ve $\operatorname{Fr}^2(\beta)$ değerlerini hesaplayın ve bunların $\beta$ ile toplamının 0 olduğunu kontrol edin.
:::

::: exercise exr:ffld-f32-generators {level=2}
$\mathbb{F}_{32}$ cisminin 0 ve 1 dışındaki her elemanının $\mathbb{F}_{32}^\times$ grubunu ürettiğini gösterin. $\mathbb{F}_2$ üzerinde altı tane monik indirgenemez beşinci derece polinom olduğunu ve bunların her birinin ilkel olduğunu çıkarın.
:::

::: exercise exr:ffld-discrete-log {level=2}
@ex:ffld-f16 örneğindeki tabloyu kullanarak $(\alpha^3 + \alpha + 1)(\alpha^3 + \alpha^2 + \alpha)/(\alpha^2 + 1)$ değerini hesaplayın ve $b^2 = \alpha^3 + \alpha$ olan $b$ elemanını bulun. Sonra $\operatorname{ind}_{\alpha^7}(\alpha^3 + \alpha)$ değerini bulun.
:::

::: exercise exr:ffld-count-degree-six {level=2}
$\mathbb{F}_3$ üzerinde 6. dereceden ve $\mathbb{F}_2$ üzerinde 12. dereceden monik indirgenemez polinomların sayısını bulun.
:::

::: exercise exr:ffld-sum-two-squares {level=2}
Sonlu bir cismin her elemanının iki karenin toplamı olduğunu gösterin. ($q$ tek sayı ise kareleri sayın ve $\{a^2\}$ ile $\{c - b^2\}$ kümelerini karşılaştırın.)
:::

::: exercise exr:ffld-x4-plus-1 {level=2}
$x^4 + 1$ polinomu $\mathbb{Q}$ üzerinde indirgenemezdir. Her $p$ asalı için $\mathbb{F}_p$ üzerinde indirgenebilir olduğunu gösterin. (Tek sayı olan $p$ için bir kökün $\mathbb{F}_{p^2}$ içinde olduğunu gösterin.)
:::

::: exercise exr:ffld-lfsr-cycles {level=2}
Geri besleme polinomu $x^4 + x^3 + x^2 + x + 1$ olan yazmacı $1000$ durumundan başlatın ve başa dönene kadar durumları listeleyin. Sıfırdan farklı on beş durum kaç döngüye ayrılır? $1100$ durumunun döngüsünü yazın.
:::

::: exercise exr:ffld-primitive-table {level=2 compute=true}
$\mathbb{F}_2$ üzerinde $n$. dereceden monik indirgenemez bir $f$ polinomu, $x$'in sınıfı $(\mathbb{F}_2[x]/(f))^\times$ grubunu ürettiğinde ilkeldir. Bu, A4'teki anlam değildir; orada ilkel bir polinomun katsayılarının en büyük ortak böleni 1'dir. `examples/A5/gf` paketinin `Irreducibles` ve `IsGenerator` fonksiyonlarını kullanarak her $n \leq 8$ derecesi için ilkel polinomların sayısını bulun. Sayıları $\varphi(2^n - 1)/n$ ile karşılaştırın.
:::

::: exercise exr:ffld-lean-generator {level=1 lean=true}
3'ün $\mathbb{F}_7^\times$ grubunu ürettiğini @prop:ffld-generators biçiminde Lean'de ispatlayın: $3^6 = 1$ iken $3^{6/2} \neq 1$ ve $3^{6/3} \neq 1$. `ZMod 7` içinde `decide` taktiği her kuvveti kontrol edebilir.

```lean
example : (3 : ZMod 7) ^ 6 = 1 ∧ (3 : ZMod 7) ^ 2 ≠ 1 ∧ (3 : ZMod 7) ^ 3 ≠ 1 := by
  sorry
```
:::

::: lean exr:ffld-lean-generator
:::

::: exercise exr:ffld-wilson {level=3}
$\mathbb{F}_q$ cisminin sıfırdan farklı bütün elemanlarının çarpımının $-1$ olduğunu gösterin. $q = p$ için bu, Wilson teoremidir. Ayrıca $0 < k < q - 1$ için $\sum_{a \in \mathbb{F}_q} a^k = 0$ olduğunu gösterin.
:::

::: exercise exr:ffld-euler-criterion {level=3}
$q$ tek sayı ve $a \in \mathbb{F}_q^\times$ olsun. $a$'nın ancak ve ancak $a^{(q-1)/2} = 1$ ise bir kare olduğunu ve $\mathbb{F}_q^\times$ elemanlarının yarısının kare olduğunu gösterin. $-1$'in $\mathbb{F}_q$ içinde ancak ve ancak $q \equiv 1 \pmod 4$ ise bir kare olduğunu çıkarın.
:::

::: exercise exr:ffld-intersection {level=3}
$m$ ve $n$, $N$'yi bölsün ve $\mathbb{F}_{p^m}$ ile $\mathbb{F}_{p^n}$ cisimlerini $\mathbb{F}_{p^N}$ cisminin alt cisimleri olarak görün. Kesişimlerinin $d = \gcd(m, n)$ olmak üzere $\mathbb{F}_{p^d}$ olduğunu ve ikisini de içeren en küçük alt cismin $e = \operatorname{lcm}(m, n)$ olmak üzere $\mathbb{F}_{p^e}$ olduğunu gösterin.
:::

::: exercise exr:ffld-trace {level=3}
$q$ bir asal kuvveti, $n \geq 1$ olsun ve $a \in \mathbb{F}_{q^n}$ için $\operatorname{Tr}(a) = a + a^q + a^{q^2} + \dots + a^{q^{n-1}}$ olsun. $\operatorname{Tr}$ dönüşümünün $\mathbb{F}_q$-doğrusal olduğunu, değerlerini $\mathbb{F}_q$ içinde aldığını ve $\mathbb{F}_{q^n}$ cismini $\mathbb{F}_q$'ya örten biçimde gönderdiğini gösterin.
:::

::: exercise exr:ffld-closure {level=3}
Cebirsel olarak kapalı bir cismin sonsuz olduğunu gösterin. (Sonlu bir $K$ cismi için $1 + \prod_{a \in K}(x - a)$ polinomuna bakın.) Sonra $\Omega$, $\mathbb{F}_{p^{1!}} \subset \mathbb{F}_{p^{2!}} \subset \mathbb{F}_{p^{3!}} \subset \cdots$ zincirinin birleşimi olsun; her cisim bir sonrakinin içine @thm:ffld-subfields gereğince yerleştirilmiştir. $\Omega$ üzerindeki sabit olmayan her polinomun $\Omega$ içinde bir kökü olduğunu gösterin.
:::

::: exercise exr:ffld-galois-imaginaries {level=4 source=galois1830}
Galois [@galois1830], $p$ modülünde $\nu$ dereceli indirgenemez bir $F$ polinomu ve $F(i) = 0$ olan bir $i$ sembolü aldı. $a_0 + a_1i + \dots + a_{\nu-1}i^{\nu-1}$ biçimindeki $p^\nu$ ifadenin bir cisim oluşturduğunu ve sıfırdan farklı her birinin $x^{p^\nu - 1} = 1$ denklemini sağladığını gösterin. Galois sonra bunlardan birinin mertebesinin tam olarak $p^\nu - 1$ olduğunu ileri sürdü. Bunu @prop:fab-field-cyclic kullanmadan, $p^\nu - 1$'i bölen her $d$ için mertebesi $d$ olan elemanları sayarak ispatlayın.
:::

::: exercise exr:ffld-moore {level=4 source=moore1893}
Moore [@moore1893], her sonlu cismin Galois'nın cisimlerinden biri olduğunu ispatladı. Parçalanma cisimlerinden kaçınan bir ispat verin. $K$ cisminin $p^n$ elemanı olsun, $g$ elemanı $K^\times$ grubunu üretsin ve $m$ onun $\mathbb{F}_p$ üzerindeki minimal polinomu olsun. $K \cong \mathbb{F}_p[x]/(m)$ olduğunu gösterin. $K'$, $p^n$ elemanlı başka bir cisim ise $m$ polinomunun $K'$ içinde bir kökü olduğunu gösterin ve $K \cong K'$ sonucunu çıkarın.
:::
