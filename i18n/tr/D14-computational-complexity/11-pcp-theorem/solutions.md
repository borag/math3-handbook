---
title: Çözümler
source: content/D14-computational-complexity/11-pcp-theorem/solutions.md
source_hash: "9ca5efa8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pcpg-opening
1. $0.99^{68} = 0.5049\ldots$ ve $0.99^{69} = 0.4998\ldots$ olduğundan $69$.
2. Sayı yüz katına çıkar, oran aynı kalır.
3. En az $\frac1m$ oranını, çünkü en az bir tümce ihlal edilir.
:::

::: answer chk:pcpg-verifiers
1. En çok $3 \cdot 2^{10} = 3072$.
2. En çok $2^3 - 1 = 7$: bir birinci yer, iki olası ikinci yer ve dört olası üçüncü yer.
3. Değer $1$'dir. $V$'nin bütün paralar için kabul ettiği ispat bütün kısıtları sağlar. Daha küçük bir $c < 1$ tamlığıyla yalnızca $\mathrm{val}(I_x) \geq c$ olduğunu bilirdik.
:::

::: answer chk:pcpg-constraint-graphs
1. $\frac13$'tür. Üç köşeden ikisi aynı rengi alır ve ihlal edilen bir ayrıt yeter.
2. İspat, bir $S_a$ kümesi ile tümleyeni arasındaki ayrıtları sayar. Bütün $a$ harfleri üzerinden toplam, harf sayısı ne olursa olsun, her ayrıtı en çok iki kez sayar.
3. En iyi bir atama, bir ilmeğin reddettiği bir harfi kullanabilirdi. O zaman $0$ sağlanmama değeri $0$ kalmazdı ve Madde 3'teki kaybın yeniden hesaplanması gerekirdi. Ayrıca @thm:pcpg-powering böyle ilmekler ister.
:::

::: answer chk:pcpg-powering
1. $n d^t = 10 \cdot 4^3 = 640$.
2. $(J, k_0)$ ikilileri $(0, 0)$, $(1, 0)$, $(0, 1)$ ve $(3, 3)$'tür.
3. İkinci momentte. $\frac{\lambda}{d}$'nin kuvvetlerinin toplamı en çok $\frac{d}{d - \lambda}$'dır ve bu $t$'ye bağlı değildir. $\lambda = d$ için toplam, pencerenin uzunluğu gibi büyürdü.
:::

::: answer chk:pcpg-linearity
1. Noktaların en az dörtte üçünde $f$ ile aynı olan bir doğrusal fonksiyon vardır.
2. Test $1 + 1 = 0$ ile $1$'i karşılaştırır, dolayısıyla $\delta = 1$'dir. Fonksiyon $0 \cdot x$'ten her yerde, öbür her doğrusal fonksiyondan ise noktaların yarısında farklıdır. Demek ki $\mathrm{dist}(f) = \frac12$'dir.
3. $x$ yeri verilmiştir ve $f$ orada yanlış olabilir. $z$ ve $x + z$ yerlerinin her ikisi de düzgün dağılımlıdır, dolayısıyla $f$ orada en çok $\eta$ olasılıkla yanlıştır.
:::

::: answer chk:pcpg-exponential
1. $2^5 + 2^{25} = 33\,554\,464$.
2. $z_1 z_2 + z_3 = 1$.
3. $A_c$ matrisi düzgün dağılımlı değildir. Bir denklem için $0$ ya da $A_1$'dir. $g$ tablosu böyle bir yerde yanlış olabilir ve öbür testler bunu yalnızca küçük bir olasılıkla fark eder.
:::

::: answer chk:pcpg-testers
1. Göreli uzaklık $\frac12$'dir. Ayrıtların en az $\frac{1}{400}$ oranı ihlal edilir.
2. Hiçbir şey. Her $a$ kelimesi kabul edilir, dolayısıyla kabul edilen bir kelimeye uzaklığı $0$'dır ve hiçbir $\delta > 0$ için $\delta$-uzak değildir.
3. Yalnızca Test 4.
:::

::: answer chk:pcpg-composition
1. $2^9 < 1000 \leq 2^{10}$ olduğundan $h = 10$'dur. Bir uzun kelimenin $2^{10} = 1024$ biti vardır.
2. Madde 3'ün ispatı, kabul edilen her kelimenin iki uzun kelimeden oluştuğunu kullanır. $D_e$ başka kelimeleri de kabul etseydi bir blok, köşesindeki bütün ayrıtlara uyan ve hiçbir harfe ait olmayan bir kelime tutabilirdi.
3. $u = v$ ile “$a \neq \sigma(u)$ ya da $b \neq \sigma(v)$” adımında. Kabul edilen bir kelimede $a \neq b$ olabilir. Ama $(\sigma(v), \sigma(v)) \notin C_e$'dir, dolayısıyla harflerden biri $\sigma(v)$'den farklıdır ve kelimenin ona ait yarısı $w_v$'den uzaktır.
:::

