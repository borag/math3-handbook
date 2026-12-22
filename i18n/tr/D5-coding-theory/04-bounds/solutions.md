---
title: "Çözümler"
source: content/D5-coding-theory/04-bounds/solutions.md
source_hash: "4f41b138"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cbd-opening
1. $d = n$ olduğu için $A_3(2, 2) = 3$'tür. Lemmanın 3. maddesi gereğince $A_2(3, 2) = A_2(2, 1) = 4$'tür.
2. $A_2(10, 4) = A_2(9, 3) = 40$ ve $A_2(10, 6) = A_2(9, 5) = 6$.
3. Bütün kod kelimelerine bir kod kelimesini eklemek hiçbir uzaklığı değiştirmez ve bu kod kelimesini 0'a taşır.
:::

::: answer chk:cbd-singleton
1. $k \le 10 - 4 + 1 = 7$. Hiçbir ikili doğrusal kod ona ulaşmaz, çünkü $2 \le k \le n - 1$ olan bir ikili MDS kodunda $d = 2$'dir.
2. Örneğin $1011$ ve $0112$ satırları. $(1, 0)$, $(0, 1)$, $(1, 1)$, $(1, 2)$ sütunlarının herhangi ikisi bağımsızdır.
3. $k$ konumdan oluşan her küme bir bilgi kümesi olsaydı, @prop:cbd-mds-columns gereğince $C$ bir MDS kodu olurdu. Ama bir ikili doğrusal MDS kodunda $k = 1$, $k = n - 1$ ya da $k = n$'dir.
:::

::: answer chk:cbd-hamming
1. $V_2(9, 1) = 10$'dur, dolayısıyla sınır $\lfloor 512/10 \rfloor = 51$'dir. Gerçek değer 40'tır.
2. $t = 0$ için, yani $d = 1$ ve $d = 2$ için.
3. $V_3(4, 1) = 1 + 4 \cdot 2 = 9$ ve $9 \cdot 9 = 81 = 3^4$.
:::

::: answer chk:cbd-plotkin
1. Burada $\theta n = 8/3$'tür, dolayısıyla sınır $3/(1/3) = 9$'dur. Tetrakod ona ulaşır.
2. Hayır. Sınır $12/(12 - 10) = 6$'dır.
3. Son adımda, $d - \theta n$ ile bölerken. $d \le \theta n$ için $M (d - \theta n) \le d$ eşitsizliği her $M$ için doğrudur.
:::

::: answer chk:cbd-gv
1. $V_2(7, 2) = 1 + 7 + 21 = 29$ ve $128/29 \approx 4.4$'tür, dolayısıyla sınır 5'tir. Gerçek değer 16'dır.
2. Koşul $V_2(n - 1, 1) = n < 2^{n - k}$'dir. $r = n - k$ ile en büyük uzunluk $2^r - 1$, yani Hamming kodunun uzunluğudur. Demek ki $d = 3$ için teorem Hamming kodlarını verir.
3. Seçim, her kelimenin bir kod kelimesine uzaklığı en çok $d - 1$ olduğunda durur. Demek ki $d - 1$ yarıçaplı yuvarlar uzayı örter. Daha küçük yarıçaplı yuvarlar ayrıktır ve uzayı örtmeyebilirler.
:::

::: answer chk:cbd-asymptotic
1. Evet, çünkü $1 - h(0.2) \approx 0.278 > 0.25$'tir ve alt sınır her uzunluk için geçerlidir. $0.55$ oranı için hayır, çünkü $\alpha_2(0.2) \le 1 - h(0.1) \approx 0.531$'dir.
2. Hayır. Göreli uzaklık 1'dir, ama $1/n$ oranı 0'a yakınsar.
3. $\delta > \theta$ için $h_q$ fonksiyonu azalır ve $1 - h_q(\delta)$ pozitiftir. Ama Plotkin sınırı orada $\alpha_q(\delta) = 0$ verir. Demek ki ifade yanlış olurdu.
:::

::: answer chk:cbd-explicit
1. Hayır, çünkü $\delta = 101/n$, 0'a yakınsar.
2. $q = 4$ için 0, $q = 9$ için $1/2$'dir. $\mathbb{F}_4$ üzerinde doğru hiçbir şey söylemez, çünkü her kod için $R + \delta > 0$'dır.
3. Hayır. $1 - 1/n$ oranı 1'e yakınsar, ama $\delta = 2/n$, 0'a yakınsar.
:::

