---
title: Çözümler
source: content/F1-proofs/10-cardinality/solutions.md
source_hash: "4c33ca1f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:card-same-size
1. $n \mapsto n - 1$. Tersi $n \mapsto n + 1$'dir.
2. $f(x) = 4x + 3$ ve tersi $f^{-1}(y) = \frac{y - 3}{4}$'tür. İkisi de artan doğrusal fonksiyonlardır ve $f(0) = 3$, $f(1) = 7$.
3. $k(3) = \frac{3}{1 + 3} = \frac34$ ve $h(-\frac12) = \frac{-1/2}{1 - 1/2} = -1$. Kontrol: $k(-1) = \frac{-1}{1 + 1} = -\frac12$.
:::

::: answer chk:card-finite
1. 2\. durum. Orada $k \leq n + 1$ olan bir $k$ için $f(k) = n + 1$ olur. $k \neq n + 2$ ve $f$ birebir olduğu için $f(n + 2) \neq f(k) = n + 1$.
2. Güvercinler 13 kişi, yuvalar 12 aydır. 13 elemanlı bir kümeden 12 elemanlı bir kümeye giden bir fonksiyon birebir değildir, bu yüzden iki kişi aynı ayı paylaşır.
3. $\mathbb{N}$'den bu kümeye giden $n \mapsto n^2$ fonksiyonu birebirdir, çünkü $n, m \geq 0$ için $n^2 = m^2$ ise $n = m$ olur. @prop:card-nat-infinite gereğince küme sonsuzdur.
:::

::: answer chk:card-countable
1. $\pi(2, 5) = T(7) + 5 = 28 + 5 = 33$. 20. yer için: $T(5) = 15 \leq 20 < 21 = T(6)$, yani $d = 5$, $n = 20 - 15 = 5$ ve $m = 0$. İkili $(0, 5)$'tir.
2. $\frac57 \leftarrow \frac52 \leftarrow \frac32 \leftarrow \frac12 \leftarrow \frac11$. 1'den küçük bir kesir sol çocuktur, bu yüzden ebeveyni $\frac{a}{b - a}$'dır. 1'den büyük bir kesir sağ çocuktur ve ebeveyni $\frac{a - b}{b}$'dir.
3. $n \mapsto 2n + 1$ fonksiyonu $\mathbb{N}$'den pozitif tek sayılara giden bir birebir örten fonksiyondur. Başka bir gerekçe: bu küme $\mathbb{N}$'nin bir alt kümesidir (@cor:card-subset-countable).
:::

::: answer chk:card-unions
1. $\pi(3, 2) = T(5) + 2 = 17$ numaralı oda.
2. $c(a_1, a_2, a_3) = 2^{a_1 + 1} 3^{a_2 + 1} 5^{a_3 + 1}$, yani $a_1 + 1 = 2$, $a_2 + 1 = 4$ ve $a_3 + 1 = 1$. Liste $(1, 3, 0)$'dır.
3. Bu küme $\mathbb{Q} \times \mathbb{Q}$'dur, yani iki sayılabilir kümenin çarpımıdır (@prop:card-product-countable).
:::

::: answer chk:card-diagonal
1. Köşegen $f(0)_0 = 1$, $f(1)_1 = 0$, $f(2)_2 = 1$'dir. Her birini ters çevirin: $d$ dizisi $(0, 1, 0)$ ile başlar.
2. $(1, 0, 0, 1, 0, 0, 1)$. 0, 3 ve 6. yerler 3'ün katlarıdır.
3. Evet. Belirli bir yerden sonra 0 olan bir dizi, son 1'e kadar olan terimlerinin sonlu bir 0 ve 1 listesiyle verilir. Doğal sayıların sonlu listeleri sayılabilir bir küme oluşturur (@prop:card-finite-sequences), dolayısıyla bu diziler de öyledir.
:::

