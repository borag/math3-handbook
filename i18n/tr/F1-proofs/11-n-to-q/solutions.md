---
title: Çözümler
source: content/F1-proofs/11-n-to-q/solutions.md
source_hash: "5c59c778"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:nq-peano
1. Hayır. Başlangıç olan 1, adımın bir değeridir, çünkü $1 = 0 + 1$ olur. Bu yüzden 2. aksiyom sağlanmaz. Tümevarım aksiyomu da sağlanmaz: $\{1, 2, 3, \dots\}$ kümesi 1'i içerir ve adım altında kapalıdır ama $\mathbb{N}$'nin tamamı değildir. Adım birebir olduğu için 1. aksiyom sağlanır.
2. $n$'den $s(n)$'ye geçen adımda. $(s(n), y)$'ye eşit olan bir $(s(m), g(w))$ ikilisi için $s(m) = s(n)$ olur ve birebirlikten $m = n$ çıkar. O zaman $n$'deki değer tektir, dolayısıyla $w = x$ ve $g(w) = g(x)$ olur.
3. $f(n) = 5 + 3n$: $f(0) = 5$ ve $f(n + 1) = f(n) + 3$.
:::

::: answer chk:nq-arith
1. $2 \cdot 2 = 2 \cdot s(1) = 2 \cdot 1 + 2 = (2 \cdot 0 + 2) + 2 = (0 + 2) + 2$. Sonra $0 + 2 = s(0 + 1) = s(s(0 + 0)) = s(s(0)) = 2$. Son olarak $2 + 2 = s(2 + 1) = s(s(2 + 0)) = s(s(2)) = s(3) = 4$.
2. Tümevarım adımının son basamağında, $s(k + m) = s(k) + m$ eşitliğinde.
3. $m + n = m + n$ eşitliği, $k = n$ ile $m \leq m + n$ olduğunu gösterir. Ayrıca @lem:nq-add-left lemmasının 1. maddesi gereğince $n = 0 + n$ olur, dolayısıyla $0 \leq n$.
:::

::: answer chk:nq-int
1. $[(1 \cdot 5 + 4 \cdot 2, \; 1 \cdot 2 + 4 \cdot 5)] = [(13, 22)]$, bu da $-9$'dur. Kontrol: $[(1, 4)] = -3$, $[(5, 2)] = 3$ ve $(-3) \cdot 3 = -9$.
2. $x = [(a, b)]$ olsun. O zaman $-x = [(b, a)]$ ve $-(-x) = [(a, b)] = x$ olur.
3. $a \leq c$ testi iyi tanımlı değildir. $(0, 0)$ ve $(1, 1)$ ikililerinin ikisi de 0'ın sınıfındadır. 0'ı kendisiyle karşılaştırın. $(1, 1)$ ve $(0, 0)$ ikilileriyle test $1 \leq 0$ olur ve yanlıştır. $(0, 0)$ ve $(0, 0)$ ikilileriyle $0 \leq 0$ olur ve doğrudur. Yani cevap ikililere bağlıdır. $a + d \leq b + c$ testi farkları karşılaştırır ve farklar ikililere bağlı değildir.
:::

::: answer chk:nq-rat
1. $2 \cdot 2 = 4$ ve $(-4) \cdot (-1) = 4$ olduğundan $(2, -4) \sim (-1, 2)$ olur. En sade biçim $(-1, 2)$'dir, yani $-\frac12$ sayısı.
2. $\frac12 + \frac13 = \frac{1 \cdot 3 + 2 \cdot 1}{2 \cdot 3} = \frac56$. $\frac23 \cdot \frac94 = \frac{18}{12} = \frac32$.
3. Döngüyü 2 kalanından başlatın: basamaklar $2, 8, 5, 7, 1, 4$ olur, sonra 2 kalanı geri gelir. Yani $\frac27 = 0.\overline{285714}$.
:::

