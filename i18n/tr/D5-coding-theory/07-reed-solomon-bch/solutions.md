---
title: "Çözümler"
source: content/D5-coding-theory/07-reed-solomon-bch/solutions.md
source_hash: "0f119f71"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rsb-opening
1. Polinom $6 - 2x$'tir, dolayısıyla değer $-2 = 3$'tür.
2. $e$ yanlış değer varken $f$, alınan değerlerin $12 - e$ tanesiyle, başka bir kübik ise en çok $3 + e$ tanesiyle uyuşur. Demek ki $e \le 4$'tür.
3. Uzunluğu $n$ olan tekrar kodu.
:::

::: answer chk:rsb-rs
1. $d = 9$'dur, dolayısıyla 4 hata ya da 8 silinti.
2. $d = 1$ olan $\mathbb{F}_q^n$'dir ve duali $\{0\}$'dır.
3. $j \ne i$ olan $\alpha_i - \alpha_j$ farkları sıfırdan farklı bütün elemanları tarar, dolayısıyla her $i$ için $u_i = -1$'dir. Dual $\operatorname{RS}_q[q, q - k]$'dir.
:::

::: answer chk:rsb-cyclic
1. $(x - 2)(x - 4) = x^2 - 6x + 8 = x^2 + 4x + 3$.
2. $C_{11}$, çünkü $-4 \equiv 11 \pmod{15}$'tir.
3. Uzunluğu $q$'dur ve 0, $\alpha$'nın bir kuvveti değildir. Teorem, nokta olarak $\alpha$'nın $q - 1$ kuvvetini gerektirir.
:::

::: answer chk:rsb-bch
1. $0, 1, 2$ dizisi $d \ge 4$ verir.
2. $T = K_1 \cup K_3$'ün 12 elemanı vardır, dolayısıyla $k = 51$'dir.
3. $\{0\}$ kodunun en küçük uzaklığı yoktur ve ispat sıfırdan farklı bir kod kelimesiyle başlar. Ardışık $n$ üs, $\mathbb{Z}/n\mathbb{Z}$'nin tamamıdır ve bu, $C = \{0\}$ verir.
:::

::: answer chk:rsb-subfield
1. İkisi de $\mathbb{F}_q$ üzerindeki tekrar kodudur. İz için, örten olduğunu kullanın (@prop:ffc-trace-onto).
2. Sınır $15 - 4 \cdot 2 = 7$'dir. Alt kod, $\delta = 3$ olan BCH kodudur, dolayısıyla boyut 11'dir.
3. Her $\lambda$ için $\operatorname{Tr}(\lambda (x \cdot y)) = 0$ olmasından $x \cdot y = 0$'a geçilen adımda.
:::

::: answer chk:rsb-concatenation
1. $d \ge 2 \cdot 3 = 6$ ile $[12, 4]$.
2. O zaman kod $\mathbb{F}_q$ üzerinde doğrusaldır. Birebir örten herhangi bir dönüşüm için kodun yine $q^{mK}$ kelimesi vardır ve uzaklığı en az $dD$'dir, çünkü farklı harfler, uzaklığı en az $d$ olan iç kelimelere gider.
3. $(1 - 1/2) \cdot 0.110 = 0.055$.
:::

::: answer chk:rsb-practice
1. Uzunluğu en çok 30 olan patlamaları; kodun uzunluğu 150'dir.
2. $\ell \le In$ için her kod kelimesinde en çok $\lceil \ell/I \rceil$ harf.
3. $d = 5$'tir, dolayısıyla 2 yanlış bayt ya da 4 silinmiş bayt.
:::

## Alıştırmalar

::: solution exr:rsb-list25
$m_0 + m_1 x$'in kelimesi $(m_0 + m_1, m_0 + 2m_1, m_0 + 3m_1, m_0 + 4m_1)$'dir. $m_0 = 0, \dots, 4$ için kelimeler şunlardır:

| $m_1$ | kelimeler |
| --- | --- |
| 0 | 0000, 1111, 2222, 3333, 4444 |
| 1 | 1234, 2340, 3401, 4012, 0123 |
| 2 | 2413, 3024, 4130, 0241, 1302 |
| 3 | 3142, 4203, 0314, 1420, 2031 |
| 4 | 4321, 0432, 1043, 2104, 3210 |

Ağırlığı 3 olan 16 kelime, ağırlığı 4 olan 8 kelime ve 0 kelimesi vardır.
:::

