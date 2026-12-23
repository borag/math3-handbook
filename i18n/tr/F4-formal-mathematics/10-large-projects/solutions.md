---
title: Çözümler
source: content/F4-formal-mathematics/10-large-projects/solutions.md
source_hash: "9db94a44"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kontrollerin cevapları

::: answer chk:blue-history
1. Landau'nun, sayı sistemlerini doğal sayılardan karmaşık sayılara kadar kuran *Grundlagen der Analysis* kitabını kontrol etti. Bunu 1977'de, tezinde bitirdi.
2. İspatın çoğunu HOL Light kontrol etti. Düzlemsel çizgelerin listesi bir programdan geldi. Listenin eksiksiz olduğunu Nipkow ve başkaları Isabelle'de kontrol etti.
3. Birincisi: büyük bir ispat büyük bir kütüphane ister ve kütüphane çoğu zaman teoremden daha değerlidir. İkincisi: büyük bir ispat çok kişi ister, dolayısıyla işi paylaşmalarını sağlayan bir plan gerekir.
:::

::: answer chk:blue-blueprint
1. `def:gcd` ve `def:prime` düğümleri.
2. Bir döngü, bir düğümün başka düğümler üzerinden kendisine bağlı olmasına yol açar. O zaman hiçbir sıra her düğümü, kullandığı düğümlerden sonra listeleyemez ve o düğümün ispatı döngüsel olur.
3. Evet. İspatı, Lean'de önermesi yazılmış ama ispatlanmamış bir lemmayı kullanan bir düğüm alın. `leanblueprint` için bu düğümün ispatı hazırdır, çünkü lemmayı onun `sorry`'si üzerinden kullanabilir. Bu bölümde ise lemma ispatlanana kadar hazır değildir.
:::

::: answer chk:blue-lte
1. İspat uzun ve inceydi, çok az kişi onu baştan sona okumuştu ve onun hakkında küçük şüpheleri vardı. Biçimsel bir ispat her adımı, başka kimsenin okumadığı adımları da kontrol ederdi.
2. İspatın en zor kısmını içeriyordu ve yoğunlaştırılmış matematiğin geri kalanı olmadan da yazılıp ispatlanabiliyordu. O bitince ana argüman hakkındaki şüpheler ortadan kalktı.
3. İşin tam bir biçimsel önermesi olan bir parçası. İnsanlar onun nasıl kullanıldığını bilmeden ispatlayabilir, başkaları da ispatlanmadan önce onu kullanabilir.
:::

::: answer chk:blue-pfr
1. $A$ bir alt uzaysa $A + A = A$ olur, yani $K = 1$ uygundur ve $A$, kendisinin tek bir ötelemesiyle örtülür. Sanı, bu duruma yakın kümelerin bir alt uzaya yakın olduğunu söyler.
2. Ruzsa uzaklığı yalnızca entropi yasalarının önermelerine ihtiyaç duyar. Lean'de bir lemma, ispatı hâlâ `sorry` iken kullanılabilir. Bu yüzden Ruzsa uzaklığı üzerindeki iş, bu önermeler Lean'e girer girmez başlayabildi.
3. En uzun yol 17 düğümlüdür. Üzerindeki her düğüm, ancak kendinden önceki düğüm bitince başlayabilir. Bu yüzden kaç çalışan olursa olsun yol 17 gün sürer.
:::

::: answer chk:blue-flt
1. $a^n + b^n = c^n$ ve $p$, $n$'yi bölüyorsa $(a^{n/p})^p + (b^{n/p})^p = (c^{n/p})^p$ olur. Her $n \ge 3$ ya $p \ge 3$ olan bir asal çarpana sahiptir ya da 4'e bölünür. $n = 4$ ve $n = 3$ durumları Fermat ve Euler'in eski teoremleridir, yani yalnızca $p \ge 5$ asalları kalır.
2. Proje, teoremi Lean'de 1989 sonuna kadar yayımlanmış önermelerden oluşan bir listeden ispatlar ve bu önermeleri Lean'de ispatsız olarak yazar. Resimdeki gri düğümlerden biri olan Mazur'un 1977 tarihli teoremi böyle bir önermedir.
3. Modern sayı teorisinin ana nesnelerini, başkalarının kullanabileceği bir biçimde Mathlib'e getirmek. Ya da: insanların modern ispatı düğüm düğüm izleyebileceği bir belge vermek.
:::