::: answer chk:pcpg-proof
1. $\lceil \log_2 1000 \rceil = 10$.
2. Bütün turlardan sonraki büyüklük $K |E_0|^{1 + \log_2 K}$ ile sınırlıdır. $K$, $|E_0|$ ile büyüseydi bu bir polinom olmazdı.
3. Kısıt $2^{20} - 2^{10} = 1\,047\,552$ kelimeyi reddeder. Her biri $18$ tümce verir, toplam $18\,855\,936$.
:::

::: answer chk:pcpg-link-codes
1. $2^{30} = 1\,073\,741\,824$.
2. Yineleme olmadan eklenen kısım neredeyse kelimenin tamamı olabilir. Sınayıcı, $a \in C_0$ ve $\pi_a$'dan uzak bir $\pi$ olan bir $(a, \pi)$ kelimesine ne olacağını söylemez. Böyle bir kelime koddan uzaktır ve test onu neredeyse her zaman kabul edebilir.
:::

## Alıştırmalar

::: solution exr:pcpg-log-questions
$V$'nin parası olmasın ve $q = c \lceil \log_2(n + 2) \rceil$ sorusu olsun. Verilen $x$ için tek bir yer listesi vardır. Bir makine $V$'yi, $\{0, 1\}^q$ içindeki, eşit yerlerde eşit bitler veren bütün cevaplarla çalıştırır. Bunlardan en çok $2^q \leq (2n + 4)^c$ tane vardır. $x \in A$ ise bunlardan biri kabul edilir. $x \notin A$ ise her ispat en az $\frac12$ olasılıkla reddedilir ve para olmadığında bu, her zaman demektir. Demek ki makine $A$'ya polinom zamanda karar verir.

Tersine, $A \in \mathrm{P}$ için doğrulayıcı $x$'e kendisi karar verir. Listesi dolana kadar tekrar tekrar $1$ yerini sorar ve cevapları göz ardı eder.
:::

::: solution exr:pcpg-log-coins
Soru olmadan ispatın hiçbir etkisi yoktur. Bir makine $V$'yi, sayısı polinom olan $2^{r(n)}$ rastgele seçim kelimesinin hepsiyle çalıştırır. $x \in A$ için hepsi kabul edilir, $x \notin A$ için en az yarısı reddedilir. Demek ki $A \in \mathrm{P}$ olur. Öbür kapsama için $V$, $A$'ya kendisi karar versin ve paralarını göz ardı etsin.

$\mathrm{poly}(n)$ parayla rastgele seçim kelimeleri fazla sayıdadır. O zaman sınıf, polinom zamanda çalışan, elemanları her zaman kabul eden ve öbür her kelimeyi en az $\frac12$ olasılıkla reddeden rastgele bir makinesi olan kümelerden oluşur. Bunlar, tümleyeni $\mathrm{RP}$ içinde olan kümelerdir.
:::

::: solution exr:pcpg-small-cycles
*İki renk.* Çift sayı olan $n$ için renkler sırayla değişir ve sağlanmama değeri $0$'dır. Buna $n = 2$ de dahildir. Tek sayı olan $n$ için renkler sırayla değişemez, dolayısıyla en az bir ayrıt ihlal edilir. Köşeleri döngü boyunca sırayla iki renge boyayın. O zaman yalnızca son ayrıt ihlal edilir ve sağlanmama değeri $\frac1n$'dir. $n = 1$ için ilmek her zaman ihlal edilir ve $\frac1n = 1$ yine doğrudur.

*Üç renk.* $n = 1$ için değer $1$'dir. $n \geq 2$ için $0$'dır: iki rengi sırayla kullanın ve tek sayı olan $n \geq 3$ için son köşeye üçüncü rengi verin.
:::

::: solution exr:pcpg-four-ones
$z = x_1 + x_2$ ve $z + x_3 + x_4 = 1$ alın. Birinci denklem tam olarak birlerinin sayısı tek sayı olan $(z, x_1, x_2)$ kelimeleri için, ikincisi ise birlerinin sayısı çift sayı olan $(z, x_3, x_4)$ kelimeleri için bozulur. Her kelime bir tümceyle dışlanır:
$$ (\neg z \vee x_1 \vee x_2) \wedge (z \vee \neg x_1 \vee x_2) \wedge (z \vee x_1 \vee \neg x_2) \wedge (\neg z \vee \neg x_1 \vee \neg x_2) , $$
$$ (z \vee x_3 \vee x_4) \wedge (z \vee \neg x_3 \vee \neg x_4) \wedge (\neg z \vee x_3 \vee \neg x_4) \wedge (\neg z \vee \neg x_3 \vee x_4) . $$
Denklem geçerliyse $z = x_1 + x_2$ sekiz tümcenin hepsini sağlar. Bozuluyorsa her $z$ için $z$'li iki denklemden en az biri bozulur ve o zaman onun dört tümcesinden tam olarak biri ihlal edilir. İki denklemin toplamı verilen denklemdir, dolayısıyla tam olarak biri bozulur. Demek ki $z$'nin her iki değeri için de sekiz tümceden tam olarak biri ihlal edilir.
:::

