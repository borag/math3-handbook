---
title: "Bağlantı: kuvvet serilerinin katsayıları"
source: content/N23-special-functions-asymptotics-approximation/06-steepest-descent/10-sdpt-link-coefficients.md
source_hash: "8ba249c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kuvvet serisinde $z^n$'nin katsayısı bir çember üzerinde bir integraldir. D2 böyle integralleri kombinatorikte kestirir ve bu bölümün eyer noktaları orada yeniden karşımıza çıkar.

## Eyer noktası sınırı {#sec:sdpt-link-bound link=D2}

$f(z) = \sum a_n z^n$'nin katsayıları $a_n \ge 0$ ve yakınsaklık yarıçapı $\rho > 0$ olsun. Her $r \in (0, \rho)$ için $f(r) = \sum a_k r^k$ toplamı en az $a_n r^n$ terimi kadardır. Demek ki
$$ a_n \le \inf_{0 < r < \rho} \frac{f(r)}{r^n} . $$ {#eq:sdpt-saddle-bound}
D2 buna [[saddle-point-bound]] der (@thm:acf-saddle-bound). Ad bu bölüme uyar. Cauchy formülü gereğince $a_n = \frac{1}{2\pi i} \oint f(z) \, z^{-n} \, \frac{dz}z$'dir ve $\ln f(z) - n \ln z$'nin türevi, pozitif eksen üzerinde $\frac{r f'(r)}{f(r)} = n$ olan yerde sıfırdır. Böyle bir $r$ varsa, eksen üzerinde $\frac{f(r)}{r^n}$'nin minimumunu verir. Çember yönünde ise modülün bir maksimumudur. Demek ki $r$ noktası bir eyer noktasıdır ve en iyi çember ondan, eksene dik açıyla geçer. D2'deki [[saddle-point-method]] (@sec:acf-saddle-point) bu noktanın bir komşuluğunu tutar ve $a_n$'nin asimptotik büyüklüğünü elde eder.

@thm:sdpt-saddle ile bir fark vardır. Bizim teoremimizin üssü, sabit bir $f$ fonksiyonuyla $x f$'dir. Sabit bir $f$ ile $a_n$ için üs $\ln f(z) - n \ln z$'dir ve eyer noktası $n$ ile yer değiştirir. Bu yüzden D2'nin $f$ üzerinde daha çok varsayıma gereksinimi vardır ve onları Hayman teoreminden alır (@thm:acf-saddle-point). Bir $\phi(z)^n$ kuvvetinin katsayılarında, $z^n$'nin katsayısı için üs $n \, (\ln \phi(z) - \ln z)$'dir. O zaman fonksiyon sabittir ve @thm:sdpt-saddle doğrudan uygulanır.

::: example ex:sdpt-link-central (Bir orta katsayı için iki sınır)
$(1 + z)^{2n}$'de $z^n$'nin katsayısı $\binom{2n}n$'dir. $\frac{(1 + r)^{2n}}{r^n}$'nin minimumu $r = 1$'dedir, dolayısıyla @eq:sdpt-saddle-bound, $\binom{2n}n \le 4^n$ verir. 1 eyer noktasından geçen $z = e^{i\theta}$ çemberi, $\theta \mapsto 2\theta$ değişken değiştirmesinden sonra @ex:sdpt-binomial içindeki integrali verir ve yöntem $\frac{1}{\sqrt{\pi n}}$ çarpanını ekler. $n = 50$ için bu çarpan $0.0798$'dir.
:::

::: check chk:sdpt-link-coefficients
1. $f(z) = e^z$ için @eq:sdpt-saddle-bound sınırını kullanın. $n!$ için hangi alt sınırı elde edersiniz?
2. Stirling formülüyle karşılaştırıldığında, bunda hangi çarpan eksiktir?
:::
