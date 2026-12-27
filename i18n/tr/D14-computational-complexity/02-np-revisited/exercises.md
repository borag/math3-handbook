---
title: Alıştırmalar
source: content/D14-computational-complexity/02-np-revisited/exercises.md
source_hash: "c26b7a8e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:npcr-tally-sparse {level=1}
Her çetele kümesinin seyrek olduğunu gösterin ve bütün çetele kümeleri için işe yarayan en küçük $p$ polinomunu bulun. Çetele kümesi olmayan ve her uzunlukta bir kelimesi olan bir seyrek küme verin.
:::

::: exercise exr:npcr-three-sat-padding {level=1}
@prop:npcr-sat-paddable ispatında $\mathrm{3SAT}$ için verilen doldurma fonksiyonuyla, $\varphi = (x_1 \vee \neg x_2 \vee x_3)$ için $\mathrm{pad}(\varphi, 10)$ formülünü yazın. Sonra @def:npcr-paddable tanımındaki üç özelliği bu fonksiyon için, kod olmayan kelimelerde de kontrol edin.
:::

::: exercise exr:npcr-primes {level=1}
$\mathrm{PRIMES}$, asal sayıların ikili yazılışlarının kümesi olsun. $\mathrm{PRIMES} \in \mathrm{NP} \cap \mathrm{coNP}$ olduğunu gösterin. $29$ asalı için eksiksiz bir sertifika verin.
:::

::: exercise exr:npcr-factor {level=1}
$\mathrm{FACTOR} \in \mathrm{P}$ olduğunu varsayın. Bir makinenin $N$'nin asal çarpanlara ayrılışını $\log N$'ye göre polinom zamanda bulduğunu gösterin. Ondalık yazılışı $600$ basamaklı olan bir $N$ sayısı için kaç tane $\langle N, d \rangle \in \mathrm{FACTOR}$ sorusu yeterlidir?
:::

::: exercise exr:npcr-count-sets {level=2}
Kaç tane çetele kümesi, kaç tane seyrek küme vardır? Sonra her kümenin yalnızca uzunluğu en çok $n$ olan kelimelerini tutun. Çetele kümeleri kaç farklı küme verir? Verilen bir $p$ polinomuyla seyrek olan kümeler için bir sınır bulun ve bunu bütün kümelerin sayısıyla karşılaştırın.
:::

::: exercise exr:npcr-exp-nexp {level=2}
$\mathrm{E} = \mathrm{NE}$ eşitliğinin $\mathrm{EXP} = \mathrm{NEXP}$ eşitliğini gerektirdiğini gösterin. Aynı argüman, $\mathrm{EXP} = \mathrm{NEXP}$ eşitliğinin $\mathrm{E} = \mathrm{NE}$ eşitliğini gerektirdiğini neden göstermez?
:::

::: exercise exr:npcr-tally-converse {level=2}
@thm:npcr-tally ispatındaki ikinci yön, @eq:npcr-tally-set ile verilen $U_A$ kümesi hakkındaki aşağıdaki önermelerin her birinin bir yarısını gösterir. Öbür yarıları ispatlayın: ancak ve ancak $U_A \in \mathrm{NP}$ ise $A \in \mathrm{NE}$ olur ve ancak ve ancak $U_A \in \mathrm{P}$ ise $A \in \mathrm{E}$ olur.
:::

::: exercise exr:npcr-graph-padding {level=2}
$\mathrm{CLIQUE}$ ve $\mathrm{HAMILTONIAN\ PATH}$ kümelerinin doldurulabilir olduğunu gösterin.

(a) $\mathrm{CLIQUE}$ için @prop:npcr-sat-paddable ispatını tamamlayın. $y$'nin harflerini yeni çizgede nasıl bulursunuz?

(b) $\mathrm{HAMILTONIAN\ PATH}$ için $G$ çizgesine, $G$'nin bütün köşelerine bağlanan bir $u$ köşesi ve $u$'ya bağlanan bir $v$ köşesi ekleyin. $v$'den sonra, her harf için bir tane olmak üzere, üçgenlerden ya da üç köşeli yollardan oluşan bir zincir gelir.
:::