## Alıştırmalar

::: solution exr:cbd-singleton-743
Sınır $k + d \le 8$'dir ve kod için $k + d = 7$'dir. $k = 4$ için sınır $d = 4$'e izin verir. Bir ikili $[7, 4, 4]$ kodu, $2 \le k \le n - 1$ olan bir MDS kodu olurdu. @prop:cbd-binary-mds gereğince bu, $k = 6$ olan çift ağırlık kodu olurdu.
:::

::: solution exr:cbd-hamming-ten
Üçünde de $t = 2$'dir. $V_2(10, 2) = 56$, $\lfloor 1024/56 \rfloor = 18$ verir. $V_2(11, 2) = 1 + 11 + 55 = 67$, $\lfloor 2048/67 \rfloor = 30$ verir. $V_3(10, 2) = 1 + 20 + 180 = 201$, $\lfloor 59\,049/201 \rfloor = 293$ verir. $A_2(10, 5) = A_2(11, 6)$ olduğu için 18 ve 30'un ikisi de onun üst sınırıdır ve 18 daha iyidir.
:::

::: solution exr:cbd-plotkin-eight
Burada $\theta n = 4$'tür, dolayısıyla $A_2(8, 5) \le 5/(5 - 4) = 5$'tir. @lem:cbd-change-length gereğince $A_2(8, 5) = A_2(9, 6) \le 6/(6 - 4.5) = 4$'tür. $00000000$, $11111000$, $00011111$ ve $11100111$ kelimelerinin uzaklıkları 5, 5, 6, 6, 5 ve 5'tir. Demek ki $A_2(8, 5) = 4$'tür.
:::

::: solution exr:cbd-exact-distance
$C$, $A_q(n, d) \ge q \ge 2$ kelimesi olan ve bütün uzaklıkları en az $d$ olan bir kod, $e$ de onun en küçük uzaklığı olsun. $e = d$ ise iş bitmiştir. $e > d$ ise, uzaklıkları $e$ olan $c$ ve $c'$ kod kelimelerini alın. $c$'nin, farklı oldukları bir konumdaki harfini $c'$'nün oradaki harfiyle değiştirin. $c$'nin $c'$'ye uzaklığı artık $e - 1$'dir ve $c$'nin öteki kod kelimelerine uzaklıklarının her biri en çok 1 azalır. Demek ki bütün uzaklıklar en az $e - 1 \ge d$'dir. Yeni kodun büyüklüğü aynı, en küçük uzaklığı $e - 1$'dir. $e - d$ adım sonra $d$ olur.
:::

::: solution exr:cbd-singleton
Lemmanın 1. maddesini $d - 1$ kez uygulayın. Bu $A_q(n, d) \le A_q(n - d + 1, 1) = q^{n - d + 1}$ verir.

$C$, $1 \le k \le n - 1$ olan doğrusal bir $[n, k, d]_q$ kodu olsun. Denetim matrisinin $n - k$ satırı vardır, dolayısıyla herhangi $n - k + 1$ sütun bağımlıdır. @thm:lcod-columns gereğince $d \le n - k + 1$'dir. $k = n$ için $d = 1$'dir.
:::

::: solution exr:cbd-hamming
$M$ kod kelimesinin etrafındaki $t$ yarıçaplı yuvarlar ayrıktır, dolayısıyla birleşimlerinde $M \, V_q(n, t)$ kelime vardır. Bu sayı, ancak ve ancak her kelime bir yuvardaysa $q^n$'dir ve o zaman kelime yalnızca bir yuvardadır.

$C$, $M \ge 2$ olan böyle bir kod ve $c$ bir kod kelimesi olsun. Başka bir kod kelimesinin $c$'ye uzaklığı en az $2t + 1$'dir, dolayısıyla $n \ge 2t + 1$'dir. $c$'ye uzaklığı $t + 1$ olan bir $y$ kelimesi seçin. Bu kelime bir $c' \ne c$ kod kelimesinin yuvarındadır. Demek ki $d(c, c') \le (t + 1) + t = 2t + 1$'dir ve en küçük uzaklık $2t + 1$'dir.
:::

