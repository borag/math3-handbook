---
title: QR için üç yöntem
source: content/C3-numerical-linear-algebra/04-qr-least-squares/01-qrl-opening.md
source_hash: "e0539652"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$, $m \ge n$ olan ve sütunları bağımsız olan $m \times n$ boyutlu bir matris olsun. Bir QR ayrışımı $A = QR$ yazar. Burada $Q$, ortonormal sütunlu $m \times n$ boyutlu bir matristir ve $R$ üst üçgendir. Kesin aritmetikte, $R$'nin köşegeni pozitif olduğunda ayrışım tektir (@thm:qr). Bilgisayarda her yöntem yuvarlama hataları içeren bir $\hat{Q}$ ve bir $\hat{R}$ verir ve iki soru ortaya çıkar. $\hat{Q} \hat{R}$, $A$'ya yakın mıdır? $\hat{Q}$'nun sütunları ortonormale yakın mıdır? İkinci soru **ortogonallik kaybı** (loss of orthogonality) $\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2$ ile ölçülür. Sütunlar ortonormal olduğunda bu değer 0'dır.

## Deney

`qr` paketinin `WithCond` fonksiyonu, ortonormal sütunlu rastgele $U$ ve $V$ ile $A = U \Sigma V^{\mathsf T}$ matrisini kurar. $\Sigma$'nın köşegeni 1'den $1/\kappa$'ya kadar, logaritmik ölçekte eşit aralıklarla iner. Böylece $\kappa_2(A) = \kappa$ olur. `TestOpening` testi $m = 60$, $n = 12$ ve $\kappa = 10^{6}$ alır. $A$'yı dört yöntemle ayrıştırır ve her birinin ortogonallik kaybını yazdırır:

| Yöntem | $\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2$ | Öngörü |
| --- | --- | --- |
| klasik Gram-Schmidt | $1.0 \cdot 10^{-5}$ | $u \kappa^{2} = 1.1 \cdot 10^{-4}$ |
| değiştirilmiş Gram-Schmidt | $7.8 \cdot 10^{-11}$ | $u \kappa = 1.1 \cdot 10^{-10}$ |
| iki kez uygulanan klasik Gram-Schmidt | $7.9 \cdot 10^{-16}$ | $u = 1.1 \cdot 10^{-16}$ |
| Householder QR | $9.5 \cdot 10^{-16}$ | $u = 1.1 \cdot 10^{-16}$ |

Burada $u = 2^{-53}$ birim yuvarlamadır. Öngörüler büyüklük mertebesidir, sınır değildir.

## İki Gram-Schmidt yöntemi

İki Gram-Schmidt yöntemi de $A$'nın $j$. sütununu daha önce bulunan $q_1, \dots, q_{j - 1}$ sütunlarına ortogonal yapar, sonra uzunluğunu 1'e ölçekler. Yöntemler tek bir yerde ayrılır. **Klasik Gram-Schmidt** (classical Gram-Schmidt), bütün $r_{ij} = q_i^{\mathsf T} a_j$ katsayılarını özgün $a_j$ sütunundan hesaplar. **Değiştirilmiş Gram-Schmidt** (modified Gram-Schmidt) önce $q_1$ boyunca olan parçayı çıkarır ve bir sonraki katsayıyı o ana kadar güncellenmiş sütundan hesaplar:
$$ w \leftarrow a_j , \qquad r_{ij} \leftarrow q_i^{\mathsf T} w , \qquad w \leftarrow w - r_{ij} q_i \qquad (i = 1, \dots, j - 1) . $$
Kesin aritmetikte $q_i^{\mathsf T} w = q_i^{\mathsf T} a_j$ olur, çünkü daha önce çıkarılan parçalar $q_i$'ye ortogonaldir. Bu yüzden iki yöntem aynı $Q$ ve $R$'yi verir (@exr:qrl-cgs-mgs-same). Kayan noktada böyle olmaz ve @sec:qrl-gram-schmidt, değiştirilmiş Gram-Schmidt'in neden $\kappa$ çarpanı kazandığını açıklar.

## Kaybın kaynağı

Küçük bir $\varepsilon > 0$ için $a_1 = (1, 0)$ ve $a_2 = (1, \varepsilon)$ sütunlarını alın. Aralarındaki açı yaklaşık $\varepsilon$'dur ve $A = [a_1 \; a_2]$ matrisinin koşul sayısı yaklaşık $2/\varepsilon$'dur. Gram-Schmidt $w = a_2 - (q_1^{\mathsf T} a_2) q_1 = (0, \varepsilon)$ hesaplar. Genel durumda bu çıkarmanın yuvarlama hatası $u \lVert a_2 \rVert$ büyüklüğündedir ve sonucun uzunluğu yaklaşık $\varepsilon \lVert a_2 \rVert$'dir. Ölçeklemeden sonra $q_2$, kontrol edilmeyen bir doğrultuda $u/\varepsilon$ bağıl büyüklüğünde bir hata taşır ve $q_1$ boyunca olan bileşeni de bu büyüklüktedir. Yani tek bir adımın ortogonallik kaybı $u \kappa$ mertebesindedir. Klasik Gram-Schmidt bu tür hataların adımlar boyunca etkileşmesine izin verir ve $u \kappa^{2}$ öder. Householder QR, $Q$'yu oluştururken neredeyse eşit vektörleri hiç çıkarmaz. Onun $Q$'su yansımaların çarpımıdır ve her yansıma çalışma duyarlığında ortogonaldir.

Klasik Gram-Schmidt yine de kullanılır, çünkü $j$. sütunun bütün katsayılarını tek bir $Q^{\mathsf T} a_j$ çarpımıyla hesaplar: bir 2. düzey BLAS çağrısı ve paralel bir bilgisayarda tek bir global indirgeme. İki kez uygulandığında burada Householder QR kadar doğrudur ve Bölüm 10'daki Arnoldi yöntemi onu çoğu zaman bu biçimde kullanır.

::: check chk:qrl-opening
1. $\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2 = 0$ eşitliği neden ancak ve ancak $\hat{Q}$'nun sütunları ortonormal olduğunda sağlanır?
2. Tabloda değiştirilmiş Gram-Schmidt'in kaybı Householder QR'ninkini hangi çarpanla aşıyor ve bu çarpan $\kappa$ ile nasıl karşılaştırılır?
3. Kesin aritmetikte, değiştirilmiş Gram-Schmidt'te $q_i^{\mathsf T} w = q_i^{\mathsf T} a_j$ neden doğrudur?
:::
