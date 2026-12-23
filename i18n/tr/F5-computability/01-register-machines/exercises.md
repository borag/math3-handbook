---
title: Alıştırmalar
source: content/F5-computability/01-register-machines/exercises.md
source_hash: "2b768edc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rgm-add-trace {level=1}
@eq:rgm-add ile verilen Add programını $2, 4$ girdisi üzerinde çalıştırın. Bütün hesaplama izini @fig:rgm-opening içindeki resimde olduğu biçimde bir tablo olarak yazın ve adım sayısını @prop:rgm-add ile kontrol edin.
:::

::: exercise exr:rgm-double {level=1}
$x \mapsto 2x$ fonksiyonunu hesaplayan bir program yazın. Programın $x$ üzerindeki çalışmasının adım sayısını bulun ve bu sayıyı tümevarımla ispatlayın.
:::

::: exercise exr:rgm-empty-program {level=1}
Hiç komutu olmayan boş program, @def:rgm-program anlamında bir program mıdır? Boş programın $x$ girdisi üzerindeki çalışması nedir ve bir argümanlı hangi kısmi fonksiyonu hesaplar? Aynı fonksiyonu hesaplayan iki başka program söyleyin.
:::

::: exercise exr:rgm-monus-max-even {level=2}
Aşağıdaki fonksiyonları hesaplayan programlar yazın ve her birinin neden işe yaradığını açıklayın.

1. Kesik çıkarma $x \mathbin{\dot -} y$.
2. Maksimum $\max(x, y)$.
3. Çift sayıların gösterge fonksiyonu.
:::

::: exercise exr:rgm-codes {level=2}
1. $(1, 0, 2)$ dizisinin kodunu, @def:inc-godel-number tanımındaki gibi asalların kuvvetleriyle ve @thm:rgm-sequence-coding teoremindeki gibi yinelenen eşlemeyle hesaplayın.
2. Yinelenen eşlemeyle kodları $3$, $5$ ve $20$ olan diziler hangileridir?
3. $10$ sayısının, asalların kuvvetleriyle hiçbir dizinin kodu olmadığını gösterin.
:::

::: exercise exr:rgm-squares {level=2}
$\{ 0, 1, 4, 9, \dots \}$ tam kareler kümesinin karar verilebilir olduğunu ispatlayın. Bu kümeye karar veren bir makro program tarif edin ve çalışmalarının neden durduğunu açıklayın.
:::

::: exercise exr:rgm-halts-even {level=2}
$x$ girdisi üzerinde ancak ve ancak $x$ çiftse duran bir program yazın. Sonra ancak ve ancak $x$, $3$'ün katıysa duran bir program yazın.
:::

::: exercise exr:rgm-bounded {level=2}
$P$ bir program, $x$ bir girdi olsun.

1. $P$'nin $x$ üzerindeki çalışması boyunca her yazmaçtaki sayının en çok $B$ olduğunu varsayın. Çalışmanın en çok $n(B + 1)^{m + 1}$ adım içinde ya durduğunu ya da bir konfigürasyonu tekrarladığını gösterin. Burada $n$ komut sayısıdır ve $R_0, \dots, R_m$ çalışmanın kullandığı yazmaçlardır.
2. $\mathrm{inc}$ komutu olmayan bir programın her girdi üzerinde ya durduğunu ya da bir konfigürasyonu tekrarladığını çıkarın.
3. Çalışmasının ne durduğu ne de bir konfigürasyonu tekrarladığı bir program ve bir girdi verin.
:::