::: answer chk:nq-gap
1. $N(\frac32) = \frac{9/4 + 2}{3} = \frac{17}{12}$ ve $\left(\frac{17}{12}\right)^2 = \frac{289}{144} > \frac{288}{144} = 2$.
2. 3\. madde. İspatı, karesi 2 olan bir üst sınırın bulunmadığını kullanır. Yeni küme için 2 üst sınırının karesi 4'tür, yani tanımdaki sınırdır; bu yüzden ispatın iki durumundan hiçbiri uygulanmaz. $N$'nin yerini alan $\frac{b^2 + 4}{2b}$ dönüşümü 2'yi 2'ye gönderir ve daha küçük bir sınır vermez.
3. 1 sayısı bir üst sınırdır. $b < 1$ olsun. O zaman $\frac{b + 1}{2}$ kümededir ve $b$'den büyüktür, dolayısıyla $b$ bir üst sınır değildir. Yani 1, en küçük üst sınırdır. Her $q < 1$ için $\frac{q + 1}{2}$ daha büyük bir elemandır, bu yüzden kümenin en büyük elemanı yoktur.
:::

::: answer chk:nq-reals
1. Tamlık. Karesi 2'den küçük rasyonel sayıların $A$ kümesi üstten sınırlıdır ve $\mathbb{Q}$ içinde en küçük üst sınırı yoktur (@prop:rationals-gap).
2. $\{q \in \mathbb{Q} : q < \frac12\}$ kesimi.
3. $n$ tane dokuz içeren ondalık gösterim $1 - 10^{-n}$'dir. Dolayısıyla $0.999\ldots$ her $n$ için en az $1 - 10^{-n}$ ve en çok 1'dir. Her $n$ için $d \leq 10^{-n}$ olan $d \geq 0$ gerçek sayısı 0'dır, yani $1 - 0.999\ldots = 0$.
:::

::: answer chk:nq-lean
1. 1\. aksiyom, yani ardıl dönüşümünün birebir olduğunu söyleyen aksiyom: `succ n = succ m` eşitliğinden `n = m` sonucunu verir.
2. Hedef `add (succ m) (succ k) = succ (add m (succ k))` biçimindedir. `add_succ` ile yeniden yazma sol tarafı `succ (add (succ m) k)` yapar, sonra `ih` hipotezi uygulanır.
3. `2` yazdırır. $10/(-4)$ bölümü en sade biçimde $-5/2$'dir. Payda `ℕ` tipinde olduğu için işaret paya girer.
:::

## Çözümler

::: solution exr:nq-peano-or-not
1. Evet. $x \mapsto 2x$ adımı birebirdir ve $2x = 1$ denkleminin 2'nin kuvvetleri arasında çözümü yoktur. 1'i içeren ve ikiyle çarpmaya göre kapalı olan bir küme, $\mathbb{N}$ içinde $n$ üzerinden tümevarımla, her $n$ için $2^n$'yi içerir.
2. Hayır. 2. aksiyom sağlanmaz, çünkü $0 = s(-1)$. Tümevarım aksiyomu da sağlanmaz: $\mathbb{N}$, 0'ı içerir ve $s$ altında kapalıdır ama $\mathbb{N} \neq \mathbb{Z}$. Adım birebirdir.
3. Hayır. Adım birebirdir ve 0 bir değer değildir, çünkü $n + 2 \geq 2$. Tümevarım aksiyomu sağlanmaz: çift sayılar 0'ı içerir ve $s$ altında kapalıdır.
4. Hayır. 2. aksiyom sağlanmaz, çünkü $s(0) = 0$. Diğer iki aksiyom sağlanır.
5. Hayır. 2. aksiyom sağlanmaz, çünkü $s(0) = 1$, tümevarım aksiyomu da sağlanmaz, çünkü $\{1, 2, 3, \dots\}$ 1'i içerir ve $s$ altında kapalıdır. Adım birebirdir.
:::

::: solution exr:nq-compute-recursion
1. $2 + 3 = s(2 + 2) = s(s(2 + 1)) = s(s(s(2 + 0))) = s(s(s(2))) = s(s(3)) = s(4) = 5$. Ayrıca $3 \cdot 2 = 3 \cdot 1 + 3 = (3 \cdot 0 + 3) + 3 = (0 + 3) + 3 = 3 + 3$ ve $3 + 3 = s(s(s(3))) = 6$ aynı biçimde bulunur.
2. $f(0) = 3$, $f(1) = 9$, $f(2) = 81$, $f(3) = 6561$. Genel olarak $f(n) = 3^{2^n}$: bu $n = 0$ için doğrudur ve $f(n + 1) = \left(3^{2^n}\right)^2 = 3^{2^{n + 1}}$.
3. Değerler dönüşümlü olarak $0, 1, 0, 1, \dots$ olur. $k$ üzerinden tümevarımla $f(2k) = 0$ ve $f(2k + 1) = 1$. Yani ancak ve ancak $n$ tek sayıysa $f(n) = 1$ olur.
:::