::: answer chk:blue-contribute
1. Blueprint hangi düğümlerin hazır olduğunu, hangileri üzerinde kimsenin çalışmadığını ve kâğıt üzerindeki ispatın ne olduğunu söyler. Kâğıt üzerindeki ispat olmadan bir düğümün Lean kodunu yazmak zordur.
2. Düğümünüzde `#print axioms` çalıştırın. Listede `sorryAx` varsa `sorry`'yi bulun: ispatınızda mı, yoksa ispatınızın kullandığı bir düğümde mi? Kullandığınız bir düğümdeyse düğümünüz sağlamdır ama uyarı öbür düğümden gelir.
3. Küçük bir pull request çabuk incelenir ve içindeki bir hata kolay bulunur. Büyük olan daha uzun bekler ve beklerken başkalarının işiyle çakışabilir.
:::

## Çözümler

::: solution exr:blue-read-frontier
Hazır düğümler `prop:divides-rules`, `thm:division-algorithm`, `def:coprime` ve `def:prime`'dır: bunların kullandığı bütün düğümler ispatlanmıştır. Diğerleri bekler. `thm:bezout` düğümü `prop:divides-rules` ve `thm:division-algorithm` düğümlerini bekler. `lem:div-coprime-divides` düğümü `thm:bezout` ve `def:coprime` düğümlerini bekler. Öklid lemması `lem:div-coprime-divides` ve `def:prime` düğümlerini, `cor:pc-euclid-many` ise Öklid lemmasını bekler. `prop:ind-prime-product` düğümü `def:prime` düğümünü bekler. Aritmetiğin temel teoremi `cor:pc-euclid-many` ve `prop:ind-prime-product` düğümlerini bekler.
:::

::: solution exr:blue-draw-short
Beş düğümlü bir blueprint: `def:divides`; `def:divides` düğümünü kullanan `prop:divides-rules`; yine `def:divides` düğümünü kullanan `def:prime`; `def:prime` düğümünü kullanan `ex:ind-prime-divisor`, yani her $N \ge 2$ sayısının bir asal böleni vardır; ve `prop:divides-rules`, `def:prime` ile `ex:ind-prime-divisor` düğümlerini kullanan `thm:infinitely-many-primes`. Teoremin ispatı, $q \mid N$ ve $q \mid M$ için $q \mid N - M$ olduğu kuralına ve hiçbir asalın 1'i bölmediği bilgisine ihtiyaç duyar. İkisi de kurallardan ve asalın tanımından gelir. Topolojik sıralardan biri yukarıdaki listenin sırasıdır. Çizgenin altı yayı vardır: `def:divides` düğümünden `prop:divides-rules` ve `def:prime` düğümlerine, `def:prime` düğümünden `ex:ind-prime-divisor` düğümüne ve teoreme, `prop:divides-rules` ve `ex:ind-prime-divisor` düğümlerinden teoreme.
:::

::: solution exr:blue-colours
Bu bölümün durumlarına göre düğüm *yazılı* durumdadır: hazır değildir, çünkü kullandığı düğümlerden biri ispatlanmamıştır, ama önermesi Lean'dedir. `leanblueprint` kuralına göre ispat başlayabilir: kullandığı iki düğümün de önermesi yazılmıştır ve bu yeterlidir.
:::

::: solution exr:blue-history-order
*Grundlagen*'in Automath'ta kontrolü (1977). Dört renk teoremi Coq'ta (2005). Tek mertebe teoremi Coq'ta (2012). Flyspeck'in HOL Light ve Isabelle'de bitişi (2014). Liquid Tensor Experiment'in Lean 3'te bitişi (2022). PFR sanısı Lean 4'te (2023).
:::

