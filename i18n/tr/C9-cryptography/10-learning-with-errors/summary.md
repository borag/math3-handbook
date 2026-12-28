---
title: Özet
source: content/C9-cryptography/10-learning-with-errors/summary.md
source_hash: "650067d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir kafes, bağımsız vektörlerin tam sayı katsayılı bileşimlerinin kümesidir (@def:latw-lattice). Bir kafesin iki tabanı, determinantı $\pm 1$ olan bir tam sayı matrisiyle ayrılır, bu yüzden $\det L$ her hücrenin hacmidir (@prop:latw-bases). $y \equiv 3x \pmod{11}$ örnek kafesinin iyi tabanı $(1, 3)$, $(3, -2)$, kötü tabanı $(23, 14)$, $(37, 23)$'tür. Dualinin tabanı $\frac{1}{11}(3, -1)$, $\frac{1}{11}(2, 3)$'tür (@def:latw-dual, @ex:latw-dual).
- Minkowski teoremi, uzunluğu en çok $\sqrt n\, (\det L)^{1/n}$ olan, sıfırdan farklı bir kafes vektörü verir (@cor:latw-shortest). Varlığı ispatlar, algoritma vermez. SVP, CVP, GapSVP, SIVP ve BDD, bir $\gamma$ çarpanı içinde kısa ya da yakın vektörler ister (@def:latw-problems).
- LLL bir tabanı polinom zamanda indirger. İlk vektörünün uzunluğu en çok $2^{(n-1)/2} \lambda_1(L)$'dir (@alg:latw-lll, @thm:latw-lll). En yakın düzlem algoritması, bir hedefe uzaklığı en çok $\frac12 \sqrt{\sum_i \lvert b_i^* \rvert^2}$ olan bir kafes noktası bulur (@prop:latw-babai). Kötü bir tabanla ikisi de başarısız olur.
- Nonce'ları $K \ll N$'nin altında olan imzalar, anahtarın kısa bir vektörde bulunduğu bir kafes verir (@prop:latw-nonce-attack). $N = 1021$ ve $K = 256$ olan oyuncak eğri için yedi imza, denemelerin $\%95$'inden fazlasında anahtarı verir (@ex:latw-nonce).
- SIS, $Az \equiv 0 \pmod q$ olan, sıfırdan farklı kısa bir $z$ ister (@def:latw-sis). O zaman $z \mapsto Az \bmod q$ dönüşümü, çakışmalara dirençli bir özet fonksiyonudur (@prop:latw-ajtai-hash). Ajtai teoremi, rastgele matrisler üzerindeki SIS'i her kafes üzerindeki SIVP'ye bağlar (@thm:latw-ajtai).
- LWE, $s$'yi küçük $e$ hatalarıyla $b = sA + e \bmod q$ içinde gizler (@def:latw-lwe). Polinom büyüklüğünde bir $q$ asalı için arama ve karar biçimleri denktir (@thm:latw-search-decision). Sır, hata dağılımından gelebilir (@prop:latw-normal-form). LWE, $\Lambda_q(A)$ kafesinde BDD'dir (@prop:latw-primal).
- Regev şeması bir $\mu$ bitini $(Ax^{T}, \langle b, x \rangle + \mu \frac{q-1}{2})$ olarak şifreler (@def:latw-regev). $E = \langle e, x \rangle$ toplam hatası için $\lvert E \rvert < \frac{q}{4} - \frac12$ olduğunda şifreyi doğru çözer (@prop:latw-regev-correct). Artık özet lemması, rastgele bir alt küme toplamını neredeyse düzgün dağılımlı yapar (@lem:latw-leftover-hash). Demek ki karar LWE zor olduğunda şema seçilmiş açık metinler altında güvenlidir (@thm:latw-regev-secure).
- $D_{L + c, s}$ ayrık Gauss dağılımı, bir yan kümenin her noktasına $\rho_s(x)$ ağırlığını verir (@def:latw-discrete-gaussian). Poisson formülü gereğince, $s \ge \eta_\varepsilon(L)$ olduğu anda her yan kümenin kütlesi $\rho_s(L + c) = (1 \pm \varepsilon)\, s^n / \det L$'dir (@prop:latw-poisson, @def:latw-smoothing, @lem:latw-smoothing). $\mathbb{Z}$ için hata $s = 1$'de $0.0864$, $s = 2$'de $6.97 \cdot 10^{-6}$'dır.
- $D_{L, r}$'nin örnekleriyle bir LWE çözücüsü $L^*$'da BDD'yi çözer (@prop:latw-bdd-lwe). Bir kuantum adımı BDD cevaplarını daha dar örneklere dönüştürür (@prop:latw-quantum-step). Yineleme kısa vektörlerde biter (@alg:latw-iteration). Demek ki genişliği $\alpha q > 2\sqrt n$ olan Gauss hatalarıyla arama LWE, kuantum algoritmaları için, $n/\alpha$ mertebesinde bir çarpan içinde GapSVP ve SIVP kadar zordur (@thm:latw-regev-worst-case). Peikert, büyük bir modülle, GapSVP için kuantum adımını kaldırdı (@thm:latw-peikert).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L$, $B$ | bir kafes ve onun, taban vektörleri $B$'nin satırları olan bir tabanı | @sec:latw-opening |
| $\det L$ | tam ranklı bir kafesin determinantı, $\lvert \det B \rvert$ | @sec:latw-opening |
| $\mathcal{P}(B)$ | $\{ t_1 b_1 + \cdots + t_n b_n : 0 \le t_i < 1 \}$ hücresi | @sec:latw-opening |
| $L^*$ | dual kafes | @sec:latw-opening |
| $\lambda_i(L)$ | $i$ indisli ardışık minimum | @sec:latw-minkowski |
| $\operatorname{dist}(t, L)$ | $t$'nin $L$'nin bir noktasına olan en küçük uzaklığı | @sec:latw-minkowski |
| $\mathrm{SVP}_\gamma$, $\mathrm{CVP}_\gamma$, $\mathrm{GapSVP}_\gamma$, $\mathrm{SIVP}_\gamma$ | $\gamma$ çarpanlı kafes problemleri | @sec:latw-minkowski |
| $\mathrm{BDD}_d$ | $d$ uzaklığıyla sınırlı uzaklıkta kod çözme problemi | @sec:latw-minkowski |
| $b_i^*$, $\mu_{ij}$ | bir tabanın Gram-Schmidt vektörleri ve katsayıları | @sec:latw-lll |
| $\delta$ | Lovász koşulunun parametresi, burada $\frac34$ | @sec:latw-lll |
| $\Lambda_q^{\perp}(A)$ | $\{ z \in \mathbb{Z}^m : Az \equiv 0 \pmod q \}$ kafesi | @sec:latw-sis |
| $\mathrm{SIS}_{n, q, \beta, m}$ | kısa tam sayı çözümü problemi | @sec:latw-sis |
| $\chi$ | hataların dağılımı | @sec:latw-lwe |
| $\mathrm{LWE}_{n, q, \chi, m}$ | hatalarla öğrenme | @sec:latw-lwe |
| $\Lambda_q(A)$ | $\{ y \in \mathbb{Z}^m : y \equiv sA \pmod q \}$ kafesi | @sec:latw-lwe |
| $(u, v)$ | Regev şemasının bir şifreli metni | @sec:latw-regev |
| $\rho_s(x)$, $\rho_s(S)$ | $e^{-\pi \lvert x \rvert^2 / s^2}$ Gauss fonksiyonu ve onun $S$ üzerindeki toplamı | @sec:latw-gaussian |
| $D_{L + c, s}$ | $L + c$ yan kümesi üzerindeki ayrık Gauss dağılımı | @sec:latw-gaussian |
| $\eta_\varepsilon(L)$ | düzleştirme parametresi | @sec:latw-gaussian |
| $\bar\Psi_\alpha$ | genişliği $\alpha q$ olan yuvarlanmış normal hata dağılımı | @sec:latw-worst-case |
| $\mathrm{DGS}_\varphi$ | $r > \varphi(L)$ için $D_{L, r}$'yi örnekleme problemi | @sec:latw-worst-case |