::: solution exr:nq-add-assoc
$k$ ve $m$'yi sabitleyin ve $n$ üzerinden tümevarım kullanın. $n = 0$ için: $(k + m) + 0 = k + m = k + (m + 0)$. $(k + m) + j = k + (m + j)$ olduğunu varsayalım. O zaman
$$ (k + m) + s(j) = s((k + m) + j) = s(k + (m + j)) = k + s(m + j) = k + (m + s(j)) , $$
olur; bunlar sırasıyla @eq:nq-add, tümevarım hipotezi ve iki kez @eq:nq-add kullanılarak elde edilir. $n + 1 = s(n)$ kuralı, @sec:nat-arithmetic içindeki gibi @eq:nq-add eşitliğinin $n = 0$ durumudur. Ayrıca @lem:nq-add-left gereğince $1 + n = s(0) + n = s(0 + n) = s(n)$.
:::

::: solution exr:nq-pairs-compute
1. $[(3, 7)] + [(5, 1)] = [(8, 8)] = 0$. $[(3, 7)] \cdot [(5, 1)] = [(15 + 7, \; 3 + 35)] = [(22, 38)] = -16$. Kontrol: $(-4) \cdot 4 = -16$.
2. $-[(4, 9)] = [(9, 4)] = 5$. Ayrıca $x = [(1, 8)] + [(2, 6)] = [(3, 14)] = -11$. Kontrol: $-11 + 4 = -7$.
3. $\frac23 + \frac{-1}{6} = \frac{2 \cdot 6 + 3 \cdot (-1)}{18} = \frac{9}{18} = \frac12$. $\frac{3}{-4} \cdot \frac89 = \frac{24}{-36} = -\frac23$.
4. Tersi $\frac{6}{-4}$'tür ve $(6, -4) \sim (-3, 2)$. Yani tersi $-\frac32$'dir.
:::

::: solution exr:nq-decimals-compute
1. $\frac{1}{13} = 0.\overline{076923}$, $\frac37 = 0.\overline{428571}$ ve $\frac{1}{12} = 0.08\overline{3}$.
2. $0.\overline{36} = \frac{36}{99} = \frac{4}{11}$. $x = 0.1\overline{6}$ için: $10x = 1.\overline{6} = 1 + \frac23 = \frac53$, yani $x = \frac16$.
3. $q = 7, 17, 19, 23, 29, 47$. Hepsi asaldır. $q$, 2 ve 5'ten farklı bir asal olduğunda her blok uzunluğu $q - 1$'i böler ve bu asallar, bloğun olabilecek en uzun olduğu asallardır.
:::

::: solution exr:nq-lean-add-assoc
```lean
theorem add_assoc' (a b c : MyNat) : add (add a b) c = add a (add b c) := by
  induction c with
  | zero => rfl
  | succ k ih => rw [add_succ, add_succ, add_succ, ih]
```

`zero` durumunda her iki taraf da `add a b` ifadesine indirgenir ve `rfl` bunu kontrol eder. `succ k` durumunda üç yeniden yazma, @exr:nq-add-assoc ispatında @eq:nq-add eşitliğinin üç kez kullanılması gibi, her `succ`'ı dışarı taşır. Sonra `ih` hedefi kapatır.
:::

::: solution exr:nq-mul-comm
Birinci madde. Önce tümevarımla $0 \cdot n = 0$: $0 \cdot 0 = 0$ ve $0 \cdot s(k) = 0 \cdot k + 0 = 0 + 0 = 0$. Sonra $n$ üzerinden tümevarımla $s(m) \cdot n = mn + n$. $n = 0$ için iki taraf da 0'dır. $s(m) \cdot k = mk + k$ olduğunu varsayalım. O zaman
$$ s(m) \cdot s(k) = s(m) \cdot k + s(m) = (mk + k) + s(m) = s(mk + k + m) , $$
ve $m \cdot s(k) + s(k) = (mk + m) + s(k) = s(mk + m + k)$. Toplama değişmeli ve birleşmeli olduğu için ikisi eşittir. Son olarak $1 \cdot n = s(0) \cdot n = 0 \cdot n + n = n$.

