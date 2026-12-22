---
title: Çözümler
source: content/F5-computability/01-register-machines/solutions.md
source_hash: "e5d5def5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rgm-algorithms
1. İkililer $(105, 45)$, $(45, 15)$ ve $(15, 0)$'dır, bu yüzden $\gcd(105, 45) = 15$.
2. Birinci mertebeden mantığın bir formülünün sonsuz sayıda yorumu vardır ve bunların çoğunun evreni sonsuzdur. Bu yüzden kural sonlu veriler üzerinde işlemez ve sonlu sayıda adımı yoktur.
3. Formül geçerli olduğunda arama bir türetim bulur. Formül geçerli değilse arama sonsuza kadar sürer ve hiçbir adımda cevabın hayır olduğunu söyleyip durabileceğini öğrenmez.
:::

::: answer chk:rgm-machines
1. İz şöyledir: $(1; 0, 1, 1)$, $(2; 0, 0, 1)$, $(3; 1, 0, 1)$, $(1; 1, 0, 1)$, $(4; 1, 0, 1)$, $(5; 1, 0, 0)$, $(6; 2, 0, 0)$, $(4; 2, 0, 0)$, $(7; 2, 0, 0)$. Çalışma $8 = 3 + 3 + 2$ adım sürer.
2. Birinci program $(1; 0, 0)$, $(2; 0, 1)$, $(3; 0, 0)$ biçiminde ilerler ve $2$ adım sonra $R_0$ içinde $0$ ile durur. İkincisi $(1; 0, 0)$, $(2; 1, 0)$, $(3; 0, 0)$ biçiminde ilerler. $3$ bir komutun numarası değildir, bu yüzden $2$ adım sonra $0$ ile durur.
3. $c_0 = (1; 0, 5)$ ve $c_1 = (1; 0, 5)$, bu yüzden $c_0$ bir adım sonra geri gelir.
:::

::: answer chk:rgm-computable
1. Tek argümanla, $0$'da $0$ olan ve başka yerde tanımsız olan fonksiyonu hesaplar: $x > 0$ için çalışma 2. komuta $R_2 = 0$ ile gelir ve $\mathrm{dec}(2, 2)$ kendine atlar. İki argümanla, her $(0, y)$ için ve $x > 0$, $y > 0$ olan her $(x, y)$ için $0$'dır, $x > 0$ olan her $(x, 0)$ için tanımsızdır. $y > 0$ iken 2. komut $R_2$'yi azaltır ve var olmayan 3. komuta geçer, bu yüzden çalışma $2$ adım sonra $0$ ile durur. $y = 0$ iken 2. komut kendine atlar.
2. $0, y$ üzerinde $1$ adım sürer. $x, 0$ üzerinde $3x + 1$ adım sürer.
3. $x \mapsto x \mathbin{\dot -} 1$ tamdır. $(x, y) \mapsto \lfloor x / y \rfloor$, $(x, 0)$'da tanımsızdır, bu yüzden $\mathbb{N}^2$ üzerinde tam değildir. $\mathbb{N} \times \{ 1, 2, 3, \dots \}$ üzerinde tamdır.
:::

::: answer chk:rgm-macros
1. Program $R_1$'in adını anar, yani $z = R_2$ ve açılım şöyledir: $1\ \mathrm{dec}(1, 3)$, $2\ \mathrm{dec}(2, 1)$, $3\ \mathrm{inc}(1)$, $4\ \mathrm{halt}$. $R_1$ ve $R_2$'yi kullanır. Geçici yazmaç $t$ gerekmez.
2. $R_r$'yi $R_s$'ye taşımak $R_r$'yi boşaltır, kopyalama ise onu korumalıdır. $t$ ile her birim hem $R_s$'ye hem $R_t$'ye gider ve $R_t$ sonra $R_r$'ye geri taşınır. İkinci bir kopya olmadan program $R_r$'yi geri getiremez ve aynı zamanda $R_s$'yi koruyamaz.
3. Bir çağrı satırı, @thm:rgm-pairing-computable teoremindeki $\pi$ programının 3. satırında olduğu gibi, birçok kez çalışabilir. Alt programın her çalışması $u_0, \dots, u_q$ içinde sayılar bırakır ve bir sonraki çalışma, girdisi dışındaki her yazmaçta $0$ bekler.
:::