::: answer chk:card-cantor
1. $1 \notin f(1) = \varnothing$, yani $1 \in D$. Ayrıca $2 \in f(2)$, yani $2 \notin D$. Dolayısıyla $D = \{1\}$ olur ve bu ne $f(1)$ ne de $f(2)$'dir.
2. Her $n$, $f(n) = \{0, \dots, n\}$ içinde yer alır, bu yüzden $D = \varnothing$ olur. Her $f(n)$ değeri 0'ı içerir, yani $\varnothing$ hiçbir değer değildir.
3. $\mathbb{N}$'den $\mathbb{Q}$'ya giden $n \mapsto n$ içerme fonksiyonu birebirdir.
:::

::: answer chk:card-sb
1. 6 çift olduğu için $h(6) = 7$, 7 tek olduğu için $h(7) = 6$.
2. $g(B)$ çift sayılar kümesidir, bu yüzden $C_0$ tek sayılar kümesidir. O zaman $C_1 = g(f(C_0)) = \{4m \mid m \text{ tek}\}$ ve $C_2 = \{16m \mid m \text{ tek}\}$.
3. $\mathbb{N} \to \mathbb{Z}$ içerme fonksiyonu ve $\mathbb{Z}$'den $\mathbb{N}$'ye giden, $n \geq 0$ için $n \mapsto 2n$, $n < 0$ için $n \mapsto -2n - 1$ fonksiyonu.
:::

::: answer chk:card-ch
1. $\mathbb{N}$'nin büyüklüğü $\aleph_0$ ile süreklilik büyüklüğü, yani $\mathbb{R}$'nin büyüklüğü; bu, $\mathcal{P}(\mathbb{N})$'nin büyüklüğüdür de. Hipotez, bu ikisinin arasında, ikisinden de farklı bir büyüklük olmadığını söyler.
2. Sayılabilir kümelerin sayılabilir birleşimi (@prop:card-countable-union) sayılabilir seçimi kullandı. Cantor teoremi ve Schröder-Bernstein teoremi seçim gerektirmez.
:::

::: answer chk:card-lean
1. Değer 5'tir. `invFun m := m.1 / 2` satırı bunu hesaplar: $10 / 2 = 5$.
2. Bu $d_n$'dir, yani köşegen elemanı $f(n)_n$'nin çevrilmişidir: 0 ve 1 sırasıyla `false` ve `true` olmak üzere $d_n = 1 - f(n)_n$.
3. Hedef `False`'tur ve `f`'nin örten olduğunu söyleyen `hf` hipotezi vardır.
:::

## Alıştırmalar

::: solution exr:card-explicit-bijections
1. $n \mapsto n + 5$, tersi $m \mapsto m - 5$.
2. $n \mapsto 3n$, tersi $m \mapsto m / 3$.
3. $n \mapsto 2n + 1$, tersi $m \mapsto \frac{m - 1}{2}$. Tek sayı olan her $m$ tam sayısı için $\frac{m - 1}{2}$ bir tam sayıdır.
4. $x \mapsto 3x + 2$, tersi $y \mapsto \frac{y - 2}{3}$.
5. $(a, b) \mapsto 2(a - 1) + b$. Tersi $k$'yi $(\lceil k/2 \rceil, 2 - (k \bmod 2))$ ikilisine gönderir; burada $\lceil x \rceil$, $x$'ten küçük olmayan en küçük tam sayıdır. Tabloda: $1 \mapsto (1, 1)$, $2 \mapsto (1, 2)$, $3 \mapsto (2, 1)$, $4 \mapsto (2, 2)$, $5 \mapsto (3, 1)$, $6 \mapsto (3, 2)$.

Her durumda iki fonksiyonu iki sırayla bileştirin ve birim fonksiyonu elde ettiğinizi kontrol edin.
:::

::: solution exr:card-finite-or-not
1. Sonlu; $31^2 = 961$ ve $32^2 = 1024$ olduğu için $0, 1, \dots, 31$ olmak üzere 32 elemanı vardır.
2. Sayılabilir sonsuz. $\mathbb{N}$'nin bir alt kümesidir ve Öklid teoremiyle (@thm:infinitely-many-primes) sonsuzdur.
3. Sayılabilir sonsuz. $\mathbb{Q}$'nun bir alt kümesidir ve $n \mapsto \frac{1}{n + 1}$, $\mathbb{N}$'den bu kümeye giden birebir bir fonksiyondur.
4. Sayılamaz. @exr:card-irrationals-uncountable alıştırmasına bakın.
5. Sonlu; $2^{10} = 1024$ elemanı vardır.
6. Sayılabilir sonsuz. Bir kelime harflerin sonlu bir listesidir, bu yüzden @prop:card-finite-sequences uygulanır ve a, aa, aaa ve böyle devam eden kelimeler kümenin sonsuz olduğunu gösterir.
7. Sayılamaz, @cor:card-power-nat-uncountable gereğince.
:::

