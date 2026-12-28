---
title: Alıştırmalar
source: content/D14-computational-complexity/01-time-hierarchy/exercises.md
source_hash: "ffcedc33"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:tihi-copy {level=1}
@def:tihi-machine içindeki gibi bir makine, çıktı şeridine $xx$ kelimesini yazıyor. Böyle bir makine betimleyin ve uzunluğu $n$ olan bir girdi için adımlarını kesin olarak sayın. Bir makineye en az kaç adım gerekir?
:::

::: exercise exr:tihi-cube {level=1}
@prop:tihi-constructible kullanmadan, $n^3$ fonksiyonunun, $n \leq 1$ için $n + 1$ değeriyle, zaman kurulabilir olduğunu doğrudan gösterin. $n = 1000$ olduğunda sayıların kaç basamaklı olduğunu söyleyin.
:::

::: exercise exr:tihi-square-cube {level=1}
$\mathrm{DTIME}(n^2) \neq \mathrm{DTIME}(n^3)$ olduğunu gösterin. @thm:tihi-time-hierarchy teoreminin hangi varsayımlarını kontrol ediyorsunuz?
:::

::: exercise exr:tihi-p-closed {level=1}
$A, B \in \mathrm{P}$ olsun. Bu bölümün makineleriyle, $A$'nın tümleyeninin ve $A \cup B$ birleşiminin $\mathrm{P}$ içinde olduğunu gösterin. Aynısını herhangi bir $T$ ile $\mathrm{DTIME}(T)$ için gösterin.
:::

::: exercise exr:tihi-composition {level=2}
$S$ ve $T$ zaman kurulabilir olsun. $T(S(n))$ fonksiyonunun zaman kurulabilir olduğunu gösterin.
:::

::: exercise exr:tihi-to-and-fro {level=2}
$M$'nin bir kafası, $T$ adım boyunca sırayla bir sağa bir sola gidiyor.

1. Bölgelerle yapılan simülasyonun, kendi izi üzerinde $2T$ sembol taşıdığını gösterin.
2. Daha genel olarak, kafa başlangıcından hiçbir zaman $2^q$ hücreden daha uzakta olmasın. $q$ bölgesinden sonraki bölgelerin hiç değişmediğini ve @ex:tihi-zones içindeki gibi sayıldığında en çok $2(q + 1)T$ sembolün taşındığını gösterin. Kafanın başlangıcına uzaklığını $e_i$ sayılarıyla karşılaştırın.
:::

::: exercise exr:tihi-p-not-fixed {level=2}
Her $k \geq 1$ için $\mathrm{P} \neq \mathrm{DTIME}(n^k)$ olduğunu gösterin. Bu, $\mathrm{P}$ ve $\mathrm{NP}$ hakkında neden hiçbir şey söylemez?
:::

::: exercise exr:tihi-e-exp {level=2}
$\mathrm{E} \neq \mathrm{EXP}$ olduğunu gösterin.
:::

::: exercise exr:tihi-e-not-closed {level=2}
$\mathrm{E}$ sınıfının $\le_p$ altında kapalı olmadığını gösterin: $B \in \mathrm{E}$ ve $A \notin \mathrm{E}$ olacak şekilde $A \le_p B$ kümeleri vardır. @exr:tihi-e-exp alıştırmasından bir küme ve dolgu kullanın.
:::

::: exercise exr:tihi-np-e {level=2}
$\mathrm{NP} \neq \mathrm{E}$ olduğunu gösterin. İspatınız, hangi sınıfın öbüründe olmayan bir küme içerdiğini gösteriyor mu?
:::

::: exercise exr:tihi-exp-hard {level=2}
$K$ herhangi bir EXP-tam küme olsun. $K \notin \mathrm{P}$ olduğunu gösterin. Sonra daha fazlasını gösterin: $K$'ye bağlı öyle bir $a > 0$ gerçek sayısı vardır ki $K \notin \mathrm{DTIME}(2^{n^a})$.
:::

::: exercise exr:tihi-np-fixed {level=2}
$\mathrm{NP} \subseteq \mathrm{DTIME}(n^{10})$ olduğunu varsayın. $\mathrm{P} \neq \mathrm{NP}$ olduğunu gösterin. Demek ki bir üst sınır iki sınıfı ayırabilir.
:::

::: exercise exr:tihi-one-tape-speedup {level=3}
$M$, F5 cildindeki türden, girdinin de üzerine yazıldığı tek bir şeridi olan bir makine olsun. Bu makine $A$'ya en çok $T(n)$ adımda karar veriyor ve $T(n) \geq n + 1$. $\varepsilon > 0$ olsun. Tek şeritli bir makinenin $A$'ya en çok $\varepsilon (T(n) + n^2) + O(n)$ adımda karar verdiğini gösterin. $n^2$ terimi nereden gelir ve @thm:tihi-speedup içinde neden yoktu?
:::