::: answer chk:rgm-coding
1. $\pi(4, 0) = T(4) = 10$ ve $\pi(0, 4) = T(4) + 4 = 14$. $T(5) = 15 \le 20 < 21 = T(6)$ olduğundan köşegen $5$'tir, $n = 5$ ve $m = 0$, yani $20 = \pi(0, 5)$.
2. $3 - 1 = 2 = \pi(0, 1)$ ve $1 - 1 = 0$ boş dizinin kodudur, bu yüzden $3$, $(0, 0)$'ın kodudur. $5 - 1 = 4 = \pi(1, 1)$, bu yüzden $5$, $(1, 0)$'ın kodudur.
3. Kodlar $1, 2, 3, 4, 5, 6, 7$'dir. $13$'ün son harfi $((13 - 1) \bmod 2) + 1 = 1$'dir ve geri kalanın kodu $6$'dır ve bu, $22$ dizgisinin kodudur. Yani $13$, $221$'in kodudur ve gerçekten $2 \cdot 4 + 2 \cdot 2 + 1 = 13$.
:::

::: answer chk:rgm-decidable
1. İkisi de karar verilebilirdir. Boş program, boş kümenin gösterge fonksiyonu olan $0$ sabitini hesaplar. $\mathrm{inc}(0)$ ise $\mathbb{N}$'nin gösterge fonksiyonu olan $1$ sabitini hesaplar.
2. $\{ 1, 2, 3, \dots \}$ kümesi sonsuzdur ve tümleyeni $\{ 0 \}$ sonludur. Çift sayılar sonsuzdur ve tümleyenleri olan tek sayılar da sonsuzdur.
3. Hayır: değerleri $1$ ve $0$ değil, $5$ ve $0$'dır, bu yüzden asalların $\chi$ fonksiyonunu hesaplamaz. Ama asallar karar verilebilirdir: $R_1 \leftarrow P(R_1)$ makro programını, $5$'i $1$'e ve $0$'ı $0$'a götüren @sec:rgm-counting kısmındaki $P_{24}$ programı izler ve bu, asalların gösterge fonksiyonunu hesaplar.
:::

::: answer chk:rgm-counting
1. $3 = 2 \cdot 1 + 1$, $\mathrm{inc}(1)$'dir. $4 = 2 \cdot 1 + 2$ ve $1 = \pi(1, 0)$, bu yüzden $4$, $\mathrm{dec}(1, 0)$'dır. $8 = 2 \cdot 3 + 2$ ve $3 = \pi(2, 0)$, bu yüzden $8$, $\mathrm{dec}(2, 0)$'dır.
2. $3 - 1 = 2 = \pi(0, 1)$, bu yüzden $P_3$, $\mathrm{halt}, \mathrm{halt}$'tur. $4 - 1 = 3 = \pi(2, 0)$ ve $\#2$, $\mathrm{dec}(0, 0)$'dır, bu yüzden $P_4$, $\mathrm{dec}(0, 0)$'dır ve hemen $0$'a atlar. İkisi de $0$ sabitini hesaplar.
3. $f(e) \simeq \varphi_e(e) + 1$ olsun. $\varphi_e(e)$ tanımlı olduğunda $f(e) \neq \varphi_e(e)$. Tanımsız olduğunda $f(e)$ de tanımsızdır, bu yüzden $f$ ve $\varphi_e$, $e$'de uyuşur ve köşegen gerekçesi bir fark vermez. Yani $f(e)$ ancak ve ancak $\varphi_e(e) \uparrow$ ise tanımsızdır. Bölüm 6, $f$'nin hesaplanabilir olduğunu gösterir.
:::

