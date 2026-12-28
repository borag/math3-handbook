---
title: "Küçük bir çekirdek"
source: content/F7-type-theory/09-inductive-constructions/06-cic-kernel.md
source_hash: "c5dad783"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

`examples/F7/cic` Go paketi, @def:cic-judgement içindeki hesabı evren düzeyleri için sayılarla denetler. Terimleri ve ayrıştırıcıyı `examples/F7/dept` paketinden alır, sabitler ekler ve tümevarımsal bildirimleri `examples/F7/indt` ayrıştırıcısıyla okur. Kesin pozitiflik testi için de bu paketin testini kullanır. Özyineleyicileri, Lean çekirdeğinin yaptığı gibi, bütün argümanları açık olacak şekilde yazar. @fig:cic-kernel veri akışını gösteriyor.

::: figure fig:cic-kernel {fig=f7-cic-kernel width=1.0}
Çekirdeğin veri akışı. Bir bildirim ayrıştırılır ve @def:cic-inductive içindeki koşullara göre denetlenir, sonra tip oluşturucusu, kurucuları ve özyineleyicisi ortama girer. Bir tanım denetlenir ve yüksekliğiyle birlikte girer. $t : A$ yargısı çıkarımla denetlenir. Çıkarım, zayıf baş normalleştirmeyi ve çevrim testini çağırır; bu ikisi de ortamı okur.
:::

::: algorithm alg:cic-kernel (Hesap için bir çekirdek) {lean="none: the kernel in Lean covers only a fragment with simple types, without sorts, Π-types and the test of conversion by weak head normal form, so the algorithm of the book is not written in Lean yet"}
Girdi: iyi biçimli bir $\mathcal{E}$ ortamı, bir $\Gamma$ bağlamı ve bir $t$ terimi. Çıktı: $t$'nin bir tipi ya da başarısız olan ilk kural; her yargı yazdırılır.

1. $t = \mathrm{Sort}\,u$ ise $\mathrm{Sort}\,(u+1)$ döndürün.
2. $t$, $\Gamma$'nın bir değişkeni ise tipini döndürün. $t$, $\mathcal{E}$'nin bir sabiti ise tipini yazdırın ve döndürün. $T.\mathrm{rec}.\{u\}$ özyineleyicisi, @def:cic-inductive içindeki tipi, motif $\mathrm{Sort}\,u$ içine gidecek biçimde alır.
3. $t = \Pi x{:}A.B$ ise $A$'nın $u$ düzeyini ve $x : A$ eklenmiş bağlamda $B$'nin $v$ düzeyini bulun ve $\mathrm{Sort}\,(\mathrm{imax}(u, v))$ döndürün.
4. $t = \lambda x{:}A.b$ ise $A$'nın bir sırası olduğunu denetleyin, $x : A$ eklenmiş bağlamda $b$'nin $B$ tipini çıkarın ve $\Pi x{:}A.B$ döndürün.
5. $t = f\,a$ ise $f$'nin tipini @alg:cic-whnf ile $\Pi x{:}A.B$ biçimine indirgeyin, $a$'nın $A'$ tipini çıkarın, $A' \equiv A$ testini @alg:cic-defeq ile yapın ve $B[x := a]$ döndürün.

$t : A$ denetlemek için $A$'nın bir sırası olduğunu bulun, $t$'nin bir tipini çıkarın ve bu tipin $A$ ile çevrilebilir olduğunu test edin. Bir bildirim eklemek için @def:cic-inductive içindeki beş koşulu sırayla test edin. $c : A := d$ tanımını eklemek için $d : A$ yargısını denetleyin ve $c$'ye, $d$ içindeki tanımların en büyük yüksekliğinden bir fazla yükseklik verin.
:::

Çekirdeğin tipleri karşılaştırdığı tek yer 5. adımdır; `kernel.go` dosyasındaki `cic-infer-app` bölgesindedir.

::: algorithm alg:cic-whnf (Zayıf baş normal biçim)
Girdi: bir $t$ terimi. Çıktı: $t \twoheadrightarrow t'$ olan, başı redeks olmayan bir $t'$ terimi ve adımların listesi.

1. $t$'yi $h$ başına ve $a_1, \dots, a_n$ argümanlarına ayırın.
2. $h$ bir λ-terimi ve $n \ge 1$ ise bir β-adımı atın ve 1'e gidin.
3. $h$ bir tanım ise onu bir δ-adımıyla açın ve 1'e gidin. @alg:cic-defeq algoritmasının kullandığı, başta δ yapılmayan sürümde bu adımı atlayın.
4. $h$, yeterli argümanı olan $T.\mathrm{rec}$ ise ana öncülü zayıf baş normal biçime getirin. Bu öncül, $T$'nin bir $c_j$ kurucusunun bütün argümanlarına uygulanmış hâliyse @def:indt-recursor içindeki ι-adımını atın ve 1'e gidin.
5. Aksi hâlde $t$ döndürün.
:::