::: solution exr:card-pairing-compute
1. $\pi(5, 2) = T(7) + 2 = 30$ ve $\pi(0, 10) = T(10) + 10 = 65$.
2. $T(9) = 45 \leq 50 < 55 = T(10)$, yani $d = 9$, $n = 5$, $m = 4$: ikili $(4, 5)$'tir. Ayrıca $T(44) = 990 \leq 1000 < 1035 = T(45)$, yani $d = 44$, $n = 10$, $m = 34$: ikili $(34, 10)$'dur.
3. $T(d) \leq p$ demek $d^2 + d \leq 2p$ demektir; bu da $4d^2 + 4d + 1 \leq 8p + 1$, yani $(2d + 1)^2 \leq 8p + 1$ demektir. İki taraf da pozitif olduğu için bu, $2d + 1 \leq \sqrt{8p + 1}$ veya $d \leq (\sqrt{8p + 1} - 1)/2$ olur. $p$'nin köşegeni, $T(d) \leq p$ olan en büyük $d$'dir, yani sağ tarafın tam kısmıdır. $p = 1000$ için: $\sqrt{8001} \approx 89.45$ ve $(89.45 - 1)/2 \approx 44.2$, yani $d = 44$.
4. Python'da: `d = (math.isqrt(8*p + 1) - 1) // 2`, sonra `n = p - d*(d + 1)//2` ve `m = d - n`. Tam sayı karekökü $\lfloor \sqrt{8p + 1} \rfloor$ değerini verir ve $2d + 1$ bir tam sayı olduğu için ancak ve ancak $2d + 1 \leq \lfloor \sqrt{8p+1} \rfloor$ ise $2d + 1 \leq \sqrt{8p+1}$ olur. Bu yüzden formül her $p$ için kesindir.
:::

::: solution exr:card-pigeonhole-apply
1. Güvercinler 367 kişidir, yuvalar yılın en çok 366 günüdür.
2. Yuvalar $\{1, 10\}$, $\{2, 9\}$, $\{3, 8\}$, $\{4, 7\}$ ve $\{5, 6\}$ olmak üzere beş çifttir ve her sayı kendi çiftine girer. Beş yuvada altı sayı vardır: ikisi aynı çifte düşer ve toplamları 11 olur.
3. Yuvalar, 4'e bölümden kalabilecek dört kalan olan $0, 1, 2, 3$'tür. Beş tam sayıdan ikisinin kalanı aynıdır, dolayısıyla farkları 4'ün katıdır.
4. Yuvalar $\{1, 2\}, \{3, 4\}, \dots, \{99, 100\}$ olmak üzere elli çifttir. 51 sayıdan ikisi aynı çifte düşer, yani ardışıktır.
:::

::: solution exr:card-diagonal-list
1. Köşegen $0, 1, 0, 0, 1$'dir, bu yüzden $d$ dizisi $1, 0, 1, 1, 0$ ile başlar.
2. $d$ dizisi $f(0)$'dan 0. yerde, $f(1)$'den 1. yerde, $f(2)$'den 0. yerde, $f(3)$'ten 3. yerde ve $f(4)$'ten 1. yerde farklıdır. İspat $k$. yerde bir fark garanti eder ama daha önceki bir yerde de fark olabilir.
3. Hayır. Yeni liste yine diziler listesidir, bu yüzden @thm:cantor-diagonal ona da uygulanır ve ters çevrilmiş kendi köşegeni listede yoktur. Dizileri tek tek eklemek listeyi hiçbir zaman tamamlamaz.
:::

::: solution exr:card-lean-pigeonhole
```lean
example (f : Fin 10 → Fin 9) : ∃ x y, x ≠ y ∧ f x = f y :=
  Fintype.exists_ne_map_eq_of_card_lt f (by simp)
```

