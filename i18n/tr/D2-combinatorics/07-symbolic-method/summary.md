---
title: Özet
source: content/D2-combinatorics/07-symbolic-method/summary.md
source_hash: "04de8fd5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Kombinatoryal sınıf, her büyüklükte yalnızca sonlu sayıda nesne bulunan, büyüklüğü olan nesnelerin kümesidir. Üreteç fonksiyonu, nesneleri üzerinden $x^{\lvert \alpha \rvert}$ terimlerinin toplamıdır.
- Kabul edilebilir yapı, parçalarının sayma dizilerini sonucun sayma dizisine dönüştürür. Sınıfların toplamı ve çarpımı, serilerinin toplamı ve çarpımı olur.
- Büyüklüğü 0 olan nesnesi bulunmayan bir $\mathcal{B}$ sınıfının nesnelerinden oluşan dizilerin serisi $1/(1 - B(x))$'dir. $n$ sayısının, parçaları $S$ kümesinden gelen bileşimlerinin serisi $1/(1 - \sum_{s \in S} x^s)$'dir ve $n \ge 1$ için $2^{n-1}$ bileşim vardır.
- Çoklu kümelerin serisi $\prod_n (1 - x^n)^{-b_n}$'dir. Bu seri, Pólya üstelidir: $\exp \sum_k B(x^k)/k$. Katsayıları $n a_n = \sum_k c_k a_{n-k}$ indirgeme bağıntısını sağlar ve burada $c_k = \sum_{d \mid k} d \, b_d$'dir.
- Farklı nesnelerden oluşan kümelerin serisi $\prod_n (1 + x^n)^{b_n}$'dir. Devirlerin serisi ise $\sum_k \frac{\varphi(k)}{k} \log \frac{1}{1 - B(x^k)}$'dır ve bu seri kolyeleri sayar.
- Özyinelemeli bir tanım, seri için bir denklem verir ve bu denklemin kuvvet serisi olan tek bir çözümü vardır. Motzkin sayıları $M = 1 + xM + x^2 M^2$ denklemini, büyük Schröder sayıları $R = 1 + xR + xR^2$ denklemini sağlar.
- İki değişkenli üreteç fonksiyon, bir parametreyi ikinci bir $u$ değişkeniyle kaydeder. $u$'ya göre türevleri $u = 1$ noktasında, parametrenin $n$ büyüklüğündeki nesneler üzerindeki ortalamasını ve varyansını verir.
- Narayana sayıları $\frac{1}{n} \binom{n}{k} \binom{n}{k-1}$, $n$ ayrıtlı ve $k$ yapraklı düzlem ağaçlarını ve $k$ tepeli Dyck yollarını sayar.
- Etiketsiz köklü ağaçlar, Cayley'nin bulduğu gibi $H(x) = x \prod_n (1 - x^n)^{-h_n}$ denklemini sağlar ve Otter formülü $F = H - \frac12 (H^2 - H(x^2))$ serbest ağaçları sayar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{SEQ}(\mathcal{B})$ | $\mathcal{B}$ sınıfının nesnelerinden oluşan sonlu dizilerin $\operatorname{SEQ}(\mathcal{B})$ sınıfı | @sec:smb-sequence |
| $\operatorname{MSET}(\mathcal{B})$ | $\mathcal{B}$ sınıfının nesnelerinden oluşan sonlu çoklu kümelerin $\operatorname{MSET}(\mathcal{B})$ sınıfı | @sec:smb-multiset |
| $\operatorname{PSET}(\mathcal{B})$ | $\mathcal{B}$ sınıfının nesnelerinden oluşan sonlu kümelerin $\operatorname{PSET}(\mathcal{B})$ sınıfı | @sec:smb-multiset |
| $\operatorname{CYC}(\mathcal{B})$ | $\mathcal{B}$ sınıfının nesnelerinden oluşan ve dönme farkıyla belirlenen, boş olmayan dizilerin $\operatorname{CYC}(\mathcal{B})$ sınıfı | @sec:smb-multiset |
