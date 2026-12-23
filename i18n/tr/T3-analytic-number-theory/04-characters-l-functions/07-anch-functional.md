---
title: "Fonksiyonel denklem"
source: content/T3-analytic-number-theory/04-characters-l-functions/07-anch-functional.md
source_hash: "7a61d486"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\zeta(s)$ için $\theta(\frac1t) = \sqrt t \, \theta(t)$ kuralı $\xi(s) = \xi(1 - s)$'yi verir. Aşağıda tamamlanmış bir $\xi(s, \chi)$ fonksiyonu tanımlıyoruz. $5$ modülünde $\chi(2) = i$ olan karakter ve $s = 0.3 + 2i$ için $\xi(s, \chi)$'nin $\xi(1 - s, \bar\chi)$'ye oranı $0.85065 + 0.52573 i$'dir. Mutlak değeri $1$'dir ve bu sayı, Kısım 4.5'teki Gauss toplamının $i\sqrt5$'e oranıdır. Şimdi oraya nasıl geldiğini görüyoruz.

## Bir karakter için bir teta fonksiyonu

$\chi$ tek karakter ise $\sum \chi(n) e^{-\pi n^2 t}$'nin bütün tam sayılar üzerinden toplamı $0$'dır, çünkü $n$ ve $-n$ terimleri birbirini götürür. Bir $n$ çarpanı bunu onarır. Kısım 4.7-4.9'da $a$ harfi $\chi$'nin *paritesidir*: $\chi(-1) = 1$ ise $a = 0$, $\chi(-1) = -1$ ise $a = 1$. $q > 1$ modülündeki ilkel bir $\chi$ karakteri ve $t > 0$ için şunlar olsun:
$$ \theta(t, \chi) = \sum_{n \in \mathbb{Z}} n^a \chi(n) \, e^{-\pi n^2 t/q} , \qquad W(\chi) = \frac{g(\chi)}{i^a \sqrt q} . $$ {#eq:anch-theta}
$W(\chi)$ sayısına, $\chi$ için, **karakterin kök sayısı** (root number of a character) denir.

::: lemma lem:anch-theta (Bir karakterin teta fonksiyonu)
$\chi$, $q > 1$ modülünde, paritesi $a$ olan ilkel bir karakter olsun. O zaman bütün $t > 0$ için
$$ \theta(t, \chi) = W(\chi) \, t^{-\frac12 - a} \, \theta\Big( \frac1t, \bar\chi \Big) , $$ {#eq:anch-theta-rule}
ve $|W(\chi)| = 1$, $W(\chi) W(\bar\chi) = 1$'dir.
:::

::: proof
$W$ üzerine iddialar @eq:anch-gauss-size eşitlikleridir: $W(\chi) W(\bar\chi) = \frac{\chi(-1) q}{i^{2a} q} = 1$.

Kural için $1 \le r \le q$ ile $n = q(m + \frac rq)$ yazın. O zaman
$$ \theta(t, \chi) = q^a \sum_{r = 1}^q \chi(r) \sum_{m \in \mathbb{Z}} \Big( m + \frac rq \Big)^a e^{-\pi (m + r/q)^2 \, qt} . $$
$t$ yerine $qt$ ve $\frac rq$ kaydırmasıyla @cor:anzf-theta-shift gereğince içteki toplam şudur:
$$ (-i)^a (qt)^{-\frac12 - a} \sum_{m \in \mathbb{Z}} m^a e^{-\pi m^2/(qt)} \, e\Big( \frac{mr}{q} \Big) . $$
Şimdi $r$ üzerinden toplayın. @eq:anch-gauss-shift gereğince *her* $m$ tam sayısı için $\sum_r \chi(r) e(\frac{mr}{q}) = \bar\chi(m) g(\chi)$'dir. Bu, ilkel bir $\chi$ gerektirir. $q$ ve $i$'nin kuvvetleri $W(\chi) \, t^{-\frac12 - a}$ çarpanını verir.
:::

## Denklem

::: theorem thm:anch-functional-equation (Fonksiyonel denklem)
$\chi$, $q > 1$ modülünde, paritesi $a$ olan ilkel bir karakter olsun.
$$ \xi(s, \chi) = \Big( \frac q\pi \Big)^{\frac{s + a}{2}} \Gamma\Big( \frac{s + a}{2} \Big) L(s, \chi) $$ {#eq:anch-xi}
fonksiyonu bir tam fonksiyona genişler ve bütün $s$'ler için
$$ \xi(s, \chi) = W(\chi) \, \xi(1 - s, \bar\chi) . $$ {#eq:anch-functional-equation}
:::

::: proof
*Adım 1: $\sigma > 1$ için bir integral.* $v = \frac{\pi n^2 t}{q}$ değişken değişimi $n \ge 1$ için şunu verir:
$$ \int_0^\infty e^{-\pi n^2 t/q} \, t^{\frac{s + a}{2} - 1} \, dt = \Big( \frac q\pi \Big)^{\frac{s + a}{2}} \Gamma\Big( \frac{s + a}{2} \Big) \, n^{-s - a} . $$
$n^a \chi(n)$ ile çarpın ve $n \ge 1$ üzerinden toplayın. Mutlak değerlerle aynı hesap sonlu bir sonuç verir, dolayısıyla toplam ile integral yer değiştirebilir. $\theta(t, \chi)$ içinde $n$ ve $-n$ terimleri eşittir ve $n = 0$ terimi $0$'dır. Demek ki $\xi(s, \chi) = \frac12 \int_0^\infty \theta(t, \chi) \, t^{\frac{s + a}{2} - 1} \, dt$'dir.

*Adım 2: 0 yakınındaki parça.* $[0, 1]$ üzerindeki integralde $t = \frac1u$ alın ve @eq:anch-theta-rule kuralını $\frac1u$'da, yani $\theta(\frac1u, \chi) = W(\chi) u^{\frac12 + a} \theta(u, \bar\chi)$ olarak kullanın. $u$'nun üssü $\frac12 + a - \frac{s + a}{2} - 1 = \frac{1 - s + a}{2} - 1$ olur. Demek ki
$$ 2 \xi(s, \chi) = \int_1^\infty \Big( \theta(u, \chi) \, u^{\frac{s + a}{2} - 1} + W(\chi) \, \theta(u, \bar\chi) \, u^{\frac{1 - s + a}{2} - 1} \Big) du . $$ {#eq:anch-xi-integral}

*Adım 3: bütün $s$'ler.* $u \ge 1$ için, $q$'ya bağlı bir $C$ sabitiyle $|\theta(u, \chi)| \le C e^{-\pi u/q}$'dur. Demek ki integral her $s$ için, yerel düzgün olarak, yakınsar. @prop:cif-integral-holomorphic ve @thm:cif-weierstrass gereğince integral bir tam fonksiyondur ve $\xi(s, \chi)$'yi genişletir.

*Adım 4: simetri.* @eq:anch-xi-integral içinde $s$ yerine $1 - s$ ve $\chi$ yerine $\bar\chi$ koyun. Parite aynı kalır. İntegral altındaki iki terim $\theta(u, \bar\chi) u^{\frac{1 - s + a}{2} - 1}$ ve $W(\bar\chi) \theta(u, \chi) u^{\frac{s + a}{2} - 1}$ olur. $W(\chi)$ ile çarpın ve $W(\chi) W(\bar\chi) = 1$'i kullanın.
:::

Kutup yoktur, çünkü $\chi(0) = 0$, $\zeta$'nın kutuplarını yaratan $n = 0$ terimini kaldırır.

::: corollary cor:anch-real-root-number (Gerçek karakterler)
Her $D$ temel diskriminantı için $W(\chi_D) = 1$'dir, dolayısıyla $\xi(s, \chi_D) = \xi(1 - s, \chi_D)$'dir.
:::

::: proof
@thm:anch-real-characters gereğince parite $D > 0$ için $0$, $D < 0$ için $1$'dir. @cor:anch-real-gauss gereğince $g(\chi_D) = i^a \sqrt{|D|}$'dir.
:::

$L$ cinsinden fonksiyonel denklem şudur:
$$ L(s, \chi) = W(\chi) \Big( \frac q\pi \Big)^{\frac12 - s} \frac{\Gamma\big( \frac{1 - s + a}{2} \big)}{\Gamma\big( \frac{s + a}{2} \big)} \, L(1 - s, \bar\chi) . $$ {#eq:anch-l-asymmetric}
$a_0 < b_0$ olsun. @cor:anzf-gamma-size gereğince $L(1 - s, \bar\chi)$'nin önündeki çarpanın mutlak değeri şudur:
$$ \Big( \frac{q |t|}{2\pi} \Big)^{\frac12 - \sigma} \Big( 1 + O\Big( \frac{1}{|t|} \Big) \Big) \qquad (a_0 \le \sigma \le b_0 , \ |t| \ge 2) , $$ {#eq:anch-factor-size}
burada sabit yalnızca $a_0$ ve $b_0$'a bağlıdır. Demek ki modül, daha büyük bir yükseklik gibi etki eder.

::: pitfall pit:anch-conjugate (İki farklı fonksiyon)
Karmaşık bir karakter için $L(s, \chi)$ ve $L(s, \bar\chi)$ iki ayrı fonksiyondur. Demek ki denklem, bunlardan biri için $s \mapsto 1 - s$ altında bir simetri vermez. Ama $\overline{L(\bar s, \chi)} = L(s, \bar\chi)$'dir ve dolayısıyla
$$ \xi(s, \chi) = W(\chi) \, \overline{\xi(1 - \bar s, \chi)} . $$ {#eq:anch-xi-reflection}
$s \mapsto 1 - \bar s$ dönüşümü $\sigma = \frac12$ doğrusuna göre yansımadır.
:::

::: check chk:anch-functional
1. Gerçek bir ilkel karakter için $W(\chi) = -1$ olduğunu varsayın. $\theta(1, \chi)$ ve $L(\frac12, \chi)$ için bundan ne çıkardı?
2. $L(0, \chi_{-3})$'ü $L(1, \chi_{-3}) = \frac{\pi}{3\sqrt3}$ ve fonksiyonel denklemle bulun.
:::
