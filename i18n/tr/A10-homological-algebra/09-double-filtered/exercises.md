---
title: "Alıştırmalar"
source: content/A10-homological-algebra/09-double-filtered/exercises.md
source_hash: "982b7650"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dbcx-subcomplex {level=1}
$B$, $C$'nin bir alt kompleksi olsun; $F^0C = C$, $F^1C = B$ ve $F^2C = 0$'dır. $E_1$, $d_1$ ve $E_2$'yi yazın. Hangi uzun tam diziyi elde edersiniz?
:::

::: exercise exr:dbcx-square {level=1}
$C$'nin $(0, 0)$, $(1, 0)$, $(0, 1)$ ve $(1, 1)$'deki terimi $k$ olsun. $0$ satırındaki $d_I$ dönüşümü bir izomorfizmadır ve öteki bütün dönüşümler $0$'dır. İki ikinci sayfayı da bulun.
:::

::: exercise exr:dbcx-one-row {level=1}
$C$, $q \neq 0$ için $C^{p,q} = 0$ olan bir çift kompleks olsun. İki dizisinin her biri hangi sayfadan itibaren limitine eşittir?
:::

::: exercise exr:dbcx-brutal {level=1}
$n \geq p$ için $F^pC^n = C^n$ ve $n < p$ için $F^pC^n = 0$ olsun. $E_1$ ve $E_2$'yi bulun.
:::

::: exercise exr:dbcx-snake {level=2}
Yılan lemmasını (@thm:chcx-snake), iki satırlı bir çift kompleksin iki dizisiyle ispatlayın. Hangi diferansiyel bağlantı morfizmasının tersidir?
:::

::: exercise exr:dbcx-truncation {level=2}
@def:chcx-truncation içindeki kesmelerle $F^pC = \tau^{\leq -p}C$ olsun. Bunun bir filtrasyon olduğunu gösterin, $E_1$'i bulun ve $r \geq 1$ olan bütün $d_r$'lerin $0$ olduğunu gösterin.
:::

::: exercise exr:dbcx-first-differential {level=2}
@prop:dbcx-first-differential önermesini ispatlayın.
:::

::: exercise exr:dbcx-resolution-each {level=2}
\(a) @prop:dbcx-resolution-each önermesini ispatlayın. (b) Her $p$ ve her $q \leq 0$ için $C^{p,q} = \mathbb{Z}/4$ ve $d_I = d_{II} = 2$ olsun. Bu $C$ için 2\. maddenin yanlış olduğunu gösterin.
:::

::: exercise exr:dbcx-tor-z4 {level=2}
@eq:dbcx-quotient-tor dizisinden, $\mathbb{Z}$ üzerindeki gruplardan ve $\operatorname{Tor}_1^{\mathbb{Z}/4}(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2$ eşitliğinden her $n$ için $\operatorname{Tor}_n^{\mathbb{Z}/4}(\mathbb{Z}/2, \mathbb{Z}/2)$'yi hesaplayın.
:::

::: exercise exr:dbcx-page-one {level=2}
$f\colon C \to C'$, sınırlı filtrasyonları olan komplekslerin, $E_1$ üzerinde izomorfizma olan bir morfizması olsun. Her $p$ için $F^pC \to F^pC'$'nün bir kuazi izomorfizma olduğunu gösterin. $E_2$ üzerinde bir izomorfizmanın yetmediğini iki katmanlı bir örnekle gösterin.
:::

::: exercise exr:dbcx-couple-agrees {level=3}
@prop:dbcx-couple-agrees önermesini, türetilmiş çiftler için @prop:spsq-explicit içindeki formülle ispatlayın.
:::

::: exercise exr:dbcx-ext-second {level=3}
$R \to S$ bir halka homomorfizması, $A$ bir sol $R$-modülü ve $B$ bir sol $S$-modülü olsun. Şunu ispatlayın:
$$ E_2^{p,q} = \operatorname{Ext}_S^p\big(\operatorname{Tor}_q^R(S, A), B\big) \Rightarrow \operatorname{Ext}_R^{p+q}(A, B) . $$
$S$, bir sağ $R$-modülü olarak düzse bu ne söyler? @thm:dbcx-change-rings ile karşılaştırın.
:::

::: exercise exr:dbcx-power-series {level=3}
$C$, $p \geq 0$ için $F^pC = x^pC$ ve $p < 0$ için $F^pC = C$ ile, $0$ ve $1$ derecelerinde $k[x] \xrightarrow{1 - x} k[x]$ olsun. $E_1$ ile $H(C)$'yi karşılaştırın. $k[[x]]$ için ne olur?
:::

::: exercise exr:dbcx-tensor {level=3}
$C$ ve $C'$, bir cisim üzerinde sınırlı filtrasyonları olan kompleksler olsun. $C \otimes C'$'ne $\sum_{i+j=p} F^iC \otimes F^jC'$ ile verilen filtrasyonu verin ve bunun sınırlı olduğunu varsayın. Her $r \geq 0$ için $E_r$ sayfasının, $C$ ve $C'$'nün sayfalarının tensör çarpımı olduğunu gösterin.
:::

::: exercise exr:dbcx-triple {level=4}
*Proje.* Bir üçlü kompleksin birbiriyle değişmeli üç diferansiyeli vardır. Toplam kompleksini ve üç filtrasyonu tanımlayın. Her $E_2$'yi çift komplekslerin dizileriyle ifade edin. Üç kohomoloji hangi sırayla alınabilir ve $\mathbb{F}_2$ üzerindeki küçük örneklerde kaç farklı sayfa bulursunuz?
:::

::: exercise exr:dbcx-formal {level=4 source=delignegriffithsmorgansullivan1975}
$A$, bir cisim üzerinde bir dg cebiri olsun. $a$, $b$, $c$, $ab = dx$ ve $bc = dy$ olan koçevrimler olsun. Bunların sınıflarının *Massey çarpımı*, $[a]H(A) + H(A)[c]$ farkıyla, $xc - (-1)^{|a|}ay$'nin sınıfıdır. Bunun iyi tanımlı olduğunu ve $A$, $H(A)$'ya dg cebirlerinin kuazi izomorfizmalarıyla bağlanıyorsa $0$'ı içerdiğini gösterin. O zaman $A$'ya *formel* denir. Heisenberg Lie cebirinin $C(\mathfrak{h}, k)$ kompleksinin formel olmadığını gösterin. Atıf yapılan makale, kompakt bir Kähler manifoldunun gerçek diferansiyel formlarının formel olduğunu ispatlar.
:::

::: exercise exr:dbcx-random {level=2 compute=true}
$\mathbb{F}_3$ üzerinde, kareleri değişmeli $100$ rastgele çift kompleks yapın. İki diziyi de @alg:dbcx-two ile hesaplayın ve limitleri karşılaştırın. $0$ olmayan bir $d_2$ ne sıklıkta ortaya çıkar?
:::

::: exercise exr:dbcx-lean {level=2 lean=true}
İki tam satır durumunu Lean'de ispatlayın: $A$ ve $B$, $\ker d = \operatorname{im} d$ olan bir $d$ endomorfizması bulunan değişmeli gruplar olmak üzere, $f\colon A \to B$, $fd = df$ olan bir homomorfizma olsun. O zaman $D(a, b) = (-da, fa + db)$'nin $A \times B$ üzerinde aynı özelliği vardır.
:::

::: lean exr:dbcx-lean
:::