::: solution exr:pcpg-length
$x$ girdisi için makine $V$'yi bütün rastgele seçim kelimeleriyle çalıştırır ve yerleri listeler. Bunlardan en çok $q(n) \, 2^{r(n)}$ tane vardır. Her yer için bir bit tahmin eder, $V$'yi bütün rastgele seçim kelimeleriyle ve bu bitlerle yeniden çalıştırır ve $V$ her seferinde kabul ederse kabul eder. $x \in A$ için doğru tahmin vardır. $x \notin A$ için her tahmin bir rastgele seçim kelimesi tarafından reddedilir. $V$ listesini polinom zamanda yazdığından $q$ en çok bir polinom kadardır. Liste sıralıysa, listede aramayla birlikte bir çalıştırma polinom zamana mal olur, çünkü yerleri $O(r(n) + \log q(n))$ karşılaştırmayla bulunabilir. Demek ki süre en çok $2^{r(n)} p(n)$'dir.

$r(n) = n^c + c$ için bu, bir $p'$ polinomu için en çok $2^{p'(n)}$'dir. Demek ki $\mathrm{PCP}(\mathrm{poly}(n), O(1))$, nondeterministik bir makinenin böyle bir zamanda karar verdiği kümelerin sınıfı olan $\mathrm{NEXP}$ tarafından kapsanır.
:::

::: solution exr:pcpg-constants
(a) $p = \frac12$ ve $s = 1024$ ile
$$ \begin{aligned} \log_{10} \kappa &= - \frac{\ln 2048 + 2 (4 + \sqrt{2048})}{\ln 10} = -46.093\ldots , \\ \log_{10} \beta &= 4 \log_{10} \kappa - \log_{10} \Bigl( 4 + \frac{520}{8 - 5 \sqrt 2} \Bigr) = -187.125\ldots . \end{aligned} $$
olur. Demek ki $\log_{10} t = 2 (\log_{10} 13\,440\,000 - \log_{10} \beta) = 388.507\ldots$'dir ve $t$'nin $389$ basamağı vardır. `examples/D14/pcp` içindeki `TestRoundConstants` testi bunu yineler.

(b) $h > 130^t$ olduğundan $\log_{10} h > t \log_{10} 130 > 2t > 10^{388}$ olur. $D_e$ devrelerinin $k = 2 \cdot 2^h$ girdisi vardır ve sınayıcının sisteminin $s \geq k$ değişkeni vardır. Demek ki $K \geq K_h = 10 R > 2^{2 s^2} \geq 2^{8 \cdot 2^{2h}} > 2^{2^h}$ olur.

(c) $t = 13\,440\,000^2 = 180\,633\,600\,000\,000$, yaklaşık $1.8 \cdot 10^{14}$.
:::

::: solution exr:pcpg-two-queries
(a) Her değişken için bir köşe ve her kısıt için bir köşe alın. Bir değişkenin harfinin ilk biti onun değeridir. Bir kısıtın harfi $q$ cevabı önerir. Her $h \leq q$ için kısıttan $h$ numaralı değişkenine bir ayrıt vardır. Önerilen cevaplar kabul ediliyorsa ve $h$ numaralı cevap değişkenin değeriyse ayrıt sağlanır. Bu, @lem:pcpg-tester-graph içindeki kuruluştur. $I$'nin bütün kısıtları sağlayan bir ataması, $G$'nin ihlal edilen ayrıtı olmayan bir atamasını verir. Tersine, $G$'nin herhangi bir atamasını alın. Değerleri $I$'nin en az $\varepsilon m$ kısıtını ihlal eder ve bunların her birinin ihlal edilen en az bir ayrıtı vardır. $qm$ ayrıt vardır, dolayısıyla $\mathrm{UNSAT}(G) \geq \frac{\varepsilon}{q}$ olur.

(b) $\mathrm{val}(I) = 1$ olup olmadığına karar veririz. Bu, vaat probleminin iki kümesini ayırır. İki bitli bir kısıt en çok dört kelimeyi reddeder ve reddedilen her kelime iki literalli bir tümceyle dışlanır. Demek ki $\mathrm{val}(I) = 1$, iki literalli en çok $4m$ tümcesi olan bir formülün sağlanabilir olduğunu söyler. Bir kısıtın iki değişkeni eşitse bir tümce bir literali iki kez ya da bir değişkeni ve değillemesini içerebilir. Birincisi bir literalli bir tümcedir, ikincisi her zaman doğrudur. @prop:ckl-two-sat gereğince buna polinom zamanda karar verilir.
:::

::: solution exr:pcpg-three-bits
(a) @cor:pcpg-max-three-sat içindeki $\varphi_x$ formülü, her kısıtında üç bit olan bir örnektir. Değeri $x \in A$ için $1$, $x \notin A$ için en çok $1 - \varepsilon$'dur. @thm:pcpg-equivalence ispatının ikinci kısmı $O(\log n)$ paralı bir doğrulayıcı verir. Bir çalıştırma üç bit okur ve en az $\frac{\varepsilon}{2}$ olasılıkla reddeder.

