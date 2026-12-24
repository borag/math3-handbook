---
title: Özet
source: content/A6-modules/02-exact-sequences/summary.md
source_hash: "9609468e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir modül dizisi, her görüntü bir sonraki çekirdek olduğunda tamdır. Bir $f$ dönüşümü $0 \to \ker f \to M \to N \to \operatorname{coker} f \to 0$ tam dizisini verir. Kısa tam diziler arasındaki bir dönüşüm ise satırları tam olan bir değişmeli diyagramdır (@def:exsq-commutative-diagram).
- Kısa beş lemması (@prop:exsq-short-five) ve beş lemması (@thm:exsq-five) diyagram kovalamayla ispatlanır. Dış koşullar bırakılamaz (@pit:exsq-five-hypotheses).
- Yılan lemması (@thm:exsq-snake), tam satırlar arasındaki bir dönüşümün çekirdeklerini ve koçekirdeklerini, dört adımda kurulan bağlantı homomorfizması $\delta$ ile birleştirir. $0 \to \mathbb{Z} \xrightarrow{m} \mathbb{Z} \to \mathbb{Z}/m \to 0$ üzerinde $n$ ile çarpma için $d = \gcd(m, n)$ olmak üzere $0 \to \mathbb{Z}/d \to \mathbb{Z}/n \xrightarrow{m} \mathbb{Z}/n \to \mathbb{Z}/d \to 0$ dizisini verir. @alg:exsq-snake bunu sonlu değişmeli gruplar için hesaplar.
- Parçalanma lemması her halka üzerinde geçerlidir. $0 \to \mathbb{Z}/p \to \mathbb{Z}/p^2 \to \mathbb{Z}/p \to 0$ parçalanmaz ve bir bölme halkası üzerinde her kısa tam dizi parçalanır (@prop:exsq-division-ring-splits).
- Denk genişlemeler, iki ucunda birim dönüşüm olan bir dönüşümle karşılaştırılır (@def:exsq-module-extension). $\mathbb{Z}/p$'nin $\mathbb{Z}/p$ ile genişlemelerinin $p$ sınıfı vardır ve bunların $p - 1$ tanesinin orta modülü $\mathbb{Z}/p^2$'dir (@prop:exsq-zp-extensions).
- Dönüşümün indeksi $i(f) = |\operatorname{coker} f| / |\ker f|$ çarpımsaldır (@thm:exsq-index-product); bu, yılan lemmasından gelir. Sonlu modüller arasındaki bir dönüşüm için $|N|/|M|$ değerini alır (@prop:exsq-index-endomorphism). $\det A \neq 0$ olan kare bir tam sayı matrisi için ise $|\det A|$ olur.
- Bir kompleksin homolojisi $H_k = \ker d_k / \operatorname{im} d_{k+1}$ ile verilir (@def:exsq-chain-complex). $\mathbb{Z}$ üzerinde sınır matrislerinin Smith normal biçimlerinden elde edilir (@prop:exsq-homology-smith, @alg:exsq-homology). Kompleksler arasındaki bir kısa tam dizi, homolojinin bir uzun tam dizisini verir (@thm:exsq-long-exact).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{coker} f$ | bir modül homomorfizmasının koçekirdeği, yani hedefinin, görüntüsüne göre bölüm modülü | @sec:exsq-diagrams |
| $i(f)$ | bir $f$ dönüşümünün indeksi, koçekirdeğinin mertebesinin çekirdeğin mertebesine oranı | @sec:exsq-index |
| $H_k(C)$ | bir $C$ zincir kompleksinin $k$ derecesindeki homolojisi | @sec:exsq-homology |