## Alıştırmalar

::: solution exr:rgm-add-trace
Çalışma $20 = 3 \cdot 2 + 3 \cdot 4 + 2$ adım sürer ve $R_0$ içinde $6$ ile durur.

| $t$ | $\ell$ | $R_0$ | $R_1$ | $R_2$ | $t$ | $\ell$ | $R_0$ | $R_1$ | $R_2$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 0 | 2 | 4 | 11 | 5 | 3 | 0 | 2 |
| 1 | 2 | 0 | 1 | 4 | 12 | 6 | 4 | 0 | 2 |
| 2 | 3 | 1 | 1 | 4 | 13 | 4 | 4 | 0 | 2 |
| 3 | 1 | 1 | 1 | 4 | 14 | 5 | 4 | 0 | 1 |
| 4 | 2 | 1 | 0 | 4 | 15 | 6 | 5 | 0 | 1 |
| 5 | 3 | 2 | 0 | 4 | 16 | 4 | 5 | 0 | 1 |
| 6 | 1 | 2 | 0 | 4 | 17 | 5 | 5 | 0 | 0 |
| 7 | 4 | 2 | 0 | 4 | 18 | 6 | 6 | 0 | 0 |
| 8 | 5 | 2 | 0 | 3 | 19 | 4 | 6 | 0 | 0 |
| 9 | 6 | 3 | 0 | 3 | 20 | 7 | 6 | 0 | 0 |
| 10 | 4 | 3 | 0 | 3 | | | | | |

$R_3$ boyunca $0$ kalır.
:::

::: solution exr:rgm-double
$$ 1\ \mathrm{dec}(1, 5), \quad 2\ \mathrm{inc}(0), \quad 3\ \mathrm{inc}(0), \quad 4\ \mathrm{dec}(2, 1), \quad 5\ \mathrm{halt} $$
programı, $R_1$'in her birimi için $R_0$'a $2$ ekler. $b > 0$ iken $(1; a, b, 0)$ konfigürasyonundan dört adım $(1; a + 2, b - 1, 0)$ konfigürasyonuna götürür. $j$ üzerinden tümevarımla, $j \le x$ için $4j$ adım sonra konfigürasyon $(1; 2j, x - j, 0)$'dır. $4x$ adım sonra $(1; 2x, 0, 0)$ olur ve bir adım daha $5$'e atlar. Yani çalışma $4x + 1$ adım sürer. $3$ üzerinde $13$ adım sürer.
:::

::: solution exr:rgm-empty-program
Evet: @def:rgm-program tanımı $n = 0$ olmasına izin verir. İlk konfigürasyon $(1; 0, x)$'te $\ell = 1$'dir ve bu, boş bir listenin $1, \dots, n$ numaralarından biri değildir. Yani bir durma konfigürasyonudur ve çalışma $0$ adım sonra $R_0$ içinde $0$ ile durur. Boş program $0$ sabit fonksiyonunu hesaplar. $P_1$ ve $P_4$ olan $\mathrm{halt}$ ve $\mathrm{dec}(0, 0)$ da öyledir.
:::

