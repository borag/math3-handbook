---
title: "Bağlantı: kompakt Riemann yüzeyleri"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/10-cdiv-link-g6.md
source_hash: "01dd399f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım G6 okurları içindir. Sonraki bölümler ona bağlı değildir.

## Karmaşık sayılar üzerindeki eğriler {#sec:cdiv-g6-link link=G6}

$k = \mathbb{C}$ olsun. G6 Riemann Yüzeyleri'nde aynı teorem aynı harflerle vardır (G6, @thm:rroc-riemann-roch). Orada $X$ bir kompakt Riemann yüzeyidir, fonksiyonlar meromorftur ve $g$ kulpların sayısıdır. Burada $C$, polinomların bir sıfır kümesidir, fonksiyonlar rasyoneldir ve $g$, Riemann teoremindeki bir eksikliktir. Önce nesnelerin aynı olduğunu görelim.

$C \subseteq \mathbb{P}^n$, $\mathbb{C}$ üzerinde pürüzsüz bir projektif eğri olsun. Kapalı fonksiyon teoremi gereğince her noktanın yakınında bir yerel üreteç karmaşık bir koordinattır. Demek ki $C$, bağlantılıysa, bir kompakt Riemann yüzeyidir. Bağlantılılık için cismi kullanırız. G6, @thm:acrv-equivalence gereğince $\mathcal{M}(X)$ cismi $\mathbb{C}$ üzerinde $\mathbb{C}(C)$'ye izomorf olan bir $X$ kompakt Riemann yüzeyi vardır. G6, @thm:acrv-algebraic gereğince $X$'i bir $\mathbb{P}^m$ içinde pürüzsüz bir cebirsel eğri olarak alabiliriz. $X$ bağlantılıdır ve G6, @cor:acrv-rational-functions gereğince meromorf fonksiyonları rasyonel olanlardır. Bu fonksiyonlar bir cisim oluşturduğundan indirgenemezdir. Demek ki $X$, bizim anlamımızda, fonksiyon cismi $C$'ninki olan pürüzsüz bir projektif eğridir ve @cor:cdiv-fields gereğince $C \cong X$'tir. Bir izomorfizma alışılmış topolojide de bir homeomorfizmadır. Demek ki $C$ bağlantılıdır.

::: proposition prop:cdiv-link (Aynı bölenler ve aynı cins) {lean="none: Mathlib has no compact Riemann surface of a complex smooth projective curve and no comparison of the two theories"}
$C$, $\mathbb{C}$ üzerinde, bir kompakt Riemann yüzeyi olarak ele alınan pürüzsüz bir projektif eğri olsun. Meromorf fonksiyonları rasyonel fonksiyonlarıdır. Mertebeler, bölenler, $L(D)$ uzayları ve kanonik sınıf iki teoride de aynıdır ve cins kulpların sayısıdır.
:::

::: proof
Birinci cümle G6, @cor:acrv-rational-functions sonucudur. Bir yerel üreteç bir yerel koordinattır, dolayısıyla bir fonksiyonun iki mertebesi çakışır. Demek ki bölenler ve $L(D)$ çakışır. Büyük $n$ için iki teori de, her biri kendi $g$'siyle, $l(np) = n + 1 - g$ verir. Demek ki iki sayı eşittir. Bir $f \, dx$ rasyonel diferansiyeli, mertebeleri aynı olan bir meromorf diferansiyeldir ve @prop:cdiv-canonical gereğince kanonik sınıflar çakışır.
:::

Böylece her kompakt Riemann yüzeyi $\mathbb{C}$ üzerinde pürüzsüz bir projektif eğridir ve karşıtı da doğrudur. $y^2 = x^5 - 1$ eğrisi iki kulplu bir yüzeydir. $O$'daki eksik kutup mertebelerinin sayısı olan $2$, kulpların sayısıdır.

## Tek bir teoremin iki ispatı

İki ispatın da iskeleti aynıdır. Onları adım adım karşılaştırıyoruz.

| Adım | Bu bölüm | G6 |
| --- | --- | --- |
| Engeller uzayı | $\mathcal{R}/(\mathcal{R}(D) + k(C))$ | $H^1(D)$ (G6, @def:rroc-h1) |
| Neden sonludur | cisimler: $k(C)$, $k(x)$ üzerinde sonludur | analiz: harmonik formlar |
| $D = 0$ için boyutu | $g$'nin tanımı gereğince $g$ | bağımsız holomorf diferansiyellerin sayısı olan $g$ |
| Dual uzayı | büyüme hızlarıyla $L(K - D)$ | rezidü eşleşmesiyle $\Omega(D)$ |
| Rezidülerin toplamı | doğruya giden iz | Stokes teoremi |

