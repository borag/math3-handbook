---
title: "Başka biçimler"
source: content/T3-analytic-number-theory/11-bombieri-vinogradov/05-anbv-forms.md
source_hash: "b88a2838"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uygulamalar $\psi$ yerine $\pi$'yi, ağırlıkları ve $\Lambda$'dan başka fonksiyonları ister. İlk iki biçim teoremden çıkar. Üçüncüsüne yeni bir ispat gerekir.

## Asallar için biçimler

::: corollary cor:anbv-pi-form ($\theta$ ve $\pi$ için biçimler)
$A > 0$ ve $B = A + 5$ olsun. $x \ge 3$ ve $Q \le \sqrt x \, (\log x)^{-B}$ için şu geçerlidir:
$$ \sum_{q \le Q} \ \max_{2 \le y \le x} \ \max_{\gcd(a, q) = 1} \Big| \pi(y; q, a) - \frac{\operatorname{li}(y)}{\varphi(q)} \Big| = O_A\Big( \frac{x}{(\log x)^A} \Big) . $$ {#eq:anbv-pi-form}
Aynısı $\theta(y; q, a)$ ve $\frac{y}{\varphi(q)}$ ile de geçerlidir.
:::

::: proof
*$\theta$ için biçim.* $y \le x$ için $\psi(y; q, a) - \theta(y; q, a)$ farkı en az 0'dır. Bu fark en çok, $j \ge 2$ olan bütün $p^j \le x$ kuvvetleri üzerinden $\log p$'nin toplamıdır. Bir $p \le \sqrt x$ asalı en çok $\log x$ verir, dolayısıyla @thm:cheb-bounds gereğince bu en çok $\pi(\sqrt x) \log x = O(\sqrt x)$'tir. Bütün $q \le Q$'lar için birlikte $O(Q \sqrt x) = O(x (\log x)^{-B})$'dir.

*$\pi$ için biçim.* $q$ ve $a$'yı sabit tutalım ve $\Delta(t) = \theta(t; q, a) - \frac{t}{\varphi(q)}$ olsun. $\Delta^*$, $|\Delta(t)|$'nin $2 \le t \le x$ ve bütün $a$'lar üzerinden maksimumu olsun. Kısmi toplama (@thm:ands-partial-summation) ve kısmi integrasyon şunları verir:
$$ \pi(y; q, a) = \frac{\theta(y; q, a)}{\log y} + \int_2^y \frac{\theta(t; q, a)}{t \log^2 t} \, dt , \qquad \operatorname{li}(y) = \frac{y}{\log y} - \frac{2}{\log 2} + \int_2^y \frac{dt}{\log^2 t} . $$
İkinci formülü $\varphi(q)$'ya böler ve çıkarırız:
$$ \pi(y; q, a) - \frac{\operatorname{li}(y)}{\varphi(q)} = \frac{\Delta(y)}{\log y} + \int_2^y \frac{\Delta(t)}{t \log^2 t} \, dt + \frac{2}{\varphi(q) \log 2} . $$ {#eq:anbv-pi-from-theta}
$\frac{1}{\log y} + \int_2^y \frac{dt}{t \log^2 t} = \frac{1}{\log 2}$ olduğundan, her $y$ ve $a$ için sağ taraf mutlak değerce en çok $\frac{\Delta^*}{\log 2} + \frac{2}{\varphi(q) \log 2}$'dir. Şimdi $q$ üzerinden toplarız. Birinci terimler $\theta$ için olan biçimi, ikinciler ise @lem:anbv-phi-sum gereğince $O(\log x)$ verir.
:::

@eq:anbv-pi-from-theta içindeki integral, bütün $t \le y$ için $\Delta(t)$'yi gerektirir. Demek ki ispat, $y = x$ için bile, teoremdeki $y$ üzerinden maksimumu kullanır.

## Önde bir ağırlık

Bir elekte birkaç $(d, d')$ ikilisi aynı $q$ modülüne götürür ve o zaman $q$'nun hatası $\tau(q)$ kez ya da daha çok sayılır.

::: corollary cor:anbv-weighted (Ağırlıklı biçim)
$A > 0$ olsun, $k \ge 1$ bir tam sayı olsun ve $B = 2A + 4^k + 6$ olsun. $x \ge 3$ ve $Q \le \sqrt x \, (\log x)^{-B}$ için şu geçerlidir:
$$ \sum_{q \le Q} \tau(q)^k E^*(x, q) = O_{A, k}\Big( \frac{x}{(\log x)^A} \Big) . $$ {#eq:anbv-weighted}
:::

::: proof
$L = \log x$ ve $Q \ge 2$ olsun. $Q < 2$ için yalnızca $q = 1$ ortaya çıkar ve ağırlığı 1'dir.

*Aşikâr bir sınır.* $q \le x$ modülündeki bir sınıfın $x$'e kadar en çok $\frac xq + 1 \le \frac{2x}{q}$ elemanı vardır, dolayısıyla $\psi(y; q, a) \le \frac{2xL}{q}$'dur. @lem:anbv-phi-sum ispatına göre $\frac{q}{\varphi(q)} = \sum_{d \mid q} \frac{\mu(d)^2}{\varphi(d)} \le \sum_{d \le q} \frac{1}{\varphi(d)} \le C(1 + L)$'dir. Demek ki $\frac{y}{\varphi(q)} \le C(1 + L) \frac xq$'dur ve mutlak bir $C_1$ ile $E^*(x, q) \le C_1 \frac{xL}{q}$'dur.

*Cauchy eşitsizliği.* $\tau(q)^k E^* = \tau(q)^k \sqrt{E^*} \cdot \sqrt{E^*}$ yazar ve @thm:cauchy-schwarz teoremini kullanırız:
$$ \sum_{q \le Q} \tau(q)^k E^*(x, q) \le \Big( C_1 x L \sum_{q \le Q} \frac{\tau(q)^{2k}}{q} \Big)^{1/2} \Big( \sum_{q \le Q} E^*(x, q) \Big)^{1/2} . $$ {#eq:anbv-cauchy}

*$\tau$'lu toplam.* $\tau(q)^{2k}$ fonksiyonu çarpımsaldır ve $\tau(p) = 2$'dir. Buradan şu bulunur:
$$ \sum_{q \le Q} \frac{\tau(q)^{2k}}{q} \le \prod_{p \le Q} \Big( 1 + \frac{4^k}{p} + \sum_{j \ge 2} \frac{(j + 1)^{2k}}{p^j} \Big) \le \exp\Big( \sum_{p \le Q} \frac{4^k}{p} + O_k(1) \Big) = O_k\big( L^{4^k} \big) . $$
Burada $1 + u \le e^u$ eşitsizliğini ve @eq:ands-mertens-second ile verilen Mertens formülünü kullandık. $j \ge 2$ olan terimler $O_k(p^{-2})$'dir.

*Sonuç.* $A$ yerine $A_1 = 2A + 4^k + 1$ ile alınan @thm:anbv-bombieri-vinogradov gereğince, @eq:anbv-cauchy içindeki son toplam, $Q \le \sqrt x \, L^{-A_1 - 5}$ için $O(x L^{-A_1})$'dir ve $A_1 + 5 = B$'dir. Demek ki iki kökün çarpımı $O_{A,k}\big( x L^{(1 + 4^k - A_1)/2} \big) = O_{A,k}(x L^{-A})$'dır.
:::

$k = 1$ ve $A = 1$ için $B = 12$ elde ederiz. Uygulamalar için sabit tutulan herhangi bir $B$ yeter.

## Möbius fonksiyonu

$\mu(n)$'nin sınıflardaki toplamlarının ana terimi yoktur ve aynı biçimde bir teorem geçerlidir. Bu neden bir sonuç olarak çıkmaz? $\Lambda$ için $\chi$'den $\chi^*$'a geçişin maliyeti yok denecek kadar azdır, çünkü $q$ ile ortak bir çarpanı olan $n$'lerden azı asal kuvvetidir. Ama böyle birçok $n$ için $\mu(n) \ne 0$'dır. Maliyet $y$ büyüklüğünde olurdu. Bu yüzden geçiş için kesin bir formül gerekir.

::: lemma lem:anbv-mobius-change (İlkel karaktere dönüş)
$M(y, \chi) = \sum_{n \le y} \mu(n) \chi(n)$ olsun. $\chi$, $q$ modülünde bir karakter olsun ve $r$ modülündeki $\chi^*$ ilkel karakteri tarafından indüklensin. O zaman şu geçerlidir:
$$ M(y, \chi) = \sum_{d} \chi^*(d) \, M\Big( \frac yd, \chi^* \Big) , $$ {#eq:anbv-mobius-change}
burada $d$, bütün asalları $q$'yu bölen ve $r$'yi bölmeyen $1 \le d \le y$ tam sayılarını dolaşır.
:::

::: proof
$d$'nin bütün asalları $q$'yu bölüyorsa $h(d) = \chi^*(d)$, diğer durumlarda $h(d) = 0$ olsun. $d$'nin bir asalı $r$'yi bölüyorsa $\chi^*(d) = 0$'dır. İddia, $\mu\chi = (\mu\chi^*) * h$ olduğunu söyler. İki taraf da çarpımsaldır, dolayısıyla $j \ge 1$ olan bir $p^j$ asal kuvvetine bakarız. $p \nmid q$ ise $i \ge 1$ için $h(p^i) = 0$'dır ve iki taraf da $\mu(p^j) \chi^*(p^j)$'dir. $p \mid q$ ise sol taraf 0'dır. Sağ taraf $h(p^j) - \chi^*(p) h(p^{j - 1}) = \chi^*(p^j) - \chi^*(p) \chi^*(p^{j - 1}) = 0$'dır.
:::

::: example ex:anbv-mobius-change
$q = 2$ olsun; öyleyse $\chi^* = 1$ ve $d = 1, 2, 4, \dots$'tür. $M(y) = \sum_{n \le y} \mu(n)$ ile $M(10) = -1$, $M(5) = -2$, $M(2) = 0$ ve $M(1) = 1$'dir. Bu dört sayının toplamı $-2$'dir. Tek sayı olan $n \le 10$'lar üzerinden toplam $\mu(1) + \mu(3) + \mu(5) + \mu(7) + \mu(9) = 1 - 3 = -2$'dir.
:::

::: theorem thm:anbv-mobius (Möbius fonksiyonu için teorem)
$A > 0$ ve $B = A + 5$ olsun. $x \ge 3$ ve $Q \le \sqrt x \, (\log x)^{-B}$ için şu geçerlidir:
$$ \sum_{q \le Q} \ \max_{y \le x} \ \max_{\gcd(a, q) = 1} \Big| \sum_{\substack{n \le y \\ n \equiv a \, (q)}} \mu(n) \Big| = O_A\Big( \frac{x}{(\log x)^A} \Big) . $$ {#eq:anbv-mobius}
Bu ispat, sabiti hesaplamanın bir yolunu vermez.
:::

::: proof
$L = \log x$ ve $R_1 = L^{A + 5}$ olsun.

*Adım 1: ortalama değer.* Bütün $z \ge 1$ gerçek sayıları ve $R \ge 1$ tam sayıları için şu geçerlidir:
$$ \sum_{r \le R} \frac{r}{\varphi(r)} {\sum_{\chi \bmod r}}^{\!\!*} \, \max_{y \le z} |M(y, \chi)| = O\big( (z + z^{5/6} R + z^{1/2} R^2) \log^4 2z \big) . $$ {#eq:anbv-mobius-mean}
$z < 2$ için sol taraf en çok $R^2$'dir, öyleyse $z \ge 2$ olsun. @thm:anbv-vaughan-mean ispatını @lem:anex-vaughan-mobius ve $V = U$ ile izleriz.

- $R > \sqrt z$ için oradaki Adım 1'de $b_n = \mu(n)$ alın. $r = 1$ için $|M(y)| \le z$'yi kullanın.
- $T_1$'in yerine, $\mu_{\le U}$ ve $\mu_{\le V}$ terimleri her $\chi$ için en çok $2U$ verir.
- Logaritmalı bir toplam yoktur, dolayısıyla $T_2$ bulunmaz.
- $c_k$'nin yerinde, $m, d \le U$ olmak üzere $md = k$ üzerinden $c_k' = \sum \mu(m) \mu(d)$ durur ve $|c_k'| \le \tau(k)$'dir. $k \le U$ için $\sum \tau(k) \le U(1 + \log U)$'dur, dolayısıyla Adım 5'in $O(U R^{5/2} \log^2 2z)$ sınırı kalır. Bloklarda $A^2 = O(K \log^3 2z)$'dir, dolayısıyla orada $\log^2 2z$ yerine $\log^{5/2} 2z$ gelir.
- $T_4$'te $\Lambda(m)$ katsayısının yerine $\mu(m)$ gelir ve $A^2 \le 2M$'dir. Bu, öncekinden küçüktür.

$O(\log 2z)$ blokla birlikte logaritmanın hiçbir kuvveti dördüncü kuvvetten büyük değildir. Adım 7'de bir değişiklik gerekmez.

*Adım 2: bütün modüller.* @eq:anch-class-sum gereğince bir sınıf üzerinden toplam en çok, esas karakter de içinde olmak üzere $q$ modülündeki bütün karakterler üzerinden $\frac{1}{\varphi(q)} \sum_\chi |M(y, \chi)|$'dir. @eq:anbv-mobius-change eşitliğini yerine koyarız. Bir $r$ ve $d$ ikilisi, $r \mid q$, $\gcd(d, r) = 1$ ise ve $d$'nin bütün asalları $q$'yu bölüyorsa $q$ için ortaya çıkar. $\operatorname{rad}(d)$, $d$'yi bölen asalların çarpımı olsun. O zaman koşul $r \operatorname{rad}(d) \mid q$'dur. @lem:anbv-phi-sum gereğince $\frac{1}{\varphi(q)}$'nun bu $q \le Q$'lar üzerinden toplamı en çok $\frac{C(1 + L)}{\varphi(r) \, \varphi(\operatorname{rad}(d))}$'dir. Demek ki @eq:anbv-mobius eşitliğinin sol tarafı en çok şudur:
$$ C(1 + L) \sum_{d \le x} \frac{1}{\varphi(\operatorname{rad}(d))} \sum_{r \le Q} \frac{1}{\varphi(r)} {\sum_{\chi \bmod r}}^{\!\!*} \, \max_{y \le x/d} |M(y, \chi)| . $$ {#eq:anbv-mobius-collected}
$d$ üzerinden toplam için şunun
$$ K_0 = \sum_{d = 1}^\infty \frac{1}{\sqrt d \, \varphi(\operatorname{rad}(d))} = \prod_p \Big( 1 + \frac{1}{p - 1} \sum_{j \ge 1} p^{-j/2} \Big) = \prod_p \Big( 1 + \frac{1}{(p - 1)(\sqrt p - 1)} \Big) $$ {#eq:anbv-rad-sum}
sonlu olduğunu kullanırız; sonludur, çünkü $\sum_p p^{-3/2}$ yakınsar.

*Adım 3: büyük kondüktörler.* $R_1 < r \le Q$ için, @thm:anbv-bombieri-vinogradov ispatının Adım 3'ündeki gibi, bu kez $z = \frac xd$ ve @eq:anbv-mobius-mean ile bloklar alırız. Tek bir $d$ için bloklar $O\big( (\frac{z}{R_1} + z^{5/6} L + z^{1/2} Q) L^4 \big)$ verir. $d^{-1}$, $d^{-5/6}$ ve $d^{-1/2}$ kuvvetlerinin hepsi en çok $d^{-1/2}$'dir. Demek ki @eq:anbv-rad-sum gereğince $d$ üzerinden toplam $K_0$ çarpanına mal olur ve öndeki $C(1 + L)$ ile $O\big( (\frac{x}{R_1} + x^{5/6} L + x^{1/2} Q) L^5 \big) = O_A(x L^{-A})$ elde ederiz.

*Adım 4: küçük kondüktörler ve küçük $d$.* $r \le R_1$ ve $d \le \sqrt x$ olsun; öyleyse $z = \frac xd \ge \sqrt x$'tir. Bütün $y \le z$ için $|M(y, \chi)| = O_A\big( z \, e^{-\frac\kappa2 \sqrt L} \big)$ olduğunu ileri sürüyoruz. $y < x^{1/4}$ için bu aşikârdır, çünkü $|M(y, \chi)| \le x^{1/4} \le z x^{-1/4}$'tür. $x^{1/4} \le y \le z$ için $\log y \ge \frac L4$'tür. O zaman büyük $x$ için $r \le L^{A + 5} \le (4 \log y)^{A + 5} \le (\log y)^{A + 6}$'dır ve @cor:ansg-mobius, $\sqrt{\log y} \ge \frac12 \sqrt L$ ile $O_A(y e^{-\kappa \sqrt{\log y}})$ verir. Sınırlı $x$ için her şey aşikârdır. Her $r$ için en çok $\varphi(r)$ karakter vardır, dolayısıyla @eq:anbv-mobius-collected içinde bu terimler en çok şunu verir:
$$ C(1 + L) \, R_1 \sum_{d} \frac{1}{\varphi(\operatorname{rad}(d))} \cdot O_A\Big( \frac xd \, e^{-\frac\kappa2 \sqrt L} \Big) = O_A(x L^{-A}) . $$

*Adım 5: küçük kondüktörler ve büyük $d$.* $d > \sqrt x$ için $|M(y, \chi)| \le \frac xd \le x^{3/4} d^{-1/2}$ eşitsizliğini kullanırız. Bu terimler en çok $C(1 + L) R_1 K_0 x^{3/4} = O_A(x L^{-A})$ verir.
:::

::: check chk:anbv-forms
1. Küçük $y$ için $\pi(y; q, a) - \frac{\operatorname{li}(y)}{\varphi(q)}$ neden 1 büyüklüğünde bir hata gösterebilir ve bu, $q \le Q$ üzerinden toplamda neden zarar vermez?
2. 6 modülündeki $\chi_0$ esas karakteri için $M(6, \chi_0)$'ı @eq:anbv-mobius-change ile hesaplayın. Sonucu tanımla kontrol edin.
:::