::: solution exr:rgm-monus-max-even
1. Monus programı şudur:
$$ 1\ \mathrm{dec}(2, 4), \quad 2\ \mathrm{dec}(1, 7), \quad 3\ \mathrm{dec}(3, 1), \quad 4\ \mathrm{dec}(1, 7), \quad 5\ \mathrm{inc}(0), \quad 6\ \mathrm{dec}(3, 4), \quad 7\ \mathrm{halt}. $$
1'den 3'e kadar olan komutlar $R_2$'nin her birimi için $R_1$'den bir birim alır ve $R_1$ önce biterse, yani $x \le y$ ise $0$ ile durur. Sonra 4'ten 6'ya kadar olan komutlar $R_1$'in kalan $x - y$ kısmını $R_0$'a taşır.
2. Max programı şudur:
$$ \begin{array}{llcllcll} 1 & \mathrm{dec}(1, 5) & \quad & 5 & \mathrm{dec}(2, 11) & \quad & 9 & \mathrm{inc}(0) \\ 2 & \mathrm{inc}(0) & & 6 & \mathrm{inc}(0) & & 10 & \mathrm{dec}(3, 8) \\ 3 & \mathrm{dec}(2, 8) & & 7 & \mathrm{dec}(3, 5) & & 11 & \mathrm{halt} \\ 4 & \mathrm{dec}(3, 1) & & & & & & \end{array} $$
1'den 4'e kadar olan komutlar, ikisinde de birim olduğu sürece $R_1$ ve $R_2$'nin her birinden bir birim alır ve $R_0$'a bir ekler. $R_1$ önce biterse 5'ten 7'ye kadar olan komutlar $R_2$'nin kalanını $R_0$'a taşır ve $R_0$ $y$ ile biter. $R_2$ önce biterse, yani 3. komutta, $R_1$'den alınmış birim zaten sayılmıştır ve 8'den 10'a kadar olan komutlar $R_1$'in kalanını $R_0$'a taşır, $R_0$ $x$ ile biter. $2, 5$ üzerinde $19$ adım sonra $5$ ile durur.
3. IsEven programı şudur:
$$ 1\ \mathrm{inc}(0), \quad 2\ \mathrm{dec}(1, 7), \quad 3\ \mathrm{dec}(0, 5), \quad 4\ \mathrm{dec}(2, 2), \quad 5\ \mathrm{inc}(0), \quad 6\ \mathrm{dec}(2, 2), \quad 7\ \mathrm{halt}. $$
$R_0$, $1$ ile başlar. $R_1$'in her birimi için 3. komut $R_0$'ı $1$'den $0$'a düşürür ya da $0$ bulur ve onu $1$ yapan 5'e atlar. Yani $x$ çift sayıysa $R_0$ $1$ ile, $x$ tek sayıysa $0$ ile biter.
:::

::: solution exr:rgm-codes
1. Asal kuvvetleriyle, $2^{2} \cdot 3^{1} \cdot 5^{3} = 1500$. Eşlemeyle, $\operatorname{code}(2) = 1 + \pi(2, 0) = 4$, $\operatorname{code}(0, 2) = 1 + \pi(0, 4) = 15$ ve $\operatorname{code}(1, 0, 2) = 1 + \pi(1, 15) = 1 + T(16) + 15 = 152$.
2. @chk:rgm-coding cevabındaki gibi $3$, $(0, 0)$'ın ve $5$, $(1, 0)$'ın kodudur. $20$ için: $19 = T(5) + 4 = \pi(1, 4)$ ve $4$, $(2)$'nin kodudur, bu yüzden $20$, $(1, 2)$'nin kodudur.
3. $k$ uzunluğunda bir dizinin kodu $p_1, \dots, p_k$ ile bölünür ve başka hiçbir asalla bölünmez. $10 = 2 \cdot 5$ sayısı $p_3 = 5$ ile bölünür ama $p_2 = 3$ ile bölünmez.
:::

::: solution exr:rgm-squares
$x$ sayısı ancak ve ancak $y \cdot y = x$ olacak biçimde bir $y \le x$ varsa tam karedir, çünkü her $y$ için $y \le y^2$. Bir makro program bir yazmaca $y = 0$ koyar ve şunu yineler: Mult çağrısıyla $w = y \cdot y$ hesaplanır. $w = x$ ise $1$ ile durulur. $y = x$ ise $0$ ile durulur. Aksi hâlde $y$'ye $1$ eklenir. $w = x$ testi ancak ve ancak $(w \mathbin{\dot -} x) + (x \mathbin{\dot -} w) = 0$ ise sağlanır. Bu toplam Monus ve Add çağrılarıyla hesaplanır ve $\mathrm{dec}$ ile test edilir. Döngü en çok $x + 1$ kez çalışır ve Mult, Monus ve Add tam olduğundan her çağrı durur. Bu yüzden program her girdide $\chi(x)$ ile durur; burada $\chi$, karelerin gösterge fonksiyonudur.
:::

