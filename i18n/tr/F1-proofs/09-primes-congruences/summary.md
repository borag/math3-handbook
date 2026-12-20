---
title: Özet
source: content/F1-proofs/09-primes-congruences/summary.md
source_hash: "4edb132e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Asal sayı, pozitif bölenleri yalnızca 1 ve $p$ olan bir $p \geq 2$ doğal sayısıdır (@def:prime). Eratosthenes kalburu $n$'ye kadar olan asalları listeler. $\sqrt{n}$'ye kadar yapılan deneme bölmesi ise bir sayıyı test eder (@prop:pc-trial-division).
- Öklid lemması: bir asal $ab$'yi bölüyorsa $a$'yı veya $b$'yi böler (@thm:euclid-lemma). Bu, Bézout özdeşliğinden çıkar.
- Sonsuz sayıda asal vardır (@thm:infinitely-many-primes): $p_1 \cdots p_k + 1$ sayısının bir asal çarpanı listede yer almaz. Yine de asallar arasında istenen uzunlukta boşluklar vardır (@prop:pc-prime-gaps).
- Her $n \geq 2$ sayısının tek bir asal çarpanlara ayrılışı vardır (@thm:fundamental-theorem-arithmetic). Bölenler, en büyük ortak bölen ve en küçük ortak kat üslerden okunabilir (@prop:pc-divisors).
- $a \equiv b \pmod{n}$, $n \mid a - b$ demektir, yani $a$ ile $b$'nin kalanları aynıdır (@def:congruence, @prop:pc-same-remainder). Kalan sınıfları, bu denkliğin $n$ sınıfıdır (@def:residue-class).
- Denkliklerde toplama, çarpma ve kuvvet alma yapılabilir (@prop:pc-congruence-arithmetic). Ancak bir çarpan, yalnızca $n$ ile aralarında asal ise sadeleştirilebilir (@cor:pc-cancel).
- $a$ tam sayısının ancak ve ancak $\gcd(a, n) = 1$ ise $n$ modülünde tersi vardır ve genişletilmiş Öklid algoritması bu tersi bulur (@prop:inverse-mod-n).
- Fermat: $p$ asal ve $p \nmid a$ ise $a^{p-1} \equiv 1 \pmod{p}$ (@thm:fermat-little). Euler: $\gcd(a, n) = 1$ ise $a^{\varphi(n)} \equiv 1 \pmod{n}$ (@prop:euler-theorem). Kare alıp çarpma yöntemi büyük kuvvetleri hızlı hesaplar (@alg:modpow).
- Aralarında asal $m$ ve $n$ için $x \equiv a \pmod{m}$ ve $x \equiv b \pmod{n}$ denkliklerinin bir çözümü vardır ve bu çözüm $mn$ modülünde tektir (@thm:chinese-remainder). Böylece $\varphi(mn) = \varphi(m) \varphi(n)$ olur (@prop:pc-phi-multiplicative).
- RSA, $n = pq$ ve $e$ sayılarını açıklar, $ed \equiv 1 \pmod{(p-1)(q-1)}$ olan $d$'yi gizli tutar. O zaman $m^{ed} \equiv m \pmod{n}$ olur (@prop:pc-rsa-correct). Güvenliği, çarpanlara ayırmanın zor olduğu inancına dayanır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $a \equiv b \pmod{n}$ | $a$, $n$ modülünde $b$'ye denktir, yani $n$ sayısı $a - b$'yi böler | @sec:congruences |
| $\mathbb{Z}_n$ | $n$ modülünde tam sayılar, $\mathbb{Z}$'nin $n$ modülünde denkliğe göre bölüm kümesi | @sec:congruences |
| $\varphi(n)$ | Euler phi fonksiyonu: $1 \leq k \leq n$ olup $n$ ile aralarında asal olan $k$ sayısı | @sec:fermat-euler |
