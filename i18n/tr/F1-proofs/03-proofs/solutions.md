---
title: Çözümler
source: content/F1-proofs/03-proofs/solutions.md
source_hash: "e1745b4e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pf-what
1. Hiçbir satır onu adıyla anmaz ama her satır onu kullanır: andığımız her yasa bütün gerçek sayılar için geçerlidir, bu yüzden $a$ ve $b$ için de geçerlidir. Tam sayılar için aynı ispat çalışır, çünkü aynı yasalar tam sayılar için de geçerlidir.
2. Hayır. Üç ikiliyi kontrol eder, oysa önerme sonsuz sayıda ikiliden söz eder. Bu kontroller bir tahmin verir, ispat vermez.
3. Hipotez “üçgenin bir dik açısı var” önermesidir. Hüküm “öbür iki açısının toplamı $90°$'dir” önermesidir.
:::

::: answer chk:pf-direct
1. $-11 = 2 \cdot (-6) + 1$, bu yüzden tanık $k = -6$'dır. $100 = 2 \cdot 50$, bu yüzden tanık $k = 50$'dir.
2. Tam sayı olan $k$ ve $l$ için $m = 2k$ ve $n = 2l + 1$ olsun. O zaman $m + n = 2(k + l) + 1$ olur ve $k + l$ bir tam sayıdır, bu yüzden $m + n$ tektir.
3. Son adım: @def:even bir $k$ tam sayısı istediği için $k + l + 1$ tanığı bir tam sayı olmalıdır. Tanık tam sayı olmasaydı adım hiçbir şey ispatlamazdı; örnek olmayan $\frac12$ bunu gösterir.
:::

::: answer chk:pf-contrapositive
1. Karşıt ters önerme “$n$ çiftse $n^2$ çifttir” önermesidir. İspat: $n = 2k$ ise $n^2 = 2(2k^2)$.
2. Karşıt ters önerme “$m$ çift veya $n$ çiftse $mn$ çifttir” önermesidir. Durumlara ayırarak ispat: $m = 2k$ ise $mn = 2(kn)$; $n = 2l$ ise $mn = 2(ml)$.
3. İkinci önerme birincinin karşıt tersi değil, karşıtıdır. Bu yüzden birincinin ispatı onu ispatlamaz. İkinci önerme doğrudur ama kendi ispatına ihtiyaç duyar: $n + 1 = 2k + 1$ ise $n = 2k$.
:::

::: answer chk:pf-contradiction
1. $r$'nin en küçük pozitif rasyonel sayı olduğunu varsayın. O zaman $\frac{r}{2}$ rasyonel ve pozitiftir ve $\frac{r}{2} < r$ olur. Bu, $r$'nin seçimiyle çelişir.
2. Son adımda “$p$ ve $q$ ikisi de çifttir” önermesi bir çelişkidir, ama bunun tek nedeni $p$ ile $q$'yu ikisi birden çift olmayacak biçimde seçmiş olmamızdır.
3. $p^2 = 4q^2$ eşitliğinden $p$'nin çift olduğunu, $p = 2k$ olduğunu ve sonra $4k^2 = 4q^2$, yani $q^2 = k^2$ olduğunu buluruz. Bu, $q$'nun çift olduğunu göstermez, bu yüzden çelişki yoktur. Nitekim $\sqrt4 = 2 = \frac21$ rasyoneldir.
:::

::: answer chk:pf-cases
1. $n = 2k$ ise $n^2 + n + 1 = 2(2k^2 + k) + 1$. $n = 2k + 1$ ise $n^2 + n + 1 = 4k^2 + 6k + 3 = 2(2k^2 + 3k + 1) + 1$. Her iki durumda da sonuç tek sayıdır.
2. İki durum vardır. $x \ge 0$ ise $|x| = x \ge x$. $x < 0$ ise $|x| = -x > 0 > x$. Her gerçek sayı iki durumdan birindedir.
3. Hayır. $4444447 = 4 \cdot 1111111 + 3$ sayısı $4j + 3$ biçimindedir ve 7 basamağıyla biter. İki olgunun her biri onun bir kare olmadığını gösterir.
:::