::: solution exr:rgm-halts-even
@sec:rgm-decidable kısmındaki HaltsIfEven programı her turda $R_1$'den $2$ alır, 1. komutta $R_1$ $0$ ise durur ve 2. komutta $R_1$ biterse $5\ \mathrm{dec}(2, 5)$ döngüsüne atlar. $3$'ün katları için:
$$ 1\ \mathrm{dec}(1, 5), \quad 2\ \mathrm{dec}(1, 6), \quad 3\ \mathrm{dec}(1, 6), \quad 4\ \mathrm{dec}(2, 1), \quad 5\ \mathrm{halt}, \quad 6\ \mathrm{dec}(2, 6). $$
Her tur $R_1$'den $3$ alır. Bir turun başında $R_1$ $0$ ise çalışma durur. Tur içinde $R_1$ biterse, yani $x$ $3$'ün katı değilse, 6. komutta sonsuza kadar döner.
:::

::: solution exr:rgm-bounded
1. Çalışmanın durma konfigürasyonu olmayan bir konfigürasyonunda $\ell \in \{ 1, \dots, n \}$ ve yazmaçlar $\{ 0, \dots, B \}$ içindedir, bu yüzden en çok $N = n(B + 1)^{m + 1}$ tane vardır. $c_0, \dots, c_N$'nin hiçbiri durma konfigürasyonu değilse bu $N + 1$ konfigürasyon en çok $N$ değer alır ve aralarından ikisi birbirine eşittir.
2. $\mathrm{inc}$ olmadan hiçbir yazmaç başlangıçtaki değerini aşmaz, bu yüzden 1. madde $B$ en büyük girdi olacak biçimde uygulanır.
3. Girdi $0$ iken $1\ \mathrm{inc}(0)$, $2\ \mathrm{dec}(1, 1)$ programı: 2. komut her zaman 1'e atlar ve $R_0$ her iki adımda $1$ artar. Yani çalışma hiç durmaz ve hiçbir iki konfigürasyon eşit olmaz. $x, 0$ üzerinde Div başka bir örnektir.
:::

::: solution exr:rgm-padding
$P = P_e$ programının $n$ komutu olsun. $k \notin \{ 1, \dots, n \}$ olan her $\mathrm{dec}(r, k)$ atlamasını $\mathrm{dec}(r, n + 1)$ yapın ve sona $j = 0, 1, 2, \dots$ için $j + 1$ tane $\mathrm{halt}$ komutu ekleyin. Her yeni program, tek bir değişiklik dışında, yazmaçlar üzerinde adım adım $P$ ile aynı çalışmayı yapar. $P$ aralık dışına atlayarak ya da $n$. komutun ötesine geçerek durduğunda yeni program $\mathrm{halt}$ olan $n + 1$. komuta gelir. Yani $\varphi_e$'yi hesaplar. Farklı $j$ için programların uzunlukları farklıdır, bu yüzden @prop:rgm-numbering gereğince numaraları farklıdır.
:::

::: solution exr:rgm-pairing-proof
$\pi$ programı için: 1. ve 2. satırlar $R_0 = n$ ve $R_3 = d = m + n$ verir. İddia: çalışma 3. satıra $R_3 = j$ ile her geldiğinde $R_0 = n + T(d) - T(j)$ olur. Bu $j = d$ için geçerlidir. 3. satır $j$ ekler ve $j \ge 1$ iken $n + T(d) - T(j - 1)$ verir. $j \ge 1$ ise 4. satır $R_3$'ü $j - 1$'e düşürür, 5. satır 3. satıra döner ve iddia $j - 1$ için geçerlidir. $j = 0$ ise 3. satır $0$ ekler ve 4. satır 6. satıra atlar. O zaman $R_0 = n + T(d) - T(0) = \pi(m, n)$. Çalışma $d$ tur sonra $j = 0$'a ulaşır, yani durur.