Üçüncü madde. $n$ üzerinden tümevarım. $n = 0$ için: 1. madde gereğince $m \cdot 0 = 0 = 0 \cdot m$. $mk = km$ olduğunu varsayalım. O zaman 1. madde gereğince $m \cdot s(k) = mk + m = km + m = s(k) \cdot m$.

Dördüncü madde. $n$ üzerinden tümevarım. $n = 0$ için iki taraf da 0'dır. $(km)j = k(mj)$ olduğunu varsayalım. O zaman 2. madde gereğince $(km) \cdot s(j) = (km)j + km = k(mj) + km = k(mj + m) = k(m \cdot s(j))$.
:::

::: solution exr:nq-int-order
$\mathbb{N}$ içinde $x + t \leq y + t$ eşitsizliği $x \leq y$ verir: $y + t = (x + t) + k$ ise sadeleştirme $y = x + k$ verir.

1. $a + b' = a' + b$ ve $c + d' = c' + d$ olsun ve $a + d \leq b + c$ olduğunu varsayalım. İki tarafa $b' + c'$ ekleyin:
$$ (a + b') + (d + c') \leq (b + c) + (b' + c') . $$
Sol taraf $(a' + b) + (c + d') = (a' + d') + (b + c)$ olur. $b + c$'yi sadeleştirerek $a' + d' \leq b' + c'$ elde edin. Karşıtı da, rolleri değiştirerek aynı biçimde ispatlanır.
2. Yansıyan: $a + b \leq b + a$. Ters simetrik: $a + d \leq b + c$ ve $c + b \leq d + a$ eşitsizlikleri $a + d = b + c$ verir; bu da $(a, b) \sim (c, d)$ demektir. Geçişken: $a + d \leq b + c$ ve $c + f \leq d + e$ eşitsizliklerini toplayın ve $c + d$'yi sadeleştirin; $a + f \leq b + e$ bulunur. Tam: $a + d$ ve $b + c$, $\mathbb{N}$ içinde karşılaştırılabilir.
3. $x = [(a, b)]$, $y = [(c, d)]$ ve $w = [(e, f)]$ olsun. İddia $(a + e) + (d + f) \leq (b + f) + (c + e)$ eşitsizliğidir; bu, $a + d \leq b + c$ eşitsizliğine $e + f$ eklenmiş hâlidir.
:::

::: solution exr:nq-minus-times-minus
1. $x \cdot 0 = x(0 + 0) = x \cdot 0 + x \cdot 0$. İki tarafa $-(x \cdot 0)$ ekleyerek $0 = x \cdot 0$ bulun. Sonra $(-x)y + xy = (-x + x)y = 0 \cdot y = 0$. $u + v = 0$ olan bir $v$ sayısı $-u$'dur, çünkü $v = v + (u + (-u)) = (v + u) + (-u) = -u$. Yani $(-x)y = -(xy)$. Sonra, kuralı iki kez ve @chk:nq-int sonucunu kullanarak $(-x)(-y) = -(x(-y)) = -(-(xy)) = xy$.
2. 1\. maddenin ispatı yalnızca 1. ve 2. kuralları kullanır, bu yüzden $\odot$ için de geçerlidir. Her tam sayı, $m \in \mathbb{N}$ için $m$ veya $-m$ biçimindedir (@prop:int-from-pairs). $m, n \in \mathbb{N}$ için:
$$ (-m) \odot n = -(m \odot n) = -(mn) = (-m)n, \qquad (-m) \odot (-n) = m \odot n = mn = (-m)(-n) , $$
ve $m \odot (-n) = m(-n)$ aynı biçimde bulunur.
3. Olağan kurallara uyan ve $\mathbb{N}$'nin çarpımını genişleten, $\mathbb{Z}$ üzerindeki her çarpma $(-1)(-1) = 1$ vermek zorundadır. Kural dağılma özelliğinin zorunlu kıldığı bir sonuçtur, bir anlaşma değildir.
:::

