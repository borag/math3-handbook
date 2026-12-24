---
title: "Özet"
source: content/C6-signal-processing/05-z-transform/summary.md
source_hash: "a054a22d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $X(z) = \sum_n x[n] z^{-n}$ z dönüşümü, boş olabilen bir dairesel halka üzerinde bir Laurent serisidir. Formül ve dairesel halka birlikte sinyali, bir integralle ya da rezidülerle, belirler (@def:ztrf-z-transform, @prop:ztrf-region, @thm:ztrf-inversion).
- Bir gecikme $z^{-1}$ ile çarpar ve bir evrişim bir çarpım olur (@prop:ztrf-rules).
- Geçmişi sıfır olan bir özyinelemenin aktarım fonksiyonu $H = B/A$'dır. Darbe yanıtı, sonlu sayıda örnek dışında, $n$'nin polinomlarıyla kutupların kuvvetlerinin çarpımlarının bir toplamıdır (@def:ztrf-transfer-function, @thm:ztrf-rational).
- En sade biçimde, ancak ve ancak sıfırdan farklı bütün kutuplar $|z| < 1$'deyse kararlıdır. Schur ve Cohn testi buna katsayılardan karar verir (@thm:ztrf-stability, @thm:ztrf-schur-cohn, @alg:ztrf-schur-cohn).
- Kazanç, sıfırlara ve kutuplara uzaklıkların bir oranıdır. Bir çentiğin çember üzerinde sıfırları ve onların yakınında kutupları vardır. Bir tüm geçiren filtrenin kazancı $1$'dir (@prop:ztrf-distances, @def:ztrf-notch, @def:ztrf-all-pass, @prop:ztrf-all-pass).
- Bir $R \ge 0$ trigonometrik polinomu, sonlu bir filtrenin kazancının karesidir. Bütün sıfırları kapalı diskte olan çarpan minimum fazlıdır ve enerjisi en erken olandır (@thm:ztrf-fejer-riesz, @alg:ztrf-spectral-factor, @def:ztrf-minimum-phase, @prop:ztrf-energy-delay).
- Butterworth filtresinin kutupları bir yarım çember üzerindedir. $s = \frac{z-1}{z+1}$ dönüşümü onu, $\Omega = \tan\frac\omega2$ ile, aynı mertebeden kararlı bir özyinelemeye çevirir (@def:ztrf-butterworth, @prop:ztrf-butterworth, @prop:ztrf-bilinear, @alg:ztrf-bilinear).
- Yuvarlama basit bir kutbu, hatanın öteki kutuplara uzaklıkların çarpımına oranı kadar kaydırır. İkinci mertebeden bölümler bu uzaklıkları büyük tutar (@prop:ztrf-sensitivity, @def:ztrf-sections, @alg:ztrf-sections).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $X(z)$ | $x$ sinyalinin z dönüşümü | @sec:ztrf-transform |
| $H(z)$ | bir filtrenin aktarım fonksiyonu | @sec:ztrf-difference |
| $A(z)$ | $H$ aktarım fonksiyonunun paydası | @sec:ztrf-difference |
| $B(z)$ | $H$ aktarım fonksiyonunun payı | @sec:ztrf-difference |
| $P^*(z)$ | ters çevrilmiş $z^N\, \overline{P(1/\bar z)}$ polinomu | @sec:ztrf-stability |
| $\gamma_n$ | Schur ve Cohn'un test sayıları | @sec:ztrf-stability |
| $H_p(z)$ | kutbu $p$ olan tüm geçiren filtre | @sec:ztrf-geometry |
| $\Omega$ | sürekli zamanda frekans | @sec:ztrf-bilinear |
| $\Omega_c$ | sürekli zamanda bir filtrenin kesim frekansı | @sec:ztrf-bilinear |
