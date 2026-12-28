---
title: "İleri ve geri denklemler"
source: content/P4-stochastic-processes/06-chains-queues/04-ctq-kolmogorov.md
source_hash: "5caf24fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

P3, sonlu bir küme için $P_t = e^{tQ}$ eşitliğini $P_t' = Q P_t$ ve $P_t' = P_t Q$ denklemlerinden buldu. Sonsuz bir kümede $e^{tQ}$ serisi anlamsız olabilir, çünkü $Q^2$'nin elemanları sonsuz toplamlar olabilir. İki denklem ayakta kalır, ama çözümlerinin tekliği patlamaya bağlıdır.

## İlk sıçrama {#sec:ctq-backward}

Negatif olmayan sayılardan oluşan bir $u_t(x, y)$ ailesi, $u_0(x, y) = \mathbf{1}\{x = y\}$ ise, her $t \mapsto u_t(x, y)$ türevlenebilirse ve
$$ \frac{d}{dt} u_t(x, y) = \sum_{z \in S} q(x, z) \, u_t(z, y) \quad (t \ge 0) , $$ {#eq:ctq-backward}
ise **Kolmogorov geri denklemi**nin (Kolmogorov backward equation) bir çözümüdür; burada toplamlar yakınsar. Denklem yolun başlangıcına bakar (@fig:ctq-backward) ve $y$ sütunu sabit tutulur.

::: theorem thm:ctq-backward (Geri denklem) {lean="none: the backward equations need the decomposition at the first jump in continuous time, which is not in Lean yet"}
Minimal zincirin $P_t$ geçiş matrisleri @eq:ctq-backward geri denklemini çözer. Bunlar denklemin negatif olmayan minimal çözümüdür: negatif olmayan her $u$ çözümü için, bütün $t$, $x$ ve $y$'lerde $u_t(x, y) \ge P_t(x, y)$'dir.
:::

::: proof
Adım 1. $x$'ten başlayan zincir ya $t$'ye kadar hiç sıçramaz ya da ilk sıçramasını bir $s \le t$ anında bir $z$ durumuna yapar. Bu sıçramadan sonra zincir, $z$'den başlayan bir minimal zincirdir. Dolayısıyla
$$ P_t(x, y) = \mathbf{1}\{x = y\} e^{-q(x) t} + \int_0^t e^{-q(x) s} \sum_{z \ne x} q(x, z) P_{t-s}(z, y) \, ds , $$ {#eq:ctq-first-jump}
çünkü ilk sıçrama zamanının yoğunluğu $q(x) e^{-q(x) s}$ ve $q(x) \Pi(x, z) = q(x, z)$'dir.

Adım 2. $r = t - s$ yerine koyun ve $e^{q(x) t}$ ile çarpın:
$$ e^{q(x) t} P_t(x, y) = \mathbf{1}\{x = y\} + \int_0^t e^{q(x) r} \sum_{z \ne x} q(x, z) P_r(z, y) \, dr . $$
Her $P_r(z, y)$, $r$'ye göre süreklidir ve en çok $1$'dir; ayrıca $\sum_{z \ne x} q(x, z) < \infty$'dur. Dolayısıyla toplam $r$'ye göre düzgün yakınsar ve integrant süreklidir. İki tarafın türevini alırız, $e^{q(x) t}$'ye böleriz ve @eq:ctq-backward denklemini elde ederiz.

Adım 3. $u$ negatif olmayan bir çözüm olsun. O zaman $f(t) = e^{q(x) t} u_t(x, y)$'nin türevi $f'(t) = e^{q(x) t} \sum_{z \ne x} q(x, z) u_t(z, y) \ge 0$'dır. Demek ki $f$ artandır. $f$'nin fark bölümleri için Fatou lemması gereğince $\int_0^t f'(r) \, dr \le f(t) - f(0)$'dır. Adım 2'deki değişken değiştirmeyi geri alın:
$$ u_t(x, y) \ge \mathbf{1}\{x = y\} e^{-q(x) t} + \int_0^t e^{-q(x) s} \sum_{z \ne x} q(x, z) u_{t-s}(z, y) \, ds . $$ {#eq:ctq-supersolution}

Adım 4. $p^n_t(x, y) = \mathbb{P}_x(X_t = y, t < J_n)$, $n$'den az sıçramadan sonra $y$'de olma olasılığı olsun. O zaman $p^0 = 0 \le u$'dur. Adım 1'deki akıl yürütme, @eq:ctq-first-jump eşitliğini solda $p^{n+1}$ ve sağda $p^n$ ile verir. $p^n \le u$ ise @eq:ctq-supersolution $p^{n+1} \le u$ verir. Dolayısıyla bütün $n$'ler için $p^n \le u$'dur. $n \to \infty$ iken $p^n_t(x, y)$ artarak $\mathbb{P}_x(X_t = y, t < \zeta) = P_t(x, y)$'ye yakınsar.
:::

::: figure fig:ctq-backward {fig=p4-ctq-backward width=1.0}
İlk sıçramaya göre bir ayrışım olarak geri denklem, yaklaşık olasılıklarla. Kısa bir $h$ süresinde zincir bir $z$ durumuna sıçrar ya da $x$'te kalır. Oradan, geriye kalan $t$ süresinde $y$'ye ulaşmalıdır.
:::

## Son sıçrama {#sec:ctq-forward}

İleri denklem yolun sonuna bakar. Negatif olmayan sayılardan oluşan bir $u_t(x, y)$ ailesi, $u_0(x, y) = \mathbf{1}\{x = y\}$ ise, her $t \mapsto u_t(x, y)$ türevlenebilirse ve yakınsak toplamlarla
$$ \frac{d}{dt} u_t(x, y) = \sum_{z \in S} u_t(x, z) \, q(z, y) \quad (t \ge 0) $$ {#eq:ctq-forward}
ise **Kolmogorov ileri denklemi**ni (Kolmogorov forward equation) çözer. Bu, sabit tutulan bir $x$ başlangıcından $X_t$'nin dağılımı için bir denklemdir. $q(z, y)$ hızları $z$'ye göre sınırlı olmayabilir, dolayısıyla geri denklemin ispatı buraya taşınmaz.

$y_0, y_1, \ldots, y_n$, $y_{k-1} \ne y_k$ olan durumlar olsun. $y_0$'dan başlayan zincirin $t$'ye kadar, bu durumlar boyunca, tam $n$ sıçrama yapma olasılığı şudur:
$$ a_t(y_0, \ldots, y_n) = \prod_{k=1}^{n} q(y_{k-1}, y_k) \int \exp\Big( -\sum_{k=0}^{n} q(y_k) (t_{k+1} - t_k) \Big) \, dt_1 \cdots dt_n , $$ {#eq:ctq-path-weight}
burada integral $0 = t_0 < t_1 < \cdots < t_n < t_{n+1} = t$ üzerindendir. Gerçekten de $y_{k-1}$'deki kalma süresi ve $y_k$'ye sıçrama $q(y_{k-1}) e^{-q(y_{k-1}) s} \cdot \Pi(y_{k-1}, y_k)$ çarpanını verir ve $y_n$'deki kalma süresi $t - t_n$'yi aşar.

::: proposition prop:ctq-forward (İleri denklem) {lean="none: the proof rests on the backward equations, which are not in Lean yet"}
Minimal zincirin $P_t$ geçiş matrisleri, @eq:ctq-forward ileri denkleminin de negatif olmayan minimal çözümüdür.
:::

::: proof
Adım 1. @eq:ctq-path-weight içinde son sıçramanın $s = t_n$ zamanını sabitleyin ve öteki zamanlar üzerinden integral alın. Bu şunu verir:
$$ a_t(y_0, \ldots, y_n) = \int_0^t a_s(y_0, \ldots, y_{n-1}) \, q(y_{n-1}, y_n) \, e^{-q(y_n)(t - s)} \, ds . $$
Bütün sıçrama sayılarıyla, $x$'ten $y$'ye bütün yollar üzerinden toplam şunu verir:
$$ P_t(x, y) = \mathbf{1}\{x = y\} e^{-q(y) t} + \int_0^t k(s) \, e^{-q(y)(t-s)} \, ds, \quad k(s) = \sum_{z \ne y} P_s(x, z) q(z, y) . $$ {#eq:ctq-last-jump}

Adım 2. @thm:ctq-backward ve ispatının Adım 2'si gereğince $P_t(x, y)$'nin $t$'ye göre sürekli bir türevi vardır. Dolayısıyla $D(t) = \frac{d}{dt} P_t(x, y) + q(y) P_t(x, y)$ süreklidir. @eq:ctq-last-jump gereğince $e^{q(y) t} P_t(x, y)$, $e^{q(y) s} k(s)$'nin bir integralidir, dolayısıyla hemen hemen her $s$ için $k(s) = D(s)$'dir. Bunu her $s$ için ispatlamalıyız. @eq:ctq-continuity gereğince bütün $z$'ler için $P_{s+h}(x, z) \ge P_h(x, x) P_s(x, z) \ge e^{-q(x) h} P_s(x, z)$'dir. Dolayısıyla bütün $s, h \ge 0$ için $e^{-q(x) h} k(s) \le k(s + h)$'dir. $k(s + h) = D(s + h)$ olan değerler üzerinden $h \to 0$ alın. Bu, $k(s) \le D(s)$ verir. $s > 0$ için eşitsizliği aynı biçimde $s - h$'den $s$'ye kullanın; bu $D(s) \le k(s)$ verir. $s = 0$ için iki taraf, $x \ne y$ ise $q(x, y)$, $x = y$ ise $0$'dır. Demek ki $k = D$'dir ve bu @eq:ctq-forward denklemidir.

Adım 3. $u$ negatif olmayan bir çözüm olsun. @thm:ctq-backward teoreminin ispatındaki gibi, bu kez $e^{q(y) t}$ çarpanıyla, $u$, @eq:ctq-last-jump eşitliğini $=$ yerine $\ge$ ile sağlar. O ispattaki $p^n$ olasılıkları $p^0 = 0$'ı ve Adım 1 gereğince, solda $p^{n+1}$ ve $k$'nin içinde $p^n$ ile, @eq:ctq-last-jump eşitliğini sağlar. Dolayısıyla tümevarımla bütün $n$'ler için $p^n \le u$ ve $P_t \le u_t$'dir.
:::

Ayrıca bkz. [@norris1997, Teorem 2.8.6].

::: proposition prop:ctq-uniqueness (Patlama yokken teklik) {lean="none: the proof rests on the backward equations, which are not in Lean yet"}
$Q$ patlamasız olsun. O zaman $(P_t)$, bütün satır toplamları en çok $1$ olan negatif olmayan matrislerin aileleri arasında, geri denklemin biricik çözümü ve ileri denklemin biricik çözümüdür.
:::

::: proof
$u$, denklemlerden birinin böyle bir çözümü olsun. O zaman bütün $y$'ler için $u_t(x, y) \ge P_t(x, y)$'dir. @eq:ctq-row-sum gereğince $P_t$'nin $x$ satırının toplamı $1$'dir, $u_t$'nin $x$ satırının toplamı ise en çok $1$'dir. Dolayısıyla her $y$ için eşitlik geçerlidir.
:::

Sonlu bir küme için geri denklem, biricik çözümü $e^{tQ}$ olan bir doğrusal adi diferansiyel denklem sistemidir. Demek ki @thm:ctq-backward, $P_t = e^{tQ}$ eşitliğini içerir (@thm:mkv-matrix-exponential). Patlama varken geri denklem için teklik bozulur. O zaman denklemin, bütün satır toplamları $1$'e eşit olanlar da içinde olmak üzere, başka çözümleri vardır (@exr:ctq-backward-many, @exr:ctq-feller). İleri denklemin yine de yalnız bir çözümü olabilir. Bir saf doğum zinciri için ileri denklem sütun sütun çözülür.

## Tekdüzeleştirme {#sec:ctq-uniformization}

Bütün hızların en çok $\theta$ olduğunu varsayın. O zaman bütün durumlar için $\theta$ hızlı tek bir saatin çalmasına izin verebiliriz ve saat çaldığında zincir olduğu yerde de kalabilir.

::: proposition prop:ctq-uniformization (Tekdüzeleştirme) {lean="none: this library has it only for a finite state space"}
$0 < \theta < \infty$ ve bütün $x$'ler için $q(x) \le \theta$ olsun. O zaman $K = I + Q / \theta$ bir stokastik matristir ve
$$ P_t = \sum_{n=0}^{\infty} e^{-\theta t} \frac{(\theta t)^n}{n!} K^n . $$ {#eq:ctq-uniformization}
:::

::: proof
$K(x, x) = 1 - q(x)/\theta$ ve $K(x, y) = q(x, y)/\theta$ elemanları negatif değildir ve $K$'nin satırlarının toplamı $1$'dir. $u_t$, @eq:ctq-uniformization eşitliğinin sağ tarafı olsun. Bu, satır toplamları $1$ ve $u_0 = I$ olmak üzere, negatif değildir. $K^n$'nin elemanları en çok $1$'dir, dolayısıyla kuvvet serisinin terim terim türevini alabiliriz:
$$ \frac{d}{dt} u_t = -\theta u_t + \theta \sum_{n=1}^{\infty} e^{-\theta t} \frac{(\theta t)^{n-1}}{(n-1)!} K^n = \theta (K - I) u_t = Q u_t . $$
@prop:ctq-nonexplosion gereğince sınırlı hızlar patlamayı dışlar. Dolayısıyla @prop:ctq-uniqueness gereğince $u_t = P_t$'dir.
:::

Matrisi $K$ olan ayrık zamanlı zincire **tekdüzeleştirilmiş zincir** (uniformized chain) denir. $N$, hızı $\theta$ olan bağımsız bir Poisson süreci ise, bu zincirin $N_t$ adımdan sonraki dağılımı $X_t$'nin dağılımıdır. Formül hesap için de iyidir: terimler negatif değildir, dolayısıyla hiçbir şey birbirini götürmez. Toplamı $n$ terimden sonra kesersek, her satırdaki hata en çok, saatin $n$ ya da daha çok kez çalma olasılığıdır.

::: example ex:ctq-transient (Destek hattının ilk saati)
Destek hattı hiç arayan yokken açılır. Dakika cinsinden hızlar $\lambda = \frac23$ ve $\mu = \frac13$'tür; $\theta = \lambda + 3 \mu = \frac53$'tür. En büyük durum $300$ alınarak @eq:ctq-uniformization, $t$ dakika sonra üç temsilcinin de meşgul olma olasılığını verir:

| $t$ | $3$ | $6$ | $15$ | $30$ | $60$ |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{P}_0(X_t \ge 3)$ | $0.1370$ | $0.2668$ | $0.3897$ | $0.4289$ | $0.4419$ |

Bir saat sonra değer bir limite yakındır; Kısım 6.7 bu limiti $\frac49$ bulur.
:::

::: check chk:ctq-kolmogorov
1. Yule süreci için, $(1, n)$ elemanı için geri ve ileri denklemi yazın.
2. İleri denklemi $y$ üzerinden toplayın ve toplamların yerini ispatsız değiştirin. Bu, $P_t$'nin satır toplamları için ne verir ve hangi zincirler için yanlıştır?
:::