::: solution exr:nq-rat-order
1. $(a, b) \sim (a', b')$ ve $(c, d) \sim (c', d')$ olsun ve dört paydanın hepsi pozitif olsun. $ad \leq bc$ olduğunu varsayalım. $b'd' > 0$ ile çarpın ve $ab' = a'b$ ile $cd' = c'd$ eşitliklerini kullanın:
$$ a'd' \cdot bd = (ab') \, d d' \leq (cd') \, b b' = b'c' \cdot bd . $$
$bd > 0$ olduğundan bu, $a'd' \leq b'c'$ verir. Karşıtı da aynı biçimde ispatlanır.
2. $b, d, f > 0$ için $x = \frac{a}{b}$, $y = \frac{c}{d}$, $w = \frac{e}{f}$ olsun ve $ad \leq bc$ olsun. O zaman $x + w = \frac{af + be}{bf}$ ve $y + w = \frac{cf + de}{df}$ olur ve
$$ (af + be) \, df = ad f^2 + bdef \leq bc f^2 + bdef = bf \, (cf + de) . $$
Sonra, $0 \leq \frac{a}{b}$ eşitsizliği $0 \cdot b \leq 1 \cdot a$ demektir, yani $a \geq 0$. $a, c \geq 0$ ise $xy = \frac{ac}{bd}$ olur ve $ac \geq 0$, $bd > 0$'dır.
3. $b > 0$ ise 2. madde gereğince ancak ve ancak $a > 0$ ise $\frac{a}{b} > 0$ olur. $b < 0$ ise $\frac{a}{b} = \frac{-a}{-b}$ yazın; bu sayı ancak ve ancak $-a > 0$, yani $a < 0$ ise pozitiftir.
:::

::: solution exr:nq-dense
1. $x < y$ eşitsizliğinden, önce $x$ sonra $y$ ekleyerek $2x < x + y < 2y$ elde ederiz. $\frac12 > 0$ ile çarpın.
2. $m_1$, $x$ ile $y$'nin ortalaması olsun ve $m_{k + 1}$, $x$ ile $m_k$'nin ortalaması olsun. O zaman $x < \dots < m_3 < m_2 < m_1 < y$ olur, yani $m_k$ sayılarının hepsi farklıdır ve $x$ ile $y$ arasındadır.
3. $x > 0$ olsun. $0 < x$ için uygulanan 1. madde $0 < \frac{x}{2} < x$ verir. Yani $\frac{x}{2}$ daha küçük bir pozitif rasyonel sayıdır.
4. $a, b \geq 1$ için $x = \frac{a}{b}$ yazın. $n = b$ alın. O zaman $b < a(b + 1)$ olduğundan $\frac{1}{b + 1} < \frac{a}{b}$ olur.
:::

::: solution exr:nq-lean-succ-mul
```lean
theorem succ_mul (m n : MyNat) : mul (succ m) n = add (mul m n) n := by
  induction n with
  | zero => rfl
  | succ k ih =>
    show add (mul (succ m) k) (succ m) = add (add (mul m k) m) (succ k)
    rw [ih, add_succ, add_succ, add_assoc, add_assoc, add_comm k m]
```

`ih` ve `add_succ`'ın iki kez kullanılmasından sonra hedef `succ (add (add (mul m k) k) m) = succ (add (add (mul m k) m) k)` olur. `add_assoc`'un iki kez kullanılması iki tarafı yeniden gruplar ve `add_comm k m` onları eşit yapar. Bu, @prop:nq-mul-rules önermesinin 1. maddesindeki ikinci kuraldır.
:::

## İpuçları

::: hint exr:nq-decimals-rational
1. Noktayı $l$ basamak kaydırmak $10^l x = B + x$ verir.
2. $y = 10^k x - A$ olsun; burada $A$, $a_1 \cdots a_k$ basamaklarından oluşan sayıdır. O zaman $y$ ilk basamaktan itibaren tekrar eder, dolayısıyla $x = \frac{A + y}{10^k}$.
3. Bir yön 2. maddedir, öbür yön ise @prop:nq-decimal-repeats önermesidir. Formül $0.\overline{9} = \frac{9}{9} = 1$ verir ve bu @chk:nq-reals ile uyuşur.
:::

::: hint exr:nq-gap-three
1. @thm:no-rational-square-two ispatını izleyin. 3, $a^2$'yi bölerse 3, $a$'yı da böler: 0, 1 ve 2 kalanlarını kontrol edin.
2. $M(b) = \frac{b^2 + 3}{2b}$, burada $M(b)^2 - 3 = \left(\frac{b^2 - 3}{2b}\right)^2$ ve $b - M(b) = \frac{b^2 - 3}{2b}$.
3. İspatın 2. maddesinde $p = \frac{3}{M(q)} = \frac{6q}{q^2 + 3}$ kullanın ve 2 yerine 3 sınırını kullanın.
4. $2 \mapsto \frac74 \mapsto \frac{97}{56} \mapsto \frac{18817}{10864}$; bu sayının $\sqrt3$'e uzaklığı $3 \cdot 10^{-9}$'dan küçüktür.
:::

::: hint exr:nq-recursion-parameter
1. $F \colon \mathbb{N} \to Y$ teoremdeki fonksiyon olsun. $F(n)$'nin ilk bileşeninin $n$ olduğunu tümevarımla ispatlayın ve $f(n)$ onun ikinci bileşeni olsun. Teklik için, ikinci bir $f'$ çözümü, $F$ ile aynı özyinelemeyi sağlayan $n \mapsto (n, f'(n))$ fonksiyonunu verir.
2. $a = 1$ ve $h(n, x) = s(n) \cdot x$.
3. $Y = \mathbb{N} \times \mathbb{N}$, başlangıç $(0, 1)$ ve adım $g(u, v) = (v, u + v)$.
:::

::: hint exr:nq-lean-add-cancel
İşte bir ispat:

```lean
theorem add_right_cancel' (m n k : MyNat) (h : add m k = add n k) : m = n := by
  induction k with
  | zero => exact h
  | succ j ih =>
    apply ih
    exact MyNat.succ.inj h
```

Adımda `h`, `succ (add m j) = succ (add n j)` der ve `MyNat.succ.inj` `succ`'ı kaldırır. Lemma, ardılın birebir olmasıdır; yani @def:peano-system içindeki 1. aksiyomdur.
:::

::: hint exr:nq-peano-unique
1. Teoremi $X = P'$, $a = z'$ ve $g = s'$ ile kullanın.
2. Birebir: $n$ üzerinden tümevarımla, her $m$ için $\varphi(m) = \varphi(n)$ eşitliğinin $m = n$ verdiğini ispatlayın. $m$ için @lem:nq-zero-or-successor lemmasını ve ikinci sistemin 1. ve 2. aksiyomlarını kullanın. Örten: $\varphi$'nin görüntüsü $z'$'yü içerir ve $s'$ altında kapalıdır.
3. $n$ üzerinden tümevarım: $\varphi(m + s(n)) = s'(\varphi(m + n)) = s'(\varphi(m) + \varphi(n)) = \varphi(m) + s'(\varphi(n)) = \varphi(m) + \varphi(s(n))$. Çarpımlar için ispat, toplamlar kullanılarak aynı biçimde yürür.
:::

::: hint exr:nq-ordered-field-contains-q
1. $1 < 0$ ise $-1$ ekleyerek $0 < -1$ bulun; böylece $0 \leq (-1)(-1) = 1$ olur ve bu $1 < 0$ ile çelişir.
2. Önce $\iota(m + n) = \iota(m) + \iota(n)$, sonra $\iota(mn) = \iota(m)\iota(n)$ ve $\iota(n) \geq 0$ olduğunu tümevarımla ispatlayın. $m < n$ ise $n = m + s(k)$ olur ve $\iota(n) = \iota(m) + \iota(k) + 1 > \iota(m)$.
3. $a + d = b + c$ ise $\iota(a) + \iota(d) = \iota(b) + \iota(c)$ olur, dolayısıyla $\iota(a) - \iota(b) = \iota(c) - \iota(d)$. $b, d \neq 0$ olmak üzere $ad = bc$ ise $\mathbb{Z}$ üzerindeki birebirlikten $\iota(b), \iota(d) \neq 0$ olur ve $\iota(a)\iota(b)^{-1} = \iota(c)\iota(d)^{-1}$.
:::
