---
title: "Dirichlet karakterleri"
source: content/N8-fourier-analysis/09-finite-abelian-groups/04-fagr-dirichlet.md
source_hash: "2d5b1686"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Son basamağı $7$ olan sonsuz sayıda asal var mıdır? Dirichlet'nin, bütün asallar üzerinden bir toplamdan, bir kalan sınıfındaki asalları seçmenin bir yoluna gereksinimi vardı.

$q \ge 1$ olsun. $q$ modülünde $\gcd(a, q) = 1$ olan $a$ sınıfları, çarpma altında $(\mathbb{Z}/q\mathbb{Z})^\times$ grubunu oluşturur. Bu grubun $\varphi(q)$ elemanı vardır (@def:euler-phi). $q = 1$ için bu, tek elemanlı gruptur.

::: definition def:fagr-dirichlet-character (Dirichlet karakteri)
$\chi$, $(\mathbb{Z}/q\mathbb{Z})^\times$'nin bir karakteri olsun. $\mathbb{Z}$ üzerinde, yine $\chi$ diye yazılan
$$ \chi(n) = \begin{cases} \chi(n \bmod q) & \text{eğer } \gcd(n, q) = 1 , \\ 0 & \text{diğer durumlarda} \end{cases} $$ {#eq:fagr-dirichlet-character}
fonksiyonuna $q$ modülünde bir **Dirichlet karakteri** (Dirichlet character) denir.
:::

::: lean def:fagr-dirichlet-character
:::

Bir [[dirichlet-character|Dirichlet karakterinin]] periyodu $q$'dur ve bütün $m, n$ tam sayıları için $\chi(mn) = \chi(m)\chi(n)$ olur: bunlardan birinin $q$ ile $1$'den büyük ortak bir çarpanı varsa $mn$'nin de vardır ve iki taraf da $0$'dır. @eq:fagr-dual-size gereğince $q$ modülünde $\varphi(q)$ tane Dirichlet karakteri vardır. Aşikâr karakterden gelen, $\chi_0$'dır. Değeri, $\gcd(n, q) = 1$ olan $n$'lerde $1$, öbürlerinde $0$'dır.

::: example ex:fagr-mod-five (5 modülündeki karakterler)
$2$'nin $5$ modülündeki kuvvetleri $2^0 = 1$, $2^1 = 2$, $2^2 = 4$, $2^3 = 3$ ve yeniden $2^4 = 1$'dir. Demek ki $m \mapsto 2^m$, $\mathbb{Z}/4\mathbb{Z}$'den $(\mathbb{Z}/5\mathbb{Z})^\times$'ye bir izomorfizmadır. @prop:fagr-cyclic-characters gereğince karakterler $k = 0, 1, 2, 3$ için $\chi_k(2^m) = i^{km}$ ile verilir:

| $n \bmod 5$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- |
| $\chi_0(n)$ | $0$ | $1$ | $1$ | $1$ | $1$ |
| $\chi_1(n)$ | $0$ | $1$ | $i$ | $-i$ | $-1$ |
| $\chi_2(n)$ | $0$ | $1$ | $-1$ | $-1$ | $1$ |
| $\chi_3(n)$ | $0$ | $1$ | $-i$ | $i$ | $-1$ |

$\chi_2$ karakterinin değeri $1$ ve $4$ karelerinde $1$, $2$ ve $3$'te $-1$'dir. @fig:fagr-dirichlet iki periyodu gösteriyor.
:::

::: figure fig:fagr-dirichlet {fig=n8-fagr-dirichlet width=0.9}
$n = 0, \dots, 9$ için $5$ modülündeki dört Dirichlet karakteri; bunlar, kuvvetleri $(\mathbb{Z}/5\mathbb{Z})^\times$'nin bütün elemanları olan $2$ üretecinden kurulmuştur. Eşit değerlerin rengi aynıdır ve $5$'in katlarındaki değerler $0$'dır. Desen beş sütundan sonra yinelenir.
:::

::: proposition prop:fagr-progression (Karakterlerin bir doğrusal bileşimi olarak bir kalan sınıfı)
$\gcd(a, q) = 1$ olsun. Her $n$ tam sayısı için şu geçerlidir:
$$ \frac{1}{\varphi(q)} \sum_{\chi} \overline{\chi(a)} \, \chi(n) = \begin{cases} 1 & \text{eğer } n \equiv a \pmod q , \\ 0 & \text{diğer durumlarda,} \end{cases} $$ {#eq:fagr-progression}
burada $\chi$, $q$ modülündeki $\varphi(q)$ Dirichlet karakterinin hepsini dolaşır.
:::

::: proof
$\gcd(n, q) = 1$ ise bu, $G = (\mathbb{Z}/q\mathbb{Z})^\times$ grubu üzerinde, $a$ ve $n$'nin sınıfları için @eq:fagr-dual-orthogonality eşitliğidir. $\gcd(n, q) > 1$ ise bütün $\chi(n)$'ler $0$'dır ve $\gcd(a, q) = 1$ olduğundan $n \equiv a$ olanaksızdır.
:::

::: lean prop:fagr-progression
:::

$q = 5$ ve $a = 2$ için $\overline{\chi_k(2)}$ değerleri $1, -i, -1, i$'dir. $n = 2$'de toplam $\frac14(1 + 1 + 1 + 1) = 1$, $n = 3$'te $\frac14(1 - 1 + 1 - 1) = 0$'dır.

## Aritmetik dizilerdeki asallar

Dirichlet teoremi, $\gcd(a, q) = 1$ için sonsuz sayıda $p \equiv a \pmod q$ asalı bulunduğunu söyler [@dirichlet1837]. Karakterlerin buraya nasıl girdiğini anlatıyor ve zor adımı açık bırakıyoruz. Gerçek $s > 1$ için asallar üzerinden $\sum_p p^{-s}$ serisi yakınsar. @eq:fagr-progression eşitliğini $n = p$'de $p^{-s}$ ile çarpın ve bütün asallar üzerinden toplayın. Bütün seriler mutlak yakınsar, dolayısıyla şu geçerlidir:
$$ \sum_{p \equiv a \, (q)} \frac{1}{p^s} = \frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \sum_p \frac{\chi(p)}{p^s} . $$ {#eq:fagr-prime-sum}
$\chi_0$'lı terim $\frac{1}{\varphi(q)} \sum_{p \nmid q} p^{-s}$'dir. Euler'in bir teoremi gereğince $\sum_p \frac1p$ ıraksadığından bu terim $s \to 1$ iken sonsuza ıraksar. Bütün öbür terimler sınırlı kalırsa sol taraf da sonsuza ıraksar ve o zaman yalnızca sonlu sayıda terimi olamaz.

$\chi \ne \chi_0$ için Dirichlet içteki toplamı şunun logaritmasıyla karşılaştırdı:
$$ L(s, \chi) = \sum_{n=1}^\infty \frac{\chi(n)}{n^s} . $$ {#eq:fagr-l-series}
Ortogonallik gereğince $\chi$'nin bir periyottaki değerlerinin toplamı $0$'dır. Demek ki $\chi(n)$'nin kısmi toplamları sınırlıdır ve kısmi toplama gereğince seri bütün $s > 0$ için sürekli bir fonksiyona yakınsar. @eq:fagr-prime-sum içindeki asallar üzerinden toplamın, $L(s, \chi)$'nin bir logaritmasından farkı sınırlıdır. Demek ki bu toplam, şu koşulla, $s \to 1$ iken sınırlı kalır:
$$ L(1, \chi) \ne 0 \quad \text{şu karakterlerin her biri için: } \chi \ne \chi_0 . $$ {#eq:fagr-nonvanishing}
Zor adım budur. $5$ modülündeki $\chi_2$ karakteri için değer $1 - \frac12 - \frac13 + \frac14 + \cdots = 0.4304\ldots$'tür. Temel sayılar teorisi üzerine olan T1 cildi, teoremin $a = 1$ durumunu karakterler olmadan ispatlar; @eq:fagr-nonvanishing ispatının yeri ise analitik sayılar teorisi üzerine olan T3 cildidir.

$1000$'e kadar olan $168$ asal, $5$'in kendisi ile $5$ modülündeki $1, 2, 3, 4$ sınıflarındaki $40$, $47$, $42$, $38$ asaldır. $10^6$'ya kadar dört sayı $19\,617$, $19\,622$, $19\,665$ ve $19\,593$'tür, dolayısıyla sınıflar neredeyse eşit pay alır. Son basamağın $7$ olması için $q = 10$ ve $a = 7$ alın.

::: check chk:fagr-dirichlet
1. $12$ modülünde kaç Dirichlet karakteri vardır?
2. $\chi_1$, tablodaki, $5$ modülündeki karakter olmak üzere, hangi $n$'ler için $\chi_1(n) = -1$'dir?
3. $\gcd(a, q) > 1$ ve $n = a$ olduğunda @eq:fagr-progression neden geçersizdir?
:::