UnpairFst için iddia: $i \le z$ olmak üzere 1'den 8'e kadar olan komutların $i$ turundan sonra çalışma 1. komuttadır ve $R_1 = z - i$, $(R_0, R_2) = (\pi_1(i), \pi_2(i))$ ve $R_3 = 0$ olur. Bu, $\pi(0, 0) = 0$ olduğundan $i = 0$ için geçerlidir. $i + 1$. turda 1. komut $R_1$'i azaltır. $R_0 = m > 0$ ise 2'den 4'e kadar olan komutlar $(m - 1, n + 1)$ verir. $R_0 = 0$ ise 2. komut 5'e atlar ve bu $R_2 = n + 1$ verir. 6'dan 8'e kadar olan komutlar $R_2$'yi $R_0$'a taşır ve $R_2 = 0$ iken 1'e atlar, bu da $(n + 1, 0)$ verir. İki durumda da yeni ikili, $\operatorname{next}(\pi_1(i), \pi_2(i))$ yani $i + 1$ numaralı ikilidir. $z$ turdan sonra 1. komut $R_1 = 0$ bulur ve 9'a atlar.
:::

::: solution exr:rgm-sequence-proof
Birinci ve ikinci maddeler metinde ispatlanmıştır. Üçüncü madde için, $z$ $R_1$'de ve $i$ $R_2$'de olmak üzere $\operatorname{entry}$ programı şudur:
$$ \begin{array}{llcll} 1 & \mathrm{dec}(1, 8) & \quad & 5 & R_1 \leftarrow \mathrm{UnpairSnd}(R_1) \\ 2 & \mathrm{dec}(2, 8) & & 6 & \mathrm{goto}\ 1 \\ 3 & \mathrm{dec}(2, 7) & & 7 & R_0 \leftarrow \mathrm{UnpairFst}(R_1) \\ 4 & \mathrm{inc}(2) & & 8 & \mathrm{halt} \end{array} $$
İddia: çalışma 1. satıra her geldiğinde, bir $j \ge 1$ için $R_1$, $(a_j, \dots, a_k)$ dizisinin kodunu tutar, $R_2 = i - j + 1$ ve $R_0 = 0$ olur. $R_1 = 0$ ise dizi $i$. terimden önce bitmiştir ve 1. satır $0$ ile durur. Aksi hâlde 1. satır $R_1$ içinde $\pi(a_j, \operatorname{code}(a_{j + 1}, \dots))$ bırakır. $R_2 = 0$ ise, ki bu yalnızca $i = 0$ iken olur, 2. satır $0$ ile durur. $R_2 = 1$ ise, yani $j = i$, 3. satır $a_j = a_i$ değerini $R_0$'a koyan 7'ye atlar. $R_2 \ge 2$ ise 2'den 4'e kadar olan satırlar $R_2$'yi bir azaltır ve 5. satır $R_1$'i $(a_{j + 1}, \dots, a_k)$ dizisinin koduyla değiştirir, yani iddia $j + 1$ için geçerlidir. Her tur $R_1$'i azaltır, çünkü $\pi_2(z - 1) < z$, bu yüzden çalışma durur.
:::

::: solution exr:rgm-closure-proof
Tümleyen için
$$ 1\ R_{k + 1} \leftarrow P_A(R_1, \dots, R_k), \quad 2\ \mathrm{dec}(k + 1, 4), \quad 3\ \mathrm{halt}, \quad 4\ \mathrm{inc}(0), \quad 5\ \mathrm{halt} $$
makro programı, $\chi_A(x) = 1$ iken $0$ ile ve $\chi_A(x) = 0$ iken $1$ ile durur. Kesişim için $P_A$'yı çağırın ve değer $0$ ise $R_0 = 0$ ile son $\mathrm{halt}$'a atlayın. Sonra aynısını $P_B$ ile yapın. Sonra $\mathrm{inc}(0)$ uygulayın ve durun. Birleşim için, iki çağrıdan biri $1$ verir vermez $1$ ile durun, hiçbiri vermezse $0$ ile durun.

