---
title: Otomasyonun yapmadıkları
source: content/F4-formal-mathematics/07-automation/06-auto-limits.md
source_hash: "3e755510"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün her taktiği bir problem sınıfını çözer ve her birinin bir sınırı vardır. Bazı sınırlar matematikten gelir: hiçbir program bütün önermelere karar veremez. Diğerleri zamandan ve Mathlib değiştiğinde ispatların değişme biçiminden gelir. Bu kısım sınırları ve her sınırda ne yapılacağını gösterir.

## Hiçbir taktik her şeye karar vermez

Kısım 7.2 ile 7.4 arasındaki sınıflar karar verilebilirdir: değişmeli halkaların denklemleri, sıralı cisimler üzerinde doğrusal aritmetik, Presburger aritmetiği. Çarpmalı aritmetik karar verilebilir değildir, genel olarak birinci mertebeden mantık da değildir. Bu yüzden hiçbir taktik her doğru önermeyi ispatlamaz ve Kısım 7.5'teki arama taktikleri bir yerde durmak zorundadır. Durduklarında önerme yine de doğru olabilir.

Bir taktik kendi sınıfının içinde de tam olmayabilir. `omega` taktiğinin sabitlenmiş sürümdeki belgesi şöyle der: “It is not yet a full decision procedure (no ‘dark’ or ‘grey’ shadows).” Boşluğu gösteren bir sistem şudur. `grind` belgesinde yer alır:

```text
example (x y : ℤ) (h1 : 27 ≤ 11 * x + 13 * y) (h2 : 11 * x + 13 * y ≤ 45)
    (h3 : -10 ≤ 7 * x - 9 * y) (h4 : 7 * x - 9 * y ≤ 4) : False := by omega
error: omega could not prove the goal:
a possible counterexample may satisfy the constraints
  -10 ≤ 7*a - 9*b ≤ 4
  27 ≤ 11*a + 13*b ≤ 45
where
 a := x
 b := y
```

Sistemin $x = y = 3/2$ rasyonel çözümü vardır, bu yüzden `linarith` de hem `ℤ` üzerinde hem `ℚ` üzerinde başarısız olur. Ama sistemin tam sayı çözümü yoktur. Kısım 7.4'teki yok etme, gerçek gölgeyi hesaplar: rasyonel çözümler kümesinin izdüşümünü. Tam sayılar üzerinde, gerçek gölgenin bir noktası bir tam sayı noktasına yükselmek zorunda değildir. Pugh'un [@pugh1991] Omega testindeki karanlık gölge, tam sayı noktaları her zaman yükselen daha küçük bir kümedir. Karanlık gölgede tam sayı noktası yoksa ve gerçek gölgede varsa, Omega testi geri kalanı, yani gri gölgeyi arar. Lean'in `omega` taktiği bu adımlardan önce durur ve olası bir karşı örnek bildirir. `grind` hedefi ispatlar:

```lean
example (x y : ℤ) (h1 : 27 ≤ 11 * x + 13 * y) (h2 : 11 * x + 13 * y ≤ 45)
    (h3 : -10 ≤ 7 * x - 9 * y) (h4 : 7 * x - 9 * y ≤ 4) : False := by grind
```

## Atomlar

Uygulamadaki başarısızlıkların çoğunun nedeni daha basittir: taktik hedefin bir parçasını atom olarak görür. `linarith` için `Real.log x` bir atomdur, bu yüzden $\ln x \le x - 1$ eşitsizliğini ispatlayamaz. Ona lemmayı verin, ispatlayabilir:

```lean
example (x : ℝ) (h : 0 < x) : Real.log x ≤ x - 1 := by
  have := Real.log_le_sub_one_of_pos h
  linarith
```

`omega` için `2 ^ n` bir atomdur, bu yüzden $n \ge 2$ için $2n \le 2^n$ eşitsizliğini ispatlayamaz. Burada tümevarım, `omega`'nın eksik kaldığı adımı verir:

```lean
example (n : ℕ) (h : 2 ≤ n) : 2 * n ≤ 2 ^ n := by
  induction n, h using Nat.le_induction with
  | base => norm_num
  | succ k hk ih => rw [pow_succ]; omega
```

Adımda hedef, $2k \le 2^k$ hipoteziyle birlikte $2(k + 1) \le 2^k \cdot 2$ olur. `omega` için bu, $2^k$ atomunda doğrusaldır ve sonuç çıkar. Başarısız olan bir taktiğin hata iletisini atomları için okuyun: `omega` onları `where` sonrasında sıralar, `linarith` ise kullandığı hipotezleri gösterir.

## Zaman

Çok uzun çalışan bir taktik bir sınırda durur. Lean, ayrıntılandırma işini heartbeat birimiyle sayar; bu, ayrılan belleğin bir ölçüsüdür. Sayı her makinede aynıdır, bu yüzden bir makinede geçen ispat hepsinde geçer. `maxHeartbeats` seçeneği her bildirim için sınırı binlik olarak belirler; varsayılan değer 200 000'dir. Küçük bir sınırla `ring`, $(a + b + c)^8$ üzerinde durur:

