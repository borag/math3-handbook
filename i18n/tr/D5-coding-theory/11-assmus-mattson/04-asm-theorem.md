---
title: "Assmus-Mattson teoremi"
source: content/D5-coding-theory/11-assmus-mattson/04-asm-theorem.md
source_hash: "689df067"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$C$, $k \ge 1$ olan bir $[n, k, d]_q$ kodu ve $T$, $t$ konumlu bir küme olsun. Ağırlığı $w$ olan ve $T$'nin tamamında sıfırdan farklı olan kod kelimelerinin sayısı ne zaman bütün $T$'ler için aynıdır?

## Her küme için iki kod

Kısım 3.3'ün iki işlemini $T$ kümesine genişletiyoruz. $C^T$ delinmiş kod olsun: $C$'nin, $T$'deki harfleri silinmiş bütün kod kelimeleri. $D_T$ kısaltılmış dual olsun: $C^{\perp}$'in $T$ üzerinde 0 olan bütün kelimeleri, bu sıfırlar silinmiş olarak. İkisinin de uzunluğu $n - t$'dir (@fig:asm-shorten).

::: figure fig:asm-shorten {fig=d5-asm-shorten width=1}
$T = \{1, 2\}$ için $[7, 4, 3]$ kodu ve dual kodu. Sol: 16 kod kelimesi. Gri sütunlar olmadan $C^T$'yi oluştururlar. Sağ: dual kodun 8 kelimesi. $T$ üzerinde 0 olan ikisi, silmeden sonra $D_T$'yi oluşturur; öteki satırlar gridir.
:::