(b) $V$, $A$ için böyle bir doğrulayıcı olsun. Sayısı polinom olan rastgele seçim kelimelerinin her biri için, $\{0, 1\}^3$ içindeki, $V$'nin kabul ettiği ve eşit yerlerde eşit bitleri olan cevapları listeleyin. Şunu iddia ediyoruz: ancak ve ancak hiçbir liste boş değil ise $x \in A$ olur. Bu, polinom zamanda kontrol edilebilir.

$x \in A$ ise iyi ispat her listenin bir elemanını verir. Şimdi hiçbir liste boş olmasın ve ispatın bitlerini bağımsız ve düzgün dağılımla seçin. Her rastgele seçim kelimesi için ispat, üç yerde listenin sabit bir elemanıyla en az $\frac18$ olasılıkla aynıdır. Demek ki kabul eden rastgele seçim kelimelerinin beklenen oranı en az $\frac18$'dir ve bir ispat en az $\frac18$ olasılıkla kabul edilir. Varsayım gereğince o zaman $x \in A$'dır. Demek ki her $A \in \mathrm{NP}$, $\mathrm{P}$ içindedir.
:::

::: solution exr:pcpg-no-expander
(a) Her köşenin üçgeninde iki ayrıtı ve bir ilmeği vardır, dolayısıyla $d = 3$'tür. Birinci üçgende $1$, ikincide $-1$, öbürlerinde $0$ olan fonksiyon $\mathbf{1}$'e ortogonaldir ve özdeğeri $3$'tür. Demek ki $\lambda(G_m) = 3 = d$'dir. $6m$ ayrıt vardır. Birinci üçgende bir ayrıt ihlal edilir ve daha fazlası gerekmez. Demek ki $\mathrm{UNSAT}(G_m) = \frac{1}{6m}$ olur.

(b) Bütün köşeler hakkındaki bütün görüşlere birinci harfi verin. Birinci üçgenin dışında başlayan bir yürüyüş dışarıda kalır ve bütün kısıtları sağlanır. Yürüyüşlerin yalnızca $\frac{1}{m}$ oranı birinci üçgende başlar.

(c) $\beta > 0$ eşitsizliği bütün $m$ ve $t$ için sağlasın. $m = t \geq 2$ için eşitsizlik şunu söyler:
$$ \frac1t \geq \beta \sqrt t \, \min \Bigl( \frac{1}{6t}, \frac1t \Bigr) = \frac{\beta \sqrt t}{6 t} . $$
Demek ki bütün $t \geq 2$ için $\sqrt t \leq \frac{6}{\beta}$ olur. Bu, $t > \frac{36}{\beta^2}$ için yanlıştır.
:::

::: solution exr:pcpg-self-correction
(a) İki doğrusal fonksiyonun $f$'ye uzaklığı en çok $\frac18$ olsun. O zaman birbirlerine uzaklıkları en çok $\frac14$'tür. Farklı doğrusal fonksiyonların uzaklığı $\frac12$'dir. Demek ki bunlar eşittir.

(b) $r = \lceil 8 \ln \frac1\varepsilon \rceil$ olsun. $z_1, \dots, z_r$'yi bağımsız ve düzgün dağılımla seçin ve $f(x + z_i) + f(z_i)$ değerleri arasında daha sık geçeni alın. @lem:pcpg-correct gereğince bu değerlerin her biri en az $\frac34$ olasılıkla doğrudur. Cevap yalnızca en çok $\frac r2$ değer doğruysa yanlıştır; bu, beklenen sayının en az $\frac r4$ altındadır. @thm:hoeffding gereğince bunun olasılığı en çok $\exp \bigl( - \frac{2 (r/4)^2}{r} \bigr) = e^{-r/8} \leq \varepsilon$'dur.

(c) Fonksiyon, $u_i = \ell(e_i)$ olmak üzere $\ell(x) = u \cdot x$'tir. $k$ değerin her birini $\varepsilon = \frac{1}{100k}$ ile bulun. Birleşim sınırı gereğince hepsi en az $0.99$ olasılıkla doğrudur. Bu, $2k \lceil 8 \ln(100k) \rceil$ soru ister.
:::

::: solution exr:pcpg-tensor-rank
Tablolar doğrusal olduğundan bütün $B$'ler için $g(B + y {y'}^T) + g(B) = w \cdot y {y'}^T$ olur. @eq:pcpg-tensor gereğince test ancak ve ancak $M \cdot y {y'}^T = y^T M y' = 1$ ise reddeder. $y^T M = 0$ olan $y$ kelimeleri $s - r$ boyutlu bir alt uzay oluşturur, dolayısıyla bütün $y$'lerin $2^{-r}$ oranıdır. Öbür her $y$ için bütün $y'$'lerin tam yarısı $1$ verir. Demek ki olasılık $\frac12 (1 - 2^{-r})$'dir.