::: lean alg:cic-whnf
:::

::: algorithm alg:cic-defeq (Adımları yazdırılan çevrim) {lean="none: only the answer yes is proved correct; that the answer no means the terms are not convertible needs confluence, which is not yet in Lean"}
Girdi: iki terim, $a$ ve $b$. Çıktı: $a \equiv b$ olup olmadığı ve kullanılan adımların listesi.

1. $a$ ve $b$ bağlı değişkenlerin adları farkıyla eşitse evet döndürün.
2. İkisini de başta δ olmadan zayıf baş normal biçime getirin.
3. İki baş da tanım ise yüksekliği büyük olanı açın; yükseklikler eşitse ikisini de açın. Başlar aynı tanımsa önce argümanları tek tek karşılaştırın ve ancak bu başarısız olursa açın. Yalnızca bir baş tanım ise onu açın. 2'ye gidin.
4. Parçaları karşılaştırın: iki sırayı düzeyleriyle, iki Π-tipini ya da iki λ-terimini tanım kümeleri ve gövdeleriyle, başında aynı değişken ya da sabit olan iki uygulamayı argümanlarıyla. Bir taraf $\lambda x{:}A.c$ biçiminde bir λ-terimi, öbür taraf λ-terimi olmayan bir $f$ terimi ise $c$ ile $f\,x$'i karşılaştırın; bu η'dir. Aksi hâlde hayır deyin.
:::

Yüksekliği büyük olanı önce açmak, Lean'in tembel δ-indirgemesidir. `double n`, `Nat.add n n` olarak tanımlandığında `double 2 ≡ Nat.add 2 2` için çekirdek `double` tanımını açar, bir β-adımı atar ve iki taraf eşit olur. `δ double, β` adımlarını yazdırır ve `Nat.add` tanımını hiç açmaz. `defeq.go` dosyasındaki `cic-conv` bölgesinde bulunan `Conv` fonksiyonu bu adımları çalıştırır.

Bölümün ortamı `Nat`, `Bool`, `Eq`, `List`, `Vec`, `TF` tiplerini, @eq:cic-add içindeki `Nat.add` tanımını ve `double` tanımını içerir. `Nat` için çekirdek şunu yazdırır:

```text
inductive Nat : Type
  constructor Nat.zero : Nat
  constructor Nat.succ : Nat → Nat
  recursor Nat.rec.{1} : Π(motive : Nat → Type). motive 0 → (Π(n : Nat). motive n → motive (Nat.succ n)) → Π(t : Nat). motive t
```

Burada $k$ sayı terimi, `Nat.zero` üzerine $k$ kez uygulanmış `Nat.succ` demektir. Örtük argümanlar açık yazıldığında ve `Type` yerine `Sort u` kullanıldığında `Nat.rec`'in tipi, Lean 4.36.0'da `#print Nat.rec` komutunun verdiği tiptir; bu komut iki ι-kuralını da listeler.

::: proposition prop:cic-nat-add (Çevrimle n + 0 = n)
Bölümün ortamında $\lambda (n : \mathrm{Nat}).\,\mathrm{Eq.refl}\,\mathrm{Nat}\,n : \Pi (n : \mathrm{Nat}).\,\mathrm{Eq}\,\mathrm{Nat}\,(\mathrm{Nat.add}\,n\,0)\,n$ yargısı geçerlidir ve çekirdek bunu aşağıdaki izle kabul eder. $\mathrm{Nat.add}\,n\,0$ yerine $\mathrm{Nat.add}\,0\,n$ yazılan yargıyı çekirdek reddeder.
:::

::: proof
Çekirdek, en içteki yargıdan dışa doğru şunu yazdırır:

```text
      Eq.refl : Π(α : Type). Π(x : α). Eq α x x
      Nat : Type
    Eq.refl Nat : Π(x : Nat). Eq Nat x x
  Eq.refl Nat n : Eq Nat n n
λ(n : Nat). Eq.refl Nat n : Π(n : Nat). Eq Nat n n
Π(n : Nat). Eq Nat n n ≡ Π(n : Nat). Eq Nat (Nat.add n 0) n by δ Nat.add, β, β, ι Nat.rec
⊢ λ(n : Nat). Eq.refl Nat n : Π(n : Nat). Eq Nat (Nat.add n 0) n
```

