---
title: Özet
source: content/A5-galois-theory/07-cyclotomic/summary.md
source_hash: "8238e35f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir cisimdeki $n$. dereceden birim kökler devirli bir grup oluşturur. Karakteristik $n$'yi bölmediğinde, $x^n - 1$ polinomunun parçalanma cisminde bunlardan $n$ tane vardır (@prop:cycl-roots-cyclic). $\mathbb{Q}(\zeta_n)$ siklotomik cismi, $x^n - 1$ polinomunun $\mathbb{Q}$ üzerindeki parçalanma cismidir (@sec:cycl-roots).
- $\Phi_n$ siklotomik polinomu, ilkel $n$. dereceden kökler $\zeta$ üzerinden $x - \zeta$ çarpanlarının çarpımıdır (@def:cycl-cyclotomic-polynomial). $x^n - 1 = \prod_{d \mid n}\Phi_d$ eşitliğini sağlar (@prop:cycl-product), moniktir ve tam sayı katsayılıdır (@thm:cycl-integer-coeffs).
- $n < 105$ için $\Phi_n$ polinomunun katsayıları $0$ ve $\pm 1$'dir, ama $\Phi_{105}$ polinomunun $x^7$ ve $x^{41}$ katsayıları $-2$'dir (@prop:cycl-phi105).
- $\Phi_n$, $\mathbb{Q}$ üzerinde indirgenemezdir, bu yüzden $[\mathbb{Q}(\zeta_n) : \mathbb{Q}] = \varphi(n)$ olur (@thm:cycl-irreducible). İspat, $n$'yi bölmeyen her $p$ asalı için $p$ modülünde indirgeme yapar ve $\zeta^p$ elemanının $\zeta$ elemanının bir eşleniği olduğunu göstermek için Frobenius dönüşümünü kullanır.
- $\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) \cong (\mathbb{Z}/n\mathbb{Z})^\times$ ve $\sigma_a(\zeta) = \zeta^a$ olur (@thm:cycl-galois-group). $\mathbb{Q}(\zeta_m)$ ile $\mathbb{Q}(\zeta_n)$ cisimlerinin bileşik cismi $\mathbb{Q}(\zeta_{\operatorname{lcm}(m,n)})$, kesişimleri ise $\mathbb{Q}(\zeta_{\gcd(m,n)})$ cismidir (@prop:cycl-compositum).
- Gauss periyodu, $(\mathbb{Z}/p\mathbb{Z})^\times$ grubunun bir $H$ alt grubunun bir yan kümesi üzerinden alınan $\zeta_p^a$ toplamıdır (@def:cycl-gauss-period). $H$'nin sabit cismini üretir ve eşlenikleri öbür periyotlardır (@prop:cycl-periods-fixed).
- $p = 17$ için uzunlukları 8, 4 ve 2 olan periyotlar dört ikinci dereceden denklemle bulunur (@prop:cycl-periods-17). Bu denklemler, $16\cos(2\pi/17)$ için Gauss formülünü verir (@ex:cycl-gauss-formula). Düzgün $n$-gen, ancak ve ancak $\varphi(n)$ sayısı 2'nin bir kuvveti ise çizilebilir (@thm:cycl-gauss-wantzel).
- $p$ tek sayı olan bir asal olsun. Kareler periyodundan kare olmayanlar periyodunu çıkarınca elde edilen sayının karesi $p^* = (-1)^{(p-1)/2}p$ olur, bu yüzden $\mathbb{Q}(\zeta_p)$ cisminin kuadratik alt cismi $\mathbb{Q}(\sqrt{p^*})$ cismidir (@prop:cycl-quadratic-subfield). Her kuadratik cisim bir siklotomik cismin içinde yer alır (@cor:cycl-quadratic-cyclotomic).
- Abel genişlemesi, grubu değişmeli olan bir Galois genişlemesidir (@def:cycl-abelian-extension). Bir siklotomik cismin her alt cismi $\mathbb{Q}$ üzerinde bir Abel genişlemesidir. İspatsız verilen Kronecker-Weber teoremi bunun karşıtını söyler (@thm:cycl-kronecker-weber).
- $n$'yi bölmeyen bir $q$ asalı için, $q$ modülünde indirgenen $\Phi_n$ polinomu, derecesi $e$ olan $\varphi(n)/e$ tane farklı indirgenemez polinomun çarpımıdır. Burada $e$, $q$ sayısının $n$ modülündeki mertebesidir (@thm:cycl-mod-q). $n$'yi bölmeyen ve $\Phi_n(a)$ sayısını bölen bir $q$ asalı için $q \equiv 1 \pmod n$ olur ve böyle sonsuz çoklukta asal vardır (@prop:cycl-primes-1-mod-n).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Phi_n(x)$ | $n$. siklotomik polinom; ilkel $n$. dereceden birim kökler $\zeta$ üzerinden $x - \zeta$ çarpanlarının çarpımı | @sec:cycl-polynomials |
| $\varphi(n)$ | Euler phi fonksiyonu: $1 \le k \le n$ koşulunu sağlayan ve $n$ ile aralarında asal olan $k$ sayılarının sayısı | @sec:cycl-roots |
| $(\mathbb{Z}/n\mathbb{Z})^{\times}$ | $n$ modülünde tersinir elemanlar; tersi olan sınıflar | @sec:cycl-galois |