Sınırlı arama için, $x$ $R_1$'de iken $R_2$'ye $y = 0$ koyun ve şunu yineleyin. $P_A$'yı $R_1, R_2$ üzerinde çağırın. Değer $1$ ise $1$ ile durun. $R_2 = R_1$ ise $0$ ile durun. Aksi hâlde $R_2$'ye $1$ ekleyin. $R_2 = R_1$ testi @exr:rgm-squares alıştırmasındaki gibi yapılır. Döngü en çok $x + 1$ kez çalışır ve her çağrı durur.
:::

::: solution exr:rgm-nth-prime
Paketteki NthPrime makro programı şudur:
$$ 1\ \mathrm{dec}(1, 6), \quad 2\ \mathrm{inc}(2), \quad 3\ R_3 \leftarrow \mathrm{IsPrime}(R_2), \quad 4\ \mathrm{dec}(3, 2), \quad 5\ \mathrm{goto}\ 1, \quad 6\ \mathrm{copy}(2, 0), \quad 7\ \mathrm{halt}. $$
$R_2$ adayları $1, 2, 3, \dots$ boyunca gezer ve $R_1$ bulunması gereken asalları geriye doğru sayar. 2'den 4'e kadar olan satırlar, aday asal olana dek bir sonraki adaya geçer. Sonra 5. satır, asalı sayan 1. satıra döner. $R_1$ $0$ olduğunda bulunan son asal $R_2$'dedir ve 6. satır onu $R_0$'a kopyalar. $n = 0$ için 1. satır hemen 6'ya atlar ve $0$ verir. İki asal arasındaki arama biter, çünkü sonsuz sayıda asal vardır (Öklid teoremi), bu yüzden çalışma her girdide durur. Açılımın $131$ komutu vardır ve $5$ üzerinde $6283$ adım sonra $11$ ile durur.
:::

::: solution exr:rgm-search
$F$, $f$'yi hesaplasın.
$$ 1\ R_3 \leftarrow F(R_1, R_2), \quad 2\ \mathrm{dec}(3, 5), \quad 3\ \mathrm{inc}(2), \quad 4\ \mathrm{goto}\ 1, \quad 5\ \mathrm{copy}(2, 0), \quad 6\ \mathrm{halt} $$
makro programı $R_2$ içinde $y = 0, 1, 2, \dots$ değerlerini dener. $f$ tam olduğundan her çağrı durur. Bir $y$ için $f(x, y) = 0$ ise çalışma, böyle en küçük $y$ ile ve $y$ $R_0$'da olacak biçimde durur. Böyle bir $y$ yoksa sonsuza kadar çalışır ve $g(x)$ tanımsızdır. Yani program $g$'yi hesaplar.

$f(x, y) = 1$ için $g$ boş fonksiyondur. Hesaplanabilir olan $f(x, y) = (x + 1) \mathbin{\dot -} (y + 1)^2$ için, ancak ve ancak $(y + 1)^2 > x$ ise $f(x, y) = 0$ olur ve böyle en küçük $y$, $\lfloor \sqrt{x} \rfloor$'dir.
:::

::: solution exr:rgm-lambek
1. Lambek'in abaküsünün, sınırsız sayıda sayaç tutan gözleri vardır. İki işlemi, bir göze sayaç eklemek ve bir gözden sayaç almaktır; göz boşsa ikinci bir çıkış vardır. Bunlar $\mathrm{inc}$ ve $\mathrm{dec}$'tir. Diyagramın çıkışı $\mathrm{halt}$ işini görür.
2. Mult diyagramı @fig:rgm-flowchart içindeki resimdir. Her $\mathrm{inc}$ ve $\mathrm{dec}$ için bir düğüm vardır ve “git” için düğüm yoktur: bir diyagramda ok her yere gidebilir, bu yüzden $z$ yazmacına gerek yoktur.
3. Lambek, bileşke fonksiyonların diyagramlarını yeni gözlerle birleştirerek kurar ve @prop:rgm-macro önermesindeki çağrının yaptığı gibi önce argümanları kopyalar. Özyineleme ve arama, @exr:rgm-nth-prime ve @exr:rgm-search alıştırmalarındaki gibi, diyagramda döngülerdir.
:::

