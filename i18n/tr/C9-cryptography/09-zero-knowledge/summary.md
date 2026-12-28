---
title: Özet
source: content/C9-cryptography/09-zero-knowledge/summary.md
source_hash: "0805d5ee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir etkileşimli ispat tamdır ve süresi üzerinde hiçbir sınır olmayan her ispatlayıcı, yanlış bir önermeyi en çok sağlamlık hatası kadar olasılıkla geçirir (@def:zkpf-interactive-proof). Art arda $k$ turla hata $\varepsilon^k$'dir.
- İzomorf olmayan iki çizge için doğrulayıcı bir kopyada bir bit gizler ve ispatlayıcı onu bulur (@prop:zkpf-non-isomorphism).
- Tanığı olmayan bir simülatör her verimli doğrulayıcının görünümünü mükemmel, istatistiksel ya da hesaplamalı anlamda üretiyorsa ispat sıfır bilgilidir (@def:zkpf-zero-knowledge).
- Çizge izomorfizması ispatı mükemmel sıfır bilgilidir. Simülatörü meydan okumayı tahmin eder ve tahmin yanlışsa yeniden dener; bu, tur başına ortalama 2 denemedir (@alg:zkpf-isomorphism, @thm:zkpf-graph-isomorphism).
- Bir taahhüt şeması mesajı gizler ve taahhüt edeni ona bağlar (@def:zkpf-commitment). Pedersen'in $g^m h^r$ kutusu mükemmel gizler ve ayrık logaritmalar zorsa bağlar (@thm:zkpf-pedersen). Naor'un bir üreteçten yaptığı kutu istatistiksel olarak bağlar ve hesaplamalı olarak gizler (@prop:zkpf-naor). Hiçbir şema ikisini birden mükemmel yapmaz (@prop:zkpf-not-both).
- Bağlayıcı kutularla, 3 renkle boyama için bir ispatın bir turdaki sağlamlık hatası $1 - 1/\lvert E \rvert$'dir ve ispat hesaplamalı sıfır bilgilidir (@alg:zkpf-coloring, @thm:zkpf-coloring). Verimli kontrolü olan her önerme 3 renkle boyamaya indirgenir.
- Bir Sigma protokolünün üç hamlesi, tek bir ilk mesaja verilen iki cevaptan tanığı çıkaran bir algoritması ve dürüst doğrulayıcı için bir simülatörü vardır (@def:zkpf-sigma). Model Schnorr'un protokolüdür.
- $N$ meydan okumayla, $\varepsilon$ olasılıkla geçen bir ispatlayıcı, geri saran bir çıkarıcının tanığı en az $\varepsilon^2 - \varepsilon/N$ olasılıkla bulmasını sağlar (@def:zkpf-knowledge, @thm:zkpf-knowledge).
- İki taban için tek bir nonce ve tek bir meydan okuma eşit logaritmaları ispatlar (@eq:zkpf-dleq). Meydan okumayı $e_0 + e_1 = e$ olarak bölmek iki önermeden birini ispatlar ve hangisi olduğunu gizler (@alg:zkpf-or, @prop:zkpf-or).
- Fiat-Shamir dönüşümü $e = H(x, a)$ alır (@eq:zkpf-fiat-shamir). Rastgele kâhin modelinde, sağlamlık hatası $(Q + 1)/2^\ell$ olan etkileşimsiz bir ispat verir (@def:zkpf-nizk, @thm:zkpf-fiat-shamir). Özet önermeyi ve bütün açık verileri almalıdır, yoksa yanlış bir önerme geçer (@ex:zkpf-weak-fs).
- Bir oyun ElGamal kutusunu, oyun 0 ya da 1 olduğunun bir ispatıyla birlikte, herkes kontrol edebilir ve kutuların çarpımı toplamı tutar (@eq:zkpf-vote, @prop:zkpf-vote).
- Derecesi $d$ olan, sıfırdan farklı bir polinom, $S^m$'nin düzgün dağılımlı bir noktasında en çok $d/\lvert S \rvert$ olasılıkla sıfır olur (@lem:zkpf-schwartz-zippel).
- İç çarpım argümanı $n$ uzunluğundaki iki vektörü $\log_2 n$ turda katlar ve $2 \log_2 n$ grup elemanı gönderir (@eq:zkpf-fold, @alg:zkpf-inner-product, @thm:zkpf-inner-product).
- Bir eşleşme bir çarpımı üsse taşır (@eq:zkpf-pairing). Kate, Zaverucha ve Goldberg'in taahhüdü tek bir $f(s)P$ noktasıdır; $z$'de bir açılış ise $f - f(z) = (X - z) q$ olmak üzere tek bir $q(s)P$ noktasıdır (@eq:zkpf-kzg). $d$-güçlü Diffie-Hellman varsayımı altında bağlar (@prop:zkpf-kzg).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{P}$, $\mathcal{V}$ | dürüst ispatlayıcı ve dürüst doğrulayıcı | @sec:zkpf-opening |
| $\mathcal{P}^*$, $\mathcal{V}^*$ | hile yapabilen bir ispatlayıcı ya da doğrulayıcı | @sec:zkpf-opening |
| $\langle \mathcal{P}, \mathcal{V} \rangle(x)$ | $\mathcal{V}$'nin, $x$ girdisi üzerinde $\mathcal{P}$ ile bir çalıştırmadan sonraki çıktısı | @sec:zkpf-opening |
| $L$, $R$ | doğru önermelerin bir kümesi ve önermeler ile tanıklar arasındaki bir bağıntı | @sec:zkpf-opening |
| $\varepsilon$ | sağlamlık hatası | @sec:zkpf-opening |
| $\pi(G)$ | $G$'nin köşeleri $\pi$ permütasyonuyla yeniden adlandırılmış çizge | @sec:zkpf-opening |
| $\mathrm{View}_{\mathcal{V}^*}(x, w, z)$ | $\mathcal{V}^*$'ın girdisi, tavsiyesi, rastgele seçimleri ve aldığı mesajlar | @sec:zkpf-simulator |
| $\mathcal{S}$ | bir simülatör | @sec:zkpf-simulator |
| $\mathrm{Com}_{pk}(m; r)$ | $m$ mesajının rastgele $r$ kelimesiyle kutusu | @sec:zkpf-commitments |
| $G : \{0, 1\}^n \to \{0, 1\}^{3n}$ | bir sözde rastgele üreteç | @sec:zkpf-commitments |
| $\chi$ | bir çizgenin 3 renkle bir boyaması | @sec:zkpf-coloring |
| $\tau$ | üç rengin bir yeniden adlandırması | @sec:zkpf-coloring |
| $(a, e, z)$ | bir Sigma protokolünün konuşma kaydı: ilk mesaj, meydan okuma, cevap | @sec:zkpf-sigma |
| $\mathcal{E}$, $\mathcal{K}$ | iki konuşma kaydından tanık çıkaran algoritma ve bilgi çıkarıcı | @sec:zkpf-sigma |
| $H(x, a)$ | meydan okumanın yerini alan özet | @sec:zkpf-fiat-shamir |
| $Q$ | $H$'ye yapılan sorguların sayısı | @sec:zkpf-fiat-shamir |
| $Q_P$ | istenen ispatların sayısı | @sec:zkpf-fiat-shamir |
| $\langle \mathbf{a}, \mathbf{b} \rangle$ | iki vektörün $\sum_i a_i b_i$ iç çarpımı | @sec:zkpf-short |
| $\mathbf{g}^{\mathbf{a}}$ | $g_1^{a_1} \cdots g_n^{a_n}$ çarpımı | @sec:zkpf-short |
| $\hat{e}$ | $\hat{e}(aP, bP) = \hat{e}(P, P)^{ab}$ olan bir eşleşme | @sec:zkpf-kzg |
| $s$ | kurulumun, yok edilmesi gereken gizli noktası | @sec:zkpf-kzg |
