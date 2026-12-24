---
title: Özet
source: content/A5-galois-theory/02-splitting-fields/summary.md
source_hash: "75aaece0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $K[x]$ içindeki $n$ dereceli bir $f$ polinomu, $L$ üzerinde bir sabitle $n$ tane doğrusal çarpanın çarpımı olduğunda $L$ üzerinde parçalanır (@def:splf-splits). $f$'nin parçalanma cismi, $f$'nin üzerinde parçalandığı ve köklerinin ürettiği bir genişlemedir (@def:splf-splitting-field).
- Kronecker kurulumu kökleri birer birer ekler; her kök $K_{i-1}[x]/(p)$ içinde bir sınıf olarak eklenir. Böylece her polinomun, derecesi en çok $n!$ olan bir parçalanma cismi vardır (@thm:splf-existence). Derece hatta $n!$'i böler. Bir parçalanma cismi sonlu, dolayısıyla cebirsel bir genişlemedir.
- $\mathbb{Q}$ üzerinde: $x^3 - 2$ polinomu derecesi 6 olan $\mathbb{Q}(\sqrt[3]{2}, \omega)$ cismini, $x^4 - 2$ polinomu derecesi 8 olan $\mathbb{Q}(\sqrt[4]{2}, i)$ cismini, $x^p - 1$ polinomu derecesi $p - 1$ olan $\mathbb{Q}(\zeta_p)$ cismini, $x^4 + 1$ polinomu derecesi 4 olan $\mathbb{Q}(\zeta_8) = \mathbb{Q}(i, \sqrt 2)$ cismini, $x^3 - 3x + 1$ polinomu derecesi 3 olan $\mathbb{Q}(2\cos\frac{2\pi}{9})$ cismini verir.
- Bir $\sigma \colon K \to K'$ izomorfizması, ancak ve ancak $\alpha'$, $m_\alpha^\sigma$ polinomunun bir kökü ise bir $K(\alpha) \to K'(\alpha')$ izomorfizmasına genişler; böyle her kök için bir tane genişleme vardır (@thm:splf-extension). Tümevarımla bu izomorfizma parçalanma cisimlerine en çok $[L : K]$ yolla genişler; kökler farklıysa tam olarak $[L : K]$ yolla genişler (@thm:splf-uniqueness). Dolayısıyla parçalanma cisimleri izomorfizma farkıyla tektir.
- $L$'nin bir K-otomorfizması, $K$ üzerindeki her polinomun $L$ içindeki köklerini permüte eder ve bir parçalanma cisminde bu permütasyonla belirlenir (@prop:splf-roots-permuted). Bir parçalanma cismi için $\lvert\operatorname{Aut}(L/K)\rvert \le [L : K]$ olur; kökler farklıysa eşitlik sağlanır (@thm:splf-aut-bound).
- $\operatorname{Aut}(\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}) \cong V_4$ olur ve bu grup işaret değişimleriyle verilir. $\operatorname{Aut}(\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}) = 1$ olur. $\operatorname{Aut}(\mathbb{Q}(\sqrt[3]{2}, \omega)/\mathbb{Q}) \cong S_3$ olur ve bu grubun elemanları, küpköklerin oluşturduğu üçgenin simetrileridir (@prop:splf-cbrt2-s3).
- Her simetrik polinom, $e_1, \dots, e_n$ temel simetrik polinomları cinsinden tek türlü bir polinom olarak yazılır (@thm:splf-symmetric-fundamental). İspat, baş terimi $c\,e_1^{a_1 - a_2}\cdots e_n^{a_n}$ ile yok eder. Böylece $f \in K[x]$ polinomunun köklerinin simetrik bir ifadesi $K$ içindedir; örneğin $x^3 + y^3 + z^3 = e_1^3 - 3e_1e_2 + 3e_3$.
- Newton özdeşlikleri $p_m - e_1p_{m-1} + \dots + (-1)^m m\,e_m = 0$, kuvvet toplamlarını $e_k$'lerden ve $e_k$'leri kuvvet toplamlarından verir (@prop:splf-newton-identities).
- $\operatorname{Res}(f, g) = a^n\prod g(\alpha_i)$ ile verilen resültant, ancak ve ancak $f$ ile $g$ polinomlarının ortak bir kökü varsa 0 olur; ayrıca Sylvester matrisinin determinantıdır. $\operatorname{Res}_x(f(x), g(y - x)) = \prod(y - \alpha_i - \beta_j)$ olur (@prop:splf-resultant-sum). Bu da $\sqrt 2 + \sqrt[3]{3}$ için $y^6 - 6y^4 - 6y^3 + 12y^2 - 36y + 1$ polinomunu verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f^\sigma$ | $f$ polinomunun her katsayısına $\sigma$ uygulanarak elde edilen polinom | @sec:splf-extend |
| $\operatorname{Aut}(L/K)$ | bir $L/K$ cisim genişlemesinin K-otomorfizmalarının grubu | @sec:splf-automorphisms |
| $e_k$ | $x_1, \dots, x_n$ değişkenlerindeki $k$. temel simetrik polinom | @sec:splf-symmetric |
| $p_k$ | $x_1^k + \dots + x_n^k$ kuvvet toplamı | @sec:splf-symmetric |
| $\operatorname{Res}(f, g)$ | $f$ ve $g$ polinomlarının resültantı | @sec:splf-symmetric |
| $S(f, g)$ | $f$ ve $g$ polinomlarının Sylvester matrisi | @sec:splf-symmetric |
