---
title: Alıştırmalar
source: content/F5-computability/04-partial-recursive/exercises.md
source_hash: "282a1548"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:murec-total {level=1}
$x \mapsto \mu y \, [\, x + y = 3 \,]$ fonksiyonu tam mı? Tanım kümesini ve değerlerini verin ve @fig:murec-search içindeki iki durumdan hangisinin fonksiyonu tanımsız olduğu yerde tanımsız yaptığını söyleyin.
:::

::: exercise exr:murec-sqrt-ten {level=1}
$\mu y \, [\, y^2 \ge x \,]$ ifadesini $x = 10$ için hesaplayın ve aramanın denediği her $y$ için testin değerini yazın. Sonucu $10$'un tam sayı karekökü ile karşılaştırın ve iki fonksiyonun hangi $x$ için aynı olduğunu söyleyin.
:::

::: exercise exr:murec-half {level=1}
@prop:murec-inverse ile $x \mapsto 2x$ fonksiyonunun tersini bir minimizasyon olarak yazın. Tanım kümesini verin ve $13$ ile $14$'ün görüntü kümesinde olup olmadığına karar vermek için @prop:murec-inverse önermesinin 2. maddesini kullanın.
:::

::: exercise exr:murec-isqrt {level=2}
$r(x) = \lfloor \sqrt{x} \rfloor$ olsun.

1. $r(x) = \mu y \, [\, (y + 1)^2 > x \,]$ olduğunu ve aramanın $y \le x$ olan bir $y$'de durduğunu gösterin.
2. @def:prec-bounded-minimization ile $r$'nin ilkel özyinelemeli olduğu sonucuna varın.
3. $r$'yi, @fig:murec-search içindeki gibi, tek bir $\operatorname{Mu}$ içeren bir terim olarak yazın ve $x = 10$ için bütçeli değerlendiriciyle ya da elle değerlendirin.
:::

::: exercise exr:murec-finite-domain {level=2}
1. $f(x) = \mu y \, [\, \operatorname{sg}(x \mathbin{\dot -} 2) + y = 0 \,]$ fonksiyonunun tanım kümesi $\{0, 1, 2\}$ olan kısmi özyinelemeli bir fonksiyon olduğunu gösterin.
2. Tanım kümesi sonlu olan her kısmi fonksiyonun kısmi özyinelemeli olduğunu gösterin.
:::

::: exercise exr:murec-composition-domain {level=2}
$h(x) = \mu y \, [\, 2y = x \,]$ ve $q(x) = \mu y \, [\, y^2 = x \,]$ olsun. @prop:murec-composition-partial ile $h \circ q$, $q \circ h$ ve $\operatorname{zero} \circ h$ fonksiyonlarının tanım kümelerini bulun. $\operatorname{zero} \circ h$, $\operatorname{zero}$ fonksiyonu mudur?
:::

::: exercise exr:murec-config-code {level=2}
Bölüm 1'deki Add programının $0, 1$ girdisi üzerindeki çalışmasını $(\ell; r_0, r_1, r_2, r_3)$ biçiminde konfigürasyonlar olarak yazın. İlk konfigürasyonun ve durma konfigürasyonunun @eq:murec-config-code kodunu ve çalışmanın kodunun $U$ değerini hesaplayın. Bu çalışma, @fig:murec-t-predicate içindeki çalışmayla hangi konfigürasyon kodlarını paylaşır?
:::

::: exercise exr:murec-goldbach {level=2}
1. @eq:murec-goldbach içindeki köşeli parantezlerde bulunan yüklemi $2n$ ile sınırlı niceleyicilerle yazın ve ilkel özyinelemeli olduğu sonucuna varın.
2. $G(n)$, @eq:murec-goldbach içindeki köşeli parantezlerde bulunan yüklem olsun ve $\gamma'(x) = \mu n \, [\, n \ge x \wedge G(n) \,]$ olsun. $\gamma'$'nin kısmi özyinelemeli olduğunu, Goldbach sanısının ancak ve ancak $\gamma'$'nin tanım kümesi boşsa doğru olduğunu ve $\gamma'$'nin tanım kümesinin ancak ve ancak sanının sonlu sayıda karşı örneği varsa sonlu olduğunu gösterin.
3. Bunun, bir programın sanının doğru olup olmadığına karar vermesini neden sağlamadığını açıklayın.
:::

::: exercise exr:murec-integers {level=2}
@sec:murec-equivalence içindeki $\zeta$ kodu ile:

1. $-2$, $3$ ve $-6$'nın kodlarını hesaplayın ve kodları $3$ ile $6$ olan tam sayıların çarpımının kodunun $11$ olduğunu kontrol edin;
2. tam sayıların çarpmasını kodlar üzerinde durumlarla bir tanım olarak yazın ve ilkel özyinelemeli olduğunu gösterin.
:::

::: exercise exr:murec-rule110 {level=2}
$w_1 \cdots w_n \in \{0, 1\}^n$ olacak biçimde $n$ hücrelik bir sırayı $\operatorname{code}(w_1, \dots, w_n)$ ile kodlayın.

1. Uçların ötesi $0$ alınarak, bir sıranın kodundan 110 kuralının bir adımından sonraki sıranın koduna giden dönüşümün ilkel özyinelemeli olduğunu gösterin.
2. $(z, t) \mapsto$ $t$ adımdan sonraki sıranın kodu dönüşümünün ilkel özyinelemeli olduğunu gösterin.
3. Bu alıştırma @thm:murec-step-primitive teoreminin hangi maddesini örnek alır?
:::