```text
set_option maxHeartbeats 200 in
example (a b c : ℝ) : (a + b + c) ^ 8 = (c + b + a) ^ 8 := by ring
error: (deterministic) timeout at `«Mathlib.Tactic.Ring.Common.evalMulProd»`, maximum number of heartbeats (200) has been reached

Note: Use `set_option maxHeartbeats <num>` to set the limit.

Hint: Additional diagnostic information may be available using the `set_option diagnostics true` command.
```

@fig:auto-timing içindeki resim, büyüklüğü $n$ olarak artan dört hedef ailesinde dört taktiğin süresini gösterir; ölçüm bu kitabın sunucusunda yapıldı. `ring`, $(a + b + c)^n = (c + b + a)^n$ eşitliğini ispatlar; normal biçimin $(n + 1)(n + 2)/2$ tek terimlisi vardır ve katsayıları da büyür. `linarith`, $x_0 < x_1 < \dots < x_n$ zincirinden $x_0 < x_n$ sonucunu ispatlar, `omega` aynı zincirden `ℤ` üzerinde $x_0 + n \le x_n$ sonucunu ispatlar, `grind` ise ilk hedefi yeniden ispatlar.

::: figure fig:auto-timing {fig=f4-auto-timing width=0.9}
Büyüklüğü $n$ olan hedeflerde dört taktiğin süresi; logaritmik ölçek, üç çalıştırmanın en küçüğü. `ring`, $(a + b + c)^n$ ifadesini açar ve süresi $n = 2$'den $n = 16$'ya yaklaşık 70 kat artar. Diğer üçü $n$ eşitsizlikten oluşan bir zinciri ispatlar ve süreleri saniyenin dörtte birinin altında kalır.
:::

`ring` taktiğinin süresi normal biçimin büyüklüğüyle artar ve $n = 16$'da 10 saniye ister. Tek adımı saniyeler süren bir ispat bir uyarıdır. Çoğu zaman daha küçük bir problem yardımcı olur: burada `congr 1`, hedefi $a + b + c = c + b + a$ eşitliğine indirir ve `ring` bunu hemen ispatlar. Bir adım yavaşsa hangi taktiğin yavaş olduğunu bulun ve ona daha küçük bir problem verin.

## Kırılgan ispatlar

Başka bir yerdeki küçük bir değişiklik bir ispatı bozuyorsa o ispat kırılgandır. Otomasyon iki tür kırılganlığa yol açar.

Birincisi, bir ispatın ortasındaki `simp` çağrısıdır. `simp` taktiğinin bıraktığı hedef simp kümesine bağlıdır ve simp kümesi Mathlib ile değişir. Eski hedef için yazılmış sonraki adım bu durumda başarısız olur. Mathlib'de bu tür çağrılar için bir linter vardır ve kuralı Kısım 7.1'dekidir: ispatın ortasında `simp?` çıktısından gelen `simp only [...]` kullanın ya da hedefi kapatması zorunlu olan `simpa` kullanın. Aynısı `aesop?` ve `grind?` için de geçerlidir; bunların betikleri değişen kural kümelerine bağlı değildir.

İkincisi, tesadüfen işleyen bir adımdır. Örneğin bağlamda çok sayıda hipotez varken çağrılan ve sizin bilmediğiniz bir sertifika bulan `linarith` böyledir. Bir hipotezin adı değiştirildiğinde ya da hipotez kaldırıldığında adım bozulur ve ileti nedenini söylemez. Önemli olguları `linarith [h1, h2]` ya da `linarith only [h1, h2]` ile adlandırın; böylece ispat neyi kullandığını söyler.

## Adımları ne zaman yazmalı

Otomasyon, kâğıt üzerindeki bir ispatın okuyucusunun da “hesaplayarak” dediği rutin adımlar için en iyisidir. Adımları kendiniz şu durumlarda yazın:

- adım ispatın fikriyse. Ana adımı `nlinarith [sq_nonneg (a - b), sq_nonneg (a + b)]` olan bir ispat, fikri ipuçlarının içine saklar;
- taktik yukarıdaki gibi yavaşsa;
- taktik başarısız oluyorsa ve başarısızlık eksik bir olguyu gösteriyorsa. Olguyu, Kısım 6.5'te olduğu gibi bir lemma olarak ispatlayın, sonra taktiği onunla çağırın;
- ispat Mathlib'in bir sonraki güncellemesinden sonra da çalışmalıysa.

Lean'deki iyi bir ispat, kâğıt üzerindeki iyi bir ispat gibi okunur: ana adımlar yazılır, rutin adımlar `simp`, `ring`, `linarith` ve benzerlerine bırakılır.

::: check chk:auto-limits
1. Bir taktik hedefiniz üzerinde başarısız oluyor. Üç farklı neden söyleyin ve hangisinin geçerli olduğunu nasıl bulacağınızı açıklayın.
2. Zaman sınırı neden saniyeyle değil heartbeat birimiyle sayılır?
3. `h : a = b` iken `a + 0 = b` önermesinin `by simp; exact h` ispatını, simp kümesine bağlı olmayacak biçimde yeniden yazın.
:::