::: answer chk:pf-counterexamples
1. $a = 1$ ve $b = -1$: o zaman $a^2 = b^2 = 1$ ama $a \ne b$.
2. Hayır: 4 asal değildir, bu yüzden hipotezi sağlamaz. 2 sayısı bir karşı örnektir: hem asaldır hem çifttir.
3. Evet. Bu “vardır” içeren bir önermedir, bu yüzden tek bir tanık onu ispatlar: $n = 40$ için $1681 = 41 \cdot 41$.
:::

::: answer chk:pf-lean
1. Bağlam `m n k l : ℤ`, `hk : m = 2 * k + 1` ve `hl : n = 2 * l + 1` satırlarıdır. Hedef `⊢ Even (m + n)` satırıdır.
2. Son satır `exact ⟨k - l, by omega⟩` olur, çünkü $m - n = 2k - 2l = (k - l) + (k - l)$.
3. `Odd.mul` teoreminin çarpımın her çarpanı için bir tane olmak üzere iki hipotezi vardır. `n * n` için ikisi de `Odd n` hipotezidir.
:::

## Alıştırmalar

::: solution exr:pf-parity-facts
1. $m = 2k$ olsun. O zaman $mn = 2(kn)$ olur ve $kn$ bir tam sayıdır.
2. $m = 2k$ ve $n = 2l + 1$ olsun. O zaman $m + n = 2(k + l) + 1$ olur.
3. $n = 2k + 1$ olsun. O zaman $n + 1 = 2(k + 1)$ olur.
4. $m = 2k + 1$ ve $n = 2l + 1$ olsun. O zaman $m - n = 2(k - l)$ olur.
5. $n = 2k$ olsun. O zaman $-n = 2(-k)$ olur.
:::

::: solution exr:pf-odd-square
$n = 2k + 1$ olsun. O zaman $n^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$ olur ve bu tek sayıdır.

İkinci parça için $n^2 + 3n = n(n + 3)$. $n = 2k + 1$ ile $n + 3 = 2(k + 2)$ bulunur, bu yüzden $n(n + 3) = 2(2k + 1)(k + 2)$ çifttir.
:::

::: solution exr:sum-of-two-evens
Kâğıt üzerinde: $a$ ve $b$ tam sayıları için $m = 2a$ ve $n = 2b$ olsun. O zaman $m + n = 2(a + b)$ çifttir. Lean'de:

```lean
example : ∀ m n : ℤ, Even m → Even n → Even (m + n) := by
  intro m n hm hn
  rcases hm with ⟨r, hr⟩
  rcases hn with ⟨s, hs⟩
  exact ⟨r + s, by omega⟩
```

Burada `hr : m = r + r` ve `hs : n = s + s` olur ve `omega`, $m + n = (r + s) + (r + s)$ eşitliğini ispatlar.
:::

::: solution exr:pf-write-contrapositive
1. Karşıt ters önerme: $n$ çiftse $n^2$ çifttir. Bu daha kolaydır. İspat: $n = 2k$ ise $n^2 = 2(2k^2)$.
2. Karşıt ters önerme: $n$ çiftse $3n + 1$ tektir. Bu daha kolaydır. İspat: $n = 2k$ ise $3n + 1 = 2(3k) + 1$.
3. Karşıt ters önerme: $x \ge 0$ ise $x^2 + x \ge 0$. Bu daha kolaydır. İspat: $x^2 \ge 0$ ve $x \ge 0$, bu yüzden toplam en az 0'dır.
:::