::: solution exr:cbd-mds-dual
$C$ bir MDS kodu olsun ve $x \in C^{\perp}$, $\operatorname{wt}(x) \le k$ olan sıfırdan farklı bir kelime olsun. $x$'in desteğini içeren, $k$ konumluk bir $S$ kümesi seçin. @prop:cbd-mds-columns gereğince $S$ bir bilgi kümesidir. Demek ki $x_i \ne 0$ olan bir $i$ konumu için, $c_i = 1$ ve öteki $j \in S$'ler için $c_j = 0$ olan bir $c$ kod kelimesi vardır. O zaman $x \cdot c = x_i \ne 0$ olur, bu bir çelişkidir. Demek ki $C^{\perp}$'in en küçük uzaklığı en az $k + 1$'dir. Boyutu $n - k$'dir, dolayısıyla Singleton sınırı en çok $k + 1$ verir ve $C^{\perp}$ bir MDS kodudur. Öteki yön $(C^{\perp})^{\perp} = C$'den elde edilir.
:::

::: solution exr:cbd-binary-mds
Uzunluğu $d + 1$ olan üç ikili kelimenin uzaklıklarının toplamı en çok $2(d + 1)$'dir, çünkü bir koordinat üç ikiliden 0 ya da 2 tanesini ayırır. Bütün uzaklıklar en az $d$ olsaydı $3d \le 2d + 2$ olurdu, bu ise $d \ge 3$ için yanlıştır. Demek ki $A_2(d + 1, d) = 2$'dir. @lem:cbd-change-length lemmasının $n - d - 1$ kez uygulanan 2. maddesi $A_2(n, d) \le 2^{n - d - 1} \cdot 2 = 2^{n - d}$ verir.
:::

::: solution exr:cbd-plotkin-even
$C$'nin $M$ kelimesi olsun. $M \le 2$ için iddia doğrudur, çünkü $d \le n$, $d/(2d - n) \ge 1$ verir. $M \ge 3$ olsun. $m$ tane 1 içeren bir sütun $m(M - m)$ ikiliyi ayırır. Bu en çok $M^2/4$'tür ve $M$ tek sayıysa en çok $(M^2 - 1)/4$'tür. $M(M - 1)/2$ ikili üzerinden uzaklıkların toplamı en az $dM(M - 1)/2$'dir.

$M$ çift sayıysa $dM(M - 1)/2 \le nM^2/4$'tür, dolayısıyla $M(2d - n) \le 2d$ ve $M/2 \le d/(2d - n)$'dir. $M/2$ bir tam sayı olduğundan aşağı yuvarlayabiliriz. $M$ tek sayıysa $dM(M - 1)/2 \le n(M - 1)(M + 1)/4$'tür. Demek ki $2dM \le n(M + 1)$'dir ve bu $(M + 1)(2d - n) \le 2d$ ile aynıdır. $(M + 1)/2$ tam sayısı en çok $d/(2d - n)$'dir ve $M < M + 1 \le 2 \lfloor d/(2d - n) \rfloor$ olur.

$(7, 5)$ için sınır $2 \lfloor 5/3 \rfloor = 2$, $(8, 6)$ için $2 \lfloor 6/4 \rfloor = 2$'dir. İki kelime her zaman vardır, dolayısıyla iki değer de 2'dir.
:::

::: solution exr:cbd-clique
Sınırlar aşağı yuvarlanmıştır. $n = 6$ ve $n = 7$ için $d \le n/2$'dir ve Plotkin sınırı uygulanamaz.

| $n$ | $A_2(n, 3)$ | Singleton | Hamming | Plotkin |
|:--|:--|:--|:--|:--|
| 3 | 2 | 2 | 2 | 2 |
| 4 | 2 | 4 | 3 | 3 |
| 5 | 4 | 8 | 5 | 6 |
| 6 | 8 | 16 | 9 | |
| 7 | 16 | 32 | 16 | |

Şimdi $A_2(n, 3) = A_2(n + 1, 4)$'tür. $n + 1 = 4, 5, 6, 7$ için alıştırma $2 \lfloor 4/(8 - n - 1) \rfloor = 2, 2, 4, 8$ verir. $n + 1 = 8 = 2d$ için önerme $4d = 16$ verir.
:::