::: solution exr:blue-write-chapter
Çekirdek ölçütü yalnızca tanımları kullanır, rank-sıfırlık boyut teorisini kullanır ve sonuç ikisini de kullanır.

```latex
\begin{theorem}[Rank-nullity]\label{thm:fla-rank-nullity}
  \lean{LinearMap.finrank_range_add_finrank_ker} \leanok
  \uses{def:fla-kernel, def:fla-image}
  If $V$ has finite dimension, then $\dim \operatorname{im} T + \dim \ker T = \dim V$.
\end{theorem}
\begin{proof}
  \leanok \uses{thm:fla-kernel-image-subspaces}
  Extend a basis of the kernel to a basis of $V$.
\end{proof}

\begin{theorem}\label{thm:fla-kernel-injective}
  \lean{LinearMap.ker_eq_bot} \leanok \uses{def:fla-kernel}
  $T$ is injective exactly when $\ker T = \{0\}$.
\end{theorem}
\begin{proof}
  \leanok
  If $T u = T v$, then $u - v$ is in the kernel.
\end{proof}

\begin{corollary}\label{cor:fla-injective-iff-surjective}
  \lean{LinearMap.injective_iff_surjective} \leanok
  An operator of a space of finite dimension is injective exactly when it is surjective.
\end{corollary}
\begin{proof}
  \leanok \uses{thm:fla-rank-nullity, thm:fla-kernel-injective}
  $T$ is injective iff $\dim \ker T = 0$ iff $\dim \operatorname{im} T = \dim V$.
\end{proof}
```

Kısım 9.6'daki rank-sıfırlık ispatı tümleyenlerin varlığını da kullanır. Tam bir blueprint'te bu bir düğüm daha olurdu ya da Mathlib'i gösteren bir `\mathlibok` düğümü.
:::

::: solution exr:blue-orders
$a$ düğümü $b$ ve $c$'den önce gelir, ikisi de $d$'den önce gelir. Yani $e$ olmadan iki sıra vardır: $a, b, c, d$ ve $a, c, b, d$. $e$ düğümü böyle bir sıranın beş yerinden herhangi birine girebilir, dolayısıyla $2 \cdot 5 = 10$ sıra vardır. Bunlardan ikisi $e$ ile başlar: $e, a, b, c, d$ ve $e, a, c, b, d$.
:::

::: solution exr:blue-workers-bound
Çalışanlar her gün en çok $k$ düğüm ispatlar, yani $t$ gün sonra en çok $kt$ düğüm ispatlanmıştır. $n$ düğümün hepsi ancak $kt \ge n$ olunca, yani $t \ge \lceil n/k \rceil$ olunca ispatlanır. $v_1, \dots, v_L$ en uzun bir yolun düğümleri olsun ve $v_i$'den $v_{i+1}$'e bir yay gitsin. $v_{i+1}$ düğümü ancak $v_i$ ispatlandıktan sonraki bir günde başlayabilir. Bu yüzden $v_i$, $i$. günde ya da daha sonra, $v_L$ ise $L$. günde ya da daha sonra ispatlanır. PFR çizgesi için sınır iki çalışanda $\max(17, 47) = 47$, dört çalışanda $\max(17, 24) = 24$, sekiz çalışanda $\max(17, 12) = 17$'dir. Program 47, 24 ve 17 gün ister, yani planları en iyi olanlardır.
:::

::: solution exr:blue-eight-days
En uzun yol `thm:well-ordering`, `thm:division-algorithm`, `thm:bezout`, `lem:div-coprime-divides`, `thm:euclid-lemma`, `cor:pc-euclid-many` ve aritmetiğin temel teoremidir. Yedi günlük bir planda bu yolun $i$. düğümü tam olarak $i$. günde ispatlanmalıdır. Yani `thm:bezout` 3. günde ispatlanır ve onun kullandığı bütün düğümler 2. güne kadar ispatlanmış olmalıdır: `prop:divides-rules`, `thm:division-algorithm`, `thm:well-ordering` ve `def:gcd` ile birlikte `def:divides`. `prop:divides-rules` ve `def:gcd` düğümleri `def:divides` düğümünü kullanır, bu yüzden `def:divides` 1. günde, ikisi de 2. günde ispatlanır. `thm:division-algorithm` düğümü de 2. günde ispatlanır. Bu, iki çalışan için 2. günde üç düğüm demektir ve imkânsızdır. Demek ki iki çalışan en az sekiz gün ister.
:::