Her satır @def:cic-judgement içindeki bir kuraldır: iki kez sabit, iki kez uygulama, λ ve sonda $\mathrm{Nat.add}\,n\,0 \equiv n$ eşitliğini haklı çıkaran adımlarla birlikte çevrim kuralı. İkinci yargıda çıkarılan tip aynıdır ve çevrim testi $\mathrm{Nat.rec}\,(\lambda \_.\,\mathrm{Nat})\,0\,(\lambda (k\,\mathit{ih} : \mathrm{Nat}).\,\mathrm{Nat.succ}\,\mathit{ih})\,n$ ile $n$'yi karşılaştırmaya varır. Birincisi, ana öncülü $n$ değişkeni olan bir özyineleyicidir. Bu yüzden ikisi de başları farklı zayıf baş normal biçimlerdir ve test hayır der.
:::

::: lean prop:cic-nat-add
:::

@fig:cic-trace izi bir ağaç olarak çiziyor. η olmadan iki terim birbirinden farklı normal biçimlerdir, bu yüzden @thm:cic-confluence teoreminin 1. maddesi gereğince çevrilebilir değildir ve ikinci yargı geçerli değildir. Çekirdek şu iletiyle durur: `Π(n : Nat). Eq Nat n n ≢ Π(n : Nat). Eq Nat (Nat.add 0 n) n`. Önerme yine de tümevarımla doğrudur: $\mathrm{Nat.rec}.\{0\}$ ve `Eq.rec` içeren bir terim onu ispatlar ve çekirdek bunu 65 satırlık izle kabul eder. Lean'de `example (n : Nat) : n + 0 = n := rfl` kabul edilir; aynısı `0 + n` ile tip uyuşmazlığı hatası verir.

::: figure fig:cic-trace {fig=f7-cic-trace width=1.0}
Çekirdeğin $n + 0 = n$ üzerindeki izi. Yargıların ağacı, yapraklardan yukarı doğru okunur: iki sabit, iki uygulama ve bir λ. Kökte çevrim kuralı tipi değiştirir; çevrim testinin δ, β, β ve ι adımları kullanılır.
:::

::: proposition prop:cic-kernel-sound (Çekirdek sağlamdır) {lean="none: soundness is proved in Lean only for the kernel of a fragment with simple types, and the kernel of the full calculus is not in Lean yet"}
Çekirdek bir $\mathcal{E}$ ortamının bildirimlerini kabul eder ve sonra $t : A$ yargısını kabul ederse $\mathcal{E}$ iyi biçimlidir ve $\mathcal{E}; \cdot \vdash t : A$ geçerlidir.
:::

::: proof
Önce, @alg:cic-whnf algoritmasının attığı her adım bir $\to$ adımıdır. @alg:cic-defeq algoritmasının her evet cevabı bağlı adlar farkıyla eşitlikten, $\to$ adımlarından, parçalar üzerindeki kongrüanstan ya da η'dan gelir. Yani test evet dediğinde $a \equiv b$ olur. Sonra, @alg:cic-kernel çağrıları üzerinde tümevarımla, $t$ için $\Gamma$ içinde döndürülen bir $B$ tipi $\mathcal{E}; \Gamma \vdash t : B$ sonucunu verir. Ortaya çıkan bağlamlar iyi biçimlidir, çünkü $x : A$ bağı ancak $A$'nın bir sırası olduktan sonra eklenir. 1'den 3'e kadar olan adımlar sıra, değişken, sabit ve Π kurallarıdır. 4. adımda gövdenin $B$ tipi, tiplerin tiplenmesi gereğince bir sıradır ya da bir sırası vardır, bu yüzden $\Pi x{:}A.B$'nin bir sırası vardır ve λ kuralı uygulanır. 5. adımda $f$'nin tipi $\Pi x{:}A.B$'ye, $a$'nın tipi de $A$'ya çevrilir. Π-tipinin bir sırası vardır; bu, özne indirgemesinden gelir. Çevrim kuralının iki kullanımı ve uygulama kuralı $f\,a : B[x := a]$ sonucunu verir. $t : A$ denetlemesi çevrim kuralının bir kullanımını daha ekler; $A$'nın sırası önce bulunur. Ortama gelince, her tanım girmeden önce denetlenir. Her bildirim ancak oluşturucusunun ve kurucularının sıraları olduğunda, kesin pozitiflik düzgün parametrelerle sağlandığında (`indt.Positive` bunu test eder) ve düzeyler 5. koşulu sağladığında kabul edilir; yani bildirim kabul edilebilirdir.
:::

Karşıtı tamlıktır: çekirdek geçerli olan her yargıyı kabul eder. Bunun için her çağrının sona ermesini sağlayan normalleşme gerekir ve Lean için tamlık sağlanmaz; @sec:cic-limits bunu gösteriyor.

::: check chk:cic-kernel
1. `double 2 ≡ 4` için çekirdek hangi adımları yazdırır?
2. İki baş da aynı tanım olduğunda çekirdek neden açmadan önce argümanları karşılaştırır?
:::