$M \neq 0$ için rank $1, 2, \dots, s$ olur ve değerler $\frac14, \frac38, \frac{7}{16}, \dots$'dır. En küçüğü $\frac14$'tür. @ex:pcpg-two-equations içinde $u u^T$'nin tek $1$ elemanı $(1, 1)$'dedir, dolayısıyla $M$'nin tek $1$ elemanı $(1, 2)$'dedir ve rankı $1$'dir. Bu, $\frac14 \cdot 16\,384 = 4096$ rastgele seçim kelimesi verir.
:::

::: solution exr:pcpg-random-functions
(a) $x$ ve $y$'yi sabitleyin. $x$, $y$ ve $x + y$ üç farklı noktaysa düzgün dağılımlı bir fonksiyonun üç değeri bağımsızdır ve toplamları $\frac12$ olasılıkla $1$'dir. $x = y$ ise ya da $x, y$'den biri $0$ ise üç noktadan ikisi eşittir ve üçüncüsü $0$'dır. O zaman toplam $f(0)$'dır ve bu $\frac12$ olasılıkla $1$'dir. Her ikili bütün fonksiyonların yarısı tarafından reddedilir, dolayısıyla $\delta$'nın ortalaması $\frac12$'dir.

(b) `examples/D14/pcp` içindeki `TestRandomFunctions` testi, tohumu $(11, 2026)$ olan PCG üretecini kullanır ve şu ortalamaları bulur.

| $k$ | $4$ | $6$ | $8$ | $10$ |
| --- | --- | --- | --- | --- |
| reddetme | $0.4875$ | $0.5097$ | $0.5029$ | $0.5002$ |
| uzaklık | $0.2750$ | $0.3578$ | $0.4117$ | $0.4504$ |

(c) $\alpha$'yı sabitleyin. $f(x) \neq \alpha \cdot x$ olan noktaların sayısı, $2^k$ bağımsız hilesiz bitin toplamıdır. @thm:hoeffding gereğince bu sayı en çok $e^{-2 s^2 2^k}$ olasılıkla en çok $(\frac12 - s) 2^k$'dir. Bütün $\alpha$'lar üzerinden birleşim sınırı şunu verir:
$$ \Pr \bigl[ \mathrm{dist}(f) \leq \tfrac12 - s \bigr] \leq 2^k e^{- 2 s^2 2^k} , $$
ve bu, her sabit $s > 0$ için $0$'a yakınsar. Öte yandan her zaman $\mathrm{dist}(f) \leq \frac12$'dir. $\mathrm{dist}(f) > \frac12$ olsaydı bütün katsayılar negatif olurdu. Mutlak değerlerinin toplamı @eq:pcpg-parseval gereğince $|F(0)| = 1$ olurdu ve karelerinin toplamı da $1$'dir. O zaman yalnızca bir katsayı sıfırdan farklıdır, ama en az iki katsayı vardır.
:::

::: solution exr:pcpg-parseval
Kareyi açın ve toplamların sırasını değiştirin. $\chi_\alpha(x) \chi_\alpha(y)$ çarpımı $\chi_\alpha(x + y)$'dir. $z = x + y \neq 0$ için $z_i = 1$ olan bir $i$ yeri vardır. $\alpha_i$'yi değiştirmek $\chi_\alpha(z)$'nin işaretini değiştirir, dolayısıyla $\alpha$ üzerinden toplam $0$'dır. $x = y$ için toplam $2^n$'dir.

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.Algebra.BigOperators.Fin
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic

open Finset

def chi {n : ℕ} (a x : Fin n → ZMod 2) : ℝ := if ∑ i, a i * x i = 0 then 1 else -1

