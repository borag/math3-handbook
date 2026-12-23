---
title: "Özet"
source: content/G13-schemes/10-smooth-morphisms/summary.md
source_hash: "1ab3b4b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\Omega_{B/A}$ modülünün üreteçleri $db$'lerdir ve bu modül $B$'nin $A$ üzerindeki türetmelerini temsil eder. $B = A[x_1, \dots, x_n]/(f_1, \dots, f_r)$ için türevler matrisinin koçekirdeğidir (@prop:smo-jacobian).
- İki tam dizi, $A \to B \to C$ için ve bir $C = B/J$ bölüm halkası için diferansiyelleri hesaplar (@thm:smo-sequences). $k$ mükemmel olmak üzere sonlu üreteçli bir $K/k$ genişlemesi için $\dim\Omega_{K/k}$ aşkınlık derecesidir (@prop:smo-fields).
- Modüller $\Omega_{X/S}$ demetine, yani köşegenin konormal demetine yapışır (@prop:smo-affine-sheaf). $\mathbb{P}^n$ üzerinde onu Euler dizisi hesaplar (@thm:smo-euler).
- Yerel olarak, tersinir bir $r \times r$ minörü olan $n$ değişkenli $r$ denklemle verilen bir morfizma pürüzsüzdür. O zaman $\Omega_{X/S}$ rankı $n - r$ olan bir yerel serbest demettir (@prop:smo-locally-free).
- Bir cisim üzerinde pürüzsüz, $\Omega$'nın rankının boyut olması demektir. Pürüzsüz olmak düzenli olmayı gerektirir ve mükemmel bir cisim üzerinde karşıtı da geçerlidir (@thm:smo-regular). $y^2 = x^p - t$ eğrisi düzenlidir ve pürüzsüz değildir (@ex:smo-regular-not-smooth).
- Étale, göreli boyutu $0$ olan pürüzsüz demektir. Pürüzsüz bir morfizma yerel olarak bir afin uzay üzerinde étaledir (@thm:smo-etale-local).
- Pürüzsüz, dallanmamış ve étale morfizmalar, birinci mertebeden kalınlaştırmaların sırasıyla yerel kaldırmalarının, en çok bir kaldırmasının ve yalnız bir kaldırmasının olduğu morfizmalardır (@thm:smo-lifting). Hensel lemması bunun bir sonucudur (@cor:smo-hensel).
- Kanonik demet $\omega_X = \det\Omega_X$'tir. $\mathbb{P}^n$'de derecesi $d$ olan pürüzsüz bir hiperyüzey için $\mathcal{O}(d - n - 1)$'dir (@cor:smo-hypersurface).
- $\mathbb{C}$ üzerinde pürüzsüz şemaların pürüzsüz morfizmaları, manifoldların batırmaları olan cebirsel dönüşümlerdir (@prop:smo-submersion).
- Bir düzlem eğrisinin kötü asalları resültantlarla bulunur (@alg:smo-bad-primes).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A[\varepsilon]$ | $A[x]/(x^2)$ dual sayıları | @sec:smo-opening |
| $\Omega_{B/A}$, $d$ | türetmesiyle birlikte Kähler diferansiyelleri modülü | @sec:smo-kaehler |
| $\Omega_{X/S}$ | $X$'in $S$ üzerindeki diferansiyeller demeti | @sec:smo-sheaf |
| $\mathcal{I}/\mathcal{I}^2$ | bir kapalı daldırmanın konormal demeti | @sec:smo-sheaf |
| $\det\mathcal{E}$ | bir yerel serbest demetin en yüksek dış kuvveti | @sec:smo-canonical |
| $\omega_{X/S}$, $\omega_X$ | kanonik demet | @sec:smo-canonical |
| $K_X$ | bir kanonik bölen | @sec:smo-canonical |
