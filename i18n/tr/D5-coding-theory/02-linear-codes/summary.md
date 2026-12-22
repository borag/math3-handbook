---
title: "Özet"
source: content/D5-coding-theory/02-linear-codes/summary.md
source_hash: "067c7236"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir doğrusal kod $\mathbb{F}_q^n$'nin bir alt uzayıdır. Bir $[n, k]_q$ kodunun $q^k$ kelimesi vardır ve oranı $k/n$'dir; en küçük uzaklığı, sıfırdan farklı en küçük ağırlığıdır.
- Bir üreteç matrisinin satırları $C$'nin bir tabanıdır. Satır işlemlerinden ve konumların bir permütasyonundan sonra bu matris $[\, I_k \mid A \,]$ olur ve o zaman $[\, -A^{\mathsf T} \mid I_{n-k} \,]$ bir parite denetim matrisidir.
- En küçük uzaklık, $H$'nin bağımlı sütunlarının en küçük sayısıdır.
- Dual kodun boyutu $n - k$'dir ve dualin duali $C$'dir. İkili bir öz-ortogonal kodun bütün ağırlıkları çift sayıdır.
- $H y^{\mathsf T}$ sendromu $y$'nin yan kümesini adlandırır. $q^{n-k}$ yan küme liderlik bir tablo en yakın bir kod kelimesi verir.
- Parametreleri $[n, k]_q$ olan $\binom{n}{k}_q$ kod vardır. Sıfırdan farklı bir kelime, bunların rastgele birinde $(q^k - 1)/(q^n - 1)$ olasılıkla bulunur; rastgele bir $G$ matrisi ve $m \ne 0$ için $mG$ düzgün dağılımlıdır.
- Bilgi kümesiyle çözme, hatasız $k$ konum tahmin eder. Genel doğrusal kodlar için en yakın kod kelimesine çözme NP-zordur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $[n, k]_q$, $[n, k, d]_q$ | $\mathbb{F}_q$ üzerinde uzunluğu $n$, boyutu $k$ ve en küçük uzaklığı $d$ olan bir doğrusal kod | @sec:lcod-opening |
| $G$ | bir üreteç matrisi | @sec:lcod-generator |
| $\operatorname{Aut}(C)$ | konumların $C$'yi kendisinin üzerine gönderen permütasyonları, $C$ ikili | @sec:lcod-generator |
| $H$ | bir parite denetim matrisi | @sec:lcod-parity |
| $C^{\perp}$ | dual kod | @sec:lcod-dual |
| $s(y)$ | $H y^{\mathsf T}$ sendromu | @sec:lcod-syndrome |
| $e(s)$ | sendromu $s$ olan yan kümenin seçilmiş lideri | @sec:lcod-syndrome |
| $\binom{n}{k}_q$ | $[n, k]_q$ kodlarının sayısı | @sec:lcod-counting |