::: solution exr:rsb-defining-157
$T = K_1 \cup K_3 = \{1, 2, 3, 4, 6, 8, 9, 12\}$. Denetim polinomunun sıfırları $i \in K_0 \cup K_5 \cup K_7$ olan $\alpha^i$'lerdir, dolayısıyla polinom $(1 + x)(1 + x + x^2)(1 + x^3 + x^4) = 1 + x^4 + x^6 + x^7$'dir.

Çift ağırlıklı kelimeler için $c(1) = 0$'dır, dolayısıyla tanımlayıcı küme $T \cup \{0\}$'dır. $0, 1, 2, 3, 4$ dizisi $d \ge 6$ verir.
:::

::: solution exr:rsb-bytes
İkili kod, $d \ge 1 \cdot 33$ olan bir $[2040, 1784]$ kodudur. Dış çözücü 16 yanlış baytı düzeltir. En iyi durumda bunların her birindeki 8 bitin hepsi yanlıştır, bu da 128 bittir. En kötü durumda 17 baytta 17 yanlış bit bu çözücü için fazladır.
:::

::: solution exr:rsb-depth
Kod 16 hatayı düzeltir, dolayısıyla $16 I \ge 100$, yani $I \ge 7$ gerekir. 8 derinliği 128 baytlık patlamalara izin verir.
:::

::: solution exr:rsb-shorten
Son harfi 0 olan kod kelimelerini tutar ve bu harfi sileriz. $v_n f(\alpha_n) = 0$ olan kelimeler, $\deg h < k - 1$ olmak üzere $f = (x - \alpha_n) h$ olanlardır. Demek ki yeni kelimeler $(v_i (\alpha_i - \alpha_n) h(\alpha_i))_{i < n}$'dir. Bu, noktaları $\alpha_1, \dots, \alpha_{n-1}$ ve sıfırdan farklı çarpanları $v_i (\alpha_i - \alpha_n)$ olan, boyutu $k - 1$ olan GRS kodudur.

Her adım $n - k$'yi korur ve $d = n - k + 1$'dir. $[255, 251]$'den 223 adım sonra $[32, 28]$'e, 227 adım sonra $[28, 24]$'e geliriz; ikisinde de $d = 5$'tir.
:::

::: solution exr:rsb-other-run
Bir $c$ kelimesi için $c'_i = \alpha^{i(b-1)} c_i$ olsun. O zaman $c'(\alpha^j) = c(\alpha^{j+b-1})$'dir. Demek ki $c$, ancak ve ancak $1 \le j \le n - k$ için $c'(\alpha^j) = 0$ ise verilen koddadır. @thm:rsb-cyclic-rs gereğince bu, $\deg f < k$ olan bir $f$ için $c'_i = f(\alpha^i)$ olduğunu söyler. Demek ki $c_i = \alpha^{-i(b-1)} f(\alpha^i)$'dir.
:::

::: solution exr:rsb-ternary
$K_{qi} = K_i$'dir, dolayısıyla $q$'nun katı olan $i \le \delta - 1$ üsleri $T$'ye hiçbir şey eklemez. Bunlardan $\lfloor (\delta - 1)/q \rfloor$ tane vardır. Ötekilerin her biri en çok $m$ eleman verir.

Verilen sayılar için $m = 3$ ve $T = \{1, 3, 9\} \cup \{2, 6, 18\} \cup \{4, 12, 10\}$'dur. Demek ki $k = 17$'dir ve sınır da $26 - 3(4 - 1) = 17$'dir.
:::

::: solution exr:rsb-simplex-concat
1. Ağırlığı $D$ olan bir dış kelime, ağırlığı tam olarak $dD$ olan bir kelime verir. Simpleks kodu için parametreler $[49, 3k, 4(8 - k)]$'dir.
2. $a \ne 0$ için üç harf, sıfırdan farklı üç elemandır ve bitleri bir sırayla $10$, $01$ ve $11$'dir. Demek ki sıfırdan farklı bütün kelimelerin ağırlığı 4'tür, ama $dD = 3$'tür.
:::