`by simp`, `Fintype.card (Fin 9) < Fintype.card (Fin 10)` ifadesini, yani $9 < 10$'u ispatlar. Önerme şunu söyler: 10 güvercin 9 yuvaya oturursa, farklı iki güvercin $x$ ve $y$ aynı yuvada oturur.
:::

::: solution exr:card-finite-subsets
1. $b(\{0, 2, 3\}) = 1 + 4 + 8 = 13$. Ayrıca $100 = 64 + 32 + 4 = 2^6 + 2^5 + 2^2$, yani $S = \{2, 5, 6\}$.
2. Her doğal sayının 2'nin farklı kuvvetlerinin toplamı olarak 2 tabanında tek bir yazılışı vardır. Varlık $b$'nin örten olduğunu, teklik $b$'nin birebir olduğunu verir. Ters fonksiyon $m$'yi, $m$'nin 2 tabanındaki 1 basamaklarının yerlerinden oluşan kümeye gönderir.
3. 2\. madde gereğince $F$ kümesi sayılabilirdir. Sonsuz alt kümelerin $I$ kümesi de sayılabilir olsaydı, $\mathcal{P}(\mathbb{N}) = F \cup I$ kümesi @prop:card-union-two gereğince sayılabilir olurdu. Bu, @cor:card-power-nat-uncountable ile çelişir.
:::

::: solution exr:card-interval-bijection
1. $0 < x < 1$ için $\frac{x}{1 - x}$ değeri pozitiftir. $y > 0$ için $y = \frac{x}{1 - x}$ denklemi $x = \frac{y}{1 + y}$ verir ve bu $(0, 1)$ aralığındadır. Yani $y \mapsto \frac{y}{1 + y}$ tersidir ve fonksiyon @thm:bijective-iff-inverse gereğince birebir örtendir.
2. $0 < x < 1$ için $\frac1x > 1$. $(1, \infty)$'dan $(0, 1)$'e giden $y \mapsto \frac1y$ fonksiyonu onun tersidir, çünkü $\frac{1}{1/x} = x$.
3. $x \mapsto e^x$, tersi $y \mapsto \ln y$.
4. 1\. madde $(0, 1) \approx (0, \infty)$ verir, 3. madde $\mathbb{R} \approx (0, \infty)$ verir. Simetri ve geçişkenlikle $(0, 1) \approx \mathbb{R}$. Açık bir birebir örten fonksiyon $x \mapsto \ln \frac{x}{1 - x}$'tir.
:::

::: solution exr:card-union-finite
1. $f \colon A \to \{1, \dots, m\}$ ve $g \colon B \to \{1, \dots, n\}$ birebir örten fonksiyonlar olsun. $a \in A$ için $h(a) = f(a)$ ve $b \in B$ için $h(b) = m + g(b)$ olsun. $A$ ve $B$ ayrık olduğu için bu, $A \cup B$ üzerinde tek bir fonksiyon tanımlar. Tersi $k \leq m$ için $f^{-1}(k)$'yı, $k > m$ için $g^{-1}(k - m)$'yi verir.
2. $A$ ve $B \setminus A$ ayrıktır ve birleşimleri $A \cup B$'dir. Ayrıca $B$, $A \cap B$ ile $B \setminus A$'nın ayrık birleşimidir. 1. maddeden $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \setminus A \rvert$ ve $\lvert B \rvert = \lvert A \cap B \rvert + \lvert B \setminus A \rvert$. İkisini çıkarın.
3. $\lvert B \rvert = 0$ ise $B = \varnothing$ ve $A \times B = \varnothing$ olur. Formülün $n$ elemanlı kümeler için geçerli olduğunu varsayalım ve $\lvert B \rvert = n + 1$ olsun. $b \in B$ seçin ve $B' = B \setminus \{b\}$ olsun. O zaman $A \times B$, $A \times B'$ ile $A \times \{b\}$'nin ayrık birleşimidir; bunların eleman sayıları $\lvert A \rvert n$ ve $\lvert A \rvert$'dır. 1. maddeden $\lvert A \times B \rvert = \lvert A \rvert (n + 1)$.
:::

