---
title: "Yinelenmiş logaritma yasası"
source: content/P4-stochastic-processes/13-donsker/07-dnsk-lil.md
source_hash: "a60e40f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek bir yürüyüşü sonsuza dek izlersek bu yürüyüş $0$'dan ne kadar uzağa gider? Merkezî limit teoremi, sabit tutulan büyük bir $n$'de $S_n / \sqrt n$'nin $\sigma$ mertebesinde olduğunu söyler. Ama bütün $n$'ler üzerinden bu oran hemen hemen kesin olarak sınırlı değildir, çünkü büyük olmak için gittikçe daha çok sayıda, hemen hemen bağımsız fırsat vardır. Şunu tanımlayalım:
$$ \psi(t) = \sqrt{2 t \log \log t} , \qquad t > e . $$ {#eq:dnsk-psi}
@thm:bpth-lil gereğince bir Brown hareketi için doğru büyüklük budur. Gömme, sonucu yürüyüşlere taşır. Bu, orada ispatsız bırakılan @prop:slaw-lil önermesidir.

::: theorem thm:dnsk-hartman-wintner (Yinelenmiş logaritma yasası, Hartman ve Wintner) {lean="none: the proof rests on the Skorokhod embedding and on the law of the iterated logarithm for Brownian motion, which are not in Lean yet"}
$\xi_1, \xi_2, \ldots$, ortalaması $0$ ve varyansı $\sigma^2 \in (0, \infty)$ olan bağımsız ve aynı dağılımlı değişkenler olsun ve $S_n = \xi_1 + \cdots + \xi_n$ olsun. O zaman hemen hemen kesin olarak şunlar geçerlidir:
$$ \limsup_{n \to \infty} \frac{S_n}{\sigma \, \psi(n)} = 1 \qquad \text{ve} \qquad \liminf_{n \to \infty} \frac{S_n}{\sigma \, \psi(n)} = -1 . $$
:::

::: proof
$\sigma = 1$ olsun. Üst ve alt limit, $(S_n)$ dizisinin Borel fonksiyonlarıdır. Demek ki iddianın olasılığı yalnızca yürüyüşün dağılımına bağlıdır ve @thm:dnsk-skorokhod-embedding teoremindeki $S_n = B_{\tau_n}$ yürüyüşünü alabiliriz.

*Yol $t / q$ ile $tq$ arasında az hareket eder.* $0 < \varepsilon \le 1$ ve $q = 1 + \varepsilon$ olsun. Hemen hemen kesin olarak şunu gösteririz:
$$ \limsup_{t \to \infty} \ \sup_{t/q \le s \le tq} \frac{\lvert B_s - B_t \rvert}{\psi(t)} \le 8 \sqrt\varepsilon . $$ {#eq:dnsk-short-moves}
$q^j \le t \le q^{j+1}$ ise bütün bu $s$'ler $I_j = [q^{j-1}, q^{j+2}]$'dedir. Bu aralığın uzunluğu $\ell = q^{j-1} (q^3 - 1) \le 7 \varepsilon q^{j-1}$'dir. $B$ ve $-B$ için @cor:ctm-maximum gereğince ve $x \ge 0$ ve $Z \sim N(0, 1)$ için $\mathbb{P}(Z \ge x) \le \frac12 e^{-x^2/2}$ olduğundan
$$ \mathbb{P}\big(\max_{u \in I_j} \lvert B_u - B_{q^{j-1}} \rvert \ge \lambda\big) \le 4 \, \mathbb{P}(B_\ell \ge \lambda) \le 2 e^{-\lambda^2 / (2 \ell)} . $$
$\lambda = 2 \sqrt{\ell \log j}$ için sınır $2 j^{-2}$'dir. Borel-Cantelli lemması (@thm:borel-cantelli-first) gereğince hemen hemen kesin olarak bütün büyük $j$'ler için maksimum $\lambda$'nın altındadır. O zaman bu $s$ ve $t$'ler için $\lvert B_s - B_t \rvert \le 2 \lambda \le 4 \sqrt{7 \varepsilon q^{j-1} \log j}$ olur. Öte yandan $\psi(t)^2 \ge 2 q^j \log \log q^j$ ve $\log \log q^j = \log j + \log \log q$'dur. Demek ki oranın üst limiti en çok $4 \sqrt{7 \varepsilon / (2q)} \le \sqrt{56 \varepsilon} \le 8 \sqrt\varepsilon$'dur.

*Yürüyüş ile yolun büyüklüğü aynıdır.* Güçlü yasa gereğince hemen hemen kesin olarak $\frac{\tau_n}{n} \to 1$ olur. Demek ki her bir $\varepsilon$ ve bütün büyük $n$'ler için $n/q \le \tau_n \le nq$'dur ve @eq:dnsk-short-moves gereğince $\lvert B_{\tau_n} - B_n \rvert / \psi(n)$'nin üst limiti en çok $8 \sqrt\varepsilon$'dur. $\varepsilon$, $1, \frac12, \frac13, \ldots$ değerlerini alsın. O zaman hemen hemen kesin olarak
$$ \frac{S_n - B_n}{\psi(n)} \to 0 . $$ {#eq:dnsk-strong-approximation}

*Bütün anlardan doğal sayılara.* Geriye iddiayı $B_n$ için ispatlamak kalır. @thm:bpth-lil gereğince $B_n / \psi(n)$'nin üst limiti en çok $1$'dir. Aynı teorem gereğince $B_{t_i} / \psi(t_i) \to 1$ olan $t_i \to \infty$ anları vardır. $n_i = \lfloor t_i \rfloor$ olsun. Her bir $\varepsilon$ için @eq:dnsk-short-moves gereğince $\lvert B_{n_i} - B_{t_i} \rvert / \psi(t_i) \to 0$ olur. Ayrıca $\psi(n_i) / \psi(t_i) \to 1$'dir. Demek ki $B_{n_i} / \psi(n_i) \to 1$ olur ve üst limit $1$'dir. Alt limit aynı biçimde çıkar.
:::

Teorem şu anlamda keskindir. Hemen hemen kesin olarak ilk $n$ adımın ortalaması şunu sağlar:
$$ \Big\lvert \frac{S_n}{n} \Big\rvert \le (1 + \varepsilon) \, \sigma \sqrt{\frac{2 \log \log n}{n}} \qquad \text{bütün büyük değerler için: } n , $$
ve her bir $\varepsilon \in (0, 1)$ için, $1 + \varepsilon$ yerine $1 - \varepsilon$ konunca bu, sonsuz sayıda $n$ için bozulur.

::: pitfall pit:dnsk-lil (İki farklı limit)
Sabit tutulan büyük bir $n$'de $S_n / (\sigma \psi(n))$ oranı yüksek bir olasılıkla $0$'a yakındır: olasılıkta $0$'a yakınsar, çünkü $S_n / (\sigma \sqrt n)$'nin bir limit dağılımı vardır ve $\log \log n \to \infty$ olur. Hemen hemen kesin olarak $0$'a yakınsamaz. İkisi de doğrudur. Oranın $1$'e yakın olduğu anlar hemen hemen kesin olarak vardır, ama seyrektir.
:::

## Bir simülasyon bunu neden göstermez

$\log \log n$ fonksiyonu aşırı yavaş büyür. $n = 10^6$'da $\psi(n) / \sqrt n$ sınırı $2.29$, $n = 10^{100}$'de $3.30$'dur. Normal bir $Z$ değişkeni için $\mathbb{P}(\lvert Z \rvert > 2.29)$ ve $\mathbb{P}(\lvert Z \rvert > 3.30)$ olasılıkları $0.022$ ve $0.00097$'dir. Demek ki sabit tutulan $n = 10^6$ anında yürüyüş, yaklaşık $\%2$ olasılıkla sınırların dışındadır. $10^7$ adımlık bir yürüyüş $[e^j, e^{j+1}]$ biçimindeki yalnızca $16$ aralıktan geçer, dolayısıyla $S_n / \sqrt n$'nin büyük olması için yalnızca birkaç tane hemen hemen bağımsız fırsat vardır.

@fig:dnsk-lil bunu simüle edilmiş yürüyüşler için gösterir. $S_n$'nin büyüklüğünü örnekler. $1$ limiti için bir kanıt değildir: sınırda başka bir sabit de aynı ölçüde iyi görünürdü.

::: figure fig:dnsk-lil {fig=p4-dnsk-lil width=1.0 panels=2}
$21$ numpy tohumuyla simüle edilmiş, $10^7$ adımlı, adımları $\pm 1$ olan yürüyüşler, $n \ge 10$ için logaritmik ölçekte. (a) Dört yürüyüş için $S_n / \sqrt n$; $\pm \psi(n) / \sqrt n$ kesikli çizilmiştir. (b) Aynı yürüyüşler için $S_m / \psi(m)$'nin $n \le m \le 10^7$ üzerindeki en büyük değeri. $10^7$'de durduğundan, $n \to \infty$ iken $1$ limiti hakkında az şey söyler. (a)'da resmin her dar sütunu yalnızca içindeki en küçük ve en büyük değeri gösterir.
:::

::: check chk:dnsk-lil
1. $\lvert S_n \rvert / (\sigma \psi(n))$'nin ve $S_n / \sqrt n$'nin üst limitleri hemen hemen kesin olarak nedir?
2. İspat için olasılıkta $\frac{\tau_n}{n} \to 1$ olması neden yetmez?
3. @thm:dnsk-donsker bu teoremi gerektirir mi?
:::