::: solution exr:rgm-shepherdson
1. Bizimkine en yakın komutlar bir yazmaca $1$ eklemek, bir yazmaçtan $1$ çıkarmak ve bir yazmaç boşken atlamaktır. Bizimkiler onlarınkinin, onlarınkiler de bizimkilerin makrolarıdır. Hiçbir şeyi değiştirmeden, yazmaç boşsa atlamak, $\mathrm{dec}(r, k)$ ile ve çıkarma yapılan dalda onu izleyen $\mathrm{inc}(r)$ ile elde edilir. $\mathrm{dec}(r, k)$ ise bir test ve ardından bir çıkarmadır.
2. Onların daha büyük kümelerinde silme ve kopyalama komutları vardır ve bunların her birinin küçük kümenin bir bloğu olduğunu gösterirler, tıpkı @alg:rgm-expand algoritmasının clear ve copy için yaptığı gibi. Onların alt programları @prop:rgm-macro önermesindeki çağrılardır.
3. Makinelerinin hesapladığı fonksiyonların tam olarak kısmi özyinelemeli fonksiyonlar olduğunu ispatlarlar: her kısmi özyinelemeli fonksiyonu, bileşke, özyineleme ve arama için programlar kurarak, yalnızca onları da çalışmaları kodlayarak. Bölüm 4, yazmaç makineleri için iki yönü de ispatlar.
:::

::: solution exr:rgm-compute
1. `TestStatedRuns` testi, metnin belirttiği her adım sayısını ve her değeri kontrol eder. Bunlar arasında $3, 2$ üzerinde $17$ adımda Add, $3, 4$ üzerinde $94$ adımda Mult, $5, 2$ üzerinde $17$ adımda Monus, $17, 5$ üzerinde $124$ adımda Div, $17, 5$ üzerinde $138$ adımda Rem ve diğerleri vardır.
2. `TestPrograms` testi, $x, y \le 12$ için $x(7y + 3) + 1$ değerini kontrol eder. $12$ yerine $20$ sınırıyla da kontrol geçer.
3. Bunlar $P_2 = \mathrm{inc}(0)$, $P_5 = \mathrm{inc}(0), \mathrm{halt}$, $P_{14} = \mathrm{inc}(0), \mathrm{halt}, \mathrm{halt}$ ve $P_{18} = \mathrm{inc}(1), \mathrm{inc}(0)$'dır.
:::

::: solution exr:rgm-lean
Mathlib'in eşleme fonksiyonu Szudzik'inkidir: $a < b$ iken $\mathtt{pair}(a, b) = b^2 + a$, aksi hâlde $a^2 + a + b$. Yani `Nat.pair 3 5 = 25 + 3 = 28` ve `decide` bunu hesaplar. `Nat.unpair_pair`, ayırmanın eşlemeyi geri aldığını söyler, bu da birebirliği verir. `Nat.pair_unpair` her sayının bir ikili olduğunu söyler, bu da örtenliği verir. Dosya Mathlib ile kontrol edilmiştir.

```lean
import Mathlib

example : Nat.pair 3 5 = 28 := by decide

example : Nat.unpair (Nat.pair 3 5) = (3, 5) := Nat.unpair_pair 3 5

theorem pair_bijective : Function.Bijective (fun p : ℕ × ℕ => Nat.pair p.1 p.2) := by
  constructor
  · rintro ⟨a, b⟩ ⟨c, d⟩ h
    have := congrArg Nat.unpair h
    simpa [Nat.unpair_pair] using this
  · intro z
    exact ⟨Nat.unpair z, Nat.pair_unpair z⟩
```
:::
