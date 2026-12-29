---
title: "Her seferinde bir değişken"
source: content/N15-several-complex-variables/01-holomorphic-functions/01-hsev-opening.md
source_hash: "3c2fbbb8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$g(x, y) = \frac{xy}{x^2 + y^2}$, $g(0, 0) = 0$ olmak üzere, @fig:hsev-real içindeki fonksiyon olsun. Orijin dışında $y = tx$ doğrusu üzerindeki değer $\frac{t}{1 + t^2}$'dir. $1 + t^2 \ge 2 \lvert t \rvert$ olduğundan bütün değerler $-\frac12$ ile $\frac12$ arasındadır. Demek ki $g$ sınırlıdır ve her değişkene göre pürüzsüzdür, ama orijinde sürekli değildir.

## Karmaşık değişkenlerle iki deneme

Aynı kusuru taşıyan, $z$ ve $w$ karmaşık değişkenlerinin bir fonksiyonunu arayalım. İlk deneme formülü korur ve paydaya mutlak değerler koyar: $g_1(z, w) = \frac{zw}{\lvert z \rvert^2 + \lvert w \rvert^2}$. Bu fonksiyon sınırlıdır ve aynı biçimde sıçrar. Ama sabit bir $w \ne 0$ için $z$'ye göre holomorf değildir, çünkü paydada $\lvert z \rvert^2$ vardır.

İkinci deneme harfleri korur: $g_2(z, w) = \frac{zw}{z^2 + w^2}$. Sabit bir $w \ne 0$ için bu, iki nokta dışında $z$'ye göre holomorftur. Payda $z = iw$ ve $z = -iw$ noktalarında 0'dır ve $g_2$'nin orada kutupları vardır.

Gerçek sayılar bu noktaları görmez, çünkü $x^2 + y^2 = 0$ yalnızca orijinde geçerlidir. Karmaşık sayılarda ise $z^2 + w^2 = 0$ iki doğrunun tamamında geçerlidir.

## Sınırlı fonksiyonlar neden güvenlidir

Tek değişkenli, sınırlı bir holomorf fonksiyon hızlı değişemez. $h$, $\lvert z \rvert < 1$ diskinde $\lvert h \rvert \le M$ ile holomorf olsun. Schwarz lemması şunu verir:
$$ \lvert h(z) - h(0) \rvert \le 2M \lvert z \rvert . $$ {#eq:hsev-slope}
Bunu @prop:hsev-osgood içinde ispatlarız. Sınır yalnızca $M$'ye bağlıdır, $h$'ye bağlı değildir. Gerçek fonksiyonlar için buna benzer hiçbir şey doğru değildir: $\sin kx$ her $k$ için 1 ile sınırlıdır ve 0'daki eğimi $k$'dir.

İki birim diskin çarpımı üzerinde $\lvert f \rvert \le M$ olan bir $f(z, w)$ fonksiyonu alın ve $f$ her değişkene göre holomorf olsun. $(0, 0)$'dan $(z, w)$'ye iki adımda, önce $(z, 0)$'a, sonra $(z, w)$'ye gidin. Her adım bir değişkeni değiştirir ve @eq:hsev-slope onun için geçerlidir. Dolayısıyla
$$ \lvert f(z, w) - f(0, 0) \rvert \le 2M \, (\lvert z \rvert + \lvert w \rvert) , $$ {#eq:hsev-two-steps}
olur ve $f$ orijinde süreklidir. İki gerçek değişkenli sınırlı $g$ fonksiyonu bu akıl yürütmeyi bozar, çünkü eğimleri için ortak bir sınır yoktur. Sabit $y$ için $x = 0$'daki eğimi $\frac1y$'dir.

$f$'nin sınırlı olduğu bilinmiyorsa akıl yürütme ilk satırda durur. O zaman önce $f$'nin en az bir noktanın yakınında sınırlı olduğunu göstermek gerekir. Kısım 4.3 bunu yapar ve koşulu kaldırır. Bu bölümdeki hiçbir ispat o sonucu kullanmaz.

::: check chk:hsev-opening
1. $g(x, y) = \frac{x^2 y}{x^4 + y^2}$ fonksiyonuna orijinde 0 değerini verin. Her $y = tx$ doğrusu boyunca orijindeki limiti nedir? $y = x^2$ parabolü üzerindeki değeri nedir?
2. Hangi $w$'ler için $z \mapsto \frac{1}{z^2 + w^2}$, $\lvert z \rvert < 1$ diskinde sınırlıdır?
3. @eq:hsev-two-steps ispatının hangi adımı $g_1$ fonksiyonu için geçersizdir?
:::
