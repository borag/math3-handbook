---
title: "Özet"
source: content/A10-homological-algebra/05-ext-tor/summary.md
source_hash: "d35ef69a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\operatorname{Tor}_i^R(M, N)$ ve $\operatorname{Ext}_R^i(M, N)$, $\otimes$ ve $\operatorname{Hom}$'un türetilmiş funktörleridir. İki değişkenden herhangi birinin çözülümünü alabiliriz (@thm:exto-tor-balance, @thm:exto-ext-balance).
- $N$, ancak ve ancak bütün sonlu üreteçli $I$ sağ idealleri için $\operatorname{Tor}_1^R(R/I, N) = 0$ ise düzdür (@thm:exto-flat). Ancak ve ancak $\operatorname{Ext}_R^{n+1}(M, -) = 0$ ise $\operatorname{pd} M \leq n$'dir (@prop:exto-dimension).
- $\operatorname{Ext}^1(A, B)$, Baer toplamıyla, $A$'nın $B$ ile genişlemelerinin sınıflarının grubudur (@thm:exto-extensions, @thm:exto-baer-sum). $\operatorname{Ext}^n(A, B)$, $n$ iç terimli tam dizilerin sınıflarından oluşur (@thm:exto-yoneda) ve çarpım, eklemedir (@prop:exto-yoneda-product).
- Bir düzenli dizinin Koszul kompleksi bir çözülümdür (@thm:exto-koszul-regular). $S = k[x_1, \dots, x_n]$ üzerinde $\operatorname{Tor}_i^S(k, M)$'yi hesaplar ve bu, $i > n$ için $0$'dır (@cor:exto-koszul-tor).
- Devirli modüller global boyutu belirler (@thm:exto-cyclic-test) ve $\operatorname{gl.dim} R[x] = \operatorname{gl.dim} R + 1$'dir (@thm:exto-polynomial-ring).
- $k[x_1, \dots, x_n]$ üzerindeki her sonlu üreteçli modülün, uzunluğu en çok $n$ olan sonlu üreteçli bir serbest çözülümü vardır (@thm:exto-hilbert). Minimal dereceli çözülümde $\beta_{ij} = \dim_k \operatorname{Tor}_i^S(k, M)_j$'dir (@prop:exto-minimal-graded).
- Bir esas ideal bölgesi üzerinde $H(C \otimes D)$ ve $H(C \otimes M)$, $\otimes$ ve $\operatorname{Tor}_1$ ile, $H(\operatorname{Hom}(C, M))$ ise $\operatorname{Hom}$ ve $\operatorname{Ext}^1$ ile verilir. Diziler doğaldır, parçalanmaları ise doğal değildir (@thm:exto-kunneth, @thm:exto-universal-coefficients).

## Simgeler

| Simge | Anlamı | Kısım |
| --- | --- | --- |
| $\operatorname{Tor}_i^R(M, N)$ | tensör çarpımının sol türetilmiş funktörleri | @sec:exto-tor |
| $\operatorname{Ext}^i_R(M, N)$ | Hom'un sağ türetilmiş funktörleri | @sec:exto-ext |
| $\varepsilon_n$ | $(-1)^{n(n+1)/2}$ işareti | @sec:exto-ext |
| $c(\xi)$ | bir genişlemenin sınıfı | @sec:exto-extensions |
| $K(x_1, \dots, x_n)$ | bir dizinin Koszul kompleksi | @sec:exto-koszul |
| $H_i(x_1, \dots, x_n; M)$ | katsayıları $M$'de olan Koszul homolojisi | @sec:exto-koszul |
| $\operatorname{gl.dim} R$ | bir halkanın global boyutu | @sec:exto-global |
| $S(-a)$ | üreteci $a$ derecesinde olan serbest dereceli modül | @sec:exto-hilbert |
| $\beta_{ij}$ | bir modülün dereceli Betti sayıları | @sec:exto-hilbert |