*Uzay.* G6'da $r_p$ bileşeni, $p$'de bir meromorf fonksiyonun bir filizidir. Orada $H^1(D)$, bu ailelerin uzayının, bütün $p$'ler için $\operatorname{ord}_p r_p \ge -n_p(D)$ olanlara ve meromorf fonksiyonlara göre bölüm uzayıdır. Ailelerin bu uzayı bizim $\mathcal{R}$'mizden büyüktür, ama bölüm uzayı aynıdır. Çünkü $t \in k(C)$, $p$'de bir yerel üreteç olsun. $p$'deki bir filiz, $j < -n_p(D)$ olan sonlu sayıda $ct^j$ terimi ile mertebesi en az $-n_p(D)$ olan bir filizin toplamıdır. Sonlu sayıda $r_p$ dışında hiçbiri böyle terimler gerektirmez. Demek ki filizlerin her ailesi bir repartisyondan, ikinci türden bir aile kadar farklıdır. İki repartisyonun G6'daki sınıfı aynıysa buradaki sınıfı da aynıdır, çünkü her meromorf fonksiyon $k(C)$'dedir (@prop:cdiv-link). Demek ki iki bölüm uzayı çakışır. @eq:cdiv-index boyut formülü oradaki teoremin birinci biçimidir (G6, @thm:rroc-first-form).

*Sonluluk.* G6'da sonluluk Hodge ayrışımından gelir: esas kısımları verilen bir fonksiyon bir Laplace denkleminin çözümü olarak bulunur (G6, @prop:rroc-h1-zero). Burada $k(C)$'nin $k(x)$ üzerindeki bir tabanından gelir. Cebirsel ispat, cebirsel kapalı her cisim üzerinde işler. Analitik ispat $\mathbb{C}$ üzerinde daha fazlasını verir. Bir projektif uzayın içinde bulunduğu henüz bilinmeyen bir yüzey için işler ve onu oraya koyan fonksiyonları kurar.

*Rezidü.* G6'da rezidü, küçük bir çember üzerindeki bir integraldir ve rezidülerin toplamı Stokes teoremi gereğince $0$'dır (G6, @thm:sdf-residue-theorem). Burada bir katsayıdır ve toplam, izlerle yapılan bir hesap gereğince $0$'dır. İki ispatta da dualite, boyutlarla ilgili bir akıl yürütme gerektirir: engeller uzayı üzerindeki iki doğrusal form, bir fonksiyon olan bir çarpanla birbirinden ayrılır (G6, @lem:rroc-functionals ve @prop:cdiv-dual). Demek ki iki ispat $(r, \omega) \mapsto \sum_p\operatorname{Res}_p(r_p\omega)$ eşleşmesinde buluşur; bu, G6, @def:rroc-residue-pairing içindeki rezidü eşleşmesidir.

*Ne yitirilir ve ne kazanılır.* Karakteristiği $p$ olan bir cisim üzerinde ne kulplar ne çemberler ne de harmonik formlar vardır. Bölenler, cins ve Riemann-Roch teoremi kalır. Ama $\mathbb{C}$ üzerinde topoloji, bu bölümün göremediği olguları gösterir; örneğin $\operatorname{Cl}^0(C)$ grubu, boyutu $g$ olan karmaşık bir tordur. Bunu G6 ispatlar (G6, @thm:ajac-abel ve @thm:ajac-inversion).

Demetlerin dilinde iki engeller uzayı da, bir bölenin $\mathcal{O}(D)$ demetinin birinci kohomoloji grubudur. Bizim bölüm uzayımız onu bu cildin topolojisiyle, G6'daki bölüm uzayı ise $\mathbb{C}$'nin alışılmış topolojisiyle hesaplar. Bir eğri üzerinde iki sonuç, @prop:cdiv-link önermesinin boyutları karşılaştırarak gösterdiği gibi, eşittir.

::: check chk:cdiv-link-g6
1. Fermat kuartiğinin yüzeyinin kaç kulpu ve kaç bağımsız holomorf diferansiyeli vardır?
2. Bu bölümdeki ispatın hangi adımında $k$'nin cebirsel kapalı olduğunu kullanıyoruz? G6'nın hangi adımında cismin $\mathbb{C}$ olduğunu kullanıyoruz?
:::