::: solution exr:cbd-lean-singleton
```lean
import Mathlib.InformationTheory.Hamming
import Mathlib.Data.Fintype.CardEmbedding
import Mathlib.Data.Fintype.BigOperators

theorem singleton_bound {q n d : ℕ} (hd : 1 ≤ d) (hdn : d ≤ n)
    (C : Finset (Fin n → Fin q))
    (hC : ∀ x ∈ C, ∀ y ∈ C, x ≠ y → d ≤ hammingDist x y) :
    C.card ≤ q ^ (n - d + 1) := by
  let f : C → (Fin (n - d + 1) → Fin q) :=
    fun x i => x.1 (Fin.castLE (by omega) i)
  have hf : Function.Injective f := by
    intro x y hxy
    by_contra hne
    have hdist := hC x.1 x.2 y.1 y.2 (fun h => hne (Subtype.ext h))
    have hsub : (Finset.univ.filter fun i => x.1 i ≠ y.1 i) ⊆
        Finset.univ.filter fun i : Fin n => n - d + 1 ≤ i.1 := by
      intro i hi
      simp only [Finset.mem_filter, Finset.mem_univ, true_and] at hi ⊢
      by_contra hlt
      exact hi (congrFun hxy ⟨i.1, by omega⟩)
    have hcard : (Finset.univ.filter fun i : Fin n => n - d + 1 ≤ i.1).card ≤ d - 1 := by
      rw [← Finset.card_map Fin.valEmbedding]
      calc _ ≤ (Finset.Ico (n - d + 1) n).card := by
            apply Finset.card_le_card
            intro j hj
            simp only [Finset.mem_map, Finset.mem_filter, Finset.mem_univ, true_and] at hj
            obtain ⟨i, hi, rfl⟩ := hj
            simp [Finset.mem_Ico, hi, i.2]
        _ = d - 1 := by simp; omega
    have := Finset.card_le_card hsub
    unfold hammingDist at hdist
    omega
  simpa using Fintype.card_le_of_injective f hf
```
İki kod kelimesinin görüntüsü aynıysa, yalnızca $i \ge n - d + 1$ konumlarında farklıdırlar. Bunlardan $d - 1$ tane vardır ve bu `hdist` ile çelişir. Aritmetik `omega`'ya bırakılmıştır.
:::

::: solution exr:cbd-plotkin
@thm:cbd-plotkin teoreminin ispatında $M(M - 1) d \le S \le \theta n M^2$'dir. Varsayım $M(d - \theta n) = d$ olduğunu söyler, dolayısıyla $M(M - 1) d = \theta n M^2$'dir ve iki eşitsizlik de eşitliktir. $S$ toplamının, her biri en az $d$ olan $M(M - 1)$ terimi vardır, dolayısıyla her terim $d$'dir. Her koordinatta, farklı olan sıralı ikililerin sayısı $\theta M^2$ olmalıdır, dolayısıyla $\sum_a (m_a - M/q)^2 = 0$'dır. Bu, her $a$ harfi için $m_a = M/q$ olduğu anlamına gelir.
:::

::: solution exr:cbd-varshamov
@thm:cbd-varshamov teoremini $n - 1$ uzunluğuna ve $d - 1$ uzaklığına uygulayın. Burada $1 \le k \le (n - 1) - 1$ ve $2 \le d - 1 \le n - 1$'dir ve koşul, verilen koşuldur. En küçük uzaklığı en az $d - 1$ olan bir $[n - 1, k]$ kodu elde ederiz. Her ağırlığı çift sayı yapan bir bit ekleyin. Yeni kod, boyutu $k$ olan bir doğrusal koddur. Sıfırdan farklı ağırlıkları çift sayıdır ve en az, tek sayı olan $d - 1$'dir, dolayısıyla en az $d$'dir.

@eq:cbd-ball-split içindeki gibi $V_2(n - 1, d - 2) = V_2(n - 2, d - 2) + V_2(n - 2, d - 3) \ge 2 V_2(n - 2, d - 3)$'tür. Demek ki $V_2(n - 1, d - 2) < 2^{n - k}$ yeni koşulu gerektirir. $n = 8$ ve $k = d = 4$ için eski koşul $V_2(7, 2) = 29 < 16$'dır ve bu yanlıştır. Yenisi $V_2(6, 1) = 7 < 8$'dir ve bu doğrudur. Demek ki bir $[8, 4, 4]$ kodu vardır.
:::