::: solution exr:blue-leanblueprint-ready
13 ispatın hepsi aynı anda başlayabilir: her düğümün önermesi yazılmıştır, dolayısıyla bir ispatın kullandığı her düğümün de önermesi yazılmıştır. İki çalışan $\lceil 13/2 \rceil = 7$ gün, 13 çalışan bir gün ister. Bu, @exr:blue-workers-bound ile çelişmez, çünkü o sınır bir ispatın ancak kullandığı düğümler ispatlanınca başlayabileceğini varsayar. Lean'de `sorry` ile bir ispat henüz ispatı olmayan bir lemmayı kullanabilir, yani zincirler artık işe bir sıra dayatmaz. Son ispatın günü, bütün teoremin `sorry`'siz bir ispata sahip olduğu ilk gündür.
:::

::: solution exr:blue-frontier-run
`go test -v` çalıştırması `TestFTA`, `TestPFR`, `TestFrontierAllAtOnce`, `TestCycle` ve `TestParseErrors` testlerini geçer. Aşağıdaki test her turda hazır olan bütün düğümleri ispatlar ve sınırların boyutlarını kontrol eder.

```go file=examples/F4/blueprint/blueprint_test.go region=rounds
func TestFrontierAllAtOnce(t *testing.T) {
    g := load(t, "pfr.txt")
    done := map[string]bool{}
    var sizes []int
    for len(done) < len(g.Nodes) {
        front := Ready(g, done)
        sizes = append(sizes, len(front))
        for _, v := range front {
            done[v] = true
        }
    }
    want := []int{13, 14, 9, 11, 8, 4, 5, 9, 5, 5, 3, 2, 1, 1, 1, 1, 2}
    if len(sizes) != len(want) {
        t.Fatalf("sizes %v", sizes)
    }
    for i := range want {
        if sizes[i] != want[i] {
            t.Fatalf("sizes %v, want %v", sizes, want)
        }
    }
}
```

17 tur vardır ve sınırlar sırasıyla 13, 14, 9, 11, 8, 4, 5, 9, 5, 5, 3, 2, 1, 1, 1, 1 ve 2 düğümlüdür. $i$. turda test, kendisinde biten en uzun yolun $i$ düğümlü olduğu düğümleri ispatlar. Bunu $i$ üzerinden bir tümevarım gösterir. Yani tur sayısı, en uzun bir yoldaki düğüm sayısıdır: 17.
:::

::: solution exr:blue-ready-lean
Çözümlerin Lean kodu tek bir dosya oluşturur. Bir düğüm, bitmemişse ve kullandığı her düğüm bitmişse hazırdır. İlk iddia tanımdan çıkar. İkincisi için, `uses` bağıntısının sonlu bir tipte döngüsü yoktur, yani iyi temellidir. Bitmemiş ve `uses` için minimal olan bir düğüm hazırdır.

```lean
namespace F4.Sol

def Ready {α : Type} (uses : α → α → Prop) (done : Set α) (b : α) : Prop :=
  b ∉ done ∧ ∀ a, uses a b → a ∈ done

theorem ready_independent {α : Type} (uses : α → α → Prop) (done : Set α) (a b : α)
    (ha : Ready uses done a) (hb : Ready uses done b) : ¬ uses a b :=
  fun hab => ha.1 (hb.2 a hab)

theorem exists_ready {α : Type} [Finite α] (uses : α → α → Prop)
    (acyclic : ∀ a, ¬ Relation.TransGen uses a a) (done : Set α) (h : ∃ b, b ∉ done) :
    ∃ b, Ready uses done b := by
  have : Std.Irrefl (Relation.TransGen uses) := ⟨acyclic⟩
  have wf : WellFounded uses :=
    (Finite.wellFounded_of_trans_of_irrefl (Relation.TransGen uses)).mono
      (fun _ _ hab => Relation.TransGen.single hab)
  obtain ⟨b, hb, hmin⟩ := wf.has_min doneᶜ h
  refine ⟨b, hb, fun a hab => ?_⟩
  by_contra ha
  exact hmin a ha hab
```