::: solution exr:rsb-interleaved-cyclic
$c^{(i)}(x) = a_i(x) g(x)$ ve $\deg a_i < k$ ile serpiştirilmiş kelime şudur:
$$ \sum_{i=0}^{I-1} x^i c^{(i)}(x^I) = \Bigl( \sum_{i=0}^{I-1} x^i a_i(x^I) \Bigr) g(x^I) . $$
Parantez içindeki toplam, derecesi $Ik$'den küçük bütün polinomları tarar, çünkü üsleri $I$ modülündeki kalanlarına göre ayırabiliriz. $g(x^I)$ ise moniktir, derecesi $I(n - k)$'dir ve $x^{In} - 1$'i böler. Demek ki @thm:cycc-generator gereğince kelimeler, üreteç polinomu bu olan devirli kodu oluşturur.
:::

::: solution exr:rsb-lean
```lean
import Mathlib.Algebra.Polynomial.Roots

open Polynomial

/-- A polynomial of degree less than n with n distinct zeros is 0. -/
example {F : Type*} [Field F] {n : ℕ} (a : Fin n → F) (ha : Function.Injective a) (p : F[X])
    (hp : p.natDegree < n) (h : ∀ i, p.eval (a i) = 0) : p = 0 :=
  eq_zero_of_natDegree_lt_card_of_eval_eq_zero p ha h (by simpa using hp)
```

$f \ne 0$'ın derecesi $k$'den küçük olsun ve kod kelimesinde $z$ sıfır bulunsun. Bu $z$ nokta için ifade $z \le \deg f \le k - 1$ verir. Demek ki ağırlık en az $n - k + 1$'dir.
:::

::: solution exr:rsb-self-dual
$P_i = \prod_{j \ne i} (\alpha_i - \alpha_j) \ne 0$ olsun. $v_i = (v_i P_i)^{-1}$ koşulu $v_i^2 = P_i^{-1}$ olduğunu söyler. Karakteristik 2'de $x \mapsto x^2$ dönüşümü $\mathbb{F}_q$'nun bir otomorfizmasıdır, dolayısıyla böyle tek bir $v_i$ vardır ve bu 0 değildir. $n - k = k$ olduğundan dual aynı koddur.

$n = q$ için $P_i = -1 = 1$'dir, dolayısıyla $v_i = 1$'dir. Kod $\operatorname{RS}_q[q, q/2]$'dir.
:::

::: solution exr:rsb-bch-step
1. $\beta = \alpha^a$ elemanının mertebesi de $n$'dir. $aa' \equiv 1 \pmod n$ olsun. O zaman $\alpha^i = \beta^{a' i}$'dir, dolayısıyla $\beta$'ya göre tanımlayıcı küme $a'T$'dir. Bu küme $a'b, a'b + 1, \dots, a'b + \delta - 2$'yi içerir. Şimdi $\beta$ için @thm:rsb-bch-bound teoremini kullanın.
2. 1 adımıyla en uzun dizilerde iki üs vardır, örneğin $1, 2$; dolayısıyla $d \ge 3$'tür. 3 adımıyla $15, 1, 4$ vardır, dolayısıyla $d \ge 4$'tür.
3. Çift ağırlıklı kelimeler, tanımlayıcı kümesi $T \cup \{0\}$ olan devirli kodu oluşturur. Onda $15, 16, 0, 1, 2$ dizisi vardır, dolayısıyla sıfırdan farklı kelimelerinin ağırlığı en az 6'dır. Ağırlığı tek sayı olan bir kelimenin ağırlığı 2. madde gereğince en az 4, dolayısıyla en az 5'tir.
:::

::: solution exr:rsb-delsarte-bch
1. @prop:rsb-bch-subfield gereğince $C$, $\operatorname{RS}_{2^m}[n, n - 2t]$'nin alt cisim alt kodudur. Bu kodun dualini $1 \le j \le 2t$ için $(\alpha^{ij})_i$ kelimeleri gerer. @thm:rsb-delsarte gereğince $C^{\perp}$'in kelimeleri, $F = \sum_{j=1}^{2t} b_j x^j$ olmak üzere $(\operatorname{Tr} F(\alpha^i))_i$'dir. $j'$ tek sayı olmak üzere $j = 2^s j'$ ve $b_j = c^{2^s}$ yazın. O zaman her noktada $\operatorname{Tr}(b_j x^j) = \operatorname{Tr}(c x^{j'})$'dür, dolayısıyla yalnızca tek sayı olan üsler kalır.
2. $a \ne 0$ için $a \alpha^i$ elemanları $\mathbb{F}_{2^m}^\times$'i tarar. İz doğrusaldır ve $\mathbb{F}_2$'nin üzerine örtendir, dolayısıyla tam olarak $2^{m-1}$ elemanda 1'dir.
3. $a \in \mathbb{F}_4$ olan $f = a x^5$ için $f$'nin kelimesi 0'dır. $z = \alpha^{5i} \in \mathbb{F}_4$ için $\operatorname{Tr}(az) = az + (az)^2 + (az)^4 + (az)^8$ ve $(az)^4 = az$'dir, dolayısıyla toplam 0'dır. Bunlar 4 polinomdur. $f$'den kelimeye giden dönüşüm doğrusaldır ve çekirdeğinde $2^{12}/2^{10} = 4$ eleman vardır, dolayısıyla başkası yoktur.
:::