::: solution exr:pf-find-counterexamples
1. $n = 3$: $2^3 + 1 = 9 = 3 \cdot 3$. ($n = 0, 1, 2$ için değerler 2, 3 ve 5'tir ve bunlar asaldır.)
2. $a = 4$ ve $b = 2$: 4, $b^2 = 4$'ü böler ama 4, 2'yi bölmez.
3. $x = \frac12$: o zaman $\frac1x = 2 > \frac12$.
4. $4$: 4'ü iki pozitif tam sayının toplamı olarak yazmanın tek yolları $1 + 3$ ve $2 + 2$'dir. 1 asal değildir ve $2 + 2$ aynı asalı iki kez kullanır.
:::

::: solution exr:pf-lean-change-line
1. Önermeyi `Even (m - n)` olarak, son satırı da `exact ⟨k - l, by omega⟩` olarak değiştirin.
2. Önermeyi `Even (m + n + 4)` olarak, son satırı da `exact ⟨k + l + 3, by omega⟩` olarak değiştirin, çünkü $m + n + 4 = 2k + 2l + 6 = 2(k + l + 3)$.
:::

::: solution exr:pf-sqrt-three
Önce lemma, karşıt tersle: $n$, 3'ün katı değilse $n^2$ de 3'ün katı değildir. Kalanlı bölme $n = 3k + 1$ veya $n = 3k + 2$ verir. Birinci durumda $n^2 = 3(3k^2 + 2k) + 1$. İkinci durumda $n^2 = 9k^2 + 12k + 4 = 3(3k^2 + 4k + 1) + 1$. $3i + 1$ sayısı 3'ün bir $3j$ katı değildir: yoksa $3(j - i) = 1$ ve $j - i = \frac13$ olurdu.

Şimdi $x = \frac{p}{q}$ ve $x^2 = 3$ olduğunu varsayın. 3 çarpanlarını sadeleştirin, böylece $p$ ve $q$ ikisi birden 3'ün katı olmasın. O zaman $p^2 = 3q^2$ olur, yani 3, $p^2$'yi böler ve lemmaya göre $p = 3k$. O zaman $9k^2 = 3q^2$, yani $q^2 = 3k^2$ olur ve lemmaya göre 3, $q$'yu böler. İkisi de 3'ün katıdır, bu bir çelişkidir.
:::

::: solution exr:pf-sqrt-six
$x = \frac{p}{q}$ olsun; $p$ ve $q$ ikisi birden çift olmasın ve $x^2 = 6$ olsun. O zaman $p^2 = 6q^2 = 2(3q^2)$ çifttir, bu yüzden @prop:square-even-iff gereğince $p$ çifttir. $p = 2k$ yazın. O zaman $4k^2 = 6q^2$, yani $2k^2 = 3q^2$. Demek ki $3q^2$ çifttir. $q$ tek olsaydı $q^2$ tek olurdu ve @prop:pf-odd-product gereğince $3q^2$ de tek olurdu. Bu yüzden $q$ çifttir. $p$ ve $q$ ikisi de çifttir, bu bir çelişkidir.
:::

::: solution exr:pf-two-and-three
$a$ ve $b$ pozitif tam sayılar olsun. O zaman $2^a = 2 \cdot 2^{a-1}$ çifttir. $3^b$ sayısı $b$ tane 3 çarpanının çarpımıdır ve her çarpan tek sayıdır. @prop:pf-odd-product tekrar tekrar kullanılırsa $3^b$ tek sayıdır. @prop:even-or-odd gereğince hiçbir tam sayı hem çift hem tek değildir, bu yüzden $2^a \ne 3^b$.

“Pozitif” koşulu önemlidir: $a = b = 0$ için iki taraf da 1'dir.
:::

::: solution exr:pf-squares-mod-three
3'e kalanlı bölmeyle üç durum vardır. $n = 3k$ ise $n^2 = 3(3k^2)$. $n = 3k + 1$ ise $n^2 = 3(3k^2 + 2k) + 1$. $n = 3k + 2$ ise $n^2 = 3(3k^2 + 4k + 1) + 1$.

Şimdi $3j + 2 = n^2$ olduğunu varsayın. O zaman bir $i$ tam sayısı için $3j + 2 = 3i$ veya $3j + 2 = 3i + 1$ olur. Yani $3(i - j) = 2$ veya $3(i - j) = 1$. İkisi de olamaz, çünkü $i - j$, $\frac23$ ya da $\frac13$ olurdu.
:::

::: solution exr:pf-fourth-powers
@ex:pf-last-digit örneğindeki gibi, $m^2$'nin son basamağı yalnızca $m$'nin son basamağına bağlıdır. Bu örneğe göre $n^2$'nin son basamağı 0, 1, 4, 5, 6 veya 9'dur. Şimdi $n^4 = (n^2)^2$, bu yüzden son basamağı $0^2$, $1^2$, $4^2$, $5^2$, $6^2$ veya $9^2$'nin son basamağıdır. Bunlar 0, 1, 16, 25, 36 ve 81'dir; son basamaklar 0, 1, 6, 5, 6 ve 1'dir. Yani $n^4$ sayısı 0, 1, 5 veya 6 ile biter.
:::

::: solution exr:pf-find-the-error
1. İspat her iki sayı için tek bir $k$ harfi kullanır, bu yüzden yalnızca $m = n$ durumunu ele alır (@pit:pf-same-letter). İddia yanlıştır: $3 \cdot 5 = 15$ bir kare değildir.
2. İspat karşıtı ispatlar: “$n$, 4'ün katıysa $n^2$ de 4'ün katıdır”. İddia yanlıştır: $n = 2$ için $n^2 = 4$ olur.
3. İspat yalnızca dört örneği kontrol eder. İddia doğrudur. Durumlara ayırarak ispat: $n \le 0$ ise $n^2 \ge 0 \ge n$. $n \ge 1$ ise $n^2 = n \cdot n \ge n \cdot 1 = n$.
:::

::: solution exr:pf-lean-parity
```lean
example (n : ℤ) (h : Odd n) : Odd (n + 2) := by
  rcases h with ⟨k, hk⟩
  exact ⟨k + 1, by omega⟩

example (n : ℤ) (h : Even n) : Even (n * n) := by
  rcases h with ⟨k, hk⟩
  exact ⟨k * n, by rw [hk]; ring⟩

example (n : ℤ) : Odd (2 * n + 7) := by
  exact ⟨n + 3, by ring⟩
```

İkinci ispatta `hk : n = k + k` olur ve hedef $n \cdot n = kn + kn$ eşitliğidir. `rw [hk]` satırından sonra iki taraf da $k$ cinsinden polinomdur ve `ring` bunların eşit olduğunu kontrol eder.
:::

::: hint exr:pf-sqrt2-plus-sqrt3
$r = \sqrt2 + \sqrt3$ sayısının rasyonel olduğunu varsayın. Karesini alın: $r^2 = 5 + 2\sqrt6$. $\sqrt6$'yı yalnız bırakın ve rasyonel olduğunu gösterin. Sonra @exr:pf-sqrt-six alıştırmasını kullanın.
:::

::: hint exr:pf-four-consecutive
$n = 1, 2, 3$ için $25$, $121$ ve $361$ bulursunuz; bunlar 5, 11 ve 19'un karesidir. Dıştaki çarpanları ve içteki çarpanları çarpın: $n(n + 3) = n^2 + 3n$ ve $(n + 1)(n + 2) = n^2 + 3n + 2$. $t = n^2 + 3n + 1$ alın. O zaman çarpım $(t - 1)(t + 1) = t^2 - 1$ olur.
:::

::: hint exr:pf-sum-of-two-squares
@ex:pf-squares-mod-four gereğince her kare $4j$ veya $4j + 1$ biçimindedir. Böyle iki sayıyı bütün durumlarda toplayın. Toplam $4j$, $4j + 1$ veya $4j + 2$ biçimindedir. Sonra, @prop:even-or-odd önermesindeki gibi, bu biçimlerden birindeki bir tam sayının aynı zamanda $4i + 3$ biçiminde olamayacağını gösterin.
:::

::: hint exr:pf-primes-six
$p$'yi 6'ya bölün: $p = 6k + r$, burada $r$, 0 ile 5 arasındadır. $r = 0, 2, 4$ için $p$'nin çift, $r = 3$ için $p$'nin 3'ün katı olduğunu gösterin. Karşıtı yanlıştır: $6 \cdot 4 + 1$ sayısını deneyin.
:::

::: hint exr:pf-irrational-power
İki durum kullanın. $\sqrt2^{\sqrt2}$ rasyonelse $a = b = \sqrt2$ alın. İrrasyonelse $a = \sqrt2^{\sqrt2}$ ve $b = \sqrt2$ alın ve $a^b$ değerini $(x^y)^z = x^{yz}$ kuralıyla hesaplayın. Bu ispat Dov Jarden'e (1953) aittir [@jarden1953]. Çok daha zor bir teorem $\sqrt2^{\sqrt2}$ sayısının irrasyonel olduğunu gösterir ama yukarıdaki ispatın bunu bilmeye ihtiyacı yoktur.
:::