::: exercise exr:npcr-finite {level=2}
$\mathrm{P} \neq \mathrm{NP}$ olsun. Hiçbir sonlu kümenin NP-zor olmadığını, @thm:npcr-mahaney kullanmadan, doğrudan gösterin. Tümleyeni sonlu olan bir küme hakkında ne söyleyebilirsiniz?
:::

::: exercise exr:npcr-tfnp-hard {level=2}
$\mathrm{NP} = \mathrm{coNP}$ olsun. $\mathrm{TFNP}$ içindeki en az bir problemin NP-zor olduğunu gösterin. Demek ki @prop:npcr-tfnp önermesinin karşıtı doğrudur.
:::

::: exercise exr:npcr-sparse-conp {level=2}
$S$ seyrek olsun ve $\mathrm{coNP}$ içindeki her küme $S$'ye indirgensin. $\mathrm{P} = \mathrm{NP}$ olduğunu gösterin. @alg:npcr-pruning içindeki budamayı değiştirin.
:::

::: exercise exr:npcr-slow-growth {level=2}
Bir $h$ fonksiyonu için $S_h$, $\varphi \in \mathrm{SAT}$ ve $n = |\varphi| \geq 1$ olmak üzere $\varphi \, 0 \, 1^{n^{h(n)}}$ kelimelerinin kümesi olsun.

(a) $h$, $1^n$'den polinom zamanda hesaplanabilir olsun ve $n \geq 2$ için $h(n) \geq \frac n{\log n}$ olsun. $S_h \in \mathrm{P}$ olduğunu gösterin.

(b) @eq:npcr-ladner-h ile verilen $H$ fonksiyonu yalnızca $\Pi$ bir hata bulduğunda büyür. @thm:npcr-ladner ispatı bunu nerede kullanır? Bunun yerine $n \geq 4$ için $h(n) = \lceil \log \log n \rceil$ alırsak ne kaybederiz?

(c) Biri $H(n)$'yi, $P_i$'nin $S$'ye en çok $n$ harfli bütün kelimelerde doğru karar verdiği en küçük $i$ olarak tanımlıyor. Bu tanımla ilgili iki sorun bulun.
:::

::: exercise exr:npcr-incomparable {level=3}
$\mathrm{P} \neq \mathrm{NP}$ olsun. $A \not\le_p B$ ve $B \not\le_p A$ olacak şekilde $A, B \in \mathrm{NP}$ kurun. Her iki kümenin de NP-ara olduğunu gösterin. (İpucu: uzunlukları aralıklara bölün. Bir aralıkta iki kümeden biri $\mathrm{SAT}$, öbürü boştur. Bir aralığın ne zaman bittiğine, @thm:npcr-ladner ispatındaki gibi bir süreç karar verir.)
:::

