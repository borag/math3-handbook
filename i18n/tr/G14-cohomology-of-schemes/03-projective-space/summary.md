---
title: "Özet"
source: content/G14-cohomology-of-schemes/03-projective-space/summary.md
source_hash: "22c599fa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathcal{O}(m)$'nin Čech kompleksi, $x^a$ tek terimlileri üzerinden $C_{N(a)}^\bullet$ komplekslerinin bir toplamıdır. Yalnızca $N(a) = \varnothing$ ve $N(a) = \{0, \dots, n\}$ kohomoloji verir (@thm:cpsp-cohomology).
- Demek ki $H^0(\mathbb{P}^n_A, \mathcal{O}(m))$'nin tabanı derecesi $m$ olan tek terimliler, $H^n$'nin tabanı bütün üsleri negatif olan tek terimlilerdir ve öteki bütün gruplar $0$'dır. Bu, her $A$ halkası üzerinde geçerlidir ve taban değişimiyle değişmelidir.
- $\mathcal{O}(m)$'nin Euler karakteristiği, $m$'nin bir polinomu olarak $\binom{m+n}{n}$'dir (@cor:cpsp-numbers).
- $H^0(\mathcal{O}(m)) \times H^n(\mathcal{O}(-m-n-1)) \to A\eta$ çarpımı mükemmeldir (@thm:cpsp-pairing). $\mathcal{O}(-n-1)$'in yerine $\omega$ konulursa, koordinatlara bağlı olmayan bir iz dönüşümü vardır (@prop:cpsp-trace).
- Boyutu $D \geq 1$ olan bir $X$ tam kesişimi için $\mathcal{O}_X(m)$'nin yalnızca $H^0$ ve $H^D$ grupları sıfırdan farklı olabilir ve $X$ üzerindeki bütün formlar $\mathbb{P}^n$'den gelir (@thm:cpsp-intersection). Demek ki $X$ bağlantılıdır (@cor:cpsp-connected).
- Bott formülü: $h^q(\Omega^p(m))$ yalnızca $q = 0$ ve $m > p$ için, $q = p$ ve $m = 0$ için ve $q = n$ ve $m < p - n$ için sıfırdan farklıdır (@thm:cpsp-bott).
- $\mathbb{P}^1_k$ üzerindeki her vektör demeti, sıra farkıyla biricik olarak, doğru demetlerinin bir toplamıdır (@thm:cpsp-splitting). Geçiş matrisi üzerindeki satır ve sütun işlemleri parçalanma tipini bulur (@cor:cpsp-matrix).
- $\mathbb{P}^n_k$ üzerinde bir vektör demeti, ancak ve ancak $0 < i < n$ olan $H^i(\mathcal{E}(m))$ gruplarının hepsi $0$ ise doğru demetlerinin bir toplamıdır (@thm:cpsp-horrocks).
- $\pi : \mathbb{P}(\mathcal{E}) \to Y$ için $\pi_\ast\mathcal{O}(m) = \operatorname{Sym}^m\mathcal{E}$'dir ve $\mathcal{O}(m)$'nin başka tek direkt görüntüsü $R^{r-1}\pi_\ast\mathcal{O}(m)$'dir (@thm:cpsp-projective-bundle).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $h^i(\mathcal{F})$ | $H^i(X, \mathcal{F})$'nin $k$ cismi üzerindeki boyutu | @sec:cpsp-opening |
| $N(a)$ | $a_j < 0$ olan $j$ yerlerinin kümesi | @sec:cpsp-cohomology |
| $C_N^\bullet$ | Čech kompleksinin, $N(a) = N$ olan tek terimlilere ait parçası | @sec:cpsp-cohomology |
| $\chi(\mathcal{O}(m))$ | $\sum_i (-1)^ih^i(\mathcal{O}(m))$ Euler karakteristiği | @sec:cpsp-cohomology |
| $\eta$ | $H^n(\mathcal{O}(-n-1))$'de $\frac{1}{x_0 \cdots x_n}$'nin sınıfı | @sec:cpsp-pairing |
| $\sigma$ | $\sum_i (-1)^ix_i\,dx_0 \wedge \dots \wedge \widehat{dx_i} \wedge \dots \wedge dx_n$ formu | @sec:cpsp-pairing |
| $t$ | $H^n(P, \omega) \to A$ iz dönüşümü; Kısım 3.6'da ise $x_1/x_0$ | @sec:cpsp-pairing |
| $\Omega^p$ | derecesi $p$ olan diferansiyel formların $\Lambda^p\Omega_{P/A}$ demeti | @sec:cpsp-pairing |
| $\mathcal{K}_p$ | Koszul kompleksinin $\Lambda^pV \otimes \mathcal{O}(-p)$ demeti | @sec:cpsp-bott |
| $\operatorname{Sym}^m\mathcal{E}$ | bir yerel serbest demetin simetrik kuvveti | @sec:cpsp-projective-bundles |
