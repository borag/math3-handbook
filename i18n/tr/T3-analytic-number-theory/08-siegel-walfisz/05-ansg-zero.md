---
title: "Sıfırın uzaklığı"
source: content/T3-analytic-number-theory/08-siegel-walfisz/05-ansg-zero.md
source_hash: "d056015b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Değerden sıfıra

Siegel teoremi $L(1, \chi)$ üzerinedir, ama açık formül için $\beta$ sıfırına bir sınır gerekir. $L(s, \chi)$ fonksiyonu $\beta$'daki $0$'dan $1$'deki $L(1, \chi)$'ye tırmanmak zorundadır ve eğimi büyük değildir.

::: corollary cor:ansg-zero (Gerçek bir sıfır için Siegel sınırı)
Her $\varepsilon > 0$ için öyle bir $C(\varepsilon) > 0$ sayısı vardır ki her $q > 1$ ve $q$ modülüne göre her gerçek $\chi \neq \chi_0$ karakteri için, $L(s, \chi)$'nin her gerçek $\beta$ sıfırı şunu sağlar:
$$ \beta \le 1 - C(\varepsilon) \, q^{-\varepsilon} . $$ {#eq:ansg-zero}
$\varepsilon < \frac12$ için bu ispatın verdiği sabit etkin değildir.
:::

::: proof
*İndirgemeler.* $C(\varepsilon) \le 1$ için, $\beta \le 0$ ise gösterilecek bir şey yoktur. İndüklenmiş bir karakterin $\beta > 0$ olan sıfırları, ilkel $\chi^*$ karakterininkilerdir ve onun modülü en çok $q$'dur. Bu yüzden $\chi$ ilkel olsun. $q < 8$ olan sonlu sayıda karakter vardır ve onlar için küçük bir sabit yeter. $q \ge 8$ olsun.

*1'den uzakta.* $\beta < 1 - \frac{1}{\log q}$ ise iddia geçerlidir, çünkü $\frac{1}{\log q} \ge \varepsilon q^{-\varepsilon}$'dur. Bu yine, $y = q^\varepsilon$ için, $\log y \le y$'dir.

*1'in yakınında.* $1 - \frac{1}{\log q} \le \beta < 1$ olsun. Ortalama değer teoremi gereğince $\beta$ ile $1$ arasında, $L(1, \chi) = (1 - \beta) L'(\xi, \chi)$ olan bir $\xi$ vardır. Demek ki @eq:anzr-derivative-l şunu verir:
$$ L(1, \chi) \le 3 \, (1 - \beta) \log^2 q . $$ {#eq:ansg-value-from-zero}
Solda @thm:ansg-siegel teoremini $\frac\varepsilon2$ ile, sağda ise $\log q \le \frac4\varepsilon q^{\varepsilon/4}$ eşitsizliğini kullanırız. Bu, $C'$ Siegel teoreminin sabiti olmak üzere, $1 - \beta \ge \frac{\varepsilon^2}{48} \, C'\big( \frac\varepsilon2 \big) \, q^{-\varepsilon}$ verir.
:::

$\varepsilon > \frac12$ için daha fazlasını biliyoruz. @prop:anzr-effective, $q \ge 8$ için etkin bir sabitle $1 - \beta \ge \frac{1}{355 \sqrt q \log^3 q}$ verir.

## Tek bir sıfır için üç sınır

$\beta_1$, $q$ modülüne göre bir istisnai sıfır olsun. @thm:ansg-exceptional teoreminin kötü terimi, yalnızca $\frac{1}{1 - \beta_1}$'den çok daha büyük $\log x$ için payın küçük bir kısmıdır. Tablo bu sayının ne kadar büyük olabileceğini gösterir.

| sınır | $\frac{1}{1 - \beta_1}$ en çok | sabit |
|---|---|---|
| Kısım 6.7 | $355 \sqrt q \log^3 q$ | etkin |
| Siegel | $\frac{1}{C(\varepsilon)} q^\varepsilon$, her $\varepsilon > 0$ | $\varepsilon < \frac12$ için etkin değil |
| istisnai sıfır yok | $\frac1c \log 2q$ | etkin, bütün $q$'lar için ispatlanmış değil |

$q = 10^6$ için ilk satır $9.4 \cdot 10^8$'dir ve bu, $4 \cdot 10^8$ basamaklı $x$ sayıları demektir.

## Ve geriye

Siegel teoreminin iki biçimi aynı şeyi söyler. $q$ modülüne göre bütün gerçek sıfırlar için $\beta \le 1 - C q^{-\varepsilon}$ olduğunu bildiğimizi varsayın. $\eta = \min\big( \frac C2 q^{-\varepsilon}, \frac18 \big)$ koyun. O zaman $L(s, \chi)$'nin $[1 - \eta, 1]$'de sıfırı yoktur ve durum 1'deki gibi @eq:ansg-two-below eşitsizliğini $s = 1 - \eta$'da kullanabiliriz. Sol taraf negatiftir, dolayısıyla $L(1, \chi) \ge \frac\eta2 (256 \, q)^{-6\eta}$'dır. $\eta \log q$ sınırlı olduğundan bu, en az bir sabit çarpı $q^{-\varepsilon}$'dur. Bu adım etkindir (@exr:ansg-way-back): sıfırlar için bir sabiti olan, değerler için de bir tane elde eder.

::: check chk:ansg-zero
1. Bir $q \ge 8$ için $L(1, \chi) \ge \frac{1}{10 \log q}$ olduğunu varsayın. Gerçek sıfırlar için bundan hangi sınır çıkar?
2. Geri dönüş yolu, sıfırların $1$'den, yalnızca $1 - \eta$ noktasında değil, $[1 - \eta, 1]$ aralığının tamamında uzak durmasını neden gerektirir?
:::
