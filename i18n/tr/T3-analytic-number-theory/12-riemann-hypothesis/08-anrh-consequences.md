---
title: "İki sonuç ve daha fazlası"
source: content/T3-analytic-number-theory/12-riemann-hypothesis/08-anrh-consequences.md
source_hash: "e869563c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hipotez, sıfırlardan söz etmeyen problemlerde güçlü sınırlar verir. Sonuçlarından ikisini ispatlıyoruz. Biri, bir karakterin $1$ olmadığı ilk asal için bir sınır, öbürü ise en küçük karesel kalan olmayan için bir sınırdır. Öbür sonuçları kaynaklarıyla ifade ediyoruz.

## En küçük kalan olmayan

$p > 2$ bir asal olsun. $p$ modülünde en küçük [[quadratic-nonresidue|karesel kalan olmayan]] ne kadar büyüktür?

::: theorem thm:anrh-ankeny (Ankeny)
$\chi$, $q$ modülünde $\chi \neq \chi_0$ olan bir karakter olsun. $L(s, \chi)$'nin $0 < \sigma < 1$ olan bütün sıfırları için $\sigma = \frac12$ olduğunu varsayın. O zaman $\ell \nmid q$, $\chi(\ell) \neq 1$ ve
$$ \ell \le C \log^2 q , $$ {#eq:anrh-ankeny}
olan bir $\ell$ asalı vardır; burada $C$ mutlak bir sabittir.
:::

::: proof
$y \ge 2$ olsun ve $\ell \nmid q$ olan bütün $\ell \le y$ asalları için $\chi(\ell) = 1$ olduğunu varsayalım. $[\frac12, 1]$ dışında 0 olan ve $W(1) = \int w(u) \, du = 1$ koşulunu sağlayan, $C^2$ sınıfından bir $w \ge 0$ ağırlığını sabitleyin. $\sum_n \chi(n) \Lambda(n) \, w(\frac ny)$ toplamını iki yolla hesaplarız.

*Adım 1: asallarla.* $q$ ile aralarında asal bütün $n \le y$ asal kuvvetleri için $\chi(n) = 1$'dir. $q$'yu bölen asalların kuvvetlerinin katkısı, @eq:anxf-imprimitive içindeki gibi, $O(\log q \log y)$'dir. Demek ki asal sayı teoremi gereğince, $y \to \infty$ için toplam $y + o(y) + O(\log q \log y)$'dir.

*Adım 2: sıfırlarla.* $\chi^*$, $\chi$'yi indükleyen ilkel karakter olsun. $0 < \sigma < 1$ için sıfırları aynıdır ve $\chi$'nin yerine $\chi^*$ koymanın maliyeti $O(\log q \log y)$'dir. $w(\frac uy)$'nin Mellin dönüşümü $y^s W(s)$'dir. @eq:anxf-smooth-perron gereğince $\chi^*$ için toplam şudur:
$$ - \frac{1}{2\pi i} \int_{2 - i\infty}^{2 + i\infty} \frac{L'}{L}(s, \chi^*) \, W(s) \, y^s \, ds . $$
Doğruyu, @thm:anxf-smooth ispatındaki gibi, $\sigma = -\frac12$'ye kaydırırız. $1$'de kutup yoktur. Şeritteki sıfırlar $-\sum_\rho W(\rho) y^\rho$, $0$'daki olası bir sıfır ise $O(1)$ verir. Yeni doğru üzerinde @eq:anxf-unit-interval-l ve @eq:anxf-local-sum-l gereğince $\frac{L'}{L}(s, \chi^*) = O(\log q(|t| + 2))$'dir. Orada ve kritik doğru üzerinde $W(s) = O(\frac{1}{1 + t^2})$ olduğundan integral $O(y^{-1/2} \log q)$'dur. Bütün $\rho$'ların gerçek kısmı $\frac12$'dir, dolayısıyla $\sum_\rho W(\rho) y^\rho = O\big( \sqrt y \sum_\rho \frac{1}{1 + \gamma_\rho^2} \big) = O(\sqrt y \log q)$'dur.

*Adım 3: karşılaştırma.* Hepsi birlikte $y + o(y) = O(\sqrt y \log q + \log q \log y) = O(\sqrt y \log q)$ verir. Demek ki öyle bir mutlak $y_0$ vardır ki $y \ge y_0$ için $\sqrt y = O(\log q)$'dur. Bu, $y = O(\log^2 q)$ demektir ve $q \ge 3$ olduğundan $y < y_0$ için de geçerlidir. Büyük bir $C$ ile $y = C \log^2 q$ ise bir çelişki vardır.
:::

İspat $C$'yi hesaplamaz.

::: corollary cor:anrh-nonresidue (En küçük karesel kalan olmayan)
Genelleştirilmiş Riemann hipotezi doğruysa, bir $p > 2$ asalı modülünde en küçük karesel kalan olmayan $O(\log^2 p)$'dir.
:::

::: proof
$\chi(n) = \big( \frac np \big)$ ve $q = p$ alın. Teoremin $\ell$ asalı için $\chi(\ell) = -1$'dir.
:::

En küçük kalan olmayan her zaman bir asaldır, çünkü kalanların çarpımı bir kalandır. $n_p$ bu asal olsun. $100 < p \le 10^6$ asalları arasında $\frac{n_p}{\log^2 p}$ oranı $p = 479$ için en büyüktür. Orada $n_p = 13$ ve oran $0.3413$'tür. @thm:anls-linnik gereğince bir $p^\varepsilon$ sınırının istisnaları, hiçbir hipotez olmadan, seyrektir.

- *Sabitler.* Ankeny teoremini 1952'de ispatladı [@ankeny1952]. Bach 1990'da onu genelleştirilmiş Riemann hipotezi altında açık hâle getirdi [@bach1990]: $(\mathbb{Z}/q\mathbb{Z})^\times$'nin her has alt grubu, $\ell < 2 \log^2 q$ olan bir asalı ve $\ell \nmid q$ ile $\ell < 3 \log^2 q$ olan bir asalı içermez. Lamzouri, Li ve Soundararajan 2015'te, aynı hipotez altında, bütün $p \ge 5$ asalları için $n_p < \log^2 p$ elde etti [@lamzourietal2015].
- *Miller testi.* $n$ tek sayı ve bileşik ise, $n$'nin [[miller-rabin-test|Miller-Rabin testini]] geçtiği tabanlar $n$ modülünde has bir alt grubun içindedir. O zaman Bach teoremi gereğince bir $b < 2 \log^2 n$ tabanı $n$'nin bileşik olduğunu ispatlar. Demek ki $n$ modülündeki karakterler için genelleştirilmiş hipotez, polinom zamanda, rastlantı içermeyen bir test verir [@miller1976].

## Sıfırlar arasındaki uzaklıklar

$\alpha \in \mathbb{R}$ için şu tanımı yapalım:
$$ F(\alpha, T) = \Big( \frac{T}{2\pi} \log T \Big)^{-1} \sum_{0 < \gamma, \gamma' \le T} T^{i\alpha(\gamma - \gamma')} \, \frac{4}{4 + (\gamma - \gamma')^2} . $$ {#eq:anrh-pair}
Montgomery 1973'te, Riemann hipotezi altında, sabit tutulan ve $0 < |\alpha| < 1$ olan her $\alpha$ için $T \to \infty$ iken $F(\alpha, T) \to |\alpha|$ olduğunu ispatladı [@montgomery1973]. Bu teorem, $\sum r\big( (\gamma - \gamma') \frac{\log T}{2\pi} \big)$ hakkında ancak $r$'nin Fourier dönüşümü $(-1, 1)$ dışında 0 ise bir şey söyler. Onun *sanısı* başka bir önermedir: $|\alpha| \ge 1$ için $F(\alpha, T) \to 1$. Bu, normalleştirilmiş yüksekliklerin farklarının yoğunluğunun şu olmasını gerektirirdi:
$$ 1 - \Big( \frac{\sin \pi u}{\pi u} \Big)^2 . $$ {#eq:anrh-pair-density}
Aynı yoğunluk, büyük rastgele Hermite matrislerinin özdeğerlerine aittir. Odlyzko'nun hesapları onunla iyi uyuşur [@odlyzko1987].

## Sıfır olmak zorunda kalacak bir sabit

$\xi(\frac12 + \frac{iz}{2})$ fonksiyonu bir Fourier integralidir. İntegralin içine bir $e^{tu^2}$ çarpanı koyunca bir $H_t(z)$ ailesi elde ederiz; burada $H_0(z) = \frac18 \xi(\frac12 + \frac{iz}{2})$'dir. Öyle bir gerçek $\Lambda$ sayısı, *de Bruijn-Newman sabiti*, vardır ki $H_t$'nin bütün sıfırları ancak ve ancak $t \ge \Lambda$ ise gerçektir [@debruijn1950] [@newman1976]. Riemann hipotezi $\Lambda \le 0$'a denktir. Rodgers ve Tao 2020'de $\Lambda \ge 0$ olduğunu ispatladı [@rodgerstao2020] ve $\Lambda \le 0.2$ olduğu bilinmektedir [@platttrudgian2021].

::: check chk:anrh-consequences
1. En küçük karesel kalan olmayan neden bir asaldır?
2. @thm:anrh-ankeny ispatı $\chi \neq \chi_0$ koşulunu nerede kullanır?
3. @eq:anrh-pair-density ifadesinin hangi kısmı bir teoremdir?
:::