::: exercise exr:rgm-padding {level=2}
Bir argümanlı her hesaplanabilir fonksiyonun sonsuz sayıda indisi olduğunu gösterin: her $e$ için $\varphi_{e'} = \varphi_e$ olan sonsuz çoklukta $e'$ vardır.
:::

::: exercise exr:rgm-pairing-proof {level=3}
@thm:rgm-pairing-computable teoremini eksiksiz ispatlayın. İspatındaki $\pi$ için makro programın her $m, n$ için $\pi(m, n)$ değerini verdiğini, 3. satırdan 5. satıra kadar olan döngünün bir değişmeziyle kontrol edin. Sonra UnpairFst programının $z$ üzerinde $R_0 = \pi_1(z)$ ve $R_2 = \pi_2(z)$ ile durduğunu $z$ üzerinden tümevarımla ispatlayın.
:::

::: exercise exr:rgm-sequence-proof {level=3}
@thm:rgm-sequence-coding teoremini eksiksiz ispatlayın. 3. maddede $\operatorname{entry}(z, i)$ için makro programı yazın ve programın, $i = 0$ ya da $i > \operatorname{lh}(z)$ olan girdiler dahil, her girdi üzerinde doğru değerle durduğunu ispatlayın.
:::

::: exercise exr:rgm-closure-proof {level=3}
@thm:rgm-decidable-closure teoremini, $P_A$ ve $P_B$ programlarını çağıran ve aritmetik yerine $\mathrm{dec}$ ile yapılan testleri kullanan açık makro programlarla ispatlayın. Sonra $A \subseteq \mathbb{N}^2$ karar verilebilirse $\{ x : (x, y) \in A \text{, bir } y \le x \text{ için} \}$ kümesinin de karar verilebilir olduğunu gösterin.
:::

::: exercise exr:rgm-nth-prime {level=3}
$p_1 = 2$, $p_2 = 3$, $p_3 = 5$, ... asallar olsun ve $p(0) = 0$, $n \ge 1$ için $p(n) = p_n$ olsun. $p$ fonksiyonunun hesaplanabilir olduğunu, asalların gösterge fonksiyonu için bir programı çağıran bir makro programla ispatlayın. Programınızın her girdi üzerinde neden durduğunu açıklayın.
:::

::: exercise exr:rgm-search {level=3}
$f \colon \mathbb{N}^2 \to \mathbb{N}$ tam bir hesaplanabilir fonksiyon olsun. $g(x)$, $f(x, y) = 0$ olan en küçük $y$ olsun; böyle bir $y$ yoksa $g(x)$ tanımsız olsun. $g$'nin hesaplanabilir bir kısmi fonksiyon olduğunu ispatlayın. $g$'nin boş fonksiyon olduğu bir $f$ ve $g(x) = \lfloor \sqrt{x} \rfloor$ olduğu bir $f$ verin.
:::

::: exercise exr:rgm-lambek {level=4 source=lambek1961}
Lambek'in “How to program an infinite abacus” [@lambek1961] makalesi, bir abaküs üzerinde sayaçları olan bir makine verir.

1. Makaleyi okuyun ve komutlarını listeleyin. Bu komutlar $\mathrm{inc}$, $\mathrm{dec}$ ve $\mathrm{halt}$ ile nasıl karşılaştırılır?
2. Lambek programları diyagramlar olarak çizer. @eq:rgm-mult ile verilen Mult programını onun gösterimiyle çizin.
3. Lambek, makinelerinin bileşke, özyineleme ve arama ile tanımlanan bir sınıftaki her fonksiyonu hesapladığını ispatlar. Onun ispatının hangi adımlarını bu bölümdeki @prop:rgm-macro yerine getirir?
:::

::: exercise exr:rgm-shepherdson {level=4 source=shepherdson1963}
Shepherdson ve Sturgis, “Computability of recursive functions” [@shepherdson1963] makalesinde sınırsız yazmaç makinesini tanımlar.

1. İlk kısımlarını okuyun. Makinelerinin birkaç komut kümesi vardır. Bizimkine en yakın kümenin her komutunu $\mathrm{inc}$, $\mathrm{dec}$ ve $\mathrm{halt}$ üzerine bir makro olarak, bizim komutlarımızın her birini de onların komutları üzerine bir makro olarak yazın.
2. Birkaç çeşit komutun yettiğini gösterirler. Komut kümesini küçültmelerini @alg:rgm-expand açılımıyla karşılaştırın.
3. Sonuçlarının hangileri yazmaç makinesinin kısmi özyinelemeli fonksiyonları hesapladığını gösterir? Bu cildin Bölüm 4'ü aynı şeyi nerede ispatlar?
:::

::: exercise exr:rgm-compute {level=2 compute=true}
`examples` dizininden `go test ./F5/regm` ile çalıştırılan `examples/F5/regm` Go paketini ya da kendi simülatörünüzü kullanın.

1. Add, Mult, Monus, Div ve Rem programlarını metindeki girdiler üzerinde çalıştırın ve metnin belirttiği her adım sayısını ve her değeri kontrol edin.
2. Mult programının $x, y \le 20$ için adım sayılarını hesaplayın ve @prop:rgm-mult önermesindeki formülü kontrol edin.
3. $e = 0, \dots, 30$ için $P_e$ programlarının kodunu `ProgramOf` ile çözün ve bir argümanlı sabit $1$ fonksiyonunu hesaplayanları bulun.
:::

::: exercise exr:rgm-lean {level=2 lean=true}
Mathlib ikilileri `Nat.pair` ve `Nat.unpair` ile kodlar. Lean'de `Nat.unpair (Nat.pair 3 5) = (3, 5)` eşitliğini `Nat.unpair_pair` lemmasıyla ve `Nat.pair 3 5 = 28` eşitliğini `decide` ile ispatlayın. Sonra `Nat.pair` fonksiyonunun birebir örten olduğunu `Nat.unpair_pair` ve `Nat.pair_unpair` lemmalarından ispatlayın.
:::

::: lean exr:rgm-lean
:::
