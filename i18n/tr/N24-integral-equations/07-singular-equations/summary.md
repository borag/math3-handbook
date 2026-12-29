---
title: Özet
source: content/N24-integral-equations/07-singular-equations/summary.md
source_hash: "1fe43e9d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir akımdaki düz levha, bir aralık üzerinde esas değerli bir denkleme götürür. Denklemin sonsuz çoklukta çözümü vardır. Yoğunluğun arka kenarda sonlu olması koşulu birini seçer ve $2\pi\alpha$ kaldırma katsayısını verir (@ex:siec-plate, @eq:siec-lift).
- Kapalı bir eğri üzerinde, $a^2 \ne b^2$ olan sabitlerle $a\varphi + bS\varphi = f$ denkleminin tek çözümü $\frac{af - bSf}{a^2 - b^2}$'dir, çünkü $S^2 = I$'dır. $a^2 = b^2$ için hem varlık hem teklik, sonsuz boyutta, bozulur (@thm:siec-constant).
- $[a, S] = aS - Sa$ komütatörü, her sürekli $a$ için $L^2(\Gamma)$ üzerinde kompakttır (@lem:siec-commutator). Demek ki her yerde $a^2 \ne b^2$ olan sürekli katsayılar ve zayıf tekilliği olan bir $k$ çekirdeği için $A = aI + bS + K$ operatörünün bir düzenlileştiricisi $\frac{1}{a^2 - b^2}(aI - bS)$'dir. $A$ bir Fredholm operatörüdür (@thm:siec-fredholm).
- Ancak ve ancak homojen devrik denklemin her $\psi$ çözümü için $\int_\Gamma f\psi \, dt = 0$ ise $A\varphi = f$'nin bir çözümü vardır. İki sıfır uzayının boyutları sonludur ve farklı olabilir (@thm:siec-solvability, @ex:siec-solvability). Hölder verileri için $L^2(\Gamma)$'daki çözümler Hölder süreklidir (@prop:siec-regularity).
- Aralık üzerinde $T$, $\frac{T_n}{\sqrt{1 - t^2}}$'yi $U_{n-1}$'e ve $\sqrt{1 - t^2} \, U_{n-1}$'i $-T_n$'ye gönderir (@prop:siec-chebyshev). Ağırlıklı $\mathcal{L}$ uzayını kendi üzerine gönderir ve sıfır uzayını $\frac{1}{\sqrt{1 - t^2}}$ gerer (@thm:siec-finite-hilbert).
- Bir $f$ Hölder fonksiyonu için $T\varphi = f$'nin çözümlerinden tam olarak biri verilen bir uçta sınırlıdır. Ancak ve ancak $\int \frac{f(t)}{\sqrt{1 - t^2}} \, dt = 0$ ise iki uçta da sınırlı bir çözüm vardır (@thm:siec-finite-hilbert). Eğri bir kanat için bu, kaldırma kuvvetini bir integralle verir (@eq:siec-wing-lift).
- $L$ logaritmik operatörü, $\frac{T_n}{\sqrt{1 - t^2}}$'yi $n \ge 1$ için $\frac1n T_n$'ye, $n = 0$ için $\log 2$'ye gönderir (@prop:siec-log-chebyshev). $\ell$ uzunluğunda bir aralık üzerinde Symm denklemi ancak ve ancak $\ell \ne 4$ ise tek türlü çözülebilir (@thm:siec-symm). Aralığın kapasitesi $\frac\ell4$'tür.
- Kapalı bir eğri üzerinde $S_0$, $L^2(\Gamma)$'yı $H^1(\Gamma)$ üzerine ancak ve ancak kapasite 1 değilse gönderir (@thm:siec-symm-curve).
- $\frac{1}{(t - x)^2}$ çekirdekli bir sonlu kısım integrali, bir esas değerin türevidir. $N$ operatörü $\sqrt{1 - t^2} \, U_n$'yi $-(n + 1)U_n$'ye gönderir ve denkleminin, uçlarda 0 olan tam olarak bir çözümü vardır (@prop:siec-hypersingular). Sabit basınç altındaki bir çatlak bir elips olacak biçimde açılır ve ucun önündeki gerilme, uzaklığın karekökünün tersi gibi büyür (@ex:siec-crack).
- Aralık üzerindeki üç denklemin her birini birkaç satırlık bir program çözer (@alg:siec-airfoil, @alg:siec-symm, @alg:siec-crack).