::: exercise exr:tihi-not-constructible {level=3}
$t$, @thm:tihi-gap teoreminin $r(m) = m \, 2^m$ için verdiği fonksiyon olsun. $t$'nin hesaplanabilir olduğunu ve zaman kurulabilir olmadığını gösterin. @eq:tihi-gap-classes kullanın.
:::

::: exercise exr:tihi-cook-padding {level=3 source=cook1973a}
$\mathrm{NTIME}(n^2) \neq \mathrm{NTIME}(n^3)$ olduğunu, @thm:tihi-ntime-hierarchy olmadan, Cook'un yöntemiyle ispatlayın. İki sınıfın eşit olduğunu varsayın. $D_0$, nondeterministik $N_x$ makinesinin $x$'i en çok $|x|^3$ adımlık bir yol üzerinde kabul etmediği bütün $x$ kelimelerinin kümesi olsun.

1. Deterministik bir makinenin $D_0$'a $2^{O(n^3)}$ zamanda karar verdiğini gösterin.
2. $\alpha$ ve $x$ kelimeleri için $z(\alpha, x, N)$, uzunluğu $N$ olan $\langle \langle \alpha, x \rangle, 1^j \rangle$ kelimesi olsun. $R$, $z(\alpha, x, N)$ üzerinde şöyle çalışan makine olsun. $N \geq 2^{|x|^4}$ ise $x \in D_0$ olup olmadığına tahmin yapmadan karar verir. Değilse $N_\alpha$'yı $z(\alpha, x, 2N)$ üzerinde simüle eder. Bütün bunların $N^3$ adımlık bir saati vardır. $R$'nin bir $B \in \mathrm{NTIME}(n^3)$ kümesine karar verdiğini gösterin. İlk durum geçerli olmadan önce uzunluk en çok kaç kez iki katına çıkar?
3. Varsayım gereği bir $N_\beta$ makinesi $B$'ye $O(n^2)$ zamanda karar verir. Bütün uzun $x$'ler ve bütün $N$'ler için, $x \in D_0$ olmasının ancak ve ancak $z(\beta, x, N) \in B$ ise geçerli olduğunu gösterin. Buradan $D_0 \in \mathrm{NTIME}(n^2)$ sonucunu çıkarın ve çelişkiyi bulun.
:::

::: exercise exr:tihi-crossing {level=4 source=hartmanis1968}
@thm:tihi-regular teoremini ispatlayın. $M$, $A$'ya $T(n) = o(n \log n)$ zamanda karar veren, tek şeritli ve $q$ durumlu bir makine olsun.

1. $w = w_1 w_2 w_3$ ve $w_1, w_2 \neq \varepsilon$ olsun; $w$ üzerinde $w_2$'nin iki ucundaki geçiş dizileri de eşit olsun. $M$'nin $w_1 w_3$ üzerinde aynı cevabı verdiğini ve $w_2$'nin dışındaki diğer bütün hücre sınırlarının geçiş dizilerini koruduğunu gösterin.
2. İstenildiği kadar uzun geçiş dizileri olan kelimeler bulunduğunu varsayın. Her $K$ sayısı için, üzerinde bir geçiş dizisinin uzunluğu en az $K$ olan en kısa bir $w$ kelimesi alın. $w$'nin harflerinin sağındaki $n$ hücre sınırında her geçiş dizisinin en çok iki kez ortaya çıktığını gösterin. $T(n) = o(n \log n)$ ile bir çelişki elde edin.
3. Demek ki en az bir $K$ için bütün geçiş dizilerinin uzunluğu en çok $K$'dir. Bir $u$ kelimesi için, $uv \in A$ olan bütün $v$ kelimelerinin kümesini düşünün. Böyle birbirinden farklı yalnızca sonlu sayıda küme olduğunu ve $A$'nın düzenli olduğunu gösterin.
:::

::: exercise exr:tihi-random-walk {level=2 compute=true}
$M$'nin kafası her turda rastgele ve bağımsız olarak, her biri $\frac12$ olasılıkla sola ya da sağa gitsin. `examples/D14/zones` paketini kullanarak $2^{10}$, $2^{13}$, $2^{16}$ ve $2^{19}$ tur için tur başına taşınan sembolleri sayın. Sonuçları, tek yönde giden bir kafanın tur başına gerektirdiği $m + 2$ sembolle karşılaştırın; bu sayı $2^m$ tur içindir. Ortalamanın tur sayısıyla neden büyümediğini açıklayın.
:::

::: exercise exr:tihi-lean {level=2 lean=true}
$e(0), e(1), e(2), \dots$, iki değişkenli tek bir hesaplanabilir fonksiyonla verilen, karar verilebilir sayı kümelerinin bir listesi olsun. Listede olmayan karar verilebilir bir küme bulunduğunu Lean'de köşegen yöntemiyle ispatlayın.

```lean
import Mathlib.Computability.Partrec

theorem diagonal (e : ℕ → ℕ → Bool) (he : Computable₂ e) :
    ∃ d : ℕ → Bool, Computable d ∧ ∀ i, d ≠ e i := by
  sorry
```
:::