::: exercise exr:murec-compile-registers {level=3}
1. $\operatorname{Mu}(f)$ için @alg:murec-compile içindeki makro programın $R_1, \dots, R_k$ yazmaçlarını değiştirmediğini ve $\operatorname{Rec}(f, g)$ için olanın yalnızca $R_0$ ile $R_k, R_{k + 1}, R_{k + 2}$ yazmaçlarını değiştirdiğini gösterin.
2. $\operatorname{proj}^3_2$ için $\mathrm{copy}(2, 0)$, $\mathrm{halt}$ programı $R_0$ ve $R_2$ yazmaçlarını adlandırır. Bu programı @alg:rgm-expand ile, yalnızca $R_2$'den sonraki yeni yazmaçlarla açın, $5, 7, 9$ girdisi üzerinde çalıştırın ve neyin yanlış gittiğini söyleyin. Sonra programı $R_3$'ten sonraki yeni yazmaçlarla açın.
:::

::: exercise exr:murec-step-clear {level=3}
Yazmaç makinesine, $R_r$ yazmacını $0$ yapan ve sonraki komuta geçen $\mathrm{zero}(r)$ komutunu ekleyin. Bu komutun numarası $3r + 2$ olsun, $\mathrm{inc}(r)$ ve $\mathrm{dec}(r, j)$ komutları ise $3r + 1$ ve $3\pi(r, j) + 3$ numarasını alsın. @thm:murec-step-primitive teoreminin biçimini bu makine için ispatlayın ve normal biçim teoreminin bu makine için de geçerli olduğu sonucuna varın.
:::

::: exercise exr:murec-graph {level=3}
$T = T_1$ ve @def:murec-t-predicate içindeki $U$ ile şunları gösterin:

1. $\varphi_e(x)$ ancak ve ancak $\exists s \, T(e, x, s)$ ise tanımlıdır;
2. $\varphi_e(x) = y$ ancak ve ancak $\exists s \, [\, T(e, x, s) \wedge U(s) = y \,]$ ise geçerlidir.

Demek ki hesaplanabilir bir fonksiyonun tanım kümesi ve grafiği, ilkel özyinelemeli bağıntıların izdüşümleridir. Bölüm 8 bu küme sınıfını adlandırır.
:::

::: exercise exr:murec-pair-search {level=3}
@prop:murec-one-mu önermesinde $u$ fonksiyonunun bir çiftin ilk yarısı olan $\pi_1$ alınabileceğini gösterin: $k$ argümanlı her kısmi özyinelemeli $f$ için, ilkel özyinelemeli bir $g$ ile $f(x) \simeq \pi_1(\mu z \, [\, g(x, z) = 0 \,])$ geçerlidir. (Değer ile çalışmanın oluşturduğu çifti arayın.)
:::

::: exercise exr:murec-kleene1936 {level=4 source=kleene1936}
Kleene'nin genel özyinelemeli fonksiyonlar üzerine makalesini okuyun [@kleene1936].

1. Makale normal biçim teoremini hangi biçimde ifade eder ve makaledeki yüklem, yazmaç programlarının çalışmalarını kodlayan @def:murec-t-predicate içindeki $T_k$ yükleminden nasıl ayrılır?
2. Kleene programlarla değil, denklem sistemleriyle tanımlanan genel özyinelemeli fonksiyonlarla çalışır. Onun ispatında bir programın çalışmasının yerini ne alır?
:::

::: exercise exr:murec-gandy1980 {level=4 source=gandy1980}
Gandy'nin mekanizmaların ilkeleri üzerine makalesini okuyun [@gandy1980].

1. Onun dört ilkesini kendi sözlerinizle ifade edin ve sonlu sıralar üzerindeki bir hücresel otomatın, @fig:murec-gandy içindeki gibi, bu ilkeleri sağladığını kontrol edin.
2. Parçalarının hepsinin tek bir adım içinde, her uzaklıkta ve sayıları üzerinde bir sınır olmadan birbirine etki edebildiği bir makine düşünün. Bu makine hangi ilkeyi çiğner ve Gandy'nin teoremi bu makinenin neyi hesapladığı konusunda neden hiçbir şey söylemez?
:::

::: exercise exr:murec-compute {level=2 compute=true}
`examples/F5/mu` Go paketini, `examples` dizininden `go test ./F5/mu` ile ya da kendi programınızı kullanın.

1. Paketteki $\operatorname{mult}$, $\dot -$ ve $\lfloor \sqrt{\cdot} \rfloor$ terimlerini yazmaç programlarına derleyin, @sec:murec-to-machines içindeki tablonun argümanları üzerinde çalıştırın ve tablonun değerlerini, komutlarını ve adımlarını kontrol edin.
2. Aynı terimleri `Eval` ile değerlendirin ve çağrı sayılarını kontrol edin. Derlenmiş bir programın adım sayısı, kabaca çağrı sayısının sabit bir katı mıdır?
3. `Eval` fonksiyonunun $\lfloor \sqrt{20} \rfloor$ değerini döndürdüğü en küçük bütçeyi bulun.
:::

::: exercise exr:murec-lean {level=2 lean=true}
Mathlib ile Lean'de `Primrec.nat_mul`, `Primrec.succ`, `Primrec.id`, `Primrec.comp`, `Primrec₂.comp` ve `Primrec.to_comp` kullanarak `Computable (fun n : ℕ => n * n + 1)` önermesini ispatlayın. Sonra `Nat.rfind_spec`, `Nat.rfind_min` ve `Nat.Partrec.Code.exists_code` ifadelerini okuyun ve bunların bu bölümün hangi sonuçlarına karşılık geldiğini söyleyin.
:::

::: lean exr:murec-lean
:::
