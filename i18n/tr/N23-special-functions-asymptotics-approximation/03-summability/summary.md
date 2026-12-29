---
title: "Özet"
source: content/N23-special-functions-asymptotics-approximation/03-summability/summary.md
source_hash: "510b8245"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $(a_{nk})$ matrisi ancak ve ancak $\sup_n \sum_k |a_{nk}| < \infty$, her $k$ için $a_{nk} \to 0$ ve $\sum_k a_{nk} \to 1$ ise her yakınsak dizinin limitini korur (@thm:smby-silverman-toeplitz).
- Hiçbir düzenli matris, sıfırlardan ve birlerden oluşan bütün dizileri toplamaz (@thm:smby-steinhaus). Bütün $a_{nk} \ge 0$ ise ortalamaların limitleri $\liminf s_k$ ile $\limsup s_k$ arasında kalır (@prop:smby-core).
- $k > -1$ mertebesinden Cesàro ortalamaları, $\sum A_n^k x^n = (1 - x)^{-k-1}$ ile $\sigma_n^k = \frac{1}{A_n^k} \sum_j A_{n-j}^k a_j$'dir. Daha büyük bir mertebe daha çok seriyi aynı toplamlarla toplar (@thm:smby-cesaro-inclusion) ve Abel yöntemi bütün mertebeleri kapsar (@thm:smby-cesaro-abel). $k \ge 0$ tam sayısı için $(C, k)$ toplanabilir bir serinin terimleri $o(n^k)$'dir (@prop:smby-cesaro-growth).
- Her $s \in \mathbb{C}$ için $\sum_{n \ge 1} (-1)^{n-1} n^{-s}$'nin Abel toplamı $(1 - 2^{1-s}) \, \zeta(s)$'dir (@thm:smby-abel-eta). Demek ki $1 - 2 + 3 - \cdots$ serisinin toplamı $\frac14$, $1 - 8 + 27 - \cdots$ serisinin toplamı $-\frac18$'dir.
- Borel yöntemi $e^{-t} \sum \frac{a_n t^n}{n!}$'nin $[0, \infty)$ üzerindeki integralini alır. Düzenlidir (@thm:smby-borel-regular) ve $\sum z^n$'yi ancak ve ancak $\operatorname{Re} z < 1$ ise toplar (@prop:smby-borel-geometric).
- $(E, q)$ Euler ortalamaları düzenlidir ve $\sum z^n$'yi ancak ve ancak $|z + q| < 1 + q$ ise toplar (@prop:smby-euler-geometric). $w \ge 0$ ile $a_k = \int_0^1 x^k w(x) \, dx$ için Euler dönüşümü, $\sum (-1)^k a_k$'yi $n$ terimden, 0 ile $2^{-n} a_0$ arasında bir hatayla verir (@thm:smby-euler-acceleration).
- $\varphi$ sınırlı değişimliyse, $\varphi(0) = 1$ ile 0'da sürekliyse ve sonsuzda 0'a yakınsıyorsa her yakınsak seri için $\sum a_n \varphi(n \varepsilon) \to \sum a_n$ olur (@thm:smby-cutoff-regular). Abel, Riesz, Lambert ve Riemann bu türden fonksiyonlar kullandı.
- Bir Nörlund yöntemi ancak ve ancak $\frac{p_n}{P_n} \to 0$ ise düzenlidir (@thm:smby-norlund-regular). İki düzenli Nörlund yöntemi hiçbir zaman farklı toplamlar vermez (@thm:smby-norlund-consistent), ama iki düzenli matris verebilir (@ex:smby-two-values).
- Her pürüzsüz kesme fonksiyonu $\eta$ için $\sum n \, \eta(\frac nN) = C_\eta N^2 - \frac{1}{12} + O(\frac{1}{N^2})$ olur (@thm:smby-smooth-cutoff). Sabit $\zeta(-1)$'dir. Bu, $1 + 2 + 3 + \cdots$ serisinin bir toplamı değildir, çünkü doğrusal ve kararlı hiçbir yöntem bu seriyi toplamaz (@prop:smby-no-sum).

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $s_n$ | $a_0 + \dots + a_n$ kısmi toplamı | @sec:smby-opening |
| $a_{nk}$ | bir matrisin $n$ satırındaki ve $k$ sütunundaki elemanı; ikisi de 0'dan başlar | @sec:smby-matrix |
| $t_n$ | bir $(s_k)$ dizisinin $n$ indisli ortalaması | @sec:smby-matrix |
| $A_n^k$ | $\frac{(k + 1)_n}{n!}$ sayısı; $k$ bir üst indistir | @sec:smby-cesaro-order |
| $S_n^k$ | $\sum_{j \le n} A_{n-j}^k a_j$ toplamı | @sec:smby-cesaro-order |
| $\sigma_n^k$ | $k$. mertebeden $S_n^k / A_n^k$ Cesàro ortalaması | @sec:smby-cesaro-order |
| $(C, k)$ | $k$. mertebeden Cesàro ortalamalarının yöntemi | @sec:smby-cesaro-order |
| $a(t)$ | $\sum \frac{a_n t^n}{n!}$ tam fonksiyonu | @sec:smby-borel |
| $(E, q)$ | $q > 0$ parametreli Euler ortalamalarının yöntemi | @sec:smby-euler |
| $E_n$ | $q = 1$ ile Euler dönüşümünün ilk $n$ teriminin toplamı | @sec:smby-euler |
| $\varphi$ | $[0, \infty)$ üzerinde, $\varphi(0) = 1$ olan bir kesme fonksiyonu | @sec:smby-kernel |
| $P_n$ | ağırlıkların $p_0 + \dots + p_n$ toplamı | @sec:smby-norlund |
| $\eta$ | kompakt destekli ve $\eta(0) = 1$ olan pürüzsüz bir kesme fonksiyonu | @sec:smby-cutoff |
| $C_\eta$ | $\int_0^\infty x \, \eta(x) \, dx$ sayısı | @sec:smby-cutoff |
