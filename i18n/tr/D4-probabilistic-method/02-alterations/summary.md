---
title: "Özet"
source: content/D4-probabilistic-method/02-alterations/summary.md
source_hash: "0c52d2b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Silme yöntemi, kötü parçalarının beklenen sayısı az olan rastgele bir nesne seçer, sonra bunları yok etmek için nesneyi değiştirir. Kötü parçaların beklenen sayısı, değişikliğin bedelini sınırlar.
- Rastgele bir boyamanın her tek renkli $k$-kümesinden bir köşe silmek, her $n$ için $R(k, k) > n - \binom{n}{k} 2^{1 - \binom{k}{2}}$ ve böylece $R(k, k) > (1 + o(1)) k \, 2^{k/2} / e$ verir. Bu, birinci moment yönteminin verdiğinin $\sqrt{2}$ katıdır.
- $p = 1/d$ olan rastgele bir küme, içindeki her ayrıtın bir ucu silinince $\alpha(G) \ge n/(2d)$ verir. Caro ve Wei'nin sınırı daha iyidir, ama silmeyle yapılan ispat hiperçizgelere genişler.
- $G(n, p)$'de uzunluğu $\ell$ olan döngülerin beklenen sayısı $n^{\underline{\ell}} \, p^\ell / (2 \ell)$'dir. Kısa döngüleri silmek, Erdős'ün çevre üzerine teoremini ve çevresi $g$'den büyük, yaklaşık $n^{1 + 1/(g - 1)}/6$ ayrıtlı çizgeleri verir.
- $p = \ln(\delta + 1)/(\delta + 1)$ olan rastgele bir küme ve bir onarım adımı $\gamma(G) \le n (1 + \ln(\delta + 1))/(\delta + 1)$ verir. Açgözlü yöntem bu sınırı bir köşe farkıyla sağlar ve sınır $1 + o(1)$ çarpanı farkıyla keskindir.
- Euler formülü $\operatorname{cr}(G) \ge m - 3n + 6$ verir. Rastgele bir üretilmiş alt çizgeye uygulanınca, $m \ge 4n$ için $\operatorname{cr}(G) \ge m^3 / (64 n^2)$ kesişme lemmasını verir. Kesişme lemması, noktalar ile doğruların gelişleri için $4 (\lvert P \rvert \lvert L \rvert)^{2/3} + 4 \lvert P \rvert + \lvert L \rvert$ sınırını verir; bu sınır sabit bir çarpan farkıyla keskindir.
- Yakın ikilileri silinen rastgele kelimeler, uzunluğu $n$ ve en küçük uzaklığı $d$ olan ve en az $2^{n - 1} / V(n, d - 1)$ kelimesi olan bir ikili kod verir.
- Silme $R(3, k) \ge c (k / \ln k)^{3/2}$ verir, gerçek değer ise $k^2 / \ln k$ mertebesindedir. Yöntem her kötü olayın bedelini öder; kötü olaylar neredeyse bağımsız olduğunda Bölüm 5'in yerel lemması daha iyisini yapar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\gamma(G)$ | bir $G$ çizgesinin baskınlık sayısı, bir baskın kümenin en küçük büyüklüğü | @sec:altr-dominating |
| $\operatorname{cr}(G)$ | bir $G$ çizgesinin kesişme sayısı, $G$'nin iyi bir çizimindeki kesişmelerin en küçük sayısı | @sec:altr-crossing |
| $H(n)$ | Hill'in $K_n$ çizimlerindeki kesişmelerin sayısı, yaklaşık $n^4/64$ | @sec:altr-crossing |
| $I(P, L)$ | bir $P$ nokta kümesi ile doğrulardan ya da eğrilerden oluşan bir $L$ kümesi arasındaki gelişlerin sayısı | @sec:altr-crossing |
| $V(n, r)$ | $\{0, 1\}^n$'de sabit bir kelimeye Hamming uzaklığı en çok $r$ olan kelimelerin sayısı | @sec:altr-codes |