::: solution exr:card-equinumerous-power
1. $S \subseteq A$ için $H(S) = h(S)$, $T \subseteq B$ için $K(T) = h^{-1}(T)$ olsun; burada $K(T)$, $T$'nin ters fonksiyon altındaki görüntüsüdür. O zaman $K(H(S)) = h^{-1}(h(S)) = S$, çünkü her $h(s)$ elemanı $s$'ye geri döner. Aynı şekilde $H(K(T)) = T$. Yani $H$ birebir örtendir.
2. $(b, b') \mapsto (h^{-1}(b), h^{-1}(b'))$ fonksiyonu onun tersidir.
3. Bir $h \colon \mathbb{Q} \to \mathbb{N}$ birebir örten fonksiyonu alın (@thm:rationals-countable). 1. madde $\mathcal{P}(\mathbb{Q}) \approx \mathcal{P}(\mathbb{N})$ verir. 2. madde $\mathbb{Q} \times \mathbb{Q} \approx \mathbb{N} \times \mathbb{N}$ verir ve @prop:card-pairing gereğince $\mathbb{N} \times \mathbb{N} \approx \mathbb{N}$.
:::

::: solution exr:card-calkin-wilf-compute
1. $\frac15, \frac54, \frac47, \frac73, \frac38, \frac85, \frac57, \frac72, \frac27, \frac75, \frac58, \frac83, \frac37, \frac74, \frac45, \frac51$.
2. Sol çocuk $\frac{a}{a + b}$ 1'den küçük, sağ çocuk $\frac{a + b}{b}$ 1'den büyüktür. Yani $a < b$ olan $\frac ab$ için ebeveyn $\frac{a'}{b'}$, $a' = a$ ve $a' + b' = b$ koşulunu sağlar, yani $\frac{a}{b - a}$'dır. $a > b$ durumu sağ çocukla aynıdır. $\frac37$'nin ebeveynleri $\frac34$, $\frac31$, $\frac21$ ve $\frac11$'dir.
3. Kökten başlayarak: $\frac21$ sağ çocuk, $\frac31$ sağ çocuk, $\frac34$ sol çocuk ve $\frac37$ sol çocuktur. Kelime RRLL'dir; bu 2 tabanında $1100$, yani 12'dir. 1. maddede $\frac37$ kesri, 0'dan sayılarak 12. yerdedir.
4. İlk dört düzeyde $1 + 2 + 4 + 8 = 15$ kesir vardır, bu yüzden $\frac37$, $15 + 13 = 28$ numaralı kesirdir.
:::

::: solution exr:card-irrationals-uncountable
1. $\mathbb{R} = \mathbb{Q} \cup (\mathbb{R} \setminus \mathbb{Q})$. İki parça da sayılabilir olsaydı $\mathbb{R}$, @prop:card-union-two gereğince sayılabilir olurdu; bu da @ex:card-reals-uncountable ile çelişir.
2. $x \mapsto a + (b - a) x$ fonksiyonu $(0, 1)$'den $(a, b)$'ye giden birebir örten bir fonksiyondur, bu yüzden $(a, b)$ sayılamazdır. İçindeki rasyonel sayılar sayılabilir bir küme oluşturur, bu yüzden 1. maddedeki yöntemle içindeki irrasyonel sayılar sayılamaz bir küme oluşturur.
3. Her gerçek sayı cebirsel olsaydı $\mathbb{R}$ sayılabilir olurdu. Demek ki bazı gerçek sayılar aşkındır ve 1. maddedeki yöntemle aşkın sayılar hatta sayılamaz bir küme oluşturur.
:::

