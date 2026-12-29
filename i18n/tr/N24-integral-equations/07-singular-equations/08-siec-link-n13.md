---
title: "Bağlantı: komütatörler ve psödodiferansiyel operatörler"
source: content/N24-integral-equations/07-singular-equations/08-siec-link-n13.md
source_hash: "fe7ca378"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bölümü N13'ün harmonik analiziyle birleştirir. Sonraki hiçbir şey buna bağlı değildir.

## Sembol {#sec:siec-link-symbol link=N13}

Doğru üzerinde $S = iH$'dir (@prop:plem-line) ve Fourier tarafında $S$, $\operatorname{sgn} \xi$ ile çarpmadır. Demek ki $A = aI + bS$ operatörü $e^{i\xi x}$ fonksiyonunu, en azından biçimsel olarak, $(a(x) + b(x) \operatorname{sgn} \xi) \, e^{i\xi x}$'e götürür. Şu fonksiyon
$$ m_A(x, \xi) = a(x) + b(x) \operatorname{sgn} \xi $$ {#eq:siec-symbol}
$A$'nın *sembol*üdür. $\xi \to +\infty$ için $a + b$, $\xi \to -\infty$ için $a - b$'dir. @thm:siec-fredholm teoremindeki $a^2 \ne b^2$ koşulu, sembolün sıfırı olmadığını söyler. Düzenlileştiricinin sembolü şudur:
$$ m_B(x, \xi) = \frac{a(x) - b(x) \operatorname{sgn} \xi}{a(x)^2 - b(x)^2} = \frac{1}{m_A(x, \xi)} . $$ {#eq:siec-symbol-inverse}
Demek ki @sec:siec-regularizer kısmının kuralı kısadır: sembole bölün ve kompakt bir operatör farkıyla tersi elde edin.

Çember üzerinde kuralın neden işe yaradığını görebiliriz. @eq:plem-circle gereğince $n \ge 0$ için $m_A(s, n) = a + b$ ve $n < 0$ için $a - b$ ile $A e^{ins} = m_A(s, n) \, e^{ins}$'dir. $a$ ve $b$, derecesi en çok $d$ olan trigonometrik polinomlar ve $B_0 = aI - bS$ olsun. $n \ge d$ ise $A e^{ins}$ fonksiyonu yalnızca, $|j| \le d$ olan $n + j \ge 0$ frekanslarını içerir. $S$ bunların hepsi üzerinde 1 gibi etki eder. $n < -d$ ise $-1$ gibi etki eder. İki durumda da
$$ B_0 A \, e^{ins} = (a^2 - b^2) \, e^{ins} . $$ {#eq:siec-symbol-product}
Demek ki $B_0A$'nın $(a^2 - b^2)I$'dan farkı yalnızca, $-d \le n < d$ olan sonlu sayıda $e^{ins}$ fonksiyonu üzerindedir. Farkın rankı sonludur.

$n$'ye göre belli bir düzgünlüğü olan pürüzsüz bir $m$ fonksiyonuyla $\varphi \mapsto \sum_n m(s, n) \hat\varphi(n) e^{ins}$ biçimindeki bir operatöre *psödodiferansiyel operatör* denir. Türevin sembolü, $|n|$ gibi büyüyen $in$'dir ve mertebesinin 1 olduğu söylenir. $S$ operatörünün mertebesi 0'dır. Logaritmik operatörün sembolü $\frac{1}{2|n|}$, mertebesi $-1$'dir (@eq:siec-log-circle). $L$, $T$ ve $N$'nin $\frac1n$, 1 ve $-(n + 1)$ çarpanları, aralık için aynı mertebeleri gösterir.

## Hangi komütatörler kompakttır? {#sec:siec-link-commutators link=N13}

@thm:siec-fredholm teoreminin ispatı $a$ ve $b$'nin sürekliliğini yalnızca bir yerde kullanır: komütatörler kompakt olmalıdır. Doğru üzerinde bunun kesin koşulu N13'tedir. Orada $[a, S] = i[a, H]$, $a$ [[commutator-with-function|fonksiyonuyla komütatör]]dür. Önce, desteği sınırlı olan sınırlı fonksiyonlar için tanımlanır.

::: theorem thm:siec-link-commutator (Doğru üzerinde komütatörler, yalnızca ifade) {lean="none: stated, not proved here"}
$a \in L^1_{\mathrm{loc}}(\mathbb{R})$ olsun.

1. $[a, S]$, ancak ve ancak $a \in \mathrm{BMO}(\mathbb{R})$ ise $L^2(\mathbb{R})$ üzerinde sınırlıdır.
2. $[a, S]$, ancak ve ancak $a \in \mathrm{VMO}(\mathbb{R})$ ise, yani $a$, $C_c^\infty(\mathbb{R})$'nin $\mathrm{BMO}(\mathbb{R})$'deki kapanışındaysa, $L^2(\mathbb{R})$ üzerinde kompakttır.
:::

Onu burada ispatlamıyoruz. Madde 1, @thm:hbm-commutator ve @prop:hbm-commutator-converse sonuçlarıdır ve 2. maddedeki yeter koşul @cor:hbm-compact sonucudur. BMO için sınır Coifman, Rochberg ve Weiss'a [@coifmanrochbergweiss1976], 2. maddedeki karşıt ise Uchiyama'ya aittir [@uchiyama1978].

[[bmo-space|Sınırlı ortalama salınım]]lı fonksiyonların BMO uzayı, sınırlı olmayan $\log|x|$'i içerir. [[vmo-space|Sıfıra giden ortalama salınım]]lı fonksiyonların VMO uzayı, sıçraması olan hiçbir fonksiyonu içermez, ama sürekli olmayan bazı sınırlı fonksiyonları içerir.

::: example ex:siec-link-vmo (Limiti olmayan bir katsayı)
$|x| < \frac1e$ için $f(x) = \log\log\frac{1}{|x|}$, başka yerde $f(x) = 0$ olsun ve $b = \sin f$ olsun. $x \to 0$ iken $b$ fonksiyonu $-1$ ile 1 arasındaki bütün değerleri tekrar tekrar alır. Demek ki $b$ sınırlıdır ve $b(0)$'ın hiçbir değişikliği onu sürekli yapmaz.

Ama $b \in \mathrm{VMO}(\mathbb{R})$'dir. $f_N = \min(f, N)$ olsun. O zaman $\sin f_N$ süreklidir ve desteği kompakttır, dolayısıyla $\mathrm{VMO}(\mathbb{R})$'dedir. $\sin f - \sin f_N$ farkı $\log\frac{1}{|x|}$'in bir fonksiyonudur. Bu fonksiyon $e^N$'ye kadar 0'dır ve sonra eğimi en çok $e^{-N}$'dir. @eq:hbm-lipschitz gereğince BMO'daki yarı normu en çok $2e^{-N} \lVert \log|x| \rVert_{\mathrm{BMO}}$'dur ve bu 0'a yakınsar.

Demek ki $[b, S]$, $L^2(\mathbb{R})$ üzerinde kompakttır. $A = 2I + bS$ ve $B_0 = 2I - bS$ olsun. $4 - b^2$ fonksiyonu en az 3'tür ve @thm:siec-fredholm teoreminin ispatındaki hesaplar, $B_0A - (4 - b^2)I$ ve $AB_0 - (4 - b^2)I$'nın kompakt olduğunu gösterir. $e = \frac{1}{4 - b^2}$ ile $eB_0A - I$ ve $AB_0e - I$ operatörleri kompakttır. Buradan $A$ bir Fredholm operatörüdür.
:::

::: pitfall pit:siec-link-vmo (VMO'nun iki tanımı)
Bazı kitaplar ve [@sarason1975] makalesi VMO adını daha büyük bir uzay için kullanır. Yalnızca, ortalama salınımın kısa aralıklar üzerinde küçük olmasını isterler. Doğru üzerinde bu yetmez: $\sin x$ daha büyük uzaydadır ve N13, @cor:hbm-compact sonucundan sonra $[\sin x, H]$'nin kompakt olmadığını gösterir.
:::

Sınırlı bir $a$ fonksiyonunun bir sıçraması varsa ortalama salınımı, sıçramanın çevresindeki kısa aralıklar üzerinde 0'a yakınsamaz. Demek ki $[a, S]$ sınırlıdır, ama kompakt değildir ve @thm:siec-fredholm teoreminin ispatı böyle katsayılar için işlemez.
