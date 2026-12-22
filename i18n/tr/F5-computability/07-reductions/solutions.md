---
title: Çözümler
source: content/F5-computability/07-reductions/solutions.md
source_hash: "f80d0c48"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rice-reductions
1. Evet: çift sayı olan $x$ için $f(x) = 0$, tek sayı olan $x$ için $f(x) = 1$. Hayır: $0 \in \{ 0 \}$ için $f(0) \in \emptyset$ gerekirdi.
2. Hayır. Çift sayılar sonsuzdur ve $\{ 0 \}$ kümesine indirgenir.
3. Birebirdir, çünkü $\pi$, $\mathbb{N}^2$ kümesinden $\mathbb{N}$ kümesine birebir örten bir fonksiyondur.
:::

::: answer chk:rice-programs
1. $e \mapsto g(e)$ fonksiyonunun kendisi: ancak ve ancak $e \in K$ ise $\varphi_{g(e)}(7) = 0$ olur.
2. Evet. $e$ kodunu çözün ve komutları sayın.
3. Evet. $e \in K$ ise $W_{g(e)} = W_0 = \mathbb{N}$, değilse $W_{g(e)} = \emptyset \ne W_0$ olur.
:::

::: answer chk:rice-theorem
1. Birincisi aşikâr olmayan bir indis kümesidir, bu yüzden karar verilebilir değildir. İkincisi karar verilebilirdir: $P_e$ programını $3$ girdisiyle $3$ adım çalıştırın.
2. Sabit $0$ fonksiyonu, yani $P_0$ programının fonksiyonu.
3. $W_u = \emptyset$ sonlu olduğundan $u \in A$ olur ve ikinci durum geçerlidir: $K \le_1 \mathbb{N} \setminus A$.
:::