::: solution exr:card-no-universal-set
1. $V$'nin her $S$ alt kümesi bir kümedir, bu yüzden $S \in V$.
2. $\varnothing \in V$ olduğu için $V$ boş değildir. $x$, $V$'nin bir alt kümesiyse $r(x) = x$, değilse $r(x) = \varnothing$ olsun. O zaman $r \colon V \to \mathcal{P}(V)$ ve her $S \in \mathcal{P}(V)$ için $r(S) = S$ olur, yani $r$ örtendir. @prop:left-inverse-injective içindeki gibi, içerme fonksiyonunun bir sol tersidir.
3. @thm:cantor-power-set, hiçbir $V \to \mathcal{P}(V)$ fonksiyonunun örten olmadığını söyler. Demek ki $V$ yoktur.
4. $D = \{x \in V \mid x \notin r(x)\}$. $V$'nin alt kümesi olan her $x$ kümesi için (1. madde gereğince bu, her kümedir) $r(x) = x$ olur, yani $D = \{x \mid x \notin x\}$. Bu, Russell kümesidir. Cantor'un ispatı tüm kümelerin kümesine uygulanınca Russell paradoksu çıkar ve Russell onu böyle bulmuştur.
:::

::: solution exr:card-lean-cantor
```lean
example {α : Type} (f : α → α → Bool) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨a, ha⟩ := hf (fun x => !f x x)
  have h := congrFun ha a
  simp at h
```

Satırlar `diagonal` ispatındakilerdir; yalnızca `ℕ` yerine `α` yazılmıştır. $\alpha = \mathbb{N}$ için `ℕ → Bool` türünden bir fonksiyon 0 ve 1'lerden oluşan bir dizidir, yani `f` bir diziler listesidir ve sonuç @thm:cantor-diagonal olur. Herhangi bir $\alpha$ için $\alpha \to$ `Bool` türünden bir fonksiyon, @sec:diagonal-argument içindeki gibi $\alpha$'nın bir alt kümesinin gösterge fonksiyonudur. Böylece `f`, $\alpha$'nın her elemanına bir alt küme atar ve sonuç, böyle hiçbir atamanın her alt kümeye ulaşmadığını söyler. Ters çevrilmiş köşegen `fun x => !f x x`, Cantor'un $D$ kümesinin gösterge fonksiyonudur.
:::

::: hint exr:card-closed-open-interval
1. $h(0) = \frac12$, $h(1) = \frac13$, $n \geq 2$ için $h(\frac1n) = \frac{1}{n + 2}$ ve diğer her $x$ için $h(x) = x$ olsun. $0, 1, \frac12, \frac13, \dots$ noktaları misafirlerin rolünü oynar ve her biri iki oda ileri gider. $h$'nin birebir olduğunu ve $(0, 1)$'in her noktasının bir değer olduğunu kontrol edin.
2. Aynı fikri $0 \mapsto \frac12$ ve $n \geq 2$ için $\frac1n \mapsto \frac{1}{n + 1}$ ile kullanın.
3. $c_0, c_1, \dots$, $c_0 = a$ olacak biçimde seçilmiş, sayılabilir sonsuz bir alt kümenin elemanları olsun. ($a$ alt kümede değilse ekleyin.) $c_n$'yi $c_{n+1}$'e gönderin ve diğer bütün elemanları sabit tutun. Bu, $A$'dan $A \setminus \{a\}$'ya giden birebir örten bir fonksiyondur.
:::

::: hint exr:card-functions-uncountable
1. $g(n) = f_n(n) + 1$ olsun. O zaman $g(n) \neq f_n(n)$, yani her $n$ için $g \neq f_n$.
2. 0 ve 1'lerden oluşan bir dizi, değerleri 0 ve 1 olan bir $\mathbb{N} \to \mathbb{N}$ fonksiyonudur, bu yüzden içerme birebirdir. Sayılabilir bir kümenin alt kümesi sayılabilirdir.
3. Kesin artan bir $f$ fonksiyonu, $\mathbb{N}$'nin sonsuz bir alt kümesi olan $f(\mathbb{N})$ değerler kümesiyle belirlenir. Her sonsuz alt küme, tek bir kesin artan fonksiyonun değerler kümesidir: elemanlarını artan sırayla listeleyin. @exr:card-finite-subsets gereğince sonsuz alt kümeler sayılamaz bir küme oluşturur.
4. Böyle bir fonksiyon, 0 olmayan son değerine kadar olan değerlerinin sonlu listesiyle verilir, bu yüzden @prop:card-finite-sequences uygulanır.
:::

