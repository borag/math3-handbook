---
title: Özet
source: content/N1-calculus/11-fundamental-theorem-calculus/summary.md
source_hash: "6dbf4141"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- İntegrallenebilir bir $f$ için $F(x) = \int_a^x f$ integral fonksiyonu süreklidir ve $|f| \le B$ olduğunda $|F(y) - F(x)| \le B |y - x|$ sağlanır (@def:integral-function, @prop:integral-function-continuous).
- Birinci biçim: $f$, $c$ noktasında sürekliyse $F'(c) = f(c)$ olur (@thm:ftc-first). İspat, $h$ genişliğindeki ince şeridi dikdörtgenlerle sınırlar. $f$'nin bir sıçrama yaptığı yerde $F$ fonksiyonunun bir köşesi vardır ve $f$'nin tek bir noktadaki değişimi $F$'yi değiştirmez.
- Zincir kuralıyla, sürekli $f$ için $\frac{d}{dx} \int_0^{u(x)} f = f(u(x)) \, u'(x)$ olur.
- Bir aralıkta $f$'nin bir ters türevi, $G' = f$ olan bir $G$ fonksiyonudur (@def:antiderivative). Her sürekli fonksiyonun bir ters türevi vardır ve bir aralıktaki iki ters türev bir sabit kadar farklıdır (@prop:antiderivatives-differ-by-constant).
- İkinci biçim: $G$, $[a, b]$ üzerinde türevlenebilirse ve $G'$ integrallenebilirse $\int_a^b G' = [G]_a^b = G(b) - G(a)$ olur (@thm:ftc-second). İspat, bir bölüntünün her parçasında ortalama değer teoremini kullanır. $G$'nin kapalı aralığın tamamında türevlenebilir olduğunu kontrol edin.
- Kısmi integrasyon: $\int_a^b f g' = [fg]_a^b - \int_a^b f' g$ (@thm:integration-by-parts). Bir resimde iki alan bir dikdörtgeni doldurur.
- Değişken değiştirme: sürekli türevli bir $g$ ve sürekli bir $f$ için $\int_a^b f(g(x)) \, g'(x) \, dx = \int_{g(a)}^{g(b)} f(u) \, du$ olur (@thm:substitution). $g$ fonksiyonunun bire bir olması gerekmez.
- $\ell(x) = \int_1^x dt/t$ fonksiyonu $\ell(ab) = \ell(a) + \ell(b)$ eşitliğini sağlar, artandır ve $(0, \infty)$ aralığını $\mathbb{R}$ üzerine eşler (@prop:ftc-log-properties). Alt ve üst toplamlar $0.69289 < \ell(2) < 0.69340$ sonucunu verir. Bölüm 16, $\ell = \ln$ olduğunu gösterir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $[G]_{a}^{b}$ | bir $G$ fonksiyonunun, genellikle bir ters türevin, $a$'dan $b$'ye değişimi $G(b) - G(a)$ | @sec:ftc-second |