::: exercise exr:npcr-density {level=3}
$A$ ve $B$, $A \le_p B$ ve $B \not\le_p A$ olan karar verilebilir kümeler olsun; burada $A$ boş değildir ve bütün kelimelerin kümesi de değildir. $A \le_p C \le_p B$, $B \not\le_p C$ ve $C \not\le_p A$ olacak şekilde karar verilebilir bir $C$ kümesi kurun. (İpucu: $C$, $x \in A$ olan $0x$ kelimelerinden ve $x \in B$ olup $|x|$'in belirli aralıklarda bulunduğu $1x$ kelimelerinden oluşsun.)
:::

::: exercise exr:npcr-clause-count {level=3}
@ex:npcr-snapshots içindeki $N_{3,5}$ makinesi için formülü, $12$ durum için $4$ bit, iki sembolün her biri için $2$ bit ve seçim için $1$ bit kullanarak yazın. Durumlar şunlardır: tahmin, $0$ ile $2$ arasındaki eldelerle $3$ çarpanı, $0$ ile $4$ arasındaki eldelerle $5$ çarpanı, yanlış, evet ve hayır. Altı tür koşul için @lem:npcr-determined içindeki gibi tam karar ağaçları, $x$'in her harfi için de bir tümce daha kullanın. Tümce sayısının tam olarak $58\,405 n + 29\,253$ olduğunu gösterin. $n = 3$ için bu sayıyı bulun.
:::

::: exercise exr:npcr-uniform-diagonal {level=4 source=schoening1982}
Kümelerden oluşan bir $\mathcal{C}$ sınıfı boşsa ya da tam olarak kendi kümelerinden oluşan bir $C_1, C_2, \dots$ listesi varsa, bu sınıfa *özyinelemeli olarak sunulabilir* denir. Bir algoritma, $i$ ve $x$'ten $x \in C_i$ olup olmadığına karar vermelidir. Sınıf, bir $C$ kümesiyle birlikte $C$'den sonlu sayıda kelimede farklı olan her kümeyi de içeriyorsa *sonlu değişiklikler altında kapalıdır*.

(a) $\mathcal{C}_1$ ve $\mathcal{C}_2$ özyinelemeli olarak sunulabilir ve sonlu değişiklikler altında kapalı olsun; $A_1 \notin \mathcal{C}_1$ ve $A_2 \notin \mathcal{C}_2$ karar verilebilir olsun. $A \notin \mathcal{C}_1 \cup \mathcal{C}_2$ olan bir $A$ kümesi kurun. $A_1 \in \mathrm{P}$ ise ve $A_2$ boş değilse ve bütün kelimelerin kümesi de değilse, kümeniz $A \le_p A_2$ koşulunu sağlamalıdır.

(b) $\mathrm{P}$'nin özyinelemeli olarak sunulabilir olduğunu gösterin. NP-tam kümeler sınıfının özyinelemeli olarak sunulabilir olduğunu gösterin.

(c) @thm:npcr-ladner teoremini bundan çıkarın.
:::

::: exercise exr:npcr-compute-pruning {level=2 compute=true}
`examples/D14/npsets` paketindeki `Pruned`, `Labels` ve `Random3` fonksiyonlarını, $m = 8, 12, 16$ değişkenli, üç literalli $\lfloor 4.3 m \rfloor$ tümcesi olan rastgele formüller ve $S$ içinde $B = 4$ ya da $8$ etiket için kullanın. $S$ dışında $9$ etiket olsun. Hesaplanan etiket sayısının $50$ formül üzerindeki ortalamasını ve maksimumunu verin; bunları $2Bm$ ile ve ağacın büyüklüğüyle karşılaştırın.
:::

::: exercise exr:npcr-lean {level=2 lean=true}
$f$, $A$'yı $B$'ye, $g$ de $B$'yi $A$'ya indirgesin; her ikisi de birebir olsun ve $g$ her kelimeyi uzatsın. Şu özellikleri olan birebir örten bir $h$ bulunduğunu Lean'de ispatlayın: ancak ve ancak $h(x) \in B$ ise $x \in A$ olur ve $|h(x)| \leq \max(|f(x)|, |x|)$ sağlanır. `Function.Embedding.schroeder_bernstein_of_rel` kullanın. Bu, @thm:npcr-berman-hartmanis teoreminin hangi kısmını vermez?

```lean
import Mathlib.SetTheory.Cardinal.SchroederBernstein

open Function in
theorem same_set {A B : Set (List Bool)} {f g : List Bool → List Bool}
    (hf : Injective f) (hg : Injective g)
    (hA : ∀ x, x ∈ A ↔ f x ∈ B) (hB : ∀ y, y ∈ B ↔ g y ∈ A)
    (hlen : ∀ y, y.length < (g y).length) :
    ∃ h : List Bool → List Bool, Bijective h ∧ (∀ x, x ∈ A ↔ h x ∈ B) ∧
      ∀ x, (h x).length ≤ max (f x).length x.length := by
  sorry
```
:::
