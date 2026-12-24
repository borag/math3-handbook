---
title: Özet
source: content/T4-elliptic-curves/07-cryptography/summary.md
source_hash: "c7ad42d0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $E(\mathbb{F}_p)$ üzerindeki ayrık logaritma problemi, $Q = kG$ olacak şekilde $k$ sayısını sorar (@def:eccr-dlp). Bir eğri üzerindeki Diffie-Hellman, $abG$ noktasını paylaşır (@def:eccr-ecdh).
- İkiye katla ve topla yöntemi, en çok $2 \log_2 n$ grup işlemiyle $nP$ noktasını hesaplar (@alg:eccr-double-add, @prop:eccr-double-add-cost). İşaretli basamaklar (@eq:eccr-naf) basamakların ortalama üçte birini sıfırdan farklı yapar. Jacobi koordinatları ters almalardan kaçınır (@eq:eccr-jacobian-double). Montgomery merdiveni her basamak için bir toplama ve bir ikiye katlama yapar (@alg:eccr-ladder, @prop:eccr-ladder-correct).
- Bebek adımları ve dev adımlar ile rho yöntemi, ayrık logaritmayı yaklaşık $\sqrt{n}$ adımda çözer (@thm:eccr-rho-bound). Pohlig-Hellman yöntemi problemi $n$'nin asal çarpanlarına indirger (@prop:eccr-pohlig-hellman), bu yüzden $n$ asal olmalıdır. 256 bitlik eğriler, 3072 bitlik RSA modüllerine denktir.
- Lenstra yöntemi, $n$ modülünde rastgele eğriler üzerinde $B!P$ noktasını hesaplar (@alg:eccr-ecm). $P$ noktasının mod $p$ mertebesi $B!$'i böldüğünde, ters alma başarısız olduğu için durur ve bu hemen hemen her zaman $n$'nin 1'den ve $n$'den farklı bir çarpanını verir (@thm:eccr-ecm-works). $455839 = 599 \cdot 761$ sayısını $8!P$ noktasında ayırır. İkinci bir aşama (@eq:eccr-stage-two), mertebede daha büyük bir asal çarpana izin verir. Çalışma süresi $L_p[1/2, \sqrt{2}]$'dir (@eq:eccr-subexp).
- $\gcd(N, 6) = 1$ olsun, $4a^3 + 27b^2$ sayısı $N$ ile aralarında asal olsun ve $q > (N^{1/4} + 1)^2$ asal olsun. Her ters var olmak üzere, $P' = (m/q)P$ afin ise ve $qP' = O$ ise $N$ asaldır (@thm:eccr-ecpp). Böyle adımlardan oluşan bir zincir, asallık için bir sertifikadır.
- ECDSA, $r = x(kG)$ ve $s = k^{-1}(h + rd)$ ile imzalar (@def:eccr-ecdsa, @prop:eccr-ecdsa-correct). Tekrar kullanılan bir nonce anahtarı ortaya çıkarır (@prop:eccr-nonce-reuse). P-256 ve Curve25519 kullanımda olan eğrilerdir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L_x[\alpha, c]$ | alt üstel fonksiyon $\exp\bigl((c + o(1)) (\ln x)^\alpha (\ln \ln x)^{1 - \alpha}\bigr)$ | @sec:eccr-ecm |