theorem parseval {n : ℕ} (f : (Fin n → ZMod 2) → ℝ) :
    ∑ a, (∑ x, f x * chi a x) ^ 2 = 2 ^ n * ∑ x, f x ^ 2 := by
  have two : ∀ u v : ZMod 2, (if u = 0 then (1 : ℝ) else -1) * (if v = 0 then 1 else -1)
      = if u + v = 0 then 1 else -1 := by
    intro u v
    have h : ∀ w : ZMod 2, w = 0 ∨ w = 1 := by decide
    have h2 : (1 : ZMod 2) + 1 = 0 := by decide
    rcases h u with rfl | rfl <;> rcases h v with rfl | rfl <;> simp [h2]
  have mul : ∀ a x y : Fin n → ZMod 2, chi a x * chi a y = chi a (x + y) := fun a x y => by
    simp only [chi, two, Pi.add_apply, mul_add, sum_add_distrib]
  have flip : ∀ z : Fin n → ZMod 2, z ≠ 0 → ∑ a, chi a z = 0 := fun z hz => by
    obtain ⟨i, hi⟩ := Function.ne_iff.1 hz
    have h1 : z i = 1 := (by decide : ∀ u : ZMod 2, u ≠ 0 → u = 1) _ hi
    have step : ∀ a, chi (a + Pi.single i 1) z = -chi a z := fun a => by
      have e : ∑ j, (a + Pi.single i 1 : Fin n → ZMod 2) j * z j = ∑ j, a j * z j + 1 := by
        simp [add_mul, sum_add_distrib, Pi.single_apply, h1]
      rw [chi, e, ← two, chi]
      simp
    have := Equiv.sum_comp (Equiv.addRight (Pi.single i (1 : ZMod 2))) fun a => chi a z
    simp only [Equiv.coe_addRight, step, sum_neg_distrib] at this
    linarith
  have same : ∀ x y : Fin n → ZMod 2, ∑ a, chi a (x + y) = if x = y then 2 ^ n else 0 := by
    intro x y
    have add0 : x + y = 0 ↔ x = y := by
      rw [add_eq_zero_iff_eq_neg, show -y = y from funext fun i => ZMod.neg_eq_self_mod_two _]
    split_ifs with h
    · rw [add0.2 h]
      simp [chi]
    · exact flip _ fun h0 => h (add0.1 h0)
  calc ∑ a, (∑ x, f x * chi a x) ^ 2
      = ∑ a, ∑ x, ∑ y, f x * f y * chi a (x + y) := by
        refine sum_congr rfl fun a _ => ?_
        rw [sq, sum_mul_sum]
        exact sum_congr rfl fun x _ => sum_congr rfl fun y _ => by rw [← mul a x y]; ring
    _ = ∑ x, ∑ y, f x * f y * ∑ a, chi a (x + y) := by
        rw [sum_comm]
        refine sum_congr rfl fun x _ => ?_
        rw [sum_comm]
        exact sum_congr rfl fun y _ => (mul_sum _ _ _).symm
    _ = 2 ^ n * ∑ x, f x ^ 2 := by
        simp only [same, mul_ite, mul_zero, sum_ite_eq, mem_univ, ite_true, mul_sum]
        exact sum_congr rfl fun x _ => by ring