::: answer chk:rice-pcp
1. $1, 2$ her birinin bir eşleşmesidir: $ab \cdot b = a \cdot bb$ ve $a \cdot bb = ab \cdot b$.
2. $\frac{\# A 1}{\# B \sqcup 1}$, sonra $\frac{1}{1}$, sonra $\frac{\#}{\#}$.
3. Bir konfigürasyonun sağ ucundaki bir boşluk çalışmada hiçbir şeyi değiştirmez: kafa orada zaten bir boşluk okur.
:::

::: answer chk:rice-word
1. Evet: ikisi de boş kelimeye indirgenir. Sınıflar $\mathbb{Z}$ grubunu oluşturur; $a$ burada $1$, $b$ ise $-1$ olur.
2. $B, 1 \mapsto 1, \mathrm{R}, H$ satırı, $B 1 \to 1 H$ kuralı olarak kullanılır.
3. Evet, tek bir tane: her karonun $b = c = 0$ değerleri vardır ve her satır $0000$ okunur.
:::

::: answer chk:rice-church
1. O olmadan sayı terimlerinin hepsi aynı değere sahip olabilirdi. Tek elemanı $0$ olan ve $S(0) = 0$ olan yapıda $S$ birebirdir.
2. $\forall t \, \forall x \, \bigl( \mathsf{Q}_A(t, x) \wedge \mathsf{C}_{\sqcup}(t, x) \to \mathsf{Q}_B(S(t), S(x)) \wedge \mathsf{C}_1(S(t), x) \wedge F(t, x) \bigr)$.
3. Her zaman değil. Boş şerit üzerindeki meşgul kunduz için $\mathbb{N}$ kümesini alın; $\mathsf{Q}_A$ yalnızca $(0, 0)$ noktasında, $\mathsf{Q}_B$ yalnızca $(1, 1)$ noktasında doğru olsun, diğer her $\mathsf{Q}_q$ boş olsun ve $\mathsf{C}_a$ yalnızca $\iota$ ile $\mathsf{C}_1(1, 0)$ gerektirdiği yerlerde doğru olsun. O zaman $F$ olmadan $\alpha$, $\iota$ ve $\rho$ sağlanır, $\eta$ sağlanmaz. Evet: durmayan bir çalışmanın amaçlanan yapısı geri kalanı yine sağlar, $\eta$'yı sağlamaz.
:::

::: answer chk:rice-mathematics
1. Hayır: $\det A = -1$ olduğundan $A^k \ne 0$. Hayır: $B^4 = -B$ olduğundan $B$'nin kuvvetleri $\pm B$, $\pm B^2$ ve $\pm B^3$ olur, hiçbiri $0$ değildir.
2. $K$ için bir karar algoritması, bütün $e$ değerleri için tek bir program olmalıdır. Her $e$ için iki programdan birinin doğru olduğunu bilmek tek bir program vermez.
3. Evet. Tek bir soru karar verilebilirdir: $x = 1, y = 0$ bir çözümdür, bu yüzden “evet de” programı bu soruya karar verir.
:::

## Alıştırmalar

::: solution exr:rice-index-sets
Birincisi ve üçüncüsü indis kümesidir, çünkü yalnızca $\varphi_e$ fonksiyonuna bağlıdır. İkisi de aşikâr olmadığından @thm:rice-rice gereğince hiçbiri karar verilebilir değildir. İkincisi, dolgu lemması gereğince indis kümesi değildir ve karar verilebilirdir.
:::

::: solution exr:rice-pcp-small
Eşleşme $2, 1, 1, 3$ dizisidir: iki kelime de $101111110$ olur. İkinci örnek için, $\frac{ab}{aba}$ ile başlayan bir eşleşme alt kelimeyi $a$ kadar önde bırakır. Sonraki domino ya $ab$ ile $aaba$ kelimelerini ya da $ba$ ile $ab$ kelimelerini karşılaştırır ve ikisi de başarısız olur. $\frac{ba}{b}$ ile başlayan bir eşleşme üst kelimeyi $a$ kadar önde bırakır. Sonraki domino ya $aab$ ile $aba$ kelimelerini ya da $aba$ ile $b$ kelimelerini karşılaştırır ve ikisi de başarısız olur.
:::

::: solution exr:rice-decidable-reduces
$b_1 \in B$ ve $b_0 \notin B$ seçin. $x \in A$ ise $f(x) = b_1$, değilse $f(x) = b_0$ olsun. $A$ karar verilebilir olduğundan $f$ tam ve hesaplanabilirdir. $K$ ne $\emptyset$ ne de $\mathbb{N}$ kümesidir: $0 \in K$ ve $22 \notin K$.
:::

::: solution exr:rice-one-matrix
$A^k = 0$ ise $A$'nın $\mathbb{C}$ üzerindeki her $\lambda$ özdeğeri için $\lambda^k = 0$ olur, bu yüzden karakteristik polinom $t^3$ olur. Cayley ve Hamilton teoremi gereğince $A^3 = 0$ olur. Dolayısıyla $A^3$ hesaplamak soruya karar verir.
:::

::: solution exr:rice-constant
$g$ ile: $e \in K$ ise $\varphi_{g(e)}$ sabit $0$ fonksiyonudur, değilse hiçbir yerde tanımlı değildir; yani $g$, $K$ kümesini bu kümeye indirger. Rice ile: bu küme bir indis kümesidir, $0$ değerini içerir ve $22$ değerini içermez, bu yüzden karar verilebilir değildir.
:::

::: solution exr:rice-pcp-bound
$b$ verildiğinde bir program probleme karar verirdi: en çok $b(n)$ dominodan oluşan bütün dizileri, ki bunlar sonlu sayıdadır, deneyin ve biri eşleşme ise evet cevabını verin. Bu, @thm:rice-pcp ile çelişir.
:::

::: solution exr:rice-semi-thue
@thm:rice-word-semigroups ispatındaki $T_{M_K}$ sistemini kullanın. $T_{M_K}$, tek durumlu kelimeler üzerinde deterministik olduğundan $[q_0 1^e]$ kelimesinden ileri türetim çalışmayı izler; yani ancak ve ancak $e \in K$ ise $[q_0 1^e] \Rightarrow^* [h]$ olur.
:::

::: solution exr:rice-satisfiable
Ancak ve ancak $\neg \sigma$ geçerli değilse $\sigma$ cümlesinin bir modeli vardır. Modeller için bir karar algoritması geçerliliğe karar verirdi ve bu @thm:rice-church ile çelişir. Bir program modeli olan cümleleri listeleseydi, geçerli olmayan $\sigma$ cümlelerini, yani $\neg \sigma$ listede olan cümleleri listelemiş olurdu. Bunu @prop:henk-listable programının yanında çalıştırın: her $\sigma$ iki listeden birinde görünür ve bu geçerliliğe karar verir.
:::

::: solution exr:rice-k-complete
$P_c$ programı, $(x, y)$ girdisinde $\Phi(a, x)$ değerini çalıştırsın ve $0$ çıktısını versin. $f(x) = s^1_1(c, x)$ olsun. O zaman herhangi bir girdide $P_{f(x)}$ ancak ve ancak $x \in W_a$ ise durur; yani $f(x) \in K \iff x \in A$. $f$, @exr:halt-smn-length gereğince birebirdir.
:::

::: solution exr:rice-rice1953
$\{ e : W_e \in \mathcal{C} \}$ yalnızca $\varphi_e$ fonksiyonuna bağlıdır, çünkü $W_e$ onun tanım kümesidir; dolayısıyla bir indis kümesidir. $\mathcal{C} = \{ \emptyset \}$ için boş fonksiyonun indisi $u = 22$, $E$ kümesindedir ve ispat $K \le_1 \mathbb{N} \setminus E$ sonucunu verir.
:::

::: solution exr:rice-post1946
$\kappa$, her $c_i$ harfini $0 1^i$ ile değiştirsin. Kodlanmış her kelime, $0$ harflerinden başlayan $0 1^i$ bloklarına tek bir biçimde ayrılır. Dolayısıyla $\kappa(x) = \kappa(y)$ ise $x = y$ olur. Bir dizi, ancak ve ancak üst kelimesinin $\kappa$ görüntüsü alt kelimesinin $\kappa$ görüntüsüne eşitse, yani ancak ve ancak eski örneğin bir eşleşmesiyse kodlanmış örneğin bir eşleşmesidir. Kodlama hesaplanabilirdir, bu yüzden problemi iki harfli probleme indirger.
:::

::: solution exr:rice-compute
1. Eşleşme $1, 2, 3, 1, 4$ dizisidir ve kelime $abcaaabc$ olur; ilk üç domino için en çok $30$ dominoluk eşleşme yoktur.
2. Bloklar $A \sqcup$, $1 B \sqcup$, $A 1 1$, $B \sqcup 1 1$, $A \sqcup 1 1 1$, $1 B 1 1 1$, $1 1 H 1 1$, sonra $1 1 H 1$, $1 1 H$, $1 H$ ve $H$ olur. İlk yedisi, boşluklar eklenmiş $6$ adımlık çalışmadır.
3. $36$ domino ve $102$ harf: her birinde bir yıldız olan $50$ harf ve $\star \$$. Arama $14\,133$ durumu ziyaret eder.
4. @fig:rice-thue içindeki $13$ kelimeden geçerek $12$ adım.
:::

::: solution exr:rice-lean
```lean
open Nat.Partrec in
theorem out_zero_not_computable :
    ¬ComputablePred fun c : Code => (0 : ℕ) ∈ c.eval 0 := by
  have h := ComputablePred.rice₂ {c : Code | (0 : ℕ) ∈ c.eval 0}
    (fun cf cg e => by simp [e])
  intro hc
  rcases h.1 hc with h0 | h1
  · have : Code.zero ∈ {c : Code | (0 : ℕ) ∈ c.eval 0} := Part.mem_some 0
    rw [h0] at this
    simp at this
  · have : Code.succ ∈ {c : Code | (0 : ℕ) ∈ c.eval 0} := by
      rw [h1]; trivial
    simp [Code.eval] at this
```

Kodlar kümesi bir indis kümesidir, bu yüzden `rice₂` onun boş ya da her şey olduğunu söyler. `Code.zero`, $0$ döndürür ve kümededir; `Code.succ` ise $1$ döndürür ve kümede değildir.
:::