$x \in \mathbb{F}_q^{n-t}$ için $x_0$, $T$'nin dışında $x$'in harflerini, $T$ üzerinde 0 içeren, uzunluğu $n$ olan kelime olsun. $x$'in, $c$'nin delinmiş kelimesiyle iç çarpımı $x_0 \cdot c$'dir. Bu, ancak ve ancak $x_0 \in C^{\perp}$ ise, yani $x \in D_T$ ise, bütün $c \in C$ için 0'dır. Demek ki
$$ (C^T)^{\perp} = D_T . $$ {#eq:asm-puncture-dual}

## Teorem

::: theorem thm:asm-assmus-mattson (Assmus-Mattson teoremi) {lean="none: needs the identities of MacWilliams for shortened codes and the solution of a Vandermonde system; the proof is long"}
$C$, $k \ge 1$ olan bir $[n, k, d]_q$ kodu ve $1 \le t < d$ olsun. $s$, $C^{\perp}$'in sıfırdan farklı ve en çok $n - t$ olan farklı ağırlıklarının sayısı olsun. $s \le d - t$ olduğunu varsayın.

1. Her $w \ge 1$ için, $C$'nin ağırlığı $w$ olan ve $T$'nin tamamında sıfırdan farklı olan kod kelimelerinin sayısı, $t$ konumlu bütün $T$ kümeleri için aynıdır.
2. $1 \le w \le n - t$ için aynısı $C^{\perp}$'in ağırlığı $w$ olan kelimeleri için geçerlidir.

$q = 2$ olsun. O zaman $C$'nin sıfırdan farklı her $w$ ağırlığı için ve $C^{\perp}$'in $t \le w \le n - t$ olan her $w$ ağırlığı için, ağırlığı $w$ olan kelimelerin destekleri bir $t$-tasarımı oluşturur.
:::

Buna **Assmus-Mattson teoremi** (Assmus-Mattson theorem) denir [@assmusmattson1969]; teorem yalnızca $d$'yi ve $C^{\perp}$'in ağırlıklarının listesini gerektirir. İspat önce $D_T$'nin, sonra $C^T$'nin ağırlıklarını bulur.

::: proof
*Adım 1: büyüklük ve uzaklık.* $T$, $t$ konumlu bir küme olsun. $T$'nin dışında 0 olan bir kod kelimesinin ağırlığı en çok $t < d$'dir, dolayısıyla o 0'dır. Demek ki $T$ üzerinde delme $C$'de birebirdir ve $C^T$'nin $q^k$ kelimesi vardır. $C^T$'nin sıfırdan farklı her kelimesinin ağırlığı en az $d - t$'dir, çünkü sıfırdan farklı en çok $t$ harf silinir. @eq:asm-puncture-dual ve @thm:lcod-dual-dimension gereğince $|D_T| = q^{n-t-k}$'dir.

*Adım 2: $D_T$'nin ağırlıkları.* $w_1, \dots, w_s$, $C^{\perp}$'in sıfırdan farklı ve en çok $n - t$ olan ağırlıkları, $x_i$ de $D_T$'nin ağırlığı $w_i$ olan kelimelerinin sayısı olsun. Sıfırdan farklı öteki ağırlıklar, uzunluğu $n - t$ olan $D_T$'de ortaya çıkmaz. @prop:macw-pless önermesini $r = 0, \dots, s - 1$ için $D_T$ koduna uygulayın. Bu kodun duali olan $C^T$'nin ağırlığı $1, \dots, d - t - 1$ olan kelimesi yoktur ve $r \le s - 1 \le d - t - 1$'dir. Demek ki sağ tarafta yalnızca $j = 0$ terimi kalır. Sıfır kelimesi sol tarafa $r = 0$ için 1, $r \ge 1$ için hiçbir şey katmaz. Şunu elde ederiz:
$$ \sum_{i=1}^{s} \binom{w_i}{r} x_i = q^{n-t-k-r} \binom{n - t}{r} (q - 1)^r - \binom{0}{r} \qquad (0 \le r \le s - 1) . $$ {#eq:asm-system}
Bunlar $s$ bilinmeyen için $s$ doğrusal denklemdir. $\binom{X}{r}$ polinomunun derecesi $r$, baş katsayısı $1/r!$'dir. Demek ki satır işlemleri $\bigl( \binom{w_i}{r} \bigr)$ matrisini $\bigl( w_i^r / r! \bigr)$ matrisine dönüştürür. @prop:rsb-vandermonde gereğince determinantı $\prod_{i<j} (w_j - w_i) / \prod_r r!$'dir ve bu 0 değildir. Demek ki denklemlerin tek bir çözümü vardır. $T$ kümesi bunlarda geçmez, dolayısıyla $x_1, \dots, x_s$ bütün $T$'ler için aynıdır.

*Adım 3: $C^{\perp}$'in kelimeleri.* $w = w_i$ alın. $C^{\perp}$'in ağırlığı $w$ olan her kelimesi için sıfır konumlarının kümesini yazın. Bu, $n - w \ge t$ olmak üzere, $n - w$ elemanlı alt kümelerin bir listesidir; bir küme birden çok kez ortaya çıkabilir. Adım 2 gereğince $t$ elemanlı her $T$ alt kümesi listenin tam olarak $x_i$ üyesinde bulunur. Demek ki @prop:asm-avoid, $\lambda = x_i$ ile listeye uygulanabilir. $T$'nin hiçbir noktasını içermeyen üyelerin sayısının bütün $T$'ler için aynı olduğunu söyler. Bu üyeler, $T$'nin tamamında sıfırdan farklı olan kelimelere aittir. Bu, madde 2'yi ispatlar. $w$, $C^{\perp}$'in bir ağırlığı değilse sayı 0'dır.

*Adım 4: $C$'nin kelimeleri.* Adım 2 gereğince $D_T$'nin ağırlık dağılımı bütün $T$'ler için aynıdır. @thm:macw-identity gereğince bu, $C^T$'nin ağırlık dağılımını belirler. Demek ki $C^T$'nin ağırlığı $m$ olan kelimelerinin $B_m$ sayısı $T$'ye bağlı değildir.

Madde 1'i $w$ üzerinde tümevarımla ispatlıyoruz. $1 \le w < d$ için kelime yoktur. $w \ge d$ olsun ve madde 1'in daha küçük bütün ağırlıklar için geçerli olduğunu varsayın. Bir $c$ kod kelimesi, ancak ve ancak $0 \le j \le t$ olan bir $j$ için ağırlığı $w - t + j$ ise ve $T$'de sıfırdan farklı tam olarak $j$ harfi varsa, $C^T$'de ağırlığı $w - t$ olan bir kelime olur. $N_j(T)$ bu kod kelimelerinin sayısı olsun. O zaman
$$ B_{w-t} = N_t(T) + \sum_{j=0}^{t-1} N_j(T) , $$ {#eq:asm-induction}
ve $N_t(T)$, madde 1'deki sayıdır. $j < t$ için $w' = w - t + j$ ağırlığı $w$'den küçüktür ve $w' \ge 1$'dir. Ağırlığı $w'$ olan kelimeler varsa $w' \ge d > t$'dir ve tümevarım varsayımı gereğince bunların destekleri, $t$ elemanlı her alt kümenin eşit sayıda ortaya çıktığı, $w'$ elemanlı alt kümelerin bir listesini oluşturur. $I \subseteq T$'nin $j$ elemanı olsun. @prop:asm-avoid gereğince $I$'yı içeren ve $T \setminus I$'nın hiçbir noktasını içermeyen desteklerin sayısı yalnızca $j$ ve $w'$'ye bağlıdır. $\binom{t}{j}$ tane $I$ kümesinin hepsi üzerinden toplam $N_j(T)$'dir. Demek ki $N_j(T)$, $T$'ye bağlı değildir ve @eq:asm-induction gereğince $N_t(T)$ de bağlı değildir.

*$q = 2$ durumu.* Şimdi farklı kelimelerin destekleri farklıdır. Ağırlığı $w \ge t$ olan bir kelime, $t$ elemanlı en az bir alt küme üzerinde sıfırdan farklıdır, dolayısıyla madde 1'deki ya da madde 2'deki ortak sayı en az 1'dir. $C$'nin $w \ge 1$ ağırlıkları için $w \ge d > t$'dir. Demek ki destekler bir $t$-tasarımı oluşturur.
:::

::: example ex:asm-hamming-am (Uzunluğu 7 ve 8 olan Hamming kodları)
$[7, 4, 3]$ kodunun dualinin sıfırdan farklı ağırlığı yalnızca 4'tür. $t = 2$ için $s = 1 = d - t$ elde ederiz, dolayısıyla ağırlığı 3, 4 ve 7 olan kelimeler, Kısım 11.3'teki gibi, 2-tasarımları verir. @fig:asm-shorten içindeki durumda @eq:asm-system sistemi bir tek denklemdir: $x_1 = 2^{7-2-4} - 1 = 1$.

$[8, 4, 4]$ genişletilmiş kodu öz-dualdir ve ağırlıkları 4 ve 8'dir. $t = 3$ için yalnızca 4 ağırlığı en çok $8 - 3$'tür, dolayısıyla yine $s = 1 = d - t$'dir. Ağırlığı 4 olan 14 kelime $\lambda = 14 \binom{4}{3} / \binom{8}{3} = 1$ ile bir 3-tasarımı verir. Bu bir $S(3, 4, 8)$ Steiner sistemidir.
:::

::: algorithm alg:asm-theorem (Teoremin en büyük t'si)
1. girdi: $k \ge 1$ olan bir $[n, k, d]_q$ kodu $C$'nin ağırlık dağılımı
2. $C^{\perp}$'in $(A'_i)$ ağırlık dağılımını @alg:macw-transform ile hesaplayın
3. $t = d - 1, d - 2, \dots, 1$ için: $s$, $1 \le w \le n - t$ ve $A'_w > 0$ olan $w$'lerin sayısı olsun; $s \le d - t$ ise $t$'yi verin ve durun
4. çıktı: 0
:::

## Daha büyük cisimler üzerinde kodlar

$q > 2$ için teorem kelimeleri sayar, ama bir tasarım destekleri sayar. Destekleri aynı olan kelimeler birbirinin katıysa bu iki sayı bir çarpan farkıyla aynıdır.

::: proposition prop:asm-qary (Daha büyük cisimler üzerindeki kodlardan tasarımlar) {lean="none: rests on thm:asm-assmus-mattson"}
$C$, $d$, $t$ ve $s \le d - t$, @thm:asm-assmus-mattson teoremindeki gibi olsun. $v_0$, şu eşitsizliği sağlayan en büyük $w \le n$ tam sayısı olsun:
$$ w - \Bigl\lfloor \frac{w + q - 2}{q - 1} \Bigr\rfloor < d . $$ {#eq:asm-v0}
O zaman $C$'nin $d \le w \le v_0$ olan her $w$ ağırlığı için, ağırlığı $w$ olan kelimelerinin destekleri bir $t$-tasarımı oluşturur. Aynısı $C^{\perp}$ için ve onun, $d$ yerine $C^{\perp}$'in en küçük uzaklığıyla @eq:asm-v0 eşitsizliğini sağlayan ve $t \le w \le n - t$ olan her $w$ ağırlığı için geçerlidir.
:::

::: proof
$m(w) = \lfloor (w + q - 2)/(q - 1) \rfloor$ sayısı, $w/(q - 1)$'in yukarı yuvarlanmışıdır. $w$ 1 arttığında $m(w)$ en çok 1 artar. Demek ki $w - m(w)$ hiçbir zaman azalmaz ve her $w \le v_0$ @eq:asm-v0 eşitsizliğini sağlar.

$c$ ve $c'$, destekleri aynı olan iki kod kelimesi, bu ortak desteğin büyüklüğü de $w$ olsun; burada $d \le w \le v_0$'dır. Destek üzerindeki $w$ tane $c_i/c'_i$ oranı en çok $q - 1$ değer alır. Demek ki bir $a$ değeri en az $m(w)$ kez ortaya çıkar. $c - ac'$ kod kelimesi bu konumlarda ve desteğin dışında 0'dır. Demek ki ağırlığı en çok $w - m(w) < d$'dir ve $c = ac'$ olur. Demek ki büyüklüğü $w$ olan her destek tam olarak $q - 1$ kelimeye aittir. Teoremin 1\. maddesindeki sayıyı $q - 1$'e bölün. Sonuç bütün $T$'ler için aynı $\lambda$ sayısıdır ve önceki gibi $\lambda \ge 1$'dir. $C^{\perp}$ için ispat aynıdır.
:::

$q = 2$ için @eq:asm-v0 eşitsizliğinin sol tarafı 0'dır, dolayısıyla $v_0 = n$.

::: check chk:asm-theorem
1. Uzunluğu 48 olan genişletilmiş karesel kalan kodu $d = 12$ ile öz-dualdir. Sıfırdan farklı ağırlıkları $12, 16, 20, 24, 28, 32, 36$ ve 48'dir. @alg:asm-theorem algoritmasının en büyük $t$'si nedir?
2. İspat $s \le d - t$'yi nerede kullanır?
3. $[12, 6, 6]_3$ kodu için $v_0$'ı hesaplayın.
:::