```
:::

::: solution exr:pcpg-lower-curve
(a) $\ell$ doğrusal olduğundan test ancak ve ancak $x$, $y$, $x + y$ noktalarından tek sayıda tanesi $S$ içinde ise reddeder. $X_1, X_2, X_3$ üç olayın göstergeleri olsun. $X_i \in \{0, 1\}$ sayıları için
$$ X_1 + X_2 + X_3 - 2 (X_1 X_2 + X_1 X_3 + X_2 X_3) + 4 X_1 X_2 X_3 $$
ifadesi, toplam tek sayıysa $1$, çift sayıysa $0$'dır: bir, iki ve üç tane bir için $1$, $2 - 2 = 0$ ve $3 - 6 + 4 = 1$ olur. Noktaların her biri düzgün dağılımlıdır ve herhangi ikisi bağımsızdır. Demek ki ortalama $3 \eta - 6 \eta^2 + 4T$'dir. $T$'nin olayı “$x \in S$ ve $y \in S$” olayının içindedir, dolayısıyla $T \leq \eta^2$ olur.

(b) Birinci sınır @thm:pcpg-blr teoremidir, ikincisi ise $T \geq 0$ ile (a) maddesidir. $3 \eta - 6 \eta^2 > \eta$ tam olarak $0 < \eta < \frac13$ için geçerlidir.

(c) Çoğunluk için $\eta = \frac14$ ve $3 \eta - 6 \eta^2 = \frac38 = \delta$'dır, dolayısıyla $T = 0$ olur. $x_1 x_2 + x_3 x_4$ için $\eta = \frac38$'dir, dolayısıyla $3 \eta - 6 \eta^2 = \frac{9}{32}$ ve $\delta = \frac{15}{32}$ olur. Demek ki $T = \frac14 \cdot \frac{6}{32} = \frac{3}{64}$'tür.
:::

::: solution exr:pcpg-square-root
(a) $c = \frac k2 + \frac J4$ koyun. Toplamda $m \geq c$ için $\Pr[M = m]$'yi, $m < c$ için $\Pr[M' = m]$'yi kullanın. Demek ki toplam en çok $\Pr[M \geq c] + \Pr[M' < c]$'dir. Ortalamalar $\frac k2$ ve $\frac{k + J}{2}$'dir, ikisinin de $c$'ye uzaklığı $\frac J4$'tür ve varyanslar $\frac k4$ ve $\frac{k + J}{4}$'tür. @thm:chebyshev-inequality gereğince toplam en çok şudur:
$$ \frac{k / 4}{J^2 / 16} + \frac{(k + J)/4}{J^2 / 16} = \frac{4 (2k + J)}{J^2} . $$

(b) $J^2 \geq 100 k$ ve $J \geq 10 \sqrt{k} \geq 100$ olduğundan sınır $\frac{8k}{J^2} + \frac4J \leq \frac{8}{100} + \frac{4}{100}$'dür.

(c) İspat, tipik $m$ sayıları için $P_{k_0 + j}(m)$ ve $P_{k_0}(m)$ olasılıklarını @eq:pcpg-ratio ile karşılaştırır. Oradaki üs $\frac{j^2}{k_0 p}$ terimini içerir. Bu terim yalnızca $j$ en çok bir sabit çarpı $\sqrt{k_0}$ ise sınırlıdır. (b) maddesine göre bu, tahminin bir zayıflığı değildir. Çok daha uzun bir pencere için, iki uzunluktaki boş olmayan adımların tipik sayıları neredeyse ayrıktır. Demek ki $k_0$ adımdan sonra yaygın olan bir harf, bu karşılaştırmanın söyleyebildiği kadarıyla, $k_0 + j$ adımdan sonra seyrek olabilir.
:::

::: solution exr:pcpg-colour-gap
*Kuruluş.* $H$ çizgesinin üç $T$, $F$, $B$ köşesi, her $x$ değişkeni için $x$ ve $\neg x$ olmak üzere iki köşesi ve her tümce için altı köşesi vardır. Ayrıtları şunlardır.

- $T, F, B$ üçgeni, her ayrıtı $m$ kez. Bunlar $3m$ ayrıttır.
- Her $x$ değişkeni için $x, \neg x, B$ üçgeni, her ayrıtı $x$'in $\varphi$ içinde geçtiği sayıda. Değişkenler toplam $3m$ kez geçer, dolayısıyla bunlar $9m$ ayrıttır.
- $\lambda_1 \vee \lambda_2 \vee \lambda_3$ tümcesi için $p, q, r$ ve $p', q', r'$ üçgenleri ve $\lambda_1 p$, $\lambda_2 q$, $r p'$, $\lambda_3 q'$, $r' F$, $r' B$ ayrıtları. Bunlar her tümce için $12$ ayrıttır.

Hepsi birlikte $24m$ ayrıttır.

*VEYA olarak bir üçgen.* $T, F, B$'nin renkleri farklı olsun ve onlara aynı adları verin. $\lambda_1, \lambda_2$'nin renkleri $\{T, F\}$ içinde olsun ve birinci üçgenin hiçbir ayrıtı ve $\lambda_1$ ile $\lambda_2$'den ona giden hiçbir ayrıt ihlal edilmesin. İkisinin de rengi $F$ ise $p, q$'nun renkleri $T, B$ ve $r$'nin rengi $F$ olur. Birinin rengi $T$ ise $r$'nin rengi $T$ olabilir: $p$ ve $q$, $F$ ve $B$ renklerini alır; rengi $F$ olan bir köşenin yanındaki $B$'yi alır.

*Sağlanabilir formüller.* Literalleri değerleriyle boyayın. Her tümcede $r$'ye $\lambda_1 \vee \lambda_2$'nin değerini, $r'$'ye $T$ değerini verin. Önceki paragrafa göre bu mümkündür. Hiçbir ayrıt ihlal edilmez.

*Aralık.* Renklerin herhangi bir atamasını alın ve bu atama $k$ ayrıtı ihlal etsin. $k \geq m$ ise $\varepsilon \leq 1$ olduğundan gösterilecek bir şey yoktur. $k < m$ olsun. O zaman $T, F, B$ üçgeninin ihlal edilen ayrıtı yoktur, çünkü oradaki her ayrıt $m$ kez sayılır. Üçgeninin ihlal edilen bir ayrıtı olan bir değişkene *bozuk* deyin. Öbür değişkenlerin $x$'te $T$ ve $F$ renklerinden biri, $\neg x$'te öbürü vardır. Bu onlara değerler verir. Bozuk değişkenler herhangi değerler alsın.

Bozuk değişkeni ve $12$ ayrıtı arasında ihlal edilen ayrıtı olmayan bir tümce sağlanır. Bütün literallerinin rengi $F$ olsaydı $r$'nin, sonra $r'$'nün de rengi $F$ olurdu; bu, $r' F$ ayrıtına aykırıdır. Demek ki ihlal edilen her tümcenin ya kendisine ait ihlal edilen bir ayrıtı ya da bozuk bir değişkeni vardır. $o$ tümcede geçen bozuk bir değişken, ihlal edilen en az $o$ ayrıta mal olur. Demek ki en çok $k$ tümce ihlal edilir ve $k \geq \varepsilon m$ olur.

Bu durumda kısıt çizgesinin sağlanmama değeri en az $\frac{\varepsilon}{24}$'tür. Demek ki $3$ renkle boyaması olan çizgeleri, üç rengin her atamasının ayrıtların en az $\frac{\varepsilon}{24}$ oranını ihlal ettiği çizgelerden ayırt etmek $\mathrm{NP}$-zordur; burada paralel ayrıtlar da sayılır.
:::

::: solution exr:pcpg-three-elements
$\chi_\alpha(x) = \omega^{\alpha \cdot x}$ ve $\hat F(\alpha) = 3^{-k} \sum_x F(x) \overline{\chi_\alpha(x)}$ koyun. $z \neq 0$ için $\sum_\alpha \chi_\alpha(z)$ toplamı $0$, $z = 0$ için $3^k$'dir. Demek ki
$$ \sum_\alpha |\hat F(\alpha)|^2 = 3^{-2k} \sum_{x, y} F(x) \overline{F(y)} \sum_\alpha \chi_\alpha(y - x) = 3^{-k} \sum_x |F(x)|^2 = 1 , $$
ve aynı biçimde $F = \sum_\alpha \hat F(\alpha) \chi_\alpha$ olur.

$a \in \mathbb{F}_3$ için $\frac13 (1 + \omega^a + \omega^{-a}) = \frac13 (1 + 2 \, \mathrm{Re} \, \omega^a)$ sayısı $a = 0$ için $1$, aksi hâlde $0$'dır. $a = f(x) + f(y) - f(x + y)$ ve $x$ ile $y$ üzerinden ortalamayı alın. $F$ için toplamları yerine koymak, @thm:pcpg-blr içindeki gibi, yalnızca eşit indisleri bırakır ve
$$ 1 - \delta = \frac13 \Bigl( 1 + 2 \, \mathrm{Re} \sum_\alpha \hat F(\alpha)^2 \, \overline{\hat F(\alpha)} \Bigr) = \frac13 \Bigl( 1 + 2 \sum_\alpha |\hat F(\alpha)|^2 \, \mathrm{Re} \, \hat F(\alpha) \Bigr) \leq \frac13 \Bigl( 1 + 2 \max_\alpha \mathrm{Re} \, \hat F(\alpha) \Bigr) . $$
olur. Şimdi $a = f(x) - \alpha \cdot x$ ve $x$ üzerinden ortalamayı alın. $f$'nin $\alpha \cdot x$ ile aynı olduğu noktaların oranı $\frac13 (1 + 2 \, \mathrm{Re} \, \hat F(\alpha))$'dır. En iyi $\alpha$ için bu en az $1 - \delta$'dır.
:::

::: solution exr:pcpg-long-code
$\varphi \colon \{0, 1\}^k \to \mathbb{F}_2$ fonksiyonları $2^k$ boyutlu bir uzayın vektörleridir, dolayısıyla $L$ tablosunun $N = 2^{2^k}$ biti vardır. Test sekiz bit okur: $L(\varphi)$, $L(\psi)$, $L(\varphi + \psi)$, $L(\chi)$, $L(\chi + \varphi \psi)$, $L(\varphi + C)$, $L(\varphi + x_i)$ ve $a_i$.

*Kabul edilen kelimeler.* $C(a) = 1$ ve $L(\varphi) = \varphi(a)$ olsun. O zaman dört denklemin hepsi geçerlidir; üçüncüsü $C(a) = 1$ olduğu için geçerlidir.

*Uzak olan kelimeler.* $a$, $C$'den $\delta$-uzak, $L$ herhangi bir tablo ve $\theta = \frac{1}{20}$ olsun. $\mathrm{dist}(L) \geq \theta$ ise @thm:pcpg-blr gereğince Test 1 en az $\theta$ olasılıkla reddeder. Aksi hâlde $L$'nin doğrusal bir $\Lambda$ fonksiyonuna uzaklığı $\theta$'dan küçüktür. Bu uzaydaki doğrusal fonksiyonlar, $\{0, 1\}^k$'nin $T$ alt kümeleri için $\Lambda(\varphi) = \sum_{w \in T} \varphi(w)$ fonksiyonlarıdır.

- *$T$'nin en az iki elemanı vardır.* O zaman $\Lambda(\varphi) \Lambda(\psi) + \Lambda(\varphi \psi)$, $T$ içindeki bütün $w \neq w'$ üzerinden $\varphi(w) \psi(w')$'nün toplamıdır. Bu, sıfır olmayan bir bilineer formdur. @lem:pcpg-long-proof ispatındaki gibi, en az $\frac14$ olasılıkla $1$'dir. $L(\varphi)$, $L(\psi)$ değerlerinin ikisi birden en az $1 - 2 \theta$ olasılıkla $\Lambda$'nınkilerdir ve @lem:pcpg-correct gereğince en az $1 - 2\theta$ olasılıkla $L(\chi + \varphi \psi) + L(\chi) = \Lambda(\varphi \psi)$ olur. Demek ki Test 2 en az $\frac14 - 4 \theta = \frac{1}{20}$ olasılıkla reddeder.
- *$T$ boştur ya da $C(w) = 0$ olmak üzere $T = \{w\}$'dir.* O zaman $\Lambda(C) = 0$'dır ve @lem:pcpg-correct gereğince Test 3 en az $1 - 2 \theta = \frac{9}{10}$ olasılıkla reddeder.
- *$C(w) = 1$ olmak üzere $T = \{w\}$'dir.* O zaman $\Lambda(x_i) = w_i$'dir ve bütün $i$'lerin en az $\delta$ oranı için $a_i \neq w_i$'dir. Böyle her $i$ için Test 4 en az $\frac{9}{10}$ olasılıkla, dolayısıyla toplamda en az $\frac{9}{10} \delta$ olasılıkla reddeder.

$C$ hiçbir kelimeyi kabul etmiyorsa son durum ortaya çıkmaz. Bütün durumlarda olasılık en az $\frac{\delta}{20}$'dir. Eklenen ispatın $2^{2^k}$ biti vardır. Bu, kapıların sayısına bağlı değildir.
:::
