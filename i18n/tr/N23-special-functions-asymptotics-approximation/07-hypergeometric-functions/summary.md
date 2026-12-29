---
title: Özet
source: content/N23-special-functions-asymptotics-approximation/07-hypergeometric-functions/summary.md
source_hash: "99933029"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Komşu iki terimin oranı $n$'nin rasyonel bir fonksiyonuysa seri hipergeometriktir. $\frac{(n + a)(n + b)}{(n + c)(n + 1)} z$ oranı $F(a, b; c; z)$'ye aittir (@def:hygf-gauss). Logaritma, arksinüs, bütün kuvvetler ve $K$ eliptik integrali özel durumlardır.
- $\operatorname{Re} c > \operatorname{Re} b > 0$ için fonksiyon Euler integralidir (@thm:hygf-euler-integral). Bütün $a$, $b$ ve bütün $c \notin \{0, -1, -2, \dots\}$ için $\mathbb{C} \setminus [1, \infty)$'a, parametrelere göre de holomorf olan bir devamı vardır (@thm:hygf-continuation). Demek ki parametrelerin bir açık kümesi için geçerli olan bir özdeşlik bütün parametreler için geçerlidir.
- $\operatorname{Re}(c - a - b) > 0$ ise $F(a, b; c; 1) = \frac{\Gamma(c) \Gamma(c - a - b)}{\Gamma(c - a) \Gamma(c - b)}$'dir (@thm:hygf-gauss). $a = -n$ için bu, $\frac{(c - b)_n}{(c)_n}$ Vandermonde toplamıdır (@cor:hygf-vandermonde).
- Pfaff ve Euler dönüşümleri $F(a, b; c; z) = (1 - z)^{-a} F(a, c - b; c; \frac{z}{z - 1}) = (1 - z)^{c-a-b} F(c - a, c - b; c; z)$'dir (@thm:hygf-pfaff-euler).
- $F$, $z(1 - z) w'' + (c - (a + b + 1) z) w' - ab w = 0$ denklemini çözer ve $z^{1-c} F(a - c + 1, b - c + 1; 2 - c; z)$ ikinci bir çözümdür (@prop:hygf-ode). $F$'nin herhangi iki komşusunun $F$ ile doğrusal bir bağıntısı vardır (@prop:hygf-contiguous).
- $c - a - b$ bir tam sayı değilse $F$, 1'de basit bir davranışı olan iki çözümün bir birleşimidir (@thm:hygf-connection-one). $a - b$ bir tam sayı değilse $\infty$'da aynı türden bir formül vardır (@thm:hygf-connection-infinity). $c = a + b$ için bir logaritma ortaya çıkar (@prop:hygf-logarithm) ve $k \to 1^-$ iken $K(k) = \ln \frac{4}{k'} + o(1)$'dir.
- $c = 2b$ için bir karesel dönüşüm $\frac{4z}{(1 + z)^2}$ ile $z^2$'yi birbirine bağlar (@thm:hygf-quadratic). $K$ için bu, Landen dönüşümüdür ve $K(k) = \frac{\pi}{2 M(1, k')}$ verir (@cor:hygf-landen). Teta fonksiyonlarıyla, $k = \vartheta_2(q)^2/\vartheta_3(q)^2$ için $K(k) = \frac\pi2 \vartheta_3(q)^2$'dir (@prop:hygf-theta).
- $M$ ve $U$ konfluent fonksiyonları (@def:hygf-confluent) $z w'' + (c - z) w' - a w = 0$ denklemini çözer ve $M(a, c, z) = e^z M(c - a, c, -z)$'dir (@prop:hygf-kummer). Watson lemması karmaşık bir üsle de geçerlidir (@lem:hygf-watson). $\operatorname{Re} a > 0$ ve $|\arg z| \le \frac{3\pi}2 - \delta$ için $U \sim z^{-a} \sum \frac{(a)_n (a - c + 1)_n}{n!} (-z)^{-n}$'yi ve sağ yarı düzlemde $M \sim \frac{\Gamma(c)}{\Gamma(a)} e^z z^{a-c}(1 + \cdots)$'yi verir (@thm:hygf-confluent-asymptotic).
- $\frac{\Gamma(a) \Gamma(b)}{\Gamma(c)} F(a, b; c; z)$, $\frac{\Gamma(a + s) \Gamma(b + s) \Gamma(-s)}{\Gamma(c + s)} (-z)^s$'nin kutupları ayıran bir yol üzerindeki integralinin $2\pi i$'ye bölümüdür (@thm:hygf-barnes). Dört gama fonksiyonunun çarpımının integralinin kapalı bir biçimi vardır (@thm:hygf-barnes-lemma).
- ${}_pF_q$ serisinin üstte $p$, altta $q$ parametresi vardır (@def:hygf-general). Pfaff-Saalschütz toplamı, alttaki parametrelerin toplamı 1 artı üsttekilerin toplamıysa, 1'de sonlu bir ${}_3F_2$'yi hesaplar (@thm:hygf-saalschutz).
- Hesap için $z$, $1 - z$, $\frac1z$, $\frac{z}{z - 1}$, $\frac{1}{1 - z}$, $1 - \frac1z$ altı argümanından mutlak değeri en küçük olanı alın (@alg:hygf-choice). $e^{\pm i\pi/3}$ yakınında hiçbiri küçük değildir. Parametrelerin bir farkı neredeyse tam sayıysa basamaklar kaybolur (@pit:hygf-near-integer).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $K(k)$ | $k$ modüllü birinci tür tam eliptik integral | @sec:hygf-opening |
| $T_0$ | bir sarkacın küçük salınımlarının periyodu | @sec:hygf-opening |
| $F(a, b; c; z)$ | hipergeometrik fonksiyon ve $\mathbb{C} \setminus [1, \infty)$'a devamı | @sec:hygf-series |
| $u_n$ | bir hipergeometrik seride $z^n$'nin katsayısı | @sec:hygf-series |
| $\theta$ | $z \frac{d}{dz}$ operatörü | @sec:hygf-ode |
| $D$ | $(-\infty, 0]$ ve $[1, \infty)$ çıkarılmış düzlem | @sec:hygf-ode |
| $F(a + 1)$ | bir parametresi değişmiş $F$ fonksiyonu, burada $a$ yerine $a + 1$ | @sec:hygf-ode |
| $G_1$, $G_2$ | 1'de basit bir davranışı olan iki çözüm | @sec:hygf-connection |
| $C_1$, $C_2$ | $F$'de $G_1$ ve $G_2$'nin katsayıları | @sec:hygf-connection |
| $k'$ | $\sqrt{1 - k^2}$ sayısı | @sec:hygf-connection |
| $M(\alpha, \beta)$ | iki pozitif sayının aritmetik-geometrik ortalaması | @sec:hygf-quadratic |
| $\vartheta_2$, $\vartheta_3$, $\vartheta_4$ | $q$'nun teta fonksiyonları | @sec:hygf-quadratic |
| $M(a, c, z)$ | Kummer'in konfluent fonksiyonu, üç argümanlı | @sec:hygf-confluent |
| $U(a, c, z)$ | Tricomi'nin konfluent fonksiyonu | @sec:hygf-confluent |
| $\Phi(s)$ | Barnes integralinde integral işareti altındaki gama fonksiyonları ile bir kuvvetin çarpımı | @sec:hygf-barnes |
| $L$ | $-i\infty$'dan $i\infty$'a giden ve $\Phi$'nin kutuplarını ayıran bir yol | @sec:hygf-barnes |
| ${}_pF_q$ | genelleştirilmiş hipergeometrik seri | @sec:hygf-saalschutz |