`Relation.TransGen uses` bağıntısı geçişkendir ve `acyclic` onun yansımasız olduğunu söyler. Sonlu bir tipte böyle bir bağıntı `Finite.wellFounded_of_trans_of_irrefl` ile iyi temellidir ve `WellFounded.mono` bunu, onun içinde kalan `uses` bağıntısına geçirir. Sonra `WellFounded.has_min`, `done` dışında bir `b` düğümü verir ve bu `b`, `done` dışındaki hiçbir düğümü kullanmaz. Bu, kâğıt üzerindeki ispatın yürüyüşüdür ve Mathlib'in zaten yaptığı bir biçimdedir.
:::

::: solution exr:blue-two-nodes
`IsCoprime a b` tanımı `∃ u v, u * a + v * b = 1` biçimindedir. `c` ile çarpın: o zaman `c = a * (u * c) + v * (b * c)` olur ve `a` iki terimi de böler.

```lean
theorem coprime_dvd (a b c : ℤ) (hab : IsCoprime a b) (h : a ∣ b * c) : a ∣ c := by
  obtain ⟨u, v, huv⟩ := hab
  have hc : c = a * (u * c) + v * (b * c) := by linear_combination (-c) * huv
  rw [hc]
  exact dvd_add (dvd_mul_right a _) (dvd_mul_of_dvd_right h v)

theorem euclid_lemma (p a b : ℤ) (hp : Irreducible p) (h : p ∣ a * b) :
    p ∣ a ∨ p ∣ b := by
  by_cases ha : p ∣ a
  · exact Or.inl ha
  · exact Or.inr (coprime_dvd p a b ((Irreducible.coprime_iff_not_dvd hp).2 ha) h)

end F4.Sol
```

`Irreducible.coprime_iff_not_dvd` lemması, indirgenemez bir `p` elemanının ancak ve ancak `a`'yı bölmüyorsa `a` ile aralarında asal olduğunu söyler. Bu iki teorem blueprint'in iki düğümüdür ve ikincisi, @fig:blue-frontier içindeki yayının dediği gibi, birincisini kullanır.
:::

::: solution exr:blue-kepler
1998 ispatında üç tür hesap vardı: çok sayıda doğrusal program, birçok doğrusal olmayan eşitsizliğin aralık aritmetiğiyle kontrolü ve uysal düzlemsel çizgelerin listesi. Flyspeck eşitsizlikleri ve doğrusal programları HOL Light'ta kontrol etti. Doğrusal programlar için dışarıdaki bir çözücü cevapları buldu ve HOL Light bunların kısa sertifikalarını kontrol etti. Nipkow ve ortak yazarları çizge listesini Isabelle'de kontrol etti ve iki parça bu listeyle ilgili tek bir önermede buluşur. Yani sonuç iki sisteme dayanır, çünkü çizgelerle ilgili iş Isabelle'de yapılmıştı. Okumanızı makalenin girişiyle karşılaştırın [@hales2017].
:::

::: solution exr:blue-lte-lessons
Soyutlama sınırı, işi bölen bir Lean tanımı ya da önermesidir. Bir yanda insanlar onu ispatlar, öbür yanda kullanır ve iki yanın da öbürünün ayrıntılarına ihtiyacı yoktur. Bir belirtimle yürüyen geliştirmede ekip önce biçimsel önermeyi belirtim olarak, ispatı sonra yazar. Bölüm 9'da Mathlib'in `Module.finrank` boyutu bir soyutlama sınırıdır: rank-sıfırlık ispatı onun tanımını değil yasalarını kullanır. Kısım 9.1'deki biçimsel önermeler, ispatlarından önce `sorry` ile kontrol edilir ve önce gelen bir belirtimin küçük bir örneğidir. Cevabınızı makaleyle karşılaştırın [@commelin2024].
:::
