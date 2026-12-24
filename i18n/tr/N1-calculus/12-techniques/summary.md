---
title: Özet
source: content/N1-calculus/12-techniques/summary.md
source_hash: "f975f466"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Ters türev tablosundaki her satırın bir gerekçesi vardır: Bölüm 7 ya da Bölüm 16'daki bir türev (@prop:tech-table). Doğrusal kural, $g'/g$ için kural ve $g^r g'$ için kural tabloyu genişletir. Aynı integralin, birbirinden görünüşte farklı ama bir sabit kadar farklı olan ters türevleri olabilir.
- Her rasyonel fonksiyon, bir polinom ile $\frac{A}{(x - a)^k}$ ve $\frac{Bx + C}{(x^2 + px + q)^k}$ biçimindeki basit parçaların toplamıdır (@thm:partial-fractions). Bu yüzden rasyonel fonksiyonlardan, $\ln$ ve $\arctan$ fonksiyonlarından oluşan bir ters türevi vardır (@cor:tech-rational-antiderivative). Payın derecesi küçük değilse önce bölün.
- Yarım açı formülleri $\sin$ ve $\cos$ kuvvetlerinin integralini verir. $x = \sin \theta$ değişken değiştirmesi $\sqrt{1 - x^2}$ ifadesini, $x = \tan \theta$ değişken değiştirmesi ise $1 + x^2$ ifadesini ortadan kaldırır. Karekökün işaretini kontrol edin.
- Has olmayan integral, $[a, b]$ üzerindeki integrallerin $b \to \infty$ iken ya da bir uç, $f$'nin sınırsız olduğu bir noktaya yakınsarken limitidir (@def:improper-integral). İki ucu da has olmayan bir integralde aralığı bölün ve iki bağımsız limit alın. $\int_1^\infty x^{-p}$ integrali $p > 1$ için yakınsar, $\int_0^1 x^{-p}$ integrali ise $p < 1$ için yakınsar.
- $0 \le f \le g$ için $\int g$ integralinin yakınsaklığı, $\int f$ integralinin yakınsaklığını verir (@prop:improper-comparison). Mutlak yakınsaklık yakınsaklığı gerektirir (@prop:tech-absolute-convergence), ama tersi doğru değildir.
- İntegral testi: $f \ge 0$ azalan ise $\sum f(k)$ ile $\int_1^\infty f$ birlikte yakınsar ve toplamın kuyruğu iki integralin arasında kalır (@thm:integral-test). Bu test, $\varepsilon_n \approx \frac{1}{2n}$ olmak üzere $H_n = \ln n + \gamma + \varepsilon_n$ eşitliğini ve $\gamma \approx 0.5772$ olan Euler sabitini verir (@cor:euler-constant).
- $\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt \pi$ (@thm:gaussian-integral). İspat, integral işareti altında türev alır (@lem:tech-differentiate-under).
- $\Gamma(x) = \int_0^\infty t^{x-1} e^{-t} \, dt$ ile tanımlanan gama fonksiyonu $\Gamma(n + 1) = n!$ ve $\Gamma(\tfrac12) = \sqrt \pi$ eşitliklerini sağlar (@def:gamma-function, @prop:gamma-factorial).
- Wallis çarpımı $\frac21 \cdot \frac23 \cdot \frac43 \cdot \frac45 \cdots = \frac\pi2$, $\sin^n$ integrallerinden çıkar (@thm:wallis-product). Stirling formülü $n! \sim \sqrt{2\pi n} \, (n/e)^n$, $\ln$ altındaki yamuklardan çıkar ve sabiti Wallis çarpımından gelir (@thm:stirling).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\int_{a}^{\infty} f$ | $f$'nin $[a, \infty)$ üzerindeki has olmayan integrali; $[a, b]$ üzerindeki integrallerin $b \to \infty$ iken limiti | @sec:tech-improper |
| $\gamma$ | Euler sabiti; $H_n - \ln n$ ifadesinin limiti, yaklaşık 0.5772 | @sec:tech-integral-test |
| $\Gamma(x)$ | gama fonksiyonu; $t^{x - 1} e^{-t}$ ifadesinin $(0, \infty)$ üzerindeki integrali, $\Gamma(n + 1) = n!$ | @sec:tech-gamma-stirling |