::: hint exr:card-infinite-countable-subset
1. $A \setminus \{a_0, \dots, a_n\}$ boş olsaydı $A = \{a_0, \dots, a_n\}$ sonlu olurdu. Her yeni eleman eskilerden kaçındığı için elemanlar farklıdır.
2. $n \mapsto a_n$, $\mathbb{N}$'den $\{a_0, a_1, \dots\}$ kümesine giden birebir örten bir fonksiyondur. 1. madde kuralsız sonsuz sayıda seçim yapar, bu yüzden seçim aksiyomunu, bağımlı seçim denen biçimiyle kullanır. Seçim olmadan, küme teorisinin bazı modelleri sayılabilir sonsuz alt kümesi olmayan sonsuz kümeler içerir.
3. $h(a_n) = a_{n+1}$ ve dizide olmayan her $x$ için $h(x) = x$ olsun. O zaman $h$, $A$'dan $A \setminus \{a_0\}$'a giden birebir örten bir fonksiyondur.
:::

::: hint exr:card-divisor-pigeonhole
1. Tek sayı olan $m$ çarpanı, $n$ elemanlı $\{1, 3, 5, \dots, 2n - 1\}$ kümesindedir.
2. Seçilen iki sayının tek sayı olan çarpanı aynıdır: $k < l$ olmak üzere $2^k m$ ve $2^l m$. Birincisi ikinciyi böler.
3. $\{n + 1, n + 2, \dots, 2n\}$. Bunlardan ikisinin oranı 1'den büyük, 2'den küçüktür.
4. $n$ tane $\{1, 2\}, \{3, 4\}, \dots, \{2n - 1, 2n\}$ çiftini yuva olarak kullanın. Ardışık iki sayının 1'den büyük ortak böleni yoktur.
:::

::: hint exr:card-lean-odd
İki ispat da `evenEquiv` örneğini izler. `left_inv` için hedef, `show`'dan sonra `(2 * n + 1) / 2 = n` olur ve `omega` bunu ispatlar. `right_inv` için `obtain ⟨k, hk⟩ := m.2` ve `ext` ile başlayın, sonra `show 2 * (m.1 / 2) + 1 = m.1` ve `omega` yazın. Değerler `(oddEquiv 4).1 = 9` ve `oddEquiv.symm ⟨11, by decide⟩ = 5`'tir.
:::

::: hint exr:card-algebraic-countable
1. $k$ üzerinden tümevarım. Birinci dereceden bir polinomun tek bir kökü vardır. $k + 1$. dereceden $p$ polinomunun bir $r$ kökü varsa diğer kökler $q$'nun kökleridir.
2. $p \neq 0$ olan her polinom için gerçek köklerinin kümesi sonludur. Polinomlar sayılabilir bir küme oluşturur, bu yüzden cebirsel sayılar sonlu kümelerin sayılabilir birleşimidir.
3. Her $\lvert c_i \rvert \leq N$ ve $k \leq N$ olduğu için yüksekliği $N$ olan en çok $N (2N + 1)^{N + 1}$ polinom vardır. Önce yüksekliği 1, sonra 2 olan polinomların köklerini ve böyle devam ederek listeleyin, tekrarları atlayın. Bu, seçim kullanmaz.
4. En küçük yükseklik, $x$ ve $-x$ için 2'dir. Yükseklik 3, $\pm 2x$, $\pm x \pm 1$ ve $\pm x^2$ verir. Kökler $0$, $1$ ve $-1$'dir.
:::

::: hint exr:card-plane-line
1. $x \mapsto (x, \frac12)$.
2. $g(x, y) = g(x', y')$ ise tek yerlerdeki ve çift yerlerdeki basamakları karşılaştırın. $g(x, y)$'nin ondalık gösterimi bir yerden sonra hep 9 ile sürmez, bu yüzden sayının bu özellikteki tek ondalık gösterimidir.
3. $0.1919\dots = g(x, y)$ ise $y$'nin bütün basamakları 9'dur.
4. @thm:schroeder-bernstein teoremini 1. ve 2. maddelerle kullanın. O zaman @exr:card-equinumerous-power alıştırmasının 2. maddesindeki gibi $\mathbb{R} \times \mathbb{R} \approx (0, 1) \times (0, 1)$.
:::