::: solution exr:rsb-wozencraft
1. Sıfırdan farklı bir $(x, \alpha^i x)$ kelimesinde $x \ne 0$'dır ve kelime $\alpha^i$'yi belirler, dolayısıyla yalnızca bir koddadır. $r = \lfloor 2m\omega \rfloor$ ile @thm:chan-ball-entropy gereğince, ağırlığı en çok $2m\omega$ olan en çok $2^{2m h(r/2m)} \le 2^{2m h(\omega)}$ kelime vardır.
2. $x \mapsto (x, \alpha^i x)$ dönüşümleri doğrusal ve birebirdir. Demek ki kod doğrusaldır, uzunluğu $2mN$'dir ve oranı, $R$'ye yakınsayan $mK/(2mN)$'dir. Sıfırdan farklı bir dış kelimenin sıfırdan farklı en az $N - K + 1 > (1 - 2R)N$ harfi vardır. Bunların iç kelimelerinden en çok $B = 2^{2m h(\omega)}$ tanesinin ağırlığı en çok $2m\omega$'dır. Demek ki göreli uzaklık en az şudur:
$$ \frac{((1 - 2R)N - B) \, 2m\omega}{2mN} = \Bigl( 1 - 2R - \frac{B}{N} \Bigr) \omega . $$
$\omega < h^{-1}(1/2)$ için $2h(\omega) < 1$'dir, dolayısıyla $m \to \infty$ iken $B/N \to 0$'dır. $\omega$'yı $h^{-1}(1/2)$'ye o kadar yakın seçin ki $(1 - 2R)\omega$'nın iddiadaki değere uzaklığı $\varepsilon/2$'yi aşmasın; sonra $m$'yi büyük seçin.
:::

::: solution exr:rsb-compute-bch
Uzunluk 31 için sayılar Kısım 7.4'teki tablodadır. Uzunluk 15 için:

| $\delta$ | $k$ | $d$ |
| --- | --- | --- |
| 3 | 11 | 3 |
| 5 | 7 | 5 |
| 7 | 5 | 7 |
| 9-15 | 1 | 15 |

Çift sayı olan bir $\delta$, $\delta + 1$'in kodunu verir. Demek ki $d = \delta$, uzunluk 15'te $\delta = 3, 5, 7, 15$ için, uzunluk 31'de $\delta = 3, 5, 7, 11, 15, 31$ için geçerlidir.

`TestShortRun`, uzunluk 15 için yan kümelerin birleşimlerini dolaşır. $T = K_3 \cup K_5 = \{3, 5, 6, 9, 10, 12\}$ olan kod için $k = 9$'dur. En uzun ardışık dizisi, $d \ge 3$ veren $5, 6$'dır, ama $d = 4$'tür. $T$'ye 0 eklenerek elde edilen çift ağırlıklı alt kodu için de $d = 4$'tür. Uzunluğu 15 olan öteki bütün kodlar için en uzun ardışık dizi $d$'yi verir.
:::

::: hint exr:rsb-paper
1. $k$ konumluk bir küme, yalnızca $y$ orada $g$ ile uyuşuyorsa $g \ne f$'ye oy verir. $n - e$ doğru konumun en çok $k - 1$ tanesi, yanlış olanların en çok $e$ tanesi $g$ ile uyuşur.
2. $e \le (n - k)/2$, $n - e > e + k - 1$ verir ve $\binom{x}{k}$, $x \ge k$ için artar. $e + k - 1 < k$ ise öteki polinomlar hiç oy almaz.
3. $\binom{15}{5} = 3003$'tür ve $\binom{255}{223} = \binom{255}{32}$ yaklaşık $5 \cdot 10^{40}$'tır. İlk kod ve $e = 5$ için oylar en az 252'ye karşı en çok 126'dır.
4. İlk kısma bakın. Noktaların sayısı, cismin elemanlarının sayısıdır.
:::