::: solution exr:cbd-random-linear
Sabit bir $m \ne 0$ için $mG$ kelimesi $\mathbb{F}_q^n$'de düzgün dağılımlıdır, dolayısıyla $\operatorname{wt}(mG) < d_0$ olasılığı $V_q(n, d_0 - 1)/q^n$'dir. $q^k - 1$ tane $m \ne 0$ kelimesi vardır. Demek ki söz konusu olasılık en çok $(q^k - 1) V_q(n, d_0 - 1)/q^n$'dir. Bu 1'den küçükse, bir $G$ için her $m \ne 0$ kelimesinde $\operatorname{wt}(mG) \ge d_0 \ge 1$ olur. Bu matrisin satırları bağımsızdır, dolayısıyla matris, en küçük uzaklığı en az $d_0$ olan bir $[n, k]_q$ kodu üretir.

$V = V_q(n, d_0 - 1)$ yazın. $(q^k - 1) V < q^n$ ise $(q^k - 1)(V - 1) < q^n - (q^k - 1) \le q^n - 1$'dir. Demek ki buradaki koşul önermedekini gerektirir. Daha güçlü olan koşul buradakidir ve önerme biraz daha fazlasını verir.
:::

::: solution exr:cbd-asymptotic
$q$ üzerindeki koşul $\delta < \theta$ olduğunu söyler. Tanım gereği $h_q(\delta) = \delta \log_q (q - 1) + h(\delta)/\log_2 q$'dur. Burada $\log_q (q - 1) \le 1$ ve $h(\delta) \le 1$'dir, dolayısıyla $h_q(\delta) \le \delta + 1/\log_2 q$'dur. Şimdi @thm:cbd-asymptotic, @eq:cbd-large-q eşitsizliklerinin hepsini verir. $1/\log_2 q \to 0$ olduğu için limit $1 - \delta$'dır.

$\delta > \theta$ ve $d = \lceil \delta n \rceil$ olsun. $x > \theta n$ için $x/(x - \theta n)$ fonksiyonu azalır, dolayısıyla Plotkin sınırı $A_q(n, d) \le \delta/(\delta - \theta)$ verir. Bu $n$'ye bağlı değildir, dolayısıyla $\alpha_q(\delta) = 0$'dır. $\delta = \theta$ ve herhangi bir $\delta' < \theta$ için $\alpha_q(\theta) \le \alpha_q(\delta') \le 1 - \delta'/\theta$'dır, çünkü $d$ büyürken $A_q(n, d)$ artmaz. $\delta' \to \theta$ alın.
:::

::: solution exr:cbd-singleton-paper
1. Öteki $n - k = d - 1$ konumu silin. $q^k$ kod kelimesi, @thm:cbd-singleton teoreminin ispatındaki gibi, birbirinden farklı kalır ve uzunluğu $k$ olan yalnızca $q^k$ kelime vardır.
2. $k = 2$ olsun ve bir $c$ kod kelimesini sabitleyin. 1\. madde gereğince her harf, verilen bir konumda tam olarak $q$ kod kelimesinde bulunur. Demek ki her $i$ konumu için, $i$'de $c$ ile uyuşan $q - 1$ başka kod kelimesi vardır. $d = n - 1$ olduğu için, $c$ dışında hiçbir kod kelimesi $c$ ile iki konumda uyuşmaz, dolayısıyla bu $n$ küme ayrıktır. Bu, $n(q - 1) \le q^2 - 1$ ve $n \le q + 1$ verir. $k \ge 3$ olsun. 1\. madde gereğince, son harfi sabit bir harf olan kod kelimelerinin sayısı $q^{k-1}$'dir. Bu harf olmadan, uzunluğu $n - 1$ ve uzaklıkları en az $d = (n - 1) - (k - 1) + 1$ olan bir kod oluştururlar ve bu kod yine Singleton sınırına ulaşır. $k - 2$ adım sonra $k = 2$ ve uzunluk $n - k + 2 \le q + 1$ olur.
3. $T$, $d$ konumluk bir küme ve $i \in T$ olsun. $T$'nin tümleyeninde $k - 1$ konum vardır ve bu tümleyen, $i$ ile birlikte bir bilgi kümesidir. Demek ki tam olarak $q$ kod kelimesi $T$'nin dışında sıfırdır; $i$'deki her harf için bir tane. Sıfırdan farklı $q - 1$ tanesinin ağırlığı en az $d$'dir, dolayısıyla destekleri $T$'dir. $\binom{n}{d}$ tane $T$ kümesi vardır ve ağırlığı $d$ olan her kelime bunlardan birine aittir. Tetrakodun ağırlığı 3 olan $\binom{4}{3} \cdot 2 = 8$ kelimesi vardır ve bunlar onun sıfırdan farklı bütün kelimeleridir.
:::