| Denklem | Serbest sabitler | $f$ üzerindeki koşullar |
| --- | --- | --- |
| Kapalı eğri, $a\varphi + bS\varphi = f$ ve $a^2 \ne b^2$ olan sabitler | 0 | 0 |
| Aynısı, $a$, $b$ fonksiyonları ve $K$ ile | $\dim \ker A$ | $\dim \ker A^{\mathsf T}$ |
| Aralık, $\mathcal{L}$'de $T\varphi = f$ | 1 | 0 |
| Aralık, $T\varphi = f$, verilen bir uçta sınırlı, $f$ Hölder | 0 | 0 |
| Aralık, $T\varphi = f$, iki uçta da sınırlı, $f$ Hölder | 0 | 1 |
| Aralık, $\ell \ne 4$ ile $L\varphi = f$, $f$ @eq:siec-symm-data içindeki gibi | 0 | 0 |
| Aralık, $\ell = 4$ ile $L\varphi = f$, $f$ @eq:siec-symm-data içindeki gibi | 1 | 1 |
| Aralık, $\varphi(\pm 1) = 0$ ile $N\varphi = f$, $f$ Hölder | 0 | 0 |

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\alpha$ | kanat probleminde levha ile sürati $U$ olan akım arasındaki açı; başka yerde bir Hölder üssü | @sec:siec-opening |
| $\gamma(x)$ | kanattaki girdap tabakasının şiddeti | @sec:siec-opening |
| $C_L$ | kaldırma katsayısı | @sec:siec-opening |
| $S$ | Bölüm 6'nın tekil Cauchy operatörü; kapalı bir eğri üzerinde $S^2 = I$ | @sec:siec-constant |
| $\mathcal{H}h$, $M$ | $\frac{1}{2\pi}\cot\frac{\sigma - s}{2}$ çekirdekli operatörün $h$'ye uygulanması ve bir fonksiyonun bir periyot üzerindeki ortalaması | @sec:siec-constant |
| $[a, S]$ | $aS - Sa$ komütatörü | @sec:siec-regularizer |
| $K$, $k$ | bir integral operatörü ve zayıf tekilliği olan çekirdeği | @sec:siec-regularizer |
| $A$, $B$ | $aI + bS + K$ operatörü ve onun düzenlileştiricisi | @sec:siec-regularizer |
| $A^{\mathsf T}$ | $\int_\Gamma \varphi\psi \, dt$ eşlemesi için devrik operatör | @sec:siec-solvability |
| $\theta(t)$ | bir eğri üzerinde, karmaşık sayı olarak $t$'deki birim teğet vektör | @sec:siec-regularizer |
| $T$ | sonlu Hilbert dönüşümü, $\frac1\pi \operatorname{PV} \int_{-1}^1 \frac{\varphi(t)}{t - x} \, dt$ | @sec:siec-interval |
| $T_n$, $U_n$ | birinci tür ve ikinci tür Chebyshev polinomları | @sec:siec-interval |
| $\mathcal{L}$ | $\int_{-1}^1 \lvert\varphi\rvert^2 \sqrt{1 - t^2} \, dt < \infty$ olan fonksiyonlar | @sec:siec-interval |
| $L$ | logaritmik operatör, $-\frac1\pi \int_{-1}^1 \log\lvert x - t\rvert \, \varphi(t) \, dt$ | @sec:siec-logarithm |
| $J$, $h$, $\ell$ | bir aralık, yarı uzunluğu ve uzunluğu | @sec:siec-logarithm |
| $S_0$, $c(\Gamma)$ | Bölüm 5'in $\Gamma$ üzerindeki logaritmik operatörü ve kapasite | @sec:siec-logarithm |
| $H^1(\Gamma)$ | $\Gamma$ üzerinde $\sum (1 + n^2) \lvert \hat f_n \rvert^2 < \infty$ olan fonksiyonlar | @sec:siec-logarithm |
| $\operatorname{FP}$ | ıraksak bir integralin sonlu kısmı | @sec:siec-hypersingular |
| $\mathcal{D}$ | $\varphi(\pm 1) = 0$ ve $\varphi' \in \mathcal{L}$ olan, $\varphi'$'si yerel Hölder sürekli fonksiyonlar | @sec:siec-hypersingular |
| $N$ | $\frac1\pi \operatorname{FP} \int_{-1}^1 \frac{\varphi(t)}{(t - x)^2} \, dt$ operatörü | @sec:siec-hypersingular |
| $\delta$, $\sigma$, $p$, $\kappa$ | çatlağın açıklığı, gerilme, basınç ve malzemenin bir sabiti | @sec:siec-hypersingular |
